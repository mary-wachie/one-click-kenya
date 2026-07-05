# one-click-kenya
> **One Platform. Every Payment.**

One Click Kenya is a modern fintech payment platform designed to simplify digital payments for businesses and individuals across Kenya. The platform enables merchants to securely collect payments through M-Pesa, Airtel Money, bank transfers, and, in future releases, debit and credit cards.

The project is being built as a scalable payment gateway with a secure backend, intuitive merchant dashboard, administrative portal, and robust API integrations. It is designed to serve SMEs, e-commerce businesses, schools, SACCOs, churches, NGOs, freelancers, and enterprise organizations.

---

# Features

## Merchant Management

* Merchant registration
* Merchant authentication (JWT)
* Business profile management
* KYC verification
* User roles and permissions

## Payment Collection

* M-Pesa STK Push
* Payment Links
* QR Code Payments
* Airtel Money Integration
* Bank Transfer Support
* Card Payments (Planned)

## Transaction Management

* Real-time transaction processing
* Transaction history
* Payment status tracking
* Refund management
* Transaction search

## Settlement System

* Automated settlements
* Merchant payouts
* Settlement reports
* Fee calculation

## Reporting

* Daily reports
* Monthly reports
* Revenue analytics
* Transaction exports (CSV/PDF)

## Notifications

* Email notifications
* SMS notifications
* Payment confirmations
* Settlement alerts

## Administration

* Merchant approval
* KYC review
* Transaction monitoring
* Fraud monitoring
* User management
* Audit logs

---

# Technology Stack

## Backend

* NestJS
* TypeScript
* PostgreSQL
* TypeORM
* JWT Authentication
* Redis
* Docker

## Frontend

* React
* TypeScript
* Tailwind CSS
* React Router
* Axios

## Infrastructure

* Docker Compose
* Nginx
* PostgreSQL
* Redis

## Integrations

* Safaricom M-Pesa Daraja API
* Airtel Money API
* Email Service
* SMS Gateway

---

# Project Structure

```text
one-click-kenya/

├── backend/
├── frontend/
├── infrastructure/
├── docs/
├── scripts/
├── database/
├── .github/
├── docker-compose.yml
├── README.md
└── LICENSE
```

---

# Installation

## Clone the repository

```bash
git clone https://github.com/your-username/one-click-kenya.git
```

## Navigate to the project

```bash
cd one-click-kenya
```

## Start the application

```bash
docker compose up --build
```

Or install dependencies manually.

### Backend

```bash
cd backend
npm install
npm run start:dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

# Environment Variables

Create a `.env` file in the backend directory.

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=password
DB_NAME=one_click_kenya

JWT_SECRET=your_secret_key

MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_CALLBACK_URL=
MPESA_BASE_URL=https://sandbox.safaricom.co.ke
```

---

# Development Roadmap

## Phase 1

* Project setup
* Authentication
* Merchant management
* Database configuration

## Phase 2

* M-Pesa integration
* Payment links
* Transactions
* Callback processing

## Phase 3

* Merchant dashboard
* Reporting
* Settlements
* Refunds

## Phase 4

* Admin dashboard
* KYC
* Fraud monitoring
* User management

## Phase 5

* Airtel Money integration
* Card payments
* Redis queues
* Docker deployment
* CI/CD
* Monitoring

---

# API Overview

## Authentication

```
POST /api/auth/register
POST /api/auth/login
```

## Merchant

```
GET /api/merchant/profile
PUT /api/merchant/profile
```

## Payments

```
POST /api/payments/stk-push
POST /api/payments/payment-link
POST /api/payments/refund
```

## Transactions

```
GET /api/transactions
GET /api/transactions/:id
```

## Reports

```
GET /api/reports/daily
GET /api/reports/monthly
```

---

# Security

One Click Kenya follows industry best practices, including:

* JWT Authentication
* Password hashing with bcrypt
* HTTPS/TLS encryption
* Role-Based Access Control (RBAC)
* Audit logging
* Secure API design
* Input validation
* Rate limiting

Future releases will target PCI-DSS compliance for card payment processing.

---

# Vision

Our vision is to build Kenya's next-generation digital payments platform by providing businesses with a fast, secure, and reliable payment infrastructure that is simple to integrate and easy to use.

---

# Contributing

Contributions are welcome.

Please create a feature branch, submit a pull request, and ensure all tests pass before requesting a review.

---

# License

This project is licensed under the MIT License.

---

# Contact

**Project:** One Click Kenya

**Status:** In Active Development

Building the future of digital payments in Kenya—one click at a time.
