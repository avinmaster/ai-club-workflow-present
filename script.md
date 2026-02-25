# Git Workshop — Speaker Script

**Duration:** ~2 hours

> *[brackets]* = instructions for you. Everything else you read out loud.

---

## SLIDE 1 — Title

Hey everyone, welcome. Today we're going to learn Git and GitHub — the tools that every developer in the world uses to manage their code. And this isn't going to be just me talking at you. You'll be pushing real code to real repositories, and if things break — good, that's how you learn.

---

## SLIDE 2 — Meet the Team

So, my name is Oybek Odilov, I'm a software engineer. I've been using Git for over five years — at work, on personal projects, in teams. I've had repos break in ways that shouldn't even be possible, and I've fixed them. So trust me when I say, whatever happens today, we'll figure it out.

Now, you are the cadets. You're the ones doing the work today. And we also have a support crew walking around — they're your ground control. If Git doesn't install, if your terminal is doing something weird, if you're stuck on anything — raise your hand. Don't sit there for ten minutes hoping it fixes itself. They'll come help you.

---

## SLIDE 3 — The Horror Story

Alright, before we get into the tools, let me show you why we need them in the first place.

> *[Pause — you're about to tell a story]*

---

## SLIDE 4 — Chapter 1: The Beginning

You start a project. You've got one file — clean code, everything works.

> *[Glance at the terminal on screen]*

At this point everything makes sense. Nothing complicated yet.

---

## SLIDE 5 — Chapter 2: The Quick Fix

Then your professor asks for a change. Or your teammate wants to try something different. And you're thinking — what if I break what's already working?

So you do the obvious thing. You copy the file. "v2, just a backup."

We've all done this. And that's where the trouble starts.

---

## SLIDE 6 — Chapter 3: The Nightmare

Three weeks later. Deadline is tomorrow.

> *[Let the slide sit — they can see the wall of files]*

You've got a dozen copies. You don't know which one works. The one that was working last Tuesday — you already deleted it because you thought it was old.

That's the problem. No way to go back. No undo. And that's exactly what Git solves.

---

## SLIDE 7 — The Solution: Git

Git was created in 2005 by Linus Torvalds — same guy who made Linux. He needed something to manage a project with thousands of contributors, and nothing that existed was good enough. So he built his own tool.

Today, over a hundred million developers use it. Google, Microsoft, Meta, Amazon — all of them. If you're going into any kind of software role, you're expected to know this. It's not a nice-to-have, it's a requirement.

---

## SLIDE 8 — Time Machine

Think of Git as a time machine for your project.

> *[Point left]*

Without it — you end up with folders everywhere, you don't know which one is current, you lose things.

> *[Point right]*

With Git — one folder. Every change you make is tracked. Every version has a unique ID. You can go back to any point — yesterday, last week, three months ago. And you never lose anything.

---

## SLIDE 9 — Collaboration

The other big thing — Git is built for teamwork. You can see on the slide, multiple people working on the same project at the same time. Each person works on their own machine, makes their changes, and Git combines everything together.

No more sending files over WhatsApp. No more "which version do you have." That whole problem goes away.

---

## SLIDE 10 — GitHub Platform

So where does all of this live online? GitHub.

It's not just storage — it's where developers review each other's code, track bugs, discuss changes. You can see on the slide what's happening on GitHub right now globally — people pushing code, opening pull requests, merging changes. Billions of contributions every year.

After today, you'll have your name on there too.

---

## SLIDE 11 — Workflow

> *[Orange slide]*

So, let's start with something more practical. So how Git actually works? We will go with basic example.

> *[Point along the diagram as you go]*

Imagine you're packing boxes to move house. First you need a house to pack — that's initializing or cloning a repo. Then your working directory — that's your messy room, all your stuff lying around. You pick things up and put them in a box — that's staging. You seal the box and write a label on it — that's a commit. And the truck takes it to the warehouse — that's pushing it to GitHub.

Let's go through each step.

---

## SLIDE 12 — Starting a Repo

Before any of that, you need a Git repository. There are two ways to get one.

The most common way — and what we'll use today — is to create a repo on GitHub's website, and then clone it to your computer. You click "New Repository" on GitHub, give it a name, and then use `git clone` to download it.

The other way is `git init`. If you already have a folder with code on your machine, you run `git init` inside it and it becomes a Git repo. You'd then connect it to GitHub later.

For today we're going with option one — create on GitHub, clone it down.

---

## SLIDE 13 — git clone

> *[ACTION: Switch to terminal. Big font.]*

So once a repo exists on GitHub, you need to get it on your machine. That's `git clone`. You give it a URL, it downloads everything.

> *[Run: `git clone https://github.com/avinmaster/ai-club-workflow.git` then `cd ai-club-workflow`]*

Done. The whole project is on my machine now.

> *[Switch back to slide]*

---

## SLIDE 14 — git add

Now I'll make a change — create a new file.

> *[Open folder in editor and create a new file]*

If I run `git status`, Git sees the file but it's not tracked yet.

> *[Run: `git status` — show untracked]*

Now I stage it using `git add`.

> *[Run: `git add .` then `git status` — show it's green]*

The dot means "everything." You can also add files by name if you want to be specific.

> *[Switch back to slide]*

As I mentioned earlier, it's your stuff in your room. You decide what goes in the box. sometimes I box everything, sometimes i just want to only box part of it.

---

## SLIDE 15 — git commit

> *[Switch to terminal]*

Now I save it.

> *[Run: `git commit -m "Add test file"`]*

That's a commit. It's in my local history now. Notice the message — short, clear, says what I did. This matters. Six months from now the message is the only thing telling you what happened at that point. Don't write "stuff." Don't write "quick fix".

> *[Switch back to slide]*

---

## SLIDE 16 — git push

> *[Switch to terminal]*

Last step — push it to GitHub.

> *[Run: `git push origin main`]*

Before this, everything was only on my laptop. Now it's online, backed up, and my team can see it.

> *[Open github.com in browser and show the new file]*

See? It's there. Live. Anyone with access can see it.

> *[Switch back to slide]*

That's the full cycle. You just saw it happen live.

---

## SLIDE 17 — .gitignore

One more thing before we start playing. Some files should never end up on GitHub. Passwords, API keys, environment files, big generated folders — those stay local. You put them in a file called `.gitignore` and Git will skip them.

Take this seriously. There are bots that scan public repos for leaked credentials. We'll practice this in a short time.

---

## SLIDE 18 — Git vs GitHub

Quick clarification since people mix these up.

Git is the tool — it runs on your machine, tracks changes locally. You don't even need internet for it. GitHub is the platform — a website where you host your repos, collaborate, review code. Git is the engine, GitHub is everything around it.

---

## SLIDE 19 — Game 1: Attendance List

Alright. You've seen all the commands, you've seen me do it live. Now it's your turn.

We're taking attendance — but not on paper. You're going to add your name to a real GitHub repository using everything we just covered. Fork, clone, commit, push — the whole workflow.

Scan the QR code on screen or open the link. That's the repo you'll be working with.

---

## SLIDE 20 — How to Play

But first — what's a fork? Let me show you quickly.

> *[ACTION: Open the game1_attendance_list repo in browser. Click the "Fork" button. Walk them through it — "you click here, it creates a copy under your account."]*

That's it. A fork is just your own copy of someone else's repo. You can do whatever you want in it without affecting the original.

Now, you're in teams.

> *[Go through the cards on screen]*

Team leader forks the repo — like I just showed you. Then in your fork, go to Settings, Collaborators, and add your teammates so they can push to it.

Everyone clones the fork to their machine. Then go into the `attendance/` folder, create a text file with your team name, and write all your team members' names inside it.

Then the three commands — add, commit, push. The exact commands are on the bottom of the slide.

> *[Do it yourself on editor]*

If you're stuck — hand up, support crew will come.

Go.

> *[Walk around. Help where needed. 10–15 minutes.]*

---

## SLIDE 21 — Phase 2: Fastest Fingers

> *[When most teams are done with Phase 1]*

Phase 2. Now everyone on your team opens the same file — `hard_subjects.txt`. Replace the text with the hardest subject you've taken.

Then all of you try to push at the same time. First one wins. Everyone else gets an error.

That error is called a merge conflict. Don't worry — we're covering that next.

Go.

> *[Let the chaos happen.]*

---

## SLIDE 22 — Merge Conflicts

> *[Calm the room]*

Okay, who got an error?

> *[Hands up]*

That's a merge conflict. It happens when two people change the same line in the same file. Git doesn't know which one to keep, so it asks you to choose.

> *[Point at the terminal on screen]*

When you open the file you'll see markers like this — angle brackets, equals signs. Your version is on top, theirs is on the bottom. To fix it — delete all the markers, keep whichever version you want, save, commit, push again. Steps are on the slide.

Go fix it. Hand up if you need help.

---

## SLIDE 23 — Pull Requests

Last part of Game 1. Team leaders — you need to create a Pull Request.

A Pull Request is how you propose your changes to someone else's repository. You're saying "here's what I did, review it and merge it in." That's how it works in every real software project — nobody pushes directly, you always go through a PR.

The steps are on screen. Go to your fork, click Contribute, Open Pull Request, give it a title, submit.

> *[ACTION: Open GitHub browser, go to PRs of `XMUM-AI-Club/game1_attendance_list`]*

Let me see what's coming in.

> *[Review PRs live. Call out bad commit messages, reject them playfully. Merge good ones.]*

---

## SLIDE 24 — Live Attendance Dashboard

> *[Leave up while merging]*

Names are showing up. If yours is there, you made it — you just went through the full Git workflow on a real repository.

> *[Let it fill up.]*

---

## SLIDE 25 — Game 2: The Broken Time Machine

Different challenge now. There's a project that used to work, but someone pushed a bad commit a few months ago and now it crashes. You need to find the bad commit and undo it.

New repo — scan the QR code.

---

## SLIDE 26 — The Crisis

> *[Let the red error on screen sit for a second]*

This is what you get when you run it. Division by zero. Something is broken in the engine file.

> *[ACTION: Optionally run `python main.py` in terminal to demo the crash]*

Your job — find out who did this, which commit it was, and fix it.

---

## SLIDE 27 — The Mission

Four things to do.

First — investigate. `git log` shows you the full commit history. `git blame engine.py` shows who wrote each line and in which commit. Between those two, you'll find the commit that broke things.

Second — revert. `git revert` with the commit hash. This creates a new commit that undoes the bad one — it doesn't erase history, it just reverses the change.

Third — secure. There's a `.env` file in the repo that shouldn't be there. You need to remove it from tracking with `git rm --cached .env`, then create a `.gitignore` and add `.env` to it. The `.gitignore` alone isn't enough — it only prevents future tracking. The file is already in Git's history, so you have to remove it too.

Fourth — sign it. Create a folder called `teams/`, put a text file with your team name in it, and write your members' names inside. This is how I'll know which team fixed it.

When all four steps are done — push and send me a Pull Request.

Go.

> *[Walk around. Give hints if needed. 15–20 minutes.]*

---

## SLIDE 28 — Victory

> *[Show when teams finish, or demo it yourself]*

When the fix is right, you run it and get "Warp Speed set to 4050." If you see that — you've done it. You used Git to track down a bug, undo it safely, and secure the repo.

---

## SLIDE 29 — Game 2 Live Dashboard

> *[Leave up while merging PRs]*

As your PRs get merged, your team shows up on the board.

> *[ACTION: Open GitHub, review and merge PRs for `XMUM-AI-Club/game2_time_machine`]*

---

## SLIDE 30 — Open Source

One more thing before we wrap up. GitHub isn't just for your own projects. There are over 400 million public repositories — most tools you use daily are open source on there. VS Code, Python libraries, AI frameworks — all of it.

You can star repos to bookmark them, fork them to experiment, look through their issues to see what needs fixing. And if you're applying for internships or jobs — your GitHub profile matters. Push your projects there, write READMEs, contribute to things. Recruiters look at this.

> *[ACTION: Optionally open github.com and show a popular repo]*

---

## SLIDE 31 — Q&A

That's it. You know how to work with Git, collaborate through GitHub, and fix things when they break.

Questions? Anything about what we covered, or anything else.

> *[Take questions. No rush.]*

Thanks for coming. Keep pushing code.
