---
slug: connect-printers-local-network-agent
title: "Verbind je 3D-printers via je eigen netwerk, zonder cloud"
description: "Met BolloPrint verbind je Prusa, Klipper, Elegoo, Anycubic en Bambu Lab (in LAN-modus) via je lokale netwerk, zonder Bambu Cloud: elke print en zijn camera in één overzicht."
date: 2026-10-12
updated: 2026-12-20
tags: [handleidingen]
cover: 01-portada.webp
---

Je printers staan in de werkplaats, maar jij niet altijd. En om te weten of er
een nog print, of het goed is gegaan of dat er nog materiaal in zit, moet je
ervoor staan.

Daarvoor is er de **lokale agent**: een klein programma dat op een computer in je
werkplaats draait, via je eigen netwerk met je printers praat en BolloPrint
vertelt wat hij ziet.

- **Je verandert niets aan je router**: geen open poorten, geen vast IP-adres,
  geen firewall.
- **Hij is heel licht**: elke computer die toch al aanstaat, is genoeg.
- **Eén is genoeg voor je hele vloot**, hoe groot die ook is.
- **Hij werkt zichzelf bij**: als er een nieuwe versie uitkomt, installeert hij
  die zelf.

::animation{id="local-agent"}

## Waar je hem installeert

De agent draait op **elke computer in de werkplaats die je niet uitzet**. Je
hoeft niets te kopen: bijna altijd volstaat iets wat je al hebt. Het mooist is
het als hij **op hetzelfde netwerk zit als de printers**, want dan vindt hij ze
zelf. Lukt dat niet, dan voeg je ze met de hand toe en werken ze precies zo.

Kies de jouwe. Elke handleiding neemt je stap voor stap mee:

- **[Windows-pc](/blog/install-bolloprint-agent-windows)**: een installatieprogramma, zoals bij elk ander programma.
- **[Synology](/blog/install-bolloprint-agent-synology)**: een DSM-pakket uit het Package Center.
- **[QNAP](/help/agente-en-qnap)**: een app uit het App Center.
- **[TrueNAS](/help/agente-en-truenas)**: een app die je installeert door een YAML te plakken.
- **[Home Assistant](/blog/install-bolloprint-agent-home-assistant)**: een app voor Home Assistant OS.
- **[Docker](/blog/install-bolloprint-agent-docker)**: op elke computer met Docker of Portainer, zoals een mini-pc, een Raspberry Pi of een server.
- **[Kubernetes](/help/agente-en-kubernetes)**: als je al een cluster hebt, k3s inbegrepen.

Bij de eerste vijf installeer je hem zoals elke andere app op je apparaat, open
je zijn pagina en klik je op **Koppelen met BolloPrint**: geen codes om te
kopiëren. Bij Docker en Kubernetes geeft BolloPrint je een **manifest** met de
sleutels van de agent er al in, en dat plak je op je computer.

:::info 💡 Heeft je apparaat een pakket, gebruik dan het pakket
Het installeert in minder stappen en koppelt met één klik. Docker is de optie
voor al het andere.
:::

## Maak de agent aan in BolloPrint

Alle handleidingen beginnen op dezelfde plek: **Instellingen → Printers**. Je
ziet drie tabbladen: **Printers** (al je machines, hoe ze ook binnenkomen),
**Lokale agent** en **Bambu Cloud**. Open **Lokale agent**, klik op **Nieuwe
agent** en kies waar je hem gaat installeren.

![Het tabblad Lokale agent, met twee agents online en de knop Nieuwe agent](/blog/media/2026-09-08-impresoras-red-local-agente/02-nuevo-agente-en.png)

Heb je meer dan één agent, **noem hem dan naar waar hij staat, niet naar wat
hij is**: “Begane grond” of “Hal 2” zeggen je over zes maanden nog iets;
“Agent 1” niet.

## Controleer of hij online is

