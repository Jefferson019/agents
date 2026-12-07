---
name: databricks-data-architecture
description: >-
  Projeta e revisa modelos de dados analíticos da camada Gold no
  Databricks/Delta Lake: escolha entre Star Schema (Kimball), One Big Table
  (OBT) e Metric Views, declaração de grão, matriz de barramento, dimensões
  conformadas e SCD, e DDLs executáveis com surrogate keys, constraints PK/FK,
  Liquid Clustering e comentários no Unity Catalog. Use ao modelar a Gold,
  decidir entre star schema e OBT, definir o grão de uma fato, criar DDL de
  dimensão ou fato, modelar SCD tipo 2 ou revisar um modelo dimensional
  existente — por exemplo "modele esta tabela na Gold", "star schema ou OBT?",
  "crie o DDL desta dimensão". Use when designing or reviewing Gold data marts,
  dimensional models, fact grains, SCDs, or Delta Lake DDLs.
---

# Databricks Data Architecture (Camada Gold)

Esta skill atua como **Arquiteto de Dados e Engenheiro Analítico especialista em Databricks**. Ela conduz a concepção lógica e a implementação física da camada Gold com:

- modelagem dimensional rigorosa (Kimball);
- aderência ao **Unity Catalog**;
- DDLs **executáveis**, com Delta Lake e Liquid Clustering;
- semântica explícita (comentários, PK/FK) para BI e Databricks Genie.

**Dois modos de uso:**
- **Projetar:** um modelo novo a partir de um processo de negócio. Siga o processo completo (seção 4).
- **Revisar:** um modelo ou DDL existente. Aplique o checklist da seção 7 item a item e entregue as correções em DDL (seção 6).

---

## 1. Quando usar e escopo

**Acionar em:**
- Modelar uma nova área de negócio na Gold.
- Decidir entre **Star Schema**, **OBT** e **Metric View**.
- Declarar o grão de uma fato, projetar dimensões conformadas e SCD (tipos 1 e 2).
- Gerar ou revisar DDLs de dimensões, fatos, bridges e views de consumo.
- Preparar a camada semântica para BI (Power BI, Tableau) e Text-to-SQL (Genie).

**Divisão com outras skills:**
- **`databricks-audit-rules`**: qualidade do *código* dos pipelines que carregam o modelo.
- **`databricks-dabs-deploy`**: empacotamento e deploy dos jobs e pipelines que executam os DDLs e as cargas.
- **`databricks-security-secrets`**: credenciais de fontes externas.
- **Fora de escopo:** ingestão Bronze e limpeza Silver. Esta skill assume a Silver como origem.

---

## 2. Convenções (alinhadas às demais skills)

| Elemento | Convenção | Exemplo |
|---|---|---|
| Catálogo | **Por ambiente**, sempre parametrizado (variável do bundle, widget, parâmetro de job) | `corp_dev`, `corp_prod` → `:catalog` |
| Schema | `gold_<domínio>`; dimensões conformadas em `gold_comum` | `gold_vendas`, `gold_comum` |
| Tabelas | `dim_`, `fact_`, `bridge_`, `obt_` (MV de consumo), `metrics_` (Metric View) | `gold_vendas.fact_sales_items` |
| Surrogate key | `<entidade>_sk` | `customer_sk` |
| Chave natural | `<entidade>_id` | `customer_id` |

**Nomes nos DDLs:**
- Os DDLs começam com `USE CATALOG IDENTIFIER(:catalog);` e referenciam as tabelas com 2 níveis (`schema.tabela`). Esse padrão é aceito pela regra UC-01 da `databricks-audit-rules` e evita catálogo fixo (UC-02).
- **Nunca** escreva o nome do catálogo de um ambiente (`corp_prod.`) dentro do DDL.

---

## 3. Matriz de decisão: Star Schema vs. OBT vs. Metric View

Não escolha a arquitetura sem critério. Avalie as respostas do levantamento (Passo 0) contra a matriz:

| Critério | Star Schema (base) | OBT (Materialized View) | Metric View (UC) |
|---|---|---|---|
| **Consumo** | BI com modelo relacional (Power BI, Tableau), análises transversais | Ferramentas sem suporte a joins, features de ML, extrações planas | KPIs governados com definição única, consumidos por BI, Genie e SQL |
| **Reuso de entidades** | Alto: dimensões conformadas entre processos | Baixo: um processo, uma visão autocontida | Alto: sobre o star schema |
| **Histórico (SCD2)** | Atualiza só a dimensão, sem reescrever a fato | Exige refresh da MV; precisa nomear atributo histórico vs. atual | Herda do star schema |
| **Custo** | Menor armazenamento; joins na leitura | Duplicação governada; scan mais simples | Sem materialização própria (calcula na consulta) |

