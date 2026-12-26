# hackathon-judge

Get a hackathon judge's first impression, a score out of 100, and three fixes you can ship before the deadline.

[See a sample report](#example-report) · [Read the rubric](SKILL.md) · [View all six reactions](references/judge-reactions.md)

## Install and try it

You'll need Node.js, npm, Git, and a coding agent that supports [Agent Skills](https://agentskills.io/specification). Once this skill is published on GitHub, run the following command in the project you want to review.

```sh
npx skills add Tanmay-Srivastavaa/hackathon-judge
```

Follow the prompts to select your agent. Open the project in that agent and try this prompt.

> Judge my hackathon project. We have 45 minutes before submission. What's the first thing you'd fix?

To check discovery **before publishing**, run `npx skills add . --list` from the skill repository root. Look for `hackathon-judge` in the list.

**CI note.** Before using experimental sync or lockfile flags in CI, verify their current syntax and behavior in the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) and check `npx skills --help` for the version your runner uses.

## What the judge checks

| Review area | Points | The judge asks |
| --- | ---: | --- |
| Repo Hygiene & Setup | 20 | Can a teammate start from a clean checkout? |
| [Security & Secrets](references/security-red-flags.md) | 25 | Are credentials private and sensitive actions protected? |
| [README & Storytelling](references/readme-blueprint.md) | 25 | Can I understand the pitch and find proof in 90 seconds? |
| Demo & Edge-Case Readiness | 30 | What will I see when the network stalls or the input is empty? |

The agent reads project files, scores 20 checks, and picks one of six ASCII reactions. Every roast comes with a rescue. A critical blocker can hold up submission at any score.

The audit is read-only. The agent reports in chat, redacts suspected secrets, and leaves project files alone. It skips builds, tests, and live requests. Rehearse the demo separately to confirm runtime behavior.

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

## Publish from Windows and VS Code

These steps are for the maintainer publishing the **skill repository**. If the initial commit and `origin` are already configured, do steps 1, 2, and 6 only.

1. **Create the GitHub destination.** Sign in as `Tanmay-Srivastavaa` and [create a repository](https://github.com/new) named `hackathon-judge` if it doesn't exist. Choose Public for open-source distribution. Leave the README, license, and ignore file options unchecked so the remote starts empty.
2. **Open the right folder.** Install [Git for Windows](https://git-scm.com/download/win) if needed. In VS Code, choose **File → Open Folder** and select the `hackathon-judge` folder containing `SKILL.md`. Choose **Terminal → New Terminal** and use PowerShell.
3. **Initialize Git and review the files.** Run these commands one at a time. Check that only the seven intended files are staged and no private configuration is included.

   ```powershell
   git init
   git add .
   git status
   ```

4. **Save the first commit and name the branch.** If Git asks for an author identity, configure your own Git name and email, then retry the commit.

   ```powershell
   git commit -m "Add hackathon-judge Agent Skill and review guides"
   git branch -M main
   ```

5. **Connect your local copy to GitHub.** Run this once if `origin` is missing.

   ```powershell
   git remote add origin https://github.com/Tanmay-Srivastavaa/hackathon-judge.git
   ```

6. **Verify and push.** Check that the branch is `main` and `origin` points to the repository above before running the last command. Complete GitHub sign-in if prompted.

   ```powershell
   git status
   git remote -v
   git push -u origin main
   ```

   Refresh [the GitHub repository](https://github.com/Tanmay-Srivastavaa/hackathon-judge) and look for `SKILL.md` and `references/`. If Git reports conflicting remote history, stop and compare the commits before proceeding. Avoid force-pushing. See [GitHub's existing project guide](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github) for details.

## License

[MIT](LICENSE) © 2026 Tanmay Srivastava.
