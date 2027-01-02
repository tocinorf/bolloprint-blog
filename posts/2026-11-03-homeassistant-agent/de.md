---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: Verbinde alle deine 3D-Drucker"
description: "Der Agent als App für Home Assistant OS: mit einem Klick hinzufügen, verknüpfen und Bambu Lab, Prusa oder Klipper lokal verbinden, ohne Cloud."
date: 2027-01-02
updated: 2027-01-02
tags: [anleitungen]
---

Wenn in deiner Werkstatt ein Home Assistant Tag und Nacht läuft, hast du den
schwierigsten Teil beim Einrichten des **lokalen Agenten** schon gelöst: einen
Rechner zu finden, der immer eingeschaltet ist und im selben Netzwerk wie deine
Drucker steht.

Der Agent ist das kleine Programm, das über dein eigenes Netzwerk mit deinen
Druckern spricht und BolloPrint erzählt, was er sieht. In Home Assistant wird er
als **App** installiert, direkt aus dem App-Store von Home Assistant, und mit
einem Klick mit deiner Werkstatt verknüpft.

- **Keine Codes oder Schlüssel zum Kopieren**: Du verknüpfst ihn auf seiner
  Seite und bestätigst in BolloPrint.
- **Du änderst nichts am Router**: keine offenen Ports, keine feste IP.
- **Er kümmert sich um sich selbst**: Der Agent aktualisiert sich von allein, und
  die App, wenn Home Assistant es dir anbietet.

## Was du brauchst

- **Home Assistant OS**, die Installation, die einen App-Store mitbringt. Wenn
  dein Home Assistant in Docker läuft („Container“), hat er keine Apps:
  Installiere den Agenten mit Docker, wie es
  [der Docker-Artikel](/blog/install-bolloprint-agent-docker) beschreibt.
- **Ein 64-Bit-Gerät**: ein Mini-PC oder ein PC mit Intel oder AMD, ein Raspberry
  Pi 4 oder 5 oder ein Home Assistant Green oder Yellow. Ein Raspberry Pi 3 oder
  ein 32-Bit-System reicht nicht.
- Home Assistant muss **im selben Netzwerk wie deine Drucker** sein. Wenn er in
  einer virtuellen Maschine läuft, muss deren Netzwerk im Modus **Brücke** (Bridge) sein, nicht NAT.
- Du musst in BolloPrint **Inhaber** der Werkstatt sein: Der Agent lässt sich nur
  mit einer Werkstatt verknüpfen, die dir gehört.

## 1. Füg BolloPrint zu deinem Home Assistant hinzu

Es gibt zwei Wege, ihn hinzuzufügen. Beide führen ans selbe Ziel.

### Variante A: mit dem Button (automatisch)

Öffne BolloPrint auf einem Computer oder Handy im Netzwerk der Werkstatt und geh
zu **Einstellungen → Drucker → Lokaler Agent → Neuer Agent**. Wähle unter **Mit
einem Paket oder Installer** die Option **Home Assistant** und drück auf **Zu Home
Assistant hinzufügen**.

