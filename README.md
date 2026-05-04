# 🏭 PRECISION FAB — Factory Management System

A full-stack industrial management web application built with **PHP** and **MySQL**, designed to streamline factory operations including inventory control, order management, employee tracking, and customer partnerships.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Installation & Setup](#installation--setup)
- [Default Credentials](#default-credentials)
- [Pages & Routes](#pages--routes)
- [Admin Dashboard](#admin-dashboard)
- [Screenshots (UI Design)](#ui-design-highlights)

---

## Overview

**Precision FAB** is an industrial-grade Factory Management System that serves two types of users:

- **Admin** — manages the factory backend (orders, inventory, staff, customers, inquiries)
- **Customer/Partner** — registers as a business partner, browses the product catalog, and places purchase orders

The system features a modern dark-mode UI themed in industrial orange and gunmetal gray, built with vanilla PHP and CSS.

---

## Tech Stack

| Layer        | Technology                          |
|--------------|-------------------------------------|
| Backend      | PHP 7+ (procedural with MySQLi)     |
| Database     | MySQL (compatible with XAMPP/WAMP)  |
| Frontend     | HTML5, Vanilla CSS                  |
| Typography   | Google Fonts — Inter                |
| Auth         | PHP Sessions + `password_hash` / `password_verify` (bcrypt) |
| Server       | Apache (via XAMPP / WAMP)           |

---

## Features

### 🌐 Public-Facing
- **Hero Landing Page** — full-screen background with a call-to-action
- **Product Catalog** — display all available industrial components with SKU, price, and stock
- **Purchase Order Form** — registered customers can place orders directly from the catalog page
- **Customer Registration** — business partner signup form with full company details
- **Contact Page** — inquiry form that saves messages to the database; shows corporate address & hours

### 🔐 Admin Panel
- Secure login protected by PHP session authentication
- Multi-view dashboard with sidebar navigation:
  | View       | Description                                         |
  |------------|-----------------------------------------------------|
  | Orders     | View all purchase orders with customer, product, quantity, price, and status |
  | Inventory  | Browse full stock list with color-coded low-stock warning |
  | Staff      | View employee roster with role, shift, salary, and active status |
  | Customers  | View all registered business partners               |
  | Inquiries  | Read all contact form submissions                   |

---

## Project Structure

```
factory-management-main/
│
├── index.php           # Homepage / Hero landing page
├── login.php           # Admin login page
├── logout.php          # Session destroy & redirect
├── admin.php           # Admin dashboard (protected)
├── products.php        # Product catalog + order placement form
├── registration.php    # Customer/partner registration
├── contact.php         # Contact & inquiry form
│
├── header.php          # Shared HTML head, nav bar
├── footer.php          # Shared HTML footer
├── db.php              # MySQL database connection
├── style.css           # Global stylesheet (dark theme, industrial design)
│
└── database_new.sql    # Full database schema + seed data
```

---

## Database Schema

The MySQL database `factory_management` contains **6 tables**:

### `admins`
| Column       | Type           | Notes                    |
|--------------|----------------|--------------------------|
| id           | INT (PK, AI)   |                          |
| username     | VARCHAR(50)    | UNIQUE                   |
| password     | VARCHAR(255)   | bcrypt hashed            |
| created_at   | TIMESTAMP      |                          |

### `customers`
| Column       | Type           | Notes                    |
|--------------|----------------|--------------------------|
| id           | INT (PK, AI)   |                          |
| full_name    | VARCHAR(100)   | Company or individual    |
| email        | VARCHAR(100)   | UNIQUE                   |
| password     | VARCHAR(255)   | bcrypt hashed            |
| phone        | VARCHAR(20)    |                          |
| address      | TEXT           |                          |
| created_at   | TIMESTAMP      |                          |

### `inventory`
| Column         | Type            | Notes              |
|----------------|-----------------|--------------------|
| id             | INT (PK, AI)    |                    |
| product_name   | VARCHAR(100)    |                    |
| description    | TEXT            |                    |
| sku            | VARCHAR(50)     | UNIQUE             |
| price          | DECIMAL(10,2)   |                    |
| stock_quantity | INT             | Default 0          |
| category       | VARCHAR(50)     |                    |
| created_at     | TIMESTAMP       |                    |

### `orders`
| Column       | Type           | Notes                                                             |
|--------------|----------------|-------------------------------------------------------------------|
| id           | INT (PK, AI)   |                                                                   |
| customer_id  | INT (FK)       | References `customers(id)`                                        |
| product_id   | INT (FK)       | References `inventory(id)`                                        |
| quantity     | INT            |                                                                   |
| total_price  | DECIMAL(10,2)  |                                                                   |
| order_date   | TIMESTAMP      |                                                                   |
| status       | ENUM           | `Pending`, `In Production`, `Shipped`, `Delivered`, `Cancelled`   |

### `employees`
| Column     | Type           | Notes                                      |
|------------|----------------|--------------------------------------------|
| id         | INT (PK, AI)   |                                            |
| name       | VARCHAR(100)   |                                            |
| role       | VARCHAR(50)    | e.g., Production Manager, Technician       |
| shift      | ENUM           | `Day`, `Night`, `Swing`                    |
| salary     | DECIMAL(10,2)  |                                            |
| status     | ENUM           | `Active`, `On Leave`, `Terminated`         |
| hire_date  | DATE           |                                            |
| created_at | TIMESTAMP      |                                            |

### `inquiries`
| Column     | Type         | Notes |
|------------|--------------|-------|
| id         | INT (PK, AI) |       |
| name       | VARCHAR(100) |       |
| email      | VARCHAR(100) |       |
| message    | TEXT         |       |
| created_at | TIMESTAMP    |       |

---

## Installation & Setup

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) or [WAMP](https://www.wampserver.com/) installed
- PHP 7.4 or higher
- MySQL 5.7 or higher

### Steps

1. **Clone or copy the project** into your web server's root folder:
   ```
   C:\xampp\htdocs\factory-management-main\
   ```

2. **Start Apache and MySQL** in XAMPP Control Panel.

3. **Create the database** by importing the SQL file:
   - Open **phpMyAdmin** → `http://localhost/phpmyadmin`
   - Click **Import** → choose `database_new.sql`
   - Click **Go**

4. **Configure database credentials** in `db.php` if needed:
   ```php
   $host = 'localhost';
   $user = 'root';
   $pass = '';          // Default XAMPP password is empty
   $db   = 'factory_management';
   ```

5. **Open the app** in your browser:
   ```
   http://localhost/factory-management-main/
   ```

---

## Default Credentials

| Role     | Username | Password    |
|----------|----------|-------------|
| Admin    | admin    | admin123    |
| Customer | procurement@heavydynamics.com | customer123 |

> ⚠️ **Change default credentials before any production use.**

---

## Pages & Routes

| URL                | Description                         | Access       |
|--------------------|-------------------------------------|--------------|
| `/index.php`       | Homepage with hero + feature cards  | Public       |
| `/products.php`    | Industrial catalog + order form     | Public       |
| `/registration.php`| Business partner signup             | Public       |
| `/contact.php`     | Inquiry / contact form              | Public       |
| `/login.php`       | Admin login portal                  | Public       |
| `/admin.php`       | Factory operations dashboard        | Admin only   |
| `/logout.php`      | Clears session, redirects to login  | Admin only   |

---

## Admin Dashboard

The dashboard (`admin.php`) is a single-page multi-view panel accessed via a sidebar:

```
Admin Dashboard
├── Orders       → All purchase orders (joined with customer & product data)
├── Inventory    → Full catalog with low-stock alerts (< 20 units turns red)
├── Staff        → Employee list with shift & status color coding
├── Customers    → All registered business partners
├── Inquiries    → All contact form submissions
└── Logout       → Ends session securely
```

---

## UI Design Highlights

- **Dark theme** — Gunmetal gray (`#1b1e21`) background with steel gray cards
- **Accent colors** — Industrial orange (`#f39c12`) primary, Precision blue (`#3498db`) accent
- **Typography** — Inter font (Google Fonts) with heavy uppercase headings
- **Hero section** — Full-screen background image with gradient overlay
- **Glassmorphism nav** — Fixed, frosted-glass navbar with backdrop blur
- **Responsive cards** — CSS Grid auto-fit layout for product/feature cards
- **Hover effects** — Button lift (`translateY(-2px)`) and color transitions

---

## Security Notes

> ⚠️ This project is intended for **educational / demonstration** purposes. The following hardening steps are recommended before production use:

1. **SQL Injection** — Several queries use manual string escaping (`real_escape_string`). Migrate to **prepared statements / PDO**.
2. **XSS** — User-generated content is echoed without `htmlspecialchars()`. Always sanitize output.
3. **Default Credentials** — Change the `admin` password immediately.
4. **Session Security** — Add `session_regenerate_id()` on login and use `HttpOnly` / `Secure` cookie flags.

---

## Seed Data (Pre-loaded)

### Products
| SKU      | Product Name       | Price     | Category    |
|----------|--------------------|-----------|-------------|
| MOT-001  | High-Torque Motor  | $1,200.00 | Motors      |
| VAL-002  | Pressure Valve V2  | $450.00   | Valves      |
| PLC-003  | Control Board X5   | $890.00   | Electronics |
| HOU-004  | Steel Housing      | $3,200.00 | Fabrication |

### Employees
| Name           | Role               | Shift | Salary      |
|----------------|--------------------|-------|-------------|
| Robert Smith   | Production Manager | Day   | $4,500/mo   |
| Lisa Wong      | Quality Inspector  | Day   | $3,200/mo   |
| Marcus Brown   | Technician         | Night | $2,800/mo   |
| Sarah Jenkins  | Safety Officer     | Swing | $3,800/mo   |

---

## License

This project is open-source and available for educational and portfolio use.

---

*Built with PHP, MySQL, HTML & CSS — PRECISION FAB Industrial Management System*
