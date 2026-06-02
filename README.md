# claude-skills

A personal skills library for Claude. Each skill is a SKILL.md file that instructs Claude how to handle a specific task. Paste the relevant SKILL.md at the start of any session to activate it.

**Repo:** `https://github.com/pb-jwhitlock/claude-skills`

---

## How to Use a Skill

1. Open the skill folder and copy the raw SKILL.md content
2. Paste it at the top of your Claude session before your request
3. Or share the raw GitHub URL and ask Claude to fetch it

**Raw URL format:**
```
https://raw.githubusercontent.com/pb-jwhitlock/claude-skills/main/[skill-name]/SKILL.md
```

---

## Skills Index

| # | Skill | Folder | Key Triggers |
|---|-------|--------|-------------|
| 1 | Animated Website | `animated-website/` | "animated website from this video", "scroll-animated site", "make a website from this video" |
| 2 | Budget Dashboard | `budget-dashboard/` | "budget dashboard", "financial dashboard", "visualize my budget", "where's my money going" |
| 3 | Contract Reviewer | `contract-reviewer/` | "review this contract", "should I sign this", "NDA review", "review my lease" |
| 4 | Customize | `customize/` | "customize my skills", "how do I edit skills", "personalize" |
| 5 | Difficult Conversation Prep | `difficult-conversation-prep/` | "difficult conversation", "how do I tell them", "prep me for", "hard talk" |
| 6 | Email Drafter | `email-drafter/` | "draft an email", "write an email", "help me reply to" |
| 7 | Explainer Graphic | `explainer-graphic/` | "explainer graphic", "explain this visually", "make an infographic" |
| 8 | Invoice Generator | `invoice-generator/` | "create an invoice", "invoice this client", "bill them", "generate invoice" |
| 9 | Learning Path Generator | `learning-path-generator/` | "learning path", "study plan", "I want to learn", "teach me" |
| 10 | Morning Briefing | `morning-briefing/` | "morning briefing", "daily briefing", "what should I film today", "start my day" |
| 11 | Quick Research | `quick-research/` | "research this", "what's the deal with", "dig into", "give me a breakdown of" |
| 12 | Receipt Scanner | `receipt-scanner/` | "scan my receipts", "expense report", "build an expense report", "how much did I spend" |
| 13 | Slide Deck Builder | `slide-deck-builder/` | "make a slide deck", "create slides", "build a presentation", "generate slides" |
| 14 | Visual Page Builder | `visual-page-builder/` | "make a visual page", "build an html explainer", "visual explanation" |
| 15 | Workflow Visualizer | `workflow-visualizer/` | "visualize this workflow", "diagram my workflow", "map out this system" |

---

## Content Pipeline (Decoded)

These skills chain together naturally for the Decoded YouTube channel:

```
morning-briefing → explainer-graphic → visual-page-builder → animated-website
```

1. **morning-briefing** — Find what to film today
2. **explainer-graphic** — Build the visual asset
3. **visual-page-builder** — Turn it into a shareable web page
4. **animated-website** — Animate it from finished video

---

## Repo Structure

```
claude-skills/
├── README.md
├── animated-website/
│   └── SKILL.md
├── budget-dashboard/
│   └── SKILL.md
├── contract-reviewer/
│   └── SKILL.md
├── customize/
│   └── SKILL.md
├── difficult-conversation-prep/
│   └── SKILL.md
├── email-drafter/
│   └── SKILL.md
├── explainer-graphic/
│   └── SKILL.md
├── invoice-generator/
│   └── SKILL.md
├── learning-path-generator/
│   └── SKILL.md
├── morning-briefing/
│   └── SKILL.md
├── quick-research/
│   └── SKILL.md
├── receipt-scanner/
│   └── SKILL.md
├── slide-deck-builder/
│   └── SKILL.md
├── visual-page-builder/
│   └── SKILL.md
└── workflow-visualizer/
    └── SKILL.md
```

---

## CLAUDE.md Reference

Add this block to CLAUDE.md in any project repo:

```markdown
## Skills Library
Repo: https://github.com/pb-jwhitlock/claude-skills
To load a skill, share the raw URL or paste the SKILL.md content at the start of the session.
```
