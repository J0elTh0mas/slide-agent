# Slide Agent Workspace

Executive slide deck generator — Claude Code native workflow.

## Project structure

| Path | Purpose |
|---|---|
| `brand/brand_config.json` | Brand colors, fonts, company name |
| `icon_map.json` | Keyword → icon filename mappings |
| `memory/style_preferences.json` | Learned layout preferences across sessions |
| `icons/lucide/` | 1,747 Lucide SVG icons |
| `icons/iconoir/` | 1,383 Iconoir SVG icons |
| `gallery/layout_specs.json` | Generated layout options (Step 2) |
| `gallery/index.html` | Interactive layout selection gallery (Step 3) |
| `gallery/selections.json` | Your layout picks (written by gallery UI) |
| `gallery/populated_deck.json` | Fully populated deck spec (Step 4) |
| `gallery/preview.html` | Full deck preview (Step 4) |
| `versions/` | Version snapshots for undo |
| `output/` | Final exported decks |

## Workflow

1. Give Claude a brief — any description of the deck you need
2. Approve the outline (Step 1)
3. Browse and select layouts in `gallery/index.html` (Step 3)
4. Review the populated preview in `gallery/preview.html` (Step 4)
5. Iterate as needed (Step 5)
6. Export (Step 6 — requires Python + python-pptx)

## Note on .pptx export

Python was not found during setup. To enable export:
- Install Python 3.x from https://python.org
- Run: `pip install python-pptx pillow`
- Then ask Claude to export your deck
