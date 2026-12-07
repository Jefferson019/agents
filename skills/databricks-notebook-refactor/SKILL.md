---
name: databricks-notebook-refactor
description: >-
  Ajuda a refatorar notebooks Databricks durante o desenvolvimento, antes do
  commit: separa I/O de regra de negócio (Thin Notebook + Modular Core), extrai
  funções PySpark puras para src/ e queries para src/sql/, consolida %pip e
  deixa o código pronto para testes unitários. Use enquanto desenvolve ou
  modulariza um notebook, por exemplo "refatore este notebook", "extraia esta
  lógica para um módulo", "deixe isso testável", "organize este notebook". Use
  when refactoring or modularizing Databricks notebooks during development.
  Para validar o código antes do commit/PR, use databricks-audit-rules.
---

# Databricks Notebook Refactor

Esta skill atua como **par de desenvolvimento** para refatorar notebooks Databricks enquanto o código ainda está sendo escrito. O objetivo é transformar um notebook monolítico ou exploratório em código modular e testável, com o padrão **Thin Notebook + Modular Core** (*Functional Core, Imperative Shell*), de forma incremental e sem quebrar o que já funciona.

Ela **não** é o portão de produção. Quando a refatoração terminar e o código for para commit/PR, quem valida é a **`databricks-audit-rules`**.

---

## 1. Quando usar e escopo

**Acionar em:**
- Um notebook em desenvolvimento mistura `%pip`, leitura, regra de negócio, escrita e `display()` no mesmo lugar.
- Funções ou queries do notebook precisam ser reaproveitadas ou cobertas por testes (`pytest`).
- Pedidos como *"refatore este notebook"*, *"modularize este código"*, *"extraia a lógica para Python/SQL"*, *"deixe isso testável"*.

**Divisão com outras skills:**

```
databricks-notebook-refactor (enquanto desenvolve)
        └─► databricks-audit-rules (antes do commit/PR)
                ├─► databricks-security-secrets (se houver credencial)
                └─► databricks-dabs-deploy (empacotar e implantar)
```

- **`databricks-audit-rules`**: auditoria e veredito antes do commit, PR ou deploy. As regras citadas aqui (MOD-01, MEM-01, UC-01 etc.) são as dela. Esta skill **não** redefine as regras: ela produz código que passe nelas.
- **`databricks-security-secrets`**: se aparecer credencial literal no notebook, **pare** e indique essa skill antes de continuar. Não copie o valor para `src/`.
- **`databricks-dabs-deploy`**: jobs, targets e deploy.
- **Fora de escopo:** escrever a suíte completa de testes (aqui só se deixa o código testável e, se o usuário pedir, um teste de exemplo) e modelagem dimensional (`databricks-data-architecture`).

---

## 2. Princípios no desenvolvimento

- **Incremental:** um módulo ou uma query por vez. Depois de cada extração, o notebook continua rodando com o mesmo resultado.
- **Comportamento preservado:** refatorar não muda regra de negócio. Se encontrar um bug, aponte e pergunte antes de corrigir.
- **Exploração é permitida:** `display()`, `show()` e gráficos podem ficar no notebook enquanto ele estiver em desenvolvimento. Marque o cabeçalho com `Finalidade: exploratório`; a `databricks-audit-rules` rebaixa MOD-02 e MEM-01 para Sugestão nesse caso. A limpeza para produção acontece antes do commit (seção 6).
- **Trabalhe numa feature branch**, nunca direto na `main`.

---

## 3. Processo

```
[1 Inventário] → [2 Mapa I/O × lógica] → [3 Core Python em src/] → [4 Queries em src/sql/]
                                                                          │
              [6 Passar para a auditoria] ← [5 Notebook fino e dependências] ┘
```

### Passo 1: Inventário do notebook

Classifique cada célula em uma de quatro categorias:
- **Configuração e dependências:** `%pip install`, imports, `dbutils.widgets`.
- **I/O (shell imperativo):** `spark.read`, `spark.table()`, `.write`, `saveAsTable()`, `MERGE INTO`.
- **Lógica de domínio (núcleo funcional):** transformações de DataFrame, KPIs, filtros e regras de negócio.
- **Exploração e visualização:** `display()`, `.show()`, `print()`, gráficos.

Se encontrar credencial literal, pare aqui (seção 1).

