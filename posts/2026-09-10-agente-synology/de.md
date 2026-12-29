---
slug: install-bolloprint-agent-synology
title: "Synology: Verbinde alle deine 3D-Drucker"
description: "Ein DSM-Paket: Installier es über das Paket-Zentrum und verknüpf es mit einem Klick. Bambu Lab, Prusa oder Klipper über dein lokales Netzwerk, ohne Cloud."
date: 2026-12-27
updated: 2026-12-27
tags: [anleitungen]
---

Wenn du eine Synology in der Werkstatt hast, hast du schon einen Platz für den
BolloPrint-Agenten. Sie läuft Tag und Nacht, hängt im selben Netzwerk wie deine
Drucker und kümmert sich ohnehin schon um deine anderen kleinen Dienste.

Der Agent kommt als **DSM-Paket**: Er wird wie jede andere Synology-Anwendung
installiert und erscheint im Hauptmenü von DSM. Kein Docker, kein Container
Manager, kein Text zum Einfügen und kein Code zum Kopieren. Rechne mit zehn
Minuten.

:::info
Hier geht es nur darum, **den Agenten auf einer Synology zu installieren**. Was
der Agent ist, welche Marken er unterstützt und wie du jeden Drucker hinzufügst,
steht in der
[Anleitung zum lokalen Netzwerk](/blog/connect-printers-local-network-agent).
Wenn du hier fertig bist, mach dort weiter.
:::

## Warum auf dem NAS und nicht auf deinem Laptop

Weil der Agent nur etwas bringt, solange er wach ist. Läuft er auf dem Rechner,
den du beim Gehen ausschaltest, fehlen dir diese Stunden: was gedruckt wurde,
wie lange es gedauert hat, ob ein Druck um drei Uhr morgens stehen geblieben ist.
Das NAS ist sowieso eingeschaltet.

Den Rest gibt es gratis dazu: Es hängt im Netzwerk der Drucker, und genau
deshalb findet der Agent sie von allein. Und er ist leicht: Das NAS macht mit
allem anderen weiter wie bisher.

:::info 💡 Nein, du musst nichts am Router ändern
Der Agent **ruft nach außen** bei BolloPrint an, so wie wenn du eine Webseite
öffnest. Er nimmt nie Verbindungen aus dem Internet an: keine offenen Ports,
keine feste IP, keine Firewall-Regeln. Er funktioniert genauso hinter einem
normalen Heimrouter oder einem Glasfaseranschluss mit CGNAT.
:::

## Was du brauchst, bevor du loslegst

Prüf das lieber jetzt als mittendrin:

- **DSM 7 oder neuer.** Das siehst du unter **Systemsteuerung →
  Infocenter**. Mit DSM 6 funktioniert es nicht.
- **Den Prozessor deines NAS.** Im selben **Infocenter**. Intel oder AMD sind
  64 Bit; bei ARM steht auf der Seite deines Modells auf der Synology-Website,
  ob es 64 oder 32 Bit sind. Das brauchst du, um den richtigen Download zu wählen.
- **Ein Administrator-Konto in DSM.** Nur Administratoren können Pakete
  installieren und die Seite des Agenten öffnen.
- **Inhaber der Werkstatt in BolloPrint sein.** Beim Verknüpfen des Agenten
  erscheinen nur die Werkstätten, deren Inhaber du bist.
- **NAS und Drucker im selben Netzwerk.** In getrennten Netzwerken (VLANs)
  funktioniert der Agent trotzdem, aber du musst jeden Drucker über seine IP hinzufügen.

## 1. Lade das Paket herunter

Geh in BolloPrint zu **Einstellungen → Drucker → Lokaler Agent → Neuer Agent**
und wähl **Synology**.

Es gibt einen Download-Button pro Prozessortyp: **Intel oder AMD (64 Bit)**,
**ARM (64 Bit)** und **ARM (32 Bit)**. Klick auf deinen. Es wird eine Datei mit
der Endung `.spk` heruntergeladen: ein DSM-Paket. Wenn du nicht weißt, welcher es
ist, führt dich der Link direkt unter den Buttons zur Synology-Website, wo du es
für dein Modell nachsehen kannst.

![Neuer Agent → Synology in BolloPrint: drei Download-Buttons, einer pro Prozessortyp, und darunter die drei Installationsschritte](/blog/media/2026-09-10-agente-synology/01-new-agent-synology.png)

Achte darauf, was auf diesem Bildschirm **nicht** ist: kein Code, kein
Schlüssel, nichts anzulegen. Der Agent entsteht erst, wenn du ihn verknüpfst, in Schritt 3.

## 2. Installier es über das Paket-Zentrum

Öffne DSM im Browser und geh ins **Paket-Zentrum**. Klick oben rechts auf
**Manuelle Installation**, dann auf **Durchsuchen**, wähl die `.spk`-Datei, die
du gerade heruntergeladen hast, und klick auf **Weiter**.

