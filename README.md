# Employee Management System

A React-based employee and task management dashboard for separating administrator and employee workflows. The application uses local storage for demo authentication and task data, with role-specific dashboards for managing and viewing work.

## Features

- Role-based login for administrators and employees
- Persistent login session using browser local storage
- Admin dashboard for creating tasks and viewing all employee tasks
- Task statistics for new, active, completed, and failed work
- Employee dashboard displaying tasks by status
- Separate task views for accepted, new, completed, and failed tasks
- Responsive interface built with Tailwind CSS

## Tech Stack

- React 19
- Vite 8
- Tailwind CSS 4
- JavaScript
- ESLint

## Demo Credentials

### Administrator

- **Email:** `admin@example.com`
- **Password:** `123`

### Employees

Employee credentials are stored in [`src/utils/employees.json`](src/utils/employees.json). Open the file to view the available demo accounts.

## Getting Started

### Prerequisites

- Node.js 20 or later
- npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/achu0722005/Employee_Management_system.git
cd Employee_Management_system
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open the local URL displayed by Vite in your browser.

## Available Scripts

- `npm run dev` — start the Vite development server
- `npm run build` — create a production build
- `npm run preview` — preview the production build locally
- `npm run lint` — run ESLint checks

## Project Structure

```text
Employee_Management_system/
├── public/                 # Static public assets
├── src/
│   ├── components/
│   │   ├── Auth/           # Login interface
│   │   ├── Dashboard/      # Admin and employee dashboards
│   │   ├── Tasklist/       # Task status components
│   │   └── others/         # Shared dashboard components
│   ├── context/            # Authentication context
│   ├── utils/              # Demo data and local storage helpers
│   ├── App.jsx             # Application routing and login logic
│   └── main.jsx            # React entry point
├── package.json
└── vite.config.js
```

## Data Storage

This project currently stores authentication and employee data in the browser using `localStorage`. The initial demo records are sourced from:

- `src/utils/admin.json`
- `src/utils/employees.json`

As this project is a frontend demo, credentials and data are not secured for production use. Replace the local-storage implementation with a backend API and secure authentication before deploying it publicly.

## Production Build

```bash
npm run build
npm run preview
```

The generated production files are placed in the `dist` directory.

## Contributing

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Commit your changes and open a pull request.

## License

No license has been specified for this project. Add a license file before reuse or distribution.
