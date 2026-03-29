# Income Opportunity Scorer

A Claude Code skill that evaluates business ideas and income opportunities using the structured scoring framework from *5 Day Weekend* by Nik Halik & Garrett Gunderson.

## What it does

Two instruments, used together:

- **Income Opportunity Score (IOS)** — 10 criteria rated 1–10. Answers: *is this worth pursuing at all?*
- **Passive Income Score (PIS)** — 6 criteria rated 1–5. Answers: *will it free up your time?*

## How it works

```mermaid
flowchart TD
    A([User describes idea or projects]) --> B{How many?}
    B -->|One idea| C{Mode?}
    B -->|Multiple| G[Batch / Portfolio mode]
    C -->|Quick read| D[Auto-score]
    C -->|Walk me through it| E[Interactive mode]

    D --> D1[Score all 10 IOS criteria\nFlag confidence ✅ ⚠️ ❓]
    D1 --> D2{More than 3 ❓ flags?}
    D2 -->|Yes| E
    D2 -->|No| F

    E --> E1[Walk through criteria\n2–3 at a time]
    E1 --> F

    F[Score PIS\n6 criteria × 1–5]
    F --> H[Combined output\nIOS verdict + PIS verdict\nStrengths · Risks · Assessment]

    G --> G1[Auto-score each project\nIOS + PIS]
    G1 --> G2[Ranked comparison table]
    G2 --> G3{Adjust scores?}
    G3 -->|Yes| G2
    G3 -->|No| G4[Recommended focus\n+ Consider dropping]
```

## Scoring bands

**IOS (out of 100)**

| Score | Verdict |
|-------|---------|
| < 70 | Discard |
| 70–85 | Examine carefully |
| > 85 | Move forward |

**PIS (out of 30)**

| Score | Verdict |
|-------|---------|
| < 10 | Restructure or eliminate |
| 10–25 | Modify to increase passivity |
| > 25 | Great passive investment |

## IOS Criteria

| # | Criterion | What it measures |
|---|-----------|-----------------|
| 1 | Inspiration / Passion | Would you do this for free? |
| 2 | Profitability Potential | Revenue ceiling |
| 3 | Scale of Impact | How many people does this reach? |
| 4 | Complement to Existing Work | Flywheel effects with current work |
| 5 | Delegatability | Can someone else run this? |
| 6 | Automation Potential | Can systems replace your time? |
| 7 | Spinoff Potential | Does this generate derivative opportunities? |
| 8 | Mission Alignment | Does it fit your purpose? |
| 9 | Speed to Profitability | Cash flow timing |
| 10 | Capital Accessibility | Can you fund it? |

## Installation

```bash
mkdir -p ~/.claude/skills/income-opportunity-scorer
curl -o ~/.claude/skills/income-opportunity-scorer/SKILL.md \
  https://raw.githubusercontent.com/b1rdmania/claude-income-scorer-skill/main/SKILL.md
```

Or clone and symlink:

```bash
git clone https://github.com/b1rdmania/claude-income-scorer-skill.git
ln -s $(pwd)/claude-income-scorer-skill ~/.claude/skills/income-opportunity-scorer
```

## Usage

Just describe what you're working on:

- *"Score this idea: a newsletter about DeFi infrastructure for institutional traders"*
- *"Rank my projects — I'm working on X, Y, and Z"*
- *"Should I pursue this? [description]"*
- *"Walk me through scoring my agency idea"*

## Attribution

Scoring framework adapted from the Income Opportunity Score Sheet and Passive Income Score Sheet in *5 Day Weekend: Freedom to Make Your Life and Work Rich with Purpose* by Nik Halik and Garrett Gunderson (2017).
