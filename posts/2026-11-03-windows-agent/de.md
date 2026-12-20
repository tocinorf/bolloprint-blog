---
slug: install-bolloprint-agent-windows
title: "Windows: Verbinde alle deine 3D-Drucker"
description: "Ein Werkstatt-PC, der nie ausgeht? Installier den Agenten, verknüpf ihn und verbinde Bambu Lab, Prusa oder Klipper über dein lokales Netzwerk, ohne Cloud."
date: 2026-12-20
updated: 2026-12-20
tags: [anleitungen]
---

Fast jede Werkstatt hat einen: den PC in der Ecke, auf dem der Slicer läuft,
der die Versandetiketten druckt und der eigentlich nie ausgeschaltet wird.
Mehr als diesen PC braucht der **lokale Agent** nicht.

Der Agent ist das kleine Programm, das über dein eigenes Netzwerk mit deinen
Druckern spricht und BolloPrint erzählt, was er sieht. Unter Windows wird er wie
jedes andere Programm installiert, läuft unauffällig im Hintergrund weiter und
wird mit einem Klick mit deiner Werkstatt verknüpft.

- **Keine Codes oder Schlüssel zum Kopieren**: Du verknüpfst ihn auf seiner Seite und bestätigst in BolloPrint.
- **Kein Docker**: Es ist ein ganz normaler Windows-Installer.
- **Du änderst nichts am Router**: keine offenen Ports, keine feste IP.
- **Er aktualisiert sich selbst**: Kommt eine neue Version heraus, installiert er sie von allein.

## Was du brauchst

- Einen **PC mit Windows 10 oder 11 (64 Bit)** und einem Intel- oder AMD-Prozessor.
- Dieser PC muss **immer eingeschaltet** sein und **im selben Netzwerk wie deine Drucker** stehen.
  Wechselt er in den Energiesparmodus, sieht BolloPrint deine Drucker nicht mehr, bis er zurück ist.
- Du musst darauf **Programme installieren** dürfen: Windows fragt dich nach
  Administratorrechten.
- Du musst in BolloPrint der **Inhaber** der Werkstatt sein: Nur der Inhaber kann
  einen Agenten hinzufügen.

Du musst vorher in BolloPrint nichts anlegen. Der Agent kommt beim Verknüpfen
zu deiner Werkstatt hinzu.

## 1. Lade den Installer aus BolloPrint herunter

Geh in BolloPrint zu **Einstellungen → Drucker**, öffne den Tab **Lokaler
Agent** und drück auf **Neuer Agent**. Wähle unter **Mit einem Paket oder
Installer** die Option **Windows** und drück auf **Für Windows herunterladen**.

