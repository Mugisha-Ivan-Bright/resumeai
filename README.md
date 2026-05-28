# Resumind — AI-Powered Resume Analyzer

Upload your resume, enter a target job description, and get instant AI-powered feedback across five dimensions: **ATS compatibility**, **tone & style**, **content**, **structure**, and **skills** — each with a score and actionable tips.

Built with React 19, React Router v7 (SSR), TypeScript, Tailwind CSS v4, and [Puter.js](https://puter.com) for cloud auth, file storage, AI chat, and key-value storage.

## Features

- **PDF Upload** — Drag-and-drop or browse to upload your resume (PDF, max 10MB)
- **AI Analysis** — Uses Google Gemini 3.1 Pro via Puter.js to analyze your resume against a job description
- **Detailed Scores** — Overall score (0–100) plus per-category breakdowns: ATS, Tone, Content, Structure, Skills
- **PDF Preview** — First page of your resume rendered as an image
- **Resume History** — All past analyses saved and displayed as cards on the home page
- **Authentication** — Puter.js cloud-based login (no custom backend needed)

## Tech Stack

| Layer                | Technology                                      |
|----------------------|-------------------------------------------------|
| Language             | TypeScript (strict)                             |
| Frontend             | React 19, React Router v7 (SSR), Tailwind CSS 4 |
| Build Tool           | Vite 8                                          |
| State Management     | Zustand 5                                       |
| File Upload          | react-dropzone                                  |
| PDF Rendering        | pdfjs-dist 5 (client-side)                      |
| Cloud Backend        | Puter.js 2 (auth, fs, AI chat, KV store)        |

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Sign in with your Puter account (or create one at [puter.com](https://puter.com)), then upload a resume to see the analysis.

## Available Scripts

| Script          | Description                                  |
|-----------------|----------------------------------------------|
| `npm run dev`   | Start development server with HMR            |
| `npm run build` | Build client + server bundles to `build/`    |
| `npm run start` | Serve the production build (run `build` first) |
| `npm run typecheck` | Run TypeScript type checking               |

## Docker

```bash
docker build -t resumind .
docker run -p 3000:3000 resumind
```

## How It Works

1. You upload a PDF resume and provide a target job title and description.
2. The app converts the first page of the PDF to a PNG image (client-side, using pdfjs-dist).
3. The image and a structured prompt are sent to Puter's AI chat API (`gemini-3.1-pro`).
4. The AI returns a JSON feedback object with scores and improvement tips for each category.
5. The result is saved to Puter's KV store and displayed on the detail page.

## Project Structure

```
app/
├── components/     # UI components (ATS, Details, FileUploader, ResumeCard, etc.)
├── lib/            # Utilities: pdf2img, Puter store, helpers
├── routes/         # Page components: home, upload, resume, auth, wipe
├── root.tsx        # App root layout
└── routes.ts       # Route configuration
constants/          # Sample data and AI prompts
public/             # Static assets (icons, images)
types/              # TypeScript type definitions
```

## License

MIT
