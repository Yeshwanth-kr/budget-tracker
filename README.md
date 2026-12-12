# 💰 Budget Tracker

**Client-Side Personal Budget & Expense Management Application**

[![Live Demo](https://img.shields.io/badge/Live-budget.yeshwanth.net-0d6efd?style=flat-square&logo=vercel&logoColor=white)](https://budget.yeshwanth.net/)
[![React](https://img.shields.io/badge/React_19-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite_8-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-7952b3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/Yeshwanth-kr/budget-tracker/actions)
[![Storage](https://img.shields.io/badge/Storage-localStorage-10b981?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

Budget Tracker is a lightweight, privacy-first personal finance application built with React 19 and Vite 8. It allows users to create category-based budgets, log itemized expenses, monitor spending progress, and track aggregated totals—persisted locally in browser storage via React Context and a custom `useLocalStorage` hook without requiring an external database.

🔗 **Live Application:** [budget.yeshwanth.net](https://budget.yeshwanth.net/)

---

## 🎥 Demo

![Budget Tracker Demo](./docs/budget-tracker_Demo.gif)

---

## ✨ Key Features

- **Category Budget Creation (`AddBudgetModal`):** Define custom spending categories with tailored maximum budget limits.
- **Flexible Expense Logging (`AddExpenseModal`):** Add individual expenses with descriptions and amounts, assigning them to specific budget categories or an automatic **Uncategorized** bucket.
- **Visual Budget Progress Cards (`BudgetCard`):** Track real-time spending ratios, color-coded threshold bars, and remaining balances per category.
- **Uncategorized & Total Rollups (`UncategorizedBudgetCard`, `TotalBudgetCard`):** Automatically group uncategorized transactions and calculate total spending against your overall budget ceiling.
- **Expense History & Management (`ViewExpensesModal`):** Inspect itemized expense lists for any category and delete individual transactions or entire budget categories.
- **Zero-Backend Persistence (`useLocalStorage` & `BudgetsContext`):** Synchronizes all budgets and expenses automatically to browser `localStorage` so data persists across sessions.
- **SEO & Agentic Discovery Ready:** Ships with structured JSON-LD (`WebApplication`), `sitemap.xml`, `robots.txt`, `llms.txt`, and an ARD-compliant `.well-known/ard.json` manifest.

---

## 🛠️ Tech Stack & DevOps

- **Frontend:** React 19 (Hooks & Context API), Bootstrap 5.3, React-Bootstrap, Nanoid
- **Build & Tooling:** Vite 8 (Rolldown), ESLint 10 (Flat Config)
- **Containerization:** Multi-stage Docker build (`node:22-alpine` -> hardened `nginx:stable-alpine`)
- **CI/CD & Quality Gates:** GitHub Actions (ESLint, Vite production build, Trivy security scanning, Vercel CLI deployment, and Lighthouse CI audits)
- **Dependency Automation:** Dependabot weekly updates (`npm`, `github-actions`, `docker`) with automated PR merging

---

## 📂 Project Structure

```text
budget-tracker/
├── .github/
│   ├── workflows/              # CI security checks, Vercel deployment & Lighthouse CI pipelines
│   └── dependabot.yml          # Automated weekly dependency & Docker image updates
├── docs/
│   └── budget-tracker_Demo.gif # Walkthrough preview
├── public/
│   ├── .well-known/
│   │   └── ard.json            # Agentic Resource Discovery (ARD) manifest
│   ├── favicon.png             # Application icon
│   ├── llms.txt                # LLM & AI agent documentation
│   ├── robots.txt              # Crawler directives
│   └── sitemap.xml             # XML sitemap
├── src/
│   ├── components/
│   │   ├── AddBudgetModal.jsx          # Modal form to create new budget categories
│   │   ├── AddExpenseModal.jsx         # Modal form to log categorized or uncategorized expenses
│   │   ├── BudgetCard.jsx              # Category card displaying current spend vs. max limit
│   │   ├── TotalBudgetCard.jsx         # Aggregated summary card across all budgets
│   │   ├── UncategorizedBudgetCard.jsx # Dedicated card for uncategorized expenses
│   │   └── ViewExpensesModal.jsx       # Modal to inspect and delete expenses or budgets
│   ├── context/
│   │   └── BudgetsContext.jsx          # Global state provider for budgets and expenses
│   ├── hooks/
│   │   └── useLocalStorage.jsx         # Custom hook syncing React state with localStorage
│   ├── App.jsx                         # Main dashboard layout and modal triggers
│   ├── main.jsx                        # React 19 DOM entry point
│   └── utils.js                        # Currency and helper formatting utilities
├── Dockerfile                  # Multi-stage Node + Nginx production container build
├── eslint.config.js            # ESLint 10 flat configuration
├── index.html                  # HTML entry template with Open Graph & JSON-LD metadata
├── package.json
├── vercel.json                 # SPA routing rewrites & security/cache headers
└── vite.config.js              # Vite configuration
```

## 🚀 Local Development

### 1. Clone the repository
```bash
git clone [https://github.com/Yeshwanth-kr/budget-tracker.git](https://github.com/Yeshwanth-kr/budget-tracker.git)
cd budget-tracker
```
## 🐳 Docker Deployment

Build and run the production Nginx container locally:
```bash
docker build -t budget-tracker:latest .
docker run -d -p 8080:80 --name budget-tracker budget-tracker:latest
```
The application will be available at http://localhost:8080.

## ⚙️ CI/CD & Quality Automation
- Pull Request & Push Checks: Every commit runs `npm ci`, ESLint (`--max-warnings 0`), a Vite production build, and a Trivy vulnerability scan.
- Production Pipeline: Merges to `main` deploy to Vercel via CLI and run automated Lighthouse CI audits against https://budget.yeshwanth.net.
- Branch Protection: `main` is protected by a strict ruleset requiring up-to-date branches and passing status checks before merging.

### 2. Install dependencies
```bash
npm install
```

### 3. Start the development server
```bash
npm run dev
```

### 4. Lint and build for production
```bash
npm run lint
npm run build
```

---

## 👤 Author

**V Yeshwanth Krishna**  
- Portfolio: [yeshwanth.net](https://yeshwanth.net)  
- GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)  
- LinkedIn: [linkedin.com/in/yeshwanth-kr](https://linkedin.com/in/yeshwanth-kr)
