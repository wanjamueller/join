<div align="center">

<img src="public/assets/icons/logo.svg" alt="Join logo" width="90" />

# Join

**A clean, collaborative Kanban board for small teams.**
Plan tasks, assign people, and move work from "To do" to "Done" with a simple drag.

[**Live demo →**](https://join.wanjamueller.com) &nbsp;·&nbsp; use **Guest Log in** to look around

![Angular](https://img.shields.io/badge/Angular-22-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-Styling-CC6699?style=flat-square&logo=sass&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-2A3647?style=flat-square)

</div>

<p align="center">
  <img src="docs/screenshots/board.jpg" alt="Join Kanban board with four columns of task cards" width="900" />
</p>

---

## ✨ What Join does

Join is a task manager inspired by the Kanban method. Your team gets one shared board, so everyone sees what's in progress, what's blocked, and what's next.

- **📊 Summary dashboard:** task counts per column, a priority breakdown, and the next deadline at a glance.
- **🗂️ Kanban board:** four columns (To do, In progress, Await feedback, Done) with **drag and drop** between them.
- **➕ Add tasks anywhere:** create tasks from the dedicated page or straight into a specific board column.
- **✅ Rich task details:** title, description, due date, priority (Urgent, Medium, Low), category, subtasks, and assigned contacts.
- **🔍 Search:** filter the board instantly to find any task.
- **👥 Contacts:** add, edit, and delete team members, each with an avatar and their own color.
- **🔐 Login and registration:** personal accounts powered by Supabase Auth, plus a **guest login** to try it instantly.
- **📱 Fully responsive:** built mobile first, with layouts tuned for phone, tablet, and desktop.

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/summary.jpg" alt="Summary dashboard" /><p align="center"><b>Summary</b>: key metrics at a glance</p></td>
    <td width="50%"><img src="docs/screenshots/task-details.jpg" alt="Task details dialog" /><p align="center"><b>Task details</b>: subtasks, assignees, priority</p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/add-task.jpg" alt="Add task form" /><p align="center"><b>Add Task</b>: validated form with priorities</p></td>
    <td width="50%"><img src="docs/screenshots/contacts.jpg" alt="Contacts page" /><p align="center"><b>Contacts</b>: team members with details</p></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/mobile-board.jpg" alt="Join board on a phone" width="260" />
  <br />
  <b>Mobile</b>: swipeable columns and a bottom navigation bar
</p>

---

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| **Frontend** | Angular 22 (standalone components, new control flow), TypeScript, SCSS |
| **Backend & data** | Supabase (PostgreSQL + Auth) |
| **UI & interaction** | Angular CDK (drag and drop), Flatpickr (date picker), ngx-gravatar, ngx-spinner |
| **Tooling** | Angular CLI, Prettier, Vitest |

---

## 🚀 Getting started

**Prerequisites:** Node.js (LTS), npm, and a free [Supabase](https://supabase.com) project.

```bash
# 1. Clone the repo
git clone https://github.com/wanjamueller/join.git
cd join

# 2. Install dependencies
npm install

# 3. Add your Supabase credentials
cp src/environment/environment.example.ts src/environment/environment.development.ts
# then fill in supabaseUrl and supabaseAnonKey

# 4. Start the dev server
npm start
```

The app opens at **http://localhost:4200** and reloads automatically when you change a file.

| Command | What it does |
| --- | --- |
| `npm start` | Runs the dev server |
| `npm run build` | Creates a production build in `dist/` |
| `npm run watch` | Rebuilds on every change (development config) |
| `npm test` | Runs the unit tests with Vitest |

---

## 📁 Project structure

```
src/app/
├── features/
│   ├── auth/          # Login and registration
│   └── main/
│       ├── dashboard/ # Summary page
│       ├── board/     # Kanban board, columns, task details and editing
│       ├── add-task/  # Task creation form
│       ├── contacts/  # Contact list, details and dialogs
│       └── info/      # Help, legal notice, privacy policy
├── layout/            # Header, sidebar, footer
├── shared/            # Reusable UI: buttons, fields, task card, dialogs, avatars
├── services/          # Supabase, tasks, contacts, dialogs, feedback, responsive logic
├── directives/        # Tooltip, fit-text, Flatpickr integration
├── interfaces/        # TypeScript models
└── utils/             # Validators and helpers
```

---

## 🤝 The team

Join was built as a team project at the **[Developer Akademie](https://developerakademie.com)**, working in sprints with feature branches and pull requests.

- **Anastasia Roberz** · [@AnastasiaRoberz](https://github.com/AnastasiaRoberz)
- **Anika Mayer**
- **Hermann Ejrich**
- **Wanja Mueller** · [@wanjamueller](https://github.com/wanjamueller)

---

<div align="center">

Feel free to reach out at any time for further questions and/or information.

**[Try Join live](https://join.wanjamueller.com)** · Made with ☕ in Berlin

</div>
