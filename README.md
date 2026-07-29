# Introducing Streamline

A full-stack web-based **library management system** that digitizes library operations by letting members search and borrow books, staff manage borrowing requests and reports, and admins oversee inventory and staff accounts. It supports three distinct user types:

- **Members** can register, log in, search the catalog by title/author/publisher/ISBN/genre, browse popular books, and request to borrow.
- **Staff** can log in separately to review pending borrow requests (approve/reject) and generate full borrowing history reports.
- **Admins** can log in to manage book inventory (flagging and restocking low-copy books) and register new staff accounts.

The system is built as a **React + Vite** single-page frontend communicating with a **Node.js + Express** backend, backed by a **MySQL** database.

## Purpose

Libraries relying on manual processes for tracking borrowing, inventory, and staff approvals face slow, error-prone workflows. This project was built to design a role-based system from the ground up. Separating member, staff, and admin permissions cleanly while implementing real-world features like uniqueness validation on signup, dynamic book search/filtering, and approval workflows, giving hands-on experience with full-stack architecture, relational data modeling, and REST API design.

## How It Works

### Setup

1. Clone this repo to your local machine.
2. Install dependencies for both frontend and backend:
```bash
   npm install
```
3. Create a database in MySQL. Then set up the MySQL database using the schema (tables: `user`, `Staff`, `admin`, `book`, `membership`, `borrow`, `bookRequest`).
4. Create an .env file for the backend (in server folder) and add the following:
```bash
   DB_HOST="<your-mysql-host>"
   DB_USER="<your-mysql-user>"
   DB_PASS="<your-mysql-password>"
   DB_NAME="<your-mysql-database>"
   PORT="any port you want to use for the backend server"
```
5. Start the backend server:
```bash
   node server.js
```
6. Start the frontend dev server:
```bash
   npm run dev
```
7. Visit the app at `http://localhost:5173`.

### Core User Flows

- **Sign Up:** New members register with name, email, phone, address, and password. Backend validates that email and phone are unique before creating the account.
- **Search & Browse:** Members can search books by title, author, publisher, ISBN, or genre, and view the 10 most popular titles on load.
- **Borrow Request:** Members initiate a borrow via the book catalog; staff review and approve/reject these requests from a dedicated dashboard.
- **Staff Reporting:** Staff can generate a full borrowing history report — showing who borrowed what, when, and its return status.
- **Admin Inventory Management:** Admins view books flagged as needing more copies, add stock, or dismiss the flag.
- **Admin Staff Management:** Admins can register new staff accounts with the same validation rigor as member signup.

### Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| Routing | React Router DOM |
| API Calls | fetch / axios |
| Backend | Node.js + Express |
| Database | MySQL |