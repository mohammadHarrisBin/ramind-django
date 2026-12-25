# RAMIND

A Flask task and social app: register or log in, post tasks and updates, follow other users, edit or delete your posts and manage your profile. It was built as a school project (the repo name says django, but the code is Flask).

## Status

The old Heroku demo (`ramind.herokuapp.com`) is offline. Run it locally with your own MySQL database.

## Run locally

Needs Python 3 and MySQL (database `flaskapp3` by default).

```bash
pip install -r requirements.txt
python app.py
```

Database URL and upload paths are set in `app.py` (SQLAlchemy URI, `UPLOAD_FOLDER`); change them to match your setup. `People.db` is a SQLite file used for testing; the app default is MySQL.

## Structure

- `app.py`: routes, models (People, Post and related tables), login and uploads
- `templates/`: Jinja pages for home, profile, login, register, tasks, followers
- `static/`: CSS, JavaScript and uploaded images
- `config.py`, `cookies.py`: helpers

## Stack

Python, Flask, Flask-Login, Flask-WTF, SQLAlchemy, MySQL, Jinja.

## License

MIT
