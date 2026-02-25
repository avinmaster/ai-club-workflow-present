# Summary of Github workshop

Project Brief: "Git is Multiplayer" Workshop – Wednesday, 25 February 2026  
OC: Jason

VOC: Filbert

Main Speaker: Oybek

Venue: ?? ( not yet confirmed )

Core Philosophy:

Stop teaching Git as a file-saving tool (Dropbox). Teach it as a collaboration tool. We focus on teams, conflicts, and history, not just memorizing commands.

Target Audience: AI Club Members (University Students), around 25 people. 

Staffing:

* **1 Speaker:** Must be technical but high-energy (Expert \+ Presenter) \-Oybek.  
* **2 Tech Floaters:** Non-speaking roles. Their *only* job is to roam and fix installation/authentication issues (SSH keys, Tokens) instantly so the speaker doesn't stop.

---

1\. The Agenda (90 Minutes)  
*Includes 10-minute safety buffer.*

| Time | Activity | Description |
| :---- | :---- | :---- |
| **0:00 \- 0:05** | **The Hook** | **"The Horror Story."** Show slide of final\_v2\_REAL\_final.py (it's imaginary file which shows that it's hard to versionate without git). Explain why we need Git.  Tech helpers can help installation for git / github tools if participants haven’t installed (but we’ll have instruction to install sent before the event day) |
| **0:05 \- 0:20** | **Crash Course** | **Concepts \> Commands.** Rapid intro to Clone, Add, Commit, Push, and .gitignore. Distribute physical Cheat Sheets here. |
| **0:20 \- 0:35** | **The Demo** | Speaker demos the mechanics of the two games below on the big screen so students know the goal. With the interface (GUI)  And team making (4-5) before the demo |
| **0:35 \- 0:55** | **Game 1: Attendance List** | **"The Roll Call."** Focus: PRs, Code Review, and Merging. Show also big Repos, like github, golang, or python  |
| **0:55 \- 1:15** | **Game 2: Broken AI Model** | **"The Broken AI Model."** Focus: Debugging, Blame, Log, Revert. Maybe give competition style |
| **1:15 \- 1:25** | **Open Source Sim** | Quickfire: Star a repo, Fork a stranger's repo, README best practices. |
| **1:25 \- 1:30** | **Closing** | Q\&A and upcoming events. |

---

2\. The Activities (Deep Dive)  
Concept 1: The "Attendance List" (Simple & Collaborative)

Each group has their own repo (forked)

* **The Story:** "Leave your mark. Add your name to the official attendance list."  
* **The Tech Setup:**  
  1. A main `attendance` folder.  
  2. Each student creates a **new file** (e.g., `attendance/your_name.txt`) inside that folder.  
  3. *Why a new file?* It prevents complex merge conflicts for beginners while still teaching the PR flow.  
* **The Flow:**  
  1. Fork & Clone.  
  2. Create their file (Claim a square).  
  3. **The "Live" Element:** The Speaker projects the **"Pull Requests"** tab.  
  4. **Review:** Speaker arbitrarily rejects some PRs live (e.g., "Commit message is 'fix', please be more specific").  
  5. **Payoff:** Merge all valid PRs \-\> Refresh page \-\> Everyone’s pixel appears at once.

Concept 2: The "Broken Time Machine" (Debugging)

* **The Story:** "An intern deleted the model weights and broke the inference code 3 months ago. We need to save the project."  
* **The Tech Setup:**  
  1. A Repo with a pre-fabricated commit history (Fake history created by us).  
  2. Hidden "Secrets" (like a fake API key) buried in an old commit.  
* **The Mission:** Scavenger Hunt.  
  1. Use git blame to find *who* broke the line of code.  
  2. Use git log to find the commit hash where the code still worked.  
  3. Use git revert or checkout to restore it.

The Speaker Profile

We need to recruit a speaker who fits this profile:

