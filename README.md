# ✨ Clarity — AI Code Explainer

![Next.js](https://img.shields.io/badge/Next.js_15-black?style=flat&logo=next.js) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Claude](https://img.shields.io/badge/Claude_API-D97706?style=flat) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

Paste any code snippet and get a structured AI explanation in real time — powered by Claude API with streaming responses.

## Features

- 🔍 Line-by-line breakdown, key concepts, and potential issues
- ⚡ Real-time streaming output (word by word)
- 🎯 Depth selector: Beginner / Intermediate / Expert
- 🌐 Supports JS, TS, Python, Rust, Go, Java, C++, and more
- 📋 One-click copy to clipboard
- 🌙 Dark mode by default

## Tech Stack

- **Next.js 15** (App Router) + TypeScript
- **Anthropic Claude API** (claude-sonnet-4-6) with streaming
- **Tailwind CSS** + shadcn/ui
- **pnpm**

## Setup

```bash
git clone https://github.com/mehmetefeozdemir/clarity.git
cd clarity
pnpm install
cp .env.example .env.local
# Add your ANTHROPIC_API_KEY to .env.local
pnpm dev
```

Visit [http://localhost:3000](http://localhost:3000)

## How It Works

1. Paste code into the editor
2. Select language and explanation depth
3. Click **Explain** (or press `⌘↵`)
4. Watch the explanation stream in real time
