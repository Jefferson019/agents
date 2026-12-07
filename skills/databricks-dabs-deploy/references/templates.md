# Templates: databricks.yml, recurso de job e CI/CD

Referências do `SKILL.md`: a estrutura vem dos Passos 1 a 3, e a esteira do Passo 6.

## Template do bundle

### `databricks.yml`

```yaml
bundle:
  name: medallion_vendas

include:
  - resources/*.yml

# Opcional: empacota src/ como wheel (requer pyproject.toml)
artifacts:
  default:
    type: whl
    path: .
    build: uv build --wheel

variables:
  catalog:
    description: Catálogo do Unity Catalog do ambiente
  schema:
    description: Schema de destino das tabelas
    default: vendas
  notification_email:
    description: Destino dos alertas de falha
    default: dados-alertas@empresa.com

targets:
  dev:
    default: true
    mode: development
    workspace:
      host: https://<workspace-dev>.cloud.databricks.com
    variables:
      catalog: corp_dev
      schema: dev_${workspace.current_user.short_name}

  staging:
    mode: production
    workspace:
      host: https://<workspace-staging>.cloud.databricks.com
    presets:
      trigger_pause_status: PAUSED
    variables:
      catalog: corp_staging
    run_as:
      service_principal_name: "<application-id-sp-staging>"

  prod:
    mode: production
    workspace:
      host: https://<workspace-prod>.cloud.databricks.com
    git:
      branch: main
    variables:
      catalog: corp_prod
    run_as:
      service_principal_name: "<application-id-sp-prod>"
    permissions:
      - level: CAN_MANAGE
        group_name: data_engineering_admins
      - level: CAN_VIEW
        group_name: data_analysts
```

### `resources/medallion_etl.job.yml`

```yaml
resources:
  jobs:
    medallion_etl_job:
      name: Pipeline Medallion Vendas

      tags:
        environment: ${bundle.target}
        project: medallion_vendas
        team: data_engineering
        criticality: tier_1

      schedule:
        quartz_cron_expression: "0 0 4 * * ?"
        timezone_id: America/Sao_Paulo
        pause_status: UNPAUSED        # dev: pausado pelo mode; staging: pausado pelo preset

      email_notifications:
        on_failure:
          - ${var.notification_email}

      tasks:
        - task_key: run_etl
          environment_key: serverless_env
          spark_python_task:
            python_file: ../src/main.py
            parameters:
              - --catalog
              - ${var.catalog}
              - --schema
              - ${var.schema}

      environments:
        - environment_key: serverless_env
          spec:
            environment_version: "2"   # em versões antigas do CLI/API o campo era `client`
            dependencies:
              - ../dist/*.whl          # wheel gerado em `artifacts`; ou pacotes pinados, ex.: requests==2.32.3
```

---

## CI/CD de referência (GitHub Actions + OIDC)

Pré-requisitos:
- service principals de staging e prod com **federation policy** para o repositório e o environment do GitHub. Sem client secret.
- **Environments** `staging` e `prod` no GitHub, com *required reviewers* em `prod`.
- Variáveis `DATABRICKS_HOST` e `DATABRICKS_CLIENT_ID` definidas em cada environment.

```yaml
# .github/workflows/bundle.yml
name: databricks-bundle

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write      # necessário para o OIDC
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    environment: staging
    env:
      DATABRICKS_AUTH_TYPE: github-oidc
      DATABRICKS_HOST: ${{ vars.DATABRICKS_HOST }}
      DATABRICKS_CLIENT_ID: ${{ vars.DATABRICKS_CLIENT_ID }}
    steps:
      - uses: actions/checkout@v4
      - uses: databricks/setup-cli@main        # fixe uma tag ou SHA conforme a política do time
      - run: pip install pytest && pytest tests/
      - run: databricks bundle validate -t staging

  deploy-staging:
    if: github.event_name == 'push'
    needs: validate
    runs-on: ubuntu-latest
    environment: staging
    env:
      DATABRICKS_AUTH_TYPE: github-oidc
      DATABRICKS_HOST: ${{ vars.DATABRICKS_HOST }}
      DATABRICKS_CLIENT_ID: ${{ vars.DATABRICKS_CLIENT_ID }}
    steps:
      - uses: actions/checkout@v4
      - uses: databricks/setup-cli@main
      - run: databricks bundle deploy -t staging

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: prod                         # aprovação manual via required reviewers
    env:
      DATABRICKS_AUTH_TYPE: github-oidc
      DATABRICKS_HOST: ${{ vars.DATABRICKS_HOST }}
      DATABRICKS_CLIENT_ID: ${{ vars.DATABRICKS_CLIENT_ID }}
    steps:
      - uses: actions/checkout@v4
      - uses: databricks/setup-cli@main
      - run: databricks bundle validate -t prod
      - run: databricks bundle deploy -t prod
```

Sem OIDC, use OAuth M2M: `DATABRICKS_CLIENT_SECRET` como *secret* do environment. Nunca use PAT pessoal. No Azure DevOps e no GitLab, a estrutura é a mesma: validate no PR, deploy de staging no merge e deploy de prod com aprovação manual.