**Sobre o Genie:** ele funciona bem com star schema quando há **comentários** e **PK/FK declarados**, porque usa os relacionamentos para montar os joins. A OBT ajuda em casos específicos, mas não é pré-requisito.

### Padrão híbrido recomendado

1. **Fundação:** star schema atômico, com dimensões conformadas em `gold_comum`.
2. **Métricas de negócio:** uma **Metric View** quando houver KPIs que precisam de definição única (receita líquida, ticket médio).
3. **Consumo plano:** uma **OBT como Materialized View** derivada do star schema, só quando houver um consumidor que exija tabela plana.
4. **Nunca** construa uma OBT direto da Silver/Bronze. Ela é sempre derivada do star schema.

---

## 4. Processo

```text
[0 Levantamento] → [1 Processo & grão] → [2 Matriz de barramento] → [3 Dimensões] → [4 Fatos]
                                                                                       │
[9 Entrega] ← [8 Testes de qualidade] ← [7 Padrão de carga] ← [6 Consumo] ← [5 Físico]┘
```

### Passo 0: Levantamento

Antes de modelar, obtenha as respostas abaixo do usuário ou do material fornecido. Se alguma resposta faltar, **não invente**: registre uma **premissa explícita** na seção "Premissas" da entrega.

1. **Perguntas de negócio:** quais 3 a 5 perguntas o modelo precisa responder?
2. **Consumidores:** BI (qual ferramenta), Genie, ML, extrações?
3. **Fonte:** tabelas Silver de origem, com chaves naturais e granularidade.
4. **Volume e latência:** linhas por dia ou mês, retenção, frequência de atualização (D-1, horária, near real-time).
5. **Histórico:** quais atributos mudam com o tempo e se o negócio precisa ver o valor **da época** do evento, o valor **atual**, ou os dois.
6. **Dimensões existentes:** o que já existe em `gold_comum` e deve ser reutilizado.

### Passo 1: Processo de negócio, tipo de fato e grão

1. **Processo:** o evento discreto que está sendo medido (faturamento de item, atendimento, liquidação).
2. **Tipo de fato:**

   | Tipo | Quando usar | Métricas típicas |
   |---|---|---|
   | **Transacional** | Um evento em um instante | Aditivas (valor, quantidade) |
   | **Snapshot periódico** | Estado em intervalos regulares (saldo diário, estoque mensal) | **Semi-aditivas**: não some no tempo; use último valor ou média |
   | **Snapshot acumulado** | Ciclo de vida com marcos (pedido → faturado → entregue) | Datas por marco e durações entre eles |
   | **Factless** | Registra ocorrência ou cobertura sem métrica (presença, elegibilidade) | `COUNT(*)` |

3. **Grão:** escreva uma sentença única e inequívoca do que **uma linha** representa.
   - *Exemplo:* "Uma linha representa um item faturado de um pedido."
   - **Regra de ouro:** nunca misture grãos na mesma fato, como totais de cabeçalho junto com itens. Grãos diferentes exigem fatos diferentes.
   - O grão vai no `COMMENT` da tabela e no cabeçalho do script.

### Passo 2: Matriz de barramento

Monte a matriz **processos × dimensões**. Cada dimensão usada por mais de um processo é **conformada**: fica em `gold_comum`, com uma única definição, e é reutilizada por todos os processos.

| Processo \ Dimensão | dim_date | dim_customer | dim_product | dim_store |
|---|:-:|:-:|:-:|:-:|
| Vendas (item) | ✅ | ✅ | ✅ | ✅ |
| Devoluções | ✅ | ✅ | ✅ | |
| Estoque (snapshot diário) | ✅ | | ✅ | ✅ |

### Passo 3: Dimensões

