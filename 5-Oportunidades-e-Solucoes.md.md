# 🚀 Fase E – Opportunities & Migration Planning
> 📘 **TOGAF: Opportunities & Migration Planning**  
> Esta fase define **as oportunidades, o roadmap e as etapas de implementação** do projeto WalletWise Data Lakehouse, priorizando entregas rápidas e incrementais.

---

## 🎯 Objetivo da Fase E

Estabelecer uma **estratégia de evolução contínua** do ambiente, garantindo que cada iteração do projeto adicione valor e valide a arquitetura proposta.

---

## 🗺️ Roadmap Geral

| Fase | Objetivo | Entregáveis | Duração Estimada |
|------|-----------|--------------|------------------|
| **MVP (Fase 1)** | Montar o Data Lake e ingestão inicial | S3, Glue, Lambda, RDS, ingestão API + CSV | 2 semanas |
| **Fase 2 – Processamento** | Criar pipelines Bronze → Silver → Gold | Glue Jobs, Catálogo e Athena configurados | 2 semanas |
| **Fase 3 – Dashboards** | Visualização no Power BI | KPIs e dashboards conectados à Athena | 1 semana |
| **Fase 4 – Machine Learning** | Adicionar modelos de previsão e anomalias | SageMaker / Lambda, Gold Enriched | 2 semanas |
| **Fase 5 – Governança e Custo** | Otimização, segurança e monitoramento | IAM, CloudWatch, Glue Data Quality | 1 semana |
| **Fase 6 – Automação (CI/CD)** | Terraform + GitHub Actions | Deploy automatizado por ambiente | 1 semana |

⏱️ **Duração Total Estimada:** 9 semanas (com entregas incrementais)

---

## 🧩 Prioridades Estratégicas

| Prioridade | Descrição | Justificativa |
|-------------|------------|----------------|
| 1️⃣ **Valor Rápido (MVP)** | Montar ingestão e dashboards iniciais | Mostrar valor de negócio em poucos dias |
| 2️⃣ **Escalabilidade Técnica** | Pipeline Glue/Athena otimizado | Sustentar volumes maiores |
| 3️⃣ **Governança de Dados** | Controle de acesso e catálogos unificados | Garantir qualidade e rastreabilidade |
| 4️⃣ **Automação DevOps** | Terraform + CI/CD | Padronizar e reduzir esforço manual |
| 5️⃣ **Machine Learning** | Insights automatizados (forecast/anomalias) | Valor analítico e diferenciação do projeto |

---

## 🏗️ Estratégia de Implementação (Incremental)

### 🔹 Etapa 1 – MVP Técnico
**Objetivo:** subir a fundação da arquitetura.  
**Escopo:**
- Criar bucket S3 com lifecycle
- Conectar APIs externas e ingestão CSV
- Armazenar dados crus (Bronze)
- Criar Glue Catalog e Athena para visualização
- Testar visualização inicial no Power BI

💡 *Entrega visual para demonstrar o potencial do projeto.*

---

### 🔹 Etapa 2 – Pipeline ETL Completo
**Objetivo:** automatizar transformações.  
**Escopo:**
- Criar Glue Jobs Bronze → Silver → Gold
- Aplicar deduplicação, padronização e enriquecimento
- Criar tabelas no Glue Catalog
- Definir partições por mês e ano

📈 *Primeira versão analítica do Data Lakehouse.*

---

### 🔹 Etapa 3 – Visualização de Negócio
**Objetivo:** gerar insights tangíveis.  
**Escopo:**
- KPIs: Savings Rate, Run Rate, Variância
- Dashboards Power BI conectados ao Athena
- Design simples, intuitivo e orientado a resultado

🎨 *Entrega voltada ao público não técnico.*

---

### 🔹 Etapa 4 – Machine Learning
**Objetivo:** adicionar inteligência ao projeto.  
**Escopo:**
- Modelo de previsão (regressão temporal)
- Modelo de anomalia (Isolation Forest ou Prophet)
- Resultados armazenados em `gold_enriched`
- Dashboard de previsões e alertas

🤖 *Gera diferenciação técnica e de portfólio.*

---

### 🔹 Etapa 5 – Governança e Segurança
**Objetivo:** elevar a maturidade do projeto.  
**Escopo:**
- IAM com papéis separados por serviço
- Controle de acesso por camada (Bronze/Silver/Gold)
- Monitoramento de logs via CloudWatch
- Glue Data Quality Rules

🧱 *Torna o projeto auditável e sustentável.*

---

### 🔹 Etapa 6 – Automação e Deploy
**Objetivo:** padronizar e facilitar evoluções.  
**Escopo:**
- Modularização Terraform
- Pipeline CI/CD GitHub Actions
- Versionamento por ambiente (dev, hml, prod)
- Notificações via SNS

⚙️ *Garante reprodutibilidade e boas práticas profissionais.*

---

## 💼 Oportunidades Futuras

| Oportunidade | Descrição | Benefício |
|---------------|------------|------------|
| **Data Sharing (Lake Formation)** | Compartilhar datasets de forma segura | Democratiza acesso a dados |
| **APIs de Consumo** | Lambda + API Gateway sobre Gold | Integração com sistemas externos |
| **Infraestrutura Multi-Account** | Isolar ambientes AWS | Segurança e governança |
| **IA Generativa (LLMs)** | Insights explicativos automáticos | Aumenta valor analítico do produto |

---

## 📊 Cronograma de Alto Nível

```text
S1–S2: MVP + Ingestão
S3–S4: ETL Completo
S5: Dashboards
S6–S7: ML + Enriquecimento
S8: Governança
S9: CI/CD + Finalização
```

---

## 🧩 Riscos e Mitigações

| Risco | Impacto | Mitigação |
|--------|----------|------------|
| Custos de Glue Jobs | Médio | Otimizar DPUs e horários de execução |
| APIs externas fora do ar | Baixo | Retry com backoff exponencial |
| Falhas no Power BI (ODBC) | Médio | Cache local e agendamento |
| Segurança IAM | Alto | Revisão periódica e princípio do menor privilégio |
| Qualidade de dados | Alto | Glue Data Quality + logs de erro |

---

## ✅ Saídas da Fase E

- Roadmap técnico completo e incremental  
- Priorização por valor e complexidade  
- Plano de execução em 6 etapas com duração total de 9 semanas  
- Identificação de riscos e oportunidades de evolução  
- Base pronta para **Fase F – Migration & Change Management**

---

> 🧩 *A Fase E traduz o design em plano de ação, priorizando entregas rápidas e sustentáveis, consolidando o WalletWise como um case completo de Data Lakehouse moderno.*
