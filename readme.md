# Django for Everybody Projects

Two Django projects I built while working through the University of Michigan's Django for Everybody (DJ4E) specialization. `mysite` holds the small practice apps for each core concept, and `market` is the final marketplace app with authentication, CRUD, comments, favorites, tags and image uploads. Both were first deployed on PythonAnywhere and copied here.

## Project 1: `mysite` (practice apps)

| App | What it practices |
| --- | --- |
| `home` | Landing page linking to the other apps. |
| `hello` | Raw `HttpResponse`, a session visit counter that resets, and setting a cookie. |
| `solo1` | A minimal routed text response. |
| `polls` | The Django tutorial app: `Question` and `Choice` models, list, detail and results views, voting with POST and `F()` expressions, URL reversing. |
| `autos` | Login-protected CRUD for `Make` and `Auto`, model forms, `MinLengthValidator`, both hand-written `View` classes and generic editing views. |
| `cats` | Login-protected CRUD for `Breed` and `Cat` with a `ForeignKey`, using class-based views, and stopping users from adding cats before any breed exists. |

## Project 2: `market` (marketplace)

Logged-in users post ads, upload images, comment, favorite ads and tag them.

- **Models:** `Ad` (title, price, text, owner, timestamps, optional image stored as binary data, tags with `django-taggit`), `Comment`, and `Favorite` (unique per user and ad).
- **Features:** Django auth with optional GitHub login (`social-auth-app-django`), owner-only edit and delete through custom base views in `mkt/owner.py`, image upload with size validation and a streaming view, comments, favorites toggled with JavaScript without a page reload, search across title, text and tags with `Q` objects, humanized timestamps, Bootstrap 5 UI, and Gravatar avatars through a custom template tag.
- **Routes:** `/` (ad list), `/ad/<id>`, `/ad/create`, `/ad/<id>/update`, `/ad/<id>/delete`, `/accounts/login/`, `/oauth/` (when GitHub login is configured).

## Tech

Python, Django 5.2, Bootstrap 5, SQLite (`mysite`), MySQL (`market` on PythonAnywhere), django-crispy-forms with crispy-bootstrap5, django-taggit, social-auth-app-django, django-extensions.

## How to run

Create and activate a virtual environment first.

`mysite` (SQLite):

```bash
pip install "Django>=5.2,<5.3"
cd mysite
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

`market`:

```bash
cd market
pip install -r requirements52.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

`market/config/settings.py` is set up for the PythonAnywhere MySQL database, so point the `DATABASES` setting at SQLite or your own MySQL server before running it locally. GitHub login only turns on when `config/github_settings.py` has your own OAuth app keys (see `github_settings-dist.py`).
