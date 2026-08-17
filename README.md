# EPIC Command Hub & Admin Suite

Official administrative dashboard and presentation control center for **EPIC Technical Club** at **MBM University, Jodhpur**.

---

## Features

- 🔒 **Password-Protected Authentication Gate**: Fullscreen glassmorphic login screen reading credentials from `.env`.
- ⚡ **Live Presentation CSS Killswitch**: Real-time stylesheet control across the public portal without page reload.
- 💬 **Quick Messages Inbox**: View, search, reply, and manage visitor inquiries with real-time Firebase syncing.
- 📋 **Candidate Registrations Manager**: Filter student registrations by branch, search by candidate name, and export data with **1-click CSV Export**.
- 📡 **Real-time SSE Engine**: Native Server-Sent Events stream connected directly to Firebase Realtime Database.

---

## Quick Start

### 1. Configure Environment

Copy the `.env.example` file to `.env`:

```bash
cp .env.example .env
```

Set your administrator credentials and Firebase Realtime Database URL:

```ini
FIREBASE_DATABASE_URL="https://epic-3b86d-default-rtdb.asia-southeast1.firebasedatabase.app/"
ADMIN_USERNAME="epicadmin"
ADMIN_PASSWORD="YourSecurePasswordHere"
```

### 2. Sync Credentials

Run the sync script to generate the client authentication config:

```bash
npm run sync:admin
```

### 3. Launch the Admin Dashboard

```bash
# Using npx
npx serve .

# Or using Python
python -m http.server 3000
```

Then open `http://localhost:3000` in your browser.

---

## Tech Stack

- **HTML5 & CSS3** (Custom design tokens, glassmorphism, responsive grid)
- **Vanilla JavaScript** (Zero bundle bloat, native `EventSource` SSE streaming)
- **Firebase Realtime Database** (`asia-southeast1`)
- **Font Awesome 6.5 & Google Fonts** (Space Grotesk, DM Mono, Inter)

---

## Security

- `.env` and `assets/js/admin-auth-config.js` are in `.gitignore` to prevent leaking authentication secrets.
- For production hosting, deploy behind HTTPS and restrict Firebase API Key referrers in Google Cloud Console.

---

© 2026 EPIC Technical Club — MBM University.
