---
name: therapist-resources-design
description: Use this skill to generate well-branded interfaces and assets for Therapist Resources, either for production or throwaway prototypes/mocks. Contains essential design guidelines, colors, type, fonts, voice DNA, logos, and UI kit components.
user-invocable: true
---

Read the README.md file within this skill, and explore the other available files (`colors_and_type.css`, `voice-dna.md`, `assets/`, `preview/`, `ui_kits/web/`).

Therapist Resources is a peer-to-peer brand from Rindie Eagle, MA, LPCC. Educational tools, courses, and AI-assisted clinical resources for therapists. Sister brands sharing the same voice: The Modern Therapist (TMT) and QEEGenius.

When creating visual artifacts (slides, mocks, throwaway prototypes), copy assets out of `assets/` and write static HTML that imports `colors_and_type.css`. When working on production code, copy the tokens, glassmorphism rules, shadow system, and component patterns from `ui_kits/web/index.html` directly.

Hard rules (the brand guide enforces these — pre-ship checklist will catch violations):
- No em dashes anywhere in front-end content. Use periods, parentheses, or colons.
- No emoji in professional content. One exclamation point maximum.
- No banned phrases or contrast-flip ("It's not X, it's Y") structures. See `voice-dna.md` for the full list.
- Card borders use a brand color (aqua, lavender, or purple) — never plain.
- At least one Deep Teal element per page; alternate section backgrounds.
- Body contrast 4.5:1 minimum; prefer 7:1.
- Every artifact ends with the required disclaimer (see README footer).

Voice is Rindie's, first person, peer-to-peer. Observation first, never credential setup. Specific only when the specific is true. General + honest beats specific + invented.

If invoked without other guidance, ask the user what they want to build, ask follow-up questions, then act as an expert designer who outputs HTML artifacts or production code.
