# Coffee Shop Management

![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)
![Django](https://img.shields.io/badge/Django-6.0.4-green.svg)
![Pillow](https://img.shields.io/badge/Pillow-12.2.0-orange.svg)
![Requests](https://img.shields.io/badge/Requests-2.33.1-yellow.svg)

A web application for managing a coffee shop built with Django.  
The project is designed for basic management of menu items, ingredients, and drink recipes.

---

## Features

- Standard Django authentication (registration, login, logout)
- Database includes models for drinks, ingredients, and recipes
- `seed_db` script automatically populates the project with test users and data

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/ownermorax/Skcubrats
cd web-start-project
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply Migrations

```bash
python manage.py migrate
```

### 5. Seed the Database

```bash
python manage.py seed_db
```

### 6. Run the Server

```bash
python manage.py runserver
```
