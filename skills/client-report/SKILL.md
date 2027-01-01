---
name: client-report
description: Write a clear activity report for one WeePost brand, ready to send to a client or a manager. Use for agencies, franchises and freelancers. Triggers in French: « rapport client », « bilan du mois », « compte rendu ».
---

# Client report

1. Identify the brand with `lister_marques`. Several brands: one report per brand, never mixed.
2. Period: the last full month unless told otherwise. State the dates.
3. Call `lire_activite` (what was published), `lire_statistiques` (results), `lister_campagnes` (goals) and `lister_posts` for the coming month.
4. Write one page:
   - three key points, in plain words;
   - what was published, by network;
   - results, with the change against the previous period only if both periods have data;
   - the best post and why it matters to this client;
   - what is planned next, and the decisions expected from the client.
5. Ask whether to shorten it into an email.

Rules
- Every figure comes from a WeePost action called in this conversation. A missing figure is written "not provided by the network".
- Report failures too: a post that did not go out is stated, with its reason if WeePost gives one.
- Do not promise results. Do not name other clients of the agency.
- This workflow only reads.