![Manuelle Installation im Paket-Zentrum von DSM: das Paket des Agenten ausgewählt und der Button Next](/blog/media/2026-09-10-agente-synology/02-manual-install.png "60%")

DSM weist dich darauf hin, dass das Paket nicht von Synology veröffentlicht
wird. Bestätige das, um weiterzumachen.

Der Assistent zeigt dir nur eine einzige Einstellung: den **Port der
Agentenseite**, mit **8257** schon eingetragen. Lass ihn so, außer DSM sagt dir,
dass er belegt ist; dann trag **8364** ein. Klick auf **Weiter** und in der
Zusammenfassung auf **Fertig**.

![Der Installationsassistent des Pakets: der Port der Agentenseite, 8257, und was danach zu tun ist](/blog/media/2026-09-10-agente-synology/03-install-wizard.png "60%")

Nach einer Minute steht das Paket auf **Läuft**, und **BolloPrint Agent**
erscheint im Hauptmenü von DSM.

:::info 💡 „Dieses Paket ist mit deinem Modell nicht kompatibel“
Du hast das Paket für einen anderen Prozessor heruntergeladen. Geh zurück zu
BolloPrint und lade das andere herunter.
:::

## 3. Verknüpf ihn mit deiner Werkstatt

Das ist der Schritt, der das alte „Kopier diesen Code und füg ihn dort ein“ ersetzt.

Öffne das **Hauptmenü** von DSM (das Symbol oben links) und klick auf
**BolloPrint Agent**. In einem neuen Tab öffnet sich die Seite des Agenten: Dort
steht, dass er noch zu keiner Werkstatt gehört, und sie zeigt einen kurzen **Code**.

![Das Hauptmenü von DSM mit markiertem BolloPrint-Agent-Symbol](/blog/media/2026-09-10-agente-synology/04a-dsm-main-menu.webp "75%")

![Die Seite des Agenten, noch nicht verknüpft, mit ihrem Code und dem Button Mit BolloPrint verknüpfen](/blog/media/2026-09-10-agente-synology/04-agent-page.png "60%")

Klick auf **Mit BolloPrint verknüpfen**. BolloPrint öffnet sich (melde dich an,
falls nötig) und fragt, zu welcher Werkstatt er gehört. Danach zeigt es dir das
**Gerät** — den Namen deines NAS und „Synology“ — und den **Code**. Prüfe, dass
er **derselbe** ist wie auf der Seite des Agenten, und klick auf **Zur Werkstatt
hinzufügen**.

![BolloPrint bittet um Bestätigung des Agenten: das Gerät, AST-SYN01 · Synology, derselbe Code wie auf der Seite des Agenten und Zur Werkstatt hinzufügen](/blog/media/2026-09-10-agente-synology/05-confirm.png "60%")

Du landest wieder auf der Seite des Agenten, auf der jetzt **Verknüpft mit**
deiner Werkstatt steht.

:::warning 🔐 Bestätige nur, was du gerade selbst angeklickt hast
Wenn du jemals einen Link bekommst, um „einen Agenten hinzuzufügen“, den du nicht
angefordert hast, schließ ihn. Ein Agent wird nur über seine eigene Seite
verknüpft, und auf einer Synology kann diese Seite nur ein Administrator deines NAS öffnen.
:::

## 4. Prüfe, ob er läuft

In BolloPrint, unter **Einstellungen → Drucker → Lokaler Agent**: Da ist der
Agent, mit dem Namen deines NAS und dem Synology-Logo, **Online**. Darauf kommt es
an: Es heißt, dass der ganze Kreislauf funktioniert.

![Der Synology-Agent Online unter Einstellungen → Drucker → Lokaler Agent, darunter die Drucker, die er im lokalen Netzwerk gefunden hat](/blog/media/2026-09-10-agente-synology/06-agent-online.png "75%")

Nach etwa einer Minute fängt er an, Drucker in deinem Netzwerk zu finden. Sie
erscheinen unter **Drucker im lokalen Netzwerk**, und von dort aus fügst du sie
hinzu; die, die nicht von allein auftauchen, mit **Per IP hinzufügen**. Marke für
Marke steht alles in der
[Anleitung zum lokalen Netzwerk](/blog/connect-printers-local-network-agent).

## Aktuell halten

**Du musst fast nie etwas tun:** Der Agent aktualisiert sich von allein. Wenn
eine neue Version erscheint, lädt er sie herunter, prüft, dass sie von uns ist,
und startet mit ihr neu.

Nur wenn BolloPrint dir sagt, dass der Agent eine **manuelle Aktualisierung**
braucht, machst du sie selbst, und das heißt: **das neue Paket über das
vorhandene installieren**. Lade es noch einmal von derselben Stelle in BolloPrint
herunter (**Lokaler Agent → Neuer Agent → Synology**) und wähl im
**Paket-Zentrum → Manuelle Installation** die neue Datei. DSM erkennt, dass es
schon installiert ist, und aktualisiert es, ohne noch einmal nach dem Port zu
fragen. Der Agent bleibt mit derselben Werkstatt verknüpft, mit denselben
Druckern und ihrem ganzen Verlauf. Du musst nichts neu verknüpfen.

