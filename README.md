# B2C Website Audit Framework — Claude Skill

A world-class B2C website auditing skill for Claude. Drop in a URL and get a rigorous, scored audit across 8 categories — each evaluated by a domain expert persona — plus conversation-starting AI fix prompts for every finding.

Built by [FanFuser](https://fanfuser.com).

---

## What it does

Audits any consumer-facing website or marketing page across 8 weighted categories:

| # | Category | Weight |
|---|---|---|
| 1 | UX & Conversion Architecture | 20% |
| 2 | Performance & Core Web Vitals | 18% |
| 3 | Trust & Social Proof Architecture | 15% |
| 4 | Content & Copywriting | 14% |
| 5 | Visual Design & Craft | 12% |
| 6 | Technical Architecture & SEO | 10% |
| 7 | Accessibility & Inclusion | 6% |
| 8 | Personalization & Relevance | 5% |

Each category is evaluated by a dedicated domain expert persona with its own scoring rubric, failure pattern library, and validation checklist. Every finding comes with a **conversation-starting AI fix prompt** — context-rich, outcome-focused, and designed to open a dialog rather than prescribe a solution.

---

## Output format

Every audit produces:

- **Executive summary** — overall impression, strongest category, biggest risk, single most important fix
- **Weighted scorecard** — 1–5 score per category, overall weighted score
- **Category deep-dives** — what's working, what's broken, top 3 fixes, validation method, and AI fix prompt per finding
- **Master fix list** — all findings ranked by impact across categories
- **Re-audit checklist** — specific, verifiable things to check after fixes are applied

### Scoring scale

| Score | Label | Meaning |
|---|---|---|
| 5 | World-class | Award-worthy. Sets the bar for the industry. |
| 4 | Strong | Clearly above average. Minor improvements only. |
| 3 | Adequate | Meets the minimum bar. Meaningful gaps vs. best-in-class. |
| 2 | Weak | Below average. Hurting conversion or credibility. |
| 1 | Critical | Actively damaging. Fix before anything else. |

### AI fix prompts

Each fix includes a copy-paste prompt designed to start a conversation in a new Claude session. The prompt gives the AI:

- Business context — who the site is for and what it's trying to achieve
- The specific problem observed, with concrete evidence from the page
- What "great" looks like from a user/brand perspective
- An open invitation for the user to share constraints before any solution is discussed

The goal is a thinking partner, not a code dispenser.

---

## Installation

### Claude.ai (web/desktop/mobile)

1. Download `b2c-audit.skill` from the [Releases](../../releases) page
2. Go to **claude.ai → Customize → Skills**
3. Click **+** and upload the `.skill` file
4. Done — Claude will now trigger the audit framework automatically

### Claude Code (CLI)

```bash
# Clone this repo into your skills directory
git clone https://github.com/YOUR_USERNAME/b2c-audit ~/.claude/skills/b2c-audit

# Or for a project-specific install
git clone https://github.com/YOUR_USERNAME/b2c-audit .claude/skills/b2c-audit
```

---

## Usage

Once installed, trigger it naturally in any conversation:

```
Audit https://example.com
```
```
Review our landing page at example.com — full 8-category audit
```
```
What's wrong with our homepage? example.com
```
```
Score our website against best-in-class B2C sites
```
```
Check the Visual Design on example.com
```

You can run a full 8-category audit or scope it to specific categories. Claude will fetch the live page, load the relevant domain expert files, and produce a structured report.

---

## File structure

```
b2c-audit/
├── SKILL.md                        ← Orchestrator: routing, scoring, report format
└── references/
    ├── 01-visual-design.md         ← Creative Director persona
    ├── 02-performance.md           ← Performance Engineer persona
    ├── 03-ux-conversion.md         ← CRO Director persona
    ├── 04-content-copy.md          ← Brand Strategist / Copywriter persona
    ├── 05-accessibility.md         ← Accessibility Engineer persona
    ├── 06-personalization.md       ← Growth Engineer persona
    ├── 07-trust-social-proof.md    ← Brand Strategist / Trust persona
    └── 08-technical-seo.md         ← Technical SEO Engineer persona
```

The orchestrator (`SKILL.md`) stays lean — it handles routing, weighted scoring, and report structure. Domain expert reference files load selectively based on audit scope, so a targeted single-category audit only loads one file.

---

## Customizing

The skill is designed to be extended. To add your own domain expertise or company-specific criteria:

- Edit any `references/0X-*.md` file to add failure patterns, scoring adjustments, or comparator sites relevant to your industry
- Update the weighted scoring table in `SKILL.md` to reflect your priorities
- Add additional reference files for categories specific to your context (e.g., `09-ecommerce.md`, `10-saas-onboarding.md`)

---

## Built with

- [Claude](https://claude.ai) by Anthropic
- [FanFuser](https://fanfuser.com) — fan engagement platform for music artists

---

## License

MIT — use it, fork it, extend it, share it. Attribution appreciated but not required.
