# Three-Tier Student Management Dashboard

A containerized Student Management Dashboard built using **HTML, CSS, JavaScript, Python Flask, PostgreSQL, and Docker**. The application follows a three-tier architecture with separate frontend, backend, and database containers.

## Project Overview

This project demonstrates how to build and deploy a three-tier web application using Docker.

The application allows users to:
- Add new student records.
- View all student records.
- Update existing student details.
- Delete student records.
- Store and retrieve data from PostgreSQL.

The backend also provides REST APIs for managing items and includes health checks and Prometheus metrics support.

## Architecture

```text
             User / Browser
                   |
                   v
          Frontend (Nginx)
          HTML, CSS, JavaScript
              Port 3000
                   |
                   | HTTP REST API
                   v
           Backend (Flask)
          Python + Gunicorn
              Port 5000
                   |
                   | PostgreSQL Connection
                   v
           Database (PostgreSQL)
              Port 5432
                   |
                   v
             Persistent Volume
```

Each tier runs in a separate Docker container and communicates through a Docker network.

## Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Web Server | Nginx |
| Backend | Python, Flask |
| API Server | Gunicorn |
| Database | PostgreSQL 16 |
| Database Connector | psycopg2 |
| Containerization | Docker |
| Monitoring Support | Prometheus Flask Exporter |
| Version Control | Git and GitHub |

## Project Structure

```text
Three-Tier-Application/
│
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── database/
│   ├── create_table.sql
│   └── Dockerfile
│
├── frontend/
│   ├── app.js
│   ├── config.js
│   ├── config.template.js
│   ├── docker-entrypoint.sh
│   ├── Dockerfile
│   ├── index.html
│   └── style.css
│
├── .gitignore
└── README.md
```

## Application Features

### 1. Frontend
- Student Management Dashboard.
- Add and update student details.
- Display student records in a table.
- Edit and delete student records.
- Communicates with the backend using REST APIs.
- Nginx serves the frontend application.

### 2. Backend
- Flask-based REST API.
- PostgreSQL database connectivity.
- Student CRUD operations.
- Item CRUD operations.
- JSON request and response handling.
- Health and readiness endpoints.
- Logging support.
- Prometheus metrics exporter.
- Gunicorn for running the Flask application.

### 3. Database

PostgreSQL 16 is used to store application data.

Two tables are initialized through `create_table.sql`.

**Students Table**

| Column | Description |
|---|---|
| student_id | Primary key |
| first_name | Student first name |
| last_name | Student last name |
| birth_date | Student date of birth |
| email | Student email |
| enrolled_date | Enrollment date |

**Items Table**

| Column | Description |
|---|---|
| id | Primary key |
| name | Item name |
| description | Item description |

## Docker Deployment

The following steps build and run all three application tiers using separate Docker containers.

### Prerequisites

Install the following:
- Docker Desktop or Docker Engine
- Git
- A web browser

Verify Docker installation:

```bash
docker --version
docker info
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/navald1234/3-tyre-website-docker.git
```

Move into the project directory:

```bash
cd 3-tyre-website-docker
```

### Step 2: Create Docker Network

```bash
docker network create mynetwork
```

This network allows the application containers to communicate with each other.

### Step 3: Create Persistent Database Volume

```bash
docker volume create pgdata
```

The volume stores PostgreSQL data so that records can persist when the database container is recreated.

### Step 4: Build Database Image

```bash
docker build -t student-database:latest ./database
```

The database Dockerfile uses PostgreSQL 16 and copies the SQL initialization script into the PostgreSQL initialization directory.

### Step 5: Run PostgreSQL Container

```bash
docker run -d --name my_postgres --network mynetwork --restart unless-stopped -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=CHANGE_THIS_PASSWORD -e POSTGRES_DB=mydatabase -v pgdata:/var/lib/postgresql/data student-database:latest
```

Check the database container:

```bash
docker ps
docker logs my_postgres
```

Wait until PostgreSQL is ready:

```bash
docker exec my_postgres pg_isready -U admin -d mydatabase
```

### Step 6: Build Backend Image

```bash
docker build -t student-backend:latest ./backend
```

The backend Dockerfile:
- Uses Python 3.13 slim.
- Installs Python dependencies.
- Copies the Flask application.
- Runs the application using Gunicorn.
- Exposes port 5000.

### Step 7: Run Backend Container

