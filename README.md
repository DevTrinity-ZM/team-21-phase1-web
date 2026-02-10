# team-21-phase1-web - Collaborative Learning Hub

A web application that helps students manage group projects in one place by allowing them to create study groups, share resources, track tasks, and monitor progress—all without juggling multiple tools.


## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [Team Workflow](#team-workflow)
- [API & Database Documentation](#api--database-documentation)
- [Contribution Guidelines](#contribution-guidelines)
- [License](#license)


## Overview

The Collaborative Learning Hub provides student groups with a structured workspace for project collaboration. Users can register, form groups, upload and share files, assign and track tasks, and visualize overall progress. Optional enhancements include activity feeds, task comments, and simple file version history.

**Problem we're solving:** Students currently juggle WhatsApp, Google Drive, email threads, and scattered to-do lists for group projects. We're centralizing all of that into one dedicated platform.


## Features

### Core Features (Phase 1)
- ✅ User registration and session-based authentication  
- ✅ Create study groups or join existing ones via invite codes  
- ✅ Upload and share files within groups with rich previews (PDFs, images)  
- ✅ Create, assign, and track tasks with completion status  
- ✅ Role-based permissions (group admin vs. member)  
- ✅ Progress analytics dashboard (completion rates, contribution charts)  

### Enhanced Features (Phase 2 - if time permits)
- ⏳ Real-time activity feed for group updates  
- ⏳ Task comments and discussions  
- ⏳ Basic file version history  


## Tech Stack

- **Backend:** Python 3.10+ with Flask framework  
- **ORM:** SQLAlchemy for database interactions  
- **Database:** PostgreSQL 14+  
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (potential React components)  
- **File Storage:** Server-side uploads with metadata tracking in PostgreSQL  
- **Security:** Session-based authentication, bcrypt password hashing, role-based access control  


## Project Structure
```
team-21-phase1-web/
├── backend/                    # Flask backend code
│   ├── app/
│   │   ├── __init__.py        # Flask app factory
│   │   ├── config.py          # Configuration (DB URI, secret keys)
│   │   ├── models/            # Database models
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── group.py
│   │   │   ├── task.py
│   │   │   └── file.py
│   │   ├── routes/            # API endpoints
│   │   │   ├── __init__.py
│   │   │   ├── auth.py        # /api/auth/* (login, register, logout)
│   │   │   ├── groups.py      # /api/groups/* (create, join, list)
│   │   │   ├── tasks.py       # /api/tasks/* (CRUD operations)
│   │   │   └── files.py       # /api/files/* (upload, download)
│   │   └── services/          # Business logic
│   │       ├── __init__.py
│   │       ├── auth_service.py
│   │       ├── group_service.py
│   │       ├── task_service.py
│   │       └── file_service.py
│   ├── uploads/               # User-uploaded files (gitignored)
│   ├── migrations/            # Database migration scripts
│   ├── run.py                 # Backend entry point
│   ├── requirements.txt       # Python dependencies
│   └── .env.example           # Environment variables template
├── frontend/                  # Frontend pages, scripts, and styles
│   ├── index.html             # Landing page
│   ├── pages/
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── dashboard.html     # User's groups overview
│   │   └── group.html         # Individual group workspace
│   ├── components/            # Reusable UI components
│   │   ├── navbar.html
│   │   ├── task-card.html
│   │   └── file-list.html
│   ├── js/
│   │   ├── api.js             # Axios/fetch wrappers for backend calls
│   │   ├── auth.js            # Login/register form handlers
│   │   ├── groups.js          # Group management logic
│   │   ├── tasks.js           # Task CRUD operations
│   │   └── utils.js           # Helper functions
│   ├── css/
│   │   ├── main.css           # Global styles
│   │   ├── components.css     # Component-specific styles
│   │   └── dashboard.css      # Page-specific styles
│   └── assets/                # Images, icons, fonts
├── docs/                      # Project documentation
│   ├── API.md                 # API endpoint specifications
│   ├── database_schema.md     # ERD and table descriptions
│   └── setup_guide.md         # Detailed setup for team members
├── .gitignore
├── README.md
└── LICENSE
```


## Setup Instructions

### Prerequisites
- Python 3.10 or higher  
- PostgreSQL 14 or higher  
- Git  

### 1. Clone the Repository
```bash
git clone https://github.com/DevTrinity-ZM/team-21-phase1-web.git
cd team-21-phase1-web
```

### 2. Set Up the Backend

#### Create a Virtual Environment
```bash
python -m venv venv

# Activate it:
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows
```

#### Install Dependencies
```bash
pip install -r backend/requirements.txt
```

#### Configure the Database
1. Create a PostgreSQL database:
```sql
   CREATE DATABASE collab_learning_hub;
```

2. Copy the environment template and fill in your credentials:
```bash
   cp backend/.env.example backend/.env
```

3. Edit `backend/.env`:
```
   DATABASE_URL=postgresql://username:password@localhost:5432/collab_learning_hub
   SECRET_KEY=your-secret-key-here
   FLASK_ENV=development
```

#### Run Database Migrations
```bash
cd backend
flask db init            # Only needed once
flask db migrate -m "Initial migration"
flask db upgrade
cd ..
```

#### Start the Backend Server
```bash
python backend/run.py
```
Backend will run at `http://localhost:5000`

### 3. Set Up the Frontend

Simply open `frontend/index.html` in your browser, or use a local server:
```bash
# Option 1: Python's built-in server
cd frontend
python -m http.server 8000

# Option 2: VS Code Live Server extension
# Right-click index.html → "Open with Live Server"
```

Frontend will be accessible at `http://localhost:8000`

### 4. Verify Setup
- Navigate to `http://localhost:8000` (frontend)
- Register a new user account
- Create a test group
- Upload a sample file
- Create a task and mark it complete


## Team Workflow

### Roles & Responsibilities

**Nanetu - Backend Lead & Repo Manager**  
- Backend architecture, database schema design, core business logic  
- API contracts, authentication, security  
- Final code reviews and merges  

**chewemilambo2026-star - Backend Support**  
- Implement API endpoints following defined contracts  
- Write database queries and handle request validation  
- Return structured JSON responses per guidelines  

**PaulineMalawa - Frontend Core**  
- Create application pages and set up routing  
- Structure main UI components  

**Tasha-06 - Frontend Forms & State**  
- Build forms and manage form-specific state (input values, validation)  
- Handle user input validation and submit data to backend APIs  

**Nancy-445-Bwalya - Frontend Integration & UI**  
- Integrate frontend components with backend APIs  
- Handle loading/error states, implement UI interactions (modals, buttons)  
- Build reusable components and manage application state  

### Branch Strategy

We use **feature branches** with the following naming convention:
```
feature/auth-login          # New features
fix/task-update-bug         # Bug fixes
docs/api-endpoints          # Documentation updates
```

**Workflow:**
1. Pull latest `main`: `git pull origin main`
2. Create your branch: `git checkout -b feature/your-feature-name`
3. Make changes and commit: `git commit -m "Add user login endpoint"`
4. Push to remote: `git push origin feature/your-feature-name`
5. Open a Pull Request on GitHub
6. Wait for code review from Backend Lead
7. After approval, merge into `main`

### Communication

- **Daily standups (async):** Post progress updates in the team chat
- **Blockers:** Tag the Backend Lead immediately if stuck
- **Questions:** Check `docs/` folder first, then ask in the group

### Code Standards

- **Python:** Follow PEP 8, use meaningful variable names
- **JavaScript:** Use `const`/`let` (no `var`), camelCase for variables
- **Commits:** Write clear messages ("Fix task deletion bug" not "fixed stuff")
- **Comments:** Explain *why*, not *what* (code should be self-explanatory)


## API & Database Documentation

Detailed documentation is maintained in the `docs/` folder:

- **[API.md](docs/API.md)** - Complete API endpoint specifications with request/response examples
- **[database_schema.md](docs/database_schema.md)** - Entity-relationship diagrams and table definitions

### Quick API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/auth/register` | POST | Create new user account |
| `/api/auth/login` | POST | Authenticate user, create session |
| `/api/auth/logout` | POST | End user session |
| `/api/groups` | GET | List user's groups |
| `/api/groups` | POST | Create new group |
| `/api/groups/<id>/join` | POST | Join group via invite code |
| `/api/groups/<id>/tasks` | GET | Get all tasks for a group |
| `/api/tasks` | POST | Create new task |
| `/api/tasks/<id>` | PATCH | Update task (complete, reassign) |
| `/api/files/upload` | POST | Upload file to group |
| `/api/files/<id>` | GET | Download file |


## Contribution Guidelines

### Before You Start
1. Read through `docs/API.md` and `docs/database_schema.md`
2. Set up your local environment following [Setup Instructions](#setup-instructions)
3. Familiarize yourself with the codebase structure

### Making Changes
1. **Always pull latest `main` before creating a branch**
2. **Write tests** for new features (if time permits)
3. **Test locally** before pushing:
   - Backend: Run `pytest` in the `backend/` folder
   - Frontend: Manually test in browser
4. **Keep PRs focused** - one feature or fix per PR

### Pull Request Checklist
- [ ] Code follows project style guidelines
- [ ] No merge conflicts with `main`
- [ ] All new endpoints documented in `docs/API.md`
- [ ] Database changes reflected in `docs/database_schema.md`
- [ ] Tested locally and confirmed working
- [ ] Descriptive PR title and summary

### Getting Help
- **Stuck on Flask/SQLAlchemy?** Check [Flask docs](https://flask.palletsprojects.com/) or ask Backend Lead
- **Frontend issues?** Consult [MDN Web Docs](https://developer.mozilla.org/) or team frontend members
- **Git problems?** [Git documentation](https://git-scm.com/doc) or post in team chat


## License

This project is built for educational purposes as part of a web development learning program. Not licensed for commercial use.

---

**Project Timeline:** 3 months (January - March 2025)  
**Team:** DevTrinity-ZM Team 21  
**Contact:** <nanetumushongoma@gmail.com>