![WeePost: tell your AI, your posts are ready](assets/banner.jpg)

**English** | [Français](README.fr.md)

# WeePost for your assistant

[WeePost](https://weepost.fr) is a social media planner for small businesses, creators and agencies: one calendar, client approval and publishing to your networks. This package connects it to the assistant you already use.

You ask in plain words. Your assistant reads your calendar, your media library and your results, then prepares drafts in WeePost.

> **You:** Prepare my week with my latest photos.
>
> **Assistant:** Three drafts, placed on your empty days. Nothing is published.
>
> | When | Post | Status |
> |---|---|---|
> | Tuesday, 10 am | The terrace reopens | Draft |
> | Thursday, 6 pm | Behind the scenes | Draft |
> | Saturday, 11 am | Our favourite this week | Waiting for approval |
>
> *Example.*

## Eight ready-made workflows

| Workflow | You say | You get |
|---|---|---|
| Plan my week | "Fill my calendar" | drafts on the right days |
| Photos to drafts | "Write a post for each photo" | one text per photo |
| Adapt for each network | "Turn this article into posts" | a version written for each connected network |
| Find post ideas | "I don't know what to post" | ideas from the accounts you follow and your own library |
| Check my calendar | "Is everything ready?" | a list of what to fix before it goes out |
| Reuse best posts | "Redo a post that worked" | a new angle, as a draft |
| Review results | "What worked?" | the figures, and what to try next |
| Client report | "Write this month's report" | a clear report for one brand |

## Install

You need a WeePost account. You can [start with a free trial](https://weepost.fr).

**Claude Code** (connection and workflows):

```
/plugin install weepost --marketplace weepost/weepost-assistant
```

**Claude, ChatGPT and other assistants that accept a custom MCP connector** (connection only). Add a custom connector with this address, then sign in to WeePost:

```
https://api.weepost.fr/api/v1/mcp
```

## You stay in control

- You choose each right when you connect: read, prepare, schedule, publish. They are separate.
- Your client's approval still applies. An assistant cannot skip it.
- You can disconnect an assistant at any time in WeePost, under Settings, "My AI and tools".
- No password or key is stored in this package. The connection uses OAuth 2.1 with PKCE.

## What is free and what is not

The files in this repository are free to use and change under the [MIT licence](LICENSE). The WeePost service, its source code and its brand are not part of it. What your assistant can do depends on your WeePost plan.

## Help

Questions and problems: [contact@weepost.fr](mailto:contact@weepost.fr). Please do not post account details in a public issue.

[Privacy](https://weepost.fr/privacy) | [Terms](https://weepost.fr/terms)
