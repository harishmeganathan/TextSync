<div align="center">

<img src="./header.svg" alt="TextSync" height="44" />

**Instant cross-device text and code sync**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-TextSync-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://harishmeganathan.github.io/TextSync/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20Realtime-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Highlight.js](https://img.shields.io/badge/Highlight.js-27%20Languages-f59e0b?style=for-the-badge&logo=javascript&logoColor=white)](https://highlightjs.org)
![Zero Build](https://img.shields.io/badge/Zero%20Build-Single%20HTML-6366f1?style=for-the-badge&logo=html5&logoColor=white)

</div>

---

## ✨ Features

- **Public Room:** Open by default for quick, non-sensitive transfers. Synced texts expire automatically after 1 hour.
- **Private Rooms:** Create or enter password-protected rooms to sync snippets privately across devices, with delete support for individual items.
- **Realtime Sync:** Updates broadcast immediately to all connected devices in the same room via Supabase Realtime.
- **Syntax Highlighting:** Defaults to wrapped plain text, with an optional keyboard-navigable language picker (27 languages) powered by Highlight.js.
- **Keyboard & Copy Controls:** Press `Ctrl+Enter` (`Cmd+Enter` on macOS) to sync, `Esc` to close modals/menus, and one-click **Copy** for clean text without formatting markers.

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

- **Frontend:** Single-file `index.html`, Tailwind CSS (CDN), Highlight.js (CDN)
- **Backend:** Supabase PostgreSQL, RPC functions, `pgcrypto`, Realtime Broadcast
- **Hosting:** GitHub Pages

---

## 🚀 Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/harishmeganathan/TextSync.git
   cd TextSync
   ```

2. Open `index.html` directly in your browser—no build step or dependencies required.

*(To connect your own backend, replace `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `index.html` with your Supabase project credentials.)*
