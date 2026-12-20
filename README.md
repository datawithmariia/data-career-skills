# Claude skills by @datawithmariia

Skills I use every day with Claude, shared as general versions you can adapt. A skill is a folder with a `SKILL.md` file: plain instructions that Claude loads when the task fits.

| Skill | What it does |
|---|---|
| [data-career-path-finder](data-career-path-finder/) | A 15–20 minute interview that finds which data career path fits you and gives three actions for the next 90 days |
| [advisory-council](advisory-council/) | Stress-tests a decision with five advisors (skeptic, first-principles, growth, outsider, executor), a blind peer review and a verdict |

## Install
**Claude app (web or desktop):** download this repository as a ZIP and unzip it. Zip the folder of the skill you want, so the folder sits at the root of the ZIP. In Claude, go to **Customize → Skills**, click **Add** and upload it. Code execution must be on.

**Claude Code:** paste `Install the <skill-name> skill from https://github.com/datawithmariia/data-career-skills`, or copy the skill's folder into `~/.claude/skills/`.

**Any other AI chat:** copy the skill's `SKILL.md` into a new chat as your first message.

## Feedback
Ideas and fixes are welcome: open an issue.

Licence: MIT
