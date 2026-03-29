# Income Opportunity Scorer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-DA7857?logo=anthropic)](https://code.claude.com)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/b1rdmania/claude-income-scorer-skill)

A Claude Code skill that evaluates business ideas and income opportunities using the structured scoring framework from *5 Day Weekend* by Nik Halik & Garrett Gunderson.

---

## 🎯 What it does

Two instruments that work together to answer: **"Should I pursue this idea?"** and **"Will it free up my time?"**

| Instrument | Purpose | Scale | Verdict |
|-----------|---------|-------|---------|
| **Income Opportunity Score (IOS)** | Is this worth pursuing at all? | 10 criteria × 1–10 = 100 max | < 70: Discard<br>70–85: Examine<br>> 85: Move forward |
| **Passive Income Score (PIS)** | Will it free up your time? | 6 criteria × 1–5 = 30 max | < 10: Restructure<br>10–25: Modify<br>> 25: Great passive asset |

---

## 🚀 Quick Start

### Installation

```bash
# Option 1: Direct download
mkdir -p ~/.claude/skills/income-opportunity-scorer
curl -o ~/.claude/skills/income-opportunity-scorer/SKILL.md \
  https://raw.githubusercontent.com/b1rdmania/claude-income-scorer-skill/main/SKILL.md
```

```bash
# Option 2: Clone and symlink
git clone https://github.com/b1rdmania/claude-income-scorer-skill.git
ln -s $(pwd)/claude-income-scorer-skill ~/.claude/skills/income-opportunity-scorer
```

### Usage

Just describe your idea to Claude — the skill triggers automatically:

```
"Score this idea: a newsletter about DeFi infrastructure for institutional traders"
```

```
"Rank my projects — I'm working on X, Y, and Z"
```

```
"Should I pursue this? [description]"
```

```
"Walk me through scoring my agency idea"
```

---

## 📊 How it works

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

---

## 📋 Scoring Criteria

### Income Opportunity Score (IOS) — 10 Criteria

| # | Criterion | What it measures | 1 (Low) | 10 (High) |
|---|-----------|-----------------|---------|-----------|
| 1 | **Inspiration / Passion** | Would you do this for free? | Soul-crushing | Pure joy |
| 2 | **Profitability Potential** | Revenue ceiling | < £10k/year | £500k+/year |
| 3 | **Scale of Impact** | How many people does this reach? | Handful | Millions |
| 4 | **Complement to Existing Work** | Flywheel effects with current work | Orthogonal | Perfect synergy |
| 5 | **Delegatability** | Can someone else run this? | You only | Fully replaceable |
| 6 | **Automation Potential** | Can systems replace your time? | Manual forever | Fully automated |
| 7 | **Spinoff Potential** | Does this generate derivative opportunities? | Dead-end | Massive optionality |
| 8 | **Mission Alignment** | Does it fit your purpose? | Off-brand | Core mission |
| 9 | **Speed to Profitability** | Cash flow timing | 3+ years | < 3 months |
| 10 | **Capital Accessibility** | Can you fund it? | Need investors | Self-funded |

### Passive Income Score (PIS) — 6 Criteria

| # | Criterion | 1 (Active) | 5 (Passive) |
|---|-----------|-----------|-------------|
| 1 | **Time Required** | 40+ hrs/week | < 1 hr/week |
| 2 | **Mental Energy** | Constant decisions | Set-and-forget |
| 3 | **Physical Presence** | Must be there | Location-independent |
| 4 | **Dependence on You** | Nothing works without you | Runs on autopilot |
| 5 | **Revenue Stability** | Lumpy/unpredictable | Recurring/predictable |
| 6 | **Scalability** | Linear (time = money) | Uncapped |

---

## 💡 Example Output

### Single Idea (Auto-score)

```
Income Opportunity Score: 78/100 — Examine carefully
├─ Strengths: High passion (9), great profitability potential (8), strong mission fit (9)
├─ Risks: Low delegatability (4), slow to cash flow (5), capital-intensive (3)
└─ Assessment: Good idea but needs structural fixes — either find a co-founder or build systems first

Passive Income Score: 12/30 — Restructure or eliminate
├─ Time required: 4/5 (❌ will consume 20+ hrs/week)
├─ Mental energy: 2/5 (⚠️ high decision load)
└─ Recommendation: Don't pursue as-is. Either delegate operations or wait until you have more bandwidth.
```

### Portfolio Comparison (Batch mode)

| Project | IOS | PIS | Verdict |
|---------|-----|-----|---------|
| **AI Consulting Practice** | 88 ⭐ | 14 ⚠️ | **Double down** — high IOS, make more passive |
| **SaaS Side Project** | 72 | 22 ✅ | Keep — examine carefully, great passive potential |
| **Agency Partnership** | 65 ❌ | 8 ❌ | **Drop** — below threshold on both scores |

**Recommended focus:** AI Consulting (hire admin to boost PIS). Drop agency partnership.

---

## 🛠️ Features

- ✅ **Three modes**: Interactive (walk through each criterion), Auto-score (Claude estimates from context), Batch (rank multiple projects)
- ✅ **Confidence flags**: ✅ High confidence, ⚠️ Medium, ❓ Low (triggers interactive mode if >3 uncertain scores)
- ✅ **Context-aware**: Claude explains each criterion in the context of your specific idea
- ✅ **Portfolio management**: Compare all your projects, get drop/keep/double-down recommendations
- ✅ **Actionable output**: Not just scores — strengths, risks, and next steps

---

## 📚 Attribution

Scoring framework adapted from:

**5 Day Weekend: Freedom to Make Your Life and Work Rich with Purpose**  
by Nik Halik and Garrett Gunderson (2017)

Original Income Opportunity Score Sheet and Passive Income Score Sheet from Chapter 7.

---

## 🤝 Contributing

Contributions welcome! If you have ideas for improving the scoring criteria, adding new modes, or enhancing the output format:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes
4. Open a PR

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🔗 Links

- [Claude Code](https://code.claude.com) — The AI coding assistant this skill is built for
- [5 Day Weekend Book](https://www.amazon.com/Day-Weekend-Freedom-Purpose-Riches/dp/1619618184) — Original methodology
- [Skill Marketplace](https://mcpmarket.com) — Discover more Claude Code skills

---

**Built with [Claude Code](https://code.claude.com)** 🚀
