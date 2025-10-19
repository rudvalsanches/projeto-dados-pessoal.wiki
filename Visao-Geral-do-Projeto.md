# 📘 Visão Geral do Projeto

## 🧩 Contexto

Usuários de finanças pessoais enfrentam dificuldade para consolidar informações financeiras dispersas (bancos, cartões, planilhas).  
O **WalletWise Data Lakehouse** resolve esse problema ao centralizar, padronizar e enriquecer dados, gerando **insights, alertas e previsões**.

---

## 🎯 Objetivos do Projeto

1. Criar um *Lakehouse* na AWS para ingestão de 3 fontes distintas (API, arquivo e banco relacional).  
2. Automatizar ingestão, processamento e catalogação.  
3. Implementar governança e boas práticas de custo.  
4. Construir dashboards Power BI conectados ao Athena.  
5. Implementar modelos de **Machine Learning** para detecção de anomalias e previsão de gastos.  
6. Documentar toda a arquitetura e pipelines utilizando TOGAF e C4 Model.

---

## 💡 Escopo e Stack Técnica

| Categoria | Tecnologia |
|------------|-------------|
| Infraestrutura | Terraform |
| Armazenamento | S3 |
| Processamento | AWS Glue / Lambda |
| Banco de Dados | RDS PostgreSQL |
| Catalogação | Glue Catalog |
| Consulta | Athena |
| Machine Learning | SageMaker / Lambda |
| Visualização | Power BI |
| Monitoramento | CloudWatch |
| CI/CD | GitHub Actions |

---

## 📊 Principais KPIs

- **Savings Rate (SR)** = (Receitas – Despesas) / Receitas  
- **Run Rate Mensal** (projeção até o fim do mês)  
- **Desvio vs Meta por Categoria**  
- **% de transações classificadas automaticamente**  
- **Taxa de anomalias detectadas**  
- **MAPE** da previsão de despesas (mês seguinte)

---

## 👥 Personas

| Persona | Necessidade |
|----------|--------------|
| Usuário final | Visualizar gastos, metas e previsões |
| Analista de dados | Consultar datasets e validar métricas |
| Engenheiro de dados | Orquestrar pipelines e modelos ML |

