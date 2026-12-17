# ResumeBee AI

AI-powered resume builder that helps you create ATS-friendly resumes in minutes.

## Features
- Secure auth (JWT + httpOnly cookies)
- Step-by-step resume builder (personal info, education, skills, projects, experience)
- AI generation for summary, skills, project and experience descriptions (Gemini)
- AI content improver
- ATS score analysis with strengths and improvement tips
- Live resume preview

## Tech Stack
Next.js 16, React 19, TypeScript, Tailwind CSS 4, MongoDB + Mongoose,
React Hook Form, Axios, Google Gemini API

## Getting Started
```bash
git clone https://github.com/<your-username>/resumeforge-ai.git
cd resumeforge-ai
npm install
```

Create `.env.local`:
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
```

```bash
npm run dev
```
Open http://localhost:3000

## Roadmap
- [ ] PDF / DOCX export
- [ ] Multiple resume templates
- [ ] Job description matcher
- [ ] Cover letter generator