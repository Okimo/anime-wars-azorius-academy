# Anime Wars: Azorius Academy

Community-made, unofficial Magic: The Gathering Commander design project with anime-inspired flavor.

**Repository:** https://github.com/Okimo/anime-wars-azorius-academy

## Purpose
Store approved card designs, drafts, artwork, lore, and decisions in a format that can be reloaded in later Copilot chats.

## Chat responsibilities
- **MtG Deck:** card concepts, gameplay mechanics, wording, balancing, and art generation/editing.
- **MtG Github:** repository structure, file packaging, version tracking, upload preparation, and maintenance.

## Layout
- `cards/drafts/`: experimental card JSON files
- `cards/finalized/`: approved card JSON files
- `artwork/drafts/`, `artwork/finalized/`: corresponding images
- `lore/`: setting, characters, and narrative
- `project/design-rules.md`: design principles and guardrails
- `project/vision.md`: creative direction
- `project/card-schema.json`: JSON Schema for card records
- `project/card-template.json`: blank template
- `project/changelog.md`: decisions and releases
- `project/status.md`: current work and open decisions
- `COPILOT_CONTEXT.md`: entry point for new Copilot sessions

## Workflow
1. Design and review a card in **MtG Deck**.
2. Export card JSON and illustration, if available, as separate files.
3. Keep new cards in `cards/drafts/` until explicitly approved.
4. On approval, move JSON to `cards/finalized/` and matching art to `artwork/finalized/`.
5. Update `project/status.md` and `project/changelog.md`.
6. Prepare a ZIP with repository-relative paths and upload its contents to GitHub.

No completed card designs are included in this initial scaffold. Add only verified cards from the original MtG Deck conversation; do not reconstruct missing details from memory.

## Naming
Use stable ASCII slugs, e.g. `card-001-example-name.json` and `card-001-example-name.png`. Keep the same ID across draft/final versions. Avoid spaces and special characters in filenames.

## Notice
Fan-made project. Not affiliated with or endorsed by Wizards of the Coast. Magic: The Gathering is a trademark of Wizards of the Coast. Respect third-party art and IP rights before publishing.
