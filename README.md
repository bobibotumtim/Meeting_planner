# 📅 To-Do List & Meeting Planner

A task manager and meeting scheduler built with plain HTML, CSS, and vanilla JavaScript. No framework, no installation, no server required.

---

## ✨ Features

- ➕ **Add tasks** with a title and due date
- ✅ **Mark as Done** — task gets a strikethrough and is logged in the Calendar
- 🗑️ **Delete tasks** — with a confirmation prompt before deleting
- 📅 **Create meetings** from any task — set title, date, time (AM/PM), and attendees
- 🗓️ **Calendar view** — shows all completed tasks and scheduled meetings
- ⌨️ **Keyboard shortcut** — press `Enter` in the Task Title field to add quickly
- 📱 **Responsive** — works on both desktop and mobile

---

## 🚀 Getting Started

**Just open `index.html` in your browser — no server needed.**

```
Double-click index.html → opens in browser immediately
```

> All CSS and JavaScript are embedded directly inside `index.html`, so there are no path issues when opening as a local file.

---

## 📁 Project Structure

```
todo-meeting-planner/
├── index.html    ← Entire app (HTML + CSS + JS in one file)
└── README.md     ← This file
```

---

## 🛠️ How to Use

### Adding a Task
1. Enter a **task title** in the "Task Title" field
2. Pick a **due date**
3. Click **Add Task** or press `Enter`

### Completing a Task
- Click **Done** → the task gets a strikethrough and a ✅ entry appears in the Calendar

### Creating a Meeting
- Click **Create Meeting** → a modal opens pre-filled with the task's details
- Set the **time** (hour / minute / AM or PM) and optional **attendees**
- Click **Save Meeting** → a 📌 entry appears in the Calendar

### Deleting a Task
- Click the red **✕** button on any task → confirm to delete

---

## 🧩 Customization

| What to change | Where |
|---|---|
| Colors / fonts | `<style>` block inside `index.html` |
| Default tasks on load | `tasks` array at the top of the `<script>` block |
| Minute picker step (default 5 min) | `m += 5` in the minute select loop |
| Persist data on page reload | Add `localStorage` calls inside `renderTasks()` |

---

## 📦 Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling & responsive layout |
| Vanilla JavaScript (ES6+) | Logic & event handling |

---

## 📄 License

MIT — free to use and modify.
