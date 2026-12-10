# Skills registry

One row per skill: what it reads, what it writes, whether it is installed. The daily tidy adds a row for any installed skill missing here.

| Skill | Triggers | Reads | Writes | Installed |
|---|---|---|---|---|
| remember-this | "remember this", "save this", "note this", "what do I know about X", "use my brain" | CLAUDE.md, _CONVENTIONS.md, the notes it needs | the right note, CLAUDE.md, today's daily note, decisions-log | not yet (recipe 3) |
| writer | "write a post about X", "draft this in my voice" | context/voice-and-tone.md, the business overview page | projects/social-content/ | not yet (recipe 6) |

Source of each skill: skills/<name>/SKILL.md in this Simonides. To install one, say in a chat or thread in your Simonides project: "Turn skills/<name> from my Simonides into a skill I can save. If you can offer it as a card I save, do that; if not, package it as a ZIP and give me the exact clicks." Then put the date in the Installed column. Before building a skill, read _BUILDING-SKILLS.md. A skill that writes to the vault gets tests in systems/skill-evals/ (remember-this already has them); run them before saving any change. To change a skill later, change skills/<name>/SKILL.md here first, then save it again the same way: the installed copy is a copy.