![Die Home-Assistant-Karte in BolloPrint, mit dem Button Zu Home Assistant hinzufügen und den drei Installationsschritten](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

Der Button öffnet **My Home Assistant**, eine Seite von Home Assistant, die dich
zu deinem eigenen Home Assistant weiterleitet. Da sie nicht weiß, wo deiner
steht, **fragt sie beim ersten Mal nach seiner Adresse**: dieselbe, die du im
Browser eingibst, um Home Assistant zu öffnen, etwa
`http://homeassistant.local:8123` oder `http://192.168.1.50:8123`. Sie wird nur
in diesem Browser gespeichert.

![My Home Assistant fragt nach der Adresse deines Home Assistant, mit dem Hinweis, dass sie nur in deinem Browser gespeichert wird](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

Ab dann zeigt sie **Your instance URL** mit dieser Adresse an (mit dem Stift
änderst du sie), und du musst nur noch auf **Open link** drücken.

![My Home Assistant bereit, den Link in deinem Home Assistant zu öffnen, mit der gespeicherten Adresse darunter](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Dein Home Assistant fragt, ob du das App-Repository von BolloPrint
(`github.com/bolloprint/agent-home-assistant`) hinzufügen willst. Drück auf
**Hinzufügen**.

![Home Assistant fragt, ob das App-Repository von BolloPrint hinzugefügt werden soll](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Variante B: von Hand

Wenn dich der Button nicht zu deinem Home Assistant bringt (anderer Browser,
andere Adresse), füg das Repository selbst hinzu:

1. Geh in Home Assistant zu **Einstellungen → Apps → App-Store**.
2. Öffne oben rechts das Menü **⋮** und geh zu **Repositories**.

![Das Menü ⋮ des App-Stores mit Repositories](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Drück auf **Hinzufügen**, füg `https://github.com/bolloprint/agent-home-assistant`
   ein und drück auf **Hinzufügen**.

![Der Dialog zum Hinzufügen eines Repositorys mit der Adresse von BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

Danach hat BolloPrint seinen eigenen Abschnitt im Store.

## 2. Installier und starte die App

**BolloPrint Agent** erscheint jetzt im App-Store, in einem eigenen Abschnitt
für BolloPrint: Es ist die mit dem BolloPrint-Hund. Öffne sie und drück auf
**Installieren**. Home Assistant bereitet die App selbst vor; das dauert ein,
zwei Minuten.

![Die App BolloPrint Agent in Home Assistant, bereit zur Installation](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Drück danach auf **Starten** und lass **Beim Systemstart starten** aktiviert,
damit der Agent bei jedem Neustart von Home Assistant von selbst wieder hochkommt.

![Die laufende App, mit aktiviertem Beim Systemstart starten und dem Button Benutzeroberfläche öffnen](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Verknüpf ihn mit deiner Werkstatt

Drück auf der Seite der App auf **Benutzeroberfläche öffnen**. Die Seite des
Agenten öffnet sich in einem neuen Tab: Dort steht, dass er noch zu keiner
Werkstatt gehört, und sie zeigt einen kurzen Code.

![Die Seite des Agenten, mit seinem Code und dem Button Mit BolloPrint verknüpfen](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Drück auf **Mit BolloPrint verknüpfen**. Du landest in BolloPrint (melde dich mit
deinem Konto an, wenn danach gefragt wird):

1. Wähl die Werkstatt.
2. Prüf, dass der Code **derselbe** ist wie auf der Seite des Agenten.
3. Schau dir den vorgeschlagenen Namen für den Agenten an, änder ihn, wenn du
   willst, und bestätige.

![Die Verknüpfung in BolloPrint bestätigen: die Werkstatt, der Code und der Name des Agenten](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Du kommst zurück auf die Seite des Agenten, auf der jetzt steht, dass er mit
deiner Werkstatt verknüpft ist. In BolloPrint erscheint der Agent unter
**Einstellungen → Drucker → Lokaler Agent** in weniger als einer Minute als
**Online**, mit dem Logo von Home Assistant, und beginnt, deine Drucker zu suchen.

![Der Home-Assistant-Agent in der Liste der lokalen Agenten von BolloPrint: Online, mit dem Logo von Home Assistant und seiner Version](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Mach es aus dem Netzwerk der Werkstatt
Die Seite des Agenten öffnet sich nur innerhalb deines lokalen Netzwerks. Wenn
du von außen auf Home Assistant zugreifst (über den Fernzugriff oder ein VPN),
lädt **Benutzeroberfläche öffnen** nicht. Verknüpfe ihn von einem Computer oder
Handy, das im Netzwerk der Werkstatt ist.
:::

In BolloPrint musst du nichts anlegen: Erst das Bestätigen der Verknüpfung fügt
den Agenten zur Liste hinzu.

## Wenn Port 8257 schon belegt ist

Die Seite des Agenten nutzt Port **8257** auf dem Home-Assistant-Gerät. Wenn ihn
schon etwas anderes belegt, stoppt die App gleich nach dem Start, und ihr Tab
**Protokoll** zeigt `address already in use`. Öffne den Tab **Konfiguration** der
App, trag unter **Netzwerk** eine andere Nummer ein (zum Beispiel 8364), drück auf
**Speichern** und bestätige, wenn Home Assistant fragt, ob die App neu gestartet
werden soll. **Benutzeroberfläche öffnen** bringt dich dann zum neuen Port, und der
Agent bleibt verknüpft.

## Auf dem neuesten Stand halten

Hier werden zwei Dinge aktualisiert, und du musst fast nie etwas tun:

- **Der Agent**, der Teil, der mit deinen Druckern spricht, aktualisiert sich von
  allein, sobald BolloPrint eine neue Version veröffentlicht.
- **Die App**, der Teil, der den Agenten in Home Assistant startet, wird
  aktualisiert, wenn Home Assistant dir eine neue Version von **BolloPrint
  Agent** meldet: Drück auf ihrer Seite auf **Aktualisieren**, oder schalte
  **Automatische Updates** ein und vergiss es.

Ein Update hebt die Verknüpfung des Agenten nie auf. Seine Identität wird in den
Daten der App gespeichert, die auch in den Backups von Home Assistant enthalten sind.

## Auf ein anderes Gerät umziehen oder entfernen

Wenn du die App neu installierst oder auf **einen anderen Home Assistant**
bringst, verknüpfe sie erneut: Sie wird ein **neuer Agent**. Füg deine Drucker
mit ihm hinzu, und sie kommen mit ihrer Nummer und ihrem ganzen Verlauf mit.
Lösch danach den alten Agenten, der dann keine Drucker mehr hat.

Um ihn ganz zu entfernen, lösch zuerst den Agenten in BolloPrint (**⋮** →
**Löschen** in seiner Zeile). Nach ein paar Sekunden bietet seine Seite wieder
**Mit BolloPrint verknüpfen** an. Deinstallier danach die App in Home Assistant
und entferne, wenn du es nicht mehr brauchst, das Repository unter **Repositories**.

Wenn du die App deinstallierst, ohne vorher den Agenten zu löschen, bleibt er in
BolloPrint als **Offline** stehen: Lösch ihn über sein Menü **⋮**.

## Klappt etwas nicht?

Als Erstes schaust du in den Tab **Protokoll** der App in Home Assistant: Dort
steht, was der Agent tut und, wenn er stoppt, warum. Die häufigsten Stolpersteine:

- **Die App erscheint nicht im Store**: im App-Store **⋮** → **Nach Updates
  suchen**, und lade die Seite neu.
- **Du kannst sie nicht installieren**: Das Gerät ist 32-Bit. Die App braucht 64 Bit.
- **Er findet keinen Drucker**: Home Assistant und die Drucker sind nicht im
  selben Netzwerk, oder die virtuelle Maschine nutzt NAT. Füg sie per IP hinzu,
  und sie funktionieren genauso.
- **Beim Verknüpfen erscheint deine Werkstatt nicht**: Nur der Inhaber der
  Werkstatt kann einen Agenten verknüpfen.

Um deine Drucker Marke für Marke hinzuzufügen, folge der
[Anleitung zum lokalen Netzwerk](/blog/connect-printers-local-network-agent). Alles andere, Schritt für Schritt, steht in der Hilfe
[**Agent in Home Assistant**](/help/agente-en-home-assistant).

Viel Freude mit deinen Druckern im Blick, mit Home Assistant als Brücke.

![Bollo, das Maskottchen von BolloPrint, neben dem Logo von Home Assistant](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
