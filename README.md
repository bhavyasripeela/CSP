#  Smart Heal – Integrated Hospital Management and Patient Care System

A web-based hospital management platform designed to simplify hospital operations, improve patient convenience, and support better coordination between patients, doctors, and administrators.

##  Project Overview

Smart Heal is a Community Service Project developed to address challenges observed during our community visit to Gajuwaka Primary Health Centre (PHC), including manual patient registration, paper-based token management, difficulty tracking consultation status, and scattered medical records.

The platform brings essential hospital management activities together through a centralized digital interface.

##  Key Features

###  Patient Dashboard
- Patient registration and login.
- Department selection and consultation token generation.
- Live consultation queue status monitoring.
- Access to digital medical records through MediVault.
- Feedback submission.

###  Doctor Dashboard
- Department-wise patient queue management.
- Consultation status updates.
- Emergency case prioritization.
- Prescription and consultation history management.

###  Administrator Dashboard
- Doctor registration approval.
- Hospital activity monitoring.
- Feedback review.
- Administrative workflow management.

### AI-Powered Healthcare Assistant
- Conversational interface for general hospital-related queries.
- Helps users understand Smart Heal features.
- Generates responses using the Groq API and an AI language model.
- Backend integration through Netlify Functions.

*Note: The chatbot provides general informational assistance and is not intended for medical diagnosis or treatment.*

##  Tech Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| AI Integration | Groq API, GPT-OSS model |
| Backend | Netlify Functions |
| Deployment | Netlify |
| Version Control | Git, GitHub |

##  System Architecture

```text
              Users
                |
                v
       Smart Heal Frontend
        HTML, CSS, JavaScript
                |
       +--------+---------+
       |                  |
       v                  v
 Firebase Services   Netlify Function
       |                  |
       v                  v
 Authentication       Groq API
 Cloud Firestore          |
                          v
                     AI Model
                          |
                          v
                  Chatbot Response
```

##  Application Workflow

1. Users access the Smart Heal web application.
2. They select their role: Patient, Doctor, or Administrator.
3. Users authenticate and access their respective dashboards.
4. Patients generate consultation tokens and monitor queue status.
5. Doctors manage consultations and update patient status.
6. Administrators supervise hospital activities.
7. Users can interact with the AI assistant for general information.

## Live Demo

**Website:** https://fabulous-genie-2336c7.netlify.app/

##  Project Structure

```text
CSP/
│
├── Frontend/
│   ├── index.html
│   ├── hospiiiii.html
│   ├── doctor-fixed.html
│   ├── admin.html
│   ├── smartheal-chatbot.js
│   ├── smart-heal-sync.js
│   └── firebase-config.js
│
├── netlify/
│   └── functions/
│       └── ai-assistant.js
│
├── netlify.toml
├── package.json
├── package-lock.json
└── README.md
```

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/bhavyasripeela/CSP.git
cd CSP
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Firebase

- Create a Firebase project.
- Enable Firebase Authentication.
- Set up Cloud Firestore.
- Configure the Firebase web application settings in the frontend configuration file.

### 4. Configure the Groq API

Create a `.env` file in the project root and add:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep API keys private. Never commit `.env` or secret credentials to GitHub.

### 5. Run locally

Install the Netlify CLI if required:

```bash
npm install -g netlify-cli
```

Start the local development environment:

```bash
netlify dev
```

## Project Objectives

- Digitize essential hospital management activities.
- Reduce dependence on manual registration and paper-based processes.
- Improve visibility into patient consultation queues.
- Organize digital medical records.
- Support coordination between patients, doctors, and administrators.
- Provide convenient access to general hospital information through an AI assistant.

## Sustainable Development Goals

- **SDG 3 – Good Health and Well-being:** Supports improved organization and accessibility of healthcare services.
- **SDG 9 – Industry, Innovation and Infrastructure:** Applies digital technologies and AI to hospital workflows.
- **SDG 10 – Reduced Inequalities:** Aims to make healthcare information more accessible.

## Future Enhancements

- Online appointment scheduling.
- Automated notifications and reminders.
- Multilingual chatbot support.
- Advanced hospital analytics.
- Enhanced security and privacy controls.
- Integration with additional healthcare systems.

## Developed As

**Community Service Project (CSP)**

Developed as a technology-based solution inspired by observations at Gajuwaka Primary Health Centre.

**GitHub:** [bhavyasripeela](https://github.com/bhavyasripeela)

**Live Application:** https://fabulous-genie-2336c7.netlify.app/

---

*Smart Heal – Making Hospital Management Smarter and More Accessible.*
