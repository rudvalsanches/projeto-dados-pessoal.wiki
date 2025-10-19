# 🧭 Fase A – Architecture Vision  
> 📘 **TOGAF: Architecture Vision**  
> Esta fase estabelece a visão de negócio, os objetivos estratégicos e o valor da solução a ser construída.  

---

## 🎯 Objetivo Geral
Construir uma **solução end-to-end de engenharia de dados** para demonstrar domínio técnico em:
- Arquitetura de dados moderna (Lakehouse AWS)
- Processos **serverless** e automatizados
- **Governança e segurança** de dados
- **Machine Learning** aplicado a finanças pessoais
- **Visualização executiva** com Power BI

---

## 🧩 Contexto e Motivadores

Usuários de finanças pessoais geralmente enfrentam o mesmo problema:
> 💬 *“Meus dados estão espalhados em bancos, cartões e planilhas; eu não consigo enxergar para onde vai meu dinheiro.”*

O **WalletWise Data Lakehouse** surge para resolver isso com uma visão arquitetural e automatizada —  
um **ecossistema de dados completo**, que centraliza, padroniza e analisa informações financeiras pessoais.

---

## 💼 Problema de Negócio
| Desafio | Impacto | Oportunidade |
|----------|----------|---------------|
| Dados dispersos (bancos, planilhas, apps) | Falta de visão consolidada de gastos e metas | Centralizar em um Lakehouse unificado |
| Falta de previsibilidade | Dificuldade em planejar o mês seguinte | Aplicar ML para previsão de despesas |
| Falta de inteligência automatizada | Dependência de planilhas manuais | Criar alertas de anomalias e insights |
| Pouca clareza nos indicadores | Dificuldade em medir progresso financeiro | Implementar KPIs e dashboards interativos |

---

## 🧱 Escopo do Projeto
| Tipo | Descrição |
|------|------------|
| **Domínio** | Finanças pessoais e controle de gastos |
| **Escopo Técnico** | Data Lakehouse AWS com ingestão, processamento, ML e dashboards |
| **Objetivo Final** | Geração de KPIs, previsões e alertas automáticos |
| **Nível de Maturidade** | Projeto de portfólio com qualidade de produção |
| **Infraestrutura** | 100% serverless e provisionada via Terraform |

---

## 👥 Stakeholders Principais
| Papel | Responsabilidade | Interesse |
|-------|------------------|-----------|
| **Usuário Final** | Fornece dados (extratos) e consome dashboards | Acompanhar finanças e previsões |
| **Analista de Dados** | Analisa KPIs e performance | Validar indicadores e insights |
| **Engenheiro de Dados** | Implementa pipelines, ML e governança | Garantir eficiência e automação |
| **Sistema WalletWise** | Integra e processa dados | Executar os pipelines serverless |

---

## 🧮 Indicadores e Métricas-Chave (KPIs)
| Indicador | Cálculo | Objetivo |
|------------|----------|-----------|
| 💰 **Savings Rate (SR)** | (Receitas – Despesas) / Receitas | Avaliar taxa de poupança |
| 📈 **Run Rate Mensal** | Projeção de gastos até o fim do mês | Previsão de gasto acumulado |
| 🎯 **Desvio de Meta por Categoria** | (Gasto real – Meta) / Meta | Mensurar disciplina financeira |
| ⚠️ **Taxa de Anomalias** | # anomalias / total de transações | Identificar gastos fora do padrão |
| 🔮 **MAPE da Previsão** | Erro percentual médio | Avaliar acurácia dos modelos |

---

## 🧠 Valor de Negócio
O **WalletWise** entrega valor em três níveis:

| Nível | Valor Entregue | Benefício |
|-------|----------------|------------|
| **Usuário Final** | Visão consolidada de finanças | Clareza e controle pessoal |
| **Análise** | KPIs e previsões inteligentes | Decisões orientadas a dados |
| **Engenharia** | Pipeline governado e automatizado | Escalabilidade e baixo custo |

---

## 🌟 Benefícios Esperados

| Tipo | Benefício |
|------|------------|
| **Técnico** | Demonstração prática de arquitetura AWS e automação |
| **Analítico** | Insights e previsões sobre finanças pessoais |
| **Profissional** | Portfólio real de engenharia de dados |
| **Custo** | Solução serverless com tier gratuito da AWS |

---

## 🧭 Alinhamento Estratégico (TOGAF)
| Dimensão | Descrição |
|-----------|------------|
| **Business** | Apoia o controle financeiro pessoal |
| **Data** | Estrutura Lakehouse unificada (S3, Glue, Athena) |
| **Application** | Orquestração automatizada (Lambda, Glue) |
| **Technology** | Infraestrutura modular via Terraform |
| **Security** | IAM e governança de metadados (Glue Catalog) |

---

## 📊 Mapa de Valor Simplificado
Entrada → Ingestão → Processamento → ML → Visualização
CSV/API/RDS Lambda/Glue ETL/Parquet SageMaker/Lambda Power BI/Athena

yaml
Copiar código

---

## 💡 Resultado da Fase A
- Visão clara de **propósito**, **escopo** e **valor do projeto**  
- Definição dos **stakeholders e KPIs**  
- Direcionamento para a **arquitetura de negócio (Fase B)**  

---

> 🧩 *Esta fase define o “porquê” do WalletWise Data Lakehouse existir e estabelece a base para o desenho de negócio e de sistemas nas fases seguintes do TOGAF.*