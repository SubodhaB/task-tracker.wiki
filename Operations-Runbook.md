# 🛠️ Task Tracker – Operations Runbook

## 📌 Overview

This runbook provides step-by-step instructions for setting up, maintaining, debugging, and recovering the **Task Tracker** web application deployed via **GitHub Pages**.

- **Project Type**: Frontend-only (Static Web App)
- **Tech Stack**: HTML, CSS, JavaScript (Vanilla)
- **Storage**: Browser LocalStorage
- **Deployment**: GitHub Pages
- **CI/CD**: GitHub Actions

---

## ⚙️ 1. Application Setup

| Step | Task                              | Command / Action                                    |
|------|-----------------------------------|-----------------------------------------------------|
| 1    | Clone the repository              | `git clone https://github.com/your-username/repo-name.git` |
| 2    | Navigate to project directory     | `cd repo-name`                                      |
| 3    | Make changes and commit           | `git add . && git commit -m "your message"`         |
| 4    | Push to main branch               | `git push origin main`                              |

---

## 🚀 2. Deployment Instructions

Deployment is automatically handled via **GitHub Actions**.

### 🔄 CI/CD Flow:
- Every push to the `main` branch triggers the GitHub Actions workflow.
- The workflow builds and publishes to **GitHub Pages**.

✅ **No manual deployment required**.

To check:
- Go to **Actions** tab → verify green check ✅
- Visit deployed site: `https://subodhab.github.io/task-tracker/`

---

## 🧪 3. Testing & Quality Check

### Manual Testing Checklist:
- [x] Add new tasks  
- [x] Delete tasks  
- [x] Filter tasks  
- [x] Backup/Download PDF  
- [x] Task persistence via `localStorage`  

> Note: No automated test suite is included.

---

## 🧯 4. Debugging Steps

| Issue                            | Solution                                                                 |
|----------------------------------|--------------------------------------------------------------------------|
| Tasks not saving                 | Check browser console → verify `localStorage` is not blocked             |
| PDF not downloading              | Check if `jsPDF` logic is working in `script.js`                         |
| Page not updating after push     | Force refresh with `Ctrl + Shift + R`                                    |
| GitHub Actions failed            | Go to **Actions** tab → Click the failed job → Check log for details     |
| Styling not applied              | Ensure `style.css` is properly linked in `index.html`                    |

---

## 🔄 5. Backup & Recovery

Since data is stored in **localStorage**, it is **browser-specific**.

### To backup tasks manually:
- Use the **Download as PDF** feature

### To recover:
- Restore saved PDF or manually re-enter tasks

⚠️ No server/database → No cross-device sync or cloud recovery.

---

## 📦 6. Project Structure

/repo-root ├── index.html # Main app UI ├── style.css # Custom styling ├── script.js # Core app logic ├── .github/ │ └── workflows/ │ └── ci-cd.yml # GitHub Actions workflow



---

## 👨‍🔧 7. Maintenance Tips

- Use only the `main` branch to commit production-ready code
- Keep `script.js` organized (functions grouped and commented)
- Periodically test features on different browsers (Chrome, Firefox)
- Review GitHub Actions logs after each push

---


