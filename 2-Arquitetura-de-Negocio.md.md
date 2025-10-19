# 💼 Fase B – Business Architecture  
> 📘 **TOGAF: Business Architecture**  
> Esta fase define **como o negócio opera**, quem são os **atores envolvidos**, e quais **processos** suportam a solução WalletWise Data Lakehouse.

---

## 🎯 Objetivo da Fase
Desenhar a **arquitetura de negócio** que descreve o funcionamento da plataforma WalletWise, seus **atores, processos e entregas de valor**.  
Aqui respondemos à pergunta:  
> 💬 *“Como o WalletWise gera valor e transforma dados financeiros em insights e previsões úteis?”*

---

## 👥 Atores e Papéis

| Papel | Responsabilidade | Interação com o Sistema |
|-------|------------------|--------------------------|
| 👤 **Usuário Final** | Fornece extratos (CSV, API) e consome dashboards | Uploads de dados e visualização de KPIs no Power BI |
| 📊 **Analista de Dados** | Valida métricas e acompanha previsões | Consulta dados via Athena / Glue Catalog |
| ⚙️ **Engenheiro de Dados** | Cria pipelines e mantém infraestrutura | Desenvolve scripts Glue, Lambda e ML |
| 🤖 **Sistema WalletWise** | Orquestra o fluxo completo de dados | Executa ingestão, ETL e modelos ML automaticamente |
| 💾 **Banco de Dados (RDS)** | Armazena categorias e metas do usuário | Fornece dados de apoio para enriquecimento |
| 🌐 **APIs Externas** | Enviam indicadores econômicos (SELIC, CDI, etc.) | Alimentam dados para análises financeiras |

---

## 🔄 Processo de Negócio (Visão Geral)

O processo principal do **WalletWise** segue o ciclo abaixo:

Coleta → Armazenamento → Processamento → Enriquecimento → Análise → Previsão → Visualização

yaml
Copiar código

| Etapa | Descrição | Responsável | Entregável |
|--------|------------|--------------|-------------|
| **1. Coleta de Dados** | O usuário envia extratos e o sistema coleta APIs e RDS | Usuário / Lambda | Dados brutos (camada Bronze) |
| **2. Padronização** | Dados são limpos e normalizados | Glue Job | Dados padronizados (camada Silver) |
| **3. Enriquecimento** | Integra indicadores externos e metas do RDS | Glue Job | Dados enriquecidos (camada Gold) |
| **4. Cálculo de KPIs** | Gera métricas como SR e Run Rate | Glue Job / Athena | Tabelas analíticas |
| **5. Machine Learning** | Executa previsões e detecção de anomalias | Lambda / SageMaker | Tabelas Gold Enriched |
| **6. Visualização** | Dashboards interativos com insights e alertas | Power BI | KPIs e gráficos dinâmicos |

---

## 📈 Diagrama de Processo de Negócio (Texto Simplificado)

[Usuário Final]
│ envia dados
▼
[S3 Bronze] ──► [Glue ETL Job]
│ limpa e padroniza
▼
[S3 Silver] ──► [Glue Enrichment Job + API BCB]
│ calcula KPIs e integra indicadores
▼
[S3 Gold] ──► [ML Lambda Job]
│ gera previsões e anomalias
▼
[Power BI Dashboard]

---

## 🧱 Entidades de Negócio

| Entidade | Descrição | Fonte | Frequência |
|-----------|------------|--------|-------------|
| **Transações** | Gastos e receitas dos usuários | CSV / API | Diária / Semanal |
| **Metas** | Objetivos de gastos e economia | RDS | Mensal |
| **Categorias** | Classificação de despesas | RDS | Estática |
| **Indicadores Econômicos** | SELIC, CDI, Câmbio, etc. | API Externa | Diária |
| **Previsões** | Gastos estimados por categoria | ML / Gold Enriched | Mensal |
| **Anomalias** | Gastos fora do padrão histórico | ML / Gold Enriched | Semanal |

---

## 📊 Indicadores de Performance do Negócio

| Indicador | Fórmula | Valor para o Negócio |
|------------|----------|----------------------|
| 💰 **Taxa de Poupança (SR)** | (Receitas - Despesas) / Receitas | Mede capacidade de economizar |
| 📉 **Variação Mensal de Gastos** | (Gasto mês atual - anterior) / anterior | Mostra evolução financeira |
| 🎯 **Aderência às Metas** | (Meta - Real) / Meta | Indica disciplina financeira |
| ⚠️ **Índice de Anomalias** | Anomalias / Total Transações | Mostra estabilidade do comportamento de consumo |
| 🔮 **Acurácia da Previsão (MAPE)** | | Avalia qualidade dos modelos preditivos |

---

## 🧭 Alinhamento com Objetivos Estratégicos

| Objetivo Estratégico | Como o Projeto Contribui |
|----------------------|---------------------------|
| **Organizar e consolidar finanças pessoais** | Cria um Lakehouse centralizado de dados |
| **Melhorar previsibilidade financeira** | Usa modelos ML para prever despesas |
| **Reduzir dependência de planilhas manuais** | Automatiza ingestão e cálculo de métricas |
| **Demonstrar maturidade técnica e de governança** | Usa TOGAF, Terraform, CI/CD e Glue Catalog |
| **Entregar valor com baixo custo operacional** | Infraestrutura 100% serverless |

---

## 🧩 Matriz RACI Simplificada

| Atividade | Engenheiro de Dados | Analista de Dados | Usuário Final | Sistema WalletWise |
|------------|--------------------|-------------------|----------------|--------------------|
| Ingestão e orquestração | ✅ Responsável | 🔍 Consultado | 🔹 Informado | ✅ Executor |
| Transformação / ETL | ✅ Responsável | 🔍 Consultado | 🔹 Informado | ✅ Executor |
| Criação de KPIs | 🔍 Consultado | ✅ Responsável | 🔹 Informado | - |
| Treinamento de modelos ML | ✅ Responsável | 🔍 Consultado | 🔹 Informado | ✅ Executor |
| Visualização e dashboards | 🔹 Apoio técnico | ✅ Responsável | ✅ Usuário | - |

---

## 💡 Resultado da Fase B
- Definição de **atores, processos e interações de negócio**  
- Identificação das **entidades-chave** e fluxos de valor  
- Alinhamento entre **processos e objetivos estratégicos**  
- Base para a **Arquitetura de Sistemas (Fase C)**  

---

> 🧩 *Esta fase descreve o “como o negócio opera” — definindo papéis, responsabilidades e fluxos de informação que orientam o desenho lógico e técnico da arquitetura na próxima fase (C).*
💡 Resumo:

Essa página cobre a operação de negócio do WalletWise, com atores, processos e valor entregue.

A próxima será a Fase C – Information Systems Architecture, onde vamos representar as camadas do Lakehouse, as integrações entre serviços AWS e o diagrama C4 L1/L2.