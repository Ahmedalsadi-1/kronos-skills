# KronOS Skills

Agent skills for [KronOS](https://github.com/Ahmedalsadi-1/kronos-v2), the agent-aware desktop workspace.

## Install

```sh
npx skills add Ahmedalsadi-1/kronos-skills --skill kronos
```

Search the skills directory:

```sh
npx skills find KronOS
```

The `kronos` skill guides connected agents through workspace inspection, tool discovery,
and terminal, file, browser, canvas, native app, Designer, Blend, and workflow tasks.
It requires the installed KronOS app and a connected tool bridge; the skill itself does
not install the app or provide credentials. KronOS is in private-beta development;
device and iPhone features remain Labs work.

This small repository distributes the skill maintained in
[the KronOS source tree](https://github.com/Ahmedalsadi-1/kronos-v2/blob/main/.agents/skills/kronos/SKILL.md)
so installation does not need to download the desktop application source.

Licensed under Apache-2.0.
