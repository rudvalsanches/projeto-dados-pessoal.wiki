# 📘 **Visão Geral do Projeto**  

## 🎯 **Objetivo Geral**
Construir uma solução **end-to-end de engenharia de dados** para demonstrar domínio em arquitetura AWS, pipelines serverless, governança, machine learning e visualização de dados.

---

## 🧩 **Contexto**
Usuários de finanças pessoais têm dificuldade em consolidar informações dispersas — contas bancárias, cartões, planilhas — e extrair insights sobre seus hábitos de consumo.  
O **WalletWise Data Lakehouse** resolve isso criando uma plataforma que centraliza, trata e analisa esses dados.  

---

## 🗺️ **Escopo do Projeto**
| Tipo | Descrição |
|------|------------|
| **Domínio** | Finanças pessoais |
| **Escopo Técnico** | Data Lakehouse AWS com ingestão, processamento, ML e dashboards |
| **Objetivo Final** | Geração de KPIs e previsões financeiras |
| **Nível de Maturidade** | Projeto portfólio com qualidade de produção |

---

## 🧱 **Camadas da Solução**
| Camada | Descrição | Tecnologia |
|---------|------------|-------------|
| **Bronze** | Dados crus de APIs, CSVs e banco relacional | S3 |
| **Silver** | Dados tratados e padronizados | Glue / PySpark |
| **Gold** | Dados analíticos e enriquecidos | Athena / Parquet |
| **Gold Enriched** | Dados pós-ML (previsões/anomalias) | SageMaker / Lambda |

---

## 📊 **KPIs Principais**
- 💰 **Savings Rate (SR)** = (Receitas – Despesas) / Receitas  
- 📈 **Run Rate Mensal** – projeção de gastos até o fim do mês  
- 🎯 **Desvio de Meta por Categoria** – diferença entre gasto e meta  
- ⚠️ **Anomalias Detectadas** – % de gastos fora do padrão  
- 🔮 **MAPE da Previsão** – acurácia da previsão de despesas  

---

## 💡 **Valor de Negócio**
O sistema **WalletWise** permite que o usuário:  
- Consolide suas finanças automaticamente;  
- Veja insights e alertas sobre hábitos de consumo;  
- Receba previsões de gastos futuros com base em seu histórico.  

---

> 🧠 *Essa visão representa o estágio “A” (Architecture Vision) do TOGAF — definindo claramente o problema e os objetivos estratégicos do projeto.*
