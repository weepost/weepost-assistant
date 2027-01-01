---
name: plan-my-week
description: Fill a week (or another period) of a WeePost calendar with drafts. Use when the person asks to plan, prepare or fill their social posts for coming days.
---

# Plan my week

Result: drafts placed on the calendar, nothing published.

1. Call `lister_marques`. Several brands: ask which one. One brand: use it and say so.
2. Call `lister_comptes` for that brand. No connected account: say that one must be connected in WeePost, then stop.
3. Call `lister_posts` for the period, so you fill gaps and never repeat an existing post.
4. Call `lister_medias`, then `voir_photo` on the photos you intend to use. Describe only what you see.
5. If `lire_statistiques` is available, let the last 30 days guide topics and times. If there are few results, say so instead of drawing a conclusion.
6. Show the plan as a short list: day, time with time zone, account, topic, photo. Wait for the person's agreement.
7. For each agreed post: `creer_brouillon`, then `choisir_medias` if it has a photo, then `placer_au_calendrier`.
8. Finish with the list of drafts created and what remains to be done.

Rules
- Write in the person's language and in the brand's tone given by `lister_marques`.
- Never invent a price, a date, a promotion, an opening time or a customer review. Ask.
- Placing a draft on the calendar does not publish it. Schedule or publish only if the person asks for it in this conversation, for the posts they name.
- If an action is refused, report WeePost's message as it is and do not try another route.
