---
name: databricks-notebook-refactor
description: >-
  Refatora notebooks Databricks monolíticos em arquitetura modular (Thin Notebook + Modular Core),
  extraindo transformações PySpark puras para src/ e queries para src/sql/, removendo %pip soltos
  e isolando I/O para viabilizar testes unitários e CI/CD.
  Use when refactoring Databricks notebooks, extracting reusable Python modules or SQL files from
  notebooks, decoupling Spark I/O from business logic, or migrating notebook-heavy projects to
  production-ready structures.
---

# Databricks Notebook Refactor Skill

Esta skill atua como **Engenheiro de Software Especialista em Refatoração para Databricks**. Seu objetivo é transformar notebooks monolíticos e exploratórios em código modular, reutilizável e testável, aplicando o padrão **Thin Notebook + Modular Core** e **Functional Core, Imperative Shell (FCIS)** de forma incremental e segura.

---

## 1. Overview & When to Use

### Quando Acionar Esta Skill:
- Ao migrar notebooks exploratórios ou legados para pipelines produtivos versionados no Git.
- Quando um notebook mistura configuração (`%pip`), leitura (`spark.read`), regras de negócio complexas, escrita (`.write`) e gráficos (`display()`) no mesmo arquivo.
- Quando funções ou queries dentro de um notebook precisam ser reutilizadas ou cobertas por testes unitários (`pytest`).
- Quando o usuário solicitar: *"refatore este notebook"*, *"modularize este código Databricks"*, *"extraia a lógica para Python/SQL"*, *"prepare este notebook para testes"*.

### Escopo e Responsabilidade Única:
- **Abrangência:** Decomposição de responsabilidades, extração de funções puras em `src/`, extração de consultas para `src/sql/`, limpeza de dependências (`requirements.txt` / `pyproject.toml`) e redução do notebook a uma camada fina de orquestração e visualização.
- **Limites:**
  - Se detectar credenciais ou tokens literais no notebook, **pare e acione `databricks-security-secrets`** antes de prosseguir.
  - Esta skill **não** escreve a suíte completa de testes (delegar para `databricks-tdd-testing`) e **não** executa deploy de infraestrutura (delegar para `databricks-dabs-deploy`).

---

## 2. Process (Step-by-Step Workflow)

Execute a refatoração de forma **incremental** (um módulo ou consulta por vez), mantendo o comportamento funcional equivalente e garantindo que o pipeline não quebre durante a transição.

```
[1. Branch & Inventário] ──► [2. Mapa I/O vs. Lógica] ──► [3. Extrair Core Python (src/)]
                                                                       │
[6. Verification Gate]   ◄── [5. Thin Notebook & Deps] ◄── [4. Extrair Queries (src/sql/)]
```

### Passo 1: Preparação de Branch e Inventário do Notebook
1. Confirme que as alterações estão sendo feitas em uma **feature branch** (estratégia *trunk-based*), nunca diretamente na `main`.
2. Mapeie todas as células do notebook classificando cada bloco em uma de quatro categorias:
   - **Configuração e Dependências:** `%pip install`, imports, `dbutils.widgets`.
   - **I/O (Imperative Shell):** `spark.read`, `spark.table()`, `.write`, `saveAsTable()`, `MERGE INTO`.
   - **Lógica de Domínio (Functional Core):** Transformações DataFrame, cálculos de KPIs, filtros de negócio, regras SQL.
   - **Exploração/Visualização:** `display()`, `.show()`, `print()`, gráficos.

### Passo 2: Desacoplamento de I/O e Estado (Functional Core, Imperative Shell)
1. **Separe leitura/escrita das transformações:** Nenhuma função de regra de negócio pode conter `spark.read`, `spark.table()`, `.write` ou chamadas diretas a `dbutils`.
2. **Assinatura pura:** Toda função extraída deve receber DataFrames (e parâmetros primitivos como strings/datas) como entrada e retornar um DataFrame transformado como saída.
3. **Elimine estado implícito:** Substitua referências globais a `spark` ou widgets dentro de funções de transformação por parâmetros explícitos.
4. **Higiene de Driver:** Identifique e substitua chamadas `.collect()` ou `.toPandas()` em dados não agregados por operações nativas distribuídas do PySpark.

