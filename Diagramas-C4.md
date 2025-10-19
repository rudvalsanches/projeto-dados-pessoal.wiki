# 🧱 Diagramas C4 (L1 e L2)

Os diagramas a seguir representam a arquitetura do projeto segundo o modelo **C4**.

---

%%{init: {'theme': 'neutral', 'fontFamily': 'Segoe UI', 'themeVariables': { 'primaryColor': '#1061B0', 'edgeLabelBackground':'#ffffff', 'actorBorder':'#06315C'}}}%%

C4Context
    title WalletWise Data Platform - C1 (Context Diagram)
    Person(user, "Usuário Final", "Pessoa física que envia dados financeiros e consome dashboards.")
    Person(analyst, "Analista de Dados", "Consulta datasets certificados e valida KPIs.")
    Person(engineer, "Engenheiro de Dados", "Desenvolve pipelines, monitora e mantém a arquitetura.")
    
    System(walletwise, "WalletWise Data Platform", "Plataforma de dados na AWS para ingestão, tratamento e análise de informações financeiras pessoais.")
    System_Ext(api_public, "APIs Públicas (Ex: BCB / ExchangeRate)", "Fornecem indicadores econômicos como SELIC e câmbio via JSON/HTTP.")
    System_Ext(powerbi, "Power BI", "Ferramenta de visualização e dashboards conectada ao Athena.")

    Rel(user, walletwise, "Envia extratos e consome relatórios", "HTTPS/Upload")
    Rel(analyst, walletwise, "Consulta dados e monitora KPIs", "Athena/Power BI")
    Rel(engineer, walletwise, "Gerencia infraestrutura e pipelines", "GitHub Actions / Terraform")
    Rel(walletwise, api_public, "Coleta indicadores econômicos", "JSON/HTTP")
    Rel(walletwise, powerbi, "Disponibiliza datasets para dashboards", "ODBC/Athena")







## 🗺️ Nível 1 — Contexto (C1)

**Descrição:**  
Visão geral dos atores e sistemas que interagem com o **WalletWise Data Platform**.

**Atores:**  
- Usuário Final  
- Analista de Dados  
- Engenheiro de Dados  

**Sistemas Externos:**  
- APIs Públicas (indicadores econômicos)  
- Power BI (visualização)

*(inserir imagem C1.drawio exportada em PNG aqui)*

---

## 🧩 Nível 2 — Containers (C2)

**Containers Principais:**
- Web / API Layer (Lambda)
- ETL Layer (Glue Jobs)
- Data Lake (S3 Bronze/Silver/Gold)
- Data Catalog (Glue Catalog)
- ML Layer (SageMaker / Lambda)
- Visualization (Power BI via Athena)

*(inserir imagem C2.drawio exportada em PNG aqui)*

---

## 🔗 Links úteis
- [Arquivo .drawio do diagrama](../assets/WalletWise_C1_C2.drawio)
- [Download PNG dos diagramas](../assets/WalletWise_Diagramas.zip)
