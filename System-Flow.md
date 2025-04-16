
---

## 📦 System Flow (Node.js + Sequelize + SMS Gateway)

1. USSD Gateway receives input → forwarded to Node.js backend
2. Backend handles session (`sessionId`, `phoneNumber`, etc.)
3. Database fetches crop data and calculates the recommendation
4. Matches supplier by GPS or LGA
5. Creates and sends SMS via gateway
6. Logs transaction for analytics and support

---
## 🧩 System Modules and Their Functionality

| Module           | Functionality                                                              |
|------------------|---------------------------------------------------------------------------|
| **Crop Engine**  | Maintains crop types, nutrient needs, dosage per hectare                  |
| **USSD Menu Logic** | Tree-structured menu with session tracking                                |
| **SMS Module**   | Delivers multilingual, personalized content                               |
| **Supplier Mapper** | Queries suppliers within radius of farmer’s location or LGA              |
| **Analytics Tracker** | Logs usage, crop trends, and geo-distribution                           |


## Flowchart
![image](https://github.com/user-attachments/assets/965f61e0-699b-4af2-be18-ef2a3f879426)

## Tech Stack Interaction Visual
![image](https://github.com/user-attachments/assets/35d4b611-e9c4-41de-8e67-33a9ed7aa507)





`





