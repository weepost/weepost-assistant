---
name: reuse-best-posts
description: Give a second life to a WeePost brand's best posts with a new angle. Use when the person wants to recycle, repurpose or relaunch content that worked. Triggers in French: « recycle », « réutilise », « refais un post qui a marché ».
---

# Reuse the best posts

1. Identify the brand with `lister_marques`.
2. Call `lire_statistiques` for the last 90 days. Compare posts on the same network only.
3. Open the three best with `lire_post`. Explain in one sentence why each may have worked, as a hypothesis.
4. Drop posts whose content has expired: an event, a promotion, a season that has passed.
5. Propose one new angle per post: a question, a behind the scenes, a list, an update, another network.
6. After agreement, `creer_brouillon` with new text, then `choisir_medias` with a different photo when there is one, then `placer_au_calendrier`.

Rules
- Never repost the same text with the same image on the same network.
- No results or too few: say so and use the `plan-my-week` workflow instead of ranking.
- Nothing is published by this workflow.
