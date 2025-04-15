
---

## 📦 System Flow (Node.js + Sequelize + SMS Gateway)

1. USSD Gateway receives input → forwarded to Node.js backend
2. Backend handles session (`sessionId`, `phoneNumber`, etc.)
3. Database fetches crop data and calculates the recommendation
4. Matches supplier by GPS or LGA
5. Creates and sends SMS via gateway
6. Logs transaction for analytics and support

---

## 📊 Mermaid Flowchart

`
flowchart TD
  A[Farmer dials USSD *123#] --> B{Menu Options}
  B -->|1. Fertiliser| C[Select Crop Type]
  B -->|2. Seed Input| C
  C --> D[Enter Land Size]
  D --> E[System Calculates Inputs]
  E --> F[Match with Nearest Supplier]
  F --> G[Send SMS to Farmer]
  G --> H[Log Session to Database]
  H --> I[Show USSD "Thank you" message]

`





