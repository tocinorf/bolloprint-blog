---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: verbind al je 3D-printers"
description: "De agent als app voor Home Assistant OS: voeg hem toe met één knop, koppel hem en verbind je Bambu Lab, Prusa of Klipper via je lokale netwerk."
date: 2027-01-02
updated: 2027-01-02
tags: [handleidingen]
---

Staat er in je werkplaats een Home Assistant die dag en nacht aan staat, dan heb
je het lastigste deel van het opzetten van de **lokale agent** al opgelost: een
computer vinden die altijd draait en in hetzelfde netwerk zit als je printers.

De agent is het kleine programma dat via je eigen netwerk met je printers praat
en BolloPrint vertelt wat hij ziet. In Home Assistant installeer je hem als
**een app**, vanuit de eigen app-store van Home Assistant, en je koppelt hem met
één knop aan je werkplaats.

- **Geen codes of sleutels om over te nemen**: je koppelt hem vanaf zijn pagina
  en bevestigt in BolloPrint.
- **Je verandert niets aan je router**: geen open poorten, geen vast IP-adres.
- **Hij zorgt voor zichzelf**: de agent werkt zichzelf bij, en de app zodra Home
  Assistant je dat aanbiedt.

## Wat je nodig hebt

- **Home Assistant OS**, de installatie waar een app-store bij zit. Draait je
  Home Assistant in Docker (“Container”), dan heeft hij geen apps: installeer de
  agent dan met Docker, zoals
  [het artikel over Docker](/blog/install-bolloprint-agent-docker) uitlegt.
- **Een 64-bits apparaat**: een mini-pc of een pc met Intel of AMD, een Raspberry
  Pi 4 of 5, of een Home Assistant Green of Yellow. Een Raspberry Pi 3 of een
  32-bits systeem is niet geschikt.
- Home Assistant moet **in hetzelfde netwerk zitten als je printers**. Draait hij
  in een virtuele machine, dan moet het netwerk daarvan in **bridge**-modus staan,
  niet in NAT.
- Je moet **eigenaar** van de werkplaats zijn in BolloPrint: de agent kan alleen
  worden gekoppeld aan een werkplaats van jou.

## 1. Voeg BolloPrint toe aan je Home Assistant

Er zijn twee manieren om hem toe te voegen. Ze komen allebei op hetzelfde uit.

### Optie A: met de knop (automatisch)

Open BolloPrint vanaf een computer of telefoon die op het netwerk van de
werkplaats zit en ga naar **Instellingen → Printers → Lokale agent → Nieuwe
agent**. Kies onder **Met een pakket of een installatieprogramma** voor **Home
Assistant** en klik op **Toevoegen aan Home Assistant**.

