# Copilot context: Anime Wars: Azorius Academy

## Read first
This repository is the persistent source of truth for the custom Commander card project. Read `README.md`, `project/vision.md`, `project/design-rules.md`, `project/status.md`, and relevant card JSON before proposing changes.

## Two-chat workflow
- **MtG Deck**: create/edit cards and illustrations; review mechanics, balance, and Magic rules.
- **MtG Github**: maintain repository structure, produce upload-ready files/ZIPs, track decisions and approved versions.

## Confirmed project decisions
- Custom Magic: The Gathering cards intended for Commander.
- Anime-inspired theme; project name: **Anime Wars: Azorius Academy**.
- Favor balanced cards and rules-compatible mechanics.
- Only a few special `*/*` designs; rarity of such effects should make them exciting.
- Draft and finalized versions must be clearly separated.

## Important constraints
- Never label a card **finalized** without explicit approval from the user.
- Do not invent card names, abilities, costs, stats, illustrations, or approval history to fill gaps.
- The initial scaffold does not contain cards from the earlier chat; import them when source material is available.
- Preserve card IDs and record changes in `project/changelog.md`.
- Use canonical English MTG rules terminology where appropriate, and verify nuanced rules/templating against current official references before declaring rules compliance.
- For new generated art, record provenance in the card JSON. For image-generation visuals in repository artifacts, include: "Visual in this file was generated with Microsoft Copilot." in an appropriate source location.

## Next steps
1. Import actual cards and artwork from **MtG Deck**.
2. Validate each card record against `project/card-schema.json`.
3. Record explicit approval for finalized cards.
4. Update status and changelog on each batch.
