# ⚙️ Technical Design Document (TDD)

## 📌 Overview

This document outlines the technical architecture, design choices, and development workflow for the **Task Tracker** project. It is a client-side-only web application built using HTML, CSS, and JavaScript. The application stores data in the browser using localStorage and is deployed via GitHub Pages using a CI/CD pipeline.

---

## 🏗️ Architecture Overview

YMAL Block

- No backend or server.
- No external database or API integration.
- No user login/authentication.
- All data is saved locally in the browser.

Folder Structure Table

📁 root/
├── index.html         → Main application page
├── style.css          → Custom CSS styles
├── script.js          → JavaScript logic (tasks, filters, backup, PDF)
└── .github/
    └── workflows/
        └── ci-cd.yml  → GitHub Actions CI/CD pipeline config


Markdown Table

| Layer             | Technology         |
|------------------|--------------------|
| Frontend         | HTML5, CSS3, JavaScript |
| State Management | localStorage       |
| Deployment       | GitHub Pages       |
| CI/CD            | GitHub Actions     |
| PDF Library      | jsPDF              |