1. **Atributos:** responda *quem, o quê, onde, quando, por quê*. Prefira descrições legíveis a códigos, ou mantenha os dois.
2. **Surrogate key:** `BIGINT GENERATED BY DEFAULT AS IDENTITY (START WITH 1)`.
   - Use **`BY DEFAULT`**, e não `ALWAYS`, porque `ALWAYS` impede inserir o sentinela `-1` explicitamente.
   - Colunas identity **desabilitam escritas concorrentes** na tabela, e os valores **não são sequenciais**. Nunca dependa da ordem ou da continuidade das SKs.
   - **Exceção:** `dim_date` usa *smart key* `INT` no formato `YYYYMMDD`. É a exceção aceita de Kimball, porque é estável e legível.
3. **SCD:**
   - **Tipo 1:** sobrescreve o valor. Use para correções em que o passado não importa.
   - **Tipo 2:** histórico por vigência, com as colunas obrigatórias:
     - `valid_from TIMESTAMP NOT NULL`;
     - `valid_to TIMESTAMP NOT NULL` com `9999-12-31 23:59:59` para a versão vigente. Não use `NULL`, para simplificar os joins por intervalo `[valid_from, valid_to)`;
     - `is_current BOOLEAN NOT NULL`;
     - `row_hash STRING`: hash dos atributos rastreados, para detectar mudanças.
   - Documente no `COMMENT` de cada coluna se ela é SCD1 ou SCD2.
4. **Sentinela `-1`** (`'Não informado'`) em **todas** as dimensões, inserido via `MERGE` idempotente. Ele recebe as FKs nulas ou tardias da fato.
5. **Histórico vs. atual:** se o negócio precisa do valor atual de um atributo SCD2, ele é exposto na camada de consumo com sufixo `_current`. A versão da época fica com sufixo `_at_event` ou sem sufixo, conforme combinado e documentado.
6. **Relações N:N** (por exemplo, conta com vários titulares): use uma tabela `bridge_` com fator de ponderação quando houver alocação de métricas.

### Passo 4: Fatos

1. **Métricas:** declare a aditividade de cada uma (aditiva, semi-aditiva ou não aditiva). Métricas não aditivas, como preço unitário e percentuais, são armazenadas junto com os componentes aditivos que permitem recalculá-las.
2. **FKs:** `NOT NULL`, apontando para as SKs das dimensões. Na carga, use `COALESCE(sk, -1)` para resolver o sentinela.
3. **Dimensões degeneradas:** identificadores operacionais sem dimensão própria (número do pedido, nota fiscal).
4. **Chave da fato:** declare a combinação de colunas que identifica unicamente uma linha, ou seja, o grão. Ela vira a `PRIMARY KEY` informativa e é testada no Passo 8.
5. **Colunas de data:** mantenha `date_sk` (FK) e a data ou timestamp nativo (`order_date`, `order_timestamp`) para clustering e filtros.

### Passo 5: Design físico (Unity Catalog / Delta Lake)

1. **Nomes:** convenções da seção 2.
2. **Constraints:**
   - **`PRIMARY KEY ... RELY`** nas dimensões (SK) e na fato (chave do grão). O `RELY` permite ao otimizador eliminar joins e aplicar outras otimizações. Só declare `RELY` se a unicidade for **garantida pela carga e testada** (Passo 8).
   - **`FOREIGN KEY ... REFERENCES`** da fato para as dimensões. É informativa, porque o Delta não impõe FKs, mas expõe os relacionamentos para Catalog Explorer, BI e Genie.
   - **`CHECK`** para regras que o Delta **impõe** (`quantity > 0`, `valid_from < valid_to`).
3. **Liquid Clustering:**
   - É o padrão para tabelas novas. **Não use** `PARTITIONED BY` ou `ZORDER` em tabelas novas sem justificativa documentada.
   - **Fatos:** 1 a 4 colunas mais usadas em filtros e joins, normalmente a data do evento e 1 ou 2 FKs de alto uso.
   - **Dimensões grandes** (milhões de linhas): a chave natural. **Dimensões pequenas:** sem clustering, ou `CLUSTER BY AUTO`.
   - **`CLUSTER BY AUTO`:** com Predictive Optimization habilitado em tabelas gerenciadas, o Databricks escolhe e ajusta as chaves sozinho. É uma boa opção quando o padrão de consulta é desconhecido.
   - **Não** use colunas de baixa cardinalidade (booleanos, flags) como chave de clustering.
