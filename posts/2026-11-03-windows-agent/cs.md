---
slug: install-bolloprint-agent-windows
title: "Windows: připojte všechny své 3D tiskárny"
description: "Máte v dílně počítač, který se nevypíná? Nainstalujte agenta průvodcem, propojte ho a připojte Bambu Lab, Prusu či Klipper přes místní síť, bez cloudu."
date: 2026-12-20
updated: 2026-12-20
tags: [návody]
---

Skoro každá dílna nějaký má: počítač v rohu, na kterém běží slicer, tisknou se
na něm štítky k zásilkám a který se ve skutečnosti nikdy nevypíná. Ten počítač
je všechno, co **místní agent** potřebuje.

Agent je malý program, který komunikuje s vašimi tiskárnami přes vaši vlastní
síť a předává BolloPrint to, co vidí. Ve Windows se instaluje jako každý jiný
program, tiše běží na pozadí a k vaší dílně se propojí jedním tlačítkem.

- **Žádné kódy ani klíče ke kopírování**: propojíte ho z jeho stránky a potvrdíte v BolloPrint.
- **Žádný Docker**: je to klasický instalátor pro Windows.
- **Na router nesaháte**: žádné otevřené porty ani pevná IP.
- **Aktualizuje se sám**: když vyjde nová verze, sám si ji nainstaluje.

## Co potřebujete

- **Počítač s 64bitovými Windows 10 nebo 11** a procesorem Intel nebo AMD.
- Aby byl ten počítač **stále zapnutý** a **ve stejné síti jako vaše tiskárny**.
  Pokud přejde do režimu spánku, BolloPrint přestane vaše tiskárny vidět, dokud se neprobudí.
- Možnost na něj **instalovat programy**: Windows vás požádají o oprávnění
  správce.
- Být **vlastníkem** dílny v BolloPrint: agenta může přidat jen vlastník.

V BolloPrint není potřeba nic předem vytvářet. Agent se do vaší dílny přidá při
propojení.

## 1. Stáhněte instalátor z BolloPrint

V BolloPrint přejděte do **Nastavení → Tiskárny**, otevřete záložku **Místní
agent** a klikněte na **Nový agent**. V části **S balíčkem nebo instalátorem**
vyberte **Windows** a klikněte na **Stáhnout pro Windows**.

