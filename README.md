# MyCircle

**A private shared space for households, couples and friends to organise tasks, activities and a shopping list together.**

🔗 **Live app:** [mycircle-ten.vercel.app](https://mycircle-ten.vercel.app) · 📖 **Case study:** [anna-pili-portfolio.vercel.app/projects/mycircle](https://anna-pili-portfolio.vercel.app/projects/mycircle) · ⚙️ **Backend:** [MyCircle-server](https://github.com/Pannacodes/MyCircle-server)

<!-- Add a screenshot or GIF here, e.g.:
![MyCircle dashboard with the shared calendar](docs/screenshot.png)
-->

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat&logo=reactrouter&logoColor=white)

---

## About

Shared plans, chores and errands often end up scattered across chats, notes and different apps. MyCircle brings them into one private place, visible only to the people in a group.

This repository is the **React frontend**. It talks to a REST API built with Express and MongoDB ([MyCircle-server](https://github.com/Pannacodes/MyCircle-server)).

## Features

- **Accounts:** sign up, log in and stay logged in (JWT, verified on every page load)
- **Private groups:** create a group and invite people by email
- **Owners and members:** owners manage the group's details, members and modules; anyone can leave
- **Modular groups:** each group switches on only the modules it needs, and the sidebar shows just those
  - ✅ **Tasks:** assignee, due date and completed state
  - 📅 **Activities:** category, date and location; members join or leave with one click
  - 🛒 **Shopping:** a shared list with items to check off
- **Dashboard:** one calendar (FullCalendar) of what's coming up across all your groups
- **Search, filters and empty states** on the lists
- **Light and dark mode**

## Tech stack

| | |
|---|---|
| **Framework** | React 19 + Vite |
| **Routing** | React Router |
| **Styling** | Tailwind CSS 4, Lucide icons |
| **HTTP** | Axios (an interceptor adds the JWT to every request) |
| **Calendar** | FullCalendar |
| **State** | Auth context + local `useState` per page |

## Project structure

```
src/
├── components/   # Layouts, Navbar, Button, Loading, ErrorMessage, EmptyState, OnlyPrivate route guard
├── context/      # auth.context.jsx: login state and token verification
├── pages/
│   ├── auth/         # Login, Signup
│   ├── groups/       # Groups, CreateGroup, GroupDetails, GroupSettings
│   ├── tasks/        # Tasks, CreateTask, EditTask
│   ├── activities/   # Activities, CreateActivity, EditActivity
│   ├── shopping/     # Shopping
│   └── Home, Profile, NotFound
└── services/     # Axios instance pointing at the API
```

## Getting started

**Prerequisites:** Node.js 20+ and a running instance of [MyCircle-server](https://github.com/Pannacodes/MyCircle-server).

```bash
git clone https://github.com/Pannacodes/MyCircle-client.git
cd MyCircle-client
npm install
```

Create a `.env` file in the project root:

```env
VITE_SERVER_URL=http://localhost:5005
```

Then start the dev server:

```bash
npm run dev
```

The app runs at [http://localhost:5173](http://localhost:5173).

| Script | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## What I'd improve next

- Move group data into a shared context, in place of the custom `mycircle:group-updated` event that keeps the sidebar in sync
- Filter by group on the server, not in the browser
- Store the token in an httpOnly cookie, not localStorage
- Add automated tests

## Author

**Anna Pili** · Full-stack web developer, Barcelona
[Portfolio](https://anna-pili-portfolio.vercel.app) · [GitHub](https://github.com/Pannacodes)
