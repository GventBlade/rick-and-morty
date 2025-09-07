# Rick and Morty


### Requirements:

1.  **Endpoint**: Implement an endpoint that returns a random character from the world of Rick and Morty.
2.  **Endpoint with Search**: Implement an endpoint that accepts a `search_string` as an argument and returns a list of all characters whose name contains the `search_string`.
3.  **Data Synchronization**: On a regular basis, the application should download data from an external service (Rick & Morty API) into the internal database.
4.  **Local Database Usage**: All implemented API requests should work with the local database (data should be retrieved from your DB, not directly from the Rick & Morty API).

### Technologies to use:

1.  **Public API**: [https://rickandmortyapi.com/documentation](https://rickandmortyapi.com/documentation)
2.  **Task Scheduler**: Use Celery as a task scheduler for data synchronization with the Rick & Morty API.
3.  **Core Stack**: Python, Django/Flask/FastAPI, ORM, PostgreSQL, Git.
4.  **API Documentation**: All endpoints should be documented via Swagger.

How to Run:

Create virtual environment: python -m venv venv

Activate virtual environment:

On Linux/macOS: source venv/bin/activate

On Windows (PowerShell): .\venv\Scripts\Activate.ps1

On Windows (cmd): .\venv\Scripts\activate.bat

Install dependencies: pip install -r requirements.txt
CREATE new Postgres DB & USER
COPY .env.sample-> .env and populate
Run database migrations: python manage.py migrate

Run Redis server (for Celery tasks): docker run -d -p 6379:6379 redis

Run Celery worker: celery -A rick_and_morty_api worker -l INFO

Run Celery beat (for task scheduling): celery -A rick_and_morty_api beat -l INFO

Create schedule for syncing data in DB (if applicable): python manage.py createschedule

Run Django development server: python manage.py runserver