Ben je klaar met de handleiding voor je apparaat, ga dan terug naar BolloPrint:
binnen een minuut springt de agent op **Online**, met de naam van de computer
waarop hij draait en de versie die hij heeft.

![De agent met de status Online](/blog/media/2026-09-08-impresoras-red-local-agente/05-en-linea-en.png)

Gebeurt dat niet, dan heeft de computer bijna altijd **geen internet** of
blokkeert een **firewall** het uitgaande verkeer. Wil je zien wat de agent zelf
meldt, open hem dan met **Bewerken**: het tabblad **Status** geeft alle details.

## Je printers verschijnen vanzelf

Vanaf dat moment **zoekt de agent elke 15 minuten zelf naar printers op je
netwerk**. Vindt hij er een, dan meldt hij dat boven de tabbladen en zie je hem
onderaan bij **Printers op het lokale netwerk**, met merk en model. Jij beslist:

- **Toevoegen**: je zet hem erbij en hij begint te rapporteren.
- **Negeren**: hij is niet van jou of je wilt hem hier niet.

![Een door de agent gevonden printer, met de knoppen Negeren en Toevoegen, en daarboven Nu zoeken en Toevoegen via IP](/blog/media/2026-09-08-impresoras-red-local-agente/06-encontradas-en.png)

Heb je net een machine aangezet en wil je niet wachten, klik dan op **Nu
zoeken**. Als een printer om een code gaat vragen, staat dat al in de rij
(“vraagt om de toegangscode”), zodat je hem bij de hand hebt.

## Verschijnt er een niet, voeg hem dan zelf toe

Dat een printer niet vanzelf verschijnt, is in twee gevallen **normaal**:

- **Hij zit op een ander netwerk.** De signalen van printers gaan niet van het
  ene netwerk naar het andere.
- **De agent draait in Docker Desktop**, op Windows of Mac. Daar draait Docker
  in een virtuele machine. Met het Windows-installatieprogramma gebeurt dat niet.

Je verliest er niets door: je voegt hem zelf toe en hij werkt precies hetzelfde,
met camera en bediening als die machine dat heeft. Klik op **Toevoegen via IP**.
Het zijn drie stappen.

### 1. Kies het merk

Kies het merk van je printer: elk merk heeft zijn eigen kaart, en de merken met
een logo staan vooraan. Je hoeft niet te weten hoe je machine communiceert; daar
zorgen wij voor. Kies je **Elegoo**, dan vragen we **Welke Elegoo heb je?**,
want dat merk heeft meerdere families. **Klipper** en **Andere harsprinter
(ChituBox)** staan helemaal aan het eind, onder **Generiek**, voor een eigen bouw
of een merk dat niet in de lijst staat.

Twijfel je of je model werkt, dan staat onderaan **Twijfel je? Bekijk de lijst met
compatibele printers**; en staat je printer er niet bij, laat het ons dan weten op
Discord.

![De eerste stap van Printer toevoegen via IP: de merken die je kunt verbinden](/blog/media/2026-09-08-impresoras-red-local-agente/08-anadir-marca-en.png)

### 2. Vul de gegevens in

Alleen wat echt nodig is:

- **Welke agent verbindt hem?**, als je er meer dan één hebt. Je kunt alleen een
  agent kiezen die online is.
- **IP van de printer**. Die zie je op het scherm van de printer (Instellingen →
  Netwerk) of in je router.
- **De code van de printer**, als dat merk erom vraagt. Het veld heet zoals de
  fabrikant het noemt: bij een Bambu **LAN-toegangscode**.
- **Naam**, als je hem een eigen naam wilt geven. Dat is optioneel.

**Model en serienummer vul je niet in**: die vraagt de agent aan de printer. De
verplichte velden hebben een **rood sterretje** en worden rood gemarkeerd zolang
ze leeg zijn. Onderaan vertelt het vak **Let op** je wat je bij dat merk moet
voorbereiden voordat je verbindt.