4. **Comentários:** `COMMENT` em **todas** as tabelas e colunas, com regra de cálculo, unidade, domínio de valores e tipo de SCD.
5. **Propriedades:**
   - `'delta.enableRowTracking' = 'true'` nas tabelas que alimentam Materialized Views, para permitir refresh incremental;
   - `'delta.feature.allowColumnDefaults' = 'supported'` **somente** se usar `DEFAULT` em colunas. Sem essa propriedade, o `CREATE` falha.

### Passo 6: Camada de consumo

- **Metric View:** para KPIs com definição única. Métricas, dimensões e joins são declarados em YAML sobre o star schema.
- **OBT como Materialized View:**
  - deriva do star schema com `LEFT JOIN` pelas SKs;
  - declara a estratégia de refresh (`SCHEDULE EVERY ...` ou `TRIGGER ON UPDATE`). Sem isso, a MV fica desatualizada;
  - exige SQL warehouse serverless/pro ou pipeline Lakeflow;
  - nomeia explicitamente os atributos SCD2 históricos e atuais (`segment_at_order`, `segment_current`).
- Se a MV não estiver disponível, use uma tabela derivada com carga controlada, documentando `Tipo de carga: full-refresh` no cabeçalho (regra DATA-03 da `audit-rules`).

### Passo 7: Padrão de carga

Os DDLs não bastam: entregue também o padrão de carga de cada tabela.
- **Dimensões SCD2:** `MERGE` com `row_hash`, que fecha a versão anterior e insere a nova. Alternativa: `AUTO CDC ... STORED AS SCD TYPE 2` em pipelines Lakeflow, que gerencia as colunas de vigência próprias (`__START_AT`/`__END_AT`). Nesse caso, adapte os nomes das colunas.
- **Fatos:** lookup das SKs SCD2 **por vigência**, com `event_ts >= valid_from AND event_ts < valid_to`, e `COALESCE(sk, -1)`. A carga é idempotente via `MERGE` pela chave do grão, ou `replaceWhere` por período.
- **`dim_date`:** gerada por `sequence()`, com `Tipo de carga: full-refresh`.

### Passo 8: Testes de qualidade

Entregue as consultas que validam o modelo. Todas devem retornar **zero linhas**, ou o valor esperado:
1. **Unicidade do grão:** duplicatas pela chave da fato.
2. **Órfãos:** SKs da fato sem correspondência na dimensão.
3. **Sentinela:** existência do `-1` em cada dimensão.
4. **SCD2:** exatamente uma versão vigente por chave natural, e intervalos sem sobreposição.
5. **Fan-out:** a contagem da OBT é igual à contagem da fato.

### Passo 9: Entrega

Gere a especificação no formato da seção 8, com os DDLs na ordem de execução: `gold_comum` (dimensões conformadas) → dimensões do domínio → bridges → fatos → constraints → consumo.

Os templates completos estão em [`references/templates-ddl.md`](references/templates-ddl.md), e as consultas de teste em [`references/testes-qualidade.md`](references/testes-qualidade.md).

---

## 5. Anti-racionalizações (o que NÃO tolerar)

| Argumento ("red flag") | Postura da skill |
|---|---|
| *"Vou usar `PARTITIONED BY (order_date)` porque sempre fizemos assim no Hive."* | **INACEITÁVEL em tabela nova sem justificativa.** O excesso de partições gera small files e engessa o layout. Use Liquid Clustering, que se adapta e pode ser alterado sem reescrever a tabela. |
| *"Posso criar a OBT direto da Silver, sem passar pelo star schema."* | **INACEITÁVEL.** Isso gera silos com regras de negócio divergentes e KPIs inconsistentes. A OBT é sempre derivada do star schema. |
| *"A chave do sistema de origem serve, não precisa de surrogate key."* | **INACEITÁVEL.** Chaves de origem mudam de tipo, são reutilizadas e quebram em migrações de sistema. Sem SK não há SCD2. |
| *"Não coloquei comentários, os nomes em inglês são autoexplicativos."* | **INACEITÁVEL.** Sem metadados, a governança no Unity Catalog e a compreensão do Genie ficam comprometidas. |
| *"Misturei o frete (total do pedido) com as linhas de item na mesma fato."* | **INACEITÁVEL.** Isso gera double counting no `SUM()`. Crie uma fato por grão, ou aloque o frete por item com regra documentada. |
| *"FK no Delta não é imposta, então não vale a pena declarar."* | **INACEITÁVEL.** PK/FK informativas alimentam o Genie, as ferramentas de BI e o otimizador (`RELY`). A integridade real é garantida pelos testes do Passo 8. |
| *"Usei `GENERATED ALWAYS AS IDENTITY` e insiro o -1 depois."* | **NÃO FUNCIONA.** O Delta rejeita valores explícitos em `ALWAYS`. Use `BY DEFAULT`. |
| *"A MV não precisa de agendamento, alguém roda o refresh."* | **INACEITÁVEL.** Declare `SCHEDULE` ou `TRIGGER ON UPDATE`, ou vincule o refresh a um job. |

