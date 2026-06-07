# ☕ Sip & Savor - Cafeteria Management System

A full-stack Cafeteria Management System built with **PHP MVC Architecture** and **MySQL**. The system enables customers to place orders and manage their accounts, while administrators can manage products, users, orders, and sales reports.

## Features

* User Registration & Login
* Role-Based Access Control (Admin / Customer)
* Product Management (CRUD)
* User Management
* Order Creation & Tracking
* Revenue & Sales Reports
* Profile Management
* Image Upload Support
* Responsive Dashboard

## Tech Stack

### Backend

* PHP
* PDO
* MySQL

### Frontend

* HTML
* CSS
* JavaScript

### Tools & Libraries

* Font Awesome
* Google Fonts

## Architecture

The project follows the MVC (Model-View-Controller) pattern:

```text
Controller → Model → Database
      ↓
     View
```

## Project Structure

```text
app/
├── Controllers
├── Models
├── Views
├── Core
├── Helpers

database/
public/

index.php
router.php
```

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/cafeteria-management-system-php-mvc.git
cd cafeteria-management-system-php-mvc
```

### Configure Database

Create a MySQL database and import the SQL files from the `database` folder.

Update database credentials in:

```text
app/config/config.php
```

### Run Project

Using PHP built-in server:

```bash
php -S localhost:8000 router.php
```

Open:

```text
http://localhost:8000
```

## Learning Outcomes

This project demonstrates:

* MVC Architecture
* Authentication & Authorization
* CRUD Operations
* Session Management
* Database Relationships
* File Upload Handling
* Responsive Web Design