![Die Windows-Karte im Fenster Neuer Agent von BolloPrint: der Button Für Windows herunterladen und die drei Schritte von So installierst du ihn](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

Die Karte fasst in drei Schritten zusammen, was jetzt kommt. Dort musst du nichts
anlegen oder ausfüllen: Der Agent erscheint von allein in dieser Liste, sobald du
ihn verknüpfst.

Lade ihn immer dort herunter: Da gibt es jeweils die richtige Version. Wenn der
Browser dich warnt, dass diese Datei selten heruntergeladen wird, wähle
**Beibehalten**.

## 2. Komm an der Windows-Warnung vorbei

Unser Installer hat noch keine digitale Signatur, deshalb behandelt Windows ihn
als unbekanntes Programm. Beim Öffnen siehst du einen blauen Bildschirm: **Der
Computer wurde durch Windows geschützt**. Das ist normal:

1. Drück auf **Weitere Informationen**.

![Die SmartScreen-Warnung von Windows, mit markiertem Weitere Informationen](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Drück auf **Trotzdem ausführen**.

![Windows SmartScreen nach Weitere Informationen, mit dem Button Trotzdem ausführen](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Danach fragt Windows, ob du zulassen willst, dass die App Änderungen an deinem
Gerät vornimmt. Drück auf **Ja**: Der Agent braucht das, um sich als Dienst zu
installieren und deine Drucker im Netzwerk finden zu dürfen.

:::warning Kein „Trotzdem ausführen“ zu sehen?
Dann ist auf deinem PC die **Intelligente App-Steuerung**
(*Smart App Control*) aktiviert. Sie blockiert unsignierte Programme und lässt
keine Ausnahmen zu. Wir raten dir nicht, sie zu deaktivieren. Installier den
Agenten lieber auf **einem anderen, immer eingeschalteten Gerät im selben
Netzwerk** (einem NAS, einem Raspberry Pi, einem anderen PC): Alle findest du in
der [Anleitung zum lokalen Netzwerk](/blog/connect-printers-local-network-agent).
:::

## 3. Folge dem Assistenten

Er ist kurz:

1. Wähle die Sprache und lass den vorgeschlagenen Ordner.
2. Lass unter **Seite des Agenten** den Port auf **8257**. Ändern musst du ihn
   nur, wenn ein anderes Programm auf dem PC ihn schon nutzt; probier es dann mit **8364**.
3. Drück auf **Installieren**.

![Der Schritt des Assistenten für die Seite des Agenten, mit dem Port auf 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

Lass am Ende das Kästchen **Seite des Agenten öffnen, um ihn zu verknüpfen**
angehakt und drück auf **Fertigstellen**.

![Der letzte Schritt des Assistenten, mit angehaktem Seite des Agenten öffnen, um ihn zu verknüpfen](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

Jetzt läuft der Agent schon als Windows-Dienst: Er startet mit dem PC, arbeitet
weiter, auch wenn niemand angemeldet ist, und hat ein kleines
**BolloPrint-Symbol** neben der Uhr.

## 4. Verknüpf ihn mit deiner Werkstatt

Die Seite des Agenten öffnet sich in deinem Browser. Dort steht, dass der Agent
noch zu keiner Werkstatt gehört, und sie zeigt einen kurzen **Code**. Merk ihn
dir und drück auf **Mit BolloPrint verknüpfen**.

![Die Seite des Agenten, mit ihrem Code und dem Button Mit BolloPrint verknüpfen](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

BolloPrint öffnet sich. Melde dich mit dem Konto des Inhabers an, falls du nicht
schon angemeldet bist. Wenn du Inhaber mehrerer Werkstätten bist, fragt es **Zu
welcher Werkstatt fügst du ihn hinzu?**

![Auswählen, zu welcher Werkstatt der Agent hinzugefügt wird](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Danach siehst du die Bestätigung: den Namen deines PCs und einen **Code**. Prüfe,
ob es derselbe Code ist wie auf der Seite des Agenten, gib dem Agenten einen Namen,
den du wiedererkennst (besser, wo er steht, wie „Büro“, als „Agent 1“), und drück
auf **Zur Werkstatt hinzufügen**.

![Bestätigen in BolloPrint: der PC, der passende Code und der Name des Agenten](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Nur, wenn du selbst gedrückt hast
Bestätige nur, wenn du gerade auf deinem eigenen PC **Mit BolloPrint verknüpfen**
gedrückt hast. Wenn dir jemand einen Link geschickt hat, um „einen Agenten
hinzuzufügen“, schließ ihn.
:::

## 5. Prüfe, ob er läuft

Du landest unter **Einstellungen → Drucker → Lokaler Agent**, mit deinem neuen
Agenten in der Liste, **Online**, mit dem Windows-Logo. Die Seite des Agenten auf
deinem PC zeigt jetzt **Verknüpft mit** und den Namen deiner Werkstatt.

![Der Windows-Agent Online in BolloPrint, mit dem Windows-Logo und seiner Version](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

Nach ein paar Minuten tauchen die Drucker, die er in deinem Netzwerk findet,
unter **Drucker im lokalen Netzwerk** auf (drück auf **Jetzt suchen**, wenn du
gerade einen eingeschaltet hast). Füge die hinzu, die du willst: Die
[Anleitung zum lokalen Netzwerk](/blog/connect-printers-local-network-agent)
führt dich Marke für Marke.

## Das Symbol neben der Uhr

Das BolloPrint-Symbol ist deine Abkürzung zum Agenten. Mit einem Klick öffnest du
die Seite des Agenten; mit der rechten Maustaste siehst du, ob der Agent läuft,
und kannst ihn deinstallieren oder das Symbol ausblenden. Wenn du es neben der
Uhr nicht siehst, steckt es unter dem kleinen Pfeil **^** mit den
ausgeblendeten Symbolen.

![Das Menü des BolloPrint-Symbols in der Windows-Taskleiste](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Das Symbol auszublenden hält nichts an: Der Agent läuft weiter, und das Symbol
kommt bei der nächsten Anmeldung zurück. Außerdem findest du **BolloPrint-Agent**
im Startmenü.

## Aktuell halten

Du musst nichts tun. Wenn eine neue Version erscheint, lädt der Agent sie
herunter, prüft, dass sie wirklich von uns stammt, und startet damit neu. Deine
Drucker, ihr Verlauf und die Verknüpfung mit deiner Werkstatt bleiben, wie sie sind.

Wenn du ihn irgendwann selbst aktualisieren willst, lade den Installer noch einmal
von derselben Stelle herunter und installiere ihn **über** den vorhandenen. Er
merkt sich deinen Ordner und deinen Port, also drückst du bis zum Ende auf
**Weiter**, und es bleibt derselbe Agent in derselben Werkstatt. Du musst ihn
vorher weder deinstallieren noch neu verknüpfen.

## Umziehen oder entfernen

Ihn auf **demselben PC** neu zu installieren ändert nichts: Der Agent weiß noch,
wer er ist, und kommt verknüpft zurück.

Ihn auf **einen anderen PC** umzuziehen heißt, einen neuen Agenten einzurichten:
Installier ihn dort, verknüpf ihn und füge ihm deine Drucker hinzu. Sie wechseln
mit ihrem ganzen Verlauf zu ihm. Lösche danach den alten Agenten in BolloPrint
(**⋮** → **Löschen** in seiner Zeile) und deinstallier ihn auf dem alten PC.

Um ihn aus deiner Werkstatt zu entfernen, lösch ihn in BolloPrint (**⋮** →
**Löschen** in seiner Zeile). Der Agent merkt das innerhalb von Sekunden, und
seine Seite bietet wieder **Mit BolloPrint verknüpfen** an; wenn du ihn erneut
verknüpfst, kommt er als neuer Agent hinzu.

Zum Deinstallieren: Rechtsklick auf das BolloPrint-Symbol → **Deinstallieren…**,
oder geh zu **Windows-Einstellungen → Apps → Installierte Apps**, such
**BolloPrint Agent** und deinstallier ihn dort. Entfernt werden das Programm, der
Dienst, das Symbol und seine Freigabe in der Firewall. Wenn du ihn nicht mehr
nutzen willst, lösch ihn auch in BolloPrint.

## Etwas läuft nicht?

- **Die Seite des Agenten öffnet sich nicht**: Klick mit der rechten Maustaste auf
  das BolloPrint-Symbol. Steht dort, dass der Agent nicht antwortet, starte den PC
  neu. Hilft das nicht, nutzt vielleicht ein anderes Programm den Port: Lass den
  Installer noch einmal laufen und wähle **8364**.
- **„Der Link ist abgelaufen oder wurde schon benutzt“**: Die Bestätigung gilt nur
  ein paar Minuten. Drück noch einmal auf **Mit BolloPrint verknüpfen**.
- **Deine Werkstatt erscheint beim Verknüpfen nicht**: Nur der Inhaber der
  Werkstatt kann einen Agenten verknüpfen.
- **Er findet keine Drucker**: Der PC und die Drucker sind nicht im selben Netzwerk
  (ein VPN, das Gastnetz oder ein separates WLAN verhindern das). Füge sie per IP
  hinzu, dann funktionieren sie genauso.
- **Er geht jede Nacht offline**: Der PC wechselt in den Energiesparmodus. Stell
  unter **Windows-Einstellungen → System → Netzbetrieb** ein, dass er im
  Netzbetrieb nie in den Energiesparmodus wechselt.

Alles Weitere, Schritt für Schritt, steht in der Anleitung
[**Agent unter Windows**](/help/agente-en-windows).

Viel Spaß mit deinen Druckern im Blick, mit dem Werkstatt-PC als Brücke.

![Bollo, das Maskottchen von BolloPrint, neben dem Windows-Logo](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
