# 🧱 Diagramas C4 (L1 e L2)

Os diagramas a seguir representam a arquitetura do projeto segundo o modelo **C4**.

---

graph TD;
A-->B;
A-->C;
B-->D;
C-->D;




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
