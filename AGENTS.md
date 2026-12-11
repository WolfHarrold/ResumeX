# AGENTS.md: ResumeX

This file tells AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI and others) how to work on this repo. People read README.md. Format: https://agents.md

## Project Overview

ResumeX is a resume generator page for job seekers. It is one self-contained HTML file with resume layouts, download and print, and a link to Jobs and Skills Australia.

## Files

- `index.html`: the full app.
- `favicon-32x32.png`: the tab icon.

## Build And Test

- There is no build step and no test suite.
- Open `index.html` in a browser. Make a resume for a made-up person. Test each layout, download and print.
- Check the page at phone width (390 px) and desktop width (1280 px). Make sure that the console shows no errors.

## Repo Rules

- Resume data stays on the device. Do not add a server or any call that sends resume data out.
- Sample resumes use made-up people only.
- Davi's resumex-resume-builder Claude skill makes the A4 Word version. If you change the resume sections here, tell Davi, so that he can update the skill.
- Planned: a revamp with the Phosphor finish. Do not start it unless Davi asks.

## Rules For Every Agent

- **Owner:** Davi Da Silva, Recruiter, The Salvation Army Employment Plus, Gippsland. He is a beginner coder. After each change, explain what you did in short, plain steps.
- **Participant data:** Never put real job seeker, employer contact or case data in code, sample data, tests, screenshots or commits. Use made-up data only, for example "Participant A" and "Sample Employer Pty Ltd".
- **Data stays on the device:** Do not add a server, analytics, tracking or any call that sends user data out.
- **Writing:** Write screen text in ASD-100 work style: Simplified Technical English (Practical mode), Australian spelling and the Australian Government Style Manual. Use Title Case for titles. Use English only.
- **Access:** Meet WCAG 2.1 AA (HCD-100). Make each page work on a phone first. Keep text contrast at 4.5:1 or more and touch targets at 44 px or more. Keep a visible keyboard focus.
- **Brand:** Do not add Salvation Army or Employment Plus logos unless Davi supplies them. Do not copy code, screens or branding from government systems.
- **Secrets:** Never write an API key, password or token in a file or a commit.
- **Scope:** Change only what the task needs. Ask Davi before you delete a file, add a dependency or rename the repo.
- **Commands:** You can run the commands in "Build And Test". Do not run deploy commands.

## Commits And Pull Requests

- Work on a new branch. Open a pull request. Davi reviews and merges it.
- Write a short commit message that says what changed and why.
- Do the checks in "Build And Test" before you commit.

## About This File

- This file is the master set of agent rules for this repo. If a CLAUDE.md file exists, it only imports this file.
- When a rule changes, update this file in the same pull request.
- If a sub-folder needs different rules, add an AGENTS.md file in that folder. The nearest file wins.
