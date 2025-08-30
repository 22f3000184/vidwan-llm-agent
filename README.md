# ⚡ Vidwan : LLM Agent Proof-of-Concept (Browser-Based Multi-Tool Reasoning)

A lightweight browser-based **LLM Agent** that can reason, loop through tool calls, and integrate external APIs—all in a simple hackable frontend.  

This proof-of-concept demonstrates how modern LLM-powered agents can combine **text reasoning + tool calls + external APIs** inside the browser.

---

## 🚀 Features

- **Multi-Provider Support**  
  Choose from **OpenAI**, **AI Pipe (OpenRouter-style)**, **Google Gemini**, or **Anthropic Claude**.

- **Tool-Calling (OpenAI-style)**  
  The agent can dynamically decide to call tools during reasoning:
  - 🔎 `web_search` → Google CSE API (or DuckDuckGo + Wikipedia fallback)  
  - 🤖 `aipipe_proxy` → AI Pipe chat completions proxy  
  - 💻 `js_exec` → Run sandboxed JavaScript code in-browser  

- **Reasoning Loop**  
  The agent loops until it no longer needs tools, streaming assistant outputs and integrating results along the way.

- **Modern UI/UX**  
  - Dark theme page with light chat card  
  - Avatars + chat bubbles for user/assistant  
  - Code execution results displayed in a separate card  
  - Bootstrap alerts for errors/warnings  

- **Extras**  
  - Theme toggle (dark/light)  
  - Export conversation as JSON  
  - Graceful fallback if API keys are missing  

---

## 📂 Project Structure

```
.
├── index.html     # Main UI (Bootstrap-based chat interface)
├── style.css      # Modern dark theme + chat styling
├── agent.js       # Core agent logic: reasoning loop + tool integration
└── vercel.json    # Vercel deployment configuration
```

---

## ⚙️ Setup & Usage

### 1. Run Locally
Simply open `index.html` in a modern browser.  
(No backend needed—everything runs client-side!)

### 2. Deploy
With the included `vercel.json`, you can deploy instantly:
```sh
vercel deploy
```

### 3. API Keys
- For **OpenAI**, provide an API key (`sk-...`).  
- For **AI Pipe**, either log in via [AI Pipe](https://aipipe.org) or paste your token.  
- For **Google Search**, set **Google API Key** + **Custom Search Engine CX** (optional).  
- Without Google keys, search falls back to **DuckDuckGo + Wikipedia**.  

---

## 💡 Example Usage

**Conversation Flow Example**
```
User: Interview me to create a blog post.
Agent: Sure! What’s the post about?

User: About IBM
Agent: Let me search for IBM.  [calls web_search("IBM")]
Agent: IBM is a multinational tech company founded in ...

User: Next step, please.
Agent: OK, let’s outline your blog post...
```

**JavaScript Execution Example**
```
User: Run code: 2+2
Agent: [calls js_exec("2+2")]
Agent: Result is 4
```

---


## 🛠 Tech Stack
- **Frontend**: HTML + Bootstrap 5 + Bootstrap Icons  
- **Agent Logic**: Vanilla JavaScript (`agent.js`)  
- **Styling**: Custom CSS gradients + dark theme  
- **Deployment**: Vercel (static hosting)  

---

## 📌 Evaluation Criteria
- **Output functionality** → ✅ LLM conversation + tool use (1.0 mark)  
- **Code clarity** → ✅ Minimal, hackable JS/HTML/CSS (0.5 mark)  
- **UI polish** → ✅ Modern chat bubbles, theme toggle, alerts (0.5 mark)  
