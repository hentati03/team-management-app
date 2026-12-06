# Team Management App

A full-stack team and project management application with a NestJS API and an Angular frontend.

## Features

- JWT authentication and role-based access control
- Project creation, membership, status, and lifecycle management
- Task assignment, priorities, statuses, and due dates
- Task comments with real-time updates
- Project chat and real-time comments through Socket.IO
- Time tracking and task/project time reports
- Dashboard, workload, productivity, and team analytics
- User profiles, account activation, and role management
- MongoDB persistence through Prisma

## Tech Stack

### Backend

- NestJS 11
- TypeScript
- Prisma ORM
- MongoDB
- Passport JWT
- Socket.IO
- bcrypt
- Jest

### Frontend

- Angular 16
- Angular Material
- Tailwind CSS
- RxJS
- Socket.IO Client
- ngx-toastr

## Repository Structure

```text
team-management-app/
├── management-api/       # NestJS REST API and WebSocket server
│   ├── prisma/           # MongoDB Prisma schema and seed script
│   └── src/              # API modules, controllers, services, and guards
├── management-front/     # Angular web application
│   └── src/app/          # Features, layouts, models, services, and guards
└── README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB 6 or newer, or a MongoDB Atlas connection
- Angular CLI 16 (optional; npm scripts can run the local CLI)

## Configuration

Create `management-api/.env`:

```env
DATABASE_URL=mongodb://127.0.0.1:27017/team_management
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=7d
PORT=3000
```

For MongoDB Atlas, use the provided Atlas connection string as `DATABASE_URL`.

The frontend development environment uses:

- REST API: `http://localhost:3000/api`
- WebSocket server: `http://localhost:3000`
- Angular development server: `http://localhost:4200`

Update [environment.ts](management-front/src/environments/environment.ts) if the API is exposed on a different host or port.

## Installation

Install dependencies separately for the API and frontend:

```bash
cd management-api
npm install
npx prisma generate

cd ../management-front
npm install
```

## Database Seed

To populate MongoDB with sample users, projects, tasks, comments, and time entries:

```bash
cd management-api
npm run seed
```

The seed script clears existing application data before inserting the demo data.

Demo login credentials:

```text
Email: admin@company.com
Password: password123
```

## Running the Application

Start the API:

```bash
cd management-api
npm run start:dev
```

The API is available at `http://localhost:3000/api`.

Start the Angular app in a second terminal:

```bash
cd management-front
npm start
```

Open `http://localhost:4200`.

## API Overview

All REST routes are prefixed with `/api`.

| Area | Base route | Main capabilities |
| --- | --- | --- |
| Auth | `/api/auth` | Register, login, and current user |
| Users | `/api/users` | Profiles, roles, activation |
| Projects | `/api/projects` | Project and member management |
| Tasks | `/api/tasks` | Tasks, status, assignment |
| Comments | `/api/comments` | Task comments |
| Time entries | `/api/time-entries` | Work logs and totals |
| Chat | `/api/chat` | Project chat history |
| Analytics | `/api/analytics` | Dashboard and reports |

REST requests require a bearer token, except public authentication routes. WebSocket namespaces are available for chat and comments:

- `/chat`
- `/comments`

## Available Scripts

### API

Run these commands inside `management-api/`:

```bash
npm run start:dev
npm run build
npm run start:prod
npm run test
npm run test:e2e
npm run test:cov
npm run lint
npm run seed
```

### Frontend

Run these commands inside `management-front/`:

```bash
npm start
npm run build
npm test
```

## Production Build

Build the API:

```bash
cd management-api
npm run build
npm run start:prod
```

Build the frontend:

```bash
cd management-front
npm run build
```

The Angular production build is written to `management-front/dist/management-app/`.