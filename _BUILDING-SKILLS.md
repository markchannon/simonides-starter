---
title: Building skills, the author guide
type: reference
scope: [all]
tags: [simonides, skills]
aliases: [building skills, skill guide]
status: active
created: [today's date]
updated: [today's date]
related: ["[[_SKILL-TEMPLATE]]", "[[_SKILLS]]", "[[_CONVENTIONS]]"]
---

# Building skills, the author guide

Read this before building or changing any skill that touches my Simonides. It keeps every skill wired into the brain the same way. The binding rules are in [[_CONVENTIONS]] (section 6); this is the practical map and checklist.

## The one rule
Skills carry the **process**. Simonides carries the **content**. A skill points at notes by their path and never keeps copies. Update a note once and every skill that reads it is current.

## Build a skill, in this order
1. **Start from the template.** Copy the block in [[_SKILL-TEMPLATE]] into skills/[name]/SKILL.md. It already says what the skill reads and writes, so it follows the rules from the start.
2. **Apply the content or process test** below to anything the skill needs to know.
3. **Trim** the read and write lines to what the skill really needs.
4. **Register it** in [[_SKILLS]]: one row with its triggers, what it reads and what it writes.
5. **Save it** to my account (a card in the chat, or a ZIP and the clicks; see [[_SKILLS]]) and **test the trigger**: say the phrases in its description and check it fires and reads the vault.
6. **Mark it installed.** Put the date in the Installed column. The daily tidy checks the registry against what it can see each morning and asks about any row without a date.
7. **Write tests for anything important.** A skill that writes to the vault gets a test file in systems/skill-evals/ (see [[remember-this-evals]] for the shape). Run them before saving any change.

## Content or process? The test for anything new
When a skill should do something new, ask what it is.
- **Content** (reusable knowledge: hooks, stories, my voice, my audience, a method, a price list) goes in a **note**, and the skill reads it. Other skills will almost always want it too.
- **Process** (the steps, the order, the checks) goes in the **skill**.
- If in doubt, it is content: put it in a note.

## What a skill can read
Point skills at these by path and read only what the task needs.
- CLAUDE.md, always first: the map to everything else.
- context/: my world. My voice note, my audience, my offers, one overview page per business or area.
- systems/: my own methods and frameworks ([[frameworks]] lists them all).
- library/: what I have read, for evidence. My own ideas stay in systems/.
- records/: what happened (decisions, meetings). Pull one record on demand, never the whole folder.
- daily/: what happened on a given day.

## Where a skill writes back
By type, per [[_CONVENTIONS]]: a fact goes on the note it belongs to; a decision to records/decisions-log.md; a new idea to context/content-ideas.md; something unclear to _inbox/. **Append, never overwrite** a note other skills share: add a dated section. Anything a skill writes that could end up public stays free of other people's private details.

## Checklist
1. Process only; content read from the vault by path.
2. New reusable knowledge? A note, not text inside the skill.
3. Row in [[_SKILLS]] with reads and writes.
4. Append-only on shared notes; one clear owner per note where possible.
5. Never call another skill. If it needs another skill's output, read it from the vault.
6. Guesses about me are tagged #provisional and played back, never stated as fact.
7. Tests in systems/skill-evals/ for any skill that writes, run before every change ships.
