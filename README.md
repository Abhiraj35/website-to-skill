# website-to-skill

Reverse-engineer any website's design and interaction system into a reusable Agent Skill
(`SKILL.md` + `references/`).

## Two ways to use it

**A. As a paste-in prompt (works in any chat)**
1. Open `PROMPT.md`.
2. Fill in the four variables at the top (`WEBSITE_URL`, `SKILL_NAME`, `TARGET_STACK`, `PRIORITY`).
3. Paste it into Claude. If you have DevTools output (see `website-to-design-skill/references/extraction-playbook.md`), paste that after the prompt for exact values.

**B. As an installable skill**
Copy the `website-to-design-skill/` folder into your skills directory
(e.g. `~/.claude/skills/` for Claude Code, or upload it as a skill in Claude.ai).
Then just say: "Build a design skill from https://example.com".

## Repo layout

```
website-to-skill/
├── README.md
├── PROMPT.md                              # paste-in version
└── website-to-design-skill/
    ├── SKILL.md                           # installable version (same workflow)
    └── references/
        ├── extraction-playbook.md         # what to extract + DevTools console snippets
        └── output-spec.md                 # exact structure of the generated skill
```

## Accuracy model

Every value in a generated skill is labelled:

- **[E] Extracted**: read directly from fetched CSS/HTML or pasted DevTools output
- **[I] Inferred**: derived from partial evidence (e.g. a spring guessed from a `cubic-bezier`)
- **[U] Unverified**: could not be checked (e.g. dark theme on a client-rendered site)

Without a live browser, motion and computed styles are mostly **[I]**. Paste DevTools output to upgrade them to **[E]**.

## Licensing note

Design tokens and interaction patterns are fine to document. Do not copy proprietary
font files, icons, logos, or imagery into the skill. Name the font and suggest a licensed or open alternative.
