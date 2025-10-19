# 🔄 Fase F – Migration & Change Management
> 📘 **TOGAF: Migration Planning & Change Management**  
> Esta fase define o **processo de governança, versionamento e gestão de mudanças** do projeto WalletWise Data Lakehouse, assegurando evolução contínua, rastreabilidade e controle de qualidade.

---

## 🎯 Objetivo da Fase F

Estabelecer políticas e práticas de **gestão de mudanças controladas**, garantindo que toda evolução técnica siga critérios de segurança, documentação e conformidade.

---

## 🧩 Estrutura de Governança

| Área | Responsável | Função |
|------|--------------|--------|
| **Arquitetura de Dados** | Engenheiro de Dados / Arquiteto | Definir padrões e revisar mudanças estruturais |
| **Infraestrutura (IaC)** | DevOps / Engenheiro Cloud | Manter e auditar módulos Terraform |
| **Governança e Segurança** | Arquiteto Cloud / IAM | Aprovar permissões e revisar políticas |
| **Machine Learning** | Cientista de Dados | Versionar modelos e reprocessar predições |
| **Visualização (BI)** | Analista de Dados | Publicar dashboards e garantir consistência |
| **Gestão de Projeto** | Product Owner | Controlar escopo, cronograma e comunicação |

---

## ⚙️ Processo de Mudança (Change Workflow)

```
Feature Request (Issue GitHub)
        │
        ▼
Criação de Branch (feature/...)
        │
        ▼
Pull Request → Revisão Técnica
        │
        ▼
Pipeline CI/CD (Terraform Plan / Glue Tests)
        │
        ▼
Aprovação + Merge → Deploy Automático
```

**Ferramentas envolvidas:**
- GitHub (issues, branches e PRs)
- GitHub Actions (CI/CD)
- CloudWatch + SNS (monitoramento pós-deploy)
- Terraform State S3 (controle de versão da infra)

---

## 🗂️ Estrutura de Branches

| Branch | Função | Política |
|---------|--------|----------|
| `main` | Ambiente de Produção | Merge apenas após revisão e teste |
| `develop` | Ambiente de Homologação | Base para testes e QA |
| `feature/*` | Desenvolvimento | Nomeação: `feature/<descrição>` |
| `hotfix/*` | Correções urgentes | Merge rápido + tag release |

**Exemplo:**  
`feature/add-anomaly-detection` → merge → `develop` → deploy automático em `dev`

---

## 🧱 Versionamento de Infraestrutura

| Item | Estratégia | Ferramenta |
|------|-------------|-------------|
| **Terraform Modules** | Semantic Versioning (v1.0.0) | GitHub Tags |
| **Glue Scripts** | Versionamento por pasta (`v1`, `v2`) | Git + Glue Job Config |
| **ML Models** | Registro com `model_version` | S3 + DynamoDB |
| **Dashboards Power BI** | Histórico de versões (.pbix) | SharePoint / Git LFS |

---

## 🧠 Política de Liberação (Release Management)

| Tipo | Frequência | Exemplo | Aprovação |
|------|-------------|----------|-----------|
| **Hotfix** | Sob demanda | Correção IAM, bug Glue | Arquiteto + DevOps |
| **Sprint Release** | Quinzenal | Novos KPIs / ajustes pipeline | PO + Arquiteto |
| **Major Release** | Trimestral | Nova camada ou feature ML | Comitê técnico |

Cada release gera:  
- Changelog (`CHANGELOG.md`)  
- Tag (`v1.0.0`, `v1.1.0`...)  
- Deploy automatizado via GitHub Actions  

---

## 🔐 Gestão de Segurança e Conformidade

| Categoria | Prática | Ferramenta |
|------------|----------|-------------|
| **IAM e Acesso** | Revisão trimestral de papéis e políticas | AWS IAM Access Analyzer |
| **Dados Sensíveis** | Criptografia em repouso (S3 SSE-KMS) e em trânsito (HTTPS) | AWS KMS |
| **Segredos e Credenciais** | Armazenamento centralizado | Secrets Manager |
| **Logs e Auditoria** | Centralização em CloudWatch + S3 Archive | CloudTrail |
| **Backup e Recovery** | Snapshot RDS + Export Glue Catalog | AWS Backup |

---

## 📊 Métricas de Mudança

| Métrica | Indicador | Meta |
|----------|------------|------|
| Tempo médio de aprovação de PR | Horas/dias até merge | ≤ 24h |
| Incidentes pós-deploy | % de falhas críticas | < 5% |
| Aderência à política de branches | PRs sem revisão | 0 |
| Releases documentadas | % de releases com changelog | 100% |
| Risco de permissão IAM aberta | Políticas detectadas | 0 |

---

## 🔄 Gestão de Mudanças em Machine Learning

| Fase | Responsável | Ação |
|------|--------------|------|
| **Treinamento** | Cientista de Dados | Reprocessar modelos com novos dados |
| **Validação** | Engenheiro de Dados | Verificar acurácia e estabilidade |
| **Publicação** | DevOps | Deploy da nova versão no SageMaker |
| **Monitoração** | Analista | Acompanhar drift e precisão |

**Drift Detection:** via comparação de previsões vs. dados reais no Athena (mensal).

---

## 🧭 Comunicação e Alinhamento

| Canal | Frequência | Objetivo |
|--------|-------------|-----------|
| **Weekly Meeting (30 min)** | Semanal | Status técnico e próximos passos |
| **Dashboard de Governança** | Contínuo | Mostrar KPIs de mudanças e custos |
| **Relatório Mensal** | Mensal | Atualizações estratégicas e lições aprendidas |

---

## ✅ Saídas da Fase F

- Políticas formais de controle de mudanças e versionamento  
- Pipeline de aprovação com rastreabilidade total  
- Padrões de segurança e conformidade consolidados  
- Governança contínua de dados, infraestrutura e modelos ML  
- Base pronta para **Fase G – Implementation Governance**

---

> 🧩 *A Fase F garante que o WalletWise evolua de forma controlada, auditável e segura, mantendo o equilíbrio entre inovação e governança corporativa.*
