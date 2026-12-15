# WUXIA-Ops — wuxia_openhands_canvas

Documentação da comunidade **WUXIA-Ops (Web Solutions ETI)** para o `wuxia_openhands_canvas`: nossa adaptação self-hosted do OpenHands Agent Canvas, a central de controle para orquestrar agentes de código — OpenHands, Claude Code/openclaude, Gemini, Antigravity, OpenCode e qualquer agente compatível com ACP — em backends local, Docker, VM e cloud, com automações agendadas e por webhook (GitHub, Slack, Linear) e bring-your-own-model.

> Esta pasta (`docs/wuxiaops/`) é a documentação própria da WUXIA-Ops. A documentação original do upstream, na raiz de `docs/`, não é modificada por nós.

## Créditos

Este projeto é uma adaptação do **OpenHands Agent Canvas**, criado e mantido pela equipe OpenHands (All Hands AI):

- Projeto original: https://github.com/OpenHands/OpenHands
- Pacote oficial: `@openhands/agent-canvas` (npm)
- Documentação oficial: https://docs.openhands.dev/openhands/usage/agent-canvas/backends

Todo o mérito da plataforma — Agent Server, Automation Server, frontend Canvas e protocolo ACP — é do projeto original e de sua comunidade. A WUXIA-Ops contribui com adaptação, documentação em pt-BR e receitas de implantação para o nosso contexto.

## Pacote oficial ou clonar esta adaptação?

| | Pacote oficial (`@openhands/agent-canvas`) | Clonar `wuxia_openhands_canvas` |
| --- | --- | --- |
| Instalação | `npm install -g @openhands/agent-canvas` e `agent-canvas` | `git clone` + build a partir do código-fonte |
| Atualizações | Automáticas a cada release oficial | Manuais, via merge do upstream |
| Customização | Configuração e backends | Código, interface e comportamento |
| Indicado para | Usar a plataforma no dia a dia | Estudar, adaptar e contribuir |
| Suporte | Comunidade OpenHands | WUXIA-Ops + comunidade OpenHands |

**Recomendação WUXIA-Ops:** para operar agentes, use o pacote oficial (ou a imagem Docker oficial `ghcr.io/openhands/agent-canvas`). Clone esta adaptação quando o objetivo for desenvolver, auditar ou personalizar a plataforma.

## Guias desta pasta

1. [Setup no Windows 11](windows-setup.md) — roteiro completo com isolamento em `C:\01_PROJETOS\DEV\wuxia_openhands_canvas` e workspace em `C:\01_PROJETOS\DEV\openhands-workspace`.
2. [Deploy em Docker Swarm + Portainer](swarm-portainer.md) — arquitetura self-hosted com Traefik e PostgreSQL (pgvector).

## Regras da casa

- Nenhuma API key, token, senha ou endpoint privado real nesta documentação — apenas placeholders como `<SUA_API_KEY>` e `<SEU_ENDPOINT_9ROUTER>`.
- Segredos vivem no ambiente de execução (variáveis de ambiente, Docker secrets), nunca no repositório.
- Mudanças de documentação da WUXIA-Ops acontecem somente dentro de `docs/wuxiaops/`.
