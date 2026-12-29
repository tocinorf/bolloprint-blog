---
slug: install-bolloprint-agent-docker
title: "Docker: verbind al je 3D-printers"
description: "Op een NAS, mini-pc of Raspberry Pi met Docker: plak de docker-compose uit BolloPrint en verbind je Bambu Lab, Prusa of Klipper via je lokale netwerk."
date: 2026-12-29
updated: 2026-12-29
tags: [handleidingen]
---

De **lokale agent** is het kleine programma dat via je eigen netwerk met je
printers praat en BolloPrint vertelt wat hij ziet. Staat er in de werkplaats al
een computer waarop **Docker** draait, dan is dat alles wat de agent nodig heeft.

- **Elke computer met Docker**: een NAS, een mini-pc, de pc van de werkplaats, een
  Raspberry Pi of een server die je al hebt. Ook met **Portainer**.
- **Eén bestand, al ingevuld**: BolloPrint geeft je het manifest met de sleutels
  van je agent erin. Er valt niets te bewerken.
- **Je verandert niets aan je router**: geen open poorten, geen vast IP-adres,
  geen firewallregels.
- **Hij werkt zichzelf bij**: als er een nieuwe versie uitkomt, installeert hij
  die zelf.

:::info 💡 Is je computer een Synology, een QNAP, een TrueNAS, een pc met Windows of Home Assistant?
Kijk dan eerst naar zijn eigen pakket: dat installeer je zoals elke andere app en
je koppelt het met één klik, zonder manifest. Je vindt ze allemaal in de
[handleiding voor het lokale netwerk](/blog/connect-printers-local-network-agent). Docker is voor al het andere.
:::

## Wat je nodig hebt

- Een computer in de werkplaats die **altijd aanstaat**.
- **Docker** met **Docker Compose**, of **Portainer**.
- Het liefst zit de computer **in hetzelfde netwerk als de printers**, zodat de
  agent ze zelf vindt.

De agent is licht: hij heeft geen krachtige computer nodig, het manifest beperkt
hem tot 512 MB geheugen en de image werkt net zo goed op Intel/AMD als op ARM.

:::info 💡 Docker Desktop op Windows of Mac
Daar draait Docker in een virtuele machine die je netwerk niet ziet, dus de
printers worden niet vanzelf gevonden. De agent werkt precies hetzelfde; je voegt
alleen elke printer toe via zijn IP-adres. Op Windows heeft het
[installatieprogramma voor Windows](/blog/install-bolloprint-agent-windows) die beperking niet.
:::

## 1. Maak de agent aan in BolloPrint

Ga in BolloPrint naar **Instellingen → Printers**, open het tabblad **Lokale
agent** en klik op **Nieuwe agent**. Je krijgt de vraag **Waar ga je hem
installeren?**: kies **Docker**, onder **Met een container**.

