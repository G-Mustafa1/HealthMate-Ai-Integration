# 🏥 HealthMate AI — Intelligent Healthcare & Medical Report Analysis Platform

<div align="center">

[![Next.js](https://img.shields.io/badge/Next.js-16.3-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-8E75C2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Media_Storage-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)](https://cloudinary.com/)

<br />

<p align="center">
  <strong>An AI-powered full-stack health companion that translates complex medical reports into plain English and natural Roman Urdu, tracks vital signs over time, and delivers actionable health insights.</strong>
</p>

[Key Features](#-key-features) • [Application Preview](#-application-preview) • [Tech Stack](#-tech-stack) • [AI Workflow](#-how-gemini-ai-integration-works) • [Getting Started](#-getting-started) • [API Endpoints](#-api-endpoints)

</div>

---

## 📌 Project Overview

**HealthMate AI** addresses one of the most critical challenges in modern patient healthcare: **medical report incomprehensibility**. Diagnostic lab reports (CBC, Lipid profiles, LFTs, Kidney function tests, X-rays, Ultrasounds, MRIs, and CT scans) are filled with complex clinical terminology that often causes confusion, misinterpretation, and anxiety for patients.

Powered by **Google Gemini 2.5 Flash**, HealthMate bridges this gap by transforming diagnostic reports into easily digestible, bilingual explanations:

1. **Medical Report Validation**: Automatically verifies whether an uploaded file is a genuine medical report.
2. **Clinical Summary & Findings**: Highlights normal and abnormal parameters concisely.
3. **Bilingual Explanations**:
   - **Plain English**: Simplified, jargon-free explanation for clear understanding.
   - **Natural Roman Urdu**: Culturally tailored, conversational Roman Urdu breakdown (*"Aap ki report ke mutabiq..."*) designed specifically for South Asian users.
4. **Suggested Questions for Doctor**: Formulates 3 smart, context-specific questions for the patient to ask their physician.
5. **Continuous Vitals Tracking**: Logs Blood Pressure, Blood Sugar / Glucose, Weight, and clinical notes with historical trend tracking.

---

## ✨ Key Features

- 📑 **Multi-Modal Medical Report Analysis**:
  - Upload PDF files or high-resolution images (Lab reports, X-rays, CT/MRI scans, Prescriptions).
  - Multi-modal extraction powered by Google Gemini 2.5 Flash (`@google/genai`) with structured JSON parsing.
  - Zero hallucination guardrails: strictly processes visible diagnostic data.
  - Generates dual-language explanations: **English** + **Roman Urdu**.
  - Suggests 3 targeted questions to ask your doctor during your next appointment.

- 📈 **Vital Signs Tracking & Monitoring**:
  - Record Blood Pressure (Systolic / Diastolic), Blood Sugar / Glucose levels, and Weight.
  - Chronological history with interactive cards, timestamps, and doctor notes.

- 💡 **AI Health Insights & Analytics**:
  - Synthesizes recorded vitals and medical report history to highlight health patterns, potential risk factors, and lifestyle suggestions.

- 🔐 **Robust Authentication & Security**:
  - Secure registration and login using JWT stored in HTTP-only cookies.
  - Password hashing with `bcrypt`.
  - Email verification with 6-digit OTP powered by `Nodemailer` and responsive Handlebars templates.
  - Secure Forgot Password and OTP reset workflow.

- 👤 **Patient Health Profile**:
  - Manage personal details, blood group, emergency contacts, and medical history.
  - Profile avatar upload with Cloudinary integration.

- 🎨 **Modern Responsive UI / UX**:
  - Built with **Next.js 16 (App Router)**, **React 19**, and **Tailwind CSS v4**.
  - Animated ECG heart-pulse visualization, responsive layouts, SweetAlert2 modals, and toast notifications.

---

## 📸 Application Preview

<br />

### 1. Landing Page & Hero Section
*Modern landing page featuring the animated ECG pulse wave, navigation bar, platform highlights, and quick onboarding.*

<div align="center">
  <img src="screenshots/layout.png" alt="HealthMate Landing Page" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

### 2. Authentication & OTP Verification
*Clean authentication interface supporting secure login, sign up, email OTP verification, and password recovery.*

<div align="center">
  <img src="screenshots/auth-1.png" alt="Authentication Interface" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

### 3. Patient Health Dashboard
*Central dashboard displaying current health metrics, recent vitals, quick report actions, and overall status.*

<div align="center">
  <img src="screenshots/dashboard.png" alt="Patient Dashboard" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

### 4. Vital Signs Tracker
*Log and monitor Blood Pressure, Blood Sugar, and Weight with clinical notes and historical records.*

<div align="center">
  <img src="screenshots/vitals.png" alt="Vitals Tracker" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

### 5. Medical Reports & AI Analysis
*Upload medical reports (PDF/Images) with automatic Gemini AI report extraction, summary, and doctor questions.*

<div align="center">
  <img src="screenshots/report.png" alt="Medical Report AI Analysis" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

### 6. AI Health Insights & Diagnostics
*Aggregated wellness evaluation combining diagnostic reports and vital logs to surface personalized recommendations.*

<div align="center">
  <img src="screenshots/ai-insight.png" alt="AI Health Insights" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

### 7. User Profile & Account Settings
*Manage user profile, personal health information, emergency contact details, and Cloudinary avatar.*

<div align="center">
  <img src="screenshots/profile.png" alt="User Profile" width="100%" style="border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.12);" />
</div>

<br />

---

## 🛠️ Tech Stack

### **Frontend**
| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **Next.js** | `16.3+` | React framework with App Router, server rendering & routing |
| **React** | `19.2+` | Modern component UI library |
| **TypeScript** | `5.0+` | Full end-to-end type safety |
| **Tailwind CSS** | `v4` | High-performance styling and responsive layout |
| **Redux Toolkit** | `2.12+` | Centralized state management for Auth, Reports, and Vitals |
| **Lucide React** | Latest | Lightweight icons for healthcare and dashboard UI |
| **SweetAlert2** | `11.26+` | Confirmation modals and alerts |
| **React Hot Toast** | `2.6+` | Real-time toast feedback |
| **Axios** | `1.20+` | REST API communication with credentials |

### **Backend**
| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **Node.js & Express** | `5.1+` | Backend REST API server |
| **MongoDB & Mongoose** | `8.16+` | Schemas for Users, Profiles, Reports, and Vitals |
| **Google Gen AI SDK** | `1.25+` | Multi-modal Gemini 2.5 Flash analysis & Roman Urdu generation |
| **Cloudinary & Multer** | `1.41+` | Cloud file storage for medical PDFs and images |
| **Nodemailer & Handlebars**| `10.0+` | Transactional emails with styled OTP templates |
| **JSON Web Tokens (JWT)** | `9.0+` | Stateless authentication via HTTP-only cookies |
| **Bcrypt** | `6.0+` | Secure password hashing |
| **Node-Cache** | `5.1+` | Server-side response caching |

---

## 🧠 How Gemini AI Integration Works

```
   [User Uploads PDF / Image]
               │
               ▼
   [Express Backend / Multer]
               │
   ┌───────────┴────────────────┐
   ▼                            ▼
[Cloudinary Storage]      [Convert to Base64]
                                │
                                ▼
                   [Google Gemini 2.5 Flash API]
                                │
          ┌─────────────────────┴─────────────────────┐
          ▼                                           ▼
   [Non-Medical File]                          [Medical Report]
          │                                           │
  is_medical_report: false                   is_medical_report: true
  Rejection handled                          ├── Report Title & Date
                                             ├── Clinical Summary
                                             ├── English Explanation
                                             ├── Roman Urdu Translation
                                             └── 3 Questions For Doctor
                                                      │
                                                      ▼
                                            [Stored in MongoDB &
                                             Rendered on Frontend]
```

---

## 📁 Project Directory Structure

```text
HealthMate-Ai-Integration/
├── backend/
│   ├── src/
│   │   ├── cloudinary/         # Cloudinary configuration & storage
│   │   ├── config/             # MongoDB database & cache configuration
│   │   ├── gemini-api/         # Gemini 2.5 Flash prompt & analysis logic
│   │   ├── middleware/         # Auth verification & Multer file upload
│   │   ├── models/             # Mongoose schemas (User, Profile, Reports, Vitals)
│   │   ├── router/             # Express routes (auth, profile, report, vitals)
│   │   ├── templates/          # Handlebars email templates (OTP, reset)
│   │   ├── utils/              # Token generation & email utilities
│   │   └── app.js              # Express app entry point
│   ├── .env                    # Backend environment variables
│   └── package.json
│
├── frontend/
│   ├── app/
│   │   ├── (auth)/             # Authentication routes (login, register, otp, reset)
│   │   ├── (authenticated)/    # Protected routes (dashboard, vitals, reports, insights, profile)
│   │   ├── globals.css         # Tailwind v4 configuration & styles
│   │   ├── layout.tsx          # Root layout with Redux provider
│   │   └── page.tsx            # HealthMate landing page
│   ├── components/             # Reusable UI & dashboard components
│   ├── redux/                  # Redux slices and thunks (auth, reports, vitals)
│   ├── public/                 # Static assets, SVG icons, and images
│   ├── .env                    # Frontend environment variables
│   └── package.json
│
├── screenshots/                # 📷 Application preview screenshots
│   ├── layout.png
│   ├── auth-1.png
│   ├── dashboard.png
│   ├── vitals.png
│   ├── report.png
│   ├── ai-insight.png
│   └── profile.png
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (`v18+` recommended)
- [MongoDB](https://www.mongodb.com/) (Local instance or MongoDB Atlas)
- [Google AI Studio API Key](https://aistudio.google.com/app/apikey) (For Gemini 2.5 Flash)
- [Cloudinary Account](https://cloudinary.com/) (For PDF and image storage)

---

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/HealthMate-Ai-Integration.git
cd HealthMate-Ai-Integration
```

---

### 2. Backend Setup
1. Navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `backend/` directory:
   ```env
   PORT=5000
   CLIENT_URL=http://localhost:3000
   MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/healthmate
   JWT_SECRET=your_super_secret_jwt_key
   
   # Google Gemini API
   GEMINI_API_KEY=your_gemini_api_key

   # Cloudinary Storage
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret

   # Email Configuration (Nodemailer OTP)
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_email_app_password
   ```
4. Start the backend server:
   ```bash
   npm run dev
   ```
   *Backend runs on `http://localhost:5000`.*

---

### 3. Frontend Setup
1. Open a new terminal and navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `frontend/` directory:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:5000
   ```
4. Start the Next.js development server:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📡 API Endpoints

### 🔐 Authentication (`/auth`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Register new user & dispatch email OTP |
| `POST` | `/auth/verify-otp` | Verify 6-digit OTP & activate account |
| `POST` | `/auth/login` | Authenticate user & issue HTTP-only cookie JWT |
| `POST` | `/auth/logout` | Clear auth cookies & terminate active session |
| `POST` | `/auth/forgot-password`| Send password reset OTP code |
| `POST` | `/auth/reset-password` | Set new password with verified OTP |
| `GET`  | `/auth/me` | Fetch currently logged-in user profile |

### 📄 Medical Reports (`/report`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/report/upload` | Upload report (PDF/Image) & trigger Gemini AI analysis |
| `GET`  | `/report/my-reports` | Fetch all analyzed reports for current user |
| `GET`  | `/report/:id` | Fetch specific report with English & Roman Urdu breakdown |
| `DELETE`| `/report/:id` | Remove report from database and Cloudinary |
| `GET`  | `/report/insights` | Aggregate insights across all user reports |

### 🩺 Vital Signs (`/vitals`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/vitals/add` | Log Blood Pressure, Sugar, Weight, and notes |
| `GET`  | `/vitals/all` | Fetch historical vital logs |
| `DELETE`| `/vitals/:id` | Delete a specific vital entry |

### 👤 Profile (`/profile`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET`  | `/profile` | Retrieve user health profile |
| `PUT`  | `/profile/update` | Update personal information & medical history |
| `POST` | `/profile/picture`| Upload and update profile photo via Cloudinary |

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/your-username/HealthMate-Ai-Integration/issues).

---

## 📜 License
This project is licensed under the **ISC License**.
