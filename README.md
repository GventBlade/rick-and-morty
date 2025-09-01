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