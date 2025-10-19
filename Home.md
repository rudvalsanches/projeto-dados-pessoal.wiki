# 💼 **WalletWise Data Lakehouse (AWS)**  

> 🧠 Projeto pessoal de portfólio desenvolvido por **Rudval Sanches**, demonstrando arquitetura de dados moderna, governança e machine learning aplicados na AWS.  

---

## 🧭 **Propósito do Projeto**
O **WalletWise Data Lakehouse** tem como objetivo criar uma solução completa e escalável de **engenharia de dados em nuvem**, cobrindo todas as fases do **TOGAF**, desde a visão de negócio até a operação e governança.  

A proposta é construir um **Data Lakehouse serverless** que centraliza dados financeiros pessoais, aplica **processamento inteligente**, **machine learning** para previsões e anomalias, e disponibiliza **dashboards analíticos** com KPIs de desempenho financeiro.  

---

## 🧱 **Arquitetura Resumida**

| Camada | Serviço AWS | Função |
|---------|--------------|--------|
| **Ingestão** | AWS Lambda / AWS Glue | Captura e transformação inicial dos dados |
| **Armazenamento** | Amazon S3 (Bronze/Silver/Gold) | Lakehouse em múltiplas camadas |
| **Catálogo** | AWS Glue Catalog | Governança e metadata |
| **Processamento** | AWS Glue Jobs (PySpark) | Limpeza e enriquecimento |
| **Análise** | Amazon Athena / Power BI | Consultas SQL e visualização |
| **Machine Learning** | AWS SageMaker / Lambda | Previsão e detecção de anomalias |
| **Infraestrutura** | Terraform / GitHub Actions | IaC e CI/CD |
| **Monitoramento** | CloudWatch / SNS | Logs e alertas automatizados |

---

## 🧩 **Visão Estratégica (TOGAF)**
Este projeto segue o framework **TOGAF** de forma prática e simplificada, aplicando cada fase ao ciclo real de um projeto de engenharia de dados na AWS:

| Fase | Nome | Descrição |
|------|------|------------|
| **A** | 🧭 *Architecture Vision* | Contexto, objetivo e valor de negócio |
| **B** | 💼 *Business Architecture* | Processos e atores do domínio financeiro |
| **C** | 🧩 *Information Systems Architecture* | Estrutura lógica e de dados |
| **D** | ⚙️ *Technology Architecture* | Serviços AWS e decisões técnicas |
| **E** | 🚀 *Opportunities & Solutions* | Soluções e roadmap técnico |
| **F** | 📦 *Migration Planning* | Estratégia e fases de entrega |
| **G** | 🔐 *Implementation Governance* | Governança, CI/CD e monitoramento |
| **H** | 🔁 *Change Management* | Gestão de versões e melhorias contínuas |

---

## 🗂️ **Mapa da Wiki**

| Fase TOGAF | Página | Conteúdo |
|-------------|---------|-----------|
| **Preliminary / Overview** | 🏠 [Home (esta página)](./Home.md) | Contexto e navegação |
| **A** | [Visão Geral do Projeto](./1-Visao-Geral-do-Projeto.md) | Problema, objetivos e valor de negócio |
| **B** | [Arquitetura de Negócio](./2-Arquitetura-de-Negocio.md) | Atores e processos |
| **C** | [Arquitetura de Sistemas](./3-Arquitetura-Sistemas.md) | Camadas, dados e integrações |
| **D** | [Arquitetura Tecnológica](./4-Arquitetura-Tecnologica.md) | Stack AWS e justificativas |
| **E** | [Oportunidades e Soluções](./5-Oportunidades-e-Solucoes.md) | Roadmap técnico e ganhos |
| **F** | [Planejamento de Migração](./6-Planejamento-de-Migracao.md) | Fases e entregas |
| **G** | [Governança e Execução](./7-Governanca-e-Execucao.md) | CI/CD, IAM, monitoramento |
| **H** | [Gerenciamento de Mudanças](./8-Gerenciamento-de-Mudancas.md) | Versionamento e melhorias |
| **Consolidação** | [Roadmap Geral](./9-Roadmap-Geral.md) | Cronograma e visão final |

---

## ⚙️ **Destaques Técnicos**
✅ Totalmente **serverless** (Glue, Lambda, Athena)  
✅ **Infraestrutura como Código (Terraform modular)**  
✅ **Machine Learning** integrado (Forecast + Anomalias)  
✅ **Dashboards Power BI** via Athena  
✅ **Governança e segurança** via IAM e Glue Catalog  
✅ **Custos otimizados** com lifecycle e jobs sob demanda  

---

## 💡 **Principais Entregáveis**
- Lakehouse AWS com camadas Bronze / Silver / Gold  
- Pipelines automatizados e catalogados  
- Modelos de ML com resultados em camada Gold Enriched  
- Dashboards de performance e previsão  
- Documentação e automação CI/CD  

---

## 👨‍💻 **Autor**
**Rudval Sanches**  
Engenheiro de Dados e Arquiteto de Soluções  
🔗 [LinkedIn](https://www.linkedin.com/in/rudvalsanches) • [GitHub](https://github.com/rudvalsanches)

---

> 🧩 *Esta Wiki segue a estrutura do TOGAF e do C4 Model, mostrando o ciclo completo de concepção, arquitetura, implementação e operação do WalletWise Data Lakehouse na AWS.*