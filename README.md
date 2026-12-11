# AI Expense Tracker

A full-stack personal finance application for recording income and expenses, reviewing spending patterns, managing budgets, and processing receipt uploads.

**Repository maintainer:** [Piyush Goyal](https://github.com/Piyushg000)

This repository is maintained as a customized portfolio project based on the open-source **Paisable** application. The existing upstream codebase and its original license notices are acknowledged below.

## Features

- **Authentication:** JWT-based registration and login.
- **Transaction management:** Record income and expenses with categories.
- **Financial overview:** Review balances, summaries, and transaction trends.
- **Charts and analytics:** Visualize income, expenses, and category breakdowns.
- **Receipt processing:** Upload receipts and extract expense details using Google Gemini OCR.
- **Account settings:** View profile information and permanently delete an account.

Feature availability depends on the configured backend services and environment variables.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, React Router, Axios |
| Styling and UI | Tailwind CSS, Lucide React, React Icons |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens, bcryptjs |
| Receipt OCR | Google Gemini SDK |
| File uploads | Multer |
| API documentation | OpenAPI 3.0 |
| Testing | Jest, Supertest, Vitest, Testing Library |
| Development | Nodemon, ESLint |

## Repository structure

```text
.
├── backend/       # Express API, routes, controllers, models and middleware
├── docs/          # OpenAPI specification
├── frontend/      # React application built with Vite
├── docker-compose.yml
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```

## Getting started

### Prerequisites

- Node.js and npm
- A MongoDB database (local or MongoDB Atlas)
- A Google Gemini API key for receipt OCR

### 1. Clone this repository

```bash
git clone https://github.com/Piyushg000/AI-Powered-Expense-Tracker.git
cd AI-Powered-Expense-Tracker
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=5000
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=your-gemini-api-key
KEEP_ALIVE_URL=http://localhost:5000
```

Start the API in development mode:

```bash
npm run dev
```

The backend is expected to run at `http://localhost:5000`.

### 3. Configure the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside `frontend/`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Vite will print the local development URL (typically `http://localhost:5173`).

## API documentation

The API specification is maintained in [docs/openapi.yaml](./docs/openapi.yaml). It can be opened with [Swagger Editor](https://editor.swagger.io/) or imported into API clients such as Postman.

The documented API areas include authentication, transactions, analytics, receipt uploads, and account management.

## Environment and security

- Never commit real `.env` files, API keys, database credentials, or JWT secrets.
- Use strong, unique secrets outside local development.
- Configure the frontend API URL and backend environment variables separately for each deployment environment.
- Do not expose private credentials in screenshots, logs, issues, or documentation.

## Testing

Backend tests:

```bash
cd backend
npm test
```

Frontend tests:

```bash
cd frontend
npm test
```

Run the relevant test suites after making changes. These commands are provided by the existing project configuration; test coverage and passing status should be verified in the environment where the application is run.

## Deployment

The application can be deployed with a separately configured frontend and backend.

- **Backend:** configure the Node.js service to install dependencies and run `npm start`.
- **Frontend:** build with `npm run build` and publish the generated `dist` directory.
- **Database:** configure a reachable MongoDB instance.
- **Environment variables:** set production values in the hosting provider's secret/environment-variable settings.

Set `VITE_API_URL` to the deployed backend API base URL, ending in `/api`. No live deployment is claimed by this repository documentation.

## Repository maintenance

This repository is maintained by [Piyush Goyal](https://github.com/Piyushg000). Repository-level customization includes the project name and application metadata, setup documentation, and portfolio presentation. Please refer to the commit history for the exact changes made in this repository.

## Original project and license

This project is based on [Paisable](https://github.com/Code-A2Z/paisable), originally developed by [Archa (@archa8)](https://github.com/archa8), with contributions from the upstream community. The upstream codebase is acknowledged here, and its original notices are retained.

The original [MIT License](./LICENSE), including its copyright notice, must accompany this project. See the license file for the complete terms.

For contribution workflow and repository guidelines, see [CONTRIBUTING.md](./CONTRIBUTING.md).
