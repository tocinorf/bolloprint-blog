---
slug: install-bolloprint-agent-docker
title: "Docker: Verbinde alle deine 3D-Drucker"
description: "Auf einem NAS, Mini-PC oder Raspberry Pi mit Docker: Füg das Compose-Manifest aus BolloPrint ein und verbinde Bambu Lab, Prusa oder Klipper lokal."
date: 2026-12-29
updated: 2026-12-29
tags: [anleitungen]
---

Der **lokale Agent** ist das kleine Programm, das über dein eigenes Netzwerk mit
deinen Druckern spricht und BolloPrint erzählt, was er sieht. Wenn in der
Werkstatt schon ein Rechner mit **Docker** läuft, ist dieser Rechner alles, was
der Agent braucht.

- **Jeder Rechner mit Docker**: ein NAS, ein Mini-PC, der PC der Werkstatt, ein
  Raspberry Pi oder ein Server, den du ohnehin schon hast. Auch mit **Portainer**.
- **Eine einzige Datei, schon ausgefüllt**: BolloPrint gibt dir das Manifest, in
  dem die Schlüssel deines Agenten schon stehen. Es gibt nichts zu bearbeiten.
- **Du änderst nichts am Router**: keine offenen Ports, keine feste IP, keine
  Firewall-Regeln.
- **Er aktualisiert sich selbst**: Kommt eine neue Version heraus, installiert er
  sie von allein.

:::info 💡 Ist dein Rechner eine Synology, ein QNAP, ein TrueNAS, ein Windows-PC oder Home Assistant?
Dann schau dir vorher sein Paket an: Es wird wie jede andere Anwendung
installiert und mit einem Klick verknüpft, ganz ohne Manifest. Alle findest du in
der [Anleitung zum lokalen Netzwerk](/blog/connect-printers-local-network-agent). Docker ist für alles andere da.
:::

## Was du brauchst

- Einen Rechner in der Werkstatt, der **immer eingeschaltet** ist.
- **Docker** mit **Docker Compose**, oder **Portainer**.
- Am besten steht der Rechner **im selben Netzwerk wie die Drucker**, damit der
  Agent sie von allein findet.

Der Agent ist genügsam: Er braucht keinen leistungsstarken Rechner, das Manifest
begrenzt ihn auf 512 MB Arbeitsspeicher, und das Image läuft auf Intel/AMD genauso
wie auf ARM.

:::info 💡 Docker Desktop unter Windows oder Mac
Dort läuft Docker in einer virtuellen Maschine, die dein Netzwerk nicht sieht,
deshalb werden die Drucker nicht von allein erkannt. Der Agent funktioniert
exakt gleich; du fügst nur jeden Drucker über seine IP hinzu. Unter Windows hat
der [Windows-Installer](/blog/install-bolloprint-agent-windows) diese Einschränkung nicht.
:::

## 1. Leg den Agenten in BolloPrint an

Geh in BolloPrint zu **Einstellungen → Drucker**, öffne den Tab **Lokaler
Agent** und drück auf **Neuer Agent**. Er fragt dich **Wo installierst du ihn?**:
Wähle **Docker** unter **Mit einem Container**.

