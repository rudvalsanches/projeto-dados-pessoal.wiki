# 🧱 Diagramas C4 (L1 e L2)

Os diagramas a seguir representam a arquitetura do projeto segundo o modelo **C4**.

## 🗺️ Nível 1 — Contexto (C1)
Visão geral dos atores e sistemas que interagem com o **WalletWise Data Platform**.

**Atores:**  
- Usuário Final  
- Analista de Dados  
- Engenheiro de Dados  

**Sistemas Externos:**  
- APIs Públicas (indicadores econômicos)  
- Power BI (visualização)

## 🧩 Nível 2 — Containers (C2)

**Containers Principais:**
- Web / API Layer (Lambda)
- ETL Layer (Glue Jobs)
- Data Lake (S3 Bronze/Silver/Gold)
- Data Catalog (Glue Catalog)
- ML Layer (SageMaker / Lambda)
- Visualization (Power BI via Athena)
