# 🎮 Git Workshop — Cheat Sheet

> **Keep this open the entire workshop. This is your survival guide.** 🛡️

---

## 🖥️ Terminal Basics

Before you use Git, you need to know how to navigate the terminal.

| Command | What it does |
|---------|-------------|
| `pwd` | 📍 Shows which folder you're in right now |
| `ls` | 📂 Lists all files in the current folder |
| `cd folder_name` | 📁 Enter a folder |
| `cd ..` | ↩️ Go back one folder |
| `Ctrl + C` | 🛑 Stops any running command (panic button!) |

---

## ⚡ The Git Commands You'll Use Today

### 📥 `git clone` — Download a project

```bash
git clone https://github.com/USERNAME/REPO_NAME.git
cd REPO_NAME
```

Copies a project from GitHub to your computer.

> ⚠️ **Don't forget to `cd` into the folder after cloning!**

---

### 🔍 `git status` — Check what changed

```bash
git status
```

- 🔴 **Red text** = changed but not staged (Git sees it, but won't save it yet)
- 🟢 **Green text** = staged and ready to be saved

---

### 📦 `git add` — Tell Git which files to save

```bash
git add .
```

The `.` means "add everything." This moves your changes from 🔴 to 🟢.

---

### 💾 `git commit` — Save your changes

```bash
git commit -m "describe what you did"
```

Creates a save point. Write a short message so you remember what changed.

---

### 🚀 `git push` — Upload to GitHub

```bash
git push
```

Sends your saved changes to GitHub so others can see them.

---

### 📡 `git pull` — Download the latest changes

```bash
git pull
```

Gets the newest version from GitHub. Use this when someone else pushed before you.

---

## 🎯 Game 1: The Attendance List

### 🔧 Phase 1 — Setup

**👑 Leader only:**

1. Go to the repo on GitHub and click **Fork** (top-right corner)
2. Go to **Settings** → **Collaborators** → **Add People**
3. Add your teammates' GitHub usernames

**👥 Everyone:**

```bash
git clone https://github.com/LEADER_USERNAME/gitworkshop_attendance_list.git
cd gitworkshop_attendance_list
```

---

### ✍️ Phase 2 — Add Your Name

1. Open the `attendance/` folder
2. Create a new file called `your-name.txt`
3. Write `Present` inside and save

```bash
git add .
git commit -m "Add attendance for your-name"
git push
```

🎉 Check the GitHub repo — your name should appear!

---

### 🏁 Phase 3 — Fastest Fingers (Merge Conflict!)

1. Open `hard_subjects.txt`
2. Change the text to the hardest subject you've ever taken
3. Race to push!

```bash
git add .
git commit -m "Add hardest subject"
git push
```

**💥 Got an error?** That's a **merge conflict**. Don't panic! Here's how to fix it:

```bash
git pull
```

Your file will now look something like this:

```
<<<<<<< HEAD
Calculus            ← 👈 your version
=======
Physics             ← 👈 their version
>>>>>>> main
```

**🔧 To fix it:**

1. ✏️ Open the file and **pick the answer you want to keep**
2. 🗑️ Delete everything else — the `<<<<<<<`, `=======`, `>>>>>>>` lines too
3. 💾 Save the file, then:

```bash
git add .
git commit -m "Fix merge conflict"
git push
```

✅ Done!

---

### 📬 Phase 4 — Pull Request (PR)

> A Pull Request is like raising your hand and saying:
> *"Hey, I made some changes — can you review and accept them?"*

**👑 Leader only:**

1. Go to your **forked repo** on GitHub
2. Click the **"Contribute"** button
3. Click **"Open Pull Request"**
4. Write a title (e.g. `Team Alpha attendance`)
5. Click **"Create Pull Request"** 🟢

Wait for the speaker to review and merge it! 🎉

---

## 🕰️ Game 2: The Broken Time Machine

### 💻 Step 1 — Clone and see the crash

```bash
git clone https://github.com/FilbertNg/gitworkshop_time_machine.git
cd gitworkshop_time_machine
python main.py
```

💥 You'll see a `ZeroDivisionError`. Something is broken in `engine.py`.

---

### 🕵️ Step 2 — Find out who broke it

```bash
git log --oneline
```

This shows the commit history. Look for a suspicious commit like `"Optimize engine math..."` 🤔

You can also check who wrote each line:

```bash
git blame engine.py
```

---

### ⏪ Step 3 — Fix the bug (Revert)

Copy the **hash** (the short code like `a1b2c3d`) of the bad commit, then:

```bash
git revert PASTE_HASH_HERE --no-edit
```

This undoes that commit without deleting history. Verify it works:

```bash
python main.py
```

✅ You should see: `Warp Speed set to: 4050`

---

### 🔐 Step 4 — Remove the exposed secret

The `.env` file has an API key that shouldn't be on GitHub!

```bash
git rm --cached .env
```

> 💡 This removes it from Git but **keeps the file on your computer**.

---

### 🧹 Step 5 — Remove the heavy folder

The `.venv/` folder is huge and shouldn't be in the repo.

```bash
git rm -r --cached .venv
```

---

### 🚫 Step 6 — Ignore them forever

Open (or create) the `.gitignore` file and add these two lines:

```
.env
.venv/
```

Then save your changes:

```bash
git add .gitignore
git commit -m "Remove secrets and cleanup"
```

---

### ✅ How to know you're done

| | Check | Command | Expected result |
|---|-------|---------|----------------|
| 🟢 | Code works? | `python main.py` | Prints `4050` |
| 🟢 | Repo is clean? | `git status` | `nothing to commit` |
| 🟢 | Files still on disk? | `ls -a` | `.env` and `.venv` still there |
| 🟢 | History is correct? | `git log --oneline` | Revert + cleanup commits on top |

---

## 🆘 Help! I'm Stuck

> 😱 **Stuck in a weird screen full of `~` symbols? (Vim)**
> Type `:q!` then press Enter.

> 🔒 **"Permission Denied" or "Authentication Failed"**
> In VS Code, look at the bottom-left — click the person icon and sign in to GitHub.

> 📁 **"fatal: not a git repository"**
> You're in the wrong folder. Use `cd` to go into your project folder.

> ❌ **"rejected — failed to push"**
> Someone pushed before you. Run `git pull`, fix any conflicts, then `git push` again.

> 💣 **I broke everything beyond repair**
> The nuclear option: close VS Code, delete the folder, and `git clone` again. Fresh start!
