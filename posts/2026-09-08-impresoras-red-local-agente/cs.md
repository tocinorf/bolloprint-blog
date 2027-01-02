---
slug: connect-printers-local-network-agent
title: "Připojte 3D tiskárny přes svou síť, bez cloudu"
description: "S BolloPrint připojíte Prusu, Klipper, Elegoo, Anycubic i Bambu Lab (v režimu LAN) přes místní síť, bez Bambu Cloud: každý tisk a jeho kamera na jednom panelu."
date: 2026-10-12
updated: 2026-12-20
tags: [návody]
cover: 01-portada.webp
---

Vaše tiskárny jsou v dílně, ale vy ne vždycky. A chcete-li vědět, jestli některá
ještě tiskne, jestli tisk dopadl dobře nebo jestli jí zbývá materiál, musíte stát
přímo u ní.

Právě k tomu slouží **místní agent**: malý program, který běží na počítači ve
vaší dílně, komunikuje s tiskárnami přes vaši vlastní síť a předává BolloPrint
to, co vidí.

- **Na router nesaháte**: žádné otevřené porty, pevná IP ani firewall.
- **Je velmi nenáročný**: stačí mu jakýkoli počítač, který už stejně máte zapnutý.
- **Jeden stačí pro celou flotilu**, ať je jakkoli velká.
- **Aktualizuje se sám**: když vyjde nová verze, sám si ji nainstaluje.

::animation{id="local-agent"}

## Kam ho nainstalovat

Agent běží na **jakémkoli počítači v dílně, který nevypínáte**. Nemusíte nic
kupovat: skoro vždy poslouží něco, co už máte. Ideální je, když je **ve stejné
síti jako tiskárny**, protože pak je najde sám. Pokud to nejde, přidáte je ručně
a fungují stejně.

Vyberte si ten svůj. Každý návod vás provede krok za krokem:

- **[PC s Windows](/blog/install-bolloprint-agent-windows)**: instalátor jako u každého jiného programu.
- **[Synology](/blog/install-bolloprint-agent-synology)**: balíček DSM z Centra balíčků.
- **[QNAP](/help/agente-en-qnap)**: aplikace z App Center.
- **[TrueNAS](/help/agente-en-truenas)**: aplikace, kterou nainstalujete vložením YAML.
- **[Home Assistant](/blog/install-bolloprint-agent-home-assistant)**: aplikace pro Home Assistant OS.
- **[Docker](/blog/install-bolloprint-agent-docker)**: na jakémkoli počítači s Dockerem nebo Portainerem, třeba na mini-PC, Raspberry Pi nebo serveru.
- **[Kubernetes](/help/agente-en-kubernetes)**: pokud už máte cluster, včetně k3s.

U prvních pěti ho nainstalujete jako jakoukoli jinou aplikaci svého zařízení,
otevřete jeho stránku a kliknete na **Propojit s BolloPrint**: žádné kódy ke
kopírování. U Dockeru a Kubernetes vám BolloPrint dá **manifest** s už
doplněnými klíči agenta a vy ho vložíte na svém počítači.

:::info 💡 Má-li vaše zařízení balíček, použijte balíček
Instaluje se na méně kroků a propojí se jedním kliknutím. Docker je volba pro
všechno ostatní.
:::

## Vytvořte agenta v BolloPrint

Všechny návody začínají na stejném místě: **Nastavení → Tiskárny**. Uvidíte tři
karty: **Tiskárny** (všechny vaše stroje, ať jsou připojené jakkoli), **Místní
agent** a **Bambu Cloud**. Otevřete **Místní agent**, klikněte na **Nový agent**
a vyberte, kam ho nainstalujete.

![Karta Místní agent se dvěma agenty online a tlačítkem Nový agent](/blog/media/2026-09-08-impresoras-red-local-agente/02-nuevo-agente-en.png)

