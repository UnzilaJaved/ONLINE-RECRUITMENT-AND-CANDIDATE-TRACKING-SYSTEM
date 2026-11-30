# Job Application Processing System

A web-based recruitment and candidate tracking platform that manages the hiring workflow from application submission through screening, interviews, feedback, offers and reporting.

Built for the **ASPM** course project by **Team CodeCrafters**.

**Team:** Mishkaat Yousuf, Ayesha Ansari, Unzila Javed, M. Hassan Khan

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [User Roles](#user-roles)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [Project Structure](#project-structure)
- [Candidate Workflow](#candidate-workflow)
- [Out of Scope (Phase 1)](#out-of-scope-phase-1)
- [Methodology](#methodology)

---

## Overview

The system digitizes and streamlines job application handling. Candidates apply online and upload their CVs, HR staff review and shortlist applications, interviews are scheduled and feedback is recorded, and the final outcome (offer or rejection) is communicated, with every candidate's progress visible in a single dashboard.

**Goals**

- Provide a structured online application process with CV upload
- Support automated and manual screening and shortlisting
- Enable HR review, interview scheduling, feedback logging and status tracking
- Generate offer letters and rejection notifications
- Present analytics and summary reports through a simple dashboard

---

## Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | Online Application Submission | Candidates select a job, submit details and upload a CV (PDF/DOCX) |
| 2 | Automated Resume Screening | Basic rule-based / keyword-matching filter for initial screening |
| 3 | HR Review & Shortlisting | Recruiters review applications and mark candidates as shortlisted, on hold or rejected |
| 4 | Interview Scheduling | Schedule date, time, mode and interviewer, with conflict highlighting |
| 5 | Interview Feedback | Interviewers record comments and a recommendation |
| 6 | Offer Letter Generation | Generate offer letters from a standard template |
| 7 | Candidate Status Tracking | Status badges and a timestamped history across all stages |
| 8 | Rejection Notifications | Send or record rejections with optional feedback |
| 9 | Analytics Dashboard | Counts by job and status, charts and summary cards, exportable reports |
| 10 | Configurable Workflow | Admin-defined workflow stages and job postings |

---

## User Roles

- **Candidate**: browses open jobs, applies and uploads documents
- **HR / Recruiter**: reviews, screens, shortlists, schedules interviews, sends offers and rejections
- **Interviewer**: submits feedback and recommendations for assigned candidates
- **Admin**: manages job postings, workflow stages, templates, roles and the audit log

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React |
| Backend | Node.js |
| Database | MySQL / PostgreSQL |

---

## Prerequisites

Make sure the following are installed before you begin:

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm (comes bundled with Node.js)
- A running MySQL or PostgreSQL instance
- Git

Check your versions:

```bash
node -v
npm -v
```

---

## Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd <project-folder>
```

**2. Install dependencies in the main folder**

All npm packages must be installed from the **main (root) project folder**:

```bash
npm install
```

> ⚠️ Run `npm install` in the main folder, not inside a sub-folder. This installs the `node_modules` the project needs.

**3. Set up the database**

Create an empty database in MySQL or PostgreSQL, for example `job_application_system`, and note the credentials for the next step.

---

## Environment Variables

Create a `.env` file in the main folder and fill in your own values:

```env
# Server
PORT=5000

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=job_application_system

# Auth
JWT_SECRET=your_secret_key
```

> Adjust `DB_PORT` for your database (MySQL is usually `3306`, PostgreSQL usually `5432`). Never commit your `.env` file to version control.

---

## Running the Project

From the main folder, start the application:

```bash
npm start
```

If the frontend and backend run as separate processes in your setup, use:

```bash
# Start the backend (Node.js)
npm run server

# Start the frontend (React)
npm run client
```

Then open your browser at:

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5000

> Script names (`start`, `server`, `client`) and ports depend on your `package.json`. Update this section if yours differ.

---

## Project Structure

```
project-root/
├── client/          # React frontend
├── server/          # Node.js backend (API, models, controllers, routes)
├── package.json     # Dependencies and scripts (install from here)
├── .env             # Environment variables (not committed)
└── README.md
```

> Update folder names to match your actual repository layout.

---

## Candidate Workflow

```
Applied → Screening → Shortlisted → Interview Scheduled → Feedback Received → Offered / Rejected → Closed
```

Every status change is timestamped, so HR and managers can see the full history and measure turnaround time between stages.

---

## Out of Scope (Phase 1)

- AI/ML-based advanced resume ranking
- Integration with external job portals (LinkedIn, Indeed)
- Video interview hosting
- Payroll or employee onboarding
- Native mobile application (the system is web-only)

---

## Methodology

The project follows **Scrum** with 2-week sprints, daily stand-ups, sprint reviews and retrospectives, tracked on a shared Jira / Scrum board. The delivery window is **8 weeks**.

Recommended build order: application submission → document validation → screening → interview scheduling → feedback → decision communication → tracking dashboard → admin controls.

---

## License

This project was created for academic purposes as part of the ASPM course.