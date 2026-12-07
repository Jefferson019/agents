# Receitas por agente: Unity Gateway

Detalhes da seção 4 do `SKILL.md`. Em todas, o caminho recomendado é `ug <agente>`; a configuração manual (PAT com escopo `ai-gateway`) é fallback. O rollback é sempre `ug revert` ou o `.bak`.

### 4.1 Claude Code (e Claude desktop)

**Via `ug`:**
```bash
ug claude                                  # no diretório do projeto; troque o modelo com /model
ug claude -- --permission-mode auto
```
- Arquivos usados: `~/.claude/ucode-settings.json` e `~/.claude.json`, além dos managed settings se o `--user` não tiver sido usado.
- `ug configure --agents claude` também cria e seleciona um perfil no **Claude desktop**.

**Manual:** faça merge em `~/.claude/settings.json`. Isso afeta o `claude` puro.
```json
{
  "env": {
    "ANTHROPIC_MODEL": "<catalog>.<schema>.<modelo-claude>",
    "ANTHROPIC_BASE_URL": "https://<workspace-host>/ai-gateway/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<databricks-pat>",
    "ANTHROPIC_CUSTOM_HEADERS": "x-databricks-use-coding-agent-mode: true",
    "CLAUDE_CODE_USE_GATEWAY": "1",
    "ENABLE_PROMPT_CACHING_1H": "1",
    "ENABLE_TOOL_SEARCH": "true"
  }
}
```
- O modelo precisa suportar a Anthropic Messages API: Claude ou um open-source compatível. GPT e gpt-oss não funcionam aqui.
- `ENABLE_PROMPT_CACHING_1H` e `ENABLE_TOOL_SEARCH` reduzem custo.
- Claude desktop manual:
  1. Help > Troubleshooting > Enable Developer Mode.
  2. Developer > Configure Third-Party Inference > Gateway, com a base URL `https://<workspace-host>/ai-gateway/anthropic` e o scope `ai-gateway`.
  3. Clique em Test connection.