![De kaart Home Assistant in BolloPrint, met de knop Toevoegen aan Home Assistant en de drie installatiestappen](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

De knop opent **My Home Assistant**, een pagina van Home Assistant die je
doorstuurt naar je eigen Home Assistant. Omdat die niet weet waar de jouwe
staat, **vraagt hij de eerste keer het adres**: hetzelfde dat je in je browser
intypt om Home Assistant te openen, iets als `http://homeassistant.local:8123` of
`http://192.168.1.50:8123`. Het wordt alleen in die browser bewaard.

![My Home Assistant vraagt het adres van je Home Assistant, met de melding dat het alleen in je browser wordt bewaard](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

Vanaf dan laat hij **Your instance URL** zien met dat adres (met het potlood
verander je het) en hoef je alleen op **Open link** te klikken.

![My Home Assistant klaar om de link in je Home Assistant te openen, met het bewaarde adres eronder](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Je Home Assistant vraagt of je de app-repository van BolloPrint
(`github.com/bolloprint/agent-home-assistant`) wilt toevoegen. Klik op
**Toevoegen**.

![Home Assistant vraagt of de app-repository van BolloPrint moet worden toegevoegd](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Optie B: met de hand

Brengt de knop je niet bij je Home Assistant (een andere browser, een ander
adres), voeg de repository dan zelf toe:

1. Ga in Home Assistant naar **Instellingen → Apps → App-store**.
2. Open het menu **⋮** rechtsboven en kies **Repositories**.

![Het menu ⋮ van de app-store met Repositories](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Klik op **Toevoegen**, plak `https://github.com/bolloprint/agent-home-assistant`
   en klik op **Toevoegen**.

![Het venster om een repository toe te voegen, met het adres van die van BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

BolloPrint heeft dan een eigen sectie in de winkel.

## 2. Installeer en start de app

**BolloPrint Agent** staat nu in de app-store, in een eigen sectie van
BolloPrint: het is die met de hond van BolloPrint. Open hem en klik op
**Installeren**. Home Assistant zet de app zelf klaar; dat duurt een à twee
minuten.

![De app BolloPrint Agent in Home Assistant, klaar om te installeren](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Klik daarna op **Starten** en laat **Bij systeemstart starten** aan staan, zodat
de agent vanzelf terugkomt elke keer dat Home Assistant opnieuw opstart.

![De app draait, met Bij systeemstart starten aan en de knop Web UI openen](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Koppel hem aan je werkplaats

Klik op de pagina van de app op **Web UI openen**. De pagina van de agent opent
in een nieuw tabblad: daar staat dat hij nog bij geen enkele werkplaats hoort, en
je ziet een korte code.

![De pagina van de agent, met zijn code en de knop Koppelen met BolloPrint](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Klik op **Koppelen met BolloPrint**. Je komt in BolloPrint terecht (log in met je
account als daarom wordt gevraagd):

1. Kies de werkplaats.
2. Controleer of de code **dezelfde** is als op de pagina van de agent.
3. Kijk de naam na die voor de agent wordt voorgesteld, pas hem aan als je wilt
   en bevestig.

![De koppeling bevestigen in BolloPrint: de werkplaats, de code en de naam van de agent](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Je gaat terug naar de pagina van de agent, waar nu staat dat hij aan je
werkplaats is gekoppeld. In BolloPrint, onder **Instellingen → Printers → Lokale
agent**, staat de agent binnen een minuut op **Online**, met het logo van Home
Assistant, en begint hij je printers te zoeken.

![De agent van Home Assistant in de lijst met lokale agents van BolloPrint: Online, met het logo van Home Assistant en zijn versie](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Doe het vanuit het netwerk van de werkplaats
De pagina van de agent opent alleen binnen je lokale netwerk. Kom je van buitenaf
in Home Assistant (via externe toegang of een VPN), dan laadt **Web UI openen**
niet. Koppel hem vanaf een computer of telefoon die op het netwerk van de
werkplaats zit.
:::

In BolloPrint hoef je niets aan te maken: door de koppeling te bevestigen komt de
agent in de lijst.

## Als poort 8257 al bezet is

De pagina van de agent gebruikt poort **8257** van het apparaat waarop Home
Assistant draait. Gebruikt iets anders die al, dan stopt de app meteen na het
starten en staat er in het tabblad **Logboek** `address already in use`. Open het
tabblad **Configuratie** van de app, vul bij **Netwerk** een ander nummer in
(bijvoorbeeld 8364), klik op **Opslaan** en zeg ja als Home Assistant vraagt of
hij de app opnieuw moet starten. **Web UI openen** brengt je dan naar de nieuwe
poort, en de agent blijft gekoppeld.

## Up-to-date houden

Hier worden twee dingen bijgewerkt, en je hoeft er bijna nooit iets voor te doen:

- **De agent**, het deel dat met je printers praat, werkt zichzelf bij elke keer
  dat BolloPrint een nieuwe versie uitbrengt.
- **De app**, het deel dat de agent in Home Assistant laat draaien, wordt
  bijgewerkt als Home Assistant je meldt dat er een nieuwe versie van
  **BolloPrint Agent** is: klik op **Bijwerken** op de pagina van de app, of zet
  **Automatisch bijwerken** aan en vergeet het.

Bijwerken ontkoppelt de agent nooit. Zijn identiteit wordt bewaard in de gegevens
van de app, die ook in de back-ups van Home Assistant terechtkomen.

## Naar een ander apparaat of weghalen

Installeer je de app opnieuw of zet je hem op **een andere Home Assistant**,
koppel hem dan opnieuw: het wordt een **nieuwe agent**. Voeg je printers daarmee
toe en ze gaan mee met hun nummer en hun hele geschiedenis. Verwijder daarna de
oude agent, die dan geen printers meer heeft.

Om hem helemaal weg te halen, verwijder je eerst de agent in BolloPrint (**⋮** →
**Verwijderen** in zijn regel). Binnen een paar seconden biedt zijn pagina weer
**Koppelen met BolloPrint** aan. Verwijder daarna de app in Home Assistant en
haal, als je hem niet meer nodig hebt, de repository weg bij **Repositories**.

Verwijder je de app zonder eerst de agent te verwijderen, dan blijft hij in
BolloPrint staan als **Offline**: verwijder hem via zijn menu **⋮**.

## Werkt er iets niet?

Kijk eerst in het tabblad **Logboek** van de app in Home Assistant: daar staat
wat de agent doet en, als hij stopt, waarom. De meest voorkomende struikelblokken:

- **De app verschijnt niet in de winkel**: kies in de app-store **⋮** → **Op
  updates controleren** en laad de pagina opnieuw.
- **Je kunt hem niet installeren**: het apparaat is 32-bits. De app heeft 64 bits
  nodig.
- **Hij vindt geen enkele printer**: Home Assistant en de printers zitten niet in
  hetzelfde netwerk, of de virtuele machine gebruikt NAT. Voeg ze toe via IP en
  ze werken precies hetzelfde.
- **Bij het koppelen staat je werkplaats er niet bij**: alleen de eigenaar van de
  werkplaats kan een agent koppelen.

Om je printers merk voor merk toe te voegen, volg je de
[handleiding voor het lokale netwerk](/blog/connect-printers-local-network-agent). Al het andere, stap voor stap, staat in de handleiding
[**Agent in Home Assistant**](/help/agente-en-home-assistant).

Veel plezier met je printers in beeld, met Home Assistant als brug.

![Bollo, de mascotte van BolloPrint, naast het logo van Home Assistant](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
