---
name: check-my-calendar
description: Check upcoming WeePost posts before they go out and list what to fix. Use when the person asks to review, proofread or check planned posts. Triggers in French: « vérifie mes posts », « relis mon calendrier », « tout est prêt ? ».
---

# Check my calendar

1. Identify the brand with `lister_marques`, and its accounts with `lister_comptes`.
2. Call `lister_posts` for the next 14 days, then `lire_post` for each one. Use `voir_photo` when a post has a photo.
3. Look for:
   - spelling, a wrong day of the week for the date, a past date or an expired offer;
   - a photo that does not match the text, a missing photo on a network that needs one;
   - a disconnected account;
   - the same topic twice in a row, or several posts at the same time;
   - drafts placed on the calendar but not scheduled, and posts still waiting for approval;
   - empty days, if the person wants a regular rhythm.
4. Answer with a list sorted by urgency: post, date, problem, suggested fix. Say clearly when nothing is wrong.
5. Apply only the fixes the person accepts, with `modifier_post`, `choisir_medias` or `placer_au_calendrier`.

Rules
- Moving a post that is already scheduled changes its real departure time: confirm first.
- If a post is scheduled and has a serious error, offer `annuler_programmation`. Do not do it without agreement.
