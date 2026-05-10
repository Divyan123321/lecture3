# lecture3

A Django learning repo with small apps from web development practice.

The project includes examples for basic responses, template rendering, a New Year page, and a session-backed task list.

## Apps

- `hello` - Basic Django views that return text and render greeting templates.
- `newyear` - Checks whether the current date is New Year's Day.
- `tasks` - Session-based task list with add/list views.

## Run Locally

```bash
python -m pip install django
python manage.py runserver
```

Then open:

- `http://127.0.0.1:8000/hello/`
- `http://127.0.0.1:8000/newyear/`
- `http://127.0.0.1:8000/tasks/`

## Important Files

- `manage.py` - Django command runner.
- `lecture3/` - Project settings and URL configuration.
- `hello/`, `newyear/`, `tasks/` - Example Django apps.
- `db.sqlite3` - Local SQLite database.
