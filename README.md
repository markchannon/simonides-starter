# Simonides starter

A blank second brain for Claude, ready to make your own. One private folder of plain-text notes that Claude reads before it answers and writes to when you say "remember this", kept safe on GitHub, tidied every morning by a scheduled job, with one page that tells you what was done and what needs you.

This repository holds no one's personal data. It is the empty structure: folders, rules, skills, the daily tidy prompt, the daily page with sample data, a checker and a sync script. You fill it with your own world.

## Start
1. Click **Use this template**, then **Create a new repository**. Name it `simonides`, choose **Private**, and create it. Keep your copy private: it will hold your life and work.
2. Open **Simonides: The Complete Guide** at "Start here", as a page (https://claude.ai/artifact/V17eykRieJ1eWN8TQVRn2T) or in this repository as [_BUILD-GUIDE.md](_BUILD-GUIDE.md). It has the one message that puts your copy on your computer and makes it yours.
3. Then follow the recipes in order, starting each one with the guide's kickoff prompt, in the place its "Where" line names.

You do not need to write code. You talk to Claude; Claude does the technical parts. Every step in the guide has the exact words to send.

## What is inside
| Where | What it is |
|---|---|
| `CLAUDE.md` | The master index. Claude reads it first. |
| `_CONVENTIONS.md` | The rules every chat follows. Make them yours. |
| `_TEMPLATE.md` | The label block every note starts with. |
| `_PROJECT_INSTRUCTIONS.md` | Text to paste into a Claude project so every chat uses your brain. |
| `_CLAUDE-CODE.md` | The same map for the Code tab. |
| `_GIT.md` | How the folder and GitHub stay in sync. |
| `_EXPLAINER.md` | What your Simonides is, in plain words. Claude keeps it current. |
| `_USING-SIMONIDES.md` | The quick guide to using it day to day. |
| `_UNDER-THE-HOOD.md` | How every part works, technically, with the why. |
| `_SKILL-TEMPLATE.md`, `_BUILDING-SKILLS.md`, `_SKILLS.md` | How skills are built, and the list of yours. |
| `skills/` | Two skills to install: remember-this and writer. |
| `context/ people/ organisations/ projects/ records/ systems/ library/ daily/ _inbox/` | The folders, each with a one-line README. |
| `systems/simonides-autosync/` | The background sync for your computer. |
| `systems/simonides-daily-dashboard/` | The daily tidy prompt, the daily page and its tree script. |
| `systems/simonides-checks.py` | The checker: every count comes from it. |
| `systems/simonides-folder-links.py` | Links every working file from its project's status note; the daily tidy runs it. |
| `systems/skill-evals/` | Tests for the remember-this skill. |
| `LICENSE.md` | What you may and may not do with this kit. |

## Why the name
Simonides of Ceos, the Greek poet credited with inventing the memory palace, the oldest method there is for remembering anything.

## Licence
Use it for yourself, or inside your own business, with any AI. Change it however you like. Do not sell it, build it into a product or service, or pass it off as your own. Licensed under PolyForm Noncommercial 1.0.0 or PolyForm Internal Use 1.0.0, whichever fits you: see [LICENSE.md](LICENSE.md). For anything else, ask: https://markchannon.com

© 2026 Channon Coaching Limited.

## Privacy
Your copy is yours and should stay private. People and organisation notes, anything about clients and notes tagged private never go onto a page. Never store passwords, keys or card numbers in it.
