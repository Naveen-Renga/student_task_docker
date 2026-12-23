# Student Task Manager

A small Flask application for managing academic tasks.

## Features
- Add a task
- List all tasks
- Mark a task complete or pending
- Delete a task
- Show total, pending and completed counts
- Store tasks in SQLite so they remain after an application restart

## Run locally (Windows PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000.

## Run with Docker

Build the image:

```powershell
docker build -t student-task-manager:v1 .
```

Run the container with a persistent data volume:

```powershell
docker run -d --name student-task-manager -p 5000:5000 -v task-manager-data:/data student-task-manager:v1
```

Open http://localhost:5000.

Useful commands:

```powershell
docker ps
docker logs student-task-manager
docker stop student-task-manager
docker rm student-task-manager
```

To rebuild after changing code, stop and remove the old container, build a new image tag, then create a new container.

## Git and GitHub

Create an empty GitHub repository, then run:

```powershell
git init
git add .
git commit -m "Build student task manager"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/student-task-manager.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Notes
- SQLite is included with Python; no separate database server is required.
- The Docker command uses a named volume so the SQLite database survives container replacement.
- This is a learning project, not a production-ready multi-user application.
