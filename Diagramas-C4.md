# 🧱 Diagramas C4 (L1 e L2)

Os diagramas a seguir representam a arquitetura do projeto segundo o modelo **C4**.

---

```mermaid
flowchart TD
    %% Contexto geral do sistema
    A[Usuário Final<br><small>Pessoa física que envia dados financeiros e consome dashboards</small>]
    B[Analista de Dados<br><small>Consulta datasets e monitora KPIs</small>]
    C[Engenheiro de Dados<br><small>Gerencia infraestrutura, pipelines e modelos</small>]

    subgraph D[WalletWise Data Platform<br><small>Plataforma de dados na AWS</small>]
        D1[S3 Data Lake]
        D2[Glue / Lambda / RDS / SageMaker]
        D3[Athena + Power BI Connector]
    end

    E[APIs Públicas<br><small>Indicadores Econômicos (BCB / ExchangeRate)</small>]
    F[Power BI<br><small>Dashboards e KPIs</small>]

    %% Relações
    A -->|Envia extratos CSV / consulta dashboards| D
    B -->|Consulta datasets e valida KPIs| D
    C -->|Gerencia infraestrutura e automações| D
    D -->|Coleta dados econômicos| E
    D -->|Fornece datasets certificados| F

    %% Estilos visuais
    classDef person fill:#F3F3F3,stroke:#666,stroke-width:1px,color:#000;
    classDef system fill:#9FC5E8,stroke:#3D85C6,stroke-width:1px,color:#000;
    classDef external fill:#CCC,stroke:#888,stroke-width:1px,color:#000;

    class A,B,C person;
    class D system;
    class E,F external;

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
