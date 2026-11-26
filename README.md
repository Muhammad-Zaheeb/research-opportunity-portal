# University Research Opportunity Portal

> A university assignment that runs locally; it is not deployed anywhere.

A web application for managing university research opportunities using FastAPI, MySQL, HTML, CSS, JavaScript, and Bootstrap.

## Features
- View all research opportunities and their details
- Create, update, and delete opportunities
- Change status from Open to Closed
- Validate required fields and display messages

## Screenshots

### Opportunities list
![Create form beside a list of open and closed research opportunities](docs/opportunities-list.png)

### Editing an opportunity
![Update form filled in with an existing opportunity](docs/edit-form.png)

### Validation message
![Error message asking the user to fill in all required fields](docs/validation-message.png)

The screenshots show made-up sample data.

## Technology
- Backend: Python, FastAPI
- Database: MySQL
- Frontend: HTML, CSS, JavaScript, Bootstrap
- API testing: Postman

## Project Structure
- `backend/` — API source code
- `frontend/` — User interface
- `database/schema.sql` — Database setup
- `postman/` — Postman collection and OpenAPI files
- `docs/` — Screenshots

## Setup

### Requirements
- Python 3 (tested with 3.13). With Python 3.15, `mysql-connector-python` 26.10.0 fails on import, so use 3.13.
- A MySQL server and the `mysql` command-line client
- An internet connection in the browser, because Bootstrap is loaded from a CDN

Get the code and move into the project folder. Run the commands below from this folder (the project root) unless a step says otherwise.

```bash
git clone https://github.com/Muhammad-Zaheeb/research-opportunity-portal.git
cd research-opportunity-portal
```

### 1. Database
Start MySQL, then create the database and table:

```bash
mysql -u root -p < database/schema.sql
```

Leave out `-p` if your MySQL user has no password, and replace `root` if you use a different user. On Windows, run this in Command Prompt, because PowerShell does not support `<`.

The back end's MySQL credentials are set in `backend/app/database.py`. The defaults are:

| Setting | Default |
|---|---|
| `host` | `localhost` |
| `user` | `root` |
| `password` | empty |
| `database` | `research_opportunity_portal` |

Edit that file to match your local MySQL setup.

### 2. Backend dependencies
macOS / Linux:

```bash
python3 -m venv backend/venv
source backend/venv/bin/activate
pip install -r backend/requirements.txt
```

Windows (Command Prompt):

```bat
python -m venv backend\venv
backend\venv\Scripts\activate
pip install -r backend/requirements.txt
```

If `python3` points to an unsupported version, name the version explicitly, for example `python3.13 -m venv backend/venv`.

### 3. Start the backend
With the virtual environment active:

```bash
uvicorn backend.app.main:app --reload
```

API: http://127.0.0.1:8000  
API documentation: http://127.0.0.1:8000/docs

### 4. Start the frontend
Open another terminal in the project root and run (use `python` on Windows):

```bash
cd frontend
python3 -m http.server 5500
```

Frontend: http://127.0.0.1:5500

Keep ports 8000 and 5500: the frontend calls the API at `http://127.0.0.1:8000`, and the API only accepts browser requests from port 5500.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/opportunities` | List opportunities |
| POST | `/api/opportunities` | Create opportunity |
| GET | `/api/opportunities/{opportunity_id}` | Get one opportunity |
| PUT | `/api/opportunities/{opportunity_id}` | Update opportunity |
| DELETE | `/api/opportunities/{opportunity_id}` | Delete opportunity |

## Postman
Start the backend before testing.

- The collection is in `postman/collections/University Research Opportunity Portal-1/`, saved in Postman's local YAML format.
- Alternatively, import the OpenAPI file `postman/specs/University Research Opportunity Portal/index.json` into Postman.

Set the `baseUrl` variable to `http://127.0.0.1:8000`.

## GitHub
https://github.com/Muhammad-Zaheeb/research-opportunity-portal
