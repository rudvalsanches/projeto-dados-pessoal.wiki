# 🧩 Fase C – Information Systems Architecture
> 📘 **TOGAF: Information Systems Architecture**  
> Esta fase descreve a **arquitetura lógica de aplicações e dados** do WalletWise: camadas do Lakehouse, integrações, contratos de dados, catálogos e padrões de modelagem.

---

## 🗺️ Visão Geral (Aplicações + Dados)

| Domínio | Componente | Função | Observações |
|---------|------------|--------|-------------|
| **Ingestão** | Lambda (Python) | Capturar arquivos CSV/JSON (S3), APIs externas (SELIC/CDI/FX) | Triggers S3 + agendador CloudWatch |
| **Integração RDS** | Glue JDBC Connection | Ler `users`, `budgets`, `categories_map` | Read-only, via Secrets Manager |
| **Processamento** | Glue Jobs (PySpark) | Bronze ➜ Silver ➜ Gold (ETL + enriquecimento) | Escrita parquet particionado |
| **Catálogo** | Glue Data Catalog | Tabelas e partições consultáveis | Integração nativa com Athena |
| **Consulta** | Athena | SQL em cima do S3 | Conexão Power BI ODBC |
| **ML** | Lambda / SageMaker | Previsão e anomalias | Outputs no `gold_enriched/` |
| **Visualização** | Power BI | Dashboards e KPIs | Acesso via Athena no driver AWS |

---

## 🧱 Medallion Architecture (S3)

| Camada | Objetivo | Formato | Local/Padrão | Particionamento |
|--------|----------|---------|--------------|-----------------|
| **Bronze** | Dados crus (sem alterações) | CSV/JSON | `s3://walletwise/bronze/<fonte>/` | `year=YYYY/month=MM/day=DD` |
| **Silver** | Dados limpos e padronizados | Parquet | `s3://walletwise/silver/<domínio>/` | `year=YYYY/month=MM` |
| **Gold** | Dados analíticos (KPIs) | Parquet | `s3://walletwise/gold/<marts>/` | `year=YYYY/month=MM` |
| **Gold Enriched** | Saída de ML | Parquet | `s3://walletwise/gold_enriched/<modelo>/` | `year=YYYY/month=MM` |

**Convenções de nome:**  
- Buckets/prefixos: `kebab-case`  
- Bancos/tabelas no Glue: `snake_case`  
- Colunas: `snake_case` (sem acentos)

---

## 🗃️ Modelos de Dados (principais tabelas)

### 1) `silver.transactions`
Transações padronizadas (multi-banco, multi-formato)

| Coluna | Tipo | Regra |
|--------|------|-------|
| `transaction_id` | string | hash(user_id,date,amount,description_raw,source_bank) |
| `user_id` | string | vindo do RDS (chave estrangeira) |
| `date` | date | normalizada para America/Sao_Paulo |
| `amount` | decimal(18,2) | negativo=gasto; positivo=receita |
| `currency` | string | BRL ou código ISO |
| `amount_brl` | decimal(18,2) | conversão por FX (API) |
| `description_raw` | string | origem do extrato |
| `category_pred` | string | heurística/regex inicial |
| `category_final` | string | mapeada via `categories_map` |
| `source_bank` | string | nubank/itau/... |
| `ingestion_ts` | timestamp | quando entrou na pipeline |

---

### 2) `silver.market_indicators`
Indicadores econômicos diários

| Coluna | Tipo | Regra |
|--------|------|-------|
| `date` | date | chave |
| `indicator` | string | SELIC, CDI, USD_BRL |
| `value` | decimal(18,6) | valor do indicador |
| `ingestion_ts` | timestamp | timestamp de ingestão |

---

### 3) `silver.users`, `silver.budgets`, `silver.categories_map` (RDS ➜ Silver)
- `users(id, name, timezone, created_at, ...)`  
- `budgets(user_id, month, category, goal_amount)`  
- `categories_map(pattern, category_final, priority)`

---

## 🥇 Marts Analíticos (Gold)

### `gold.fact_spend_monthly`
Fato mensal por usuário e categoria

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `user_id` | string | chave do usuário |
| `month` | string(7) | YYYY-MM |
| `category` | string | categoria final |
| `amount_brl` | decimal(18,2) | gasto total no mês |
| `goal_amount` | decimal(18,2) | meta (se existir) |
| `variance_brl` | decimal(18,2) | amount - goal |
| `variance_pct` | decimal(9,4) | (amount-goal)/goal |
| `selic_mean` | decimal(18,6) | média mensal do indicador |
| `updated_at` | timestamp | último processamento |

---

### `gold.kpi_user_month`
KPI consolidado por usuário e mês

| Coluna | Tipo | Regra |
|--------|------|-------|
| `user_id` | string | |
| `month` | string | |
| `income_brl` | decimal(18,2) | soma de receitas |
| `expense_brl` | decimal(18,2) | soma de gastos |
| `savings_rate` | decimal(9,4) | (income-expense)/income |
| `run_rate_brl` | decimal(18,2) | projeção do mês |
| `updated_at` | timestamp | |

---

## 🤖 Saídas de ML (Gold Enriched)

### `gold_enriched.alerts_anomalies`
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `user_id` | string | |
| `date` | date | data da transação |
| `category` | string | |
| `amount_brl` | decimal(18,2) | |
| `anomaly_score` | decimal(9,6) | 0–1 |
| `is_anomaly` | boolean | flag |
| `explanation` | string | motivo simplificado |

---

