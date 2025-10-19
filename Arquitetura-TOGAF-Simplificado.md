# 🏗️ Arquitetura (TOGAF Simplificado)

## 🔹 Preliminary Phase
- Nome: **WalletWise Data Lakehouse**
- Autor: **Rudval Sanches**
- Escopo: Finanças pessoais
- Frameworks: TOGAF + C4 + Terraform + GitHub Actions

---

## 🔹 Phase A – Vision
**Problema:** Falta de consolidação e inteligência em dados financeiros pessoais.  
**Objetivos:** Centralizar dados, gerar insights, aplicar ML e disponibilizar dashboards.

---

## 🔹 Phase B – Business Architecture
### Processos Principais
1. Ingestão de dados (API, arquivo, banco)
2. Padronização e enriquecimento
3. Cálculo de KPIs e alertas
4. Previsão de gastos
5. Visualização em dashboards

### Atores
Usuário Final, Analista de Dados, Engenheiro de Dados, Sistema WalletWise.

---

## 🔹 Phase C – Information Systems Architecture
| Componente | Função |
|-------------|--------|
| Lambda / Glue | ETL e orquestração |
| RDS PostgreSQL | Metadados e metas |
| S3 | Data Lake (Bronze, Silver, Gold) |
| Glue Catalog | Governança |
| Athena | Consulta SQL |
| SageMaker | ML (Treino/Inferência) |
| Power BI | Dashboards |
| CloudWatch | Logs e métricas |

---

## 🔹 Phase D – Technology Architecture
| Área | Serviço AWS | Função | Justificativa |
|------|--------------|---------|---------------|
| Storage | S3 | Lakehouse | Custo baixo, escalável |
| ETL | Glue / Lambda | Processamento serverless | Integração com Catalog |
| Banco | RDS PostgreSQL | Master data | Tier gratuito |
| ML | SageMaker | Modelagem | Suporte nativo a Python |
| Monitoramento | CloudWatch | Observabilidade | Integrado AWS |
| CI/CD | GitHub Actions | Automação | Gratuito e simples |

---

## 🔹 Phase E – Roadmap (Fases)
| Fase | Entregas | Objetivo |
|------|-----------|----------|
| MVP | Terraform + ingestão + Power BI básico | Estrutura inicial |
| 2 | Enriquecimento com APIs | Dados analíticos |
| 3 | ML (anomalias e previsão) | Inteligência |
| 4 | CI/CD + monitoramento | Governança |

