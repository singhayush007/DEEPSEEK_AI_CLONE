# 🤖 DeepSeek Clone — AI Chat Application

<div align="center">

![GitHub stars](https://img.shields.io/github/stars/singhayush007/deepseek-clone?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/singhayush007/deepseek-clone?style=flat-square)
![GitHub issues](https://img.shields.io/github/issues/singhayush007/deepseek-clone?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Made with Next.js](https://img.shields.io/badge/Stack-Next.js_15_+_MongoDB-000000?style=flat-square&logo=next.js&logoColor=white)

**A production-ready full-stack AI chat application built with Next.js 15, MongoDB, Clerk Auth, and Groq API (Llama 3.3 70B).**

[🐛 Report Bug](https://github.com/singhayush007/deepseek-clone/issues) · [✨ Request Feature](https://github.com/singhayush007/deepseek-clone/issues)

</div>

---

## 📸 Screenshot

<div align="center">
  <img src="public/deepseek.png" alt="DeepSeek Clone Screenshot" width="100%" style="border-radius: 12px; border: 1px solid #e5e7eb;" />
</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Folder Structure](#️-folder-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Running the App](#️-running-the-app)
- [Deployment](#️-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧠 About

**DeepSeek Clone** is a full-stack AI-powered chat application inspired by DeepSeek. Users can sign in, create multiple chat sessions, and have intelligent conversations powered by Groq's Llama 3.3 70B model. All chat history is persisted to MongoDB and tied to each user's account via Clerk authentication.

---

## ✨ Features

- 🔐 **Clerk Authentication** — Secure sign-up/sign-in with social login support
- 🤖 **AI Chat** — Powered by Groq (Llama 3.3 70B) for fast, intelligent responses
- 💬 **Multiple Chat Sessions** — Create, manage, and switch between multiple conversations
- 🗂️ **Persistent Chat History** — All messages stored in MongoDB per user
- 📝 **Markdown Rendering** — AI responses rendered with full markdown and code highlighting
- 🌑 **Dark UI** — Clean, minimal dark-themed interface inspired by DeepSeek
- 📋 **Copy & Feedback** — Copy messages, like/dislike responses
- ⚡ **Turbopack** — Blazing fast Next.js 15 dev server with Turbopack
- ☁️ **Vercel Ready** — Optimized for Vercel deployment

---

## 🛠 Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Next.js 15 (App Router) |
| Language | JavaScript (JSX) |
| Styling | Tailwind CSS v4 |
| Authentication | Clerk |
| Database | MongoDB + Mongoose |
| AI API | Groq (Llama 3.3 70B) |
| HTTP Client | Axios |
| Markdown | React Markdown + Prism.js |
| Notifications | React Hot Toast |
| Webhooks | Svix |
| Deployment | Vercel |

---

## 🗂️ Folder Structure

```
deepseek-clone/
│
├── app/                             # Next.js App Router
│   ├── api/
│   │   ├── chat/
│   │   │   ├── ai/route.js          # Groq AI chat completion endpoint
│   │   │   ├── create/route.js      # Create new chat session
│   │   │   ├── delete/route.js      # Delete chat session
│   │   │   └── rename/route.js      # Rename chat session
│   │   └── webhooks/
│   │       └── clerk/route.js       # Clerk webhook — auto user sync to MongoDB
│   ├── layout.js                    # Root layout with ClerkProvider
│   ├── page.jsx                     # Main chat page
│   ├── globals.css                  # Global styles
│   └── prism.css                    # Code syntax highlighting styles
│
├── components/
│   ├── ChatLabel.jsx                # Sidebar chat session item
│   ├── Message.jsx                  # Individual message bubble with markdown
│   ├── PromptBox.jsx                # Chat input box component
│   └── Sidebar.jsx                  # Left sidebar with chat history
│
├── context/
│   └── AppContext.jsx               # Global state (chats, sidebar, user)
│
├── config/
│   └── db.js                        # MongoDB connection (cached)
│
├── models/
│   ├── Chat.js                      # Chat schema (userId, messages[])
│   └── User.js                      # User schema (clerkId, name, email)
│
├── middleware.ts                    # Clerk auth middleware (protects all routes)
├── .env                             # Environment variables
├── next.config.mjs                  # Next.js config
├── jsconfig.json                    # Path aliases (@/)
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm
- A [MongoDB Atlas](https://mongodb.com/atlas) cluster
- A [Clerk](https://clerk.com) account
- A [Groq](https://console.groq.com) account (free tier available)

### 1. Clone the repository

```bash
git clone https://github.com/singhayush007/deepseek-clone.git
cd deepseek-clone
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory and fill in your keys (see [Environment Variables](#-environment-variables) below).

### 4. Setup Clerk Webhook

Go to **Clerk Dashboard → Developers → Webhooks → Add Endpoint** and set the URL to:

```
https://your-domain.com/api/webhooks/clerk
```

> For local development, use [ngrok](https://ngrok.com): `ngrok http 3000`

Subscribe to the **`user.created`** event and copy the **Signing Secret**.

### 5. Whitelist your IP on MongoDB Atlas

Go to **MongoDB Atlas → Network Access → Add IP Address** and add `0.0.0.0/0` for open access during development.

### 6. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

---

## 🔐 Environment Variables

Create a `.env` file in the project root:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxx
CLERK_SECRET_KEY=sk_test_xxxxxxxxxxxx

# Clerk Webhook
SIGNING_SECRET=whsec_xxxxxxxxxxxx

# MongoDB
MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/?appName=Cluster0

# Groq API (Free — get key at console.groq.com)
DEEPSEEK_API_KEY=gsk_xxxxxxxxxxxx
```

---

## ▶️ Running the App

```bash
# Development (with Turbopack)
npm run dev          # Starts on http://localhost:3000

# Production build
npm run build

# Start production server
npm start

# Lint
npm run lint
```

---

## ☁️ Deployment

This project is optimized for **Vercel** deployment.

1. Push your code to GitHub
2. Import the repository on [vercel.com](https://vercel.com)
3. Add all environment variables in Vercel project settings
4. Update the Clerk webhook endpoint to your deployed Vercel URL
5. Vercel auto-deploys on every push to `main`

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
