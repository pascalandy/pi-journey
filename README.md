# Pi Journey

A Pi extension for work that takes several stops. Chat with your Pi agent as usual. When the plan is settled, start a journey: one coordinator carries it through owned workers, checks, and reviews, publishes PRs, and stops with a named reason whenever something needs you. A journey never merges.

## The implement journey

`/journey implement` turns a plan from your conversation, or from an issue, into reviewed PRs. Think of it as an assembly line you start and finish. You decide twice, when you approve the plan and when you authorize the merge. In between, each unit is written, committed, checked, and read by two reviewers, one of them independent, and any station can send it back to repair or stop the line with a reason.

```mermaid
flowchart LR
    chat(["Chat with the Pi agent"]) --> approve{{"You approve<br/>the plan"}}
    approve --> units["Each unit: work, commit, checks,<br/>second pass, independent review"]
    units -. "repair until clean" .-> units
    units --> prs(["PRs open,<br/>one or a stack"])
    prs --> ship{{"just signoff,<br/>then you merge"}}
```

Read [the implement journey](docs/implement-journey.md) for the full walkthrough: who acts at each step, the two reviews, every gate, stacked PRs, and what happens when a journey stops. [plan.html](plan.html) holds the design and acceptance contract, and [the implementation guide](docs/journeys-guides/implementation-v1-1.md) is the manual process the journey recreates.

## Try it

Use Linux or macOS with Node.js 24+, pnpm, Pi 0.99.1, and Git. For your first run, pick a disposable GitHub project where you can push a branch and open a PR. Approval can lead to real edits, commits, and GitHub writes.

### Before you approve a plan

- Start Pi at the root of the target checkout. Use one coordinator per checkout.
- Use a clean working tree. `git status --short --untracked-files=all` should print nothing.
- Check `git remote get-url origin`. Use a GitHub URL in the form `https://github.com/OWNER/REPO.git` or `git@github.com:OWNER/REPO.git`. The authenticated GitHub CLI must resolve it to the same repository.
- Start at the current commit of the remote [base branch](#configuration) (`main` by default). Journey fetches that branch and compares it with `HEAD`.
- Select a Pi model from a built-in provider or `models.json`. The worker starts a separate session, so the model and its authentication must be available outside the current Pi session.
- Use a signed-in Codex CLI that supports the [read-only review protocol](src/runner.ts). Make sure the three [configured skill files](#configuration) are readable before you start.

The [preflight step](docs/implement-journey.md#step-by-step) runs after approval. If it blocks, use `/journey status` to see why.

### Load the extension

In the Pi Journey checkout, install the dependencies and save the path to the extension.

```sh
pnpm install --frozen-lockfile
extension="$PWD/src/index.ts"
```

In the same terminal, change to the root of your disposable project. Replace the example path with your own.

```sh
cd /path/to/your/repository && pi -e "$extension"
```

Type `/journey` to open the picker. Loading the extension leaves your installed Pi settings unchanged.

## Commands

Type `/journey` to open the picker, or name the mode directly. Tab completes the names.

| Command | Behavior |
| --- | --- |
| `/journey implement` | Draft a plan from the conversation, then open the approval dialog |
| `/journey implement <note or issue>` | Draft the plan from that source, such as `#42` |
| `/journey implement <digest>` | Open the approval dialog for a plan already recorded in this branch |
| `/journey implement <digest> --allow-checks` | Approve that plan without a dialog, for RPC and scripts |
| `/journey ping` | Placeholder mode: the Pi agent answers ping |
| `/journey status` | Show the phase, the plan digest, and any blocker |
| `/journey stop` | Stop drafting, or cancel owned work and release the repository |
| `/journey resume [--accept-edits]` | Continue an unfinished run; optionally accept recovered edits |
| `/journey retire` | Retire an unfinished run, keeping its files, branches, PRs, and history |

## Configuration

Put overrides in the target repository's `.pi/journey.json`. Approval snapshots them into the run, and unknown keys are rejected.

```json
{
  "baseBranch": "main",
  "secondPassSkill": "/absolute/path/to/2nd-pass/SKILL.md",
  "impactsSkill": "/absolute/path/to/blast-radius/SKILL.md",
  "retrospectiveSkill": "/absolute/path/to/pa-retro/SKILL.md",
  "reviewerModel": "gpt-6.1-sol",
  "reviewerEffort": "xhigh",
  "maxRepairRounds": 3
}
```

The skills default to `~/.codex/skills/`. See [ConfigSchema](src/contracts.ts) for every key and its bounds.

## Safety

Workers edit only approved paths through scoped file tools and have no shell, Git, or GitHub access. External edits are preserved, never overwritten. Approving checks trusts the code they run. The journal stays in the checkout's Git directory at `pi-journey/`, one process lease owns a checkout, and recovery reconciles Git and GitHub before it retries anything. The extension never resets, deletes data, force-pushes, or merges.

## Develop

Run `just install` once per clone to install dependencies and the lefthook hooks: gitleaks and Biome before each commit, and `just check` before each push. `just check` runs strict TypeScript, the behavioral tests, Biome, the build, an isolated Pi load, and the tests of the ship scripts. GitHub Actions runs it only when started by hand with `gh workflow run ci.yml --ref <branch>`.

A PR merges into `main` only with a green `signoff` status on its head. Push, then run `just signoff`. `just merge` signs off the PR head and merges exactly that commit. It pins the head but not the destination or `main`, so leave the PR and `main` untouched while it runs; [#15](https://github.com/pascalandy/pi-journey/issues/15) tracks closing that window. Both scripts come from pascalandy-blog-paper and need `uv`, `gitleaks`, and the `gh signoff` extension.
