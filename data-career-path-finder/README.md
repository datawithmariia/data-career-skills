# Data career path finder

A Claude skill that helps you find which data career path fits you, with a short, honest recommendation.

It interviews you about what gives you energy *and* what you can prove (with real examples, not self-ratings), then maps that to data paths: BI and analytics, engineering, science/ML, governance, security, architecture, leadership, teaching and pre-sales.

You get a one-page report:
- your top 2 paths, with the reasons in your own examples
- one growth bet, with the first learning steps and a certification
- one trap to watch (good at it, but draining)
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
> Help me find my data career path.

## Privacy
Your answers stay in your own chat. Nothing is sent to me or stored anywhere else. The skill runs inside your AI chat, so your answers are processed by that chat's provider (Anthropic, if you use Claude), like anything else you write there.

## Credits
Inspired by Ahmed Osama's [cv-builder](https://github.com/ahmedosama181/cv-builder). Once you know your target role and want a polished, ATS-friendly CV, use his.

## About
Made by Mariia Samsonova ([@datawithmariia](https://www.linkedin.com/in/mariiasamsonova/)). I post about data and AI on LinkedIn, X, Instagram and Threads.

Feedback and ideas are welcome: open an issue.

Licence: MIT
