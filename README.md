# Expense Tracker Web

A responsive web dashboard built with **Next.js (App Router)**, **TypeScript**, and **Tailwind CSS** to manage personal finances, connected to the `expense-tracker-api` Express.js backend.

## Features
- **JWT Authentication:** Login flow with persistent Bearer token handling and automatic session expiration redirect.
- **Category Management:** Create and organize income and expense categories.
- **Wallet Tracking:** Manage multiple payment accounts (Cash, Bank, E-Wallet, Credit Card) and track balances.
- **Monthly Budgeting:** Set and monitor monthly spending limits per expense category.

## Tech Stack
- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Backend API:** Express.js REST API (`expense-tracker-api`)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/dimasislami/expense-tracker-web.git
   cd expense-tracker-web

   npm install

   NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1

   npm run dev -- -p 3001
   ```
