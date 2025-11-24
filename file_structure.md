# Project File Structure

This document describes the layout of the Todo App project and the purpose of each top‑level file and directory. It is intended to help developers quickly understand where to find source code, configuration, and assets.

```
<project-root>/
├── .devops_agent/            # Internal data for the DevOps AI agent (sessions, logs, etc.)
├── .git/                     # Git repository metadata (do not modify manually)
├── .gitignore                # Files and directories ignored by Git
├── .dockerignore             # Files excluded from Docker build context
├── Dockerfile                # Instructions to build the Docker image for the app
├── package.json              # Node.js project metadata, scripts, and dependencies
├── package-lock.json         # Exact versions of installed npm packages
├── README.md                 # Project overview, setup instructions, and usage guide
├── server.js                 # Express server implementation (API routes, middleware)
├── file_structure.md         # **This file** – documentation of the project structure
├── public/                   # Static assets served by Express
│   ├── index.html            # Main HTML page for the UI
│   ├── style.css            # Stylesheet for the UI
│   └── app.js               # Front‑end JavaScript (fetch API calls, UI logic)
└── test/ (optional)         # Place for unit/integration tests (e.g., Jest)
```

## Descriptions

- **.devops_agent/** – Stores session data for the DevOps AI agent used in this workspace. It is not part of the application runtime.
- **.git/** – Standard Git directory containing commit history, branches, and configuration.
- **.gitignore** – Lists files/folders that should not be tracked by Git (e.g., `node_modules`).
- **.dockerignore** – Prevents unnecessary files from being sent to the Docker daemon during image build.
- **Dockerfile** – Defines the steps to containerize the Node.js application, including installing dependencies and exposing port `3001`.
- **package.json** – Declares project dependencies, scripts (`npm start`, `npm run dev`, `npm test`), and basic metadata.
- **package-lock.json** – Locks the exact versions of all npm packages to ensure reproducible installs.
- **README.md** – Provides a detailed introduction, feature list, setup instructions, API reference, and usage examples.
- **server.js** – Core backend file that sets up the Express server, defines RESTful API endpoints for managing todos, and includes health‑check route.
- **public/** – Contains all client‑side resources served as static files:
  - `index.html` – The single‑page UI layout.
  - `style.css` – Styling for the UI components.
  - `app.js` – JavaScript that interacts with the backend API (CRUD operations).
- **file_structure.md** – This documentation file describing the project layout.
- **test/** – (If added) Directory for automated tests. You can place Jest, Mocha, or Vitest test suites here.

Feel free to modify or extend this structure as the project evolves. Keeping the layout clear helps new contributors onboard quickly and reduces confusion about where code resides.
