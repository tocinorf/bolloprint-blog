---
slug: connect-printers-local-network-agent
title: "Verbinde deine 3D-Drucker über dein Netzwerk, ohne Cloud"
description: "Mit BolloPrint verbindest du Prusa, Klipper, Elegoo, Anycubic und Bambu Lab (im LAN-Modus) über dein lokales Netzwerk, ohne Bambu Cloud: jeder Druck und seine Kamera in einem Dashboard."
date: 2026-10-12
updated: 2026-12-20
tags: [anleitungen]
cover: 01-portada.webp
---

Deine Drucker stehen in der Werkstatt, du aber nicht immer. Und um zu wissen, ob
einer noch druckt, ob es gut geworden ist oder ob noch Material drin ist, musst du
davorstehen.

Dafür gibt es den **lokalen Agenten**: ein kleines Programm, das auf einem Rechner
in deiner Werkstatt läuft, über dein eigenes Netzwerk mit deinen Druckern spricht
und BolloPrint mitteilt, was er sieht.

- **Du änderst nichts am Router**: keine offenen Ports, keine feste IP, keine Firewall.
- **Er ist sehr leicht**: Jeder Rechner, der bei dir sowieso läuft, reicht ihm.
- **Einer genügt für die ganze Flotte**, egal wie groß sie ist.
- **Er aktualisiert sich selbst**: Kommt eine neue Version heraus, installiert er sie von allein.

::animation{id="local-agent"}

## Wo du ihn installierst

Der Agent läuft auf **jedem Rechner in der Werkstatt, den du nicht ausschaltest**.
Kaufen musst du nichts: Fast immer reicht etwas, das du schon hast. Ideal ist es,
wenn er **im selben Netzwerk wie die Drucker** steht, denn dann findet er sie von
selbst. Wenn das nicht geht, fügst du sie von Hand hinzu, und sie funktionieren
genauso.

Such dir deinen aus. Jede Anleitung führt dich Schritt für Schritt:

- **[Windows-PC](/blog/install-bolloprint-agent-windows)**: ein Installer, wie bei jedem anderen Programm.
- **[Synology](/blog/install-bolloprint-agent-synology)**: ein DSM-Paket aus dem Paket-Zentrum.
- **[QNAP](/help/agente-en-qnap)**: eine App aus dem App Center.
- **[TrueNAS](/help/agente-en-truenas)**: eine App, die du installierst, indem du ein YAML einfügst.
- **[Home Assistant](/blog/install-bolloprint-agent-home-assistant)**: eine App für Home Assistant OS.
- **[Docker](/blog/install-bolloprint-agent-docker)**: auf jedem Rechner mit Docker oder Portainer, etwa einem Mini-PC, einem Raspberry Pi oder einem Server.
- **[Kubernetes](/help/agente-en-kubernetes)**: wenn du schon einen Cluster hast, k3s eingeschlossen.

Bei den ersten fünf installierst du ihn wie jede andere App auf deinem Gerät,
öffnest seine Seite und klickst auf **Mit BolloPrint verknüpfen**: Es gibt keine
Codes zu kopieren. Bei Docker und Kubernetes gibt dir BolloPrint ein **Manifest**,
in dem die Schlüssel des Agenten schon stehen, und du fügst es auf deinem Rechner
ein.

:::info 💡 Hat dein Gerät ein Paket, nimm das Paket
Es braucht weniger Schritte und wird mit einem Klick verknüpft. Docker ist die
Option für alles andere.
:::

## Leg den Agenten in BolloPrint an

Alle Anleitungen beginnen an derselben Stelle: **Einstellungen → Drucker**. Dort
siehst du drei Reiter: **Drucker** (alle deine Maschinen, egal wie sie verbunden
sind), **Lokaler Agent** und **Bambu Cloud**. Öffne **Lokaler Agent**, klick auf
**Neuer Agent** und wähl aus, wo du ihn installierst.

![Der Reiter Lokaler Agent mit zwei Agenten online und dem Button Neuer Agent](/blog/media/2026-09-08-impresoras-red-local-agente/02-nuevo-agente-de.png)

Wenn du mehr als einen Agenten hast, **benenn ihn danach, wo er steht, nicht
danach, was er ist**: „Erdgeschoss“ oder „Halle 2“ sagen dir auch in sechs
Monaten noch etwas, „Agent 1“ nicht.

