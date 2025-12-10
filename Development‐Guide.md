# 🛠 Development Guide

## Modify Models
backend/scheduler/models.py

## Update Logic
backend/scheduler/timetable_generator.py

## API Changes
backend/scheduler/views.py
backend/scheduler/urls.py


## Frontend Updates
frontend/src/pages/
frontend/src/components/


---

### Running Database Reset (Development Only)

```bash
python manage.py flush
python manage.py createsuperuser