![Het venster Nieuwe lokale agent: pakketten voor Synology, QNAP, Windows, Home Assistant en TrueNAS, en Docker en Kubernetes onder Met een container](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Geef hem een naam die je over zes maanden nog iets zegt: **waar hij staat, niet
wat hij is**. “Begane grond” of “Hal 2” zijn goed; “Agent 1” niet. Klik daarna
op **Agent aanmaken**.

![Stap 2 van 3: de naam van de agent, Begane grond, en de knop Agent aanmaken](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Kopieer het manifest

BolloPrint laat je nu het **manifest** zien: een korte `docker-compose.yml` met
de code van je agent, zijn identiteit en de juiste versie **er al in geschreven**.
Laat het tabblad **Docker Compose** geselecteerd, klik op **Kopiëren** en bewaar
het op een veilige plek. Klik daarna op **Opslaan**.

![Het Docker Compose-manifest van de nieuwe agent, met zijn twee sleutels (hier vervaagd) en de knop Kopiëren](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Kopieer het nu: de sleutels worden maar één keer getoond
We bewaren ze niet, dus we kunnen ze je niet nog een keer laten zien. Ben je het
manifest kwijt, geen probleem: open de agent met **Bewerken** (in zijn menu
**⋮**), ga naar **Installatie** en klik op **Sleutels opnieuw genereren**. Heeft
hij nog nooit verbinding gemaakt, dan wordt er niets verbroken.
:::

Er zijn twee regels die je goed kunt begrijpen, ook al ga je ze niet aanraken:

- `BP_AGENT_CODE` en `BP_AGENT_INSTANCE_ID` zijn **de sleutels van de agent**: in
  welke werkplaats hij werkt en wie hij is. Behandel ze als een wachtwoord.
- `network_mode: host` is wat de agent **je netwerk laat zien**, zodat hij de
  printers kan vinden. Er wordt geen enkele poort geopend.

## 3. Start hem op je computer

Plak het manifest **zoals het is**. Kies de manier waarop jij Docker gebruikt:

**Docker Compose.** Maak een map aan, bijvoorbeeld `bolloprint-agent`, sla het
manifest daarin op als `docker-compose.yml` en voer vanuit die map uit:

```
docker compose up -d
```

**Portainer.** Ga naar **Stacks → Add stack**, geef hem de naam
`bolloprint-agent`, plak het manifest in de **Web editor** en klik op **Deploy
the stack**.

Wat je plakt is het hele manifest, en dat ziet er zo uit. In het jouwe staan je
twee sleutels waar hier `<…>` staat: kopieer altijd dat van BolloPrint, niet dit.

```yaml
services:
  bolloprint-agent:
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
    container_name: bolloprint_agent
    restart: unless-stopped
    network_mode: host
    mem_limit: 512m
    pids_limit: 512
    ulimits:
      nofile:
        soft: 65536
        hard: 65536
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    environment:
      BP_AGENT_CODE: <de code van je agent>
      BP_AGENT_INSTANCE_ID: <de identiteit van je agent>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**De containerbeheerder van je NAS.** Heeft je NAS een eigen containerbeheerder
(de **Container Manager** van Synology, bijvoorbeeld), maak dan een nieuw
**project** aan en plak het manifest als zijn `docker-compose.yml`. Het is
Docker Compose met een scherm.

## 4. Controleer of hij online is

Terug in BolloPrint staat er in de regel van de agent **Niet geïnstalleerd** tot
hij voor het eerst verbinding maakt. Dat is geen fout: je hebt hem alleen nog
niet gestart. Zijn knop **Installeren** geeft je de korte versie van deze
stappen, mocht je die nodig hebben.

![De nieuwe Docker-agent, Niet geïnstalleerd, met zijn knop Installeren, boven een andere agent die Online is](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

Binnen een minuut nadat je de container hebt gestart, springt hij op **Online**,
met de naam van de computer waarop hij draait en zijn versie. Hij vraagt je
nergens toestemming voor: deze installatie is al goedgekeurd.

![De Docker-agent op Online, met het Docker-logo, de naam van de computer en zijn versie](/blog/media/2026-11-03-docker-agent/06-online.png)

Komt hij niet online, kijk dan wat de agent op die computer zegt:

```
docker logs bolloprint_agent --tail 50
```

Bijna altijd is het een van deze drie dingen: het manifest is **maar half**
geplakt, de computer heeft **geen internet** of een **firewall** blokkeert het
uitgaande verkeer.

Vanaf hier verschijnen je printers vanzelf bij **Printers op het lokale
netwerk**, klaar om te **Toevoegen**. De rest van de weg, merk voor merk, vind je
in [verbind je printers via je eigen netwerk](/blog/connect-printers-local-network-agent).

## Up-to-date houden

Vanaf versie **2026.1.1** **werkt de agent zichzelf bij**: hij downloadt de nieuwe
versie, controleert dat die echt van ons is en herstart ermee. Dat doet hij nooit
terwijl een van zijn printers aan het printen is. Jij komt niet aan je bestand.

Alleen als BolloPrint je vraagt om met de hand bij te werken (een agent die lang
geleden is geïnstalleerd, van vóór de automatische update) moet je iets doen, en
dat is weinig: verander **alleen de versie** aan het eind van de regel `image:`
en installeer opnieuw.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

De juiste versie is die in de regel `image:` op het tabblad **Installatie** van
de agent (**⋮ → Bewerken**). Daarna, vanuit de map van je `docker-compose.yml`:

```
docker compose pull
docker compose up -d
```

Open in Portainer de stack, verander de versie, zet **Re-pull image and
redeploy** aan en klik op **Update the stack**.

![Het tabblad Installatie van de agent: het manifest met CHANGE_ME in plaats van de sleutels, en Sleutels opnieuw genereren onderaan](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Plak het manifest van het tabblad Installatie niet over je bestand heen
Bij een agent die al bestaat, toont BolloPrint **CHANGE_ME** waar de sleutels
horen, omdat het ze niet bewaart. Plak je dat over je bestand heen, dan raakt de
agent zijn sleutels kwijt. Verander alleen de versie.
:::

## Hem naar een andere computer verhuizen

De identiteit van de agent staat **in het manifest**, dus hetzelfde bestand dat je
op een andere machine start, **is dezelfde agent**, met al zijn printers en zonder
dat je iets hoeft te autoriseren.

1. Stop hem op de oude computer: `docker compose down` in zijn map, of verwijder
   de stack in Portainer.
2. Kopieer de `docker-compose.yml` naar de nieuwe en start hem daar met
   `docker compose up -d`.

Stop de oude **eerst**: twee computers met dezelfde sleutels tegelijk gooien
elkaar steeds opnieuw van de verbinding af.

## Wanneer je de sleutels opnieuw genereert

**Sleutels opnieuw genereren** (op het tabblad **Installatie** van de agent) maakt
een nieuwe code en identiteit aan en toont je een nieuw manifest. Gebruik het
alleen als je **het manifest kwijt bent** of denkt dat **iemand anders je
sleutels heeft**. Het verbreekt meteen de agent die draait, tot je het nieuwe
manifest installeert in plaats van het oude.

Om de agent bij te werken heb je het nooit nodig.

## Veelgestelde vragen

### Heb ik per printer een agent nodig?

Nee. **Eén agent regelt de hele vloot.** Neem er alleen meerdere als je aparte
netwerken of verschillende locaties hebt, één per plek.

### Kan ik hetzelfde manifest op twee computers gebruiken?

Nee. Voor twee computers maak je twee agents aan in BolloPrint, elk met zijn eigen
manifest.

### Wat gebeurt er als ik de computer uitzet?

Niets. Als hij weer aangaat, maakt de agent zelf opnieuw verbinding. En als je
internet uitvalt, blijft de agent de printers uitlezen en stuurt hij alles door
zodra de verbinding terug is.

### Hoe haal ik hem weg?

Verwijder hem in BolloPrint (**⋮ → Verwijderen** in zijn regel) en stop en
verwijder daarna de container op je computer (`docker compose down`). Zijn
printers houden hun nummer en hun geschiedenis als je ze later weer toevoegt.

:::info 💡 Hulp nodig?
Open een aanvraag bij [support](/help/soporte), via **Help** in BolloPrint. De
laatste regels van
`docker logs bolloprint_agent` zijn het eerste waar we je om vragen.
:::

## Gerelateerde documentatie

- [Agent op Docker](/help/agente-en-docker): alle stappen en alle details
- [De lokale agent](/help/el-agente-local): welke installatie bij je past
- [Printers via het lokale netwerk](/help/impresoras-por-red-local): je printers toevoegen
- [Compatibele printers](/help/impresoras-compatibles): zoek je model op