## Prüf, ob er online ist

Wenn du mit der Anleitung für dein Gerät fertig bist, geh zurück zu BolloPrint:
In weniger als einer Minute springt der Agent auf **Online**, mit dem Namen des
Rechners, auf dem er läuft, und seiner Version.

![Der Agent im Status Online](/blog/media/2026-09-08-impresoras-red-local-agente/05-en-linea-de.png)

Wenn nicht, liegt es fast immer daran, dass der Rechner **kein Internet** hat
oder eine **Firewall** den ausgehenden Verkehr blockiert. Wenn du sehen willst, was
der Agent selbst meldet, öffne ihn mit **Bearbeiten**: Der Reiter **Status** zeigt
die Details.

## Deine Drucker erscheinen von selbst

Ab dann **sucht der Agent von allein alle 15 Minuten nach Druckern in deinem
Netzwerk**. Findet er einen, bekommst du über den Reitern einen Hinweis und siehst
ihn unten unter **Drucker im lokalen Netzwerk**, mit Marke und Modell. Du
entscheidest:

- **Hinzufügen**: Du nimmst ihn auf, und er beginnt zu melden.
- **Ignorieren**: Er gehört nicht dir, oder du willst ihn hier nicht haben.

![Ein vom Agenten gefundener Drucker mit den Buttons Ignorieren und Hinzufügen, darüber Jetzt suchen und Per IP hinzufügen](/blog/media/2026-09-08-impresoras-red-local-agente/06-encontradas-de.png)

Wenn du gerade eine Maschine eingeschaltet hast und nicht warten willst, klick auf
**Jetzt suchen**. Wird ein Drucker nach einem Code fragen, sagt dir das seine Zeile
schon vorher („fragt nach dem Zugangscode“), damit du ihn griffbereit hast.

## Wenn einer nicht auftaucht, füg ihn selbst hinzu

Dass ein Drucker nicht von selbst erscheint, ist in zwei Fällen **normal**:

- **Er ist in einem anderen Netzwerk.** Die Meldungen der Drucker gehen nicht von
  einem Netz ins andere.
- **Der Agent läuft in Docker Desktop**, auf Windows oder Mac. Docker läuft dort
  in einer virtuellen Maschine. Mit dem Windows-Installer passiert das nicht.

Dir entgeht dadurch nichts: Du fügst ihn selbst hinzu, und er funktioniert
genauso, mit Kamera und Steuerung, wenn die Maschine das hat. Klick auf **Per IP
hinzufügen**. Das geht in drei Schritten.

### 1. Wähl die Marke

Wähl die Marke deines Druckers: Jede hat ihre eigene Karte, und die mit Logo
stehen vorn. Wie deine Maschine kommuniziert, musst du nicht wissen; darum
kümmern wir uns. Wählst du **Elegoo**, fragen wir **Welchen Elegoo hast du?**,
weil es mehrere Familien gibt. **Klipper** und **Anderer Resindrucker (ChituBox)**
stehen am Ende unter **Allgemein**, für einen Eigenbau oder eine Marke, die nicht
in der Liste steht.

Wenn du nicht sicher bist, ob dein Modell unterstützt wird, findest du unten
**Unsicher? Sieh dir die Liste der kompatiblen Drucker an**; und wenn dein Drucker
fehlt, sag es uns auf Discord.

![Der erste Schritt von Drucker per IP hinzufügen: die Marken, die du verbinden kannst](/blog/media/2026-09-08-impresoras-red-local-agente/08-anadir-marca-de.png)

### 2. Gib seine Angaben ein

Nur das Nötigste:

- **Welcher Agent verbindet ihn?**, wenn du mehr als einen hast. Du kannst nur
  einen wählen, der online ist.
- **IP des Druckers**. Du findest sie auf dem Display des Druckers (Einstellungen
  → Netzwerk) oder in deinem Router.
- **Den Code des Druckers**, wenn diese Marke einen verlangt. Das Feld heißt so,
  wie der Hersteller ihn nennt: bei einem Bambu **LAN-Zugangscode**.
- **Name**, wenn du ihm einen eigenen geben willst. Das ist optional.

