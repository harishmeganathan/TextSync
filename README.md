<div align="center">

<h1>
  <img src="./favicon.svg" width="32" height="32" align="absmiddle" alt="TextSync" />
  TextSync
</h1>

**Instant cross-device text and code sync — no accounts, no installs, no friction.**

<p>
  <a href="https://harishmeganathan.github.io/TextSync/">
    <img src="https://img.shields.io/badge/Live_Demo-10B981?style=for-the-badge&logo=githubpages&logoColor=020617" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=020617" alt="Supabase" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=020617" alt="JavaScript" />
</p>

</div>

---

## ✨ Features

- 🌐 **Public Room (Default):** Open clipboard for quick, non-sensitive transfers. Texts automatically expire and purge after **1 hour**.
- 🔐 **Password-Protected Private Rooms:** Create a room with a custom name and password, then unlock it on any other device with **Enter Room**.
- ⚡ **Real-Time Sync:** Updates broadcast instantly across all connected devices via Supabase Realtime.
- ⌨️ **Fast Workflow:** Press `Ctrl+Enter` (`Cmd+Enter` on Mac) to sync immediately, one-click copy, and manual deletion in private rooms.
- 📦 **Zero-Build Frontend:** Single-file HTML/JS + Tailwind CSS deployed directly on GitHub Pages.

---

## 🆚 Public vs. Private Rooms

| Feature | 🌐 Public Room | 🔐 Private Room |
| :--- | :---: | :---: |
| **Password Required** | No | Yes (bcrypt hashed) |
| **Auto-Delete** | ⏱️ 1 hour | ♾️ Stays until deleted |
| **Manual Delete** | ❌ | ✅ |
| **Real-Time Sync** | ✅ | ✅ |

---

## 🛡️ Security Architecture

TextSync enforces security at the database layer instead of trusting the browser:

- 🔒 **Strict Row Level Security (RLS):** Direct `SELECT`, `INSERT`, and `DELETE` access on `rooms` and `texts` is completely blocked for `anon` clients.
- 🔑 **Bcrypt Password Hashing:** Room passwords are salted and hashed inside Postgres using `pgcrypto` (`bf`) — plaintext passwords are never stored.
- 🎟️ **Token-Gated RPCs:** All operations run through `SECURITY DEFINER` Postgres functions (`create_room`, `enter_room`, `get_room_texts`, `add_room_text`, `delete_room_text`) requiring a valid `room_token` UUID.
- 🧹 **XSS-Safe Rendering:** Synced text is rendered via `textContent` instead of `innerHTML`, safely displaying raw HTML and code snippets.
- ⏰ **Automatic Cleanup:** Expired public texts are purged both on-demand and via a scheduled `pg_cron` background job.

---

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white" />
</p>

---

## 🚀 Self-Hosting

1. Create a free project on **[Supabase](https://supabase.com)**.
2. Run the database schema (`texts` and `rooms` tables, RLS locks, and the 5 RPC functions) in the Supabase **SQL Editor**.
3. *(Optional)* Enable the **Cron** integration and schedule a `pg_cron` job to purge public texts older than 1 hour.
4. Clone this repository and replace `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `index.html` with your project's URL and Publishable key.
5. Deploy `index.html` to **GitHub Pages**, **Netlify**, or **Vercel**.
