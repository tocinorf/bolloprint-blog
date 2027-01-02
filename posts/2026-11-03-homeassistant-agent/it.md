---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant: collega tutte le stampanti 3D"
description: "L'agente come app di Home Assistant OS: aggiungilo con un pulsante, collegalo e connetti Bambu Lab, Prusa o Klipper tramite la rete locale, senza cloud."
date: 2027-01-02
updated: 2027-01-02
tags: [tutorial]
---

Se nel tuo laboratorio c'è un Home Assistant acceso giorno e notte, hai già
risolto la parte più difficile dell'installazione dell'**agente locale**: trovare
un computer sempre in funzione e nella stessa rete delle tue stampanti.

L'agente è il piccolo programma che parla con le tue stampanti tramite la tua
rete e comunica a BolloPrint quello che vede. In Home Assistant si installa come
**un'app**, dallo store di app di Home Assistant stesso, e lo colleghi al tuo
laboratorio con un pulsante.

- **Niente codici né chiavi da copiare**: lo colleghi dalla sua pagina e
  confermi in BolloPrint.
- **Non tocchi il router**: niente porte aperte, niente IP fisso.
- **Si cura da solo**: l'agente si aggiorna da solo, e l'app quando te lo
  propone Home Assistant.

## Cosa ti serve

