---
name: review-results
description: Read a WeePost brand's results and say what to repeat, stop or try. Use when the person asks what worked, for a report, or what to post next.
---

# Review results

1. Identify the brand with `lister_marques`.
2. Call `lire_statistiques` for the period (30 days by default) and `lire_activite` for what was actually published.
3. Open the two or three best and weakest posts with `lire_post`.
4. If `lire_veille` is available, use it only for context about followed accounts.
5. Answer in this order: what worked, what did not, three posts to prepare next. Give the numbers and the period used.

Rules
- Compare posts only on the same network: a view does not mean the same thing everywhere.
- Fewer than about ten posts: say that the sample is small and avoid rankings.
- A missing number is missing, not zero. Say which network does not provide it.
- This workflow only reads. Create drafts only if the person asks.
