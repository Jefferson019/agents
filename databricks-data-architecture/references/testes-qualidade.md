# Testes de qualidade do modelo dimensional

O Delta **não impõe** PK nem FK, então estas consultas são a garantia real de integridade.

- Cada teste deve retornar **zero linhas**, salvo indicação em contrário.
- Agende os testes como task de validação após a carga, no mesmo job (veja `databricks-dabs-deploy`). Se algum retornar linhas, a task deve falhar.
- Os testes 1 e 4 sustentam as constraints `RELY`. Se eles falharem, as otimizações do otimizador podem produzir **resultados incorretos**.

```sql
USE CATALOG IDENTIFIER(:catalog);

-- 1) Unicidade do grão da fato
SELECT order_id, item_seq, count(*) AS n
FROM gold_vendas.fact_sales_items
GROUP BY order_id, item_seq
HAVING count(*) > 1;

-- 2) Órfãos: FK da fato sem correspondência na dimensão (repetir para cada FK)
SELECT f.customer_sk, count(*) AS n
FROM gold_vendas.fact_sales_items f
LEFT ANTI JOIN gold_comum.dim_customer d ON f.customer_sk = d.customer_sk
GROUP BY f.customer_sk;

-- 3) Sentinela presente (deve retornar 1)
SELECT count(*) AS sentinela FROM gold_comum.dim_customer WHERE customer_sk = -1;

-- 4a) SCD2: exatamente uma versão vigente por chave natural
SELECT customer_id, count(*) AS vigentes
FROM gold_comum.dim_customer
WHERE is_current
GROUP BY customer_id
HAVING count(*) <> 1;

-- 4b) SCD2: intervalos de vigência sem sobreposição
SELECT a.customer_id, a.customer_sk, b.customer_sk
FROM gold_comum.dim_customer a
JOIN gold_comum.dim_customer b
  ON a.customer_id = b.customer_id
 AND a.customer_sk < b.customer_sk
 AND a.valid_from < b.valid_to
 AND b.valid_from < a.valid_to;

-- 4c) Unicidade da surrogate key (sustenta a PK RELY)
SELECT customer_sk, count(*) FROM gold_comum.dim_customer GROUP BY customer_sk HAVING count(*) > 1;

-- 5) Fan-out: a OBT deve ter a mesma contagem que a fato (deve retornar 0 linhas)
SELECT f.n AS linhas_fato, o.n AS linhas_obt
FROM (SELECT count(*) AS n FROM gold_vendas.fact_sales_items) f
CROSS JOIN (SELECT count(*) AS n FROM gold_vendas.obt_sales_analytics) o
WHERE f.n <> o.n;

-- 6) Proporção de sentinela na fato (monitorar; acima do limite combinado indica falha de lookup)
SELECT
    avg(CASE WHEN customer_sk = -1 THEN 1.0 ELSE 0 END) AS pct_cliente_desconhecido,
    avg(CASE WHEN product_sk  = -1 THEN 1.0 ELSE 0 END) AS pct_produto_desconhecido
FROM gold_vendas.fact_sales_items
WHERE order_date >= current_date() - INTERVAL 7 DAYS;
```

**Falha em Python** (task de validação):

```python
falhas = spark.sql("<consulta do teste>").count()
if falhas > 0:
    raise AssertionError(f"Teste de qualidade falhou: {falhas} linhas")
```
