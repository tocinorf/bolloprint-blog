---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: connect all your 3D printers"
description: "The agent as a Home Assistant OS app: add it with one button, link it, and connect your Bambu Lab, Prusa or Klipper over your local network, no cloud."
date: 2026-11-03
updated: 2026-11-03
tags: [tutorials]
draft: true
---

If there's a Home Assistant box humming away in your workshop, you've already
solved the hardest part of setting up the **local agent**: finding a computer
that's always on and sits on the same network as your printers.

The agent is the small program that talks to your printers over your own
network and tells BolloPrint what it sees. On Home Assistant it installs as
**an app**, from Home Assistant's own app store, and you link it to your
workshop with one button.

- **No codes or keys to copy**: you link it from its page and confirm in BolloPrint.
- **You don't touch the router**: no open ports, no fixed IP.
- **It looks after itself**: the agent updates on its own, and the app updates
  whenever Home Assistant offers it.

## What you need

- **Home Assistant OS**. That's the installation type with an app store. If your
  Home Assistant runs in Docker ("Container"), it has no apps: install the agent
  with Docker instead, as explained in
  [the Docker article](/blog/install-bolloprint-agent-docker).
- **A 64-bit machine**: a mini-PC or PC with an Intel or AMD processor, a
  Raspberry Pi 4 or 5, or a Home Assistant Green or Yellow. A Raspberry Pi 3 or
  any 32-bit system won't do.
- Home Assistant **on the same network as your printers**. If it runs in a
  virtual machine, give it a **bridged** network, not NAT.
- To be the **owner** of the workshop in BolloPrint: the agent can only be
  linked to a workshop you own.

## 1. Add BolloPrint to your Home Assistant

There are two ways to add it. Both end in the same place.

### Option A: with the button (automatic)

From a computer or phone on your workshop network, open BolloPrint and go to
**Settings → Printers → Local agent → New agent**. Under **With a package or an
installer**, choose **Home Assistant** and click **Add to Home Assistant**.

![The Home Assistant card in BolloPrint, with the Add to Home Assistant button and the three install steps](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

The button opens **My Home Assistant**, a Home Assistant page that forwards you
to your own Home Assistant. It doesn't know where yours is, so **the first time
it asks for its address**: the same one you type in your browser to open Home
Assistant, something like `http://homeassistant.local:8123` or
`http://192.168.1.50:8123`. It's only kept in that browser.

![My Home Assistant asking for the address of your Home Assistant, with the note that it's only stored in your browser](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

From then on it shows **Your instance URL** with that address (the pencil
changes it) and you just click **Open link**.

![My Home Assistant ready to open the link in your Home Assistant, with the saved address below](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Your Home Assistant asks whether you want to add BolloPrint's app repository
(`github.com/bolloprint/agent-home-assistant`). Click **Add**.

![Home Assistant asking to add the BolloPrint app repository](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Option B: by hand

If the button doesn't take you to your Home Assistant (another browser, a
different address), add the repository yourself:

1. In Home Assistant go to **Settings → Apps → App store**.
2. Open the **⋮** menu in the top right corner and choose **Repositories**.

![The App store's ⋮ menu with Repositories](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Click **Add**, paste `https://github.com/bolloprint/agent-home-assistant`
   and click **Add**.

![The Add repository dialog with BolloPrint's repository address](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

BolloPrint then gets its own section in the store.

## 2. Install and start the app

**BolloPrint Agent** now appears in the app store, in its own BolloPrint
section: it's the one with the BolloPrint dog. Open it and click **Install**.
Home Assistant prepares the app itself, which takes a minute or two.

![The BolloPrint Agent app in Home Assistant, ready to install](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Then click **Start**, and leave **Start on boot** switched on so the agent comes
back by itself every time Home Assistant restarts.

![The app running, with Start on boot switched on and the Open Web UI button](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Link it with your workshop

Click **Open Web UI** on the app page. The agent's own page opens in a new tab.
It says the agent doesn't belong to any workshop yet, and shows a short code.

![The agent's page, with its code and the Link with BolloPrint button](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Click **Link with BolloPrint**. You land in BolloPrint (sign in if it asks):

1. Choose the workshop.
2. Check that the code is **the same one** the agent's page shows.
3. Check the name it suggests for the agent, change it if you like, and confirm.

![Confirming the link in BolloPrint: the workshop, the code and the agent's name](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

You're sent back to the agent's page, which now says it's linked to your
workshop. In BolloPrint, under **Settings → Printers → Local agent**, the agent
appears **Online** within a minute, with the Home Assistant logo, and starts
looking for your printers.

![The Home Assistant agent in BolloPrint's list of local agents: Online, with the Home Assistant logo and its version](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Do it from the workshop network
The agent's page only opens inside your local network. If you reach Home
Assistant from outside (remote access or a VPN), **Open Web UI** won't load.
Link it from a computer or phone that's on the workshop network.
:::

There's nothing to create in BolloPrint: confirming the link is what adds the
agent to the list.

## If port 8257 is already taken

The agent's page uses port **8257** on the Home Assistant machine. If something
else is already using it, the app stops right after starting and its **Log** tab
says `address already in use`. Open the app's **Configuration** tab, put another
number under **Network** (8364, for example), click **Save** and accept when Home
Assistant offers to restart the app. **Open Web UI** follows the new port, and
the agent stays linked.

## Keeping it up to date

Two things get updated here, and you'll hardly ever have to do anything:

- **The agent**, the part that talks to your printers, updates itself whenever
  BolloPrint releases a new version.
- **The app**, the part that runs the agent inside Home Assistant, updates when
  Home Assistant tells you there's a new version of **BolloPrint Agent**: click
  **Update** on its page, or switch on **Auto update** and forget about it.

Updating never unlinks the agent. Its identity lives in the app's data, which is
also part of your Home Assistant backups.

## Moving it or removing it

If you reinstall the app or move it to **another Home Assistant**, link it again:
it becomes a **new agent**. Add your printers to it and they move across with
their number and their whole history. Then delete the old agent, which will have
been left without printers.

To remove it for good, delete the agent in BolloPrint first (**⋮** → **Delete**
on its row). Within seconds its page goes back to offering **Link with
BolloPrint**. Then uninstall the app in Home Assistant, and remove the
repository from **Repositories** if you no longer need it.

If you uninstall the app without deleting the agent first, it stays in
BolloPrint as **Offline**: delete it from its **⋮** menu.

## Something not working?

The app's **Log** tab in Home Assistant is the first place to look: it tells you
what the agent is doing and, if it stops, why. The most common snags:

- **The app doesn't show up in the store**: in the app store, **⋮** → **Check
  for updates** and reload the page.
- **It won't install**: the machine is 32-bit. The app needs 64-bit.
- **No printers found**: Home Assistant and the printers aren't on the same
  network, or the virtual machine uses NAT. Add them by IP and they work just
  the same.
- **Your workshop isn't listed when linking**: only the workshop owner can link
  an agent.

To add your printers brand by brand, follow the
[local network tutorial](/blog/connect-printers-local-network-agent). Everything else, step by step, is in the guide
[**Agent on Home Assistant**](/help/agente-en-home-assistant).

Enjoy having your printers in view, with Home Assistant as the bridge.

![Bollo, the BolloPrint mascot, next to the Home Assistant logo](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