**Modell und Seriennummer tippst du nicht ein**: Die fragt der Agent beim Drucker
ab. Pflichtfelder haben ein **rotes Sternchen** und sind rot umrandet, solange sie
leer sind. Ganz unten sagt dir der Kasten **Denk daran**, was du bei dieser Marke
vor dem Verbinden vorbereiten musst.

![Der zweite Schritt: der Agent, die IP, der verpflichtende LAN-Zugangscode und der Kasten Denk daran](/blog/media/2026-09-08-impresoras-red-local-agente/09-anadir-datos-de.png)

### 3. Verbinde ihn

Klick auf **Verbinden**, und du siehst, wie es vorangeht: Der Agent bekommt die
Anfrage, sucht den Drucker unter dieser Adresse und verbindet sich. Am Ende steht
da **„Verbunden. Er steht jetzt in deiner Druckerliste.“**

![Der dritte Schritt: der Drucker ist verbunden und steht schon in der Liste](/blog/media/2026-09-08-impresoras-red-local-agente/10-anadir-conexion-de.png)

Wenn etwas schiefgeht, sagen wir es dir **in klaren Worten**: was gerade passiert
und was du prüfen solltest (unter dieser IP antwortet nichts, der Drucker lehnt
den Code ab …). Mit **Zurück** korrigierst du die Angabe und versuchst es noch
einmal. Die Originalmeldung des Druckers liegt eingeklappt unter **Technische
Details anzeigen**: Wenn du uns schreibst, kopier uns die mit, dann finden wir die
Ursache schneller.

:::info 💡 Reservier ihm die IP im Router
Wenn der Router einem Drucker eine neue Adresse gibt, suchen wir ihn von selbst
wieder, aber er ist eine Weile weg. Wenn du ihm die Adresse reservierst, vermeidest
du diese Lücke. Das ist eine Einstellung im Router, nicht in BolloPrint.
:::

## Was jede Marke von dir will

Hier entstehen die meisten Fragen. Es ist dasselbe, woran dich Schritt 2 erinnert,
kurz zusammengefasst:

| Marke | Was du an der Maschine tun musst | Kamera | Kannst du pausieren und abbrechen? |
|---|---|---|---|
| **Bambu Lab** | Den **LAN-Modus** am Display einschalten (Einstellungen → Netzwerk) und den **LAN-Zugangscode** verwenden, den er dir anzeigt | Ja | Ja, wenn du zusätzlich den **Entwicklermodus** einschaltest |
| **Prusa** (Beta: MK4, MK3.5, MK3.9, MINI, XL, CORE One) | **PrusaLink** einschalten und das **Passwort** verwenden, das er anzeigt (nicht das von Prusa Connect) | Nein | Ja |
| **Elegoo** (Saturn, Mars, Jupiter, Centauri Carbon) und **andere Resindrucker (ChituBox)** | Nichts, sie fragen nach keinem Passwort | Bei den Modellen, die eine haben | Ja |
| **Elegoo Centauri Carbon 2** | Nichts; nur wenn du am Display einen Code festgelegt hast, gib ihn ein | Ja | Nein |
| **Anycubic** (Beta: Kobra 3, Kobra S1, Kobra 4, Kobra X) | Den **LAN-Modus** einschalten (Einstellungen → Netzwerk). Dann nutzt der Drucker die Cloud und die App von Anycubic nicht mehr | Nein | Nein |
| **FlashForge** (Beta: Adventurer 5M, 5M Pro, AD5X, Creator 5) | **LAN Only** einschalten und den Prüfcode aus seinem Netzwerkmenü verwenden | Ja | Nein |
| **Snapmaker** (U1) | Nichts | Ja | Ja |
| **Klipper** (QIDI, Sovol, Voron, RatRig, Creality K1 …) | Meist nichts: nur wenn du in Moonraker einen API-Schlüssel gesetzt hast | Ja, wenn dein Klipper eine Webcam hat | Ja |

:::warning ⚠️ Bambu Lab: Der Zugangscode ändert sich
Jedes Mal, wenn du den LAN-Modus oder den Entwicklermodus ein- oder ausschaltest,
**erzeugt Bambu einen neuen Code**. Wenn ein Bambu, der gut lief, plötzlich keine
Verbindung mehr bekommt, ist das in neun von zehn Fällen der Grund: Schau noch
einmal auf den Code am Display und aktualisier ihn in BolloPrint. Und denk daran:
Der **Entwicklermodus** trennt ihn von Bambu Cloud, ab dann siehst du ihn nur noch
über den Agenten.
:::

