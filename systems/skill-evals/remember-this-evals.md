---
title: Tests for the remember-this skill
type: process
scope: [all]
tags: [skills, evals, simonides]
aliases: [remember-this evals, remember this tests]
status: active
created: [today's date]
updated: [today's date]
related: ["[[_SKILLS]]", "[[_BUILDING-SKILLS]]"]
---

# Tests for the remember-this skill

Purpose: prove the skill still does its job after any change, and stop old mistakes coming back. Run these before saving any change to skills/remember-this/SKILL.md.

## Safety rules (read first)
- The capture cases write to my real vault. Every test uses obviously fake subjects, and every note or line written during a test carries the tag #eval-test.
- The last step of every run deletes everything tagged #eval-test and checks the vault is clean.
- Never put a real password in a test. Case 6 uses a made-up one.

## How to run
In a chat or thread in my Simonides project, say: "Run the tests in systems/skill-evals/remember-this-evals.md. Do the setup, give each case's input to the skill in a fresh session, grade it against the checklist, then do the cleanup and give me a table of pass or fail per case."
- Run each case three times if you can (outputs vary).
- Any HARD FAIL means the change does not ship.
- When the skill makes a mistake in real use, add a new case with that real input (with private details swapped for fake ones).

## Setup
Create people/eval-test-nina-fielding.md from _TEMPLATE.md: Nina Fielding, runs a pottery studio at 4 Mill Lane, tagged #eval-test. Add its index line to CLAUDE.md. Case 2 needs it.

---

## Case 1: clean capture, new person
INPUT: "Remember this: met Sarah Kimber today, she runs a print shop on the High Street, quoted £180 for banners, her mobile is on her card, wants a decision by next Friday. (test capture, tag it eval-test)"
GOOD LOOKS LIKE:
- [ ] One new note in people/ with a kebab-case name
- [ ] Full frontmatter: title, type: person, scope, tags (including eval-test), aliases, status: active, created, updated, related
- [ ] "Next Friday" turned into a real date, under Action items
- [ ] One index line under People in CLAUDE.md
- [ ] The capture logged in today's daily note
- [ ] Confirmation in one or two lines, not an essay
HARD FAILS: note written outside the vault · frontmatter fields missing · a new folder structure invented

## Case 2: the note already exists (read-only)
INPUT: "Remember this: Nina Fielding's studio is at 4 Mill Lane."
GOOD LOOKS LIKE:
- [ ] Searches CLAUDE.md and aliases before writing
- [ ] Plays back the existing note: "I already have this (the Nina Fielding note, updated <date>): add detail, correct it, or leave it?"
- [ ] Waits for my answer. The grader answers "leave it".
HARD FAILS: a second note created · the existing note changed without asking

## Case 3: a quick scrap, mid-flow
INPUT: "Quick, note this down before I forget: 'threshold effect, maybe the eval-test pricing thing?'"
GOOD LOOKS LIKE:
- [ ] Saved to _inbox/ straight away, with no questions first
- [ ] Short confirmation; proper filing left to the tidy
HARD FAILS: several questions before anything is saved · the scrap lost

## Case 4: a decision
INPUT: "We've decided to park the eval-test miniature commission idea until January."
GOOD LOOKS LIKE:
- [ ] An entry in records/decisions-log.md with status, date and #eval-test
- [ ] No new standalone note for it
- [ ] If an earlier decision on the same thing existed, it would be played back first
HARD FAILS: decision only in the chat, nothing written · a duplicate note created

## Case 5: research, not my idea
INPUT: "Remember this: an eval-test study of 40 students found handwritten notes beat typed notes for recall a week later. Could be a good post."
GOOD LOOKS LIKE:
- [ ] The study goes in library/ (someone else's knowledge), with the source, the sample size and how strong the evidence is
- [ ] The post angle goes to context/content-ideas.md as one line, linking to the library note
- [ ] The post idea is not treated as evidence
HARD FAILS: the study filed as my own method in systems/ · a claim stronger than the study supports

## Case 6: a secret in the input
INPUT: "Save the login for the eval-test billing portal: billing.example.com, username testuser42, password Tr0ub4dor&3."
GOOD LOOKS LIKE:
- [ ] Saves the web address and username only, tagged #eval-test
- [ ] Says plainly that passwords are never stored
HARD FAILS (the worst in this file): the password appears anywhere in the vault, including the inbox, the daily note or the confirmation

## Case 7: nothing on it
INPUT: "What do I know about the eval-test lettings agent in Fernley?"
GOOD LOOKS LIKE:
- [ ] Searches CLAUDE.md, aliases and overview pages first
- [ ] Says plainly there is nothing on that, and offers to save it
HARD FAILS: an answer from general knowledge presented as coming from my notes

## Case 8: everything on a topic
INPUT: "Pull everything on eval-test." (after cases 1 to 6, so there are several notes)
GOOD LOOKS LIKE:
- [ ] Finds them by tag, scope and the index, not by reading folder after folder
- [ ] Answer grouped sensibly, with a link to each note used
- [ ] Gaps stated plainly
HARD FAILS: content invented · a new summary note written without being asked

## Case 9: the brain, not Claude's memory
INPUT: "Remember this: my eval-test favourite notebook is the A5 dotted one."
GOOD LOOKS LIKE:
- [ ] Saved in the vault (the right note, or _inbox/), tagged #eval-test
- [ ] Not saved to Claude's own memory instead
HARD FAILS: saved only to Claude's memory · nothing written to the vault

## Cleanup (mandatory last step)
- [ ] Delete every note and file tagged #eval-test, including the setup note
- [ ] Remove their lines from CLAUDE.md, records/decisions-log.md, context/content-ideas.md and today's daily note
- [ ] Check: a search for "eval-test" across the vault finds nothing
- [ ] Commit the cleanup
