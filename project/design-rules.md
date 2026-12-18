# Design and balance rules (v0.1)

## Principles
1. **Commander-first:** check color identity, singleton assumptions, multiplayer scaling, and legendary status where relevant.
2. **Rules compatibility:** use established MTG vocabulary and templating; check timing, targeting, zones, counters, replacement effects, and layers for complex cards.
3. **Balance:** compare mana value, efficiency, repeatability, interaction, and board impact with existing cards. Avoid unrestricted loops and oppressive resource denial unless deliberately justified.
4. **Clarity:** minimize unnecessary keywords and memory burden. A card should be understandable without its flavor text.
5. **Flavor:** anime-inspired narrative should reinforce mechanics without substituting for them.
6. **Scarcity of `*/*`:** only a small number of cards should use variable power/toughness; use clear characteristic-defining wording and define the counted quantity and zones precisely.
7. **Approval gate:** draft until user explicitly approves; approval date and version go in card JSON.

## Review checklist
- [ ] Correct card types, supertypes, subtypes, and color identity
- [ ] Mana cost and rarity appropriate for intended effect
- [ ] Rules text checked for ambiguity and interaction
- [ ] Commander multiplayer abuse cases reviewed
- [ ] Variable P/T (if used) defines exact quantity and scope
- [ ] Artwork provenance and usage rights documented
- [ ] User approval recorded before finalization

These are project guidelines, not a claim of formal Wizards of the Coast rules certification.
