# OneGov – One Portal for All Government Schemes

**Live Demo:** [https://onegov-portal.vercel.app/](https://onegov-portal.vercel.app/)

---

## About

OneGov is a unified platform that helps citizens discover, check eligibility for, and apply to government welfare schemes — all in one place. It eliminates the need to visit multiple government websites by consolidating scheme information and applications into a single, easy-to-use portal.

---

## Features

- **Scheme Browser** – Browse and search hundreds of government schemes across categories
- **Eligibility Checker** – Instantly check which schemes you qualify for based on your profile
- **Application Tracker** – Track the status of all your submitted applications in one place
- **AI Assistant** – Get help navigating schemes and applications via an AI-powered chat
- **User Profile** – Manage your personal details used for eligibility matching
- **Secure Auth** – Sign up and log in securely with JWT-based authentication

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express |
| Database | MongoDB |
| AI | OpenAI API |
| Deployment | Vercel |

---

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB connection string
- OpenAI API key

### Installation

```bash
# Clone the repository
git clone https://github.com/buildsbyshruti/OneGOV.git
cd OneGOV

# Install frontend dependencies
npm install

# Install server dependencies
cd server && npm install && cd ..

# Copy environment variables
cp .env.example .env
# Fill in your values in .env

# Run frontend + backend together
npm run dev:all
```

### Environment Variables

See [.env.example](.env.example) for all required variables including:
- `MONGODB_URI`
- `JWT_SECRET`
- `OPENAI_API_KEY`

---

## Deployment

The app is deployed on Vercel. See [vercel.json](vercel.json) for configuration.

Live at: [https://onegov-portal.vercel.app/](https://onegov-portal.vercel.app/)
