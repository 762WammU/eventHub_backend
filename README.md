# EventHub Backend Service

RESTful backend API for the **EventHub** tech conference and webinar management platform, built with **Django 5.x** and **Django REST Framework (DRF)**.

## Quick Start

```bash
python -m venv venv
# macOS / Linux:
source venv/bin/activate
# Windows (PowerShell):
# .\venv\Scripts\Activate.ps1

pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

API Root: `http://127.0.0.1:8000/api/`

## Key Features
- Email-based `CustomUser` authentication (`AUTH_USER_MODEL = 'events.CustomUser'`).
- Indexed model fields (`db_index=True`) for fast filtering and lookups.
- N+1 query optimization via `select_related('category', 'organizer')` and `prefetch_related('attendees')`.
- Advanced ORM queries using `Q` objects (`price < $50.00` OR `category__slug='webdev'`) and `F` expressions (attendee count > `max_capacity`).
- Ready-to-import Postman collection: `EventHub_API_Tests.postman_collection.json`.
# eventHub_backend
