---
slug: install-bolloprint-agent-docker
title: "Docker: připojte všechny své 3D tiskárny"
description: "Na NAS, mini-PC nebo Raspberry Pi s Dockerem: vložte docker-compose z BolloPrint a připojte Bambu Lab, Prusu či Klipper přes místní síť."
date: 2026-12-29
updated: 2026-12-29
tags: [návody]
---

**Místní agent** je malý program, který komunikuje s vašimi tiskárnami přes vaši
vlastní síť a předává BolloPrint to, co vidí. Pokud už v dílně máte počítač, na
kterém běží **Docker**, ten počítač je všechno, co agent potřebuje.

- **Jakýkoli počítač s Dockerem**: NAS, mini-PC, počítač v dílně, Raspberry Pi
  nebo server, který už máte. Funguje i s **Portainerem**.
- **Jediný soubor, už vyplněný**: BolloPrint vám dá manifest, ve kterém už jsou
  klíče vašeho agenta. Není potřeba nic upravovat.
- **Na router nesaháte**: žádné otevřené porty, žádná pevná IP, žádná pravidla
  firewallu.
- **Aktualizuje se sám**: když vyjde nová verze, sám si ji nainstaluje.

:::info 💡 Je váš počítač Synology, QNAP, TrueNAS, počítač s Windows nebo Home Assistant?
Pak se nejdřív podívejte na jeho balíček: instaluje se jako každá jiná aplikace a
propojí se jedním kliknutím, bez jakéhokoli manifestu. Všechny je najdete v
[návodu k místní síti](/blog/connect-printers-local-network-agent). Docker je na všechno ostatní.
:::

## Co potřebujete

- Počítač v dílně, který je **stále zapnutý**.
- **Docker** s **Docker Compose**, nebo **Portainer**.
- Ideálně by měl být počítač **ve stejné síti jako tiskárny**, aby je agent
  našel sám.

Agent je nenáročný: nepotřebuje výkonný počítač, manifest ho omezuje na 512 MB
paměti a image funguje stejně na Intel/AMD jako na ARM.

:::info 💡 Docker Desktop ve Windows nebo na Macu
Docker tam běží uvnitř virtuálního počítače, který vaši síť nevidí, takže se
tiskárny samy nenajdou. Agent funguje úplně stejně, jen každou tiskárnu přidáte
podle její IP adresy. Ve Windows toto omezení
[instalátor pro Windows](/blog/install-bolloprint-agent-windows) nemá.
:::

## 1. Vytvořte agenta v BolloPrint

V BolloPrint přejděte do **Nastavení → Tiskárny**, otevřete záložku **Místní
agent** a klikněte na **Nový agent**. Zeptá se vás **Kam ho nainstalujete?**:
v části **V kontejneru** zvolte **Docker**.