![Karta Windows v okně Nový agent v BolloPrint: tlačítko Stáhnout pro Windows a tři kroky Jak ho nainstalovat](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

Karta vám ve třech krocích shrne, co přijde dál. Nic se tam nevytváří ani
nevyplňuje: agent se v tom seznamu objeví sám, jakmile ho propojíte.

Stahujte ho vždy odtud: je tam ta správná verze. Pokud vás prohlížeč upozorní,
že se soubor běžně nestahuje, zvolte **Ponechat**.

## 2. Projděte upozorněním Windows

Náš instalátor zatím nemá digitální podpis, takže ho Windows považují za
neznámý program. Po otevření uvidíte modrou obrazovku **Systém Windows ochránil
váš počítač**. To je normální:

1. Klikněte na **Další informace**.

![Upozornění SmartScreen ve Windows se zvýrazněným odkazem Další informace](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Klikněte na **Přesto spustit**.

![Windows SmartScreen po kliknutí na Další informace, s tlačítkem Přesto spustit](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Potom se Windows zeptají, zda chcete aplikaci povolit provádět změny ve vašem
zařízení. Klikněte na **Ano**: agent to potřebuje, aby se nainstaloval jako
služba a mohl najít vaše tiskárny v síti.

:::warning Nezobrazuje se „Přesto spustit“?
Pak má váš počítač zapnuté **Inteligentní řízení aplikací**
(*Smart App Control*). Blokuje nepodepsané programy a nedovolí udělat výjimku.
Nedoporučujeme ho vypínat. Umístěte agenta raději na **jiné stále zapnuté
zařízení ve stejné síti** (NAS, Raspberry Pi, jiný počítač): všechna najdete v
[návodu k místní síti](/blog/connect-printers-local-network-agent).
:::

## 3. Projděte průvodcem

Je krátký:

1. Vyberte jazyk a ponechte navrženou složku.
2. V kroku **Stránka agenta** ponechte port **8257**. Měnit ho musíte, jen
   pokud ho na počítači už používá jiný program; v takovém případě zkuste **8364**.
3. Klikněte na **Instalovat**.

![Krok průvodce pro stránku agenta s portem 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

Až skončí, nechte zaškrtnuté políčko **Otevřít stránku agenta a propojit ho** a
klikněte na **Dokončit**.

![Poslední krok průvodce se zaškrtnutým políčkem Otevřít stránku agenta a propojit ho](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

V tuto chvíli už agent běží jako služba Windows: spouští se s počítačem,
pracuje dál, i když není nikdo přihlášený, a vedle hodin má malou **ikonu
BolloPrint**.

## 4. Propojte ho se svou dílnou

V prohlížeči se otevře stránka agenta. Je na ní, že agent zatím nepatří k žádné
dílně, a krátký **kód**. Všimněte si ho a klikněte na **Propojit s BolloPrint**.

![Stránka agenta s jeho kódem a tlačítkem Propojit s BolloPrint](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

Otevře se BolloPrint. Přihlaste se účtem vlastníka, pokud jste přihlášeni
nebyli. Pokud jste vlastníkem více dílen, zeptá se vás **Do které dílny ho
přidáváte?**

![Výběr dílny, do které se agent přidá](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Pak uvidíte potvrzení: název vašeho počítače a **kód**. Zkontrolujte, že je to
stejný kód jako na stránce agenta, dejte agentovi název, který poznáte (lépe
kde je, třeba „Kancelář“, než „Agent 1“), a klikněte na **Přidat do dílny**.

![Potvrzení v BolloPrint: počítač, shodný kód a název agenta](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Jen pokud jste na tlačítko klikli vy
Potvrďte jen tehdy, pokud jste právě na svém vlastním počítači klikli na
**Propojit s BolloPrint**. Pokud vám někdo poslal odkaz k „přidání agenta“,
zavřete ho.
:::

## 5. Zkontrolujte, že funguje

Dostanete se do **Nastavení → Tiskárny → Místní agent**, kde bude váš nový
agent v seznamu jako **Online**, s logem Windows. Stránka agenta na vašem
počítači teď ukazuje **Propojeno s** a název vaší dílny.

![Agent pro Windows Online v BolloPrint, s logem Windows a svou verzí](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

Během několika minut se tiskárny, které ve vaší síti najde, začnou objevovat v
sekci **Tiskárny v místní síti** (pokud jste nějakou právě zapnuli, klikněte
na **Hledat nyní**). Přidejte ty, které chcete:
[návod k místní síti](/blog/connect-printers-local-network-agent) vás provede
značku po značce.

## Ikona vedle hodin

Ikona BolloPrint je vaše zkratka k agentovi. Jedním kliknutím otevřete stránku
agenta; pravým tlačítkem uvidíte, zda agent běží, a můžete ho odinstalovat nebo
ikonu skrýt. Pokud ji vedle hodin nevidíte, je pod šipkou **^** se skrytými
ikonami.

![Nabídka ikony BolloPrint na hlavním panelu Windows](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Skrytí ikony nic nezastaví: agent dál funguje a ikona se vrátí při příštím
přihlášení. V nabídce Start najdete také **Agent BolloPrint**.

## Aktualizace

Nemusíte nic dělat. Když vyjde nová verze, agent ji stáhne, ověří, že je
opravdu od nás, a restartuje se s ní. Vaše tiskárny, jejich historie i
propojení s vaší dílnou zůstanou, jak jsou.

Pokud ho někdy budete chtít aktualizovat sami, stáhněte instalátor znovu ze
stejného místa a nainstalujte ho **přes** ten, který máte. Pamatuje si vaši
složku i port, takže stačí až do konce klikat na **Další**, a zůstane to stejný
agent ve stejné dílně. Není potřeba ho předem odinstalovat ani znovu propojovat.

## Přesun nebo odebrání

Přeinstalace na **stejném počítači** nic nemění: agent si pamatuje, kým je, a
vrátí se propojený.

Přesun na **jiný počítač** znamená nasadit nového agenta: nainstalujte ho tam,
propojte ho a přidejte k němu své tiskárny. Přejdou na něj i s celou historií.
Potom v BolloPrint smažte starého agenta (**⋮** → **Smazat** na jeho řádku) a
odinstalujte ho ze starého počítače.

Chcete-li ho z dílny odebrat, smažte ho v BolloPrint (**⋮** → **Smazat** na jeho
řádku). Agent to během několika sekund zjistí a jeho stránka znovu nabídne
**Propojit s BolloPrint**; pokud ho znovu propojíte, přidá se jako nový agent.

Chcete-li ho odinstalovat, klikněte pravým tlačítkem na ikonu BolloPrint →
**Odinstalovat…**, nebo přejděte do **Nastavení Windows → Aplikace →
Nainstalované aplikace**, vyhledejte **BolloPrint Agent** a odinstalujte ho
odtamtud. Odstraní se program, služba, ikona i jeho oprávnění ve firewallu.
Pokud ho už nebudete používat, smažte ho také v BolloPrint.

## Něco nefunguje?

- **Stránka agenta se neotevře**: klikněte pravým tlačítkem na ikonu BolloPrint.
  Pokud ukazuje, že agent neodpovídá, restartujte počítač. Pokud to nepomůže,
  port možná používá jiný program: spusťte instalátor znovu a zvolte **8364**.
- **„Odkaz vypršel nebo už byl použit“**: potvrzení platí jen pár minut.
  Znovu klikněte na **Propojit s BolloPrint**.
- **Při propojování se nezobrazí vaše dílna**: agenta může propojit jen
  vlastník dílny.
- **Nenajde tiskárny**: počítač a tiskárny nejsou ve stejné síti (brání tomu
  VPN, síť pro hosty nebo samostatná Wi-Fi). Přidejte je podle IP a budou
  fungovat stejně.
- **Každou noc se odpojí**: počítač přechází do režimu spánku. V **Nastavení
  Windows → Systém → Napájení** nastavte, aby při napájení ze sítě nikdy
  nepřecházel do režimu spánku.

Všechno ostatní, krok za krokem, najdete v návodu
[**Agent ve Windows**](/help/agente-en-windows).

Užijte si své tiskárny pěkně na očích, s počítačem v dílně jako mostem.

![Bollo, maskot BolloPrint, vedle loga Windows](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