### Passo 2: Separar I/O de lógica (resolve MOD-01)

1. Nenhuma função de regra de negócio contém `spark.read`, `spark.table()`, `.write` ou `dbutils`.
2. **Assinatura pura:** a função recebe DataFrames e parâmetros primitivos (strings, datas, números) e devolve um DataFrame.
3. **Sem estado implícito:** widgets, `spark` global e configurações viram parâmetros explícitos.
4. **Driver (evita MEM-01):** troque `.collect()` e `.toPandas()` sobre dados não agregados por operações distribuídas. Uma coleta de resultado já agregado e pequeno pode ficar no notebook.

### Passo 3: Extrair o núcleo Python para `src/`

1. Estrutura sugerida (adapte à que o projeto já tem):
   ```text
   projeto/
   ├── src/
   │   └── <dominio>/
   │       ├── __init__.py
   │       ├── transforms.py     # funções puras (sem I/O)
   │       └── io.py             # leitura/escrita (opcional)
   ├── src/sql/
   │   └── <consulta>.sql        # queries e MERGEs parametrizados
   ├── notebooks/
   │   └── <notebook>.py         # orquestração fina
   ├── tests/
   └── requirements.txt          # ou pyproject.toml
   ```
2. Mova as funções puras para `src/<dominio>/transforms.py`, com **type hints** e **docstring** (entradas, saída, regra de negócio).
3. **Nomes de tabela (UC-01/UC-02):** todo nome resolve de forma explícita e com catálogo parametrizado. Use `f"{catalog}.{schema}.tabela"` nos adaptadores de I/O, ou nomes de 2 níveis depois de um `USE CATALOG` parametrizado. Nunca deixe um catálogo de ambiente fixo (`corp_prod.`).
4. Para o notebook importar `src/` sem empacotar, adicione a raiz do repositório ao `sys.path` na primeira célula, ou use o wheel do projeto se ele já existir.

### Passo 4: Extrair queries para `src/sql/`

1. Identifique `spark.sql("""...""")` longos e células `%sql` com regra de negócio.
2. Mova cada uma para um `.sql` em `src/sql/`.
3. Troque nomes de ambiente fixos por parâmetros (`:catalog`, `:schema` ou `IDENTIFIER(:catalog || '.schema.tabela')`).

### Passo 5: Notebook fino e dependências

1. **`%pip` (CICD-02):** consolide numa única célula no topo, com versões fixadas (`==`), seguida de `dbutils.library.restartPython()`. Registre as mesmas dependências em `requirements.txt` ou `pyproject.toml`; a migração para o bundle fica com a `databricks-dabs-deploy`.
2. **Widgets:** `dbutils.widgets.get(...)` só na célula de entrada; os valores seguem como argumentos para as funções de `src/`.
3. **Cabeçalho (HDR-01):** inclua o cabeçalho de governança, com `Finalidade` e `Tipo de carga` (a `DATA-03` depende desse campo).
4. **Código morto:** remova células comentadas e variáveis sem uso. `display()` pode ficar enquanto o notebook for exploratório.
5. Durante o desenvolvimento interativo, o recarregamento automático ajuda:
   ```python
   %load_ext autoreload
   %autoreload 2
   ```

### Passo 6: Verificar e passar para a auditoria

1. O notebook importa os módulos de `src/` sem `ImportError` e produz o mesmo resultado de antes (compare contagens ou uma amostra).
2. Rode as verificações da seção 5.
3. Liste para o usuário o que ainda falta para produção: `display()` restante, `Finalidade: exploratório` a remover, dependências a levar para o bundle, testes a escrever.
4. Recomende rodar a **`databricks-audit-rules`** antes do commit/PR.

---

## 4. Antes e depois

### Antes (notebook monolítico)
```python
# Célula 1
%pip install pandas==2.1.0

# Célula 2: I/O, regra de negócio, widget e coleta no driver misturados
catalog = dbutils.widgets.get("catalog")
df = spark.table("silver.orders")      # depende do catálogo padrão (UC-01)
df_filtered = df.filter("status = 'APPROVED'")
pdf = df_filtered.toPandas()           # risco de OOM no driver (MEM-01)
pdf["net_value"] = pdf["amount"] * 0.9
spark.createDataFrame(pdf).write.mode("overwrite").saveAsTable(f"{catalog}.gold.orders_net")
display(df_filtered)
```

