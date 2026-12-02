# Second Diff skills

The AI wrote the first diff. You write the second.

AI makes it easy to ship code you never really understood. These skills put the effort back, on purpose: you retype the change yourself, and you learn along the way. They work in any agent CLI that supports skills.

## Skills

| Skill | What it does | Start it with |
|---|---|---|
| `now-i-do-it` | Saves your uncommitted change, reverts it, and paces you to rebuild it by hand. Each chunk comes as three versions, one correct and two with a named trap. You pick one, type it yourself, and the skill checks it against the saved change. | `/now-i-do-it [junior \| teammate]` |
| `explain` | Explains one concept at a depth you pick: `five`, `junior` (default), `non-dev`, `teammate`. | `/explain teammate <topic>` |
| `teach-me` | Turns a resource (repo, path, web page, chat, topic) into a paced, step-by-step lesson. | `/teach-me <url or topic>` |
| `quiz-me` | A live multiple-choice quiz. Wrong picks get a hint, never the answer. | `/quiz-me <topic>` |
| `mentor-me` | A long-haul learning workspace in plain markdown, across many sessions. | `/mentor-me <skill you want to build>` |

All five start only when you call them by name: `/now-i-do-it` in most CLIs, or however your CLI invokes a skill.

**The AI never writes your code.** It explains, asks, hints and checks. You type every line. `now-i-do-it` only writes its own answer-key and session log under `.seconddiff/` in your repo, and adds that folder to `.gitignore`.

## Install

```bash
npx skills add seconddiff/skills -g
```

This uses the open [skills](https://skills.sh) installer, which supports Claude Code, Codex, Cursor, and many more. It asks which agents to install for. Pick them up front with `-a`, e.g. `-a claude-code`. Leave out `-g` to install into the current project only. Add `-s <skill>` to install one skill on its own.

Update with `npx skills update -g`, and remove with `npx skills remove -g` (leave out `-g` for a project install).

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/seconddiff/skills.git second-diff-skills
cd second-diff-skills
mkdir -p ~/.claude/skills
for d in skills/*/; do ln -s "$PWD/${d%/}" ~/.claude/skills/; done
```

For GitHub Copilot CLI use `~/.copilot/skills`. For CLIs that read `~/.agents/skills`, use that. Pull the repo to update.

</details>

### Requirements

- `git`, for `now-i-do-it`

## License

[MIT](LICENSE)
