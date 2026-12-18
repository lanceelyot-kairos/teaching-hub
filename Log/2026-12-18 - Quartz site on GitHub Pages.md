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
