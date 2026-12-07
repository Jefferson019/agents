# Notebook operador de deploy (Opção B do Passo 6.1)

Notebook que implanta o bundle em `dev`/`staging` como service principal via OAuth M2M, com as credenciais lidas de um Secret Scope. **Nunca** use para prod. Os pré-requisitos estão no Passo 6.1 do `SKILL.md`.

```python
# Databricks notebook source
# =============================================================
# Finalidade : Operador de deploy de DABs (dev/staging). NUNCA prod.
# Identidade : Service principal via OAuth M2M (scope cicd-<target>)
# =============================================================

# COMMAND ----------

# MAGIC %sh
# MAGIC # Instala o Databricks CLI (fixe a versão conforme a política do time)
# MAGIC curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
# MAGIC databricks --version

# COMMAND ----------

import os
import subprocess

dbutils.widgets.dropdown("target", "dev", ["dev", "staging"])
dbutils.widgets.dropdown("acao", "validate", ["validate", "deploy", "run"])
target = dbutils.widgets.get("target")
acao = dbutils.widgets.get("acao")

# Trava de segurança: produção só via CI/CD
if target not in {"dev", "staging"}:
    raise ValueError(f"Target '{target}' não permitido neste notebook. Prod é exclusivo da esteira de CI/CD.")

# Raiz do bundle: este notebook fica em <raiz>/notebooks/ dentro da Git folder
ctx = dbutils.notebook.entry_point.getDbutils().notebook().getContext()
notebook_dir = os.path.dirname(ctx.notebookPath().get())
bundle_root = f"/Workspace{os.path.dirname(notebook_dir)}"   # ajuste se o notebook estiver em outro nível
assert os.path.exists(f"{bundle_root}/databricks.yml"), f"databricks.yml não encontrado em {bundle_root}"

# Autenticação OAuth M2M do service principal (sem PAT, sem token do contexto)
scope = f"cicd-{target}"
env = {
    **os.environ,
    "DATABRICKS_HOST": f"https://{spark.conf.get('spark.databricks.workspaceUrl')}",
    "DATABRICKS_AUTH_TYPE": "oauth-m2m",
    "DATABRICKS_CLIENT_ID": dbutils.secrets.get(scope, "sp-client-id"),
    "DATABRICKS_CLIENT_SECRET": dbutils.secrets.get(scope, "sp-client-secret"),
}
env.pop("DATABRICKS_TOKEN", None)   # evita conflito de métodos de autenticação

def bundle(*args: str) -> str:
    """Executa `databricks bundle ...` na raiz do bundle. Não imprime o env, que contém segredos."""
    cmd = ["databricks", "bundle", *args, "-t", target]
    r = subprocess.run(cmd, cwd=bundle_root, env=env, capture_output=True, text=True)
    print(f"$ {' '.join(cmd)}  (exit {r.returncode})\n{r.stdout}\n{r.stderr}")
    if r.returncode != 0:
        raise RuntimeError(f"Falha em: {' '.join(cmd)}")
    return r.stdout

# COMMAND ----------

# Validate sempre roda primeiro; deploy e run dependem dele
bundle("validate")

if acao in {"deploy", "run"}:
    bundle("deploy")

if acao == "run":
    bundle("run", "medallion_etl_job")
```
