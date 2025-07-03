```mermaid
sequenceDiagram
    participant User
    participant USSD Gateway
    participant Backend (Node.js)
    participant Database
    participant SMS Gateway
    participant Web App

    User->>USSD Gateway: Dial *123#
    USSD Gateway->>Backend (Node.js): Forward session (phone, input)
    Backend (Node.js)->>Database: Fetch crop data, location rules
    Database-->>Backend (Node.js): Crop recommendation
    Backend (Node.js)->>SMS Gateway: Send SMS with recommendation + web link
    SMS Gateway-->>User: "Use maize. More info: agriapp.link/rec/1234"
    
    Note over User: User opens link on smartphone
    User->>Web App: Access mobile-friendly recommendation page
    Web App->>Backend (Node.js): Fetch recommendation details
    Backend (Node.js)->>Database: Query rec, suppliers, weather
    Database-->>Backend (Node.js): Result set
    Backend (Node.js)-->>Web App: Return JSON
    Web App-->>User: Render UI (crop, supplier, map, weather)
    
    User->>Web App: Submits feedback (optional)
    Web App->>Backend (Node.js): Store feedback
    Backend (Node.js)->>Database: Log transaction
```
### Explain Web App Sequence Diagram

1. **User Interaction via USSD:**
   The user initiates the process by dialling a USSD code (e.g., \*123#) on their phone. The USSD Gateway receives the request and forwards the session details, including the user’s phone number and input, to the backend Node.js server.

2. **Backend Processing and Recommendation Generation:**
   The backend queries the database to fetch crop data and relevant location-specific rules. It then generates a crop recommendation tailored to the user’s input.

3. **Sending SMS with Recommendation and Web Link:**
   The backend sends the recommendation and a personalised URL to the SMS Gateway, which forwards this SMS to the user’s phone.

4. **User Accesses Mobile Web App:**
   The user clicks the link in the SMS, opening the mobile-friendly web application. The web app requests detailed recommendation data from the backend.

5. **Backend Provides Detailed Data:**
   The backend retrieves comprehensive information from the database, including crop advice, local suppliers (with GPS or LGA), and optionally weather data. This data is sent back to the web app.

6. **Web App Renders UI:**
   The web app displays detailed crop recommendations, supplier contacts, maps, and other resources.

7. **Optional Feedback Submission:**
   The user can submit feedback through the web app, which is sent back to the backend and logged in the database for analytics and future improvements.

This sequence ensures accessibility for all users via USSD while providing enhanced features and richer content through the web app for smartphone users.
