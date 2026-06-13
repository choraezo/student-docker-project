# student-docker-project

A simple Student Record System API built with Flask and MySQL, orchestrated with Docker Compose.

## Project Structure

- `app/`
  - `app.py` - Flask API server for student records
  - `requirements.txt` - Python package dependencies
  - `Dockerfile` - Docker image build instructions
- `docker-compose.yml` - Defines the API and MySQL services and their network

## How Docker Compose works in this project

Docker Compose launches both the `web` and `db` services on a shared network:

- `db` runs MySQL with database name `student_db` and root password `root`
- `web` builds the Flask app image and connects to MySQL using `DB_HOST=db`
- The service name `db` becomes the hostname inside the Docker network
- `depends_on` with `service_healthy` ensures the API waits for MySQL to be ready

## Running the project

```bash
cd /workspaces/student-docker-project
docker compose up --build -d
```

## Testing the API

- Health check:
  ```bash
  curl http://localhost:5000/
  ```
- List students:
  ```bash
  curl http://localhost:5000/students
  ```
- Add a student:
  ```bash
  curl -X POST http://localhost:5000/students \
    -H "Content-Type: application/json" \
    -d '{"name":"Alice","age":21,"course":"Biology"}'
  ```

## How the app connects to the database

The Flask application reads database connection details from environment variables. Inside Docker Compose, the API uses `DB_HOST=db` so it can reach the MySQL service by its container name. This makes communication seamless over the Docker Compose network.
