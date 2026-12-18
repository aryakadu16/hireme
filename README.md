# HIREME 🌿

**A Smarter Way to Navigate Your Career**

HIREME is a modern career management and job application platform designed to simplify the job-seeking journey. It brings essential career tools together in one place, helping users manage their professional profiles, build resumes, discover opportunities, and track applications.

## ✨ Features

- **Career Dashboard** – Personalized dashboard with career overview and activity.
- **Resume Upload** – Upload and review professional resumes.
- **Resume Builder** – Create and customize professional resumes.
- **Resume Optimizer** – Review resume quality and identify improvement opportunities.
- **Job Discovery** – Explore job opportunities with search and filters.
- **Application Tracker** – Organize applications and monitor their progress.
- **Cover Letter Generator** – Create tailored cover letters.
- **Interview Coach** – Practice interview questions and prepare for opportunities.
- **Recruiter Outreach** – Prepare professional recruiter communications.
- **Profile Management** – Manage personal details, experience, skills and career preferences.

## 🎨 Design Identity

**Forest Green × Champagne**

- Forest Green: `#183C32`
- Secondary Green: `#315D4B`
- Champagne: `#F5F0E5`
- Muted Gold: `#D8C8A7`
- Dark Ink: `#292F2A`

The interface focuses on accessibility, responsive layouts, editorial typography and a clean professional experience.

## 🛠️ Technology Stack

Current frontend:
- HTML5
- CSS3
- Vanilla JavaScript
- Browser LocalStorage

Planned backend:
- Supabase Authentication
- PostgreSQL Database
- Supabase Storage
- AI API Integration

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/hireme.git
```

### 2. Open the project

Navigate to the project directory.

```bash
cd hireme
```

### 3. Run the application

Open `index.html` directly in your browser.

No Node.js installation or build process is required.

## 🔐 Demo Login

The current prototype includes frontend demo authentication.

**Email:** `demo@hireme.app`

**Password:** `HireMe@123`

Google authentication and account registration are displayed as future integrations requiring supervisor/backend authorization.

## 📦 Deployment Using GitHub Pages

1. Create a GitHub repository named `hireme`.
2. Upload the `index.html` file.
3. Open repository Settings.
4. Navigate to Pages.
5. Select Deploy from a branch.
6. Choose the `main` branch.
7. Select the `/root` folder.
8. Click Save.
9. Wait for deployment.
10. Open the generated GitHub Pages URL.

## 🔮 Future Backend Development

The current version is a frontend prototype. The following backend implementation is planned.

### Phase 1: Project Setup
- Create a Supabase project.
- Configure environment and project credentials.
- Connect the frontend to Supabase.
- Design the PostgreSQL database.

### Phase 2: Authentication
- Implement email/password registration and login.
- Integrate Google OAuth.
- Add email verification.
- Implement password reset.
- Add secure session management.
- Implement user roles and supervisor approval.

### Phase 3: Database
Create tables for:
- Users and profiles.
- Career preferences.
- Resumes.
- Education.
- Experience.
- Skills.
- Projects.
- Certifications.
- Saved jobs.
- Job applications.
- Cover letters.
- Interview preparation.
- Recruiter outreach.

### Phase 4: Resume Management
- Integrate Supabase Storage.
- Implement secure resume uploads.
- Add PDF/DOCX text extraction.
- Integrate an AI resume-parsing service.
- Store extracted profile information.
- Support editing and version management.

### Phase 5: AI Integration
- Resume analysis and optimization.
- Job matching.
- Cover letter generation.
- Interview question generation.
- Interview feedback.
- Recruiter message generation.

AI API keys must be stored securely on the backend, never exposed in frontend JavaScript.

### Phase 6: Job and Application Management
- Integrate legitimate job data sources.
- Implement job search and filtering.
- Save jobs to user accounts.
- Track application statuses.
- Add reminders and notifications.
- Implement user-approved application automation where supported.

### Phase 7: Security and Deployment
- Configure Row Level Security (RLS).
- Protect user-specific information.
- Validate uploaded files.
- Implement secure storage policies.
- Add backend authorization.
- Test authentication and data access.
- Deploy the backend and connect it to the frontend.

## 🔒 Security Notice

The current prototype uses browser-based demo data and is not intended for production authentication or storage of sensitive information.

Real authentication, file storage, AI integrations and application submissions require backend implementation.

## 📱 Responsive Design

HIREME is designed to support:
- Desktop.
- Laptop.
- Tablet.
- Mobile devices.

## 📌 Project Status

**Current Stage:** Frontend Prototype

**Upcoming Stage:** Backend Integration and Full-Stack Development

---

Developed as a career technology project focused on simplifying the job-search and application management experience.

**HIREME — Your career journey, organized.**
