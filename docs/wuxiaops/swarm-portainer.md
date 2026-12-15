# Deploy self-hosted — Docker Swarm + Portainer + Traefik + PostgreSQL (pgvector)

Arquitetura de referência da WUXIA-Ops para operar o Agent Canvas de forma contínua em servidor próprio (VM cloud ou hardware dedicado), gerenciado pelo Portainer sobre Docker Swarm, com Traefik como borda TLS e PostgreSQL com pgvector para dados e busca vetorial dos serviços de apoio.

> Trate o servidor como máquina de produção: o agent server lê e escreve no filesystem onde roda, executa comandos e acessa a rede. Quem alcança o agent server, alcança a máquina.

## Visão geral

```mermaid
flowchart LR
    U[Usuário] -->|HTTPS 443| T[Traefik<br/>TLS Let's Encrypt]
    subgraph swarm[Docker Swarm]
        T --> I[Ingress Canvas<br/>127.0.0.1:8000]
        I --> F[Frontend :3001]
        I --> A[Agent Server :18000]
        I --> AU[Automation Server :18001]
        A --> PG[(PostgreSQL + pgvector)]
        AU --> PG
        P[Portainer] -.gerencia.-> swarm
    end
    A --> LLM[Roteamento LLM<br/><SEU_ENDPOINT_9ROUTER>]
    AU --> EXT[GitHub · Slack · Linear]
```

## Componentes

| Componente | Papel |
| --- | --- |
| Traefik | Borda única: TLS (Let's Encrypt), roteamento por domínio, headers de segurança |
| Ingress do Canvas | Proxy interno em `127.0.0.1:8000`, roteia `/` para o frontend, `/api/*` e sockets para o Agent Server, `/api/automation/*` para o Automation Server |
| Frontend | Interface do Agent Canvas (porta interna 3001) |
| Agent Server | Execução dos agentes (porta interna 18000), protegido por `LOCAL_BACKEND_API_KEY` |
| Automation Server | Automações agendadas e webhooks (porta interna 18001) |
| PostgreSQL + pgvector | Banco dos serviços de apoio e embeddings/busca vetorial |
| Portainer | Gestão visual da stack Swarm (deploy, logs, volumes, secrets) |

As portas 8000, 3001, 18000 e 18001 são **internas** — nunca publicadas diretamente na internet. Só o Traefik expõe 80/443.

## Pré-requisitos do servidor

- VM Linux sempre ligada (ex.: OCI ARM64, Ubuntu 24.04), mínimo de referência: 2 vCPU / 4 GB RAM para um usuário
- Docker Engine com Swarm inicializado (`docker swarm init`)
- Portainer instalado como serviço do Swarm
- Domínio apontando para o servidor (registro A), para o TLS do Traefik
- Firewall do provedor fechado por padrão (ver Segurança)

## Stack (modelo conceitual)

Estruture a stack no Portainer com, no mínimo, estes serviços:

1. **traefik** — publicado em 80/443, com resolver ACME (Let's Encrypt), acesso somente leitura ao socket do Docker para descoberta de serviços e labels de roteamento.
2. **agent-canvas** — imagem `ghcr.io/openhands/agent-canvas:<VERSAO>` ou processo `npx @openhands/agent-canvas --public`, sem porta pública direta; o Traefik roteia o domínio do Canvas para o Ingress interno. Variáveis via secret:
   - `LOCAL_BACKEND_API_KEY=<SUA_API_KEY>` (valor forte, gerado no servidor)
   - `LLM_BASE_URL=<SEU_ENDPOINT_9ROUTER>` (se usar roteador próprio)
   - Chaves de provedores LLM como Docker secrets, nunca em texto no compose versionado.
3. **postgres** — imagem PostgreSQL com extensão pgvector, volume nomeado, rede interna apenas (sem porta publicada), credenciais via Docker secrets.
4. **portainer** — interface de gestão, acessível somente via Traefik com autenticação forte ou, preferencialmente, restrita por IP/VPN.

Volumes nomeados para: estado do Canvas (`~/.openhands` / `openhands-state`), workspace de projetos, dados do PostgreSQL e certificados do Traefik.

> Este documento é a arquitetura de referência. O arquivo de stack concreto (compose) deve ser versionado junto à infraestrutura, com placeholders — valores reais apenas em secrets do Swarm/Portainer.

## Modo público e chave de acesso

Na nuvem, o Canvas roda em modo público (`--public`): a chave **não** é embutida no frontend; quem abre a interface precisa informar a `LOCAL_BACKEND_API_KEY` para interagir com o agente. Sem `--public`, a chave é injetada automaticamente na página — aceitável só em uso local, nunca em endereço alcançável pela rede.

Gere a chave no próprio servidor e guarde-a em cofre de senhas:

```bash
openssl rand -base64 32
```

## Segurança

- **Firewall do provedor:** por padrão, nada de entrada. Libere apenas SSH (22) restrito ao seu IP/VPN e, havendo domínio com TLS, 80 (desafio ACME + redirect) e 443 (de preferência também restrito por IP/VPN).
- **Nunca** exponha 8000, 3001, 18000 ou 18001 publicamente.
- **Secrets:** Docker secrets do Swarm para todas as chaves; placeholders (`<SUA_API_KEY>`, `<SEU_ENDPOINT_9ROUTER>`) em qualquer arquivo versionado.
- **Portainer:** senha forte, 2FA quando disponível, acesso restrito — ele controla o Swarm inteiro.
- **Atualizações:** fixe versões de imagem (`<VERSAO>`), atualize de forma planejada e mantenha rollback possível (tag anterior + backup de volumes).
- **Backups testados:** estado do Canvas, workspace e dump do PostgreSQL, com restauração ensaiada.

## Operação pelo Portainer

1. Deploy/atualização da stack a partir do arquivo versionado (com placeholders).
2. Conferência de logs dos serviços após cada deploy (`All services started` no Canvas).
3. Healthchecks e política de restart (`restart: unless-stopped` / réplicas do Swarm) para recuperação automática — se o Agent Server parar de responder, o container deve falhar visivelmente e ser reiniciado pela orquestração.
4. Rotação de secrets pelo Portainer/Swarm, sem editar arquivos versionados.

## Checklist de go-live

- [ ] Firewall fechado, exceções mínimas e restritas por IP/VPN
- [ ] TLS válido no domínio do Canvas (Traefik + Let's Encrypt)
- [ ] Modo `--public` ativo e `LOCAL_BACKEND_API_KEY` forte em secret
- [ ] Portas internas não alcançáveis de fora do servidor
- [ ] PostgreSQL sem porta publicada, credenciais em secret
- [ ] Backups de volumes e do banco com restauração testada
- [ ] Portainer restrito e com autenticação forte
