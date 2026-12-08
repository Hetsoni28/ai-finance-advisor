# 🏗️ System Architecture & Backend Design
**FinanceAI Advisor (Enterprise Edition)**

This document serves as the master architectural blueprint for the FinanceAI backend. It details the system design, the database entity relationships, the service layer pattern, and third-party AI integrations.

---

## 1. High-Level System Flow
The platform is designed around a decoupled, API-driven architecture that separates the client interface from the core AI and financial calculation engines.

```mermaid
graph TD;
    subgraph Client_Tier [Client Tier]
        Browser[Web Browser / Mobile]
    end

    subgraph API_Gateway [API Gateway & Security]
        Route[Laravel Routing]
        Auth{Sanctum Auth}
        Middleware[Role/Family Middleware]
    end

    subgraph Service_Layer [Service Layer]
        Dashboard[Family Dashboard Service]
        Metrics[Financial Metrics Service]
        Report[DOMPDF Report Service]
        AI_Layer[AI Orchestration Layer]
    end

    subgraph External_APIs [External APIs]
        Gemini[Google Gemini API]
        AlphaVantage[Alpha Vantage API]
        CoinGecko[CoinGecko API]
    end

    subgraph Data_Persistence [Data Persistence]
        MySQL[(MySQL Database)]
        Redis[(Redis Cache)]
    end

    Browser -->|HTTPS/JSON| Route
    Route --> Auth
    Auth -->|Valid Token| Middleware
    Middleware --> Dashboard
    Middleware --> Metrics
    Middleware --> Report
    Middleware --> AI_Layer

    Dashboard --> MySQL
    Metrics --> MySQL
    Report --> MySQL

    AI_Layer -->|Prompt Engine| Gemini
    AI_Layer -->|Market Snapshot| CoinGecko
    AI_Layer -->|Stock Data| AlphaVantage

    Dashboard -.->|Cache Data| Redis
```

---

## 2. Database Entity-Relationship Diagram (ERD)
The database is structured to support **secure multi-tenancy** (Workspaces/Families), robust financial ledgering, and AI chat history.

```mermaid
erDiagram
    USERS ||--o{ INCOMES : "tracks"
    USERS ||--o{ EXPENSES : "tracks"
    USERS ||--o{ FAMILY_MEMBERS : "belongs to"
    USERS ||--o{ AI_CHATS : "initiates"
    USERS ||--o{ ACTIVITY_LOG : "audits"
    
    FAMILIES ||--o{ FAMILY_MEMBERS : "contains"
    FAMILIES ||--o{ FAMILY_INVITES : "issues"
    FAMILIES ||--o{ INCOMES : "shared across"
    FAMILIES ||--o{ EXPENSES : "shared across"

    USERS {
        int id PK
        string name
        string email
        string password
        string role
        boolean is_admin
        boolean is_blocked
    }

    FAMILIES {
        int id PK
        string name
        string join_code
        int created_by FK
    }

    INCOMES {
        int id PK
        float amount
        string category
        date date
        int user_id FK
        int family_id FK
        boolean is_personal
    }

    EXPENSES {
        int id PK
        float amount
        string category
        date date
        int user_id FK
        int family_id FK
        boolean is_personal
    }

    AI_CHATS {
        int id PK
        int user_id FK
        text user_prompt
        text ai_response
        datetime created_at
    }

    ACTIVITY_LOG {
        int id PK
        string log_name
        string description
        int causer_id FK
        json properties
    }
```

---

## 3. The Service-Oriented Architecture (SOA)
To prevent "Fat Controllers" and ensure maintainability, the backend relies on specialized Service Classes located in `app/Services/`. 

### Key Services
- **`FinancialMetricsService`**: Centralizes all mathematical calculations (Net Worth, Savings Rate, Monthly Burn Rate). By isolating this logic, both the AI agent and the Dashboard can query the exact same standardized metrics.
- **`FamilyDashboardService`**: Handles the complex data aggregation for multi-tenant views. It determines whether a user should see just their personal expenses, or the aggregated family ledger based on their active session context.
- **`MarketDataService`**: A dedicated API aggregator that fetches live stock/crypto prices, caches them in Redis (to respect third-party rate limits), and normalizes the data format for the AI engine.

---

## 4. AI Orchestration Engine
The most complex component of the backend is the AI integration. Instead of acting as a simple chatbot, the AI is deeply integrated into the user's financial context.

### The "Context-Injection" Pipeline:
1. **User Prompt:** The user asks a question (e.g., *"Can I afford a new car?"*).
2. **Context Compilation:** The backend secretly intercepts the request and compiles a hidden "System Prompt". This prompt contains:
   - The user's exact Net Worth.
   - Their top 3 spending categories from the last 30 days.
   - The live prices of Bitcoin and Gold (via `MarketDataService`).
   - A strict set of rules preventing the AI from hallucinating numbers or offering unregistered financial advice.
3. **Execution:** The combined package (User Prompt + Financial Context) is sent to the **Google Gemini API**.
4. **Parsing:** The Markdown response is intercepted, sanitized, and streamed back to the frontend UI.

---

## 5. Security & Multi-Tenancy (RBAC)
Because financial data is highly sensitive, the architecture enforces strict security boundaries at the ORM layer.

### Global Scopes & Isolation
- **Data Leaks Prevented:** Eloquent Models (`Expense`, `Income`) use explicit `where('user_id', auth()->id())` constraints at the controller level.
- **Family Isolation:** When operating in "Family Mode", the system checks the `family_members` pivot table before allowing cross-user queries. If a user tries to access an expense attached to a `family_id` they don't belong to, the middleware throws an instant 403 Forbidden.

### Immutable Audit Trails
- Every sensitive action (Login, Deleting an Expense, Generating an Invite Link) triggers an event caught by the `spatie/laravel-activitylog` package. This ensures the master Admin has a permanent, cryptographic record of all platform activity.

### Mass Assignment Protection
- Variables like `is_admin`, `role`, and `is_blocked` are strictly stripped from the `$fillable` arrays on the `User` model to prevent privilege escalation attacks during registration.

---

## 6. Infrastructure & Deployment
- **API Environment:** Vercel Serverless Functions.
- **Asset Pipeline:** Vite / Laravel Mix.
- **Database Hosting:** Aiven MySQL (Cloud) / XAMPP (Local).
- **Session State:** File-based locally, Redis/Database-backed in production.