* **Skill:** Expert in GitHub (Comfortable with CLI).  
* **Vibe:** Not "Lecturer" style. Needs to be "Streamer/YouTuber" style. comfortable handling live errors and jokes.  
* **Role:** Must be able to narrate the "Pull Request" review like a sports commentator ("Oh, look at this commit message, absolutely terrible, rejected\!").

### **Action Items (For Internal Ops)**

1. **Build Repos (Tentative deadline, 20 February):**  
   * Pixel Art Repo (HTML/CSS framework).  
   * Time Machine Repo (Python script with fake commit history).  
2. **Design Cheat Sheet:** Create the PDF for printing.  
   * Also Cheatsheet for the **setup guide – before the event**  
3. Should we **have a part 2 of this event,** like after 1 week of break, then 2 weeks after this event we’ll have a part 2 (around march Week 2\)  
4. **Test Run:** The committee must play the "Pixel Art" game once internally to ensure the tech stack works. (Tentative date: 23/24 February)

Action needed per departments:

1. **Sponsorships**: (Now – 18 January) Find speaker for this github workshop.  
2. EP: (Now – 24 January) Create the materials for the activities, PPT, and cheat sheets.  
3. Secretary: (Now \- 18 January) Create and submit proposals.  
4. Desain: (8 – 22 February) Finalize the PPT desain and cheatsheets desain from EP. Also finalize the promotional material.  
5. PR: Start promoting on 16 February. Make crucial content on 23 February.  
6. GA: Start booking from 25 January (earlier if possible). 

# Games Workflow

## **Game 1: The Attendance List**

