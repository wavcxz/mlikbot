# mlikbot — maimai DX Scores in Discord

mlikbot lets players look up maimai DX profiles, recent plays, and best scores from Discord. It also turns top plays into a single graphic players can share.

[Features](#features) · [How it works](#how-it-works) · [Deployment](#deployment)

## Features

- Look up player profiles, recent plays, and best scores.
- See performance ratings and ranks.
- Generate a graphic with artwork and details for up to 50 top scores.

## How it works

The bot uses Python and discord.py to handle commands, aiohttp to request score data from AquaDX-compatible servers, and Pillow to render score graphics. The graphic combines individual scores with an overall performance summary so players can share their results in one image.

~~~mermaid
flowchart LR
    A[Discord command] --> B[Python bot]
    B --> C[AquaDX-compatible API]
    C --> D[Scores and ratings]
    D --> E[Discord reply or Pillow graphic]
~~~

*From a Discord command to a score lookup or a shareable graphic.*

## Deployment

I run the bot on a self-hosted Proxmox server. It stores account links in JSON and refreshes song metadata hourly so returning players can run lookups with their linked accounts.
