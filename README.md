# MCQ Maker

An MCQ (multiple choice question) exam platform built with Next.js, TypeScript and PostgreSQL: admins publish timed exams, students take them and get an instant scored result.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Live demo:** https://mcqmaker-nine.vercel.app/

## Features

- **Admin panel**: create exams with subject, exam and chapter names, set the time limit and marking scheme, activate or deactivate exams, and delete them.
- **Bulk question upload**: paste a `var questions = [...]` JavaScript array; it is parsed safely (no `eval`) and every question is validated with Zod.
- **Student entry**: students start an exam with their name and an 11-digit phone number; no account is needed.
- **Timed exams**: a countdown timer with automatic submission when time runs out.
- **Exam helpers**: floating header and submit button, plus a tracker for unanswered questions.
- **Scoring**: configurable marks per correct answer and negative marking per wrong answer (defaults: +4 / -1).
- **Results**: score card, performance analysis, a detailed answer review and a printable result page.

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, server actions), React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI, lucide-react |
| Database | PostgreSQL with Prisma ORM |
| Authentication | Admin JWT in an HTTP-only cookie (jsonwebtoken, bcrypt) |
| Validation | Zod |
| State management | Zustand |

## Project Structure

```
├── app/                 # Next.js App Router pages (home, enter, exam, result, admin, api)
├── actions/             # Server actions (admin)
├── src/
│   ├── actions/         # Server actions (enter, submit, admin)
│   ├── components/      # Exam, quiz, result and UI components
│   ├── hooks/           # useQuizTimer
│   ├── lib/             # Auth, database client, question parser, scoring
│   └── store/           # Zustand quiz store
├── components/          # Shared React components
├── prisma/              # Schema, migrations and seed script
├── middleware.ts        # Protects /admin and /exam routes
└── public/              # Static files
```

## Getting Started

### Prerequisites

- Node.js 20 or later and npm
- A PostgreSQL database (local, or hosted such as Neon)

### Installation

```bash
git clone https://github.com/epsilonnotpstu/mcqmaker.git
cd mcqmaker
npm install            # also runs `prisma generate`
```

### Environment Variables

Copy `.env.example` to `.env` and fill in the values:

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `ADMIN_JWT_SECRET` | Yes in production | Secret for signing the admin session (falls back to `JWT_SECRET`) |
| `ADMIN_USERNAME` | Yes | Admin login username |
| `ADMIN_PASSWORD_HASH` | Recommended | bcrypt hash of the admin password |
| `ADMIN_PASSWORD` | Optional | Plain-text password, used only if no hash is set (not recommended) |

Generate a password hash with:

```bash
node -e "console.log(require('bcrypt').hashSync('your-password', 10))"
```

Next.js expands `$VARIABLES` in `.env` files, so escape each `$` in the hash as `\$`.

> **Security note:** if `ADMIN_USERNAME` is not set, the app falls back to a built-in default admin login intended for local development only. Always set `ADMIN_USERNAME` and a password in any deployed environment.

### Database Setup

```bash
npx prisma migrate dev     # create tables (development)
npm run db:seed            # optional: sample exam and questions
```

### Running

```bash
npm run dev                # http://localhost:3000
npm run build && npm start # production build
npm run lint
```

## Usage

### Admin

1. Go to `/admin/login` and sign in with the credentials from your environment.
2. Create an exam and set its time limit and marking scheme.
3. Add questions by pasting a JavaScript array in this format:

   ```js
   var questions = [
     { q: "What is 2 + 2?", options: ["3", "4", "5", "6"], correct: 1 },
   ];
   ```

   `correct` is the zero-based index of the right option.
4. Mark the exam as active so students can take it.

### Student

1. Visit the homepage and choose to enter the exam.
2. Enter your name and phone number.
3. Answer the questions before the timer runs out, then submit.
4. Review your score and answers on the result page, and print it if needed.

## Deployment

The app is deployed on Vercel. A typical setup:

1. Push the repository to GitHub and import it in [Vercel](https://vercel.com).
2. Create a PostgreSQL database (for example Neon through **Storage → Create**) and set `DATABASE_URL`.
3. Set `ADMIN_JWT_SECRET`, `ADMIN_USERNAME` and `ADMIN_PASSWORD_HASH`.
4. Apply migrations against the production database: `npm run db:migrate` (runs `prisma migrate deploy`).
5. Optionally seed sample data: `npm run db:seed`.

Railway and Render, which also offer hosted PostgreSQL, work in the same way.

## Troubleshooting

- **Build fails**: run `npm run build` locally and fix any TypeScript errors.
- **Database errors**: check `DATABASE_URL` and that migrations have been applied.
- **Cannot log in as admin**: check `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH` (with `$` escaped) and `ADMIN_JWT_SECRET`.

## Contributing

Issues and pull requests are welcome. Please run `npm run lint` and `npm run build` before submitting.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto**, Patuakhali Science and Technology University (PSTU), Bangladesh

- GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