![Das Fenster Neuer lokaler Agent: Pakete für Synology, QNAP, Windows, Home Assistant und TrueNAS, und Docker und Kubernetes unter Mit einem Container](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Gib ihm einen Namen, der dir auch in sechs Monaten noch etwas sagt: **wo er
steht, nicht was er ist**. „Erdgeschoss“ oder „Halle 2“ passen; „Agent 1“ nicht.
Drück dann auf **Agent anlegen**.

![Schritt 2 von 3: der Name des Agenten, Erdgeschoss, und der Button Agent anlegen](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Kopier das Manifest

Jetzt zeigt dir BolloPrint das **Manifest**: eine kurze `docker-compose.yml`, in
der der Code deines Agenten, seine Identität und die passende Version **schon
eingetragen** sind. Lass den Tab **Docker Compose** gewählt, drück auf
**Kopieren** und speicher es an einem sicheren Ort. Drück danach auf **Speichern**.

![Das Docker-Compose-Manifest des neuen Agenten, mit seinen zwei Schlüsseln (hier unkenntlich gemacht) und dem Button Kopieren](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Kopier es jetzt: Die Schlüssel werden nur einmal angezeigt
Wir speichern sie nicht, deshalb können wir sie dir nicht noch einmal zeigen.
Verlierst du das Manifest, ist das kein Problem: Öffne den Agenten mit
**Bearbeiten** (in seinem Menü **⋮**), geh zu **Bereitstellung** und drück auf
**Schlüssel neu erzeugen**. Hat er sich noch nie verbunden, wird nichts getrennt.
:::

Zwei Zeilen solltest du verstehen, auch wenn du sie nicht anfassen wirst:

- `BP_AGENT_CODE` und `BP_AGENT_INSTANCE_ID` sind **die Schlüssel des Agenten**:
  für welche Werkstatt er arbeitet und wer er ist. Behandle sie wie ein Passwort.
- `network_mode: host` sorgt dafür, dass der Agent **dein Netzwerk sieht**, um die
  Drucker zu finden. Es öffnet keinen Port.

## 3. Starte ihn auf deinem Rechner

Füg das Manifest **unverändert** ein. Wähl die Variante, mit der du Docker nutzt:

**Docker Compose.** Leg einen Ordner an, zum Beispiel `bolloprint-agent`,
speicher darin das Manifest als `docker-compose.yml` und führ in diesem Ordner aus:

```
docker compose up -d
```

**Portainer.** Geh zu **Stacks → Add stack**, gib ihm den Namen
`bolloprint-agent`, füg das Manifest in den **Web editor** ein und drück auf
**Deploy the stack**.

Was du einfügst, ist das ganze Manifest, und es sieht ungefähr so aus. In deinem
stehen deine zwei Schlüssel dort, wo hier `<…>` steht: Kopier immer das aus
BolloPrint, nicht dieses hier.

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
      BP_AGENT_CODE: <der Code deines Agenten>
      BP_AGENT_INSTANCE_ID: <die Identität deines Agenten>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**Die Container-Verwaltung deines NAS.** Bringt dein NAS eine eigene mit (zum
Beispiel den **Container Manager** von Synology), leg ein neues **Projekt** an und
füg das Manifest als dessen `docker-compose.yml` ein. Das ist Docker Compose mit
Oberfläche.

## 4. Prüfe, ob er online ist

Zurück in BolloPrint steht in der Zeile des Agenten **Nicht installiert**, bis er
sich zum ersten Mal verbindet. Das ist kein Fehler: Du hast ihn nur noch nicht
gestartet. Sein Button **Installieren** zeigt dir die Kurzfassung dieser Schritte,
falls du sie brauchst.

![Der neue Docker-Agent, Nicht installiert, mit seinem Button Installieren, über einem anderen Agenten, der Online ist](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

Weniger als eine Minute nachdem du den Container gestartet hast, wechselt er auf
**Online**, mit dem Namen des Rechners, auf dem er läuft, und seiner Version. Er
fragt nicht nach einer Freigabe: Diese Installation ist bereits freigegeben.

![Der Docker-Agent Online, mit dem Docker-Logo, dem Namen des Rechners und seiner Version](/blog/media/2026-11-03-docker-agent/06-online.png)

Erscheint er nicht als online, schau nach, was der Agent auf diesem Rechner sagt:

```
docker logs bolloprint_agent --tail 50
```

Fast immer ist es eines von drei Dingen: Das Manifest wurde **nur zur Hälfte**
eingefügt, der Rechner hat **kein Internet**, oder eine **Firewall** blockiert den
ausgehenden Verkehr.

Ab jetzt erscheinen deine Drucker von allein unter **Drucker im lokalen
Netzwerk**, bereit zum **Hinzufügen**. Den restlichen Weg, Marke für Marke, findest
du in [Verbinde deine Drucker über dein eigenes Netzwerk](/blog/connect-printers-local-network-agent).

## Aktuell halten

Seit Version **2026.1.1** **aktualisiert sich der Agent selbst**: Er lädt die neue
Version herunter, prüft, dass sie wirklich von uns stammt, und startet mit ihr
neu. Das tut er nie, während einer seiner Drucker druckt. Du fasst deine Datei
nicht an.

Nur wenn BolloPrint dich bittet, von Hand zu aktualisieren (bei einem vor längerer
Zeit installierten Agenten, aus der Zeit vor der automatischen Aktualisierung),
musst du etwas tun, und das ist wenig: **nur die Version** am Ende der Zeile
`image:` ändern und neu ausrollen.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

Die passende Version steht in der Zeile `image:` im Tab **Bereitstellung** des
Agenten (**⋮ → Bearbeiten**). Danach, aus dem Ordner deiner `docker-compose.yml`:

```
docker compose pull
docker compose up -d
```

In Portainer öffnest du den Stack, änderst die Version, aktivierst **Re-pull image
and redeploy** und drückst auf **Update the stack**.

![Der Tab Bereitstellung des Agenten: das Manifest mit CHANGE_ME statt der Schlüssel, und unten Schlüssel neu erzeugen](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Füg das Manifest aus dem Tab Bereitstellung nicht über deine Datei ein
Bei einem schon bestehenden Agenten zeigt BolloPrint **CHANGE_ME** dort, wo die
Schlüssel stehen, weil es sie nicht speichert. Fügst du das über deine Datei ein,
verliert der Agent seine Schlüssel. Ändere nur die Version.
:::

## Auf einen anderen Rechner umziehen

Die Identität des Agenten steht **im Manifest**, dieselbe Datei auf einer anderen
Maschine gestartet **ist also derselbe Agent**, mit all seinen Druckern und ohne
Freigabe.

1. Stopp ihn auf dem alten Rechner: `docker compose down` in seinem Ordner, oder
   lösch den Stack in Portainer.
2. Kopier die `docker-compose.yml` auf den neuen Rechner und starte sie dort mit
   `docker compose up -d`.

Stopp den alten **zuerst**: Zwei Rechner mit denselben Schlüsseln gleichzeitig
werfen sich immer wieder gegenseitig aus der Verbindung.

## Wann du die Schlüssel neu erzeugst

**Schlüssel neu erzeugen** (im Tab **Bereitstellung** des Agenten) erzeugt einen
neuen Code und eine neue Identität und zeigt dir ein neues Manifest. Nutze es nur,
wenn du **das Manifest verloren hast** oder glaubst, dass **jemand anderes deine
Schlüssel hat**. Es trennt den laufenden Agenten sofort, bis du das neue Manifest
anstelle des alten ausrollst.

Zum Aktualisieren des Agenten brauchst du es nie.

## Häufige Fragen

### Brauche ich einen Agenten pro Drucker?

Nein. **Ein Agent betreut die ganze Flotte.** Mehrere brauchst du nur bei
getrennten Netzwerken oder verschiedenen Standorten, einen pro Ort.

### Kann ich dasselbe Manifest auf zwei Rechnern nutzen?

Nein. Für zwei Rechner legst du in BolloPrint zwei Agenten an, jeden mit seinem
eigenen Manifest.

### Was passiert, wenn ich den Rechner ausschalte?

Nichts. Sobald er wieder läuft, verbindet sich der Agent von allein neu. Und wenn
dein Internet ausfällt, liest der Agent die Drucker weiter aus und schickt alles,
sobald die Verbindung zurück ist.

### Wie entferne ich ihn?

Lösch ihn in BolloPrint (**⋮ → Löschen** in seiner Zeile) und stopp und lösch
danach den Container auf deinem Rechner (`docker compose down`). Seine Drucker
behalten ihre Nummer und ihren Verlauf, wenn du sie später wieder hinzufügst.

:::info 💡 Brauchst du Hilfe?
Stell eine Anfrage beim [Support](/help/soporte), über **Hilfe** in BolloPrint. Die
letzten Zeilen von
`docker logs bolloprint_agent` sind das Erste, worum wir dich bitten werden.
:::

## Weiterführende Dokumentation

- [Agent in Docker](/help/agente-en-docker): alle Schritte und alle Details
- [Der lokale Agent](/help/el-agente-local): welche Installation zu dir passt
- [Drucker im lokalen Netzwerk](/help/impresoras-por-red-local): deine Drucker hinzufügen
- [Kompatible Drucker](/help/impresoras-compatibles): such dein Modell
