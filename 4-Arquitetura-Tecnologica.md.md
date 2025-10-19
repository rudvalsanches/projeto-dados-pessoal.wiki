# ⚙️ Fase D – Technology Architecture
> 📘 **TOGAF: Technology Architecture**  
> Esta fase define **os serviços AWS**, práticas de segurança, custo e infraestrutura como código (IaC) que suportam a arquitetura lógica da Fase C.

---

## ☁️ Stack Tecnológica (AWS)

| Camada | Serviço AWS | Função | Justificativa | Custo Estimado (Free Tier / Low-Cost) |
|--------|--------------|--------|----------------|----------------------------------------|
| **Armazenamento** | S3 | Data Lake em camadas (Bronze/Silver/Gold) | Alta durabilidade, integração Glue/Athena | Free tier + IA/Glacier Lifecycle |
| **Processamento ETL** | Glue | Transformações em PySpark | Serverless, integra-se ao Catalog e S3 | Paga por tempo de execução (~$0.44/DPU/h) |
| **Ingestão API/Arquivos** | Lambda | Coleta de APIs externas e triggers S3 | Serverless, simples e escalável | Free tier (1M req/mês) |
| **Banco Relacional** | RDS PostgreSQL | Fonte relacional (users, budgets) | Base transacional e fonte de verdade | Micro instancia free tier |
| **Catálogo e Metadados** | Glue Catalog | Catálogo central de dados | Integração nativa com Athena | Free |
| **Consulta SQL** | Athena | Query sobre dados no S3 | Paga por consulta (10MB–1TB) | $5/TB – baixo volume no portfólio |
| **Machine Learning** | SageMaker / Lambda | Previsões e anomalias | Simples de integrar com S3 | Free tier (inference endpoint) |
| **Monitoramento** | CloudWatch | Logs, métricas e alertas | Serverless, integrado nativamente | Free tier (5GB logs/mês) |
| **Orquestração** | Glue Workflow / EventBridge | Encadeia pipelines | Substitui Airflow local | Free |
| **Segurança e IAM** | IAM, KMS, Secrets Manager | Gestão de permissões e segredos | Melhor prática AWS | KMS + Secrets Manager (free tier) |

---

## 🧱 Estrutura Terraform (modular)

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   ├── s3_data_lake/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── glue_catalog/
│   ├── lambda_ingestion/
│   ├── rds_postgres/
│   ├── iam_roles/
│   ├── cloudwatch_monitoring/
│   └── sagemaker_model/
└── envs/
    ├── dev/
    │   └── main.tfvars
    ├── hml/
    │   └── main.tfvars
    └── prod/
        └── main.tfvars
```

**Boas práticas aplicadas:**
- Cada módulo com **variáveis independentes** e **outputs reutilizáveis**  
- **Tags obrigatórias**: `Environment`, `Owner`, `Project`, `CostCenter`  
- **State remoto** via S3 + DynamoDB Lock  
- Deploy automatizado via **GitHub Actions (Terraform Apply)**  

---

## 🗄️ Exemplo de Módulo: `s3_data_lake`

```hcl
variable "bucket_name" {}
variable "environment" {}