Sobald das Paket im Katalog des Synology-Paket-Zentrums steht, meldet sich das
Paket-Zentrum selbst, und Aktualisieren ist ein Klick.

:::warning Zum Aktualisieren nicht deinstallieren
Beim Deinstallieren wird die Identität des Agenten gelöscht: Was du danach
installierst, ist ein **neuer** Agent, den du noch einmal verknüpfen musst. Zum
Aktualisieren immer darüber installieren.
:::

## Umziehen oder neu anfangen

Einen Agenten „umziehen“ geht nicht, ist aber auch nicht nötig: Was umzieht,
sind die Drucker, und zwar mit ihrem ganzen Verlauf.

1. Installier das Paket auf dem neuen NAS und verknüpf es. Es erscheint als
   zweiter Agent.
2. Öffne jeden Drucker mit **Bearbeiten** in seinem Menü **⋮** und stell ihn auf
   den neuen Agenten um.
3. Wenn der alte keine Drucker mehr hat, **lösch ihn** über das Menü **⋮**
   seiner Zeile.

Um den Agenten ganz zu entfernen: in DSM **Paket-Zentrum → BolloPrint Agent
→ Aktion → Deinstallieren**, und dann den Agenten in BolloPrint über sein Menü
**⋮** **löschen**. Andersherum geht es auch: Sobald du ihn in BolloPrint löschst,
merkt der Agent das, vergisst seine Verknüpfung, und seine Seite bietet wieder **Mit
BolloPrint verknüpfen** an. Es geht in keinem Fall etwas verloren: Fügst du später
einen seiner Drucker wieder hinzu, kommt er mit seiner Nummer und seinem Verlauf zurück.

## Etwas läuft nicht?

| Was du siehst | Woran es meistens liegt |
|---|---|
| Der Assistent sagt, dass Port 8257 belegt ist | Eine andere Anwendung auf dem NAS nutzt ihn. Trag 8364 ein und mach weiter. |
| „Nicht kompatibel mit deinem Modell“ | Das Paket für einen anderen Prozessor. Lade das richtige herunter. |
| Beim Öffnen von BolloPrint Agent wirst du aufgefordert, dich bei DSM anzumelden | Öffne ihn über das Hauptmenü von DSM, angemeldet als Administrator. |
| Auf der Seite steht, dass der Agent nicht antwortet | Das Paket ist gestoppt oder startet gerade. Im Paket-Zentrum **Aktion → Ausführen**, und warte ein paar Sekunden. |
| Beim Verknüpfen erscheint deine Werkstatt nicht | Es erscheinen nur die Werkstätten, deren **Inhaber** du bist. Bitte den Inhaber, ihn zu verknüpfen. |
| „Diese Verknüpfungsanfrage ist ungültig“ oder abgelaufen | Geh zurück zur Seite des Agenten und klick noch einmal auf **Mit BolloPrint verknüpfen**. |
| Nach einem Neustart des NAS dauert es, bis er zurück ist | Gib ihm ein paar Minuten: Er startet mit DSM und versucht es von allein weiter, bis das NAS Internet hat. |
| Er findet keinen einzigen Drucker | Im selben Netzwerk? Wenn nicht, füg sie per IP hinzu. Wenn du gerade einen eingeschaltet hast, klick auf **Jetzt suchen**. Wenn die DSM-Firewall aktiviert ist, gib die Ports von BolloPrint Agent frei (er steht beim Anlegen einer Regel in der Liste der Anwendungen). |

## Lieber Docker?

Wenn dein NAS schon Container Manager nutzt und du lieber alles in Containern
hast, läuft der Agent auch als Container. Die Schritte stehen unter
[Agent in Docker](/blog/install-bolloprint-agent-docker). Für die meisten Werkstätten ist das
Paket einfacher: Es ist eine DSM-Anwendung wie jede andere und wird mit einem
Klick verknüpft.

Viel Spaß mit deinen Druckern im Blick, mit deiner Synology als Brücke.

![Bollo, das Maskottchen von BolloPrint, neben dem Synology-Logo](/blog/media/2026-09-10-agente-synology/10-bollo.webp "60%")

## Weiterlesen

- [Agent auf Synology](/help/agente-en-synology) — die komplette Anleitung: installieren, aktualisieren, umziehen, deinstallieren und was zu tun ist, wenn etwas nicht läuft
- [Der lokale Agent](/help/el-agente-local) — was er macht, mehrere Agenten und Diagnose
- [Drucker über das lokale Netzwerk](/help/impresoras-por-red-local) — deine Maschinen hinzufügen
- [Kompatible Drucker](/help/impresoras-compatibles) — hier findest du dein Modell
