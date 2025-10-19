# 🧭 Projeto: WalletWise Data Lakehouse (AWS)

Bem-vindo à documentação oficial do projeto **WalletWise Data Lakehouse**, criado por **Rudval Sanches** como projeto pessoal de portfólio em Engenharia de Dados.

O projeto demonstra uma solução **end-to-end** na **AWS**, utilizando boas práticas de arquitetura, infraestrutura como código, pipelines de dados, machine learning e visualização.

---

## 📘 Estrutura da Wiki

- [Visão Geral do Projeto](./Visao-Geral-do-Projeto)
- [Arquitetura (TOGAF Simplificado)](./Arquitetura-TOGAF-Simplificado)
- [Diagramas C4 (L1 e L2)](./Diagramas-C4)
- [Pipelines e Fluxo de Dados](./Pipelines-e-Fluxo-de-Dados)
- [Machine Learning (Anomalias e Previsão)](./Machine-Learning)
- [Governança e Custos](./Governanca-e-Custos)
- [Roadmap de Implementação](./Roadmap)

---

## 🧠 Resumo Executivo

O **WalletWise** é um ecossistema de dados na AWS voltado para **gestão financeira pessoal**, que consolida dados de múltiplas fontes (API, arquivos e banco relacional), os trata e disponibiliza para análise, enriquecimento e previsões.

A arquitetura foi desenhada segundo:
- **TOGAF Simplificado** (para visão de negócio e tecnologia)
- **C4 Model** (níveis L1 e L2)
- **Infraestrutura como Código (Terraform)**
- **CI/CD com GitHub Actions**
- **Camadas Bronze, Silver e Gold**
- **AWS Glue + Athena + Power BI**
- **Modelos de Machine Learning (detecção de anomalias e previsão de despesas)**

---

## 🚀 Tecnologias Principais

| Área | Tecnologia |
|------|-------------|
| Infraestrutura | Terraform |
| Armazenamento | AWS S3 (Bronze / Silver / Gold) |
| Processamento | AWS Glue / AWS Lambda |
| Banco de Dados | RDS PostgreSQL |
| Catálogo | Glue Catalog |
| Análise | Athena + Power BI |
| Machine Learning | SageMaker / Lambda |
| Monitoramento | CloudWatch |
| Governança | IAM, tags, budgets |
| CI/CD | GitHub Actions |
