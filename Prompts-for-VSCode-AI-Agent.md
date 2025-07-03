You are an expert full-stack developer. Your task is to build GrowRight, a **Crop Advisory Application** with the following specifications:

### Tech Stack:
- Frontend: ReactJS (functional components + hooks), Bootstrap 5 or Tailwind CSS for styling, PWA support.
- Backend: Node.js with Express.js.
- ORM: Prisma for database access.
- Database: SQL Server (use Prisma schema to model).
- Deployment: Local dev environment initially.

Authentication: Explore A full Node.js auth example using JWT, key generation + middleware for Express.js

### Features to implement:

1. **User Management**:
   - User registration and login (phone number-based authentication).
   - User profile and preferences management.
   - Roles: Regular User and Admin.

2. **Crop Recommendations**:
   - Users input basic details (crop and location via GPS or LGA).
   - Backend fetches crop data and calculates personalised recommendations.
   - Recommendations were returned and displayed on the front end.

3. **Supplier Matching**:
   - Find and list suppliers matching the user’s location (GPS or LGA).
   - Display supplier details and contact info.

4. **Feedback System**:
   - Users can submit feedback on recommendations.
   - Feedback is stored and accessible by the Admin.

5. **Notification System**:
   - SMS notification integration placeholder (simulate SMS gateway).
   - Log notification status and history.

6. **Analytics & Logging**:
   - Log user actions like recommendations viewed and feedback submitted.
   - The admin uses a basic audit log to track important actions.

7. **PWA Features**:
   - Offline support with cached data.
   - Responsive design for mobile-friendly use.

### Development guidelines:

- Use Prisma schema to define all entities described (User, Crop, Recommendation, Supplier, Location, Feedback, Notification, UserPreferences, AdminStaff, AuditLog, PaymentSubscription, Analytics).
- Use Express.js routes to expose RESTful APIs.
- React frontend to consume APIs and manage state using React Context or Redux.
- Use Tailwind CSS or Bootstrap to build a clean, responsive UI.
- Implement service worker and manifest.json for PWA capabilities.
- Write clear, modular, and well-documented code.
- Include error handling and input validation, both frontend and backend.
- Include a README with setup instructions and usage.

### Deliverables:

- Prisma schema file.
- Express.js backend with API endpoints and database integration.
- React app with components, routing, and UI styling.
- PWA setup (service worker, manifest).
- Sample seed data scripts or scripts to initialise the DB.
- Documentation and instructions to run locally.

### Extend the Crop Advisory Application to a full Agribusiness Platform by implementing the following:

- Farm and Asset Management modules with CRUD APIs.
- Inventory and Supply Chain management, including procurement and stock tracking.
- Marketplace features to list, buy, and sell farm products.
- Financial transaction tracking and reports.
- User roles include task and work order management.
- Advanced analytics modules for forecasting and market insights.

Update the Prisma schema with these new entities and relationships  
Update backend API routes accordingly.  
Update the frontend React app with new pages, forms, and dashboards using Bootstrap or Tailwind.  
Maintain PWA features and mobile responsiveness.

Provide seed data for farms, inventory, and marketplace listings for testing.


Generate the Prisma schema and set up the Express backend with database connection and basic User CRUD APIs. Then, scaffold the React frontend with an authentication flow and UI layout using the chosen CSS framework.
