# Data career path finder

For data people deciding their next move, and for career switchers. A Claude skill that helps you choose whether to lead, go deeper or change lanes, with a short, honest recommendation.

- **Mid-level:** should you specialise, broaden or start leading?
- **Senior or lead:** expert track or people track? It asks about the scope you've owned, not basic tool questions. Staying and going deeper is a valid result.
- **Switching into data:** your previous field counts as evidence, and it looks for bridge roles where that knowledge is an advantage.

Just starting out? It works for you too: you get a first direction and the entry-level job to start with, for example junior data analyst on the way to BI lead.

## What it does
It interviews you about what gives you energy *and* what you can prove (with real examples, not self-ratings), then maps that to data paths: BI and analytics, data engineering, analytics engineering, AI engineering, data science/ML, governance, security, architecture, leadership, teaching (trainer, instructor, course creator, or teaching inside a data job) and pre-sales.

You get a one-page report:
- your top 2 paths, with the reasons in your own examples, and whether you'd move at the same level, sideways or with a step back
- one growth bet, with the first learning steps, built on the tools you know and the ones you want to use, and a way to prove it
- one trap to watch (good at it, but draining)
- what you'd give up on the top path
- three concrete actions for the next 90 days
- a quick check against current job-market trends (WEF Future of Jobs 2027, PwC 2026 AI Jobs Barometer)

The interview takes about 15–20 minutes. It replies in the language you write in, and you can switch languages at any time.

## Install

**Claude app (web or desktop)**
1. Download this repository as a ZIP (green **Code** button → **Download ZIP**) and unzip it.
2. Zip only the `data-career-path-finder` folder, so the folder sits at the root of the ZIP.
3. In Claude, go to **Customize → Skills** and click **Add**, then upload that ZIP. Code execution must be turned on in settings.

**Claude Code**
Paste this into Claude Code:
```text
Install the data-career-path-finder skill from https://github.com/datawithmariia/data-career-skills
```
Or copy the `data-career-path-finder` folder into `~/.claude/skills/`.

**Any other AI chat**
Open `data-career-path-finder/SKILL.md`, copy all of it into a new chat as your first message, and say "Let's start." It's plain instructions, so it works anywhere. It works best in Claude.

## Use
Start a new chat and type something like:
> I'm a senior BI analyst. Help me find my next move.

or
> I work in finance and want to switch into data. Which path fits me?

## Privacy
Your answers stay in your own chat. Nothing is sent to me or stored anywhere else. The skill runs inside your AI chat, so your answers are processed by that chat's provider (Anthropic, if you use Claude), like anything else you write there.

## Credits
Inspired by Ahmed Osama's [cv-builder](https://github.com/ahmedosama181/cv-builder). Once you know your target role and want a polished, ATS-friendly CV, use his.

## About
Made by Mariia Samsonova ([@datawithmariia](https://www.linkedin.com/in/mariiasamsonova/)). I post about data and AI on LinkedIn, X, Instagram and Threads.

Feedback and ideas are welcome: open an issue.

Licence: MIT