**Problemas conhecidos:**
- Seletor de *effort* sumido no desktop (issue #1926): adicione `behavesAs` ao perfil em `~/Library/Application Support/Claude-3P/configLibrary/<id>.json`.
- No auto mode com modelos não Anthropic, o classificador do gateway gera custo extra.

### 4.2 Codex (e ChatGPT desktop)

**Via `ug`:** `ug codex` (ou `ug codex --full-auto`).
- Arquivos: `~/.codex/ucode.config.toml` e `~/.ucode/codex-model-catalog.json`.
- `ug configure --agents codex` também configura o ChatGPT desktop. No Windows, exige terminal elevado e Codex ≥ 0.156.0.

**Manual:** em `~/.codex/config.toml`, coloque `model` e `model_provider` **no topo**, antes de qualquer tabela.
```toml
model = "<catalog>.<schema>.<modelo>"
model_provider = "databricks"

[model_providers.databricks]
name = "Databricks"
base_url = "https://<workspace-host>/ai-gateway/codex/v1"
wire_api = "responses"
requires_openai_auth = false
supports_websockets = false
http_headers = { Authorization = "Bearer <databricks-pat>" }
```

**Problemas conhecidos:**
- Erro de WebSocket: falta `supports_websockets = false`.
- `--provider` "grudado" depois de usado (issue #602): rode `ug revert` e reconfigure.
- Smart routing pode pedir uma revisão única dos hooks em `/hooks`.

### 4.3 OpenCode

**Via `ug`:** `ug opencode`.
- O `ug` regenera `~/.ucode/opencode-xdg/opencode/opencode.json` e o plugin `ucode-auth.js` **a cada execução**, então não edite esse arquivo.
- Para ajustes persistentes (por exemplo, o contexto de ~1M que aparece como 200K, issue #905), use um `opencode.jsonc` ao lado dele.

**Manual:** faça merge em `~/.config/opencode/opencode.json`.
```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "databricks-anthropic": {
      "npm": "@ai-sdk/anthropic",
      "name": "Databricks (Anthropic)",
      "options": {
        "baseURL": "https://<workspace-host>/ai-gateway/anthropic/v1",
        "apiKey": "{env:DATABRICKS_TOKEN}",
        "headers": { "Authorization": "Bearer {env:DATABRICKS_TOKEN}" }
      },
      "models": {
        "<catalog>.<schema>.<modelo-claude>": { "name": "<modelo-claude>", "toolStreaming": false }
      }
    },
    "databricks-gemini": {
      "npm": "@ai-sdk/google",
      "options": {
        "baseURL": "https://<workspace-host>/ai-gateway/gemini/v1beta",
        "apiKey": "{env:DATABRICKS_TOKEN}"
      },
      "models": { "<catalog>.<schema>.<modelo-gemini>": {} }
    }
  },
  "mcp": {
    "databricks-sql": {
      "type": "remote",
      "url": "https://<workspace-host>/ai-gateway/mcp-services/system.ai.dbsql?o=<workspace-id>",
      "oauth": false,
      "headers": { "Authorization": "Bearer {env:DATABRICKS_TOKEN}" }
    }
  }
}
```
- `toolStreaming: false` é **obrigatório** em cada modelo.
- Modelos GPT via gateway no OpenCode **não têm receita oficial**. Uma hipótese não verificada é `@ai-sdk/openai-compatible` com `/ai-gateway/mlflow/v1`; teste antes de adotar.
- O `--provider` (BYOK ou assinatura) não é suportado (issue #608).

### 4.4 GitHub Copilot (CLI e VS Code)

**Via `ug`:**
- `ug copilot` exige o Copilot CLI ≥ 1.0.91. Rodar `copilot` puro não carrega os modelos do gateway.
- `ug configure --agents copilot` instala a extensão **Databricks Unity Gateway** no VS Code. Os modelos aparecem no grupo "Databricks" do Copilot Chat. Use `--no-vscode` para configurar só o CLI.
- Gemini e gpt-oss ficam excluídos.

**Manual (só CLI):**
```bash
export COPILOT_PROVIDER_TYPE="openai"
export COPILOT_PROVIDER_BASE_URL="https://<workspace-host>/ai-gateway/mlflow/v1"
export COPILOT_PROVIDER_BEARER_TOKEN="<databricks-pat>"
export COPILOT_MODEL="<catalog>.<schema>.<modelo>"
export COPILOT_OFFLINE="true"
copilot
```
- MCP: `~/.copilot/mcp-config.json`. Skills: `~/.agents/skills/`, recarregadas com `/skills reload`.
- **Problema conhecido:** modelos OpenAI retornam "Unknown parameter: 'snippy'" (issue #855).

### 4.5 Gemini CLI

**Via `ug`:** `ug gemini`. O `ug` usa um HOME isolado (`~/.ucode/.gemini-home/.gemini/settings.json`), então editar `~/.gemini` não afeta o `ug gemini`.

**Manual** (só funciona com versões < 0.45.0):
```bash
export GEMINI_MODEL="<catalog>.<schema>.<modelo-gemini>"
export GOOGLE_GEMINI_BASE_URL="https://<workspace-host>/ai-gateway/gemini"
export GEMINI_API_KEY_AUTH_MECHANISM="bearer"
export GEMINI_API_KEY="<databricks-pat>"
```
- Em `~/.gemini/settings.json`: `{"security":{"auth":{"selectedType":"gemini-api-key"}}}`.
- MCP: use `"httpUrl"` com o header Bearer.

### 4.6 Cursor

**IDE (manual):**
1. Vá em Settings > Models > API Keys > **Override OpenAI Base URL** e coloque `https://<workspace-host>/ai-gateway/cursor/v1`.
2. Coloque o `<databricks-pat>` em "OpenAI API Key".
3. Em **+ Add Custom Model**, adicione os nomes de três partes.
4. Teste no modo Ask (Cmd/Ctrl+L).

O override vale para a IDE inteira.

**MCP:** `ug mcp add --agents cursor` grava `~/.cursor/mcp.json`, usado pela IDE e pelo CLI. O `ug cursor` (Agent CLI) é **só MCP**: os modelos continuam cobrados na conta Cursor.

### 4.7 Pi

**Via `ug`:** `ug pi`. O Pi não tem cliente MCP.

**Manual:** em `~/.pi/agent/models.json`, crie um provider com:
- `"api": "anthropic-messages"`;
- `baseUrl` `https://<workspace-host>/ai-gateway/anthropic`;
- `"authHeader": true`;
- `"compat": {"supportsEagerToolInputStreaming": false}`.

Para GPT, use `openai-responses` com `/ai-gateway/codex/v1`. Para Gemini, use `google-generative-ai` com `/ai-gateway/gemini/v1beta`.

### 4.8 Clientes sem suporte oficial (Cline, Continue, Aider, Goose, Windsurf)

Não há `ug` nem doc oficial para eles. A receita genérica é **não oficial**:
- **Cliente compatível com OpenAI:** base URL `https://<workspace-host>/ai-gateway/mlflow/v1`, API key `<databricks-pat>` (escopo `ai-gateway`), modelo de três partes.
- **Cliente compatível com Anthropic:** base URL `https://<workspace-host>/ai-gateway/anthropic`.
- Para MCP, se o cliente suportar MCP remoto com header: URL `/ai-gateway/mcp-services/...` e `Authorization: Bearer`.