![Okno Nový místní agent: balíčky pro Synology, QNAP, Windows, Home Assistant a TrueNAS a v části V kontejneru Docker a Kubernetes](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Dejte mu název, který vám bude něco říkat i za šest měsíců: **kde je, ne co
je**. „Přízemí“ nebo „Hala 2“ se hodí, „Agent 1“ ne. Potom klikněte na
**Vytvořit agenta**.

![Krok 2 ze 3: název agenta, Přízemí, a tlačítko Vytvořit agenta](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Zkopírujte manifest

BolloPrint vám teď ukáže **manifest**: krátký `docker-compose.yml`, ve kterém je
kód vašeho agenta, jeho identita a správná verze **už vepsané**. Nechte vybranou
záložku **Docker Compose**, klikněte na **Kopírovat** a uložte ho na bezpečné
místo. Potom klikněte na **Uložit**.

![Manifest Docker Compose nového agenta s jeho dvěma klíči (zde rozmazanými) a tlačítkem Kopírovat](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Zkopírujte ho hned: klíče se zobrazí jen jednou
Neukládáme je, takže vám je už nemůžeme znovu ukázat. Pokud manifest ztratíte,
nic se neděje: otevřete agenta přes **Upravit** (v jeho nabídce **⋮**), přejděte
do části **Nasazení** a klikněte na **Přegenerovat klíče**. Pokud se agent nikdy
nepřipojil, nic se nepřeruší.
:::

Dvěma řádkům je dobré rozumět, i když na ně sahat nebudete:

- `BP_AGENT_CODE` a `BP_AGENT_INSTANCE_ID` jsou **klíče agenta**: ve které
  dílně pracuje a kdo je. Zacházejte s nimi jako s heslem.
- `network_mode: host` umožňuje agentovi **vidět vaši síť** a najít tiskárny.
  Neotevírá žádný port.

## 3. Spusťte ho na svém počítači

Vložte manifest **beze změn**. Zvolte způsob, jakým Docker používáte:

**Docker Compose.** Vytvořte složku, například `bolloprint-agent`, uložte do ní
manifest jako `docker-compose.yml` a z této složky spusťte:

```
docker compose up -d
```

**Portainer.** Přejděte do **Stacks → Add stack**, pojmenujte ho
`bolloprint-agent`, vložte manifest do **Web editor** a klikněte na **Deploy the
stack**.

Vkládáte celý manifest, který vypadá zhruba takto. Ten váš má na místě `<…>`
své dva klíče: vždy kopírujte ten z BolloPrint, ne tento.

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
      BP_AGENT_CODE: <kód vašeho agenta>
      BP_AGENT_INSTANCE_ID: <identita vašeho agenta>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**Správce kontejnerů na vašem NAS.** Pokud má váš NAS vlastního (například
**Container Manager** na Synology), vytvořte nový **projekt** a vložte manifest
jako jeho `docker-compose.yml`. Je to Docker Compose s grafickým rozhraním.

## 4. Zkontrolujte, že je online

Zpátky v BolloPrint je u agenta na jeho řádku **Nenainstalováno**, dokud se
poprvé nepřipojí. Není to chyba: jen jste ho ještě nespustili. Jeho tlačítko
**Instalovat** vám v případě potřeby ukáže zkrácenou verzi těchto kroků.

![Nový agent v Dockeru ve stavu Nenainstalováno, s tlačítkem Instalovat, nad jiným agentem, který je Online](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

Za méně než minutu po spuštění kontejneru se změní na **Online**, s názvem
počítače, na kterém běží, a se svou verzí. O autorizaci vás žádat nebude: tato
instalace je už autorizovaná.

![Agent v Dockeru Online, s logem Dockeru, názvem počítače a svou verzí](/blog/media/2026-11-03-docker-agent/06-online.png)

Pokud se online nezobrazí, podívejte se, co agent na tom počítači hlásí:

```
docker logs bolloprint_agent --tail 50
```

Téměř vždy jde o jednu z těchto tří věcí: manifest byl vložen **jen zčásti**,
počítač **nemá internet**, nebo odchozí provoz blokuje **firewall**.

Odteď se vaše tiskárny samy objeví v sekci **Tiskárny v místní síti**, připravené
k přidání tlačítkem **Přidat**. Zbytek cesty, značku po značce, najdete v návodu
[připojte své tiskárny přes vlastní síť](/blog/connect-printers-local-network-agent).

## Udržujte ho aktuální

Od verze **2026.1.1** se agent **aktualizuje sám**: stáhne novou verzi, ověří,
že je opravdu od nás, a restartuje se s ní. Nikdy to neudělá, dokud některá z
jeho tiskáren tiskne. Na svůj soubor nesaháte.

Něco udělat musíte, jen pokud vás BolloPrint požádá o ruční aktualizaci (u
agenta nainstalovaného už dávno, před zavedením automatických aktualizací), a
není toho moc: změňte **jen verzi** na konci řádku `image:` a znovu ho nasaďte.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

Správná verze je ta na řádku `image:` na záložce **Nasazení** agenta
(**⋮ → Upravit**). Potom ze složky se svým `docker-compose.yml` spusťte:

```
docker compose pull
docker compose up -d
```

V Portaineru otevřete stack, změňte verzi, zapněte **Re-pull image and
redeploy** a klikněte na **Update the stack**.

![Záložka Nasazení agenta: manifest s CHANGE_ME místo klíčů a dole Přegenerovat klíče](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Nevkládejte manifest ze záložky Nasazení přes svůj soubor
U agenta, který už existuje, BolloPrint místo klíčů ukazuje **CHANGE_ME**,
protože je neukládá. Pokud ho vložíte přes svůj soubor, agent o své klíče
přijde. Změňte jen verzi.
:::

## Přesun na jiný počítač

Identita agenta je **přímo v manifestu**, takže stejný soubor spuštěný na jiném
počítači **je stále tentýž agent**, se všemi svými tiskárnami a bez jakékoli
autorizace.

1. Na starém počítači ho zastavte: `docker compose down` v jeho složce, nebo
   smažte stack v Portaineru.
2. Zkopírujte `docker-compose.yml` na nový počítač a spusťte ho tam pomocí
   `docker compose up -d`.

Starý zastavte **dřív**: dva počítače se stejnými klíči najednou si navzájem
pořád přebírají spojení.

## Kdy přegenerovat klíče

**Přegenerovat klíče** (na záložce **Nasazení** agenta) vytvoří nový kód a novou
identitu a ukáže vám nový manifest. Použijte to, jen pokud jste **ztratili
manifest** nebo máte podezření, že **vaše klíče má někdo jiný**. Běžícího agenta
to okamžitě odpojí, dokud místo starého manifestu nenasadíte ten nový.

K aktualizaci agenta to nikdy nepotřebujete.

## Časté dotazy

### Potřebuji pro každou tiskárnu jednoho agenta?

Ne. **Jeden agent obslouží celou flotilu.** Více agentů mějte, jen pokud máte
oddělené sítě nebo různé provozovny, jednoho na každé místo.

### Mohu použít stejný manifest na dvou počítačích?

Ne. Pro dva počítače vytvořte v BolloPrint dva agenty, každého s vlastním
manifestem.

### Co se stane, když počítač vypnu?

Nic. Až se znovu zapne, agent se sám znovu připojí. A pokud vám vypadne
internet, agent dál čte tiskárny a všechno odešle, jakmile je připojení zpět.

### Jak ho odeberu?

Smažte ho v BolloPrint (**⋮ → Smazat** na jeho řádku) a potom na svém počítači
kontejner zastavte a smažte (`docker compose down`). Jeho tiskárny si zachovají
své číslo i historii, pokud je později znovu přidáte.

:::info 💡 Potřebujete pomoc?
Založte požadavek na [podporu](/help/soporte) přes **Nápověda** v BolloPrint.
Poslední řádky
`docker logs bolloprint_agent` jsou první, o co vás požádáme.
:::

## Související dokumentace

- [Agent v Dockeru](/help/agente-en-docker): všechny kroky a všechny podrobnosti
- [Místní agent](/help/el-agente-local): která instalace se vám hodí
- [Tiskárny v místní síti](/help/impresoras-por-red-local): přidání vašich tiskáren
- [Kompatibilní tiskárny](/help/impresoras-compatibles): najděte svůj model
