# Flash Card – Spaced Repetition Learning App

A Django-based flashcard application designed to help users memorize information through active recall and spaced repetition.

The application implements the **Leitner System**, organizing flashcards into five learning boxes based on the user's ability to recall each card.

## Overview

Flash Card provides a simple way to create, manage, and review question-and-answer cards.

Each card starts in the first box. When the user remembers the answer correctly, the card moves to the next box. If the answer is incorrect, it returns to the first box.

This approach helps users focus more frequently on challenging cards while reviewing familiar information less often.

## Features

- **Flashcard Management:** Create, view, edit, and delete flashcards.
- **Spaced Repetition:** Organize cards into five learning boxes using the Leitner System.
- **Active Recall:** Review questions and check whether the answer was remembered.
- **Random Card Selection:** Select a random flashcard from the chosen learning box.
- **Automatic Progress Tracking:** Move cards forward or return them to the first box based on the review result.
- **Django Admin:** Manage flashcards through Django's built-in administration interface.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django 6.1.2 | Web framework |
| SQLite | Local database configuration |
| PostgreSQL | Supported database driver |
| Gunicorn | WSGI application server |
| HTML & Django Templates | Server-rendered interface |

## How the Leitner System Works

The application uses five learning boxes:

1. **Box 1:** Newly created cards and cards that need more practice.
2. **Box 2:** Cards answered correctly once.
3. **Box 3:** Cards successfully recalled in previous reviews.
4. **Box 4:** Cards with a stronger recall history.
5. **Box 5:** Cards that have been successfully recalled repeatedly.

After each review:
- Correct answer: Move the card to the next box.
- Incorrect answer: Return the card to Box 1.
- Cards in Box 5 remain there after successful reviews.

## Project Structure

```text
Flash-Card/
│
├── FLASHCARDS2/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── cards/
│   ├── migrations/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── admin.py
│
├── manage.py
├── requirements.txt
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.10+
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/anasyaghi9/Flash-Card.git
cd Flash-Card
```

### 2. Create and activate a virtual environment

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

The project reads its secret key, debug setting, allowed hosts, and database URL from environment variables.

Configure the following variables before starting the application:

```env
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1 localhost
DATABASES_URL=sqlite:///db.sqlite3
```

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Create an admin account

```bash
python manage.py createsuperuser
```

### 7. Run the development server

```bash
python manage.py runserver
```

Open the application at:

```text
http://127.0.0.1:8000/
```

Django Admin:

```text
http://127.0.0.1:8000/admin/
```

## Application Routes

| Route | Description |
|---|---|
| `/` | Display all flashcards |
| `/new` | Create a new flashcard |
| `/edit/<id>` | Update an existing flashcard |
| `/box/<box_num>` | Review cards in a selected box |
| `/card/<id>/delete/` | Delete a flashcard |
| `/admin/` | Django administration |

## Core Data Model

The application uses a `Card` model containing:

- `question`: The flashcard question.
- `answer`: The corresponding answer.
- `box`: The current learning box (1–5).
- `create_at`: The card creation timestamp.

The model also implements the card movement logic, keeping the learning progression centralized in the backend.

## Learning Objectives

This project demonstrates practical experience with:

- Django Model-View-Template (MVT) architecture.
- Class-Based Generic Views.
- Django Forms and form validation.
- Database models and migrations.
- URL routing and named URLs.
- CRUD operations.
- Implementing business logic inside Django models.
- Applying the Leitner spaced repetition algorithm.

## Author

**Anas Atallah Yaghi**

Backend Developer | Python & Django

- GitHub: [anasyaghi9](https://github.com/anasyaghi9)
- LinkedIn: [Anas Yaghi](https://linkedin.com/in/anas-yaghi-a431aa287)
- Email: anasyaghi99@gmail.com

---

Built as a practical Django project to explore backend development and implement a spaced repetition learning system.
