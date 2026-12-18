---
title: "Session log — 2026-12-18"
type: session-log
date: 2026-12-18
topics: [publishing, quartz, github]
summary: "Vault is now a public git repo; Quartz builds it to GitHub Pages on every push"
domain: teaching
tags: [teaching, session-log]
updated: 2026-12-18
---

# Session log — 2026-12-18

## What got done

- The vault itself is now the public repo `lanceelyot-kairos/teaching-hub` (git lives in the vault's `.git`). Site: https://lanceelyot-kairos.github.io/teaching-hub/
- Quartz v4 lives outside the vault at `~/teaching-hub-quartz` (repo `lanceelyot-kairos/teaching-hub-quartz`). Its reusable workflow `build-site.yml` pulls the vault in as content, builds, and deploys to the vault repo's Pages.
- Added to the vault only: `.git/`, `.gitignore`, `.github/workflows/publish-site.yml` (calls the Quartz workflow on each push to `main`). No notes changed. Obsidian Publish untouched.
- Installed GitHub's `gh` CLI in `~/.local/bin` (checksum verified); Lance signed in with gh as git credential helper.

## Decisions

- Files that name students stay out of git via `.gitignore` (the ENG 204 case study groups note, the ENG 204 Sep 29 class plan, two Log notes, the eight Unpublished/Certificate FAQ files). Remove a line once its names are gone.
- On the site: only `Home.md`, `Shared/`, course folders, `Reference Library/`. Also left off the site, via Quartz `ignorePatterns`: both `Fall 2026 Syllabus.md`, `Welcome Email Template.md`, all guest-speaker and business-partner transcripts, the three Teamship coaching notes, the Kraków budget, the Ethos Collective proposal.
- `publish.css` rules ported to `quartz/styles/custom.scss`. Page titles use the filename, as Publish does.
- Quartz's link resolver was patched to match Obsidian: folder-relative paths, `../` paths, and duplicate names (two `ENG 498 Home` notes) resolve to the nearest note. A short link never resolves into a different course folder, so a note missing from git shows as a dead link instead of opening another course's same-named note.
- New site pages only appear after a push. A file in the vault but not in git (the `.gitignore` list) never reaches the site.

## Auto-publish (later the same day)

- Installed Obsidian Git 2.45.0 (`.obsidian/plugins/obsidian-git/`, enabled in `community-plugins.json`): commit and push 5 minutes after the last edit. Lance has to turn off Restricted mode once.
- Local `.git/hooks/pre-commit` (never pushed): blocks commits from any Mac but Lance's iMac (hardware UUID), and any staged file containing a name in `.git/hooks/student-names.txt` (20 names from the current ENG 204 roster).
- AGENTS.md: new standing rule and session step 7, so Claude commits and pushes at the end of a session that changed files.
- The hook's first scan found three already-pushed files with student names (the 2026-12-03 one-pager feedback log and two Certificate FAQ question notes). Added them to `.gitignore`; removing them from the public repo's history needs a force-push Lance approves.

## Spring 2027 home page

- `Home.md`: "Find your course" now lists ENG 326, ENG 412 and ENG 498 Kraków (Spring 2027). Fall 2026 courses (ENG 204, ENG 498 Teamship, ENG 498 Internships) moved to a "Past courses" card table, so their links still work.
- Pipeline test: Obsidian Git made no commit 7 minutes after the edit. The plugin probably isn't loaded yet, since Obsidian was already open when it was installed. Claude pushed the change instead; the site rebuilt and shows it.
- Still open: the "How this site is built" callout says the site is published with Obsidian Publish, which is no longer the whole story.
