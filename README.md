# 💰 Budget Tracker

**Client-Side Personal Budget & Expense Management Application**

[![React](https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-f7df1e?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Storage](https://img.shields.io/badge/Storage-localStorage-10b981?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

Budget Tracker is a lightweight, client-side personal finance application built with React and Vite. It allows users to create category-based budgets, log expenses, monitor category spending progress, and track aggregated totals—all persisted locally in browser storage via React Context and a custom `useLocalStorage` hook without requiring an external backend.

---

## 🎥 Demo

![Budget Tracker Demo](./docs/budget-tracker_Demo.gif)

---

## ✨ Key Features

- **Category Budget Creation (`AddBudgetModal`):** Define custom spending categories with tailored maximum budget limits.
- **Flexible Expense Logging (`AddExpenseModal`):** Add individual expenses with descriptions and amounts, assigning them to specific budget categories or leaving them uncategorized.
- **Visual Budget Progress Cards (`BudgetCard`):** Track real-time spending ratios and remaining balances per category.
- **Uncategorized & Total Rollups (`UncategorizedBudgetCard`, `TotalBudgetCard`):** Automatically group uncategorized transactions and calculate total spending against your overall budget ceiling.
- **Expense History & Management (`ViewExpensesModal`):** Inspect itemized expense lists for any category and delete individual transactions or entire budget categories.
- **Zero-Backend Persistence (`useLocalStorage` & `BudgetsContext`):** Synchronizes all budgets and expenses automatically to browser `localStorage` so data persists across page reloads and sessions.

---

## 🛠️ Tech Stack

- **Frontend:** React (Hooks & Context API)
- **Build Tool:** Vite
- **State Persistence:** Browser `localStorage` (via custom `useLocalStorage` hook)
- **Code Quality:** ESLint

---

## 📂 Project Structure

```text
budget-tracker/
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
│   ├── main.jsx                        # React DOM entry point
│   ├── utils.js                        # Currency and helper formatting utilities
│   ├── favicon.png                     # Application icon
│   └── budget-tracker_Demo.gif         # Walkthrough preview
├── .eslintrc.json                      # ESLint rules configuration
├── index.html                          # HTML entry template
├── vite.config.js                      # Vite configuration
└── package.json
```

---

## 🚀 Local Development

### 1. Clone the repository
```bash
git clone [https://github.com/Yeshwanth-kr/budget-tracker.git](https://github.com/Yeshwanth-kr/budget-tracker.git)
cd budget-tracker
```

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
