# 🚀 Git + README Complete Workflow (Beginner to Pro)

## 📌 Step-by-Step Commands

```bash
# 1. Go to your project folder
cd your-project-folder

# 2. Initialize Git (first time only)
git init

# 3. Create README file
touch README.md

# 4. Open and write content
notepad README.md
# OR (recommended)
code README.md

# 👉 Write content and SAVE the file

# 5. Add all files (including README)
git add .

# 6. Commit your project
git commit -m "Initial commit with README"

# 7. Connect to GitHub repository
git remote add origin https://github.com/your-username/repo-name.git

# 8. Set main branch
git branch -M main

# 9. Push to GitHub
git push -u origin main
```

---

## 🔁 Daily Usage (After First Push)

```bash
git add .
git commit -m "Updated project"
git push
```

---

## 📘 Update Only README

```bash
git add README.md
git commit -m "Updated README"
git push
```

---

## 🧠 Golden Rule

```text
Create → Write → Save → Add → Commit → Push
```

---

## ⚠️ Common Mistakes

* Forgot to save file
* Forgot `git add` after editing
* Wrong repository URL
* File name not `README.md`

---

## 🔥 Pro Tip

Use **Visual Studio Code** for better editing and preview:

* Open file → Press `Ctrl + Shift + V` for README preview

---

## 🎯 Quick Revision

```bash
git init
touch README.md
code README.md
git add .
git commit -m "Initial commit"
git remote add origin <repo-url>
git branch -M main
git push -u origin main
```
