---
title: "Simonides: The Complete Guide"
type: reference
scope: [all]
tags: [simonides, guide]
aliases: [build guide]
status: active
created: [today's date]
updated: [today's date]
related: []
---

_Your copy of the guide your Simonides was built from. Add a line to the right recipe whenever you add a part to your system. The latest public version: https://claude.ai/artifact/V17eykRieJ1eWN8TQVRn2T_


# Build your own Simonides

_From nothing to a working second brain that Claude actually uses, start to finish._

- **Who it is for.** Anyone who wants Claude to know them and work better for them. No code needed: you talk to Claude, and Claude does the technical parts.
- **Where you start.** The starter kit, a ready-made, empty Simonides on GitHub.
- **How it works.** The recipes set it up one part at a time. Every step has the exact words to send, ready to copy.
- **What you finish with.** Follow the recipes in order and you finish with the full system: a private brain that learns about you every day, jobs that look after it while you sleep, and one page each morning that tells you what was done and what needs you.
- **Where it comes from.** Everything here comes from the author's own system, which runs every day.
- **Mine and yours.** Where it says "mine", that is the author's own setup; yours will grow its own way.

## Start here: what you end up with

**The dish.** One private folder of plain-text notes that holds everything about you and your work.

- **What it holds.** Who you are, who you know, what you are doing, what happened, how you do things.
- **Claude uses it.** Claude reads it before it answers and writes to it when you say "remember this".
- **Works anywhere.** It lives on GitHub, so it works from any machine or from the cloud.
- **Tidies itself.** It tidies itself every morning.
- **One page a day.** It gives you one page a day that says what ran overnight and what needs a decision from you.

**What it feels like once it is running.**
- You say "remember this" and paste anything. It is filed, tagged and linked for you. You never organise.
- You ask "what do I know about X" in any chat and get the answer from your own notes.
- You say "write this in my voice" and it sounds like you, because your real writing is in there.
- Jobs run in the cloud while you sleep: your app data pulled in, your notes tidied, your page rebuilt.
- You open one page each morning. Everything that needs you is on it, with a recommendation, and you can answer it right there.

**The order.** Get the kit, then do the core (recipes 1 to 5) first: that gives you a working brain. The rest (recipes 6 to 10: connectors and skills, scheduled jobs, the daily page, artifacts, keeping it true) can be added one piece at a time, whenever you are ready.

**How to use this guide.**
- Every box marked "Say to Claude" is the exact message to send. Press Copy, paste it into Claude, send it.
- Anything in [square brackets] is yours to fill in before you send, like [your-github-username].
- Get the starter kit first (below), then do the recipes in order. Each one starts with what it needs from the ones before.
- From recipe 4 on, start each recipe in a fresh chat or thread inside your Simonides project (recipe 3 creates it). A thread is simply a chat inside a project that does one piece of work. In the newer Projects you do not open it yourself: send the kickoff prompt to the project's main conversation and say "start a thread for this", and Claude opens it. In a classic project, start a new chat in it. Either way, the brain holds what was done; a fresh chat or thread catches up from the files.
- When a step says "in the Code tab", open the Claude desktop app and click Code at the top (beside Chat). That is Claude Code, where Claude can run steps on your computer. Under the message box, set the environment to Local (not Cloud) and pick your Simonides folder, so the work lands on your machine.
- Claude will sometimes ask a question or ask you to approve something (a sign-in, a permission, a file). That is normal. Answer it and carry on.
- A recipe is finished when its "Done when" check passes. Tick it off and move on.
- Until recipe 5 sets up the automatic sync, end each recipe by saying "commit and push my Simonides", so GitHub always has your latest notes.

**Get the starter kit.** This is the only way in. The kit is an empty Simonides with every part already in place: the folders, the rules, the skills, the daily tidy prompt, the daily page with sample data, the checker, the sync script and this guide. It holds nobody's personal data. You copy it once, then the recipes make each part yours.

1. Sign in to github.com (a free account is enough). Open [github.com/markchannon/simonides-starter](https://github.com/markchannon/simonides-starter), click "Use this template", then "Create a new repository". Name it simonides, choose Private (never Public: it will hold your life and work), and click Create repository.
2. In the Claude app, open Customize → Connectors (claude.ai/customize/connectors), add GitHub, sign in and allow access to your new simonides repository. Cloud chats and scheduled jobs reach your notes through this.
3. In the Code tab, choose your own computer (Local) and your home folder, and say:

> **Say to Claude:** First check that my GitHub repository [your-github-username]/simonides is private; if it is public, stop and give me the clicks to make it private. Then clone it to ~/Simonides. If this computer needs git or a GitHub sign-in first, set them up without an administrator password (the Mac's own pop-up installs the command line tools; the GitHub CLI can go in my home folder and sign me in through the browser) and give me the exact clicks; I do not use a terminal. Then read ~/Simonides/_BUILD-GUIDE.md and ~/Simonides/START-HERE.md and personalise the kit: ask me for my worlds (the areas of my life and work I want notes grouped by, for example personal, work, side-project), my time zone, and any client folders I want kept off every page. Fill in my GitHub username, worlds, time zone and today's date wherever the kit has a square-bracket blank for them, and leave the other blanks (the page link, the short version, the Installed dates) for the recipes that fill them. Add the client folders to the PRIVATE list in systems/simonides-daily-dashboard/vault-tree.py, commit and push, and show me what changed.

4. Go to recipe 1. It starts in the Code tab on your Simonides folder, with the kickoff prompt at its top.

**The kickoff prompt.** The first message of every recipe. You do not copy it from here: each recipe shows it at its top, with the recipe number filled in, under the line that says where to send it. It turns Claude into a guide that walks you through the recipe one step at a time, instead of improvising. The guide is in your Simonides as _BUILD-GUIDE.md, so Claude reads it from there.

> **Say to Claude:** I am building my Simonides, a second brain for Claude, from the starter kit, by following _BUILD-GUIDE.md in my Simonides. Read it first. We are on recipe [number]. Walk me through it one step at a time: do the technical parts yourself, give me the exact clicks for anything only I can do, ask me only for my own details, and tell me when the recipe's "Done when" check passes. The kit already holds the files the recipes use: check them and make them mine, and never create a second copy of anything. Never skip a step, and never invent your own folder names or rules.

**The one rule that makes it work.** Claude pays the structure tax, not you. Strong structure from day one, invisible to you, done by Claude.

## Ingredients: what you need before you start

**Accounts and apps**
- A paid Claude plan and the Claude desktop app on your computer. This guide uses chats, projects (a saved setup so every chat in it is wired to the brain), skills, connectors, artifacts, the Code tab (where Claude does technical steps on your machine) and scheduled tasks (jobs that run in the cloud on a timer). If one of them is missing from your app, check what your plan includes in Settings. The newer Projects, with threads, are in beta and rolling out on Pro, Max, Ultra, Team and Enterprise plans (on Team and Enterprise an owner turns them on), so you may not have them yet. A classic project works for every step in this guide.
- A free GitHub account. GitHub is where your copy of the kit lives as a private repository, the single true copy of your Simonides.
- A Mac or a PC that is on when you work. Nothing has to stay on all the time; the cloud does the overnight work. The steps show a Mac; on a PC, ask Claude for the Windows version of the same step.

**Optional**
- Obsidian, a free app that shows the folder as a graph of linked notes. Nice to look at, never required.
- Your own apps, if any have a Claude connector (a Claude connector is a way for Claude to read and act in an app). It might be a task app, a CRM or a website CMS.

**Habits**
- Say "remember this" the moment something matters. Capture is the whole game.
- Start a fresh chat or thread when one gets long. The brain holds the state; a new one catches up from the files.

**Words you will meet (plain versions)**
- Simonides, or the vault: your folder of notes. Same thing.
- Starter kit: the empty Simonides on GitHub that you copy to start your own.
- Template: a GitHub repository you can copy with one button ("Use this template").
- ~ (tilde): short for your home folder, so ~/Simonides is the Simonides folder in your home folder.
- README.md: a one-line note inside a folder saying what goes in it.
- Alias: another name a note can be found by (a nickname, an old name, a short form).
- Markdown: a plain text file with simple headings and links. Any app can read it in ten years.
- Frontmatter: a short label block at the top of each note (title, type, tags, dates).
- Wikilink: a link between two notes, written `[[like-this]]`.
- Thread record: a short note a chat leaves in your Simonides when it finishes something lasting, so your other Claude projects can see what was done.
- Repository (repo): a folder that GitHub keeps every version of. Your Simonides is one repository.
- Git: the tool that saves versions of a folder and sends them to GitHub. Claude runs it for you.
- CLI (command-line tool): a program you type commands into instead of clicking. Claude uses a few; you never have to.
- Launch agent: the Mac's way of running a small job in the background on a timer; the auto-sync uses one.
- CRM and CMS: the app that holds your contacts and deals (CRM), and the app that runs your website's pages (CMS).
- Commit and push: save a version of your changes, then send it to GitHub.
- Clone and pull: download a copy of a repository, and fetch the latest changes into it.
- Script: a small program that does one job; the kit has a few, and Claude runs them for you. You never edit them.
- Log: a file where a background job writes what it did, so you can check it.
- Project: a saved setup in Claude so every chat inside it starts wired to your brain. There are two kinds: classic projects (a set of chats) and the newer Projects (one main conversation that starts threads for you).
- Thread: a chat inside one of the newer Projects that does one piece of work. You ask the project's main conversation and it starts the thread.
- Code tab: Code at the top of the Claude desktop app, beside Chat. It runs Claude Code, which can run steps on your computer (Local) or in the cloud (Cloud).
- Connector: a plug that lets Claude read and act in another app.
- Skill: a saved procedure Claude follows when you say a trigger phrase.
- Scheduled task: a saved instruction that runs on a timer in the cloud.
- Artifact: a page Claude builds and hosts at its own private link.
- Data block: the part of your daily page that holds the day's content, kept apart so the morning job can change the content without touching the design.
- Page database: a small store inside an artifact that keeps what you save on the page, such as your answers.

## Recipe 1: the folder

**Where.** Code tab: click Code at the top of the Claude desktop app, set Local under the message box and pick your Simonides folder.

**Why.** Everything sits on one folder with a fixed shape. The kit gives you the shape; this recipe puts it in front of Claude and shows you your way round it.

**You need.** The starter kit on your computer (Start here).

**Steps**
1. Open the Claude desktop app and click Code at the top. Under the message box, set the environment to Local, then click the folder control beside it and pick the Simonides folder in your home folder (on a Mac: Macintosh HD → Users → you → Simonides). Keep it out of iCloud, Dropbox and OneDrive; those fight with GitHub.
2. Ask Claude to show you round. Say:

> **Say to Claude:** Show me my Simonides folder as a tree. In one line each, tell me what every folder is for, using its README.md. Then tell me in plain words what CLAUDE.md, _CONVENTIONS.md and _TEMPLATE.md do, and which files I will never need to open myself.

3. Read this line back to yourself, it is the whole map: context is my world, people and organisations are who I know, projects are what I am doing, records are what happened, systems are how it runs, library is what I have read, daily is the diary.

**Done when.** You ask "what is in my Simonides folder?" in a new Code tab session on that folder, and Claude answers from the files.

## Recipe 2: the rules

**Where.** Code tab: Local, your Simonides folder (the same as recipe 1).

**Why.** The rules file is what makes fifty future chats behave like one librarian. Claude reads it before filing anything. The kit's rules are a strong start; this recipe makes them yours.

**You need.** Recipe 1.

**Steps**
1. Check your worlds. They are the "scope" label on every note, set when you personalised the kit. Mine are personal plus one for each business I run. Change them any time by saying so.
2. Go through the rules with Claude, one at a time. Say:

> **Say to Claude:** Walk me through _CONVENTIONS.md in my Simonides one rule at a time, in plain words, with a short example of each. After each rule, ask me whether to keep it, change it or drop it, and change the file as I answer. Keep my worlds as the scope list. At the end, read me the rules that are left in one short list.

3. Keep two rules exactly as they are, whatever else you change: never store passwords, keys or card numbers; and people notes, organisation notes and anything about clients never go onto a hosted page.

**Done when.** You ask "how would you file a new client called Sam?" and Claude answers with the folder, the file name and the frontmatter, without you explaining.

## Recipe 3: create your Simonides project

**Where.** Starts in the Code tab (Local, your Simonides folder). Then you leave it: step 3 creates your Simonides project in the Claude app, and the rest of this recipe, and every recipe after it, happens inside that project.

**Why.** The folder is useless if a chat does not know it exists. This recipe gives your brain a home in the Claude app, a project, so every chat or thread you start there is wired to it. It also gives the Code tab the same map.

**You need.** Recipes 1 and 2.

**Steps**
1. **In the Code tab: get the project text.** Say:

> **Say to Claude:** Show me the text in ~/Simonides/_PROJECT_INSTRUCTIONS.md that goes into a Claude project's Instructions, exactly as it is, ready for me to copy.

2. **Still in the Code tab: give it the same map.** Say:

> **Say to Claude:** Copy the block between the two --- lines in ~/Simonides/_CLAUDE-CODE.md into ~/.claude/CLAUDE.md, keeping anything already in that file and replacing only an older copy of this block. Show me the result.

3. **Create your project: leave the Code tab and go to Projects in the Claude app.** Click Projects in the sidebar, then New project, and name it Simonides. Paste the text from step 1 into its instructions: in a classic project, the Instructions field; in the newer Projects, Project settings → Memory → Project instructions. This project is your home from now on. From recipe 4, every recipe happens inside it.
4. **In the project: connect your brain.** In a classic project, open its Context panel, click + and add the Simonides folder. In the newer Projects, add your simonides repository under Context; threads run in the cloud and clone it from GitHub. To let a thread work in the folder on your computer as well, turn on "Let your phone and claude.ai start sessions here" in the desktop app (Settings → Claude Code) and add the Simonides folder there.
5. **In a chat or thread inside the project: install the capture skill.** It makes "remember this" always do the same thing. Say:

> **Say to Claude:** Turn skills/remember-this from my Simonides into a skill I can save. If you can offer it as a card I save, do that; if not, package it as a ZIP and give me the exact clicks. When it is saved, put today's date in the Installed column of _SKILLS.md.

   Save it from the card, or follow the clicks Claude gives you (skills live under Customize → Skills; in the newest layout, Plugins in the sidebar, then Add, then Upload plugin). Code execution must be on too: Settings → Capabilities → "Code execution and file creation", called "Create and edit files" in the newer Settings. Skills are global: installed once, they work in every chat and project.

**Done when.** You open a brand new chat or thread in the Simonides project, ask "what is in my Simonides and what are its rules?" and it reads the folder without being told where it is.

**Later, when your work grows: more than one project.** Optional. One Simonides project is enough to start. When your chats get crowded, give each big area of your life its own project (for example one per business, plus one for personal), all reading the same brain. Keep it to a handful; a project per company or life area changes rarely, a project per product changes often.
1. Create the new project the same way as step 3 above: paste the same text from _PROJECT_INSTRUCTIONS.md into its instructions, then connect the same brain as in step 4 (the Simonides folder in a classic project's Context panel, or your simonides repository under Context in the newer Projects).
2. That is all. A project cannot see another project's chats, so the instructions already tell every chat to leave a short thread record in records/claude-threads/ when it finishes something lasting. The daily tidy (recipe 7) keeps an index of them, so any project can ask "what did my other projects do this week?"

> **Say to Claude:** Read records/claude-threads/index.md and _CONVENTIONS.md section 9 in my Simonides. Tell me in plain words what my other Claude projects have produced recently, grouped by project, and link the records.

## Recipe 4: the first captures

**Where.** A new chat or thread inside your Simonides project (made in recipe 3). In the newer Projects, ask the project's main conversation to start a thread for it. From here on, this is where most of the work happens.

**Why.** The brain gets better the more it knows. These first notes are what every later post, deck and answer draws on. Do them in your own words, out loud if you like; voice dictation works well.

**You need.** Recipe 3 and your real material.

**Steps**
1. Who you are. Say:

> **Say to Claude:** Remember this: here is my story. [Talk it through: your background, what you do now, where you are based, the businesses or roles you have, what you are known for.] File it as my biography in context and create context/[your-name]-personal.md as the overview page of me across everything.

2. Your worlds. For each business or area of your life, say:

> **Say to Claude:** Remember this: here is [business or area] in a paragraph. [What it is, who it serves, what it sells or does, how it is going.] Make it an overview page in context and link it from my personal overview.

3. Your voice. Collect ten pieces of your own writing (posts, emails you were proud of, a talk transcript). Then say:

> **Say to Claude:** Remember this as my voice and tone. Keep the raw examples word for word in context/voice-and-tone.md, then distil the patterns at the top: how I open, sentence length, words I use and never use, how I sound when I am persuading versus explaining. [Paste your ten pieces.]

4. Your people. The ten people you deal with most, one message each or all together:

> **Say to Claude:** Remember this: [name] is [who they are to me], [how we know each other], [anything I should not forget about them]. One note per person in people.

5. Your methods. The ways you work or teach, one at a time:

> **Say to Claude:** Remember this as one of my methods: [the name I use], [the steps], [when I use it and for whom]. File it in systems and add it to systems/frameworks.md.

6. Your stories. Anything you tell more than once:

> **Say to Claude:** Remember this story, word for word: [tell it]. File it in context/stories with tags for its themes and add it to a story bank index (create the index the first time).

7. Your ideas. The kit has one home for every post, talk or product idea, context/content-ideas.md. Say:

> **Say to Claude:** Add these to context/content-ideas.md, one line each with today's date: [your ideas].

8. Test retrieval after each batch. Say "what do I know about [thing]?" If it misses, say "add it to the index".

**Done when.** Twenty to forty notes, an index that lists them, and a daily note for today that records what you captured.

## Recipe 5: keep it in sync

**Where.** Code tab: Local, your Simonides folder. It installs something on your computer, so it has to run there.

**Why.** Your Simonides already lives on GitHub: that is where your copy of the kit came from. This recipe keeps your computer and GitHub identical without you thinking about it, so every version is kept, nothing is ever lost, and cloud jobs can read and write it with no computer on.

**You need.** Recipes 1 to 4.

**Steps**
1. Install the auto-sync. The script is already in the kit. In the Code tab (your computer, Simonides folder), say:

> **Say to Claude:** Install the auto-sync on this computer by following ~/Simonides/systems/simonides-autosync/README.md. Every five minutes and at login it commits anything changed, pulls from GitHub and pushes. Test it and show me the last five lines of its log.

   On a PC, add this sentence to the end before you send it: "This is a Windows PC: use Task Scheduler instead of a launch agent, and keep the log in my user folder."

2. Check the rules every chat follows for the sync. They are in _GIT.md: GitHub is the single true copy, pull before you write, push when done, never overwrite on a conflict. If the sync ever finds a clash outside the daily notes, it stops and writes _SYNC-NEEDS-ATTENTION.md at the top of your Simonides; ask Claude to sort it out.
3. Second computer? In its Code tab (that computer, Local), say "clone my private repository [your-github-username]/simonides to ~/Simonides, then install the auto-sync by following ~/Simonides/systems/simonides-autosync/README.md". Same path on every machine.
4. Cloud chats already know what to do with no computer attached: the project text you pasted in recipe 3 tells them to clone your repository from GitHub.
5. Make the explainer yours. _EXPLAINER.md is the plain-words description of your system that you keep current from now on. Say:

> **Say to Claude:** Update _EXPLAINER.md for my Simonides: my worlds, my computers, how my notes stay in sync, and write the short version at the end (it is a blank in the kit). Keep it plain enough to read to someone non-technical.

**Done when.** Add a line to a note, wait five minutes, see it on github.com. Then the reverse: edit a note on GitHub's website, wait five minutes, see it in your folder.

## Recipe 6: connectors and skills

**Where.** The Claude app: Customize → Connectors for the apps, then a chat or thread in your Simonides project for the skill.

**Why.** Connectors let Claude read and act in your tools. Skills let you say one phrase and get a repeatable job done. Together they turn the brain from a filing cabinet into something that works.

**You need.** Recipe 5, and one tool you would like Claude to reach.

**Steps**
1. Connect the apps you already use. In the Claude app, Customize → Connectors (claude.ai/customize/connectors): calendar, email, GitHub, Notion, whatever you live in. Each one is a sign-in, not a setup.
2. If you have your own app, ask its developer (or Claude in the Code tab) whether it has a Claude connector. With one, Claude can read and act in that app from any chat: for a task app, read your goals and create tasks.
3. The kit already holds the skill contract (_SKILL-TEMPLATE.md: every skill reads its content from your Simonides and never keeps copies) and the list of your skills (_SKILLS.md). Nothing to write.
4. Install the writer skill, which drafts in your voice from the notes you made in recipe 4. Say:

> **Say to Claude:** Turn skills/writer from my Simonides into a skill I can save. If you can offer it as a card I save, do that; if not, package it as a ZIP and give me the exact clicks. When it is saved, put today's date in the Installed column of _SKILLS.md.

5. Every new skill after this starts the same way (_BUILDING-SKILLS.md in your kit is the full guide): "Using _SKILL-TEMPLATE.md and _BUILDING-SKILLS.md, build me a skill called [name] that [does what] when I say [trigger phrase]. Save its source in skills/[name]/, add it to _SKILLS.md and give it to me to save." Save it and test the phrase. To change a skill later, change its source in skills/ first, then save it again: the installed copy is a copy.

**Done when.** One connector answers a live question ("what is on my calendar tomorrow?") and the writer skill drafts something in your voice from your Simonides without you pasting anything.

## Recipe 7: scheduled jobs in the cloud

**Where.** A new chat or thread in your Simonides project, with your GitHub repositories attached (step 2 shows how). The jobs themselves run in the cloud.

**Why.** This is where the brain starts working for you. A scheduled task is a saved instruction that runs on a timer in the cloud: it opens your Simonides on GitHub, does its work, saves and sends it back. No computer has to be on.

**You need.** Recipe 5.

**Steps**
1. List your code projects, if you have any: websites, apps or tools you build in a coding tool (Claude Code, Lovable or anything else), each in its own GitHub repository. The daily tidy will read what changed in each one every morning and show it on your daily page under Code projects. No code projects? Skip to step 2. In a chat or thread in your Simonides project, say:

> **Say to Claude:** Fill in the table in systems/code-projects.md in my Simonides: one row per code repository I have on GitHub (a website, an app, a tool), with its owner, its name, what it is in one line, what it was built with and its live address if it has one. Find what you can through my GitHub connector and ask me for the rest. Commit when done.

2. One thing first, because it is the step that breaks most often. A scheduled task runs in the cloud and can only reach the GitHub repositories listed on it. So create every task from a fresh chat or thread in your Simonides project that has the repositories attached, and start it like this (approve GitHub when Claude asks). You can check or change a task's repositories any time: claude.ai/code → Scheduled tasks → open the task → Edit → Repository. If Claude says it cannot attach repositories or create scheduled tasks in that chat, ask it where in the app it can, and do this recipe there.

> **Say to Claude:** Attach my GitHub repository [your-github-username]/simonides to this chat with push access, and every repository listed in systems/code-projects.md with read access. I am about to create scheduled tasks that need them.

3. Create the daily tidy, the one job every Simonides needs. Its prompt is already in your kit, in systems/simonides-daily-dashboard/tidy-task-prompt.md. Each morning it keeps the index complete, files the inbox, fixes labels and links, merges duplicates, lists passed deadlines and the guesses waiting for you to confirm, checks your skills, tasks and artifacts against their lists, writes a short account in the day's note, reads what changed in your code projects, and takes every number from the checker. Once you publish your daily page (recipe 8) it also files the answers you saved there and rebuilds the page. In the same chat, say:

> **Say to Claude:** Create a scheduled task called "Simonides daily tidy" that runs every day at 08:45 my time ([your time zone]). Its prompt is the text in the Prompt section of systems/simonides-daily-dashboard/tidy-task-prompt.md in my repository, word for word. Show me the task when it is made.

4. Run it once now, so you see it work today rather than tomorrow. Say:

> **Say to Claude:** Run my Simonides daily tidy once now and show me its report.

5. Check your list of jobs. The kit's systems/workflows-and-automations.md already has a line for the daily tidy. Say:

> **Say to Claude:** Check the daily tidy line in systems/workflows-and-automations.md matches the task you just made (its name, when it runs, what it reads and what it writes) and correct it if not.

6. Add a sync for each app you connected, so the brain stays current without you. In the same chat or thread, with the repository attached, say:

> **Say to Claude:** Create a scheduled task called "[app] daily sync" that runs every day at 08:25 my time, before the tidy. Each run: clone [your-github-username]/simonides; use the [app] connector to read what changed since the last run ([what matters, for example new meetings, open tasks, this week's goals]); write a current snapshot onto the overview page for that world; append the history to records/[app]/; append a short account to today's daily note under your own heading, with anything that needs me under a "Needs you" line, one plain question each; commit and push to main (never a side branch). Save the prompt into systems/ with a version number and add the task to systems/workflows-and-automations.md.

7. Add anything else that repeats, the same way: a weekly content refresh, a monthly bookkeeping run, a watch on a topic you care about, or a publishing run that posts finished articles to your website on a dated schedule (the schedule is a table in Simonides and each run marks its row published). The pattern never changes:

> **Say to Claude:** Create a scheduled task called "[name]" that runs [when]. Each run: clone [your-github-username]/simonides, [what it does, in plain words], write a short account into today's daily note under its own heading, commit and push to main (never a side branch). Never delete anything. Save the prompt into systems/ with a version number and add the task to systems/workflows-and-automations.md.

8. Three rules that save pain: never create a second task for a job that already has one (change the prompt file first, then update the task to match); never let a task delete a note; if a job ever reports that it cannot reach a repository (including a new code project you have just added to systems/code-projects.md), open the task's Edit screen and add that repository under Repository; if it is still refused, check the GitHub connector can see that repository.

**Done when.** The test run reported back, the tidy runs again tomorrow morning on its own, you see its commit on github.com, and the daily note has a section from it.

## Recipe 8: the daily page

**Where.** A chat or thread in your Simonides project. Then the Claude sidebar, to pin the page.

**Why.** Without this you have to go looking. With it, one pinned page tells you what ran, what was done for you and what needs a decision, every morning, at the same link. You can answer right on the page.

**You need.** Recipe 7 running. The page is already in your kit, showing sample data.

**Steps**
1. Publish the page. In a chat or thread in your Simonides project, say:

> **Say to Claude:** Publish systems/simonides-daily-dashboard/simonides-daily.html from my Simonides as an artifact, private to me, with the page's database switched on (the db and user capabilities; it keeps the answers I save on the page) and the desktop capability (it lets the page install itself as an app with its own icon). Then write the page's link into the "Page link" line of systems/simonides-daily-dashboard/tidy-task-prompt.md and into projects/artifacts-index.md, and commit.

2. Claude will ask you to approve switching on the page's database the first time; say yes. If a long chat refuses to publish it, start a fresh chat or thread in the project and say "publish my Simonides Daily page with its database switched on". Only you (and anyone you give edit access) can write to it, and nobody can open the page unless you share it. Keep it that way: the page carries your notes, so never share its link or make it public.
3. Pin the page in the Claude sidebar, so it is one click every morning. It has a side menu of seven sections: Needs you, From my apps, Done for you, What ran, Code projects, Inventory (a searchable tree of your notes, which open inside the page) and How it works. Press [ to open or close the menu, and the number keys 1 to 7 to jump between sections.
   Optional: in the Claude desktop app, the page shows an "Install as app" button at the top right. Click it to get the page as its own app, with a brain icon, in your Dock or taskbar. Once installed, the button opens the app instead.
4. Nothing else to set up. The tidy's page steps switch on by themselves now that the link is filled in: from tomorrow morning it replaces the sample data with yours, fills the searchable tree of your notes, and files the answers you saved the day before. People notes, organisation notes and anything private never go on the page.
5. Answer on the page. Under every item in Needs you there is an answer box: Yes / No / Nearly for questions, Done / Not yet / Skip it for things you have to do, a one-line box otherwise. Save, and the next morning's tidy files your answer into the right note and moves the item to Done.
6. Optional: if your task app has a connector, answers can create tasks straight away. Say:

> **Say to Claude:** On my Simonides Daily page, when an answer I save clearly asks for a task ("add a task for Thursday"), create it in [task app] there and then through its connector, with only the date I named, and show "Done now: task created" on the card. Add a rule to the tidy prompt file that the tidy must never create the same task again, then update the task to match. Switch on the connector for the page when you publish.

**Done when.** You open the page tomorrow and it is dated today, rebuilt by the tidy, with your own items under Needs you, each linking to a real note, and an answer you saved yesterday shows under Done.

## Recipe 9: artifacts, the things you make

**Where.** Any chat or thread in your Simonides project.

**Why.** Not everything you make is a note. A deck, a dashboard, an interactive tool, a one-page explainer: Claude builds these as artifacts, pages it hosts at their own private link. The brain has to know about every one of them, or they get lost the way files in a downloads folder get lost.

**You need.** Recipes 5 and 7.

**Steps**
1. Check the index is complete. The kit has projects/artifacts-index.md. Say:

> **Say to Claude:** Check projects/artifacts-index.md against every artifact I have. Add any that are missing to the project they belong to, with the link and one line on what each is, and move anything under "found by the tidy" to its project.

2. Ask for an artifact the way you would ask for anything: "build me a deck for my talk on X as an artifact" or "make me a small tool that does Y". Claude builds the page and gives you a card with the link. The link never changes; later edits republish to the same link.
3. File it in the same session, every time. Your rules already say so (everything made in a chat is filed the same day, and websites or apps built in a coding tool live in their own repositories). If Claude forgets, say:

> **Say to Claude:** Remember this artifact in Simonides: save its source file into the project folder it belongs to, add it to that project's status note with its link and one line on what it is, and add a line to projects/artifacts-index.md.

4. The tidy catches the ones you forget: its artifacts step adds any missing artifact to the index under "found by the tidy", so nothing goes missing even on a busy day.

**Done when.** You ask "what artifacts have I got for [project]?" and get the list with links.

## Recipe 10: keep it true

**Where.** A chat or thread in your Simonides project.

**Why.** A brain that grows every day also drifts: a fact goes stale, a guess about you gets treated as true, a count is different every time Claude reads it. Five pieces keep it honest, and all five came with the kit: a checker, a confirm queue, a plain explainer, a monthly audit and tests for the capture skill.

**You need.** Recipes 7 and 8 running.

**Steps**
1. Meet the checker, so every number comes from a script and not from Claude counting by eye (counting by reading gives a different total each time; a script gives the same one). The tidy already runs it every morning. Say:

> **Say to Claude:** Run python3 systems/simonides-checks.py all in my Simonides and tell me in plain words what it found and what each check means.

2. Answer the confirm queue. Anything Claude has guessed about you is tagged #provisional, and the tidy gathers every one into systems/confirm-queue.md each morning; its count shows on your daily page. Open it now and then and answer yes, no or nearly, per item or per group. Claude changes the note the guess came from, never the queue.
3. Bring the explainer up to date with everything you have set up since recipe 5. Say:

> **Say to Claude:** Update _EXPLAINER.md so it covers everything my Simonides does now, in plain words: each scheduled job and what it does, what the Daily page shows and how answering on it works, my skills and connectors, the checker, the confirm queue and the monthly audit. Keep the short version at the end current too.

4. The monthly audit is already in the tidy. It starts once you have a month of daily notes; from then on, on the 2nd of each month it reads every note against what is true today, fixes stale facts in place, never deletes, and puts the questions only you can answer under Needs you (kept in records/audit-open-items.md). Nothing to set up; answer its questions when they appear.
5. Test the capture skill before you change it. The kit holds tests for remember-this in systems/skill-evals/remember-this-evals.md: fake captures, a fake password, a decision, research, then a cleanup that removes every test note. Whenever you change the skill, say:

> **Say to Claude:** Run the tests in systems/skill-evals/remember-this-evals.md, then clean up and give me a table of pass or fail per case.

   Only save the changed skill if every case passes.

**Done when.** The tidy's report quotes the checker's numbers and the confirm queue's count (zero is fine on a new Simonides), and you can read the explainer's short version out loud to someone and it makes sense.

## Serve: the daily loop

**Morning**
- The cloud jobs have run: syncs first, the tidy last, the page rebuilt.
- Open the page. Answer what needs you on the page itself, or open a chat and say "open my Simonides Daily page and run through it".
- Anything that becomes work goes into your task app, not onto a list in the vault.

**During the day**
- "Remember this" whenever something matters. An email, a decision, a story, a contact, a piece of research.
- "What do I know about X" before any meeting or piece of writing.
- "Write it in my voice", "use my method", "for my [business]": tell Claude to use the brain and it will.
- Start a fresh chat or thread when one gets long. The brain holds the state.

**Night**
- Nothing. The daily note records the day; the tidy checks it in the morning.

**Once a month**
- The full audit runs on its own. Answer its questions on the page, and confirm or correct a few items in the confirm queue.

## Keep it growing: the update rule

- Every new part of the system gets a line in your explainer the same day. If it cannot be explained to someone non-technical, it is not finished.
- Every asset you make in a chat (a deck, a page, a video, a tool) is filed in the vault in the same session, with its project. Claude has no library of files; the vault is the only place they can be found again.
- Content goes in the vault, process goes in skills. When a skill "learns" something, ask which it is.
- One job, one scheduled task. Change the task you have, never add a second one beside it. The vault holds the prompt; the task is a copy.
- A scheduled task only reaches the repositories listed on it. If a job loses access, add the repository in the task's Edit screen (claude.ai/code → Scheduled tasks), and check the GitHub connector can still see it.
- Numbers come from the checker, never from counting by eye.
- Prefer the fix that works from any machine. Nothing should depend on one computer being on.
- When the vault and anything else disagree, the vault wins and the other thing gets corrected.
- The two phrases that are the whole system: "use my brain" means read from it; "remember this" means write to it.