Máte-li víc agentů, **pojmenujte ho podle toho, kde stojí, ne podle toho, co
je**: „Přízemí“ nebo „Hala 2“ vám bude něco říkat i za půl roku, „Agent 1“ ne.

## Ověřte, že je online

Až dokončíte návod pro své zařízení, vraťte se do BolloPrint: za necelou minutu
přejde agent do stavu **Online** a ukáže název počítače, na kterém běží, a svou
verzi.

![Agent ve stavu Online](/blog/media/2026-09-08-impresoras-red-local-agente/05-en-linea-en.png)

Pokud se to nestane, téměř vždy počítač **nemá internet** nebo odchozí provoz
blokuje **firewall**. Chcete-li vidět, co hlásí sám agent, otevřete ho přes
**Upravit**: podrobnosti najdete na kartě **Stav**.

## Tiskárny se objeví samy

Od té chvíle agent každých 15 minut sám **hledá tiskárny ve vaší síti**. Když
nějakou najde, upozorní vás nad kartami a tiskárnu uvidíte na konci části
**Tiskárny v místní síti**, i se značkou a modelem. Rozhodnutí je na vás:

- **Přidat**: tiskárnu zaregistrujete a začne hlásit svůj stav.
- **Ignorovat**: není vaše nebo ji tu nechcete.

![Tiskárna nalezená agentem s tlačítky Ignorovat a Přidat, nad ní Hledat nyní a Přidat podle IP](/blog/media/2026-09-08-impresoras-red-local-agente/06-encontradas-en.png)

Pokud právě zapínáte stroj a nechcete čekat, klikněte na **Hledat nyní**. Pokud
si tiskárna vyžádá kód, upozorní vás na to přímo její řádek („vyžádá si
přístupový kód“), ať máte kód po ruce.

## Když se některá neobjeví, přidejte ji ručně

To, že se tiskárna neobjeví sama, je **normální** ve dvou případech:

- **Je v jiné síti.** Oznámení tiskáren nepřecházejí z jedné sítě do druhé.
- **Agent běží v Docker Desktop**, ve Windows nebo na Macu. Docker tam běží
  ve virtuálním stroji. S instalátorem pro Windows se to nestává.

Nic tím neztrácíte: tiskárnu přidáte ručně a funguje úplně stejně, s kamerou
i ovládáním, pokud je daný stroj má. Klikněte na **Přidat podle IP**. Jsou to tři
kroky.

### 1. Vyberte značku

Vyberte značku své tiskárny: každá má svou dlaždici a ty s logem jsou první.
Nemusíte vědět, jak váš stroj komunikuje, o to se postaráme my. Pokud vyberete
**Elegoo**, zeptáme se **Jakou Elegoo máte?**, protože tato značka má několik
řad. **Klipper** a **Jiná pryskyřičná (ChituBox)** jsou na konci, v části
**Obecné**, pro vlastní stavbu nebo značku, která v seznamu není.

Pokud nevíte jistě, jestli se váš model hodí, dole najdete **Nevíte jistě?
Podívejte se na seznam kompatibilních tiskáren**. A pokud vaše tiskárna v seznamu
chybí, napište nám na Discord.

![První krok přidání tiskárny podle IP: značky, které lze připojit](/blog/media/2026-09-08-impresoras-red-local-agente/08-anadir-marca-en.png)

### 2. Zadejte její údaje

Jen to nezbytné:

- **Který agent ji připojuje?**, pokud jich máte víc. Vybrat lze jen agenta,
  který je online.
- **IP tiskárny**. Najdete ji na displeji tiskárny (Nastavení → Síť) nebo
  v routeru.
- **Kód tiskárny**, pokud ho daná značka vyžaduje. Pole se jmenuje tak, jak ho
  nazývá výrobce: u Bambu **Přístupový kód LAN**.
- **Název**, pokud jí chcete dát vlastní. Je nepovinný.