![De tweede stap: de agent, het IP-adres, de verplichte LAN-toegangscode en het vak Let op](/blog/media/2026-09-08-impresoras-red-local-agente/09-anadir-datos-en.png)

### 3. Verbind

Klik op **Verbinden** en je ziet hoe het vordert: de agent krijgt het verzoek,
zoekt de printer op dat adres en maakt verbinding. Als het klaar is, zie je
**“Verbonden. Hij staat nu in je printerlijst.”**

![De derde stap: de printer verbonden en al in de lijst](/blog/media/2026-09-08-impresoras-red-local-agente/10-anadir-conexion-en.png)

Gaat er iets mis, dan zeggen we je dat **in gewone woorden**: wat er aan de hand
is en wat je moet controleren (dat er niets reageert op dat IP-adres, dat de
printer de code weigert…). Met **Terug** pas je het gegeven aan en probeer je het
opnieuw. Het oorspronkelijke bericht van de printer zit ingeklapt onder
**Technische details tonen**: als je ons schrijft, kopieer dat dan voor ons, dan
zien we het sneller.

:::info 💡 Reserveer het IP-adres in je router
Als de router het adres van een printer verandert, zoeken we hem vanzelf
opnieuw, maar een tijdje is hij offline. Door het adres te reserveren voorkom je
dat gat. Dat is een instelling van je router, niet van BolloPrint.
:::

## Wat elk merk van je vraagt

Hier ontstaan de meeste vragen. Het is hetzelfde wat stap 2 je in het kort
laat zien:

| Merk | Wat je op de machine moet doen | Camera | Kun je pauzeren en annuleren? |
|---|---|---|---|
| **Bambu Lab** | De **LAN-modus** aanzetten op het scherm (Instellingen → Netwerk) en de **LAN-toegangscode** gebruiken die je daar ziet | Ja | Ja, als je ook de **Ontwikkelaarsmodus** aanzet |
| **Prusa** (bèta: MK4, MK3.5, MK3.9, MINI, XL, CORE One) | **PrusaLink** aanzetten en het **wachtwoord** gebruiken dat hij toont (niet dat van Prusa Connect) | Nee | Ja |
| **Elegoo** (Saturn, Mars, Jupiter, Centauri Carbon) en **andere harsprinters (ChituBox)** | Niets, ze vragen geen wachtwoord | Bij de modellen die er een hebben | Ja |
| **Elegoo Centauri Carbon 2** | Niets; alleen als je op het scherm een code hebt ingesteld, vul je die in | Ja | Nee |
| **Anycubic** (bèta: Kobra 3, Kobra S1, Kobra 4, Kobra X) | De **LAN-modus** aanzetten (Instellingen → Netwerk). Daarmee gebruikt de printer de cloud en de app van Anycubic niet meer | Nee | Nee |
| **FlashForge** (bèta: Adventurer 5M, 5M Pro, AD5X, Creator 5) | **LAN Only** aanzetten en de verificatiecode uit het netwerkmenu gebruiken | Ja | Nee |
| **Snapmaker** (U1) | Niets | Ja | Ja |
| **Klipper** (QIDI, Sovol, Voron, RatRig, Creality K1…) | Meestal niets: alleen als je een API-sleutel in Moonraker hebt ingesteld | Ja, als je Klipper een webcam heeft | Ja |

:::warning ⚠️ Bambu Lab: de toegangscode verandert
Elke keer dat je de LAN-modus of de Ontwikkelaarsmodus aan- of uitzet, **maakt
Bambu een nieuwe code aan**. Als een Bambu die goed werkte opeens geen verbinding
meer maakt, is dat negen van de tien keer de reden: kijk opnieuw naar de code op
het scherm en werk hem bij in BolloPrint. En houd er rekening mee dat de
**Ontwikkelaarsmodus** de printer loskoppelt van Bambu Cloud: vanaf dat moment
zie je hem alleen nog via de agent.
:::

