# StyleAI — Your Personal AI Stylist

<p align="center">
  <strong>Discover your style. Build outfits with a little help from AI.</strong><br/>
  A fashion-styling web app that combines personal preferences, wardrobe tools and Gemini-powered assistance.
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=20232A" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" />
  <img alt="Gemini API" src="https://img.shields.io/badge/AI-Gemini-8E75B2" />
  <img alt="Node.js" src="https://img.shields.io/badge/Backend-Express-000000?logo=express&logoColor=white" />
</p>

## About

**StyleAI** is an AI-powered personal styling assistant. It helps users explore outfit ideas based on their preferences and occasions, get styling suggestions for clothing items, and organise their digital wardrobe.

The project is built with React and TypeScript, with an Express backend that connects to Google's Gemini API.

## Features

- **AI Outfit Recommendations** — generate outfit suggestions using styling preferences and occasion details.
- **Photo Stylist** — get styling guidance for an uploaded clothing item.
- **Skin-Tone & Colour Analysis** — explore colour palettes and styling recommendations.
- **Digital Wardrobe** — organise clothing items and revisit saved looks.
- **Saved Looks & Style History** — keep track of outfit ideas and previous recommendations.
- **Visual Outfit Boards** — create visual outfit-board layouts.
- **Fashion Chat Assistant** — ask fashion and styling questions.
- **User Profile & Authentication** — sign-up, login and profile-based app sections.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS 4 |
| Backend | Node.js, Express |
| AI | Google Gemini API via `@google/genai` |
| UI & Motion | Lucide React, Motion |
| Data | JSON-file-backed prototype storage |

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/tandlesanjana/StyleAI.git
cd StyleAI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example environment file:

**Windows (PowerShell)**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Add your own Gemini API key to `.env`:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Never commit your real `.env` file or expose your API key in frontend code.

### 4. Run the app

```bash
npm run dev
```

Open the local URL printed in your terminal.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the frontend and bundle the server |
| `npm start` | Run the built server |
| `npm run lint` | Run the TypeScript compiler check |

## Project Structure

```text
StyleAI/
├── src/
│   ├── components/     # Styling, wardrobe, profile and UI components
│   ├── context/        # Authentication context
│   ├── data/           # Sample data
│   ├── utils/          # Outfit-board and helper utilities
│   ├── App.tsx         # Main application
│   ├── main.tsx        # Frontend entry point
│   └── types.ts        # TypeScript types
├── server/
│   └── authStore.ts    # Prototype account and user-data storage
├── server.ts           # Express API and Gemini integration
├── .env.example        # Environment variable template
├── package.json
└── vite.config.ts
```

## Security & Project Status

This is a learning and portfolio project, not a production-ready service. The included authentication and JSON-file storage are prototype implementations. Before deploying for real users, review authentication, password-reset delivery, session persistence, rate limiting, input validation, data storage and deployment secrets.

## Future Improvements

- Add a production database and managed session storage.
- Add secure email-based password recovery.
- Add automated tests and CI checks.
- Improve accessibility and mobile testing.
- Add screenshots and a live demo.

## Author

**Tandle Sanjana**  
B.Tech — Computer Science and Engineering (Data Science), MLRITM

- GitHub: [@tandlesanjana](https://github.com/tandlesanjana)
- LinkedIn: [Sanjana Tandle](https://www.linkedin.com/in/sanjana-tandle-8a3986294/)

---

<p align="center">Made with curiosity, creativity and a love for styling. ✨</p>