**Model a sériové číslo nezadáváte**: agent se na ně zeptá tiskárny. Povinná pole
mají **červenou hvězdičku** a dokud jsou prázdná, jsou zvýrazněná červeně. Na
konci vám rámeček **Nezapomeňte** připomene, co je u dané značky potřeba připravit
před připojením.

![Druhý krok: agent, IP, povinný přístupový kód LAN a rámeček Nezapomeňte](/blog/media/2026-09-08-impresoras-red-local-agente/09-anadir-datos-en.png)

### 3. Připojte

Klikněte na **Připojit** a uvidíte, jak připojování postupuje: agent přijme
požadavek, hledá tiskárnu na dané adrese a připojí se k ní. Na konci uvidíte
**„Připojeno. Tiskárna je už ve vašem seznamu tiskáren.“**

![Třetí krok: tiskárna připojená a už v seznamu](/blog/media/2026-09-08-impresoras-red-local-agente/10-anadir-conexion-en.png)

Pokud něco selže, řekneme vám to **srozumitelnými slovy**: co se děje a co
zkontrolovat (že na dané IP nic neodpovídá, že tiskárna odmítá kód…). Tlačítkem
**Zpět** údaj opravíte a zkusíte to znovu. Původní hlášení tiskárny je sbalené
pod **Zobrazit technické podrobnosti**: pokud nám budete psát, zkopírujte nám ho
a podíváme se na to rychleji.

:::info 💡 Rezervujte tiskárně IP v routeru
Pokud router tiskárně změní adresu, znovu ji automaticky najdeme, ale chvíli
bude nedostupná. Rezervace adresy tomuto výpadku zabrání. Je to nastavení
routeru, ne BolloPrint.
:::

## Co vyžaduje která značka

Tady vzniká nejvíc dotazů. Je to totéž, co připomíná krok 2, jen ve zkratce:

| Značka | Co je potřeba udělat na stroji | Kamera | Lze pozastavit a zrušit tisk? |
|---|---|---|---|
| **Bambu Lab** | Zapnout **režim LAN** na jejím displeji (Nastavení → Síť) a použít **přístupový kód LAN**, který tam zobrazí | Ano | Ano, pokud navíc zapnete **režim pro vývojáře** |
| **Prusa** (beta: MK4, MK3.5, MK3.9, MINI, XL, CORE One) | Zapnout **PrusaLink** a použít zobrazené **heslo** (není to heslo k Prusa Connect) | Ne | Ano |
| **Elegoo** (Saturn, Mars, Jupiter, Centauri Carbon) a **jiné pryskyřičné (ChituBox)** | Nic, heslo nevyžadují | U modelů, které ji mají | Ano |
| **Elegoo Centauri Carbon 2** | Nic; jen pokud je na jejím displeji nastavený kód, zadejte ho | Ano | Ne |
| **Anycubic** (beta: Kobra 3, Kobra S1, Kobra 4, Kobra X) | Zapnout **režim LAN** (Nastavení → Síť). Se zapnutým režimem LAN přestane tiskárna používat cloud a aplikaci Anycubic | Ne | Ne |
| **FlashForge** (beta: Adventurer 5M, 5M Pro, AD5X, Creator 5) | Zapnout **LAN Only** a použít ověřovací kód ze síťové nabídky | Ano | Ne |
| **Snapmaker** (U1) | Nic | Ano | Ano |
| **Klipper** (QIDI, Sovol, Voron, RatRig, Creality K1…) | Obvykle nic: jen pokud je v Moonrakeru nastavený klíč API | Ano, pokud má váš Klipper webkameru | Ano |

:::warning ⚠️ Bambu Lab: přístupový kód se mění
Pokaždé, když zapnete nebo vypnete režim LAN nebo režim pro vývojáře, Bambu
**vygeneruje nový kód**. Pokud se Bambu, která dosud fungovala bez problémů,
najednou přestane připojovat, v devíti případech z deseti je to právě kvůli
tomu: znovu se podívejte na kód na jejím displeji a aktualizujte ho v BolloPrint.
A počítejte s tím, že **režim pro vývojáře** ji odpojí od Bambu Cloud: od té chvíle
ji uvidíte už jen přes agenta.
:::

