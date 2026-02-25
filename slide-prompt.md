# The Hook (intro)

We need intro. Start with "Welcome to AI club's Github Workshop!". Explain a bit about what we will talk today and then introduce speaker and people who will help with tech aspects and look after participants (short, precisize and cheerful).

"The Horror Story." Show slide of final_v2_REAL_final.py. It's imaginary file which shows that it's hard to versionate without git. Show 3 slides where I'm copying the old version, changing python file, and in the slide 4, we will have multiple copies to demo the mess.

Then introduce and explain why we need Git. Show some infographics:

Slide 1 - logo, and short info what it's (git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency).

 Slide 2 - A visual timeline of commits versus the folder mess. Explain that Git acts like a 'Time Machine', allowing you to save checkpoints (commits) and return to them anytime, keeping the folder clean.
 
 Slide 3 - A collaboration diagram showing how multiple people contribute to a central repository (GitHub), highlighting teamwork and backup benefits.

*Tech helpers can help installation for git / github tools if participants haven’t installed (but we’ll have instruction to install sent before the event day)*

# Crash Course

Concepts -> Commands. Introduce the "Git Lifecycle". Use an analogy (like packing a box for moving).

- Prepare simple repo.
- Scenario for each slide: show quickly slide, then move to editor, use it, move to the next.

Slide 1 - The Workflow Diagram: Working Directory -> Staging Area -> Local Repo -> Remote Repo.

Slide 2 - 'git clone': Downloading the project. Show a folder appearing on the desktop.

Slide 3 - 'git add': "Staging" your changes. Analogy: Putting items into a box before sealing it.

Slide 4 - 'git commit': Saving fully. Analogy: Sealing the box and labeling it. Emphasize commit messages!

Slide 5 - 'git push': Sending to the cloud. Analogy: The moving truck takes the box to the warehouse (GitHub).

Slide 6 - '.gitignore': Briefly mention the "Do Not Pack" list (like trash or sensitive secrets).

Slide 7- explain briefly what is Github.

*Distribute physical Cheat Sheets here.*

# Game 1: Attendance List

*Team making (groups of 4-5)*

"The Roll Call." Explain and Demo Game mechanics. Focus: PRs, Code Review, and Merging.

We will have two slides:
- Explanation of the game
- Names list slide (make it based on game-1-names-list.html)

**Participants start working on it**

*If they didn't finish in time (30 mins), then we move on*

# Game 2: The Broken Time Machine

"The Broken Time Machine." Explain and Demo Game mechanics. Focus: Debugging, Blame, Log, Revert.

Goal: Show them the "Crash" to incite a desire to fix it.
Setup: Speaker has Terminal open, font size 200%.

Slide 1 - "The Crisis": Visual of a broken machine or red alert status.
*Speaker Script Reference*: "Okay, fun's over. We have a crisis. An intern committed code 3 months ago that broke our time machine, and they left a security key exposed." Run `python main.py` -> Show `ZeroDivisionError`.

Slide 2 - "The Mission": Instructions on using git blame and revert.
*Speaker Script Reference*: "Your job is to use git blame to find the bad commit, git revert to travel back in time, and restore the engine."

Slide 3 - "Winning State": Screenshot of the successful run output: `Warp Speed set to: 4050`.
*Speaker Script Reference*: "When you succeed, you won't see an error. You will see this..."

Slide 4 - "Interactive Dashboard": A live view list of pull requests. When a PR is merged (someone fixes the time machine), the slide should trigger a confetti animation and display the author's name in constant large text.

*Optional:* Maybe give competition style

# Open Source Sim

*No slides, we will browse github.com*

Quickfire: Star a repo, Fork a stranger's repo, README best practices.

Show also big Repos, like github itself, golang, or python to explain, that it's not just code storing place, but important social network.

**Mention briefly:** The difference between Git (the tool) and GitHub (the network).

# Closing

Q&A and upcoming events.
