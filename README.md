<div align="center">
  <h1>🧠 Steve — FocusMate</h1>
  <h3>Intelligent Study Companion</h3>
  <br/>
  <p>
    <a href="https://github.com/sudarshandev-llm/steve-focusmate/issues">
      <img src="https://img.shields.io/badge/🐛-Report%20Bug-d73a4a?style=for-the-badge"/>
    </a>
    <a href="#installation">
      <img src="https://img.shields.io/badge/📦-Installation-28a745?style=for-the-badge"/>
    </a>
  </p>
  <p>
    <img src="https://img.shields.io/github/last-commit/sudarshandev-llm/steve-focusmate?style=flat-square&color=6C63FF"/>
    <img src="https://img.shields.io/github/repo-size/sudarshandev-llm/steve-focusmate?style=flat-square&color=6C63FF"/>
    <img src="https://img.shields.io/github/languages/top/sudarshandev-llm/steve-focusmate?style=flat-square&color=6C63FF"/>
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"/>
    <img src="https://img.shields.io/badge/Express-4.21-000000?style=flat-square&logo=express"/>
  </p>
</div>

---

## 📋 Overview

**Steve** is an all-in-one productivity and study companion app by **Alumni AI**. It combines a Pomodoro focus timer, note-taking system, calendar, goal tracker, reminders, and calculator into a single, elegant single-page application.

**Perfect for:** Students, remote workers, and anyone looking to boost productivity.

### 🎯 Features

| Feature | Description |
|---------|-------------|
| ⏱️ **Focus Timer** | Pomodoro support (25/45/60/90 min + custom), circular progress ring |
| 📝 **Notes System** | Categories (Study, Ideas, Todo, Personal, Class), search, color coding, CRUD |
| 📅 **Calendar** | Event management with daily view, multiple event types |
| 🎯 **Goals Tracker** | Set goals with progress bars and milestones |
| ⏰ **Quick Reminders** | Date/time picker with notifications |
| 🧮 **Calculator** | Full-featured calculator interface |
| 👤 **Profile** | Student info and activity statistics |
| 🔐 **Authentication** | Local login/signup system |
| 🎮 **Minecraft-style UI** | Unique notification system & animations |
| 🫧 **Bubble particles** | Animated background effects |

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+

### Installation

```bash
# Clone the repository
git clone https://github.com/sudarshandev-llm/steve-focusmate.git
cd steve-focusmate

# Server setup
cd steve
npm install
npm start
```

Open `http://localhost:3000` in your browser.

### Deploy on Render

This project includes `render.yaml` for one-click deployment.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────┐
│         Express Server               │
│   server.js (static file serve)     │
└──────────┬───────────────────────────┘
           │ serves
┌──────────▼───────────────────────────┐
│     steve/index.html (SPA)           │
│                                      │
│  ┌──────┐ ┌──────┐ ┌──────┐        │
│  │About │ │Timer │ │Notes │  ...     │
│  └──────┘ └──────┘ └──────┘        │
│                                      │
│  Section Navigation: 9 screens       │
│  ┌────┐ ┌─────┐ ┌──────┐ ┌──────┐  │
│  │Home│ │Timer│ │Notes │ │Cal.  │  │
│  └────┘ └─────┘ └──────┘ └──────┘  │
│  ┌────┐ ┌─────┐ ┌──────┐ ┌──────┐  │
│  │Calc│ │Goals│ │Remind│ │Profile│  │
│  └────┘ └─────┘ └──────┘ └──────┘  │
│                                      │
│  Data: localStorage persistence     │
└──────────────────────────────────────┘
```

---

## 🖼️ Screenshots

| Home/Dashboard | Focus Timer |
|----------------|-------------|
| *Coming soon* | *Coming soon* |

| Notes | Calendar |
|-------|----------|
| *Coming soon* | *Coming soon* |

---

## 🔧 Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5/CSS3** | Structure & styling |
| **Vanilla JS** | Application logic |
| **Express.js** | Static file server |
| **localStorage** | Data persistence |
| **Canvas API** | Bubble particle effects |

---

## 🗺️ Roadmap

- [ ] **Backend database** — Replace localStorage with MongoDB/PostgreSQL
- [ ] **Real auth** — JWT-based authentication
- [ ] **Sync across devices** — Cloud sync
- [ ] **PWA support** — Install as app on mobile
- [ ] **Study groups** — Collaborate with peers
- [ ] **Analytics** — Focus time trends and reports

---

## 📄 License

Distributed under the **MIT License**.

---

<div align="center">
  <sub>Built with ❤️ by <strong>Alumni AI</strong></sub>
  <br/>
  <sub>📧 sudarshan.deve@gmail.com</sub>
</div>
