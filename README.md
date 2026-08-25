# Challenge 1.12 — Build and Deploy Your First AI Chatbot

## What This Is

This is the starter repository for Challenge 1.12. The structure is set up. Your job is to fill the gaps.

## What Exists

| File | Status | What it does |
|---|---|---|
| backend/server.js | ✅ Complete | Express server with `/chat` route connected to OpenRouter. |
| frontend/index.html | ✅ Ready | Chat UI. Input, send button, display area all wired. |
| frontend/script.js | ✅ Complete | Sends the full conversation history to the backend and displays AI responses. |
| frontend/style.css | ✅ Ready | Dark chat UI. No changes needed. |
| backend/.env.example | ✅ Ready | Placeholder environment variables for local setup. |

## Completed Implementation

### 1. Your API keys
Copy `.env.example` to `.env` inside the `backend/` folder:
```bash
cp backend/.env.example backend/.env
```
Add your OpenRouter key. Get one at openrouter.ai (free credits included).

### 2. The backend /chat route
Open `backend/server.js`. Find the TODO comment. Implement the AI API call there.

### 3. The frontend fetch call
Open `frontend/script.js`. Find the TODO comment inside `sendMessage()`. Wire it to your backend.

### 4. Conversation context
The `messages` array is already declared. Make sure you send the **full array** to the backend every time — not just the latest message. This is what makes the chatbot remember context.

## Running Locally

```bash
cd backend
npm install
npm start
```

Open `frontend/index.html` in your browser (or use VS Code Live Server).

## The Architecture

```
User → Frontend (index.html) → Your Backend (/chat) → OpenRouter API
                                     ↑
                              API key lives here
                              Never in the frontend
```

## Getting Your API Keys

**OpenRouter (primary):** openrouter.ai → API Keys → Create Key  
**Gemini (fallback, free):** aistudio.google.com → Get API Key

## API and Model

**API:** OpenRouter
**Model:** `openai/gpt-4o-mini`

**Why backend only:** The API request is made from the backend so the OpenRouter API key is never exposed in the frontend JavaScript. If the key were placed in the frontend, anyone could inspect the browser's DevTools or Network tab and steal it.

**Fallback provider:** Google Gemini API. If OpenRouter credits run out, the base URL would be changed to `https://generativelanguage.googleapis.com/v1beta/openai/` and the model name would be changed to a Gemini model such as `gemini-1.5-flash`.


## Deployment

**Backend:** Render (render.com) — New Web Service → Connect repo → Build: `cd backend && npm install` → Start: `cd backend && npm start` → Add env vars in dashboard

**Frontend:** Netlify — Deploy manually → drag the `frontend/` folder

## Live Deployment

**Frontend URL:** https://astonishing-dusk-5076dd.netlify.app
**Backend URL:** https://project-engineering-mfhz.onrender.com

## What to Submit

1. GitHub PR link (branch: `feature/ai-chatbot`)
2. Google Drive video link (Anyone with link can view)