### Passo 3: Extração do Core Python para `src/`
1. Crie ou organize a estrutura modular na raiz do repositório:
   ```text
   projeto/
   ├── src/
   │   ├── <dominio>/
   │   │   ├── __init__.py
   │   │   ├── transforms.py     # Funções puras de transformação (sem I/O)
   │   │   └── io.py             # Adaptadores de leitura/escrita (opcional)
   │   └── sql/
   │       └── <consulta>.sql    # Queries analíticas e merges parametrizados
   ├── notebooks/
   │   └── <notebook_fino>.py    # Camada fina de orquestração/visualização
   └── requirements.txt          # ou pyproject.toml
   ```
2. Mova as funções puras de transformação para `src/<dominio>/transforms.py` com **type hints** e **docstrings** descrevendo entradas, saídas e regras de negócio.
3. Garanta que todos os nomes de tabelas nos adaptadores de I/O usem **3 níveis do Unity Catalog** (`catalog.schema.table`).

### Passo 4: Extração de Queries SQL Inline para `src/sql/`
1. Identifique blocos `spark.sql("""...""")` longos ou células `%sql` com regras de negócio dentro do notebook.
2. Extraia cada consulta para um arquivo `.sql` dedicado em `src/sql/`.
3. Substitua nomes fixos de ambiente (*hardcoded*) por parâmetros nomeados (`:catalog`, `:schema` ou placeholders padronizados) para suportar execução em *dev*, *staging* e *prod*.

### Passo 5: Redução do Notebook ("Thin Notebook") e Limpeza de Dependências
1. **Remova `%pip install` soltos:** Mova todas as bibliotecas externas declaradas no notebook para `requirements.txt` ou `pyproject.toml` na raiz do projeto.
2. **Isole `dbutils.widgets`:** Se o notebook ainda for usado interativamente, mantenha `dbutils.widgets.get(...)` **exclusivamente na célula inicial de entrada**, passando os valores limpos como argumentos para as funções importadas de `src/`.
3. **Limpe código morto e debug produtivo:** Remova células comentadas, variáveis não utilizadas e comandos `display()`/`show()` se o notebook for orquestrado por um Job automatizado (mantenha `display()` apenas se o uso principal for exploração visual interativa).
4. Habilite recarregamento automático no topo de notebooks interativos quando útil durante o desenvolvimento:
   ```python
   %load_ext autoreload
   %autoreload 2
   ```

### Passo 6: Verificação de Equivalência e Qualidade
1. Garanta que o notebook refatorado importa corretamente os módulos de `src/` sem erros de `ImportError` ou referência circular.
2. Valide que as funções extraídas não possuem efeitos colaterais de I/O e estão prontas para receber testes unitários em `tests/`.

---

## 3. Code Patterns (Antes & Depois)

### Antes (Notebook Monolítico — Anti-Padrão):
```python
# Célula 1
%pip install pandas==2.1.0

# Célula 2: Mistura I/O, regra de negócio, widget acoplado e collect no driver
catalog = dbutils.widgets.get("catalog")
df = spark.table("silver.orders")  # 2 níveis (errado) + I/O acoplado
df_filtered = df.filter("status = 'APPROVED'")
pdf = df_filtered.toPandas()       # Risco de OOM no driver
pdf["net_value"] = pdf["amount"] * 0.9
spark.createDataFrame(pdf).write.mode("overwrite").saveAsTable(f"{catalog}.gold.orders_net")
display(df_filtered)
```

### Depois (Thin Notebook + Modular Core):

