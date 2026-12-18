# PostIT

Full-stack blog platform where users can register, log in, create and manage their own posts and upload images.

**[Live demo](https://post-it-orcin.vercel.app)**

![PostIT home page](docs/home.png)

## Features

- User registration and login with JWT authentication
- Create, edit and delete posts (CRUD)
- Image uploads stored in Supabase Storage
- Protected routes and endpoints (only authorized users can manage content)
- Responsive UI for mobile, tablet and desktop

## Tech Stack

**Frontend:** Next.js, React, TypeScript, Tailwind CSS
**Backend:** NestJS, REST API, JWT
**Database:** PostgreSQL, Prisma ORM
**Storage:** Supabase Storage
**Deployment:** Vercel (frontend), Render (backend), Neon (PostgreSQL)

## Project Structure

```
post-it/
├── frontend/   # Next.js application
├── backend/    # NestJS REST API + Prisma schema
└── vercel.json
```

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL database (local or [Neon](https://neon.tech))
- Supabase project with a storage bucket

### 1. Clone the repository

```bash
git clone https://github.com/dariakulish1/post-it.git
cd post-it
```

### 2. Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
NEXT_PUBLIC_API_URL=http://localhost
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
NEXT_PUBLIC_SUPABASE_STORAGE_BUCKET=post-images
```

```bash
npx prisma migrate dev
npm run start:dev
```

The API runs on `http://localhost:3000`

### 3. Frontend

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

```bash
npm run dev
```

The app runs on `http://localhost:3001`

## API Overview

| Method | Endpoint | Description | Auth |
| ------ | -------- | ----------- | ---- |
| POST | `/auth/register` | Register a new user | No |
| POST | `/auth/login` | Log in and receive a JWT | No |
| GET | `/posts` | Get all posts | No |
| POST | `/posts` | Create a post | Yes |
| PATCH | `/posts/:id` | Update a post | Yes |
| DELETE | `/posts/:id` | Delete a post | Yes |


## What I Learned

- Designing a REST API with NestJS and connecting it to PostgreSQL via Prisma
- Implementing JWT authentication across a separate frontend and backend
- Handling file uploads with Supabase Storage
- Deploying a full-stack app across Vercel, Render and Neon

## Author

**Daria Kulish**, Front-end Developer
[LinkedIn](https://linkedin.com/in/daria-kulish-5a4a66257) · [Portfolio](https://kulish-portfolio.vercel.app) · dashaklsh1507@gmail.com
