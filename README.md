# POSventory – An Integrated Inventory Management and Point of Sale Platform

POSventory is a full-stack web application designed to simplify retail operations by combining point-of-sale (POS) billing, inventory management, store administration and sales analytics in a centralized platform. It provides dedicated workflows for administrators, store managers and cashiers.

## Key Features

- User authentication and role-based access control using Spring Security and JWT
- Multi-store and branch management
- Product, category and inventory management
- POS billing, order processing and refund management
- Customer and employee management
- Sales analytics and reporting dashboards
- Cashier shift management and reports
- Subscription and subscription plan management
- Razorpay and Stripe payment integration
- Email-based account workflows

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, JavaScript, Redux Toolkit, Tailwind CSS, Vite |
| Backend | Java 17, Spring Boot 3.5.3, REST APIs |
| Database | MySQL, Spring Data JPA, Hibernate |
| Authentication | Spring Security, JWT |
| API Communication | Axios |
| UI and Analytics | Radix UI, Recharts |
| Payment Services | Razorpay, Stripe |
| Email | Spring Boot Mail, SMTP |
| Build Tools | Maven, npm |

## System Architecture

The React frontend communicates with the Spring Boot backend through REST APIs. The backend handles authentication, authorization, business logic and database operations. MySQL stores application data, while external payment and email services support additional workflows.

**React Frontend → REST API → Spring Boot Backend → MySQL Database**

## Project Structure

- `pos-backend/` – Spring Boot application, REST controllers, services, repositories, entities and security configuration
- `pos-frontend-vite/` – React application, UI components, pages, state management and API utilities
- `README.md` – Project overview and setup instructions

## Getting Started

### Prerequisites

- Java JDK 17
- MySQL Server
- Node.js 22.12+ (or a compatible newer release) and npm
- Git (for cloning the repository)

### 1. Database Setup

Start MySQL and create a database named `pos` using the SQL command `CREATE DATABASE IF NOT EXISTS pos;`.

The backend uses Hibernate to update the database schema automatically.

### 2. Backend Setup

Open a terminal in the project root and run `cd pos-backend`.

Configure the database connection, SMTP credentials, payment API keys, JWT signing secret and initial administrator credentials locally. The main application configuration file is `src/main/resources/application.yml`.

Before publishing, replace hardcoded credentials in configuration and Java source files with environment variable references. Never commit real secrets or passwords.

Start the backend using `mvnw.cmd spring-boot:run` on Windows Command Prompt, `./mvnw.cmd spring-boot:run` in PowerShell, or `./mvnw spring-boot:run` on Linux/macOS.

Backend URL: http://localhost:5000

### 3. Frontend Setup

Open a separate terminal in the project root.

1. Run `cd pos-frontend-vite`.
2. Run `npm ci` to install dependencies from the lock file.
3. Run `npm run dev` to start the development server.
4. Open the local URL displayed by Vite (typically http://localhost:5173).

The frontend API client is configured to communicate with the backend at `http://localhost:5000`.

## Academic Project

- **Degree:** Bachelor of Engineering (B.E.) – Computer Engineering
- **University:** Savitribai Phule Pune University (SPPU)
- **Academic Year:** 2025–2026
- **Project Type:** Final-year group project
- **Domain:** Full-stack web development and retail management

## Notes

This repository is intended for academic and portfolio purposes. Payment and email functionality requires valid local configuration; use sandbox or test credentials during development. The project is a group effort; retain existing source attributions and obtain permission before public distribution.
