# UXR AI Infrastructure Starter

A portable working kit for UX researchers and research teams, created by GraspingAI for the UXR Institute course **Beyond Prompting: Building AI Infrastructure for UX Research**.

Use it to develop research practices that you can maintain, evaluate and carry between tools and teams.

## Start here

**You do not need a GitHub account, programming experience or a particular AI tool.**

- Want to build something for your own practice? Choose a template below.
- Want to see how the pieces fit together? Read the [fictional Cyberdyne worked example](worked-example/README.md).
- Want everything? On the repository page, select the version you want, then **Code → Download ZIP**. Unzip the folder on your computer. You can open the Markdown (.md) files in a text editor, copy their contents into your approved document system, or use them with an approved AI tool.

Start with one recurring research problem. You do not need to complete all seven templates.

## Your working kit

| Piece | Use it when you need to… |
| --- | --- |
| [01 — Research operating principle](templates/kit/01-operating-principle.md) | Decide what an AI-generated claim needs before it can travel. |
| [02 — Context file](templates/kit/02-context-file.md) | Make relevant research context reusable. |
| [03 — Reusable workflow](templates/kit/03-workflow.md) | Repeat a task and test changes to how it works. |
| [04 — Research planning brief](templates/kit/04-planning.md) | Clarify a decision before selecting a research method. |
| [05 — Research AI test and reuse spec](templates/kit/05-research-reuse.md) | Evaluate an assistant that draws on existing research. |
| [06 — Synthetic research use spec](templates/kit/06-simulation.md) | Define what generated research material can responsibly do. |
| [07 — Research AI strategy](templates/kit/07-strategy.md) | Connect the pieces to a practical strategy and first 30 days. |

## Two kits, different jobs

Your personal kit contains your own research context, workflows, decisions and strategy. Keep it private or share only through approved organizational channels. This shared starter contains blank templates and fictional examples you can adapt.

## Make it yours, safely

Keep your personal working kit in a location approved by your organization. This public repository contains fictional examples and blank templates. Never upload confidential research, participant information, employer material or credentials here or to a public fork.

The templates are starting points. Adapt them to your needs, record what you change, and revisit them when the research context or workflow changes.

## How this kit has evolved

The original Cohort 1 starter focused on research memory. The Cohort 2 update extends it to seven connected practices. See the [change history](CHANGELOG.md). Earlier examples and their history remain available.

If you are curious about version control, the [GitHub-lite guide](docs/github-lite.md) explains branches, commits, differences and review. You can use the kit without learning any of these first.

## Original research-memory starter

The course uses four practical jobs for research memory:

- **Find** — Can the next researcher get to the right or current thing?
- **Understand** — Can they see what it is, where it came from, and what state it is in?
- **Reuse** — Can they tell what can carry forward, and how?
- **Maintain** — Can someone update, supersede, or retire it without creating confusion?

A useful memory system does not decide whether an artifact is warranted. It makes the conditions for judgment visible.

## What was in the original starter?

```text
uxr-ai-infrastructure-starter/
├── context/
│   └── project-context.md
├── sources/
│   └── source-index.md
├── workflows/
│   └── synthesis-workflow.md
├── templates/
│   ├── research-memory-blueprint.md
│   └── research-readout.md
├── decisions/
│   └── decision-log.md
├── archive/
│   └── README.md
└── docs/
    └── github-lite.md
```

The example organization is **Cyberdyne Systems**, a fictional course case. The files are synthetic and exist only to demonstrate infrastructure patterns.

## Using the original example

You do not need Git or GitHub to use the underlying ideas in this repository. The same principles can be implemented in Google Drive, Docs, Sheets, Notion, a research repository, or another system your organization already uses.

If you *do* use GitHub, this repository is also a small example of versioned research infrastructure. You can inspect the commit history, compare changes, create a branch, or use the repository as a starting point for your own fictional practice environment.

### The basic versioning model

- **Main** — the shared version currently designated for normal use.
- **Branch** — a safe line of change that does not disturb the current shared version.
- **Commit** — a meaningful checkpoint with a short explanation of what changed and why.
- **Diff** — the exact change between versions.
- **Review / merge** — the decision to incorporate a proposed change into the shared version.

The point is not Git itself. The point is to make consequential changes visible, reviewable, and reversible.

If you want the non-scary version first, read [`docs/github-lite.md`](docs/github-lite.md). Pull request [#1](https://github.com/GraspingAI/uxr-ai-infrastructure-starter/pull/1) is an intentionally small live example of **branch → commit → diff → review → merge**.

## How to use this starter

1. Browse the repository before changing anything.
2. Choose the smallest scope you actually need: a recurring workflow, a research project, a team library, or another bounded system.
3. Keep only the structure that helps people **find, understand, reuse, and maintain** the work.
4. Make state, provenance, permitted use, and ownership visible where they affect how an artifact should be handled.
5. Use the lightest versioning system that preserves the history and accountability your workflow needs.

If you want to design your own structure first, start with [`templates/research-memory-blueprint.md`](templates/research-memory-blueprint.md).

## Public-repository safety boundary

**Do not put confidential or identifying research material into a public copy of this repository.**

That includes participant data, raw notes or transcripts, client information, employer-confidential material, internal product plans, proprietary prompts or workflows, credentials, or other protected information.

If you want to experiment publicly, use the supplied fictional material or your own synthetic examples. If you translate the structure into real work, use only systems and access controls approved by your organization.

## What this is trying to model

A useful research-memory system should make it possible for someone to answer questions such as:

- What is this artifact?
- What role does it play: source, AI output, reviewed finding, decision record, or something else?
- What state is it in: current, draft / experimental, or superseded?
- Where did it come from, who or what produced it, and what review happened?
- Who owns it?
- What am I permitted to do with it: view, share, reuse, or put into an AI system?
- What changed?
- Which version should be used now?
- What has been superseded?
- What links preserve the path from source → AI output → review → finding → decision?

The exact folder names matter less than whether the system preserves those relationships.

## License

Except where otherwise noted, the original educational material in this repository is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You may share and adapt it, including commercially, with appropriate attribution and an indication of changes.

Suggested attribution: **“UXR AI Infrastructure Starter by GraspingAI, licensed CC BY 4.0.”**

See `LICENSE` for details.

The GraspingAI name, logos, and other trademarks are not licensed for reuse by the Creative Commons license.

---

Built by [GraspingAI](https://www.graspingai.com/) as a public learning resource. The repository will evolve as the course develops.