:::info 💡 Dein Modell steht nicht in der Tabelle?
Schau unter [kompatible Drucker](/help/impresoras-compatibles). Wenn darin
**Klipper** läuft (jede selbst gebaute oder umgebaute Maschine), wird er
unterstützt, auch wenn die Marke auf keiner Liste steht.
:::

## Was dir der lokale Agent bringt

Mit dem laufenden Agenten bekommst du:

- **Fast alle Marken**: Bambu Lab, Prusa, Elegoo, Anycubic, FlashForge,
  Snapmaker und alles, was mit Klipper läuft. Die Cloud bietet das nicht, denn es
  gibt sie nur für Bambu Lab.
- **Kamera**: live, solange du die Seite offen hast, ein Foto, wann du willst, und
  ein Abschlussfoto im Verlauf jedes Drucks. Das ist keine Videoüberwachung: Es
  wird nichts aufgezeichnet.
- **Steuerung**: Pausieren, Fortsetzen und Abbrechen direkt aus BolloPrint, ohne
  zur Maschine zu laufen, bei denen, die es zulassen (schau in die Tabelle oben).
  Bei Bambu Lab mit dem Drucker im **LAN-Modus** und im **Entwicklermodus**.
- **Robustheit bei Internetausfällen**: Wenn deine Leitung ausfällt,
  **liest der Agent die Drucker weiter aus und speichert, was passiert**. Sobald
  die Verbindung zurück ist, schickt er alles, und dir fehlen diese Stunden nicht
  im Verlauf.
- **Unabhängigkeit vom Hersteller** und davon, dass seine Cloud weiter
  funktioniert.

Was auf keinem Weg geht, ist **Druckaufträge senden**: Die Datei schickst du
weiterhin aus deinem Slicer.

## Häufige Fragen

Die Fragen, die wir am häufigsten hören.

### Muss ich Ports am Router öffnen?

Nein. Keine Ports, keine feste IP, keine Firewall-Regeln. Es funktioniert hinter
einem ganz normalen Heimrouter.

### Brauche ich einen Agenten pro Drucker?

Nein. **Einer allein schafft die ganze Flotte.** Mehrere lohnen sich nur, wenn du
zwei Standorte oder zwei getrennte Netzwerke hast. Dann fragt dich **Per IP
hinzufügen**, welcher den Drucker verbindet.

### Was passiert, wenn ich den Rechner ausschalte oder eine neue Version herauskommt?

Beim Einschalten ist der Agent von selbst wieder da. Er aktualisiert sich auch
selbst: Wenn eine neue Version herauskommt, lädt er sie herunter und startet damit
neu, ohne dass du etwas anfassen musst. Du musst nur etwas tun, wenn wir dir
auf dem Bildschirm Bescheid geben.

### Warum kann ich nicht auf „Per IP hinzufügen“ klicken?

Weil keiner deiner Agenten verbunden ist, und das steht auch unter dem Button.
Hast du ihn noch nicht installiert, folg der Anleitung für dein Gerät; lief er
schon, prüf, ob der Rechner eingeschaltet ist und Internet hat.

:::info 💡 Brauchst du Hilfe?
Schreib uns über die [Kontaktseite](/contact) oder eröffne einen Thread in
[unserem Discord](/help/soporte). Wenn du uns sagst, welche Drucker du
hast, sagen wir dir genau, was du mit jedem tun musst.
:::

Viel Freude damit, deine ganze Flotte im Blick zu haben, wo immer du bist.

![Bollo, das Maskottchen von BolloPrint, mit Werkstattbrille vor einer Farm arbeitender 3D-Drucker](/blog/media/2026-09-08-impresoras-red-local-agente/07-bollo.webp "60%")

## Verwandte Dokumentation

- [Drucker verbinden](/help/conectar-impresoras): die zwei Wege und welcher zu dir passt
- [Der lokale Agent](/help/el-agente-local): die vollständige Referenz, mit allen Geräten, auf denen er läuft
- [Verbindungsarten](/help/tipos-de-conexion): was jede Druckerfamilie kann
- [Kompatible Drucker](/help/impresoras-compatibles): such hier dein Modell
