# AI Chatbot

A minimal AI chatbot built with a vanilla JavaScript frontend and a Node.js Express backend. The chatbot sends messages to the backend, which securely calls OpenRouter and returns the AI response.

## What I Built

- Frontend chat interface with message input and chat history
- Node.js + Express backend
- `/chat` POST endpoint
- OpenRouter AI integration
- Full conversation history sent with every request
- Deployed frontend on Netlify
- Deployed backend on Render

## API and Model

**API:** OpenRouter

**Model:** `openai/gpt-4o-mini`

The backend sends the full `messages` array to OpenRouter so the AI receives the previous conversation and can maintain context between messages.

## Why the API Call Is Made From the Backend

The API key must not be placed in frontend JavaScript because anyone can inspect the browser's DevTools, page source, or network requests and steal the key.

The frontend therefore sends the conversation to my Express `/chat` endpoint, and only the backend reads `process.env.OPENROUTER_API_KEY` and communicates with OpenRouter. The key is never sent to the browser.

## Fallback Provider

**Fallback provider:** Google Gemini API.

If OpenRouter credits run out, I would switch to Google's Gemini API.

Two things would need to change:

1. The API base URL would change from:

`https://openrouter.ai/api/v1/chat/completions`

to:

`https://generativelanguage.googleapis.com/v1beta/openai/`

2. The model name would change from:

`openai/gpt-4o-mini`

to a Gemini model such as:

`gemini-1.5-flash`

The overall request structure and frontend-to-backend architecture would remain the same.

## Conversation Context

The frontend maintains a `messages` array containing the complete conversation.

For every message:

1. The user's message is added to the array.
2. The complete array is sent to the backend.
3. The AI response is added to the array.
4. The updated array is sent again with the next message.

This allows follow-up questions to use the context of previous messages.

## Architecture

```text
User
  ↓
Frontend (Netlify)
  ↓ POST /chat
Express Backend (Render)
  ↓
OpenRouter API
  ↓
AI Response
  ↓
Frontend