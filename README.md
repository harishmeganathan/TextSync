<div align="center">

<h1>
  <img src="./favicon.svg" alt="TextSync" width="32" height="32" align="center" />
  TextSync
</h1>

**Instant cross-device text and code sync.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-TextSync-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://harishmeganathan.github.io/TextSync/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%2B_Realtime-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Highlight.js](https://img.shields.io/badge/Highlight.js-28_Languages-f59e0b?style=for-the-badge&logo=javascript&logoColor=white)](https://highlightjs.org/)
[![Zero Build](https://img.shields.io/badge/Zero_Build-Single_HTML-6366f1?style=for-the-badge&logo=html5&logoColor=white)](#)

</div>

---

## ✨ Features

- **⚡ Instant Cross-Device Sync** — Real-time updates powered by Supabase Broadcast. Sync on your laptop and see it immediately on your phone.
- **🔓 Public & Private Rooms** — Use the default **Public Room** (1-hour auto-expiry) for quick transfers, or create a password-protected **Private Room** with per-snippet deletion.
- **🎨 Smart Syntax Highlighting** — Auto-detects code using Highlight.js (`atom-one-dark`) with a custom syntax-gating check (`looksLikeCode`) so plain English paragraphs never get falsely highlighted.
- **⌨️ Custom A–Z Language Picker** — Override auto-detection anytime with 27+ languages or `Plain Text`. Supports **Arrow Up/Down**, **Escape**, **Enter**, and **type-to-jump** (press `p` to cycle *Plain Text → Perl → PHP → Python*, or type `py` to jump straight to *Python*).
- **📐 Adaptive Code & Text Layout** — Code blocks preserve exact indentation with thin dark horizontal & vertical scrollbars; plain text wraps cleanly at word boundaries.
- **📋 Clean One-Click Copy** — Copies the raw text or code directly to your clipboard with zero markdown wrapper artifacts.
- **🚀 Keyboard-First Workflow** — Press `Ctrl + Enter` (or `Cmd + Enter` on macOS) to sync immediately.

---

## 🔐 Security Architecture

| Layer | Implementation |
| :--- | :--- |
| **Database Access** | Row Level Security (RLS) enabled; all reads/writes routed through `SECURITY DEFINER` PostgreSQL RPCs. |
| **Password Storage** | Room passwords are salted and hashed server-side using PostgreSQL `pgcrypto` (bcrypt). |
| **Session Auth** | Private room operations (`get_room_texts`, `add_room_text`, `delete_room_text`) require a server-issued `room_token`. |
| **Realtime Isolation** | Private rooms broadcast on token-scoped channels (`sync:<room_token>`). |
| **XSS Protection** | Plain text is rendered via `textContent`; highlighted output is strictly parsed through Highlight.js. |

---

## 💻 Supported Languages

`Bash` · `C` · `C++` · `C#` · `CSS` · `Diff` · `Go` · `GraphQL` · `HTML` · `INI / TOML` · `Java` · `JavaScript` · `JSON` · `Kotlin` · `Lua` · `Markdown` · `Perl` · `PHP` · `Python` · `R` · `Ruby` · `Rust` · `SCSS` · `SQL` · `Swift` · `TypeScript` · `YAML` · `Plain Text`

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML5, JavaScript (ES6+), [Tailwind CSS](https://tailwindcss.com/) (CDN), [Highlight.js](https://highlightjs.org/) (`11.9.0`)
- **Backend:** [Supabase](https://supabase.com/) (PostgreSQL, `pgcrypto`, RPCs, Realtime Broadcast)
- **Hosting:** [GitHub Pages](https://pages.github.com/)

---

## 🚀 Usage

1. **Open [TextSync](https://harishmeganathan.github.io/TextSync/)** on any two devices.
2. **Public Mode (Default):** Paste text or code, optionally pick a language from the dropdown, and click **Sync Now** (or press `Ctrl + Enter`).
3. **Private Mode:**
   - Click **Create Room** on Device 1 to set a room name and password (min. 4 characters).
   - Click **Enter Room** on Device 2 with the same credentials to sync privately.
   - Click **Leave Room** anytime to return to the public stream.

---

## 📦 Self-Hosting

No build step or package manager required.

1. Clone the repository:
   ```bash
   git clone [https://github.com/harishmeganathan/TextSync.git](https://github.com/harishmeganathan/TextSync.git)
   cd TextSync
   ```
2. Set up your Supabase project with the `rooms` and `texts` tables, `pgcrypto` extension, and RPC functions (`create_room`, `enter_room`, `get_room_texts`, `add_room_text`, `delete_room_text`).
3. Update `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `index.html`.
4. Open `index.html` directly in your browser or push to GitHub Pages.