Repo: [https://github.com/FilbertNg/gitworkshop\_attendance\_list.git](https://github.com/FilbertNg/gitworkshop_attendance_list.git)

#### **Phase 1: The Setup (5 Minutes)**

*Goal: Collaboration setup.*

1. **The Leader:** Go to my repo `github.com/yourname/workshop-game-1` and click **Fork**. (This creates a copy on the Leader's account).  
2. **The Leader:** Go to `Settings` \-\> `Collaborators` \-\> `Add People`. Add your teammates' GitHub usernames or emails.  
3. **Teammates:** Check your email (or GitHub notifications) to accept the invite.  
4. **Everyone:** Open your terminal/Git Bash.  
   * `git clone https://github.com/[LEADER_USERNAME]/workshop-game-1.git`  
   * `cd workshop-game-1`

#### **Phase 2: The Safe Commits (Branching & Adding) (5-7 Minutes)**

*Goal: Learn `branch`, `add`, `commit`, `push` without breaking things.*

1. **Everyone:** Create a new file in the `attendance` folder named `[your-name].txt`.  
2. **Everyone:** Type "Present" inside that file and save it.  
3. **Everyone:** Check what happened.  
   * `git status` (See the red untracked file).  
4. **Everyone:** Ship it\!  
   * `git add .`  
   * `git commit -m "Add attendance for [your-name]"`  
   * `git push`

*(At this point, check the Leader's GitHub repo online. You will see new branches appear. This is a "Small Win" for them.)*

#### **Phase 3: The Chaos (Merge Conflicts) (8 Minutes)**

*Goal: Force a conflict so they have to solve it.*

1. **Everyone:** Open `hard_subjects.txt`.  
2. **Instruction:** "Change the text to the hardest subject you ever got e.g: “Calculus”."  
3. **Everyone:** Save, Commit, and Push.  
   * `git add .`  
   * `git commit -m "Add calculus to hard subjects"`  
   * `git push`

**The Twist:**

* The **fastest** person will succeed.  
* The **slower** teammates will get a big red **ERROR: rejected**. (This is the "Play" part—who has the fastest fingers?) (Use git pull)

#### **Phase 4: Pull Request (If time permitted)**

* **Leader's Job:** After everyone is done, the Leader can go to GitHub and create a **Pull Request** from their repo to *your* original `workshop-game-1` repo. This signifies "Team Complete."  
* **Why this works:** It separates the "Safe" learning (Branching/Files) from the "Hard" learning (Conflicts), so they don't get discouraged immediately.

## **Game 2: The Broken Time Machine**

Repo: [https://github.com/FilbertNg/gitworkshop\_time\_machine.git](https://github.com/FilbertNg/gitworkshop_time_machine.git)

#### **Phase 1: The Investigation (What is wrong?)**

**1\. Run the code to see the crash.**

* **Result:** `ZeroDivisionError: division by zero`  
* **Observation:** The error comes from `engine.py` line 2\.

**2\. Check the commit history.**

* **Result:** You will see the history. Point out that the commit "Optimize engine math..." is suspicious because the code crashes now, and "optimization" is a common excuse for breaking things.  
  * *Note for Instructor:* The bad commit hash will change every time you create the repo, so tell them to copy the specific hash from their screen (e.g., `a1b2c3d`).

#### **Phase 2: Fixing the Bug (The "Revert")**

**Goal:** Undo the "Optimize engine math" commit without deleting history.

**Step 1: Revert the bad commit.** Find the hash for **"Optimize engine math for faster processing"** and run:

Bash  
git revert \[HASH\] \--no-edit

*(Tip: The `--no-edit` flag prevents the scary Vim/Text Editor from opening, which saves you from explaining how to exit Vim for 5 minutes. It automatically accepts the default message "Revert 'Optimize engine math...'")*

**Step 2: Verify the fix.**

Bash  
python main.py

* **Result:** `Warp Speed set to: 4050`. (It works\! The logic `year * 2` is back).

#### **Phase 3: Fixing the Secret (The Security Breach)**

**Goal:** The `.env` file contains an API key. We need to stop tracking it in Git, but (optionally) keep it on our computer.

**Step 1: Remove from Git tracking.**

Bash  
git rm \--cached .env

*(Explanation: This deletes the file from the GitHub repository context, but keeps the actual file on your hard drive.)*

**Step 2: Create/Update .gitignore.**

add: “.env” at gitignore

**Step 3: Commit the security fix.**

Bash  
git add .gitignore  
git commit \-m "Security: Remove exposed API key"

#### **Phase 4: Fixing the Bloat (The venv)**

**Goal:** The `.venv` folder is heavy and shouldn't be there.

**Step 1: Remove the folder from Git tracking.**

Bash  
git rm \-r \--cached .venv

*(Note: We need `-r` because it is a directory/folder).*

**Step 2: Add to .gitignore.**

add: “.venv/” at gitignore

**Step 3: Commit the cleanup.**

Bash  
git add .gitignore  
git commit \-m "Chore: Remove venv from version control"

#### 

#### **Summary Checklist (The "Winning" State)**

If a student says "I'm done\!", check these 3 things on their computer:

1. **Does the code run?**  
   * Run `python main.py`. It should print `4050`, not crash.  
2. **Is the environment clean?**  
   * Run `git status`. It should say `nothing to commit, working tree clean`.  
   * Run `ls -a`. You should see `.env` and `.venv` still exist in the folder (because we only removed them from Git, not the disk).  
3. **Is the history correct?**  
   * Run `git log --oneline`. You should see the "Revert" commit and the "Security/Chore" commits on top of the old history.

### 

#### **Cheat Sheet for "Stuck" Students**

If they are totally lost, show them this "Magic Combo":

Bash  
\# 1\. Undo the math bug (Replace hash with the real one)  
git revert \[BAD\_HASH\] \--no-edit

\# 2\. Fix the secret and the heavy folder  
git rm \--cached .env  
git rm \-r \--cached .venv

\# 3\. Ignore them forever  
echo ".env" \>\> .gitignore  
echo ".venv/" \>\> .gitignore

\# 4\. Save changes  
git add .gitignore  
git commit \-m "Fix secrets and cleanup"

