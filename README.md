# Claude Code Skill: Deck Generator

Professional HTML presentation generator for Claude Code. McKinsey-style consulting decks, pitch decks, client reports – all as single self-contained HTML files.

## What it does

- Generates beautiful single-file HTML presentations
- McKinsey consulting style: navy headings, clean spacing, data-driven slides
- Keyboard navigation (arrow keys), slide counter
- Print-friendly – export to PDF via browser (Cmd+P / Ctrl+P)
- Zero external dependencies
- Visual self-review before delivery

## Install

```bash
# Clone into Claude Code skills directory
mkdir -p ~/.claude/skills/deck
cp SKILL.md ~/.claude/skills/deck/SKILL.md
```

Or one-liner:

```bash
mkdir -p ~/.claude/skills/deck && curl -sL https://raw.githubusercontent.com/drobotmax/claude-skill-deck/main/SKILL.md -o ~/.claude/skills/deck/SKILL.md
```

## Usage

In Claude Code, just say:

- "Make a deck about AI in sales"
- "Pitch deck for my startup"
- "КП для клиента"
- "Presentation on Q1 results"

Claude will:
1. Create a slide outline and ask for approval
2. Generate a self-contained HTML file
3. Visually review every slide
4. Save and deliver

## Examples

| Prompt | Result |
|--------|--------|
| "deck about our product launch" | 10-slide launch presentation |
| "investor pitch deck" | Problem-Solution-Market-Traction-Ask format |
| "КП для бьюти-студии" | Russian consulting proposal |
| "quarterly report deck" | Data-Insight-Recommendation slides |

## Customization

Edit `SKILL.md` to:
- Change the color scheme (CSS variables at the top)
- Add your own contact info for CTA slides
- Modify slide types or layout rules
- Change default language

## License

MIT
