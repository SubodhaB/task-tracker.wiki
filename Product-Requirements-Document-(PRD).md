# 📌 Product Requirements Document (PRD)

## 🧩 Overview

The **Task Tracker** is a micro SaaS application that helps users manage and analyze their daily tasks. It is a front-end-only app with no user authentication or server-side logic. Data is stored in the browser using **localStorage**, making it lightweight and simple to use.

---

## 🎯 Goals

- Allow users to add, view, and delete tasks
- Enable basic filtering (All / Pending / Completed)
- Allow users to set task priority and due date
- Provide a local backup and restore feature
- Generate downloadable PDF reports of tasks
- Deploy the app using GitHub Pages with CI/CD pipeline

---

## 👥 Target Audience

- Students and professionals who want a minimal task tracker
- Users who prefer privacy (no account required)
- Beginners looking to manage tasks offline

---

## 🧰 Core Features

| Feature                      | Description                                                    |
|-----------------------------|----------------------------------------------------------------|
| Add Task                    | Input task with title, due date, and priority level            |
| Delete Task                 | Remove task from the list                                      |
| Toggle Completion           | Mark tasks as done or pending                                  |
| Task Filters                | Filter by All, Pending, Completed                              |
| Backup & Restore            | Export and import task data as JSON                            |
| Notifications (Pro Feature) | Visual toggle (simulated feature, no backend or actual push)   |
| PDF Export                  | Download a list of tasks as a PDF report                       |

---

## 🚫 Excluded from Scope (MVP)

- No user authentication or login/logout
- No database connection
- No dark mode or theme toggle
- No multi-user or shared task features

---

## 🛠️ Success Criteria

- All features working without errors in modern browsers
- PDF generation and local backup functional
- CI/CD workflow runs successfully on every push to `main`
- App loads correctly via GitHub Pages

---

## ✅ Status

| Requirement                      | Status     |
|----------------------------------|------------|
| Task Management Features         | ✅ Complete |
| PDF Export                       | ✅ Complete |
| Backup & Restore                 | ✅ Complete |
| Notifications (Visual Only)     | ✅ Complete |
| CI/CD Setup                      | ✅ Complete |
| Deployment to GitHub Pages       | ✅ Complete |
| Authentication                  | ❌ Not Required |
| Dark Mode                        | ❌ Planned for future |
