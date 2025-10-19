# ⚙️ Pipelines e Fluxo de Dados

## 🧭 Visão Geral

O pipeline do **WalletWise Data Lakehouse** automatiza a **ingestão, tratamento, catalogação e enriquecimento de dados financeiros pessoais**.  
O fluxo segue o padrão **medallion architecture** (camadas Bronze → Silver → Gold), otimizando performance, governança e custo.

---

## 🧩 Camadas do Lakehouse

| Camada | Objetivo | Tipo de Dado | Local (S3 Prefix) |
|---------|-----------|---------------|-------------------|
| **Bronze** | Ingestão bruta e armazenamento histórico | Dados crus (CSV/JSON/Parquet) | `s3://walletwise-data-lake/bronze/` |
| **Silver** | Limpeza, padronização e enriquecimento | Dados estruturados e deduplicados | `s3://walletwise-data-lake/silver/` |
| **Gold** | Dados analíticos e prontos para consumo | Tabelas de KPIs, previsões e anomalias | `s3://walletwise-data-lake/gold/` |

---

## 🏗️ Arquitetura Técnica do Pipeline

