![WeePost : dites-le à votre IA, vos posts sont prêts](assets/banniere.jpg)

[English](README.md) | **Français**

# WeePost dans votre assistant

[WeePost](https://weepost.fr) est un outil pour préparer et publier sur les réseaux sociaux, pensé pour les petites entreprises, les créateurs et les agences : un calendrier, la validation du client, puis la publication. Ce paquet le relie à l'assistant que vous utilisez déjà.

Vous demandez avec vos mots. Votre assistant lit votre calendrier, vos médias et vos résultats, puis prépare des brouillons dans WeePost.

> **Vous :** Prépare ma semaine avec mes dernières photos.
>
> **Assistant :** Trois brouillons, placés aux jours encore vides. Rien n'est publié.
>
> | Quand | Post | État |
> |---|---|---|
> | Mardi, 10 h | La terrasse rouvre | Brouillon |
> | Jeudi, 18 h | En coulisses | Brouillon |
> | Samedi, 11 h | Le coup de cœur de la semaine | À valider |
>
> *Exemple.*

## Huit méthodes prêtes à l'emploi

| Méthode | Vous dites | Vous obtenez |
|---|---|---|
| Ma semaine | « Remplis mon calendrier » | des brouillons aux bons jours |
| Photos | « Écris un post pour chaque photo » | un texte par photo |
| Un texte par réseau | « Décline cet article » | une version écrite pour chaque réseau branché |
| Idées | « Je ne sais pas quoi poster » | des idées tirées de vos photos, de votre calendrier et de vos meilleurs posts |
| Relecture | « Tout est prêt ? » | la liste de ce qu'il faut corriger avant la sortie |
| Seconde vie | « Refais un post qui a marché » | un nouvel angle, en brouillon |
| Bilan | « Qu'est-ce qui a marché ? » | les chiffres, et quoi essayer ensuite |
| Rapport client | « Fais le rapport du mois » | un compte rendu clair pour une marque |

## Installer

Il faut un compte WeePost. Vous pouvez [commencer par un essai gratuit](https://weepost.fr).

**Claude Code** (connexion et méthodes) :

```
/plugin install weepost --marketplace weepost/weepost-assistant
```

**Claude, ChatGPT et les assistants qui acceptent un connecteur MCP personnalisé** (connexion seule). Ajoutez un connecteur personnalisé avec cette adresse, puis connectez-vous à WeePost :

```
https://api.weepost.fr/api/v1/mcp
```

## Vous gardez la main

- Vous choisissez chaque droit au moment de la connexion : lire, préparer, programmer, publier. Ils sont séparés.
- La validation de votre client reste obligatoire. Un assistant ne peut pas la contourner.
- Vous débranchez un assistant à tout moment dans WeePost : Réglages, « Mon IA et mes outils ».
- Aucun mot de passe ni aucune clé dans ce paquet. La connexion utilise OAuth 2.1 avec PKCE.

## Ce qui est libre, ce qui ne l'est pas

Les fichiers de ce dépôt sont libres, sous [licence MIT](LICENSE). Le service WeePost, son code et sa marque n'en font pas partie. Ce que votre assistant peut faire dépend de votre formule WeePost.

## Aide

Questions et problèmes : [contact@weepost.fr](mailto:contact@weepost.fr). Ne publiez jamais d'informations de compte dans un message public.

[Confidentialité](https://weepost.fr/privacy) | [Conditions](https://weepost.fr/terms)