### `gold_enriched.forecast_next_month`
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `user_id` | string | |
| `month` | string | mês previsto (YYYY-MM) |
| `category` | string | |
| `yhat` | decimal(18,2) | valor previsto |
| `yhat_lower` | decimal(18,2) | intervalo baixo |
| `yhat_upper` | decimal(18,2) | intervalo alto |
| `model_version` | string | v1, v2... |

---

## 📑 Catálogo de Dados (Glue Catalog)

**Bancos:**
- `walletwise_silver`
- `walletwise_gold`
- `walletwise_gold_enriched`

Exemplo Terraform:

```hcl
resource "aws_glue_catalog_database" "gold" {
  name = "walletwise_gold"
}

resource "aws_glue_catalog_table" "fact_spend_monthly" {
  database_name = aws_glue_catalog_database.gold.name
  name          = "fact_spend_monthly"
  table_type    = "EXTERNAL_TABLE"

  storage_descriptor {
    location      = "s3://walletwise/gold/fact_spend_monthly/"
    input_format  = "org.apache.hadoop.mapred.TextInputFormat"
    output_format = "org.apache.hadoop.hive.ql.io.parquet.ParquetOutputFormat"
    serde_info {
      serialization_library = "org.apache.hadoop.hive.ql.io.parquet.serde.ParquetHiveSerDe"
    }
  }

  partition_keys {
    name = "year"
    type = "string"
  }

  partition_keys {
    name = "month"
    type = "string"
  }
}
```

Exemplo Athena (DDL / Partições):

```sql
MSCK REPAIR TABLE walletwise_gold.fact_spend_monthly;

SELECT user_id, month, category, amount_brl
FROM walletwise_gold.fact_spend_monthly
WHERE year='2025' AND month='10'
ORDER BY amount_brl DESC
LIMIT 50;
```

---

## 🔄 Fluxo Lógico (Data Lineage simplificado)

```
[CSV/API/RDS] 
   └─► S3 /bronze/ 
         └─► Glue Job (clean/normalize)
               └─► S3 /silver/
                     └─► Glue Job (enrich + KPIs)
                           └─► S3 /gold/
                                 ├─► Athena/Power BI
                                 └─► ML Job (forecast/anomaly) ─► S3 /gold_enriched/
```

**Eventos e Triggers:**
- S3 `ObjectCreated:*` ➜ Lambda “ingestion_dispatch”  
- CloudWatch (cron) ➜ Lambda “fetch_indicators” (SELIC/CDI/FX)  
- Glue Workflow ➜ `bronze_to_silver` ➜ `silver_to_gold` ➜ `ml_inference`

---

## ✅ Regras de Qualidade & Contratos de Dados

| Regra | Camada | Ação |
|------|--------|------|
| `user_id`, `date`, `amount` não nulos | Silver | descartar ou enviar à quarentena `/bronze/quarantine/` |
| `amount` decimal válido | Silver | coagir tipo; registros inválidos ➜ quarentena |
| `currency` ISO-4217 | Silver | converter; caso desconhecido ➜ BRL |
| Deduplicação por hash | Silver | `dropDuplicates()` |
| Partições consistentes (`year`,`month`) | Gold | criar partição por job |
| Catálogo sincronizado | Gold | `MSCK REPAIR` no pós-processo |

**Quarentena (opcional):**  
`s3://walletwise/bronze/quarantine/<fonte>/YYYY/MM/DD/` + log de erros por arquivo.

---

## 🔐 Segurança Lógica (visão de sistemas)

| Componente | Acesso | Observações |
|------------|--------|-------------|
| S3 Bronze | leitura/escrita por Lambda/Glue | prefixos separados por papel |
| S3 Silver/Gold | escrita por Glue; leitura Athena | bucket policy com `aws:PrincipalTag` |
| Glue Catalog | CRUD por Glue; leitura Athena | limitar `GetTable` por database |
| RDS (read-only) | Glue JDBC + Secrets Manager | rota privada/VPC |
| APIs Externas | Lambda com API key | secrets rotacionados |

---

## 🧩 C4 Model (Resumo)

### 🗺️ C4 – Nível 1 (Contexto)
- **Pessoas:** Usuário Final, Analista de Dados, Engenheiro de Dados  
- **Sistemas Externos:** APIs econômicas, Power BI  
- **Sistema Interno:** *WalletWise Data Platform* (coleta ➜ processa ➜ disponibiliza)

### 🧱 C4 – Nível 2 (Containers)

| Container | Tecnologia | Responsabilidade |
|-----------|-------------|------------------|
| **Ingestion/API** | Lambda (Python) | Receber arquivos e chamar APIs |
| **ETL Layer** | Glue (PySpark) | Bronze ➜ Silver ➜ Gold |
| **Data Lake** | S3 | Armazenamento em camadas |
| **Data Catalog** | Glue Catalog | Metadados e partições |
| **Query Layer** | Athena | SQL e integração Power BI |
| **ML Layer** | SageMaker/Lambda | Treino e inferência |
| **Visualization** | Power BI | Dashboards e KPIs |

---

## 📌 Saídas da Fase C

- Definição completa das aplicações e dados  
- Padrões de nomenclatura, partições e contratos  
- Estrutura do Glue Catalog e linhagem de dados  
- Base pronta para **Fase D – Arquitetura Tecnológica**

---

> 🧩 *A Fase C conecta o negócio à execução técnica, detalhando “o que será processado” e “como os dados fluem” entre as aplicações. A próxima fase (D) definirá os serviços AWS, módulos Terraform e governança técnica.*
