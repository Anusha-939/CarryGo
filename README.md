# CarryGo
CarryGo is a logistics management system that integrates an Angular front‑end with a Spring Boot back‑end. It provides delivery tracking, user management, and a responsive interface, demonstrating smooth integration between UI and database services with a focus on clean design and functional workflow.

## Features
- Secure user authentication and role management
- Delivery tracking dashboard with real‑time updates
- Fare estimation and transaction management
- Notifications and ratings system
- Wallet integration for digital payments
- WebSocket and SSE support for live communication

---

## 🛠 Tech Stack
- **Frontend:** Angular  
- **Backend:** Spring Boot  
- **Database:** MySQL  
- **Tools & Build:** Maven, Docker  
- **Version Control:** Git & GitHub

---

## ⚙️ Setup Instructions
1. **Clone the repository**
   ```bash
   git clone https://github.com/Anusha-939/CarryGo.git
   cd CarryGo

2. **Backend Setup (Spring Boot)**
    Navigate to CarryGo-BackEnd
    Configure database settings in application.properties
    Run the application:
      >mvn spring-boot:run

3. **Frontend Setup (Angular)**
    Navigate to CarryGo-FrontEnd
    Install dependencies:
      >npm install
    
    Start the Angular app:
      >ng serve

    Access the app at http://localhost:4200

📂 **Project Structure**

CarryGo-BackEnd/ → Spring Boot services, controllers, models, repositories
CarryGo-FrontEnd/ → Angular components, services, and UI assets
