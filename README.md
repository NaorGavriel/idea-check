# idea-check

**A Claude Code plugin that researches your tech project idea and gives you an evidence-backed verdict on whether to build it.**


> **Note:** I built this 1-day project for fun, and to experiment with Claude Code subagents: how to split one job across several agents, keep them neutral and isolated from each other, and test them one stage at a time. It isn't a polished product, and it may change or break without notice.


```text
/idea-check:check a Slack bot that summarizes daily standups for small remote teams
```

It runs a team of subagents. A researcher searches the web for competitors and existing tools, and for a business idea it also checks pricing and cost to serve. An advocate and a critic then argue the case, and a judge rules: **Build**, **Build with conditions**, **Use an existing tool**, **Don't build**, or **Need more info**.

## Requirements

- Claude Code
- The **WebSearch** tool.
- Access to **Sonnet** and **Opus**.

## Install

idea-check is a Claude Code plugin. In Claude Code, run:

```text
/plugin marketplace add NaorGavriel/idea-check
/plugin install idea-check@idea-check
```

To get a newer version, run `/plugin marketplace update idea-check`. To remove it, run `/plugin uninstall idea-check@idea-check`.

## Usage

```text
/idea-check:check <your idea>
```
or 
```text
/idea-check:check --quick <your idea>
```


Describe the idea in your own words. Saying who it's for, what you want from it (side income, a job, learning, your own use) and what you already know how to build means fewer questions. It asks at most 4, in one round, and only when the answer could change the verdict.

**Business vs. personal.** A business idea is anything you'll host or release for other people, so it gets market, competitor and pricing research. A personal project is just for you, so it skips the market and looks at existing tools you could use, the hard parts and build effort. If it's not clear which yours is, it asks.

**Judged against your goal.** The same idea can be right for one goal and wrong for another. A to-do app is fine for learning React, but gets **Don't build** if the goal is landing an AI engineer job, along with a project that fits better. If you don't say what you want from the project, it asks.

**Cost.** The orchestrator runs on your session model, the researchers, advocate and critic on Sonnet, and the judge on Opus. Most of the cost is the orchestrator, so in an Opus session run `/model sonnet` first. A light run costs less again.

### Flags

| Flag | Effect |
|---|---|
| `--quick` | Skip the intake questions (gaps become stated assumptions) and do a light run |
| `--full` | Run the advocate and critic even when a light run would apply, including with `--quick` |
| `--light` | Always do a light run, whatever the idea |

A **light run** skips the advocate and critic, and the judge rules straight from the Fact Sheet. Low-stakes personal projects that you're building for your own use or for fun get a light run by default.

## How it works

```mermaid
flowchart LR
    A["/idea-check:check &lt;idea&gt;"] --> O[Orchestrator]
    O -->|Brief| S["Specialist(s)<br/>b2b-saas · consumer · devtools · personal"]
    S -->|Fact Sheet| ADV[Advocate]
    S -->|Fact Sheet| CRI[Critic]
    ADV --> J[Judge]
    CRI --> J
    J --> R[Report]
```

| Stage | What it does | Output |
|---|---|---|
| **Orchestrator** | Works out the mode, business (public, for other people) or personal (just for you), and for a business the product type. Asks up to 4 quick questions in one round, only if they'd change the verdict. | Brief |
| **Specialists** | One or two researchers, picked by product type. An idea that spans two types gets both, and their Fact Sheets are merged. Each gets your own words (not the Brief) and plans its own research. | Neutral Fact Sheet: competitors, pricing and cost to serve (business only), feasibility, benchmarks for this type, sources |
| **Advocate / Critic** | Argue for and against building it, in parallel. Neither sees the other's case. Skipped on a light run. | Case for, case against |
| **Judge** | Checks every claim's evidence and rules on disagreements. Has no web access. | Verdict on a path, conditions, pricing, confidence |
| **Report** | Puts it together for you. | Verdict, competitor table, pricing, build effort, case for and against, cruxes, sources |

The Brief and Fact Sheet are saved to a run folder, and the later agents read them from there instead of having them retyped into each prompt.

### Why it's built this way

- **Specialists, not a checklist:** each product type has a researcher that knows what matters there, like seat pricing for B2B SaaS or retention for consumer apps.
- **Neutral research:** specialists get your own words, not the orchestrator's reading of them, and must look for upsides as hard as downsides.
- **One shared Fact Sheet:** both sides argue from the same evidence, including typical numbers for this product type, so neither can cherry-pick.
- **Isolated debate:** the advocate and critic never see each other's case, so they reason independently instead of rebutting.
- **Tagged claims:** every claim names its source, and the judge weighs stronger sources first and drops untagged claims.
- **A judge without web access:** it rules only on what was argued, and can't add facts of its own.
- **A verdict, not a plan:** no step-by-step plan that makes building look easier than the evidence says. If the verdict depends on something, the judge names it as a checkable condition.

## Privacy and safety

- **Your idea goes into web searches.** The researchers, advocate and critic turn your idea into search queries, which are sent to the search provider. Don't run an idea you need to keep confidential.
- **Run files stay on your machine.** Each run's Brief and Fact Sheet are saved in the plugin's data folder, under `~/.claude/plugins/data/`, in a `runs/<date>-<idea>/` folder. They never go into your project, so they can't end up in your git history. Plugin updates keep them, and you can delete them whenever you like.
- **Subagents have minimal tools.** The researchers, advocate and critic can only read files and run web searches. They can't fetch web pages, run shell commands or write files. The judge can only read files. Only the orchestrator, which runs in your own session with your permissions, writes the run files.
- **Search results are treated as data.** Every agent that searches is told to ignore instructions that appear in search results, and not to take a company's claims about itself as fact without an independent source.

## Development

To try out your changes, start Claude Code with the plugin loaded straight from your clone:

```bash
git clone https://github.com/NaorGavriel/idea-check.git
claude --plugin-dir ./idea-check
```

The agents live in `agents/`, and the orchestrator (`SKILL.md`) and the shared research rules (`research-rules.md`) live in `skills/check/`. Inside the plugin, every agent's name starts with `idea-check:`, for example `idea-check:judge`.

After editing a file, run `/reload-plugins`. To check the manifests, run `claude plugin validate .` from the repo root.

### Debugging flags

These stop the pipeline after one stage and show that stage's output unedited. They're useful when you're changing the prompts.

| Flag | Stops after | Shows |
|---|---|---|
| `--intake-only` | Intake | Notes, gap list, rule applied, Brief |
| `--research-only` | Research | Brief, Research packet, specialist choice, Fact Sheet |
| `--debate-only` | Advocate and critic | Both cases |
| `--judge-only` | Judge | The Judgment |

`--debate-only` and `--judge-only` reuse the earlier stages' output from the same conversation, so you can rerun one agent without paying for the research again.

### Adding a specialist

1. Copy one of the `agents/researcher-*.md` files and rename it. Set `name:` in its frontmatter to the new file name without `.md`.
2. Rewrite `description:` in the frontmatter to say which product type the specialist covers.
3. Rewrite the four type-specific parts: *What you know to look for*, *Key numbers*, *Benchmarks for "How this type is judged"*, and *Balanced signals*. Keep both signal lists the same length.
4. Leave the shared rules in [`research-rules.md`](skills/check/research-rules.md).
5. In [`skills/check/SKILL.md`](skills/check/SKILL.md), add the type to the **Type** list in Step 1 and add `idea-check:<name>` to the routing in Step 5.

## Disclaimer

This is a thinking tool, not professional advice. The verdict comes from language models working from web search results, so it can be wrong. Market data and competitor prices change quickly, so check the sources before you rely on them.