resource "aws_s3_bucket" "data_lake" {
  bucket = "${var.bucket_name}-${var.environment}"

  tags = {
    Name        = "WalletWise Data Lake"
    Environment = var.environment
    Project     = "walletwise"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "lifecycle" {
  bucket = aws_s3_bucket.data_lake.id

  rule {
    id     = "transition"
    status = "Enabled"

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    expiration {
      days = 365
    }
  }
}
```

---

## 🔐 IAM – Padrões de Segurança

| Role | Serviço | Permissões Principais | Observações |
|------|----------|------------------------|--------------|
| `GlueJobRole` | Glue | `s3:*`, `glue:*`, `logs:*` | Escopo limitado ao bucket do projeto |
| `LambdaIngestionRole` | Lambda | `s3:GetObject`, `s3:PutObject`, `logs:*` | Princípio de menor privilégio |
| `AthenaQueryRole` | Athena / Power BI | `athena:StartQueryExecution`, `s3:GetObject` | Apenas leitura no Gold |
| `SageMakerRole` | SageMaker | `s3:GetObject`, `s3:PutObject` | Apenas nas pastas Gold Enriched |
| `RDSAccessRole` | Glue | `rds-db:connect` via Secrets Manager | Política de conexão segura |

---

## 💵 Estratégia de Custo-Efetividade

| Estratégia | Descrição | Benefício |
|-------------|------------|-----------|
| **Serverless-first** | Usar Glue, Lambda e Athena | Evita EC2, reduz custo fixo |
| **Lifecycle no S3** | Bronze → IA → Glacier → Expiração | Reduz custo de armazenamento |
| **Compressão Parquet + Particionamento** | Reduz custo por consulta Athena | Menos bytes lidos = menor custo |
| **Free tier / Tamanhos pequenos** | Usar instâncias RDS `db.t4g.micro` | Gratuito por 12 meses |
| **Consolidação de logs no CloudWatch** | Métricas únicas e limitação de retenção | Evita cobrança por volume alto |

---

## 🧩 Rede e Acesso

| Componente | Rede | Acesso |
|-------------|------|--------|
| Lambda & Glue | Pública (com VPC endpoint opcional) | HTTPS |
| RDS PostgreSQL | Sub-rede privada | Acesso apenas Glue/Lambda |
| S3 | Pública apenas leitura Athena | Bucket Policy restritiva |
| CloudWatch | Global | Centraliza logs e alarmes |

Exemplo VPC Endpoint (Glue + S3):
```hcl
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = aws_vpc.main.id
  service_name = "com.amazonaws.sa-east-1.s3"
  route_table_ids = [aws_route_table.private.id]
}
```

---

## 🧠 Observabilidade e Monitoramento

| Recurso | Ferramenta | Métrica | Ação |
|----------|-------------|---------|------|
| Glue Jobs | CloudWatch | Duração / Falhas | Alerta via SNS |
| Lambda | CloudWatch Logs | Erros / Execuções | Alerta diário |
| RDS | CloudWatch Metrics | CPU / Conexões | Ajuste automático |
| S3 | Storage Lens | Uso por camada | Relatório mensal |
| Custos | Cost Explorer | Consumo diário | Dashboard mensal |

**Alertas via SNS:**  
- `walletwise-alerts-dev`  
- `walletwise-alerts-prod`

---

## ⚙️ Pipeline CI/CD (GitHub Actions)

```yaml
name: CI/CD WalletWise

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
      - name: Terraform Init & Apply
        run: |
          terraform init -backend-config="envs/dev/backend.tfvars"
          terraform plan -var-file="envs/dev/main.tfvars"
          terraform apply -auto-approve -var-file="envs/dev/main.tfvars"
```

---

## 🧱 Diagrama (Infraestrutura Lógica)

```
                ┌──────────────────────────┐
                │     AWS Cloud (SaaS)     │
                └────────────┬─────────────┘
                             │
             ┌───────────────▼────────────────────┐
             │          Data Lake (S3)            │
             │ Bronze / Silver / Gold / Enriched  │
             └───────────────┬────────────────────┘
                             │
         ┌───────────────────┴───────────────────┐
         │                 Glue                  │
         │    ETL Jobs / Workflows / Catalog     │
         └───────────────────┬───────────────────┘
                             │
                   ┌─────────▼──────────┐
                   │       Athena       │
                   │  Query + Power BI  │
                   └─────────┬──────────┘
                             │
                   ┌─────────▼──────────┐
                   │  SageMaker/Lambda  │
                   │ Forecast / Anomaly │
                   └────────────────────┘
```

---

## ✅ Saídas da Fase D

- Arquitetura tecnológica completa (AWS stack)  
- Modelagem modular Terraform pronta para deploy  
- Padrões IAM e segurança definidos  
- Estratégia de custo, rede e monitoramento  
- Pronto para **Fase E – Opportunities & Migration Planning**

---

> 🧩 *A Fase D traduz a arquitetura de dados em infraestrutura prática, garantindo governança, automação e otimização de custos.*
