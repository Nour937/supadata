# 📊 Supadata

> Full-stack business management platform — Graduation project at **Designet Web Agency**, Tunisia.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-blue?style=flat-square)

---

## 📋 Overview

**Supadata** is a full-stack business web platform developed as an end-of-studies internship project at Designet Web Agency. It provides companies with a centralized system to manage clients, inventory, invoices, and business analytics in one place.

---

## ✨ Features

### 📦 Core Modules
- **Client Management** — full CRUD, contact info, contract history
- **Inventory & Products** — stock tracking, alerts, supplier management
- **Invoice Generator** — create, send, and track invoices with PDF export
- **Dashboard & Reports** — real-time statistics, revenue charts, activity logs
- **User Management** — role-based permissions (Admin / Manager / Employee)

### 🔐 Security
- JWT-based authentication & token refresh flow
- Password hashing (bcrypt), CSRF protection
- Role-based access control (RBAC) with middleware
- Input validation & sanitization on all endpoints

### ⚙️ Technical Highlights
- RESTful API designed with Laravel Resource Controllers
- Vanilla JS frontend with dynamic DOM manipulation (no framework)
- Java-based reporting service integrated via HTTP
- Automated unit tests with PHPUnit
- Full API documentation (Postman collection included)

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 10, PHP 8.1 |
| Frontend | Vanilla JS, HTML5, CSS3, Bootstrap |
| Database | MySQL |
| Auth | JWT (tymon/jwt-auth) |
| Reporting | Java (standalone microservice) |
| Testing | PHPUnit |
| Tools | Git, Composer, Postman, Docker |

---

## 🗂️ Project Structure

```
supadata/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/    # REST API controllers
│   │   └── Middleware/         # Auth & role middleware
│   ├── Models/
│   └── Services/               # Business logic layer
├── database/
│   ├── migrations/
│   └── factories/
├── tests/
│   └── Feature/                # API endpoint tests
├── java-service/               # Java reporting module
└── public/
    └── js/                     # Vanilla JS modules
```

---

## 🚀 Local Installation

```bash
# Clone the repository
git clone https://github.com/Nour937/supadata.git
cd supadata

# Install PHP dependencies
composer install

# Environment setup
cp .env.example .env
php artisan key:generate

# Configure DB in .env
# DB_DATABASE=supadata
# JWT_SECRET= (run: php artisan jwt:secret)

# Run migrations and seeders
php artisan migrate --seed

# Serve
php artisan serve
```

### Java Reporting Service

```bash
cd java-service
mvn clean install
java -jar target/supadata-reports.jar
```

---

## 🧪 Running Tests

```bash
php artisan test
# or
./vendor/bin/phpunit --coverage-text
```

---

## 📄 Documentation

- API documented with Postman — collection available in `/docs/supadata.postman_collection.json`
- Entity-Relationship Diagram in `/docs/erd.png`
- Technical report (French) in `/docs/rapport_pfe.pdf`

---

## 👨‍💻 Developer

**Nour Mtir** — Web Developer Intern  
📧 nourmtir36@gmail.com · [GitHub](https://github.com/Nour937) · [LinkedIn](https://linkedin.com/in/nour-mtir)

> *Developed Jan–Jun 2024 at Designet Web Agency, Tunisia*
