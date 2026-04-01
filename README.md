# 🚀 Student API Project

## 📌 Overview

This project is a Laravel-based REST API for managing student records. It demonstrates core backend development concepts such as routing, controllers, models, migrations, factories, and seeders.

---

## 🎯 Purpose

The purpose of this project is to:

* Practice building RESTful APIs using Laravel
* Manage database records (CRUD operations)
* Implement database seeding and factories for test data
* Serve as a portfolio project for academic and professional use

---

## ⚙️ Technologies Used

* Laravel (PHP Framework)
* MySQL / MariaDB
* Eloquent ORM
* Faker (for generating fake data)

---

## 🧠 Features

* Create, Read, Update, Delete (CRUD) students
* API endpoints for student management
* Database migrations for schema setup
* Factories for generating fake student data
* Seeders for populating the database

---

## 🗄️ Database Setup

Run migrations and seeders:

```bash id="db1"
php artisan migrate:fresh --seed
```

This will:

* Drop all existing tables
* Recreate the database structure
* Populate tables with sample data

---

## 🌱 Factories & Seeders

### Factory

Factories generate fake data using Faker:

```php id="factory1"
'name' => fake()->name(),
'email' => fake()->unique()->safeEmail(),
'age' => fake()->numberBetween(18, 25),
```

### Seeder

Seeders use factories to insert multiple records:

```php id="seeder1"
Student::factory()->count(10)->create();
```

---

## 🔄 API Endpoints

| Method    | Endpoint             | Description            |
| --------- | -------------------- | ---------------------- |
| GET       | `/api/students`      | Get all students       |
| GET       | `/api/students/{id}` | Get a specific student |
| POST      | `/api/students`      | Create a new student   |
| PUT/PATCH | `/api/students/{id}` | Update a student       |
| DELETE    | `/api/students/{id}` | Delete a student       |

---

## ▶️ How to Run the Project

1. Clone the repository

```bash id="run1"
git clone <repository-url>
```

2. Install dependencies

```bash id="run2"
composer install
```

3. Setup environment file

```bash id="run3"
cp .env.example .env
```

4. Generate application key

```bash id="run4"
php artisan key:generate
```

5. Configure database in `.env`

6. Run migrations and seeders

```bash id="run5"
php artisan migrate:fresh --seed
```

7. Start the server

```bash id="run6"
php artisan serve
```

---

## ⚠️ Notes

* The `.env` file is not included in the repository for security reasons.
* Factories and seeders are intended for development and testing only.
* Do not use seeded data in production environments.

---

## 👨‍💻 Author

Student project developed for learning Laravel API development and backend fundamentals.

---

## 📌 Summary

This project demonstrates how to build a structured Laravel API with database management, test data generation, and RESTful endpoints, making it suitable as a learning project and portfolio piece.
