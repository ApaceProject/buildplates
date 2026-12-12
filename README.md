# buildplates

Community buildplate catalog for Apace — written only by
[buildplate-bot](https://github.com/ApaceProject/buildplate-bot) (the Discord
approval pipeline) and read anonymously by the website's Community page and
the Apace panel.

This repository is the "bucket" of the pipeline: every approved
buildplate's file, thumbnail and the catalog index land here, on the
deployment branch the bot runs for (`dev` or `main` — independent publishing
lines, nothing is merged between them).

Layout on each branch:

    index.json              the community catalog (newest plate first)
    files/<ID>.buildplate   plate file (author injected by the bot)
    files/<ID>.png          thumbnail (the plate's preview.png)

Public reads — no token, raw URLs:

    https://raw.githubusercontent.com/ApaceProject/buildplates/dev/index.json

Do not edit the catalog by hand: every catalog commit comes from the bot.

Each plate entry carries `author: {name, discordId, avatarUrl}`. The
author's identity is the **Discord ID** — display names can be faked,
an ID cannot — so consumers (the website's author profiles) key on
`discordId`, not on the name.
