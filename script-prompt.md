# Script & Prompt Guide for Git Workshop

**Speaker:** Oybek Odilov (Flight Commander)  
**Tone:** Energetic, "Streamer/YouTuber" style, confident, storytelling.  
**Audience:** University Students (AI Club).

---

## 🚀 Intro & The Hook

**[SLIDE 1: Title & Welcome]**

"Welcome, cadets! I’m Oybek, your Flight Commander for today."

"Today isn't just about code. It’s about **Time Travel**. We are going to learn how to stop losing our work, stop naming files `final_v2_REAL_final.py`, and start controlling the timeline of our projects."

**[SLIDE 2: Meet the Team]**

"I've been coding for over 5 years. I've seen merge conflicts that would make a grown developer cry. But I survived, and I'm here to teach you how."

"Look around. You are the Cadets. And roaming among you is our **Support Crew** (Ground Control). If your terminal explodes or your SSH keys don't work, raise your hand. They will fix you up so we don't leave anyone behind."

---

## 😱 The Horror Story

**[SLIDE 4: The Horror Story Title]**

"Now, before we give you the superpowers, I need to remind you why we are here. I’m going to tell you a horror story."

**[SLIDE 5: Chapter 1 - Innocent]**

"It starts innocently. You have **one** file. `project.py`. Life is good. The birds are singing."

**[SLIDE 6: Chapter 2 - Quick Fix]**

"But then... the boss wants a change. You’re scared to break it. so you make a copy. `project_v2.py`. 'Just a backup,' you say."

**[SLIDE 7: Chapter 3 - The Nightmare]**

"Fast forward 3 weeks. Deadline is tomorrow."

*(Pause for dramatic effect)*

"Which one is the real code? `project_final.py`? `project_USE_THIS.py`? `project_copy(1).py`?"

"You deleted the working code 3 days ago. You are lost. Game over."

---

## 🛠 The Solution

**[SLIDE 8: The Solution (Git)]**

"Enter: **Git**."

"It’s not just a save button. It is the industry standard. Google, Microsoft, NASA—they all use this. If you want a job, you need this."

**[SLIDE 9: Time Machine]**

"Git is your **Time Machine**. Instead of 50 folders, you have ONE folder. Git tracks every single change. You can jump back to yesterday, last week, or 2025. Instantly."

**[SLIDE 10: Collaboration]**

"And it's for **Teams**. Alice works on the Frontend. Bob works on the Backend. Git merges their work together like magic. No more emailing zip files."

---

## 🏎 Crash Course (The Git Lifecycle)

**[SLIDE 11: Workflow Diagram]**

"How does it work? Imagine you are moving house."

1.  **Working Directory:** Your messy room.
2.  **Staging (git add):** You put items into a box.
3.  **Local Repo (git commit):** You seal the box and label it.
4.  **Remote Repo (git push):** The truck takes it to the warehouse (GitHub).

---

### **[ACTION: Open Terminal]**

*Switch to your Terminal. Make sure font size is huge.*

**[SLIDE 12: git clone]**

"Command Number 1: **Clone**."

"We need to get the project from the cloud."

```bash
git clone https://github.com/ai-club/workshop-demo.git
cd workshop-demo
```

**[SLIDE 13: git add]**

"Now we make a change. I'll create a file."

*(Type in terminal)*
```bash
echo "Hello World" > hello.txt
```

"Now, we put it in the box."

```bash
git add .
```

**[SLIDE 14: git commit]**

"Seal the box! Label it!"

```bash
git commit -m "Added hello file"
```

**[SLIDE 15: git push]**

"Send the truck!"

```bash
git push
```

*(Show the success message)*

**[SLIDE 16: .gitignore]**

"One bonus rule: **The 'Do Not Pack' List**. We don't pack trash. We don't pack secrets. We use `.gitignore` to tell Git what to ignore."

---

## 🆚 Git vs GitHub

**[SLIDE 17: Comparison]**

"Quick distinction before we play."

*   **Git** is the tool on your laptop. (Like Excel)
*   **GitHub** is the website where we store code. (Like Google Drive)

---

## 🎮 Game 1: Attendance List

**[SLIDE 18: Game Title]**

"Enough talk. **Mission 1**."

"We are going to take attendance. But not on paper. You will **Commit** your attendance to my repository."

**[SLIDE 19: Instructions]**

"Here is the plan. You work in teams."

1.  **Leader Forks** the repo.
2.  **Add Teammates** as collaborators.
3.  **Clone** it.
4.  **Create** `attendance/YOUR_NAME.txt`.
5.  **Push** it.

**(Wait for students to start working)**

### **[ACTION: Real GitHub]**

*Open the `gitworkshop_attendance_list` repository on GitHub in the browser.*
*Go to the **Pull Requests** tab.*

"I see requests coming in! Let's review them."

*(Click on a PR. If the commit message is "fixed", mockingly reject it.)*
"Commit message says 'stuff'. REJECTED! Be specific!"

*(Merge the good ones).*

**[SLIDE 20: Live Dashboard]**

*Switch back to Slides. The names should start popping up automatically.*

"Look at that! You are officially in the system."

---

## 🕰 Game 2: The Broken Time Machine

**[SLIDE 21: Game 2 Title]**

"Good job. But now... we have a problem."

**[SLIDE 22: Crisis Alert]**

"The Time Machine is broken. An intern pushed bad code 3 months ago. It crashes."

### **[ACTION: Terminal]**

*Run the broken code in your terminal to prove it.*

```bash
python main.py
# Output: ZeroDivisionError: division by zero
```

"See? We are stuck in 2026 forever unless we fix this."

**[SLIDE 23: The Mission]**

"Your Mission:"

1.  **Investigate**: Use `git log` and `git blame` to find the culprit.
2.  **Revert**: Use `git revert [hash]` to undo that specific bad commit.
3.  **Secure**: Hide the `.env` file!

**[SLIDE 25: Live Dashboard]**

*Switch to this slide. Explain that as they merge their fixes, their names will appear with confetti.*

"Go! Save the timeline!"

---

## 🌍 Open Source Sim

**[SLIDE 26: Open Source]**

"You've learned the basics. But GitHub is bigger than just us."

### **[ACTION: Browser - github.com]**

*Open `github.com`.*

*   **Search for a cool repo (e.g., `torvalds/linux` or a popular AI tool).**
*   **Show the 'Star' button.** "Give them a star. It's like a 'Like'."
*   **Show 'Fork'.** "Copy it to your account so you can mess with it."
*   **Show 'Issues'.** "This is where people discuss bugs."

"This is how you build your portfolio. Don't just finish homework. contribute to the world."

---

## 👋 Closing

**[SLIDE 27: Q&A]**

"You survived. You are now Time Travelers."

"Questions?"


### Total: 90 Minutes.
