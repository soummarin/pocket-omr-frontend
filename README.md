# Quizor (Pocket OMR): Web App

Web frontend for **Quizor** (Pocket OMR), an application for creating, configuring, previewing, printing, and managing QCM / QCS exams with Optical Mark Recognition (OMR) answer grid sheets.

Teachers use it to write the exam, print the answer sheets and export the grades. The [backend](https://github.com/soummarin/pocket-omr-backend) grades the photographed sheets, and the [mobile app](https://github.com/soummarin/pocket-omr-mobile) captures them.

![Question editor](https://raw.githubusercontent.com/soummarin/pocket-omr-backend/main/_docimg/web/questions.png)

## Demo

![Exam list, configuration, questions, answer grid and correction sheet](docs/demo/demo.gif)

Recorded with a sample exam and a simulated API response, so no backend was running.

## My role

Co-developed an end-to-end MCQ grading system, contributing across the FastAPI backend, the React and Flutter interfaces, and the computer vision models. For the models, I contributed to training and comparing them.

## Features

- **Authentication & Account Management**
  - Sign up with email and password validation rules
  - Sign in with JWT access/refresh token handling and automatic token refresh
  - Password recovery flow (`Forgot Password` → `Verify Code` → `Reset Password`)
  - User profile view with avatar upload/removal and current password verification
- **Exam Configuration**
  - Configure exam metadata (title, module/subject, university, department/level, date, duration, candidate instructions)
  - Configure OMR grid settings (number of questions, choices per question, questions per page, checkbox style fill or bubble, grid layout `Linear` / `Double Column`)
  - Manage student rosters manually or import students from `.xlsx`, `.xls`, or `.csv` files
- **Question Builder**
  - Create, edit, and delete questions and answer choices (`A`–`F`+)
  - Support for single or multiple correct answers per question and custom per-question points
- **Sheet Previews & Export**
  - **Question Sheet**: paginated printable question paper with student ID header boxes
  - **Grid Sheet**: OMR bubble sheet with alignment markers, fill instructions, and embedded QR code metadata
  - **Correction Sheet**: teacher answer key table, browser print-all support (Question, Grid, and Correction sheets), backend save, and PDF download modal
- **Exam Management**
  - List saved exams, edit existing exams, delete exams, download generated PDF sheets, and export graded results to Excel (`.xlsx`)

## Tech Stack

- **Framework**: React 19 + Vite 8
- **Routing**: React Router DOM v7
- **Styling**: Tailwind CSS 3 + custom responsive CSS
- **Icons & QR**: `lucide-react`, `qrcode.react`
- **PDF / Export Utilities**: `jspdf`, `html2canvas`, `qrcode` (installed in `package.json`), plus backend PDF & Excel endpoints

## Project Structure

```text
pocket-omr-frontend/
├── index.html
├── package.json
├── vite.config.js                  # Dev server pinned to port 5173 (strictPort)
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
├── public/
│   ├── favicon.svg
│   └── icons.svg
└── src/
    ├── main.jsx                    # Application entry point
    ├── App.jsx                     # Router & top-level context providers
    ├── api.js                      # Backend API client, token refresh & exam helpers
    ├── index.css                   # Tailwind CSS directives
    ├── App.css
    ├── assets/                     # Logos and auth page illustrations
    ├── context/
    │   ├── Examconfigcontext.jsx   # Exam metadata, grid settings & student list state
    │   ├── QuestionsContext.jsx    # Questions, choices, correct answers & points state
    │   ├── ExamListContext.jsx     # Backend exam CRUD state
    │   └── UserContext.jsx         # Authenticated user profile & avatar state
    ├── hooks/
    │   └── useDownloadPDF.js       # Sequential PDF sheet download hook
    ├── utils/
    │   └── answerVector.js         # One-hot answer key & grading comparison helpers
    └── pages/
        ├── SignIn.jsx
        ├── SignUp.jsx
        ├── ForgotPassword.jsx
        ├── VerifyCode.jsx
        ├── ResetPassword.jsx
        ├── DashboardLayout.jsx     # Protected dashboard shell & sidebar navigation
        ├── Profile.jsx
        ├── ExamConfig.jsx
        ├── QuestionsCreation.jsx
        ├── QuestionSheet.jsx
        ├── GridSheet.jsx
        ├── CorrectionSheet.jsx
        └── ExamList.jsx
```

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **Pocket OMR Backend** running locally at `http://localhost:8000`

### Installation

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

Vite runs on `http://localhost:5173` (`strictPort: true` in `vite.config.js` so `localStorage` auth tokens remain consistent across restarts).

### Available Scripts

- `npm run dev` — Start the Vite development server on port `5173`
- `npm run build` — Build the production bundle into `dist/`
- `npm run lint` — Run ESLint across the project
- `npm run preview` — Preview the production build locally

## Backend API Integration

The frontend currently points to `http://localhost:8000` (configured in `src/api.js`, `src/hooks/useDownloadPDF.js`, and password-reset/import endpoints) and expects the following backend routes:

- **Auth**: `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me`, `POST /api/v1/auth/send-reset-code`, `POST /api/v1/auth/verify-reset-code`, `POST /api/v1/auth/reset-password`
- **Exams**: `GET /api/v1/exams`, `POST /api/v1/exams`, `PUT /api/v1/exams/{id}`, `DELETE /api/v1/exams/{id}`, `GET /api/v1/exams/{id}/results.xlsx`
- **Students & PDF**: `POST /api/v1/students/parse-file`, `POST /generate-pdf`

## Routes

| Path | Description |
| --- | --- |
| `/` | Redirects to `/signin` |
| `/signin` | User sign-in |
| `/signup` | New account registration |
| `/forgot-password` | Request password reset code |
| `/verify-code` | Verify 4-digit reset code |
| `/reset-password` | Set a new password |
| `/dashboard/profile` | User profile & password verification |
| `/dashboard/exam-config` | Exam configuration & student roster |
| `/dashboard/questions` | Question & answer key editor |
| `/dashboard/preview` | Question sheet preview |
| `/dashboard/grid-preview` | OMR grid sheet preview |
| `/dashboard/correction` | Correction key preview, print, save & PDF download |
| `/dashboard/exam-list` | Saved exams list, PDF/Excel export, edit & delete |

## Limitations

- The backend address is fixed to `http://localhost:8000` in the source code.
- There are no automated frontend tests yet.