:::info 💡 Váš model v tabulce chybí?
Podívejte se na [kompatibilní tiskárny](/help/impresoras-compatibles). Pokud
v tiskárně běží **Klipper** (jakýkoli stroj vlastní stavby nebo upravený), je
kompatibilní, i když její značka není v žádném seznamu.
:::

## Co vám místní agent přinese

S běžícím agentem získáte:

- **Téměř všechny značky**: Bambu Lab, Prusa, Elegoo, Anycubic, FlashForge,
  Snapmaker a vše, na čem běží Klipper. Cloud to nenabízí, protože existuje jen
  pro Bambu Lab.
- **Kameru**: živě, dokud máte stránku otevřenou, snímek, kdykoli chcete,
  a závěrečný snímek uložený v historii každého tisku. Není to kamerový dohled:
  nic se nenahrává.
- **Ovládání**: pozastavení, obnovení a zrušení tisku z BolloPrint, bez chození
  ke stroji, u tiskáren, které to umožňují (viz tabulka výše). U Bambu Lab
  s tiskárnou v **režimu LAN** a v **režimu pro vývojáře**.
- **Odolnost vůči výpadkům internetu**: když vám vypadne připojení, agent **dál
  čte stav tiskáren a ukládá, co se děje**. Jakmile se připojení obnoví, všechno
  odešle a o ty hodiny historie nepřijdete.
- **Nezávislost na výrobci** a na tom, jestli jeho cloud dál funguje.

Žádná cesta ale neumožňuje **posílat úlohy k tisku**: soubor dál posíláte ze
svého sliceru.

## Časté dotazy

Na tohle se nás ptáte nejčastěji.

### Musím otevírat porty v routeru?

Ne. Ani porty, ani pevnou IP, ani pravidla firewallu. Funguje za běžným domácím
routerem.

### Je potřeba jeden agent na každou tiskárnu?

Ne. **Jeden zvládne celou flotilu.** Víc agentů má smysl jen tehdy, když máte dvě
provozovny nebo dvě oddělené sítě. V tom případě se vás při **Přidat podle IP**
zeptá, který z nich tiskárnu připojuje.

### Co když vypnu počítač nebo vyjde nová verze?

Po zapnutí počítače se agent vrátí sám. Aktualizuje se také sám: když vyjde nová
verze, stáhne ji a restartuje se s ní a na nic přitom není potřeba sahat.
Něco udělat budete muset, jen pokud vás na to upozorníme na obrazovce.

### Proč nemohu kliknout na „Přidat podle IP“?

Protože žádný z vašich agentů není připojený a pod tlačítkem se to také píše.
Pokud agenta ještě nemáte nainstalovaného, postupujte podle návodu pro své zařízení.
Pokud už fungoval, zkontrolujte, že je počítač zapnutý a má internet.

:::info 💡 Potřebujete pomoc?
Napište nám přes [kontaktní stránku](/contact) nebo založte vlákno na
[našem Discordu](/help/soporte). Když nám řeknete, jaké tiskárny
máte, poradíme vám přesně, co s každou z nich udělat.
:::

Užijte si přehled o celé flotile, ať jste kdekoli.

![Bollo, maskot BolloPrint, v dílenských brýlích před farmou pracujících 3D tiskáren](/blog/media/2026-09-08-impresoras-red-local-agente/07-bollo.webp "60%")

## Související dokumentace

- [Připojení tiskáren](/help/conectar-impresoras): dvě cesty a která se vám hodí
- [Místní agent](/help/el-agente-local): kompletní referenční popis se všemi zařízeními, kam ho lze nainstalovat
- [Typy připojení](/help/tipos-de-conexion): co umožňuje která rodina tiskáren
- [Kompatibilní tiskárny](/help/impresoras-compatibles): tady najdete svůj model
