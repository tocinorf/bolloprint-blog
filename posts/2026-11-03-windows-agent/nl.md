---
slug: install-bolloprint-agent-windows
title: "Windows: verbind al je 3D-printers"
description: "Een pc in de werkplaats die altijd aanstaat? Installeer de agent, koppel hem en verbind je Bambu Lab, Prusa of Klipper via je lokale netwerk, zonder cloud."
date: 2026-12-20
updated: 2026-12-20
tags: [handleidingen]
---

Bijna elke werkplaats heeft er een: de pc in de hoek waarop de slicer draait,
die de verzendlabels print en die eigenlijk nooit uitgaat. Meer heeft de
**lokale agent** niet nodig.

De agent is het kleine programma dat via je eigen netwerk met je printers praat
en BolloPrint vertelt wat hij ziet. Op Windows installeer je hem zoals elk ander
programma, hij draait ongemerkt op de achtergrond en je koppelt hem met één klik
aan je werkplaats.

- **Geen codes of sleutels om te kopiëren**: je koppelt hem vanaf zijn pagina en bevestigt in BolloPrint.
- **Geen Docker**: het is een gewoon Windows-installatieprogramma.
- **Je verandert niets aan je router**: geen open poorten, geen vast IP-adres.
- **Hij werkt zichzelf bij**: als er een nieuwe versie uitkomt, installeert hij die zelf.

## Wat je nodig hebt

- Een **pc met Windows 10 of 11, 64-bits**, met een Intel- of AMD-processor.
- Dat die pc **altijd aanstaat** en **in hetzelfde netwerk als je printers** zit.
  Gaat hij in slaapstand, dan ziet BolloPrint je printers niet meer tot hij terug is.
- Dat je er **programma's op mag installeren**: Windows vraagt je om
  beheerdersrechten.
- Dat je de **eigenaar** van de werkplaats in BolloPrint bent: alleen de eigenaar
  kan een agent toevoegen.

Je hoeft vooraf niets in BolloPrint aan te maken. De agent wordt aan je
werkplaats toegevoegd zodra je hem koppelt.

## 1. Download het installatieprogramma vanuit BolloPrint

Ga in BolloPrint naar **Instellingen → Printers**, open het tabblad **Lokale
agent** en klik op **Nieuwe agent**. Kies bij **Met een pakket of een
installatieprogramma** voor **Windows** en klik op **Downloaden voor Windows**.

