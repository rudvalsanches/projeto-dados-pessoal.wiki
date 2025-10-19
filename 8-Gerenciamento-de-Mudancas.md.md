# 🔁 Fase H – Architecture Change Management
> 📘 **TOGAF: Architecture Change Management**  
> Esta fase define o processo contínuo de **evolução, melhoria e revisão da arquitetura WalletWise Data Lakehouse**, garantindo que o ambiente permaneça alinhado com as necessidades de negócio, tecnologia e governança.

---

## 🎯 Objetivo da Fase H

- Monitorar continuamente a **eficácia e relevância** da arquitetura implementada.  
- Identificar e incorporar **mudanças emergentes** (novas tecnologias, requisitos de negócio, custos).  
- Manter um processo estruturado de **avaliação, aprovação e implementação de mudanças arquiteturais**.

---

## 🧩 Estrutura do Ciclo de Evolução

```
Monitorar KPIs → Identificar Necessidade de Mudança → Avaliar Impacto → Aprovar → Implementar → Revisar
```

Cada iteração resulta em uma **nova baseline arquitetural** documentada e validada.

---

## 🔍 Fontes de Mudança

| Origem | Exemplo | Tipo de Impacto |
|--------|----------|----------------|
| **Negócio** | Novos KPIs financeiros, integração com bancos | Funcional |
| **Tecnologia** | Novos serviços AWS (Iceberg, Glue Studio) | Técnica |
| **Custo** | Redução ou aumento de uso AWS | Operacional |
| **Segurança** | Nova política IAM, LGPD, auditoria | Compliance |
| **Usuários** | Feedback sobre performance e dashboards | Experiência |

---

## ⚙️ Processo de Gestão de Mudança Arquitetural

| Etapa | Atividade | Ferramenta | Responsável |
|-------|------------|-------------|--------------|
| 1️⃣ Identificação | Registrar solicitação de mudança (RFC) | GitHub Issues | Product Owner |
| 2️⃣ Análise | Avaliar impacto técnico/financeiro | Wiki + ADR | Arquiteto |
| 3️⃣ Aprovação | Aprovar formalmente a mudança | Comitê técnico | PO + Arquiteto |
| 4️⃣ Implementação | Executar via Terraform / Glue | DevOps + Eng. Dados |
| 5️⃣ Revisão | Atualizar documentação / wiki | Todos os papéis |
| 6️⃣ Monitoramento | Validar resultado (KPIs e logs) | CloudWatch + Power BI |

---

## 🧱 Classificação de Mudanças

| Categoria | Descrição | Exemplo | Aprovação |
|------------|------------|----------|------------|
| **Menor (Minor)** | Ajustes simples, sem impacto estrutural | Adicionar novo campo no Glue Catalog | Engenheiro |
| **Média (Moderate)** | Mudança parcial em pipeline ou modelo ML | Novo job Glue ou feature ML | Arquiteto + Eng. Dados |
| **Maior (Major)** | Alterações significativas ou multi-serviço | Novo bucket, reestruturação IAM | Comitê técnico |

**Todas as mudanças são versionadas** (Git tags + ADR).

---

## 📘 Arquitetura Baseline x Target

| Versão | Data | Tipo | Descrição | Status |
|---------|------|------|------------|--------|
| **v1.0** | 2025-01 | Baseline | Data Lakehouse inicial (MVP) | ✅ |
| **v1.1** | 2025-02 | Target | Inclusão de Machine Learning | ✅ |
| **v1.2** | 2025-03 | Target | Automação CI/CD e Governança | 🔄 |
| **v2.0** | 2025-05 | Futuro | Suporte a Data Sharing (Lake Formation) | 🚧 |

Cada evolução é registrada com:
- **ADR** (Architecture Decision Record)  
- **Diagrama C4 atualizado**  
- **Tag Git correspondente** (`v1.1`, `v1.2`, etc.)

---

## 🧠 KPIs de Evolução Arquitetural

| Indicador | Meta | Frequência | Fonte |
|------------|------|-------------|--------|
| % de mudanças aprovadas com ADR | 100% | Mensal | GitHub Wiki |
| Tempo médio de ciclo de mudança | ≤ 5 dias | Mensal | Git Issues |
| % de rollback de mudanças | < 5% | Mensal | CI/CD logs |
| Documentação atualizada por release | 100% | Por release | Wiki |
| Aderência à baseline técnica | ≥ 90% | Trimestral | Auditoria técnica |

---

## 🧭 Ferramentas de Suporte à Mudança

| Categoria | Ferramenta | Finalidade |
|------------|-------------|-------------|
| **Controle de Versão** | GitHub / Git | Versionamento e histórico |
| **Documentação** | GitHub Wiki / Notion | Registro das fases TOGAF e ADRs |
| **Automação** | GitHub Actions / Terraform | Deploy e rollback |
| **Monitoramento** | CloudWatch / Cost Explorer | Impacto técnico e financeiro |
| **Auditoria** | CloudTrail / AWS Config | Rastreabilidade das mudanças |

---

## 🧰 Exemplo de Template de RFC (Request for Change)

```markdown
### RFC-2025-01 – Adição de Modelo de Detecção de Fraudes

**Descrição:** Incluir modelo de machine learning para detecção de anomalias financeiras.
**Justificativa:** Aumentar precisão das previsões e identificar gastos fora do padrão.
**Impacto:** Criação de nova tabela no Gold Enriched + Glue Job adicional.
**Risco:** Baixo impacto de performance.
**Plano de rollback:** Reverter job e tabela associada.
**Aprovação:** Arquiteto + PO
**Status:** Em análise
```

---

## 🔐 Políticas de Sustentação

| Política | Descrição | Responsável |
|-----------|------------|--------------|
| **Revisão trimestral da arquitetura** | Garantir alinhamento estratégico | Arquiteto |
| **Auditoria anual de segurança** | Verificar compliance e LGPD | Security Officer |
| **Atualização contínua de diagramas C4** | Refletir mudanças nos sistemas | Engenheiro de Dados |
| **Revisão de custos e performance** | Garantir eficiência | FinOps / DevOps |

---

## 🚀 Plano de Evolução Tecnológica

| Horizonte | Iniciativa | Benefício |
|------------|-------------|------------|
| **Curto prazo (3 meses)** | Otimizar Glue Jobs e compressão Parquet | Reduz custo e acelera queries |
| **Médio prazo (6 meses)** | Adotar Iceberg ou Delta Lake | Suporte a ACID e time travel |
| **Longo prazo (12 meses)** | Implementar Lake Formation e Data Sharing | Governança empresarial completa |

---

## ✅ Saídas da Fase H

- Processo formal de controle de mudanças arquiteturais  
- Registro versionado das baselines e targets  
- Monitoramento de KPIs de evolução e aderência  
- Roadmap tecnológico de médio e longo prazo  
- Sustentação contínua da arquitetura WalletWise

---

> 🧩 *A Fase H garante que a arquitetura WalletWise permaneça viva e adaptável, evoluindo de forma estratégica e controlada conforme novas demandas surgem.*