### Depois (Thin Notebook + Modular Core)

**`src/sales/transforms.py`** (núcleo funcional, testável com `pytest`):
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

**`notebooks/process_orders.py`** (orquestração fina):
```python
# Databricks notebook source
# =============================================================
# Autor/Time    : <time>
# Domínio       : Vendas
# Finalidade    : exploratório (em desenvolvimento) — pedidos aprovados com valor líquido
# Camada        : Silver -> Gold
# Destino       : ${catalog}.gold.orders_net
# Tipo de carga : full-refresh
# =============================================================

# COMMAND ----------

import os, sys
sys.path.append(os.path.abspath(".."))   # raiz do repositório, para importar src/

dbutils.widgets.text("catalog", "corp_dev")
catalog = dbutils.widgets.get("catalog")

# COMMAND ----------

from src.sales.transforms import calculate_approved_net_orders

raw_orders_df = spark.table(f"{catalog}.silver.orders")
net_orders_df = calculate_approved_net_orders(raw_orders_df)

# Full-refresh declarado no cabeçalho (DATA-03). Se a carga for incremental, use MERGE ou replaceWhere.
net_orders_df.write.mode("overwrite").saveAsTable(f"{catalog}.gold.orders_net")

# COMMAND ----------

display(net_orders_df)   # exploração; remover antes de produção (MOD-02)
```

---

## 5. Anti-racionalizações

| Argumento ("red flag") | Postura da skill |
|---|---|
| *"Vou extrair para `src/`, mas deixar `spark.table()` dentro da função para ficar mais prático."* | **INACEITÁVEL.** A função precisa receber um DataFrame pronto e devolver outro. Sem isso, não há teste sem cluster. |
| *"O notebook só tem 80 linhas, não vale mover a lógica para `src/`."* | **Depende.** Se tem regra de negócio que vai para produção ou precisa de teste, extraia. Se é só exploração descartável, não force. |
| *"Vou deixar `%pip install` em várias células, depois eu junto."* | **INACEITÁVEL.** Consolide no topo com versões fixadas já agora. Juntar depois é onde as versões se perdem. |
| *"Vou refatorar os 15 notebooks de uma vez e testar no fim."* | **INACEITÁVEL.** Um módulo ou query por vez, conferindo o resultado a cada extração. |
| *"Deixei `dbutils.widgets.get()` dentro de `src/transforms.py`."* | **INACEITÁVEL.** `dbutils` só existe no runtime do Databricks e quebra testes locais e linters. |
| *"Aproveitei a refatoração e corrigi a regra de cálculo."* | **NÃO sem combinar.** Refatoração preserva comportamento. Aponte o bug e pergunte. |
| *"Já refatorei, então está pronto para produção."* | **NÃO.** O portão é a `databricks-audit-rules`. |

---

## 6. Verificação antes de encerrar

Rode o que estiver disponível e mostre a saída. Se uma ferramenta não estiver instalada, diga isso e use a alternativa; não declare a verificação como feita.

1. **Sintaxe e imports:**
   ```bash
   ruff check src/                       # alternativa: python -m py_compile $(find src -name "*.py")
   ```
2. **I/O e `dbutils` fora das funções puras:**
   ```bash
   rg -n "spark\.read|spark\.table|\.write\.|saveAsTable|dbutils\.|%pip|\.collect\(|\.toPandas\(" src/
   # alternativa: grep -rnE "<mesmo padrão>" src/
   ```
   O esperado é nenhuma ocorrência em `transforms.py`. Ocorrências em `io.py` são normais.
3. **Checklist:**
   - [ ] Regra de negócio em funções puras em `src/` (sem I/O nem `dbutils`).
   - [ ] Queries longas em `src/sql/`, com catálogo parametrizado.
   - [ ] `%pip` consolidado no topo com versões fixadas, e as mesmas dependências em `requirements.txt`/`pyproject.toml`.
   - [ ] Nomes de tabela explícitos e parametrizados (UC-01/UC-02).
   - [ ] Cabeçalho com `Finalidade` e `Tipo de carga`.
   - [ ] Notebook roda e produz o mesmo resultado de antes.
   - [ ] Lista do que falta para produção entregue ao usuário, com a recomendação de rodar a `databricks-audit-rules`.
