# AGENTS.md — project conventions

## Project
- Name: Pinkstring demo
- Stack: one static HTML page with plain CSS and JavaScript. No libraries, no build step.
- Repo: github.com/Cheezahh/pinkstring-demo (public)
- Live: https://cheezahh.github.io/pinkstring-demo/ (GitHub Pages, `main` branch, `/docs` folder)

## Commands
- Run: open `docs/index.html` in a browser
- Test: the self-checks at the end of the script run on load and print to the browser console if one fails

## Code conventions
- Keep it one self-contained file. Only the Google Fonts stylesheet loads from outside, added by script so it can't delay the page.
- Escape typed text with `esc()` before it goes into HTML.
- Sample dates follow the real date. The demo clock is fixed at 10:40 a.m., and the shop is closed on Tuesdays.

## Workflow
- Read tasks/todo.md before starting work
- Update tasks/status.md after each session
- Log decisions in tasks/decisions.md
- Work on a branch and check the page at 375px and 1440px before merging: a push to `main` goes live

## Do NOT
- Put anything private here. This repo is public: no real shops, customers, prices, sales plans or contact details.
- Save or send what a visitor types
- Suggest the demo reads messages by itself. Staff type the order in, or the customer sends it from the order page.
- Install packages without documenting in tasks/decisions.md

## Lessons
<!-- added by /kc-workflow:reflect -->
