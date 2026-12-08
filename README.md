# DevAssess Pro — Developer Assessment Platform

DevAssess Pro is a full-stack technical screening and live coding assessment platform built for engineering teams and candidates. It solves the challenge of conducting fair, automated technical interviews by combining isolated code execution, hidden test-case grading, and live anti-cheat proctoring.

- **Live Demo:** [devassess-pro.vercel.app](https://devassess-pro.vercel.app/)
- **Repository:** [Developer-Assessment-Platform-frontend](https://github.com/milon1000000/Developer-Assessment-Platform-frontend)

---

## Key Features

- **Coding & MCQ Question Banks:** Curated technical assessment banks supporting both coding challenges and multiple-choice questions.
- **Isolated Code Execution & Grading:** Runs candidate JavaScript solutions inside an isolated Node.js VM sandbox with strict execution timeouts and automated hidden test-case grading.
- **Tokenized Email Invitations:** Secure, time-bound assessment invite links sent to candidates.
- **Live Anti-Cheat & Proctor Monitor:** Tracks tab switching (`visibilitychange`/`blur`), window focus loss, and copy-paste attempts with an audit log pipeline.
- **Role-Based Portals:** Dedicated dashboards and analytics for Candidates, Recruiters, and Super Admins.

---

## Tech Stack

- **Frontend:** Next.js, TypeScript, Tailwind CSS, shadcn/ui
- **Backend:** Node.js, Express.js
- **Database & ORM:** PostgreSQL, Prisma ORM
- **Deployment:** Vercel

---

## Environment Variables

Create a `.env.local` (frontend) / `.env` (backend) file and configure the required variables:

```env
# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:5000/api

# Backend (.env) - if running backend locally
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/devassess_db
JWT_SECRET=your_jwt_secret_key
CLIENT_URL=http://localhost:3000
```

---

## Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/milon1000000/Developer-Assessment-Platform-frontend.git
cd Developer-Assessment-Platform-frontend

# 2. Install dependencies
npm install

# 3. Configure environment variables
# Add .env.local using the example above

# 4. Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Author

**Md. Mahinur Rahman Milon**
- Portfolio: [milon-protfolio-omega-self.vercel.app](https://milon-protfolio-omega-self.vercel.app/)
- GitHub: [@milon1000000](https://github.com/milon1000000)
- LinkedIn: [md-mahinur-rahman-milon](https://www.linkedin.com/in/md-mahinur-rahman-milon-a70748317)