:::info 💡 Staat je model niet in de tabel?
Bekijk de [compatibele printers](/help/impresoras-compatibles). Draait er
**Klipper** op (elke zelfgebouwde of aangepaste machine), dan is hij compatibel,
ook al staat het merk in geen enkele lijst.
:::

## Wat de lokale agent je oplevert

Met de agent aan de slag krijg je:

- **Bijna alle merken**: Bambu Lab, Prusa, Elegoo, Anycubic, FlashForge,
  Snapmaker en alles waar Klipper op draait. De cloud biedt dat niet, want die
  bestaat alleen voor Bambu Lab.
- **Camera**: live zolang je de pagina open hebt, een foto wanneer je wilt en een
  eindfoto die in de geschiedenis van elke print wordt bewaard. Het is geen
  camerabewaking: er wordt niets opgenomen.
- **Bediening**: pauzeren, hervatten en annuleren vanuit BolloPrint, zonder naar
  de machine te lopen, bij de printers die het toestaan (zie de tabel hierboven).
  Bij Bambu Lab met de printer in **LAN-modus** en **Ontwikkelaarsmodus**.
- **Bestand tegen internetstoringen**: valt je verbinding weg, dan **blijft de
  agent de printers uitlezen en houdt hij bij wat er gebeurt**. Zodra de
  verbinding terug is, stuurt hij alles door en mis je die uren geschiedenis
  niet.
- **Onafhankelijkheid van de fabrikant** en van de vraag of zijn cloud blijft
  werken.

Wat via geen enkele route kan, is **printopdrachten versturen**: het bestand stuur
je nog steeds vanuit je slicer.

## Veelgestelde vragen

De vragen die we het vaakst krijgen.

### Moet ik poorten openzetten in mijn router?

Nee. Geen poorten, geen vast IP-adres en geen firewallregels. Het werkt achter een
gewone thuisrouter.

### Heb ik per printer een agent nodig?

Nee. **Eén agent regelt je hele vloot.** Meerdere agents zijn alleen zinvol als je
twee locaties of twee gescheiden netwerken hebt. In dat geval vraagt **Toevoegen
via IP** je welke agent de printer verbindt.

### Wat gebeurt er als ik de computer uitzet of als er een nieuwe versie uitkomt?

Als je hem weer aanzet, komt de agent vanzelf terug. Hij werkt zichzelf ook bij:
als er een nieuwe versie uitkomt, downloadt hij die en start hij ermee opnieuw,
zonder dat je ergens aan hoeft te komen. Je hoeft alleen iets te doen als
we je dat op het scherm laten weten.

### Waarom kan ik niet op “Toevoegen via IP” klikken?

Omdat geen van je agents verbonden is, en dat staat ook onder de knop. Heb je hem
nog niet geïnstalleerd, volg dan de handleiding voor je apparaat; werkte hij al,
controleer dan of de computer aanstaat en internet heeft.

:::info 💡 Hulp nodig?
Schrijf ons via de [contactpagina](/contact) of open een draad op
[onze Discord](/help/soporte). Als je ons vertelt welke printers je
hebt, zeggen we je precies wat je met elk ervan moet doen.
:::

Veel plezier met je hele vloot in beeld, waar je ook bent.

![Bollo, de mascotte van BolloPrint, met een werkplaatsbril, voor een 3D-printfarm aan het werk](/blog/media/2026-09-08-impresoras-red-local-agente/07-bollo.webp "60%")

## Gerelateerde documentatie

- [Printers verbinden](/help/conectar-impresoras): de twee routes en welke bij je past
- [De lokale agent](/help/el-agente-local): de volledige naslag, met alle apparaten waarop hij draait
- [Verbindingstypen](/help/tipos-de-conexion): wat elke printerfamilie mogelijk maakt
- [Compatibele printers](/help/impresoras-compatibles): zoek hier je model
