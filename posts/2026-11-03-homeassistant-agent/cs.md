---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: připojte všechny své 3D tiskárny"
description: "Agent jako aplikace pro Home Assistant OS: přidejte ho jedním tlačítkem, propojte a připojte Bambu Lab, Prusu či Klipper přes místní síť, bez cloudu."
date: 2027-01-02
updated: 2027-01-02
tags: [návody]
---

Pokud vám v dílně ve dne v noci běží Home Assistant, máte nejtěžší část
instalace **místního agenta** vyřešenou: počítač, který je pořád zapnutý a je ve
stejné síti jako vaše tiskárny.

Agent je malý program, který komunikuje s vašimi tiskárnami přes vaši vlastní
síť a předává BolloPrint to, co vidí. V Home Assistantu se instaluje jako
**aplikace**, přímo z obchodu s aplikacemi Home Assistantu, a k vaší dílně se
propojí jedním tlačítkem.

- **Žádné kódy ani klíče ke kopírování**: propojíte ho z jeho stránky a
  potvrdíte v BolloPrint.
- **Na router nesaháte**: žádné otevřené porty ani pevná IP.
- **Stará se sám o sebe**: agent se aktualizuje sám a aplikace ve chvíli, kdy
  vám to Home Assistant nabídne.

## Co potřebujete

- **Home Assistant OS**, tedy instalaci, která má obchod s aplikacemi. Pokud váš
  Home Assistant běží v Dockeru („Container“), aplikace nemá: nainstalujte
  agenta přes Docker, jak popisuje
  [článek o Dockeru](/blog/install-bolloprint-agent-docker).
- **64bitové zařízení**: mini-PC nebo počítač s procesorem Intel či AMD,
  Raspberry Pi 4 nebo 5, případně Home Assistant Green nebo Yellow. Raspberry
  Pi 3 ani žádný 32bitový systém nestačí.
- Home Assistant musí být **ve stejné síti jako vaše tiskárny**. Pokud běží ve
  virtuálním počítači, jeho síť musí být v režimu **most** (bridge), ne v NAT.
- Být **vlastníkem** dílny v BolloPrint: agenta lze propojit jen s vaší dílnou.

## 1. Přidejte BolloPrint do svého Home Assistantu

Přidat ho můžete dvěma způsoby. Oba skončí na stejném místě.

### Možnost A: tlačítkem (automaticky)

Na počítači nebo telefonu připojeném k síti dílny otevřete BolloPrint a
přejděte do **Nastavení → Tiskárny → Místní agent → Nový agent**. V části **S
balíčkem nebo instalátorem** vyberte **Home Assistant** a klikněte na **Přidat
do Home Assistant**.