![De Windows-kaart in het venster Nieuwe agent van BolloPrint: de knop Downloaden voor Windows en de drie stappen van Zo installeer je hem](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

De kaart vat in drie stappen samen wat er nu komt. Daar hoef je niets aan te
maken of in te vullen: de agent verschijnt vanzelf in die lijst zodra je hem
koppelt.

Download hem altijd daar: dat is steeds de juiste versie. Waarschuwt de browser
dat dit bestand niet vaak wordt gedownload, kies dan **Behouden**.

## 2. Kom langs de waarschuwing van Windows

Ons installatieprogramma heeft nog geen digitale handtekening, dus Windows
behandelt het als een onbekend programma. Als je het opent, zie je een blauw
scherm: **Uw pc is beveiligd door Windows**. Dat is normaal:

1. Klik op **Meer informatie**.

![De SmartScreen-waarschuwing van Windows, met Meer informatie gemarkeerd](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Klik op **Toch uitvoeren**.

![Windows SmartScreen na Meer informatie, met de knop Toch uitvoeren](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Daarna vraagt Windows of je deze app toestaat wijzigingen aan te brengen op je
apparaat. Klik op **Ja**: de agent heeft dat nodig om zich als service te
installeren en je printers in het netwerk te mogen vinden.

:::warning Verschijnt “Toch uitvoeren” niet?
Dan staat op je pc **Slim app-beheer** (*Smart App Control*) aan. Dat blokkeert
programma's zonder handtekening en laat geen uitzonderingen toe. We raden je af
om het uit te zetten. Zet de agent liever op **een ander apparaat in hetzelfde
netwerk dat altijd aanstaat** (een NAS, een Raspberry Pi, een andere pc): je
vindt ze allemaal in de
[handleiding voor het lokale netwerk](/blog/connect-printers-local-network-agent).
:::

## 3. Volg de wizard

Hij is kort:

1. Kies de taal en laat de voorgestelde map staan.
2. Laat bij **Pagina van de agent** de poort op **8257** staan. Je hoeft hem
   alleen te veranderen als een ander programma op de pc hem al gebruikt; probeer in dat geval **8364**.
3. Klik op **Installeren**.

![De stap van de wizard voor de pagina van de agent, met de poort op 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

Laat aan het eind het vakje **De pagina van de agent openen om hem te
koppelen** aangevinkt en klik op **Voltooien**.

![De laatste stap van de wizard, met De pagina van de agent openen om hem te koppelen aangevinkt](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

Op dit moment draait de agent al als Windows-service: hij start op met de pc,
blijft werken ook als niemand is aangemeld en heeft een klein
**BolloPrint-pictogram** naast de klok.

## 4. Koppel hem aan je werkplaats

De pagina van de agent opent in je browser. Er staat dat de agent nog bij geen
enkele werkplaats hoort, en je ziet een korte **code**. Let daar goed op en klik
op **Koppelen met BolloPrint**.

![De pagina van de agent, met zijn code en de knop Koppelen met BolloPrint](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

BolloPrint gaat open. Log in met het account van de eigenaar als je nog niet
was ingelogd. Ben je eigenaar van meerdere werkplaatsen, dan krijg je de vraag
**Aan welke werkplaats voeg je hem toe?**

![Kiezen aan welke werkplaats je de agent toevoegt](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Daarna zie je de bevestiging: de naam van je pc en een **code**. Controleer of
het dezelfde code is als op de pagina van de agent, geef de agent een naam die
je herkent (liever waar hij staat, zoals “Kantoor”, dan “Agent 1”) en klik op
**Toevoegen aan werkplaats**.

![Bevestigen in BolloPrint: de pc, de code die overeenkomt en de naam van de agent](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Alleen als je zelf op de knop hebt geklikt
Bevestig alleen als je net op je eigen pc op **Koppelen met BolloPrint** hebt
geklikt. Heeft iemand je een link gestuurd om “een agent toe te voegen”, sluit
hem dan.
:::

## 5. Controleer of het werkt

Je komt uit bij **Instellingen → Printers → Lokale agent**, met je nieuwe agent
in de lijst, op **Online**, met het Windows-logo. Op de pagina van de agent, op
je pc, staat nu **Gekoppeld aan** en de naam van je werkplaats.

![De Windows-agent op Online in BolloPrint, met het Windows-logo en zijn versie](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

Binnen een paar minuten verschijnen de printers die hij in je netwerk vindt bij
**Printers op het lokale netwerk** (klik op **Nu zoeken** als je er net een hebt
aangezet). Voeg de printers toe die je wilt: de
[handleiding voor het lokale netwerk](/blog/connect-printers-local-network-agent)
neemt je merk voor merk mee.

## Het pictogram naast de klok

Het BolloPrint-pictogram is je snelkoppeling naar de agent. Met één klik open je
de pagina van de agent; met de rechtermuisknop zie je of de agent draait, kun je
hem verwijderen of het pictogram verbergen. Zie je het niet naast de klok, dan
zit het onder het pijltje **^** van de verborgen pictogrammen.

![Het menu van het BolloPrint-pictogram op de taakbalk van Windows](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Het pictogram verbergen stopt niets: de agent blijft werken en het pictogram komt
terug de volgende keer dat je je aanmeldt. Je vindt ook **BolloPrint-agent** in
het Startmenu.

## Up-to-date houden

Je hoeft niets te doen. Komt er een nieuwe versie uit, dan downloadt de agent
die, controleert hij dat die echt van ons is en herstart hij ermee. Je printers,
hun geschiedenis en de koppeling met je werkplaats blijven zoals ze zijn.

Wil je hem ooit zelf bijwerken, download het installatieprogramma dan opnieuw op
dezelfde plek en installeer het **over** de versie heen die je hebt. Het onthoudt
je map en je poort, dus het is **Volgende** tot het eind, en het blijft dezelfde
agent in dezelfde werkplaats. Je hoeft hem niet eerst te verwijderen of opnieuw
te koppelen.

## Verhuizen of weghalen

Opnieuw installeren op **dezelfde pc** verandert niets: de agent weet wie hij is
en komt gekoppeld terug.

Naar **een andere pc** verhuizen betekent een nieuwe agent neerzetten: installeer
hem daar, koppel hem en voeg je printers aan hem toe. Ze gaan over met hun hele
geschiedenis. Verwijder daarna de oude agent in BolloPrint (**⋮** → **Verwijderen**
in zijn regel) en verwijder hem van de oude pc.

Om hem uit je werkplaats te halen, verwijder je hem in BolloPrint (**⋮** →
**Verwijderen** in zijn regel). De agent merkt dat binnen een paar seconden en
zijn pagina biedt weer **Koppelen met BolloPrint** aan; koppel je hem opnieuw,
dan komt hij binnen als een nieuwe agent.

Om hem te verwijderen van je pc: rechtsklik op het BolloPrint-pictogram →
**Verwijderen…**, of ga naar **Windows-instellingen → Apps → Geïnstalleerde
apps**, zoek **BolloPrint Agent** en verwijder hem daar. Het programma, de
service, het pictogram en zijn uitzondering in de firewall worden verwijderd. Ga
je hem niet meer gebruiken, verwijder hem dan ook in BolloPrint.

## Werkt er iets niet?

- **De pagina van de agent opent niet**: klik met de rechtermuisknop op het
  BolloPrint-pictogram. Staat er dat de agent niet reageert, start de pc dan
  opnieuw op. Helpt dat niet, dan gebruikt misschien een ander programma de
  poort: doorloop het installatieprogramma opnieuw en kies **8364**.
- **“De link is verlopen of al gebruikt”**: de bevestiging is maar een paar
  minuten geldig. Klik opnieuw op **Koppelen met BolloPrint**.
- **Je werkplaats staat er niet bij als je koppelt**: alleen de eigenaar van de
  werkplaats kan een agent koppelen.
- **Hij vindt geen printers**: de pc en de printers zitten niet in hetzelfde
  netwerk (een VPN, het gastnetwerk of een aparte wifi houdt dat tegen). Voeg ze
  toe via IP en ze werken net zo goed.
- **Elke nacht valt de verbinding weg**: de pc gaat in slaapstand. Stel in
  **Windows-instellingen → Systeem → Energie** in dat hij nooit in slaapstand
  gaat als hij op netstroom is aangesloten.

Al het andere, stap voor stap, staat in de handleiding
[**Agent op Windows**](/help/agente-en-windows).

Veel plezier met je printers in beeld, met de pc van de werkplaats als brug.

![Bollo, de mascotte van BolloPrint, naast het Windows-logo](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
