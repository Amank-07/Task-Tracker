# taskproject - Personal Task Manager

A simple multi-user personal task manager built with Django 4.

## Features

- User registration, login, logout
- Each user has their own private tasks
- Task CRUD: create, list, update, delete
- Toggle task completion
- Filter tasks by status (all / completed / pending)
- Tasks ordered by newest first
- CSRF protection and proper authorization checks
- Messages framework for success notifications

## Setup

```bash
# 1. Create and activate a virtual environment (recommended)
python -m venv venv
venv\Scripts\activate  # on Windows
# or
source venv/bin/activate  # on macOS/Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create database and run migrations
python manage.py makemigrations
python manage.py migrate

# 4. Create a superuser (optional, for admin access)
python manage.py createsuperuser

# 5. Run the development server
python manage.py runserver
```

Then open `http://127.0.0.1:8000/` in your browser.

## Notes

- For production, set `DEBUG = False` and configure `ALLOWED_HOSTS` in `taskproject/settings.py`.
- Use a stronger secret key and configure proper database and static files handling for deployment.

