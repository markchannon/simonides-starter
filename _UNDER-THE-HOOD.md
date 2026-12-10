---
title: Under the hood, the technical view
type: reference
scope: [all]
tags: [simonides, explainer]
aliases: [under the hood, how it works technically]
status: active
created: [today's date]
updated: [today's date]
related: ["[[_EXPLAINER]]", "[[_CONVENTIONS]]", "[[_GIT]]"]
---

# Under the hood, the technical view

Companion to [[_EXPLAINER]]. That note is how to drive the car; this one is how the engine works. For each part: what it is technically, the same in plain words, and why it is built that way. Keep it current alongside the explainer as the system grows.

## 0. The one idea everything hangs off: the context window
- **Technical:** an AI model has a fixed-size working memory (the context window). It can only consider so much text at once, and it remembers nothing between chats on its own.
- **Plain words:** the AI has a desk, not a warehouse. Only so many pages fit on the desk, and it is cleared after every conversation.
- **Why it matters:** almost every design choice here manages this one limit. The vault is the warehouse; the index decides which few pages land on the desk for each question.

## 1. The vault: a folder of Markdown files
- **Technical:** ~/Simonides is an ordinary folder of .md (plain-text) files, and also a git repository whose copy lives in a private GitHub repository. No database, no app, no special format.
- **Plain words:** a filing cabinet of plain paper.
- **Why:** plain text lasts, any tool or future AI can read it, nothing locks me in, and it is easy to back up.

## 2. Frontmatter: a label on every note
- **Technical:** each note starts with a YAML block between two --- lines holding fields: title, type, scope, tags, aliases, status, created, updated, related. See [[_TEMPLATE]].
- **Plain words:** a label card stapled to the top of every page: what it is, which part of my life, when it changed.
- **Why:** the label lets Claude filter precisely ("everything in this world with this tag") instead of reading everything.

## 3. Wikilinks and tags: the graph
- **Technical:** a note name in double square brackets links two notes; #tags group notes across folders. Together they form a graph, in the same format Obsidian reads.
- **Plain words:** threads tying related pages together, so a trail can be followed.
- **Why:** folders give each note one home; links and tags connect things across homes. That is how "everything related to X" works.

## 4. CLAUDE.md: the index, and progressive disclosure
- **Technical:** CLAUDE.md is a lean index, one line per note. Claude reads it first, then opens only the notes a task needs.
- **Plain words:** a contents page, plus a receptionist who knows which drawer to open.
- **Why:** it is the direct answer to the small desk. The index is small and always read; the heavy content is fetched on demand, so it stays fast with thousands of notes.

## 5. Notes as entities
- **Technical:** the unit is an entity (a person, a business, a project, an idea), not a single fact. Facts build up on the entity's note. type and scope come from a closed list; tags are open.
- **Plain words:** one page per thing, and the page grows.
- **Why:** entities give every question a stable address and stop the vault breaking into thousands of loose facts.

## 6. Lifecycle: active, dormant, archived
- **Technical:** status moves from active to dormant to archived. An archived note stays where it is, but its index line moves from CLAUDE.md to context/archive-index.md.
- **Plain words:** every page has a life: in play, sleeping, retired.
- **Why:** an index that only grows clogs itself. Retiring lines keeps it quick without deleting anything.

## 7. The library boundary: whose knowledge is it?
- **Technical:** library/ holds other people's knowledge (research, articles, books), one note per topic. systems/ holds my own methods. Each links to its counterpart.
- **Plain words:** other people's ideas in one drawer, mine in another, pointing at each other.
- **Why:** without the split, a source and the method built from it blur together, and I can no longer answer "what is actually mine?" or "what is the evidence?"

## 8. Overview pages: answers prepared in advance
- **Technical:** context/ holds one overview page per business or area of life that links out to everything in that world.
- **Plain words:** a few "start here" pages that already gather the links.
- **Why:** a broad question ("everything about my business") is answered from one page instead of a search of the whole vault.

## 9. _CONVENTIONS.md: the rulebook
- **Technical:** one operating manual Claude reads before capturing or retrieving: entity rules, the label, duplicates, append rather than overwrite, the truth rule (guesses about me are tagged #provisional and played back, never stated) and the skill rules.
- **Plain words:** the staff handbook that every chat and every skill follows.
- **Why:** many chats and skills write to one vault. A shared rulebook keeps the filing consistent.

## 10. Skills: packaged procedures
- **Technical:** a skill is a folder with a SKILL.md (instructions, sometimes scripts), saved once to my account. Only its name and description sit in Claude's memory; the full instructions load when a trigger phrase fires it.
- **Plain words:** trained assistants on call. Claude remembers only their job titles until one is needed, then reads that one's playbook.
- **Why:** many skills without filling the desk. Skills carry the process and read content from the vault. How to build one: [[_BUILDING-SKILLS]].

## 11. _SKILLS.md: the wiring diagram
- **Technical:** a table of every skill and what it reads and writes.
- **Plain words:** what each assistant touches.
- **Why:** with many skills, "if I change my voice note, what is affected?" needs an answer without holding it all in my head. Skills work together through the vault, never by calling each other.

## 12. Capture and retrieve: what actually happens
- **Capture ("remember this"):** Claude reads the rules, picks the entity, type, scope and tags, checks for an existing note, writes or updates the file, links it, adds an index line and logs it in today's daily note.
- **Retrieve ("what do I know about X"):** Claude searches the index and aliases, opens the right notes and answers from them.
- **Why:** I do the easy part (say it); Claude does the filing.

## 13. Connectors: adapters to my other tools
- **Technical:** connectors (built on MCP, the Model Context Protocol) package another service's actions as tools Claude can call: calendar, email, GitHub, a task app.
- **Plain words:** plug adapters that let Claude reach into another system cleanly.
- **Why:** connectors are for doing things and reading live data. The brain itself stays in my files, never inside another service.

## 14. Scheduled jobs: a stored prompt on a timer
- **Technical:** a saved prompt that runs on a schedule in the cloud, each time in a fresh session that remembers nothing. It clones the vault from GitHub, does its work, commits and pushes. Each job's exact prompt is kept in the vault, and the task is a copy. Every job is listed in [[workflows-and-automations]].
- **Plain words:** a note to my assistant saying "do this every morning", done from scratch each time, from a desk in the cloud.
- **Why:** work happens without me or my computer. Because each run starts fresh, the prompt must be complete on its own.

## 15. Artifacts: live pages
- **Technical:** a self-contained HTML page that Claude publishes at its own claude.ai link, private by default. It can be republished to the same link, can keep its own small database, can call connectors and can be installed as a desktop app. Every artifact is listed in [[artifacts-index]].
- **Plain words:** a little dashboard that runs on its own, not a conversation.
- **Data and display:** keep the data in the vault and treat the page as a picture of it. A job writes the vault first, then rebuilds the page from it, so a failed publish never loses anything. The Daily page works this way: the tidy edits only its data block.

## 16. Two ways Claude touches files
- **Technical:** on my computer, Claude can read and write my folders directly. A cloud session (a scheduled job, or a chat with no computer attached) has no route to my computer: it clones the repository, works there and pushes with git.
- **Plain words:** one hand writes on my own paper; the other works in a workshop in the cloud and sends the result back.
- **Why:** it explains why cloud chats commit and push, and why my computer's copy catches up a few minutes later.

## 17. Backup and sync: git and a private GitHub repository
- **Technical:** git snapshots the whole folder on every commit, keeping full history. The private GitHub repository is the single true copy: the offsite backup, the link between my computers, and what cloud sessions clone. A background job on each computer commits, pulls and pushes every five minutes ([[_GIT]]). Turn on two-factor sign-in for GitHub and disk encryption on each computer.
- **Plain words:** git is a time machine for the folder; GitHub is a safe copy somewhere else.
- **Why:** one dead laptop should never end the brain.

## 18. Keeping it true: checker, confirm queue, audit
- **Technical:** systems/simonides-checks.py counts and checks links and labels by script; systems/confirm-queue.md gathers every #provisional guess; the tidy runs a full audit of every note once a month and lists questions only I can answer.
- **Plain words:** a calculator instead of counting by eye, a list of guesses to confirm, and a monthly read of everything.
- **Why:** counting by reading gives a different total each time; a script gives the same one. A brain that grows every day also drifts, so it gets checked every day and read in full every month.

## 19. Finding things at scale
- **Technical:** today, the index and overview pages. As it grows: sub-indexes (an index of indexes). Much larger: embeddings (vector search), which turn each note into numbers that capture its meaning, built on top of the same files and rebuildable at any time.
- **Plain words:** first a contents page, then sub-catalogues, then a librarian who understands what I mean, without changing a single book.
- **Why:** it stays fast as it grows, and nothing built today is thrown away.

## 20. Why a folder of files beats an app or a database
- **Technical:** reading files directly is faster, cheaper and more accurate than going through a web app, and plain files survive any change of tool. Git adds history and a cloud copy without changing what they are.
- **Plain words:** the AI reading my own paper beats it logging into someone else's website every time.
- **Why:** connectors for actions; the brain stays a folder of files I own.

## The one-sentence summary
The brain is lasting plain files (the warehouse); the index, rules and skills are the librarian; the AI is a brilliant but forgetful reader with a small desk; everything else exists to put exactly the right pages on that desk at the right moment, in a way that outlives any one model.