![Karta Home Assistant v BolloPrint s tlačítkem Přidat do Home Assistant a třemi kroky instalace](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

Tlačítko otevře **My Home Assistant**, stránku Home Assistantu, která vás
přesměruje do vašeho vlastního Home Assistantu. Protože neví, kde ten váš je,
**napoprvé se zeptá na jeho adresu**: tu, kterou píšete do prohlížeče, když se
do Home Assistantu přihlašujete, například `http://homeassistant.local:8123`
nebo `http://192.168.1.50:8123`. Uloží se jen v tomto prohlížeči.

![My Home Assistant se ptá na adresu vašeho Home Assistantu, s upozorněním, že se uloží jen ve vašem prohlížeči](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

Od té chvíle vám ukáže **Your instance URL** s touto adresou (tužkou ji
změníte) a stačí kliknout na **Open link**.

![My Home Assistant připravený otevřít odkaz ve vašem Home Assistantu, pod ním uložená adresa](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Váš Home Assistant se zeptá, jestli chcete přidat úložiště aplikací BolloPrint
(`github.com/bolloprint/agent-home-assistant`). Klikněte na **Přidat**.

![Home Assistant se ptá, jestli přidat úložiště aplikací BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Možnost B: ručně

Pokud vás tlačítko do vašeho Home Assistantu nedovede (jiný prohlížeč, jiná
adresa), přidejte úložiště sami:

1. V Home Assistantu přejděte do **Nastavení → Aplikace → Obchod s
   aplikacemi**.
2. Otevřete nabídku **⋮** vpravo nahoře a zvolte **Úložiště**.

![Nabídka ⋮ obchodu s aplikacemi s položkou Úložiště](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Klikněte na **Přidat**, vložte `https://github.com/bolloprint/agent-home-assistant`
   a klikněte na **Přidat**.

![Okno pro přidání úložiště s adresou úložiště BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

BolloPrint pak má v obchodě vlastní sekci.

## 2. Nainstalujte a spusťte aplikaci

**BolloPrint Agent** se teď objeví v obchodě s aplikacemi, ve vlastní sekci
BolloPrint: je to ta se psem BolloPrint. Otevřete ji a klikněte na
**Nainstalovat**. Home Assistant si aplikaci připraví sám; trvá to minutu nebo
dvě.

![Aplikace BolloPrint Agent v Home Assistantu, připravená k instalaci](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Potom klikněte na **Spustit** a nechte zapnuté **Spustit při spuštění**, aby se
agent sám vrátil pokaždé, když se Home Assistant restartuje.

![Spuštěná aplikace se zapnutým Spustit při spuštění a tlačítkem Otevřít webové rozhraní](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Propojte ho se svou dílnou

Na stránce aplikace klikněte na **Otevřít webové rozhraní**. Stránka agenta se
otevře na nové kartě: uvádí, že zatím nepatří k žádné dílně, a zobrazuje krátký
kód.

![Stránka agenta s jeho kódem a tlačítkem Propojit s BolloPrint](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Klikněte na **Propojit s BolloPrint**. Dostanete se do BolloPrint (pokud o to
požádá, přihlaste se ke svému účtu):

1. Vyberte dílnu.
2. Zkontrolujte, že je kód **stejný** jako na stránce agenta.
3. Projděte název, který agentovi navrhne, pokud chcete, změňte ho, a
   potvrďte.

![Potvrzení propojení v BolloPrint: dílna, kód a název agenta](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Vrátíte se na stránku agenta, která teď uvádí, že je propojený s vaší dílnou.
V BolloPrint se agent v **Nastavení → Tiskárny → Místní agent** do minuty
zobrazí jako **Online**, s logem Home Assistantu, a začne hledat vaše tiskárny.

![Agent v Home Assistantu v seznamu místních agentů v BolloPrint: Online, s logem Home Assistantu a svou verzí](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Udělejte to ze sítě dílny
Stránka agenta se otevře jen uvnitř vaší místní sítě. Pokud do Home Assistantu
přistupujete zvenčí (přes vzdálený přístup nebo VPN), **Otevřít webové
rozhraní** se nenačte. Propojte ho z počítače nebo telefonu připojeného k síti
dílny.
:::

V BolloPrint není potřeba nic vytvářet: agenta do seznamu přidá právě
potvrzení propojení.

## Pokud je port 8257 už obsazený

Stránka agenta používá port **8257** na zařízení s Home Assistantem. Pokud ho už
používá něco jiného, aplikace se hned po spuštění zastaví a na její kartě
**Protokol** stojí `address already in use`. Otevřete kartu **Nastavení**
aplikace, v části **Síť** zadejte jiné číslo (například 8364), klikněte na
**Uložit** a potvrďte, když se Home Assistant zeptá, jestli má aplikaci
restartovat. **Otevřít webové rozhraní** vás už zavede na nový port a agent
zůstane propojený.

## Udržujte ho aktuální

Aktualizují se tu dvě věci a téměř nikdy nebudete muset nic dělat:

- **Agent**, tedy to, co komunikuje s vašimi tiskárnami, se aktualizuje sám
  pokaždé, když BolloPrint vydá novou verzi.
- **Aplikace**, tedy to, co agenta v Home Assistantu spouští, se aktualizuje,
  když vás Home Assistant upozorní na novou verzi **BolloPrint Agent**:
  klikněte na její stránce na **Aktualizovat**, nebo zapněte **Automatická
  aktualizace** a nemusíte na to myslet.

Aktualizace agenta nikdy neodpojí. Jeho identita se ukládá v datech aplikace,
která jsou také součástí záloh Home Assistantu.

## Přesun na jiné zařízení nebo odebrání

Pokud aplikaci přeinstalujete nebo ji dáte na **jiný Home Assistant**, propojte
ji znovu: bude to **nový agent**. Přidejte přes něj své tiskárny a přejdou i se
svým číslem a celou historií. Potom smažte starého agenta, který zůstane bez
tiskáren.

Chcete-li ho odebrat úplně, nejdřív smažte agenta v BolloPrint (**⋮** →
**Smazat** na jeho řádku). Během několika sekund jeho stránka znovu nabídne
**Propojit s BolloPrint**. Potom aplikaci v Home Assistantu odinstalujte a
pokud už úložiště nepotřebujete, odeberte ho v **Úložiště**.

Pokud aplikaci odinstalujete, aniž byste předtím smazali agenta, zůstane v
BolloPrint jako **Odpojeno**: smažte ho z jeho nabídky **⋮**.

## Něco nefunguje?

Nejdřív se podívejte na kartu **Protokol** aplikace v Home Assistantu: uvidíte
tam, co agent dělá, a pokud se zastaví, proč. Nejčastější zádrhele:

- **Aplikace se v obchodě nezobrazuje**: v obchodě s aplikacemi **⋮** →
  **Zkontrolovat aktualizace** a obnovte stránku.
- **Nejde nainstalovat**: zařízení je 32bitové. Aplikace potřebuje 64 bitů.
- **Nenachází žádnou tiskárnu**: Home Assistant a tiskárny nejsou ve stejné
  síti, nebo virtuální počítač používá NAT. Přidejte je podle IP a fungují
  úplně stejně.
- **Při propojování se vaše dílna nezobrazí**: agenta může propojit jen
  vlastník dílny.

Chcete-li přidat své tiskárny značku po značce, postupujte podle
[návodu k místní síti](/blog/connect-printers-local-network-agent). Všechno ostatní, krok za krokem, najdete v příručce
[**Agent v Home Assistantu**](/help/agente-en-home-assistant).

Ať se vám líbí mít tiskárny na očích, s Home Assistantem jako mostem.

![Bollo, maskot BolloPrint, vedle loga Home Assistantu](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
