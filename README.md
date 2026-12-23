# Tewiwi Cashflow

**Financial Recording & Cashflow Assistant for Tewiwi Bakehouse**

A web-based financial management application designed to help Tewiwi Bakehouse manage business transactions, monitor cash flow, and keep track of upcoming payment obligations in one centralized platform.

🌐 **Live Demo:** [tewiwicashflow.shop](https://www.tewiwicashflow.shop)


## 📌 About the Project


Tewiwi Cashflow was developed to address the challenges of managing business finances using spreadsheets and manual calculations.

Tewiwi Bakehouse, a food and beverage business specializing in bakery products, handles various financial activities, including sales, operational expenses, raw material purchases, and employee salaries.

As transaction volumes grow, manual record-keeping can become time-consuming and increase the risk of errors.

This project aims to provide a more structured way to record transactions, monitor financial performance, and manage upcoming payment obligations through a centralized web application.

<img width="1915" height="905" alt="Screenshot 2026-11-19 112128" src="https://github.com/user-attachments/assets/7668c62c-5060-420b-8eb5-189dde3f9a20" />
<img width="1920" height="2823" alt="screencapture-tewiwicashflow-shop-2026-11-19-11_19_23" src="https://github.com/user-attachments/assets/2dd7f036-256f-4efc-90ef-ba44ac2464f4" />
<img width="1912" height="906" alt="Screenshot 2026-11-19 112044" src="https://github.com/user-attachments/assets/085a82d3-05f7-4b04-b0af-0500de97ccdd" />


## ✨ Features

### 1. Transaction Management
- Record income and expenses.
- Create, update, and delete transactions.
- Organize transactions using categories.
- Search transaction records.
- Filter transactions by type, category, and date range.
- Export transaction records to CSV and PDF.

### 2. Financial Dashboard & Analysis
Get an overview of business financial performance through an interactive dashboard.

- **Total Income:** Displays accumulated income.
- **Total Expenses:** Displays accumulated expenses.
- **Net Cashflow:** Shows the difference between income and expenses.
- **Transaction Count:** Displays the number of recorded transactions.
- **Income & Expense Trends:** Visualizes cash flow changes over time using line charts.
- **Category Breakdown:** Displays income and expense distributions using pie charts.

### 3. Upcoming Payment Obligations
Keep track of upcoming business payments.

- Create and manage payment obligations.
- Set payment amounts and due dates.
- Update or delete payment records.
- Record payments directly from existing obligations.

### 4. Authentication & User Management
- Secure login and authentication.
- Owner-controlled account registration.
- Owner can create employee accounts.
- Restricted registration access for internal business use.

## 🛠️ Tech Stack

### Frontend
- **React** – Building the user interface.
- **Vite** – Development environment and build tool.
- **Tailwind CSS** – Styling and responsive UI.
- **Axios** – HTTP requests and API integration.
- **Recharts** – Financial data visualization.

### Backend
- **Node.js** – JavaScript runtime.
- **Express.js** – REST API development.
- **Joi** – Request validation.
- **Swagger** – API documentation.

### Database & Authentication
- **Supabase** – PostgreSQL database and authentication.

### Deployment & Tools
- **Vercel** – Application and API deployment.
- **Git & GitHub** – Version control and source code management.

## 🏗️ Application Architecture

The application follows a separated frontend and backend architecture.

```text
                 Tewiwi Cashflow
                        |
             +----------+----------+
             |                     |
         Frontend               Backend
          (React)              (Express.js)
             |                     |
             |      Axios          |
             +---------------------+
                       |
                  REST API
                       |
                  Supabase
                       |
                PostgreSQL
```

The frontend communicates with the backend through REST API endpoints. The backend handles application requests, validation, and database operations using Supabase.

Authentication is handled through Supabase, with authenticated API requests using access tokens.

## 🚀 Live Application

Try the application:

**[https://www.tewiwicashflow.shop](https://www.tewiwicashflow.shop)**

Please contact me if you need demo account access.

## 📂 Related Repositories

This project is divided into two repositories:

| Repository | Description |
|---|---|
| [Frontend](https://github.com/vearmunn/tewiwi-cashflow-frontend) | React application and user interface |
| [Backend](https://github.com/vearmunn/tewiwi-cashflow-backend) | Express.js REST API |

**Backend API Base URL:**

https://tewiwi-cashflow-backend.vercel.app/

**API Documentation:**

To explore the Swagger API documentation, clone the backend repository, run the backend locally, and visit:

`http://localhost:3000/api-docs`

## 🎥 Project Presentation

- **Presentation Slides:** [View on Canva](https://canva.link/ljxf20t8qi3yz11)
- **Application Tutorial:** [Watch Usage Tutorial](https://youtu.be/huAx9Na70Y0)

## 📚 What I Learned

Developing Tewiwi Cashflow as an individual project gave me practical experience in full-stack web development, particularly in:

- Building responsive user interfaces using React and Tailwind CSS.
- Developing RESTful APIs with Express.js.
- Integrating frontend applications with backend services using Axios.
- Working with relational databases using Supabase PostgreSQL.
- Implementing authentication and access control.
- Validating API requests using Joi.
- Visualizing financial data using Recharts.
- Deploying frontend and backend applications using Vercel.
- Managing a full-stack project independently, from planning to deployment.

One important improvement during development was restricting account registration to the owner. Since the application is intended for internal business operations, controlling account creation helps ensure that only authorized users can access the system.

---

**Developed by [Firman Handi Pratama](https://github.com/vearmunn)**

*Dicoding Bootcamp Batch 15 – Full-Stack Web Developer Capstone Project*