**`src/sales/transforms.py` (Functional Core — 100% testável com `pytest`):**
```python
from pyspark.sql import DataFrame
from pyspark.sql import functions as F


def calculate_approved_net_orders(orders_df: DataFrame, discount_factor: float = 0.9) -> DataFrame:
    """Filtra pedidos aprovados e calcula o valor líquido de forma distribuída."""
    return (
        orders_df
        .filter(F.col("status") == F.lit("APPROVED"))
        .withColumn("net_value", F.col("amount") * F.lit(discount_factor))
    )
```

**`notebooks/process_orders.py` (Imperative Shell / Thin Layer):**
```python
# Célula 1: Orquestração de parâmetros (único ponto com dbutils)
dbutils.widgets.text("catalog", "corp_dev")
catalog = dbutils.widgets.get("catalog")

# Célula 2: Leitura (3 níveis) -> Transformação Pura -> Escrita
from src.sales.transforms import calculate_approved_net_orders

raw_orders_df = spark.table(f"{catalog}.silver.orders")
net_orders_df = calculate_approved_net_orders(raw_orders_df)

net_orders_df.write.mode("overwrite").saveAsTable(f"{catalog}.gold.orders_net")
```

---

## 4. Anti-Rationalizations (Red Flags & Contra-Regras)

| Desculpa Típica do Agente ("Red Flag") | Contra-Regra Inegociável |
|---|---|
| *"Vou extrair para `src/`, mas deixar `spark.table()` dentro da função para ficar mais prático."* | **INACEITÁVEL.** Isso mantém o acoplamento com o catálogo e impede testes unitários sem cluster. A função em `src/` deve receber um `DataFrame` pronto e retornar um `DataFrame`. |
| *"O notebook só tem 80 linhas, não vale a pena mover a lógica para `src/`."* | **INACEITÁVEL.** Mesmo notebooks curtos com regras de negócio precisam de modularização para permitir reuso e testes automatizados em CI/CD. |
| *"Vou deixar o `%pip install` comentado no notebook caso alguém rode manualmente."* | **INACEITÁVEL.** Dependências devem estar centralizadas em `requirements.txt` ou `pyproject.toml`. Comandos `%pip` em produção quebram reprodutibilidade. |
| *"Vou refatorar todo o projeto de 15 notebooks de uma vez só antes de testar."* | **INACEITÁVEL.** Refatore incrementalmente (um módulo ou query por vez), validando cada extração antes de avançar para a próxima. |
| *"Deixei `dbutils.widgets.get()` dentro do arquivo `src/transforms.py` para ler parâmetros globais."* | **INACEITÁVEL.** `dbutils` só existe no runtime do Databricks. Importar ou chamar `dbutils` dentro de `src/` quebra a execução local de testes unitários e linters. |

---

## 5. Verification & Output Gate

Antes de declarar a refatoração concluída, o agente **deve executar** as verificações determinísticas abaixo no terminal e confirmar saída limpa (`exit code 0`):

### 1. Verificação de Sintaxe e Qualidade Estática (`ruff`):
```bash
# Verifica erros de sintaxe, imports não usados e formatação nos módulos extraídos:
ruff check src/
```

### 2. Verificação de Ausência de Anti-Padrões no `src/`:
```bash
# Garante que não restou I/O, dbutils, %pip ou .toPandas() dentro das funções puras de transformação:
rg -n "(spark\.read|\.write\.|saveAsTable|dbutils\.|%pip|\.collect\(|\.toPandas\()" src/
# Resultado esperado: nenhuma ocorrência dentro dos módulos de transformação pura.
```

### 3. Verificação de Estrutura de Entregáveis:
- [ ] Lógica de negócio extraída para `src/` em funções puras (sem I/O nem `dbutils`).
- [ ] Queries SQL longas extraídas para `src/sql/` com parametrização de ambiente.
- [ ] Dependências declaradas em `requirements.txt` ou `pyproject.toml` (zero `%pip` no código produtivo).
- [ ] Notebook reduzido à orquestração fina e referências de tabela com 3 níveis (`catalog.schema.table`).
- [ ] `ruff check src/` executado com sucesso (`exit code 0`).
