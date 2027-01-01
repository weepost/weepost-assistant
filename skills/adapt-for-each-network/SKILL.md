---
name: adapt-for-each-network
description: Turn one idea, text or article into a WeePost draft with a version written for each connected network. Use when the person gives a topic, a link, a text or a draft to adapt for several networks. Triggers in French: « adapte », « décline », « un post pour chaque réseau ».
---

# One idea, one version per network

1. Identify the brand with `lister_marques` (use its tone) and its accounts with `lister_comptes`. Write only for accounts that are connected.
2. Gather the facts given by the person. Missing date, price or place: ask once, in one message.
3. Write one version per network, not the same text shortened:
   - LinkedIn: one idea, a concrete fact, short paragraphs.
   - Instagram and Facebook: the first line carries the message, then details, then one action.
   - Threads, Bluesky, Mastodon, X: one thought, within the network's length limit.
   - TikTok and YouTube: a hook and a title for an existing video; say so if there is no video.
   - Discord, Telegram: direct and useful, as to people who already know the brand.
4. Show the versions side by side and wait for agreement.
5. Call `creer_brouillon` once, with the common text in `main_caption` and each version in `channel_captions`. One post for all networks, not one post per network.
6. Photo: `lister_medias`, `voir_photo`, then `choisir_medias`.

Rules
- Keep the same facts everywhere. Only form and length change.
- No invented figure, quote or hashtag claim. Few hashtags, only if the brand already uses them.
- Nothing is published by this workflow.