Use the same database credentials configured in the PostgreSQL container.

```bash
docker run -d --name my-python-container --network mynetwork --restart unless-stopped -e DB_HOST=my_postgres -e DB_PORT=5432 -e DB_NAME=mydatabase -e DB_USERNAME=admin -e DB_PASSWORD=CHANGE_THIS_PASSWORD -e DB_SSLMODE=disable -p 5000:5000 student-backend:latest
```

Check backend logs:

```bash
docker logs my-python-container
```

Test backend health:

```bash
curl http://localhost:5000/health
```

Test database readiness:

```bash
curl http://localhost:5000/ready
```

### Step 8: Build Frontend Image

```bash
docker build -t student-frontend:latest ./frontend
```

The frontend Dockerfile uses Nginx to serve the static application files.

The `docker-entrypoint.sh` script generates the runtime `config.js` using the `API_URL` environment variable.

### Step 9: Run Frontend Container

For local deployment:

```bash
docker run -d --name my-frontend-container --network mynetwork --restart unless-stopped -e API_URL=http://localhost:5000 -p 3000:80 student-frontend:latest
```

For remote deployment, replace `localhost` with the public IP or hostname of the backend server, accessible from the user's browser.

### Step 10: Access the Application

Open the application in your browser:

```text
http://localhost:3000
```

The frontend communicates with the Flask backend through the configured API URL.

## REST API Endpoints

### Student APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | Get all students |
| POST | `/students` | Add a student |
| GET | `/students/<student_id>` | Get a student by ID |
| PATCH | `/students/<student_id>` | Update a student |
| DELETE | `/students/<student_id>` | Delete a student |

### Item APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/items` | Get all items |
| POST | `/items` | Create an item |
| GET | `/items/<item_id>` | Get an item by ID |
| PUT | `/items/<item_id>` | Update an item |
| DELETE | `/items/<item_id>` | Delete an item |

### Health and Monitoring Endpoints

| Endpoint | Description |
|---|---|
| `/health` | Application liveness check |
| `/ready` | Database readiness check |
| `/metrics-test` | Metrics test endpoint |
| `/metrics` | Prometheus metrics exporter endpoint |

## Useful Docker Commands

### View Running Containers

```bash
docker ps
```

### View All Containers

```bash
docker ps -a
```

### View Docker Images

```bash
docker images
```

### View Container Logs

```bash
docker logs my_postgres
docker logs my-python-container
docker logs my-frontend-container
```

### Follow Backend Logs

```bash
docker logs -f my-python-container
```

### Access PostgreSQL

```bash
docker exec -it my_postgres psql -U admin -d mydatabase
```

### Inspect Docker Network

```bash
docker network inspect mynetwork
```

### Stop Containers

```bash
docker stop my-frontend-container my-python-container my_postgres
```

### Remove Containers

```bash
docker rm -f my-frontend-container my-python-container my_postgres
```

### Remove Unused Images

```bash
docker image prune -a
```

**Important:** Do not remove the `pgdata` volume if you want to preserve database records.

## Deployment Flow

```text
             GitHub Repository
                    |
                    v
             Clone Source Code
                    |
                    v
              Build Docker Images
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Frontend  Backend  Database
        Image     Image     Image
          |         |         |
          v         v         v
       Nginx     Flask    PostgreSQL
          |         |         |
          +---------+---------+
                    |
                    v
             Docker Network
                    |
                    v
          Student Management Dashboard
                    |
                    v
               Web Browser
```

## Security Notes

- Do not commit `.env` files or database passwords to GitHub.
- Use strong database credentials.
- Configure appropriate network and firewall rules before public deployment.
- Restrict CORS origins for production use.
- Use HTTPS when deploying the application publicly.
- Store sensitive configuration using secure environment variables or a secrets manager.

## Learning Outcomes

Through this project, I practiced:

- Building a three-tier web application.
- Developing REST APIs using Flask.
- Connecting Python applications with PostgreSQL.
- Creating separate Docker images for frontend, backend, and database.
- Running multiple containers using a custom Docker network.
- Managing persistent database storage using Docker volumes.
- Configuring frontend API connectivity at container runtime.
- Implementing health checks and Prometheus metrics support.

## Author

**Naval Dhake**

GitHub: [@navald1234](https://github.com/navald1234)

Project Repository: [3-tyre-website-docker](https://github.com/navald1234/3-tyre-website-docker)