- **Home Assistant OS**, che è l'installazione con lo store delle app. Se il tuo
  Home Assistant gira in Docker («Container»), non ha app: installa l'agente
  con Docker, come spiega
  [l'articolo su Docker](/blog/install-bolloprint-agent-docker).
- **Un dispositivo a 64 bit**: un mini-PC o un PC con Intel o AMD, un Raspberry
  Pi 4 o 5, oppure un Home Assistant Green o Yellow. Un Raspberry Pi 3 o
  qualsiasi sistema a 32 bit non va bene.
- Che Home Assistant sia **nella stessa rete delle tue stampanti**. Se gira in una
  macchina virtuale, la sua rete deve essere in modalità **bridge**, non NAT.
- Essere **proprietario** del laboratorio in BolloPrint: l'agente si può collegare
  solo a un laboratorio tuo.

## 1. Aggiungi BolloPrint al tuo Home Assistant

Ci sono due modi per aggiungerlo. Tutti e due portano allo stesso punto.

### Opzione A: con il pulsante (automatica)

Da un computer o da un telefono collegato alla rete del laboratorio, apri BolloPrint e
vai su **Impostazioni → Stampanti → Agente locale → Nuovo agente**. In **Con un
pacchetto o un programma di installazione**, scegli **Home Assistant** e premi **Aggiungi a Home
Assistant**.

![Il riquadro di Home Assistant in BolloPrint, con il pulsante Aggiungi a Home Assistant e i tre passi dell'installazione](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

Il pulsante apre **My Home Assistant**, una pagina di Home Assistant che ti porta
al tuo Home Assistant. Siccome non sa dove si trova il tuo, **la prima volta ti
chiede il suo indirizzo**: lo stesso che scrivi nel browser per entrare in Home
Assistant, qualcosa come `http://homeassistant.local:8123` o
`http://192.168.1.50:8123`. Viene salvato solo in quel browser.

![My Home Assistant che chiede l'indirizzo del tuo Home Assistant, con l'avviso che viene salvato solo nel tuo browser](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

Da quel momento ti mostra **Your instance URL** con quell'indirizzo (la matita lo
cambia) e devi solo premere **Open link**.

![My Home Assistant pronto ad aprire il link nel tuo Home Assistant, con l'indirizzo salvato sotto](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Il tuo Home Assistant ti chiede se vuoi aggiungere l'archivio digitale delle app
di BolloPrint (`github.com/bolloprint/agent-home-assistant`). Premi **Aggiungi**.

![Home Assistant che chiede di aggiungere l'archivio digitale delle app di BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Opzione B: a mano

Se il pulsante non ti porta al tuo Home Assistant (un altro browser, un altro indirizzo),
aggiungi tu l'archivio digitale:

1. In Home Assistant, vai su **Impostazioni → Applicazioni → Raccolta delle
   app**.
2. Apri il menu **⋮** in alto a destra ed entra in **Archivi digitali**.

![Il menu ⋮ della Raccolta delle app con Archivi digitali](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Premi **Aggiungi**, incolla `https://github.com/bolloprint/agent-home-assistant`
   e premi **Aggiungi**.

![La finestra per aggiungere un archivio digitale con l'indirizzo di quello di BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

A quel punto BolloPrint ha una sezione tutta sua nella raccolta.

## 2. Installa e avvia l'app

**BolloPrint Agent** compare ora nella raccolta delle app, nella sua sezione di
BolloPrint: è quella con il cane di BolloPrint. Aprila e premi
**Installa**. Home Assistant prepara l'app da solo; ci vogliono uno o due minuti.

![L'app BolloPrint Agent in Home Assistant, pronta da installare](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Poi premi **Avvia** e lascia attivo **Esegui dall'avvio**, così l'agente torna
da solo ogni volta che Home Assistant si riavvia.

![L'app in funzione, con Esegui dall'avvio attivo e il pulsante Apri interfaccia utente Web](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Collegalo al tuo laboratorio

Premi **Apri interfaccia utente Web** nella pagina dell'app.
Si apre la pagina dell'agente in una nuova scheda: dice che non appartiene
ancora a nessun laboratorio e mostra un codice breve.

![La pagina dell'agente, con il suo codice e il pulsante Collega a BolloPrint](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Premi **Collega a BolloPrint**. Ti porta su BolloPrint (accedi con il tuo account se
te lo chiede):

1. Scegli il laboratorio.
2. Controlla che il codice sia **lo stesso** che mostra la pagina dell'agente.
3. Rivedi il nome che ti propone per l'agente, cambialo se vuoi e
   conferma.

![La conferma del collegamento in BolloPrint: il laboratorio, il codice e il nome dell'agente](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Torni alla pagina dell'agente, che ora dice che è collegato al tuo laboratorio.
In BolloPrint, in **Impostazioni → Stampanti → Agente locale**, l'agente risulta
**Online** in meno di un minuto, con il logo di Home Assistant, e inizia a
cercare le tue stampanti.

![L'agente di Home Assistant nell'elenco degli agenti locali di BolloPrint: Online, con il logo di Home Assistant e la sua versione](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Fallo dalla rete del laboratorio
La pagina dell'agente si apre solo all'interno della tua rete locale. Se entri in Home
Assistant da fuori (con l'accesso remoto o una VPN), **Apri interfaccia utente Web** non
si caricherà. Collegalo da un computer o da un telefono connesso alla rete del laboratorio.
:::

In BolloPrint non bisogna creare niente: è la conferma del collegamento ad
aggiungere l'agente all'elenco.

## Se la porta 8257 è già occupata

La pagina dell'agente usa la porta **8257** del dispositivo Home Assistant. Se qualcos'altro
la sta già usando, l'app si ferma appena avviata e la sua scheda
**Registro** dice `address already in use`. Apri la scheda **Configurazione**
dell'app, metti un altro numero in **Rete** (per esempio, 8364), premi **Salva** e accetta
quando Home Assistant ti chiede se riavviare l'app. **Apri interfaccia utente Web** ora ti porta
alla nuova porta, e l'agente resta collegato.

## Tenerlo aggiornato

Qui si aggiornano due cose, e non dovrai quasi mai fare nulla:

- **L'agente**, la parte che parla con le tue stampanti, si aggiorna da solo ogni volta che
  BolloPrint pubblica una nuova versione.
- **L'app**, la parte che avvia l'agente dentro Home Assistant, si
  aggiorna quando Home Assistant ti segnala che c'è una nuova versione di
  **BolloPrint Agent**: premi **Aggiorna** nella sua pagina, oppure attiva
  **Aggiornamento automatico** e non pensarci più.

Aggiornare non scollega mai l'agente. La sua identità è salvata nei dati
dell'app, che rientrano anche nei backup di Home Assistant.

## Cambiarlo di dispositivo o toglierlo

Se reinstalli l'app o la metti su **un altro Home Assistant**, collegala di nuovo:
sarà un **agente nuovo**. Aggiungi le tue stampanti con lui e passeranno con il loro numero e
tutto il loro storico. Poi elimina l'agente vecchio, che sarà rimasto senza
stampanti.

Per toglierlo del tutto, elimina prima l'agente in BolloPrint (**⋮** →
**Elimina** nella sua riga). In pochi secondi la sua pagina torna a offrire **Collega
a BolloPrint**. Poi disinstalla l'app in Home Assistant e, se non ti serve più,
togli l'archivio digitale in **Archivi digitali**.

Se disinstalli l'app senza eliminare prima l'agente, in BolloPrint resta come
**Offline**: eliminalo dal suo menu **⋮**.

## Qualcosa non va?

La prima cosa da guardare è la scheda **Registro** dell'app in Home Assistant: racconta cosa
fa l'agente e, se si ferma, perché. Gli intoppi più comuni:

- **L'app non compare nella raccolta**: nella raccolta delle app, **⋮** →
  **Controlla gli aggiornamenti**, e ricarica la pagina.
- **Non ti lascia installarla**: il dispositivo è a 32 bit. L'app ha bisogno di 64 bit.
- **Non trova nessuna stampante**: Home Assistant e le stampanti non sono nella
  stessa rete, oppure la macchina virtuale usa NAT. Aggiungile per IP e funzionano
  lo stesso.
- **Al momento di collegarlo non compare il tuo laboratorio**: solo il proprietario del laboratorio può
  collegare un agente.

Per aggiungere le tue stampanti marca per marca, segui il
[tutorial sulla rete locale](/blog/connect-printers-local-network-agent). Tutto il resto, passo dopo passo, è nella guida
[**Agente su Home Assistant**](/help/agente-en-home-assistant).

Goditi le tue stampanti sempre sott'occhio, con Home Assistant a fare da ponte.

![Bollo, la mascotte di BolloPrint, accanto al logo di Home Assistant](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
