# Setup no Windows 11 — wuxia_openhands_canvas

Roteiro completo para rodar o Agent Canvas no Windows 11 com isolamento de pastas no padrão WUXIA-Ops:

- Código/adaptação: `C:\01_PROJETOS\DEV\wuxia_openhands_canvas`
- Workspace dos agentes: `C:\01_PROJETOS\DEV\openhands-workspace`

> O caminho suportado pelo upstream no Windows é o **sandbox Docker** via Docker Desktop. Múltiplos sandboxes (um container por conversa) exigem WSL 2. Veja também o `README.windows.md` na raiz do repositório.

## Pré-requisitos

- Windows 11 atualizado
- Docker Desktop para Windows (com backend WSL 2), em execução
- Git para Windows
- Node.js 24 ou superior (apenas para o modo pacote oficial / código-fonte)
- PowerShell

Verificação rápida:

```powershell
docker --version
docker info
git --version
node --version
```

## 1. Criar a estrutura isolada

```powershell
New-Item -ItemType Directory -Force -Path `
  "C:\01_PROJETOS\DEV\wuxia_openhands_canvas", `
  "C:\01_PROJETOS\DEV\openhands-workspace" | Out-Null
```

O workspace é a única pasta de projetos que o agente enxerga. Não aponte o agente para a raiz do disco nem para pastas com credenciais.

## 2. Clonar a adaptação (opcional, para estudar/customizar)

```powershell
cd C:\01_PROJETOS\DEV
git clone https://github.com/websolutionseti/wuxia_openhands_canvas.git
cd wuxia_openhands_canvas
git checkout -b docs/wuxiaops-setup
```

Para apenas operar a plataforma, pule o clone e use a imagem Docker oficial do passo 3.

## 3. Subir com sandbox Docker (recomendado)

```powershell
docker pull ghcr.io/openhands/agent-canvas:<VERSAO>

$env:PROJECTS_PATH = "C:\01_PROJETOS\DEV\openhands-workspace"
New-Item -ItemType Directory -Force -Path $env:PROJECTS_PATH, (Join-Path $env:USERPROFILE ".openhands") | Out-Null

docker run -it --rm `
  -p 127.0.0.1:8000:8000 `
  -e AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true `
  -v "$($env:USERPROFILE)\.openhands:/home/openhands/.openhands" `
  -v "$($env:PROJECTS_PATH):/projects" `
  ghcr.io/openhands/agent-canvas:<VERSAO>
```

Notas:

- A porta é publicada **somente em `127.0.0.1`** — nada fica exposto na rede local ou na internet.
- `AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true` só é aceitável nesse cenário de loopback. Se publicar a porta em interface de rede, remova essa variável, defina `LOCAL_BACKEND_API_KEY=<SUA_API_KEY>` com valor forte e informe a chave na interface.
- Para recuperação automática após falha, troque `--rm` por `--restart unless-stopped` (ou use Docker Compose com `restart: unless-stopped`).
- Substitua `<VERSAO>` pela versão desejada da imagem; confira a versão atual no README do repositório.

Quando os logs mostrarem `All services started`, abra http://localhost:8000/canvas no navegador.

## 4. Alternativa: pacote oficial sem Docker (sem sandbox)

> Atenção: neste modo o agent server roda direto na máquina e o agente tem acesso total ao filesystem. Use apenas se entender o risco.

Requer Node.js 24+ e `uv`:

```powershell
npm install -g @openhands/agent-canvas
agent-canvas
```

Quando o resumo de inicialização mostrar `Main UI: http://localhost:8000/`, abra http://localhost:8000.

## 5. Múltiplos sandboxes (WSL 2)

Para um container por conversa, rode o Canvas dentro de uma distribuição Linux no WSL 2, com a integração do Docker Desktop ativada para essa distribuição, Node.js 24+ e `uv` instalados dentro do WSL, e `docker info` funcionando no shell Linux. O host Windows nativo não é suportado por esse runtime.

## 6. Configurar modelo e agentes

Na interface do Canvas, configure o provedor/modelo (bring-your-own-model) informando a chave apenas na tela de configurações ou por variável de ambiente do processo — nunca em arquivo versionado:

```powershell
$env:LOCAL_BACKEND_API_KEY = "<SUA_API_KEY>"
# Endpoint de roteamento, se aplicável:
$env:LLM_BASE_URL = "<SEU_ENDPOINT_9ROUTER>"
```

## 7. Parar e limpar

- `Ctrl+C` no terminal do `docker run` encerra o container (`--rm` remove o container ao sair).
- O estado (configurações, segredos e conversas) fica em `%USERPROFILE%\.openhands` e nos projetos do workspace — faça backup dessa pasta antes de qualquer limpeza.
- Para remover a imagem: `docker rmi ghcr.io/openhands/agent-canvas:<VERSAO>`.

## Checklist de segurança (Windows)

- [ ] Porta publicada apenas em `127.0.0.1:8000`
- [ ] Workspace limitado a `C:\01_PROJETOS\DEV\openhands-workspace`
- [ ] Nenhuma chave em arquivo do repositório (só placeholders `<SUA_API_KEY>`)
- [ ] Docker Desktop atualizado
- [ ] Backup de `%USERPROFILE%\.openhands` testado
