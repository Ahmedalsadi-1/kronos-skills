<img src="./brand.svg" width="88" alt="">

# KronOS Skills

Give a connected agent a guide to [KronOS](https://github.com/Ahmedalsadi-1/kronos-v2) workspaces. The [kronos skill](skills/kronos/SKILL.md) explains how to find the active tab, choose a tool family and verify the result of an action.

## Install

Use a Node.js environment with npx and a supported agent. You need an installed KronOS app and a connected tool bridge for live operations. The skill contains instructions only and supplies no credentials.

```sh
npx skills add Ahmedalsadi-1/kronos-skills --skill kronos
```

To look up the entry before installing, use `npx skills find KronOS`.

## Check your connection

In the agent where you installed the skill, try this read-only request.

> Inspect the active KronOS workspace. List the visible widget types and identify the current tab. Leave the layout and files unchanged.

A connected agent can discover the workspace snapshot and report the tab and widgets. If the agent cannot find discovery tools or a workspace snapshot, check that it is connected to the same desktop session. Reinstalling this guide alone cannot repair a missing bridge.

## Choose a workflow

| Goal | Example request |
| --- | --- |
| Terminal | Summarize the last visible build error in this terminal. |
| Canvas | List the widgets in the current canvas without moving them. |
| Blend | Inspect the selected object's transform in the active scene. |
| Designer | Identify the current page and selected layers. |

Available operations depend on the app build and permissions. Device and iPhone features remain experimental. For production work, confirm the target before editing and verify the result in the same workspace.

## Maintenance

The compact distribution mirrors the [guide maintained in the desktop source](https://github.com/Ahmedalsadi-1/kronos-v2/blob/main/.agents/skills/kronos/SKILL.md). Review upstream changes and repeat the connection check after updating. See the [Apache 2.0 license](LICENSE).
