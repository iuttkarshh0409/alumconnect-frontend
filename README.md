# AlumConnect Frontend

AlumConnect is a premium, modern, and high-performance web application designed to bridge the gap between college students and institute alumni. This repository contains the React-based frontend application, featuring modern UI components, smooth transitions, real-time messaging, and role-based dashboards.

---

## 🚀 Key Features

* **Dual Portal Dashboards**: Customized, user-centric dashboards for **Students**, **Alumni**, and **Administrators**.
* **Real-time Chat**: Fully integrated chat system powered by Socket.io, facilitating direct messaging between mentors and students upon request approval.
* **Onboarding & Verification**: Seamless verification onboarding flow for alumni and students, including administrative access verification codes for scoped control.
* **Mentorship Matching**: Integrated system allowing students to request mock interviews, resume reviews, or general guidance from alumni (limited to 3 concurrent active requests).
* **Community Board**: Forum for sharing posts and comments, complete with user flagging and instant admin moderation.
* **Talent Radar**: An interactive, visual matching radar system mapping matching student profiles for alumni based on department alignment (e.g. MCA, case-insensitive) and graduation years.
* **Modern Aesthetic & Styling**: Fully responsive design leveraging Tailwind CSS, Lucide icons, Framer Motion for animations, and Radix UI components (shadcn/ui setup) with native light/dark mode support.

---

## 🛠️ Technology Stack

* **Core Framework**: React (v18.2.0)
* **Routing**: React Router DOM (v7)
* **Build Tooling & Configuration**: CRACO (Create React App Configuration Override)
* **State Management & Data Fetching**: TanStack React Query (v5) & Axios
* **Real-time Engine**: Socket.io-client (v4)
* **Authentication & Identity**: Clerk React (v5)
* **Styling**: Tailwind CSS (v3) & Radix UI / Shadcn
* **Animations**: Framer Motion (v12)
* **Charts & Analytics**: Recharts (v3)

---

## 📁 Project Structure

```text
alumconnect-frontend/
├── public/                 # Static assets and HTML template
├── src/
│   ├── components/         # Reusable UI & Layout Components
│   │   ├── admin/          # Admin-specific components
│   │   ├── community/      # Forum & post elements
│   │   ├── ui/             # Radix / Shadcn base components
│   │   ├── ChatSheet.js    # Interactive chat panel
│   │   └── InboxSheet.js   # Sidebar listing conversations
│   ├── hooks/              # Custom React Hooks
│   ├── lib/                # Utility configurations (e.g., Axios instance)
│   ├── pages/              # Main Route Pages
│   │   ├── AdminDashboard  # Admin control center
│   │   ├── AlumniDashboard # Alumni workspace
│   │   ├── AlumniDirectory # Multi-filter alumni catalog (with Talent Radar)
│   │   ├── CommunityPage   # Forums and interaction
│   │   ├── LandingPage     # Marketing & entrance page
│   │   └── SetupProfile    # Onboarding screens
│   ├── App.js              # Application routing & core providers
│   ├── index.js            # React entry point
│   └── index.css           # Global stylesheet & Tailwind directives
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root of the `alumconnect-frontend` directory:

```env
# Backend API Base URL
REACT_APP_BACKEND_URL=http://localhost:8000

# Clerk Publishable Key (Authentication Provider)
REACT_APP_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

# Health Check & Visual Editing switches
ENABLE_HEALTH_CHECK=false
ENABLE_VISUAL_EDITS=false
```

---

## 💻 Local Setup & Development

### Prerequisites

* **Node.js** (v18.x or above recommended)
* **Yarn** (v1.22.x or above) or **npm** (v9.x or above)

### 1. Installation

Clone the repository and install all dependencies:

```bash
# Using Yarn
yarn install

# Or using npm
npm install
```

### 2. Run the Development Server

Start the application locally on `http://localhost:3000`:

```bash
# Using Yarn
yarn start

# Or using npm
npm run start
```

### 3. Production Build

To compile and optimize the application for production deployment:

```bash
# Using Yarn
yarn build

# Or using npm
npm run build
```

---

## 🤝 Contribution Guidelines

1. **Format & Lint**: Ensure formatting complies with local ESLint rules before committing.
2. **Branch Naming**: Use `feature/` or `bugfix/` prefixes for new branches.
3. **Commit Messages**: Write clear, imperative-style commit messages (e.g., `feat: integrate Socket.io chat receipt events`).