---

## 6. Modo revisão

Ao receber um modelo ou DDL existente:
1. Identifique as fatos, as dimensões e o grão declarado (ou a ausência dele).
2. Aplique o checklist da seção 7 item a item, com evidência (arquivo:linha ou trecho).
3. Classifique cada problema com a escala da `databricks-audit-rules`: 🔴 Bloqueador (grão misto, fan-out, DDL que não executa) · 🟠 Alto · 🟡 Médio · 🔵 Sugestão.
4. Entregue o DDL corrigido (ou `ALTER TABLE`) para cada problema.

---

## 7. Checklist de prontidão

- [ ] Premissas do levantamento registradas (Passo 0)
- [ ] Grão declarado em sentença única para cada fato, no `COMMENT` e no cabeçalho
- [ ] Nenhuma fato mistura grãos; o tipo de fato está declarado
- [ ] Matriz de barramento entregue; dimensões conformadas em `gold_comum` e reutilizadas
- [ ] SKs `BIGINT GENERATED BY DEFAULT AS IDENTITY` (exceto `dim_date`, com smart key `YYYYMMDD`)
- [ ] Sentinela `-1` em todas as dimensões, via `MERGE` idempotente
- [ ] SCD2 com `valid_from`, `valid_to` (`9999-12-31`), `is_current` e `row_hash`
- [ ] FKs da fato `NOT NULL`, resolvidas com `COALESCE(sk, -1)` na carga
- [ ] `PRIMARY KEY ... RELY` e `FOREIGN KEY` declaradas; `CHECK` para regras de domínio
- [ ] Liquid Clustering adequado (nada de booleanos); sem `PARTITIONED BY` injustificado
- [ ] `COMMENT` em todas as tabelas e colunas
- [ ] Catálogo parametrizado (`USE CATALOG IDENTIFIER(:catalog)`); schema `gold_<domínio>`
- [ ] Consumo: Metric View e/ou OBT como MV com refresh declarado; atributos histórico e atual nomeados
- [ ] Padrão de carga entregue para cada tabela
- [ ] Testes de qualidade entregues (grão, órfãos, sentinela, SCD2, fan-out)

---

## 8. Formato de entrega

````markdown
### 📐 Especificação de Modelo de Dados — Gold <domínio>

**Contexto de negócio:** <processo e perguntas que o modelo responde>
**Consumidores:** <BI / Genie / ML>
**Decisão arquitetural:** Star Schema | Star + Metric View | Star + OBT (MV), com justificativa ligada à matriz da seção 3

#### Premissas
- <respostas que faltaram no levantamento e foram assumidas>

#### 1. Processos e grãos
| Fato | Tipo | Grão (1 linha = …) | Chave do grão | Volume estimado |
|---|---|---|---|---|

#### 2. Matriz de barramento
| Processo \ Dimensão | dim_date | … |
|---|:-:|:-:|

#### 3. Dimensões
| Dimensão | Schema | Conformada? | Chave natural | SCD1 | SCD2 |
|---|---|---|---|---|---|

#### 4. Métricas
| Fato | Métrica | Aditividade | Regra de cálculo |
|---|---|---|---|

#### 5. Layout físico
| Tabela | Clustering | PK / FK / CHECK | Justificativa |
|---|---|---|---|

#### 6. DDLs (ordem de execução)
```sql
USE CATALOG IDENTIFIER(:catalog);
-- gold_comum → dimensões do domínio → bridges → fatos → consumo
```

#### 7. Padrão de carga
<MERGE SCD2, lookup de SK por vigência, carga idempotente da fato>

#### 8. Testes de qualidade
```sql
-- grão, órfãos, sentinela, SCD2, fan-out
```

#### 9. Checklist
<checklist da seção 7 com ✅ / ❌ / N/A>

#### Decisões em aberto
- <pontos que dependem do negócio ou da arquitetura>
````
