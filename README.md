# hackathon-judge

Get a hackathon judge's first impression, a score out of 100, and three fixes you can ship before the deadline.

[See a sample report](#example-report) · [Read the rubric](SKILL.md) · [View all six reactions](references/judge-reactions.md)

## Install and try it

You'll need Node.js, npm, Git, and a coding agent that supports [Agent Skills](https://agentskills.io/specification) (Codex, Claude Code, Antigravity, Gemini CLI, etc.).

Run this inside the project you want to review:

```sh
npx skills add Tanmay-Srivastavaa/hackathon-judge
```

> **Windows PowerShell note:** If `npx` is blocked by execution policy, run `npx.cmd skills add Tanmay-Srivastavaa/hackathon-judge` instead.

Follow the prompts to select your agent, open a fresh chat in that project, and try one of these:

- `Judge my hackathon project. We have 45 minutes before submission. What's the first thing you'd fix?`
- `Audit my repo and tell me what's stopping me from winning.`
- `Roast my repo and check if my project is launch-ready.`

**CI note.** Before using experimental sync or lockfile flags in CI, verify their current syntax in the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) and check `npx skills --help` for your runner's version.

## What the judge checks

| Review area | Points | The judge asks |
| --- | ---: | --- |
| Repo Hygiene & Setup | 20 | Can a teammate start from a clean checkout? |
| [Security & Secrets](references/security-red-flags.md) | 25 | Are credentials private and sensitive actions protected? |
| [README & Storytelling](references/readme-blueprint.md) | 25 | Can I understand the pitch and find proof in 90 seconds? |
| Demo & Edge-Case Readiness | 30 | What will I see when the network stalls or the input is empty? |

The agent reads project files, scores 20 checks, and picks one of six ASCII reactions. Every roast comes with a rescue. A critical blocker can hold up submission at any score.

**Read-only by design.** The agent reports in chat, redacts suspected secrets, and leaves project files alone. It skips builds, tests, and live requests—rehearse your deployed demo separately to confirm runtime behavior.

## Example report

An illustrative review of a campus lost-and-found app follows.

```text
      _____
     /_____\
     | ^ ^ |   VALID
     |_\_/_|   [ 75 - 89  ]
    /| \ / |\
   / |  V  | \
     | /#\ |
```

The happy path has main-character energy. Give the empty state a sample to load.

### Judge's Scoreboard

| Category | Score | Evidence |
| --- | ---: | --- |
| Repo Hygiene & Setup | 17/20 | Lockfile present. The example config omits the upload limit. |
| Security & Secrets | 25/25 | Server checks ownership and upload type. The client uses public config only. |
| README & Storytelling | 17/25 | Strong hook, demo clip, and flow diagram. Stale launch command and no roadmap. |
| Demo & Edge-Case Readiness | 20/30 | Sample data and reset are ready. Empty results and offline fallback need work. |
| **Total** | **79/100** | **Valid** · Static review only. Hold submission until the launch command is fixed. |

### Blunt 90-Second First Impression

I get the pitch in one scroll and the clip shows a student finding a lost backpack.
The setup guide booked a meeting with a nonexistent script, so swap in `npm run dev`.
Then show me what happens when the search finds nothing.

### Critical Blockers

**`README.md:28`** — The documented `npm start` has no matching script in `package.json:6`. Replace it with `npm run dev` and confirm the search screen opens from a fresh checkout.

### 3 High-ROI 15-Minute Polish Wins

1. In `src/Search.tsx`, add a “Try backpack” button when results are empty so judges can recover in one click.
2. In `.env.example`, document the default upload limit so volunteers can pick a suitable photo.
3. In `README.md`, state that the demo covers one campus and name the next milestone so judges know what's real.

## License

[MIT](LICENSE) © 2026 Tanmay Srivastava.
