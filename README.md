# agents

Coleção de **skills** (arquivos `SKILL.md`) para agentes de IA, voltadas ao ecossistema **Databricks** e ao uso governado de agentes de código. As instruções são escritas em português.

Cada skill é uma pasta dentro de [`skills/`](skills/) com um `SKILL.md`: um frontmatter YAML com `name` e `description`, seguido das instruções. Algumas pastas têm também `references/` com material de apoio. O agente lê a `description` para decidir quando acionar a skill e só carrega o resto quando precisa.

## Skills

### Engenharia e qualidade no Databricks

| Skill | Quando | Para quê |
|---|---|---|
| [`databricks-notebook-refactor`](skills/databricks-notebook-refactor/SKILL.md) | Durante o desenvolvimento | Refatora notebooks no padrão Thin Notebook + Modular Core: separa I/O de regra de negócio, extrai funções puras para `src/` e queries para `src/sql/`, consolida `%pip` e deixa o código testável. Não é o portão de produção. |
| [`databricks-audit-rules`](skills/databricks-audit-rules/SKILL.md) | Antes do commit, PR ou deploy | Audita notebooks, PySpark e SQL quanto a padrões de engenharia, governança no Unity Catalog, uso de memória no driver, credenciais e prontidão para DABs. Gera relatório com IDs de regra, severidade e veredito. |
| [`databricks-security-secrets`](skills/databricks-security-secrets/SKILL.md) | Quando há credencial exposta ou a configurar | Remedia credenciais expostas: revogação e rotação, Secret Scopes com ACLs, connections e service credentials do UC, OAuth/Service Principal e OIDC no CI/CD, limpeza do histórico Git. |
| [`databricks-dabs-deploy`](skills/databricks-dabs-deploy/SKILL.md) | Para empacotar e implantar | Cria, valida e implanta Databricks Asset Bundles: `databricks.yml`, targets dev/staging/prod com `run_as`, migração de jobs da UI para código e CI/CD com OIDC. |
| [`databricks-data-architecture`](skills/databricks-data-architecture/SKILL.md) | Ao modelar a camada Gold | Projeta e revisa modelos dimensionais: Star Schema, OBT e Metric Views, grão, matriz de barramento, SCD e DDLs com PK/FK, Liquid Clustering e comentários no UC. |

Fluxo típico:

```
databricks-notebook-refactor (desenvolvimento)
        └─► databricks-audit-rules (antes do commit/PR)
                ├─► databricks-security-secrets (se houver credencial)
                └─► databricks-dabs-deploy (produção)

databricks-data-architecture define o modelo da Gold que esses pipelines carregam.
```

### Agentes de código e Unity Gateway

| Skill | Para quem | Para quê |
|---|---|---|
| [`coding-agent-setup`](skills/coding-agent-setup/SKILL.md) | Qualquer usuário | Ponto de entrada. Ajuda a escolher o modo (pessoal, empresa ou assinatura via gateway), mostra o que cada assinatura permite em cada ferramenta (OpenCode, Claude Code, Codex, Copilot, Gemini CLI, Cursor, Pi), configura o uso pessoal e faz os modos conviverem na mesma máquina. |
| [`databricks-unity-gateway`](skills/databricks-unity-gateway/SKILL.md) | Desenvolvedor | Configura os agentes no Unity Gateway da Databricks com a CLI `ug`. Cobre pré-requisitos passo a passo, receitas por agente, modo assinatura, MCP e skills do UC, perfis analítico e web, verificação e troubleshooting. |
| [`databricks-unity-gateway-admin`](skills/databricks-unity-gateway-admin/SKILL.md) | Admin do workspace ou da conta | Libera e governa o gateway: previews, grants, provider services (BYOK e assinaturas), Agent configuration, budgets, políticas, auditoria em `system.ai_gateway.usage`, LGPD e separação entre públicos. |

Como as três se conectam:

```
coding-agent-setup ──modo pessoal──► resolve sozinha
        │
        └─modo empresa──► databricks-unity-gateway ──falta permissão──► databricks-unity-gateway-admin
```

> As skills de Unity Gateway foram verificadas em 2026-11-26, com `ug` 0.2.x. O CLI muda com frequência, então cada skill manda conferir os comandos com `--help` antes de aplicar.

## Instalação

**Claude Code**: copie as pastas desejadas de `skills/` para um destes locais.

```bash
# para todos os projetos do usuário
cp -r skills/databricks-audit-rules ~/.claude/skills/

# só para um projeto (versionado junto com ele)
mkdir -p .claude/skills && cp -r skills/databricks-audit-rules .claude/skills/

# todas as skills
cp -r skills/* ~/.claude/skills/
```

Copie a pasta inteira, não só o `SKILL.md`: as referências em `references/` são carregadas sob demanda.

**claude.ai / app Claude**: compacte a pasta da skill em `.zip` e envie pela área de Skills nas configurações.

**Outros agentes**: os que leem skills no formato `SKILL.md` em `~/.agents/skills/` (por exemplo GitHub Copilot CLI e Pi) aceitam as pastas como estão. Confira a documentação do seu agente.

> Evite instalar ao mesmo tempo skills de outra origem com o mesmo escopo (por exemplo, outra skill de modelagem star schema/OBT). Duas descrições parecidas fazem o agente escolher de forma imprevisível.

## Estrutura

```
skills/
└── <nome-da-skill>/
    ├── SKILL.md          # obrigatório: frontmatter (name, description) + instruções
    └── references/       # opcional: templates, exemplos e material carregado sob demanda
```

## Convenções para novas skills

- O arquivo se chama exatamente `SKILL.md`. Outro nome não é carregado pelos agentes.
- O nome da pasta é igual ao `name` do frontmatter, em kebab-case.
- A `description` diz **o que a skill faz e quando usá-la**, com frases que o usuário falaria, e aponta a skill vizinha quando houver risco de confusão. Uma versão curta em inglês ajuda o acionamento. Limite: 1024 caracteres.
- O `SKILL.md` fica abaixo de ~500 linhas. Templates longos, receitas detalhadas e exemplos vão para `references/`, com um link no `SKILL.md`.
- Cada skill tem um papel e uma fase claros. Regras ficam em uma skill só; as outras citam o ID da regra (por exemplo, MOD-01 da `databricks-audit-rules`) em vez de reescrevê-la.
- Como cada skill pode ser instalada sozinha, `references/` não aponta para arquivos de outra skill. Quando duas skills precisam do mesmo material, cada uma tem sua cópia, com um aviso no topo para manter as duas iguais (hoje: `padroes-segredos.md` em `databricks-audit-rules` e `databricks-security-secrets`).
- Nada de segredos: tokens, hosts e IDs reais nunca entram nas skills. Use placeholders como `<workspace-host>` e `<databricks-pat>`.
- Conteúdo que envelhece rápido (CLIs em versão 0.x, recursos Preview/Beta) leva a data de "Última verificação" e uma seção de fontes.
- Arquivos em LF (garantido pelo `.gitattributes`).
