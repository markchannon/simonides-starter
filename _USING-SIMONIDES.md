---
title: Using my Simonides, the quick guide
type: reference
scope: [all]
tags: [simonides, guide]
aliases: [using simonides, how to use simonides]
status: active
created: [today's date]
updated: [today's date]
related: ["[[_EXPLAINER]]", "[[_CONVENTIONS]]"]
---

# Using my Simonides, the quick guide

My Simonides is connected to my Claude project, so I just talk normally. I only signal two things: when to use what it knows, and when to remember something new. Filing, tagging and linking are Claude's job.

**Rule of thumb:** "use my brain" means Claude reads from it. "Remember this" means Claude writes to it. That is the whole system.

## 1. Pull context: "what do I know about..."
Ask naturally; Claude finds the note and answers from it.
- "what's the email for [supplier] invoices?"
- "pull everything on [business or project]"
- "who is my audience for [business]?"
- "what research have I got on [topic]?" (that is the library: what I have read)

If nothing is there, Claude says so plainly and offers to save it. It never answers from general knowledge as if it came from my notes.

## 2. Save something: "remember this"
Say "remember this", "save this" or "note this" and give the thing: an email, a fact, a contact, an idea, a piece of research. Claude files it on the right note, tags it and links it. If a note already exists, Claude plays it back and asks: add, correct or leave it. In a hurry, say "quick, note this" and it lands in the inbox to be filed by the daily tidy.

## 3. Make things in my voice: point Claude at the brain
For anything I create, ask for it and refer to myself. Claude pulls the right notes (voice, audience, methods) without me pasting anything.
- Content: "write a post about X in my voice", "draft an email to [person] for [business]"
- Skills: "build me a skill that writes my newsletter; point it at my voice note, don't copy it in". The skill carries the steps; Simonides carries the content. Update a note once and every skill that reads it is current. How: [[_BUILDING-SKILLS]].
- Scheduled jobs: "every Monday, draft three posts in my voice from my Simonides". Scheduled jobs read the vault too.

## 4. Starting a new project or chat
1. Create the project and paste the text from [[_PROJECT_INSTRUCTIONS]] into its instructions. That text tells every chat where the brain is: the ~/Simonides folder on my computer, or a fresh copy from GitHub in the cloud.
2. Start chatting. Every chat in the project reads and writes the same one brain.

A project is not needed for the brain to work. It gives me a tidy home for related chats and a saved setup, so every new chat is connected from the start.

## 5. Where skills live
A skill is installed once, for my whole account, and then works in any chat or project. Its source lives in skills/ in my Simonides; the installed copy is a copy. To change a skill, change the source first, then save it again. The list of my skills, and what each reads and writes, is [[_SKILLS]].

## 6. Keep it growing
Capture as I go. The daily tidy (a scheduled job in the cloud) files the inbox, fixes links, checks the numbers and rebuilds my Daily page each morning. The more is in here, the better Claude sounds like me and finds the right things.

## Good habits
- **Start a fresh chat when one gets long.** A very long chat gets slower and starts to lose the thread. I do not need one giant chat for continuity: the brain holds the state, so a new chat catches up from the files. Before switching, make sure the chat's decisions are saved ("remember what we decided").
- **Lasting work leaves a record.** When a chat makes something that matters (a decision, a deliverable, a change), it writes a thread record in records/claude-threads/, so my other projects can see it.
- **Pick the model for the job.** The most capable model for building and thinking; a faster one for quick lookups. Names and limits change, so check the model picker.
