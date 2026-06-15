# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- **Install dependencies**: `pip install -r requirements.txt`
- **Run the application**: `python app.py` (runs on http://localhost:5001)
- **Run tests**: `pytest` (uses pytest and pytest-flask)
- **Run a single test**: `pytest -k test_name` (replace test_name with the test function name)

## Project Structure & Architecture

- **app.py**: Main Flask application instance. Defines routes for landing, authentication, legal pages (terms/privacy), and placeholder routes for future features (logout, profile, expenses).
- **templates/**: Jinja2 HTML templates. All templates extend `base.html` which provides the common structure (navbar, footer, CSS/JS imports). 
  - `landing.html`: Home page with hero section, features, and call-to-action.
  - `login.html` / `register.html`: Authentication pages.
  - `terms.html` / `privacy.html`: Legal pages.
- **static/**: Static assets.
  - `css/style.css`: Global stylesheet (used across all pages).
  - `css/landing.css`: Hero-section-specific styles (only imported on landing page).
  - `js/`: JavaScript (currently empty, but available for interactivity).
- **database/**: Database layer (to be implemented).
  - `db.py`: Expected to contain:
    - `get_db()`: Returns a SQLite connection with `row_factory` and foreign keys enabled.
    - `init_db()`: Creates tables using `CREATE TABLE IF NOT EXISTS`.
    - `seed_db()`: Inserts sample data for development.
  - The app currently uses placeholder returns for database-dependent routes; these will be functional once `db.py` is implemented.

## Key Conventions

- Templates use `{{ url_for('endpoint') }}` for URL generation.
- Static files are referenced via `{{ url_for('static', filename='...') }}`.
- The base template (`base.html`) includes a `{% block head %}` for page-specific CSS/JS and `{% block scripts %}` for bottom-of-page scripts.
- All new pages should extend `base.html` and define `title` and `content` blocks.

## Notes

- The application uses SQLite as the database (file-based, no server required).
- Environment: The app runs in debug mode on port 5001 by default (see `app.py`).
- Future development: Implement authentication, expense tracking, and dashboard features in the placeholder routes.