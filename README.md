<div align="center">

<a href="https://finance-advisor-wine.vercel.app">
  <img src="docs/readme/hero.svg" alt="FinanceAI - AI Personal Finance Advisor" width="100%">
</a>

<br>

<a href="https://finance-advisor-wine.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2800&pause=900&color=818CF8&center=true&vCenter=true&width=640&lines=Track+income+and+expenses+in+rupees;Scan+a+bill+photo+to+fill+the+expense+form;Budget+alerts+at+80%25+and+100%25;Ask+an+AI+that+reads+your+real+numbers;Share+a+family+workspace+with+roles" alt="What FinanceAI does">
</a>

<br><br>

<a href="https://finance-advisor-wine.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-finance--advisor--wine.vercel.app-6366F1?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>

<br>

<img src="https://img.shields.io/badge/Laravel_8-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 8">
<img src="https://img.shields.io/badge/PHP_8.2-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.2">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=black" alt="Alpine.js">
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js">
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini">
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
<img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="MIT License">

<br><br>

**[Features](#-features)** &nbsp;·&nbsp;
**[Screenshots](#-screenshots)** &nbsp;·&nbsp;
**[How it works](#-how-it-works)** &nbsp;·&nbsp;
**[Run it locally](#-run-it-locally)** &nbsp;·&nbsp;
**[Deployment](#-deployment)** &nbsp;·&nbsp;
**[Team](#-team)**

</div>

<br>

<div align="center">
  <img src="docs/readme/tour.gif" alt="A tour of FinanceAI: dashboard, receipt scanning, budgets, reports, AI advisor, family workspace and admin dashboard" width="88%">
  <br>
  <sub>Dashboard → receipt scanning → budgets → reports → AI advisor → family workspace → admin</sub>
</div>

<br>

## 💡 About

Many people track their money in notebooks or spreadsheets, or not at all. They only find out they have overspent at the end of the month, and nobody gives them advice based on their own spending.

**FinanceAI** brings money tracking, budgeting and reports together with an **AI advisor that reads your real figures**. You record income and expenses, set a monthly limit for each category, and see where you stand on one dashboard. Google Gemini adds six helpers on top. Every one of them **checks the AI's answer and falls back to built-in rules** if Gemini is unavailable, so the app keeps working.

> Built as the MCA Semester III project at **Ahmedabad Institute of Technology** (affiliated to Gujarat Technological University).

<br>

## ✨ Features

### 🤖 Six AI features, all with a safe fallback

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>💬 AI advisor chat</h4>
      Ask questions in plain language. Answers are built from <b>your own</b> income, expenses, budgets and goals, and live crypto prices from CoinGecko are added when you ask about markets.
    </td>
    <td width="50%" valign="top">
      <h4>📝 Monthly summary</h4>
      A short note on the dashboard comparing this month with last month: what changed, which category drove it and how much you kept.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>🏷️ Category suggestion</h4>
      Type a title like <i>"Swiggy order"</i> or <i>"Apollo Pharmacy"</i> and the category is picked for you. Common Indian merchants are matched instantly, and Gemini handles the rest.
    </td>
    <td valign="top">
      <h4>📷 Receipt scanning</h4>
      Upload a photo of a bill. Gemini Vision reads the grand total, shop, date and category, the app checks each value, and the form is filled in for you to review.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>📊 Report explanation</h4>
      For any report period, one click gives a plain-language explanation of the numbers and charts.
    </td>
    <td valign="top">
      <h4>🔔 Budget alerts</h4>
      When a category crosses 80% or 100% of its monthly limit, you get one alert for each level, written from the real figures.
    </td>
  </tr>
</table>

### 🧰 Everything else

| | Feature | What you get |
|:-:|---|---|
| 💰 | **Income & expenses** | Add, edit, filter and search entries; money shown in Indian format (₹19,60,614) |
| 🎯 | **Budgets** | A monthly limit per category, with progress bars and on-pace warnings |
| 📈 | **Dashboard & reports** | Charts for income vs expenses and category split, savings rate and a financial health score |
| 📄 | **PDF statements** | Download clean income and expense statements |
| 👨‍👩‍👧 | **Family workspaces** | Invite members by email link; roles are owner, admin and member; personal entries stay private |
| 🔔 | **Notifications** | Every budget alert in one inbox, with read and unread status |
| 💳 | **Subscription plans** | Starter, Pro and Premium plans (demo checkout, no real payment) |
| 🛡️ | **Admin panel** | Platform dashboard; block, unblock or delete users; activity log; contact messages; platform PDF report |
| 🔐 | **Security** | Hashed passwords, CSRF protection, role checks, blocked-user checks and soft deletes |

<br>

## 🔍 How it works

<div align="center">
  <img src="docs/readme/receipt-flow.svg" alt="Receipt scanning in four steps" width="100%">
  <br><br>
  <img src="docs/readme/budget-alert.svg" alt="Budget alerts at 80% and 100%" width="100%">
</div>

### Architecture

```mermaid
flowchart LR
    U([👤 User / Admin<br/>browser]) -->|HTTPS| V[Vercel<br/>Mumbai · bom1]
    V --> L[Laravel 8<br/>routes · middleware]
    L --> C[Controllers<br/>User · Admin · Auth]
    C --> S[Services<br/>Budget · Report · Family · Stability]
    C --> AI[AI services<br/>AiInsight · Gemini · ContextBuilder<br/>IntentClassifier · MarketData]
    S --> DB[(MySQL<br/>Aiven · 22 tables)]
    AI --> DB
    AI -->|text + vision| G[[Google Gemini API]]
    AI -->|crypto prices| CG[[CoinGecko API]]
    C --> PDF[DomPDF<br/>statements]
    C --> B[Blade + Tailwind<br/>Alpine.js · Chart.js]

    style G fill:#8E75B2,color:#fff,stroke:#8E75B2
    style CG fill:#16A34A,color:#fff,stroke:#16A34A
    style DB fill:#4479A1,color:#fff,stroke:#4479A1
    style V fill:#000,color:#fff,stroke:#000
```

### Main tables

```mermaid
erDiagram
    USERS ||--o{ INCOMES : records
    USERS ||--o{ EXPENSES : records
    USERS ||--o{ BUDGETS : sets
    USERS ||--o{ ALERTS : receives
    USERS ||--o{ AI_CHATS : sends
    USERS ||--o{ FINANCIAL_GOALS : plans
    USERS ||--o{ USER_SUBSCRIPTIONS : has
    PLANS ||--o{ USER_SUBSCRIPTIONS : "chosen in"
    USERS ||--o{ FAMILIES : creates
    FAMILIES ||--o{ FAMILY_MEMBERS : has
    USERS ||--o{ FAMILY_MEMBERS : joins
    FAMILIES ||--o{ FAMILY_INVITES : sends
    FAMILIES ||--o{ INCOMES : shares
    FAMILIES ||--o{ EXPENSES : shares

    USERS {
        bigint id PK
        string name
        string email
        string role
        bool is_blocked
    }
    EXPENSES {
        bigint id PK
        bigint user_id FK
        bigint family_id FK
        string title
        string category
        decimal amount
        date expense_date
    }
    INCOMES {
        bigint id PK
        bigint user_id FK
        bigint family_id FK
        string source
        string category
        decimal amount
        date income_date
    }
    BUDGETS {
        bigint id PK
        bigint user_id FK
        string category
        decimal monthly_limit
        int alert_level
    }
    FAMILY_MEMBERS {
        bigint id PK
        bigint family_id FK
        bigint user_id FK
        enum role
    }
```

<sub>The full data dictionary for all 22 tables is in the <a href="AI_Personal_Finance_Advisor_Report.pdf">project report</a>.</sub>

<br>

## 📸 Screenshots

| Home | User dashboard |
|:-:|:-:|
| <img src="docs/readme/screens/home.jpg" alt="Home page"> | <img src="docs/readme/screens/dashboard.jpg" alt="User dashboard"> |
| **Add expense with receipt scanning** | **Budgets** |
| <img src="docs/readme/screens/add-expense-scan.jpg" alt="Add expense with receipt scanning"> | <img src="docs/readme/screens/budgets.jpg" alt="Budgets"> |
| **Reports & AI explanation** | **AI advisor** |
| <img src="docs/readme/screens/reports.jpg" alt="Reports and AI explanation"> | <img src="docs/readme/screens/ai-advisor.jpg" alt="AI advisor chat"> |

<details>
<summary><b>More screenshots</b> (income, expenses, family workspace, admin)</summary>
<br>

| Add income | Income |
|:-:|:-:|
| <img src="docs/readme/screens/add-income.jpg" alt="Add income"> | <img src="docs/readme/screens/income.jpg" alt="Income list"> |
| **Expenses** | **Family workspace** |
| <img src="docs/readme/screens/expenses.jpg" alt="Expenses list"> | <img src="docs/readme/screens/family.jpg" alt="Family workspace"> |
| **Admin dashboard** | |
| <img src="docs/readme/screens/admin-dashboard.jpg" alt="Admin dashboard"> | |

</details>

<br>

## 🛠️ Tech stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=laravel,php,mysql,tailwind,js,vercel,git&perline=7" alt="Laravel, PHP, MySQL, Tailwind, JavaScript, Vercel, Git">
</div>

<br>

| Layer | Technology |
|---|---|
| Back end | Laravel 8 · PHP 8.2 · Eloquent ORM · Sanctum |
| Front end | Blade templates · Tailwind CSS 3.4 · Alpine.js · Chart.js · Laravel Mix |
| AI | Google Gemini (text and vision) · CoinGecko market prices |
| Database | MySQL · 22 tables created by Laravel migrations |
| Documents | DomPDF for statements and admin reports |
| Audit | Spatie Laravel Activitylog |
| Hosting | Vercel (`vercel-php` runtime, Mumbai region) · Aiven managed MySQL |

<details>
<summary><b>Project structure</b></summary>

```text
app/
├── Http/Controllers/
│   ├── Admin/          dashboard, users, activity log, reports, contact messages
│   ├── User/           dashboard, income, expenses, budgets, reports, family, AI chat, AI insights
│   └── AuthController  login, register, logout
├── Services/
│   ├── Ai/             GeminiService, AiInsightService, ContextBuilderService,
│   │                   IntentClassifier, MarketDataService, ResponseProcessor
│   ├── BudgetService   limits, progress, 80% / 100% alerts
│   ├── ReportService   report data and charts
│   └── Family*Service  workspaces and invites
└── Models/             User, Income, Expense, Budget, Family, FamilyMember, ...
database/migrations/    every table, in order
resources/views/        Blade pages (user, admin, emails, PDFs)
api/index.php           Vercel entry point
scripts/                migrate_production.ps1 (runs migrations on the live database)
```
</details>

<br>

## 🚀 Run it locally

**You need:** PHP 8.x, Composer, Node.js and MySQL (XAMPP works).

```bash
# 1. Get the code
git clone https://github.com/hetvi-prajapati/finance-advisor.git
cd finance-advisor

# 2. Install packages
composer install
npm install

# 3. Create your settings file
cp .env.example .env
php artisan key:generate
```

Open `.env` and fill in your database details (`DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`). Add `GEMINI_API_KEY` to turn on the AI features. Without a key the app still runs and uses its built-in rules.

```bash
# 4. Create the tables (subscription plans are added automatically)
php artisan migrate

# 5. Build the styles and start the server
npm run dev
php artisan serve
```

Open **http://localhost:8000** and register an account.

> **Admin access:** set `role` to `admin` for your user in the `users` table, then log in again to see the admin panel.

<br>

## ☁️ Deployment

The live site runs on **Vercel** in the Mumbai region (`bom1`), using the community `vercel-php` runtime set in [`vercel.json`](vercel.json). All requests go to [`api/index.php`](api/index.php), and static CSS and JS are served from `public/` with long cache headers. The database is **Aiven MySQL** over SSL.

Vercel does not run migrations. After deploying a change that adds a migration, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\migrate_production.ps1
```

It asks for the Aiven connection details when it runs, so no password is stored in files.

<br>

## 📚 Documentation

| Document | What's inside |
|---|---|
| [Project report (PDF)](AI_Personal_Finance_Advisor_Report.pdf) | Objectives, data dictionary, system diagrams, AI design, screens, limitations, future scope |
| [Presentation (PDF)](AI_Personal_Finance_Advisor.pdf) | The project slides |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Back-end design and services |
| [FRONTEND_ARCHITECTURE.md](FRONTEND_ARCHITECTURE.md) | UI and rendering approach |
| [SECURITY.md](SECURITY.md) | How to report a security issue |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |

<br>

## 👥 Team

<div align="center">

| | Name | Role |
|:-:|---|---|
| 👩‍💻 | **Hetvi Prajapati** | Developer |
| 👩‍💻 | **Janvi Patel** | Developer |
| 👩‍💻 | **Parthvi Panchal** | Developer |
| 🎓 | **Prof. Naisargi Oza** | Project guide |

**Department of Computer Application · Ahmedabad Institute of Technology**<br>
<sub>Affiliated to Gujarat Technological University · Approved by AICTE · MCA Semester III</sub>

</div>

<br>

<div align="center">

If you like this project, please give it a ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,100:7C3AED&height=120&section=footer" width="100%" alt="">

</div>
