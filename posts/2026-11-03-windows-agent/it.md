---
slug: install-bolloprint-agent-windows
title: "Windows: collega tutte le tue stampanti 3D"
description: "Un PC del laboratorio sempre acceso? Installa l'agente, collegalo e connetti le tue Bambu Lab, Prusa o Klipper tramite la tua rete locale, senza cloud."
date: 2026-12-20
updated: 2026-12-20
tags: [tutorial]
---

Quasi tutti i laboratori ne hanno uno: il PC nell'angolo che fa girare lo
slicer, stampa le etichette di spedizione e che, in realtà, non si spegne mai.
Quel PC è tutto ciò che serve all'**agente locale**.

L'agente è il piccolo programma che parla con le tue stampanti tramite la tua
rete e comunica a BolloPrint quello che vede. Su Windows si installa come
qualsiasi altro programma, resta in funzione in background senza disturbare e si
collega al tuo laboratorio con un pulsante.

- **Niente codici né chiavi da copiare**: lo colleghi dalla sua pagina e confermi in BolloPrint.
- **Niente Docker**: è un normale programma di installazione di Windows.
- **Non tocchi il router**: niente porte aperte, niente IP fisso.
- **Si aggiorna da solo**: quando esce una nuova versione, la installa lui.

## Cosa ti serve

- Un **PC con Windows 10 o 11 a 64 bit**, con processore Intel o AMD.
- Che quel PC sia **sempre acceso** e **nella stessa rete delle tue stampanti**.
  Se va in sospensione, BolloPrint smette di vedere le tue stampanti finché non torna.
- Poter **installare programmi** su quel PC: Windows ti chiederà il permesso di
  amministratore.
- Essere il **proprietario** del laboratorio in BolloPrint: solo il proprietario
  può aggiungere un agente.

Non serve creare nulla prima in BolloPrint. L'agente si aggiunge al tuo
laboratorio quando lo colleghi.

## 1. Scarica il programma di installazione da BolloPrint

In BolloPrint, vai su **Impostazioni → Stampanti**, apri la scheda **Agente
locale** e premi **Nuovo agente**. In **Con un pacchetto o un programma di
installazione**, scegli **Windows** e premi **Scarica per Windows**.

![La scheda di Windows nella finestra Nuovo agente di BolloPrint: il pulsante Scarica per Windows e i tre passi di Come installarlo](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

La scheda ti riassume in tre passi quello che viene dopo. Lì non c'è niente da
creare né da compilare: l'agente compare da solo in quell'elenco appena lo
colleghi.

Scaricalo sempre da lì: è lì che c'è la versione giusta. Se il browser ti avvisa
che il file non viene scaricato di frequente, scegli **Mantieni**.

## 2. Supera l'avviso di Windows

Il nostro programma di installazione non ha ancora una firma digitale, quindi
Windows lo tratta come un programma sconosciuto. Quando lo apri vedrai una
schermata blu: **Windows ha protetto il PC**. È normale:

1. Premi **Ulteriori informazioni**.

![L'avviso di SmartScreen di Windows, con Ulteriori informazioni evidenziato](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Premi **Esegui comunque**.

![Windows SmartScreen dopo Ulteriori informazioni, con il pulsante Esegui comunque](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Poi Windows chiede se vuoi consentire all'app di apportare modifiche al
dispositivo. Premi **Sì**: all'agente serve per installarsi come servizio e per
poter trovare le tue stampanti in rete.

:::warning Non compare «Esegui comunque»?
Allora sul tuo PC è attivo **Controllo intelligente delle app**
(*Smart App Control*). Blocca i programmi senza firma e non permette di fare
eccezioni. Non ti consigliamo di disattivarlo. Meglio mettere l'agente su **un
altro dispositivo sempre acceso della stessa rete** (un NAS, un Raspberry Pi, un
altro PC): li trovi tutti nel
[tutorial sulla rete locale](/blog/connect-printers-local-network-agent).
:::

## 3. Segui la procedura guidata

È breve:

1. Scegli la lingua e lascia la cartella che propone.
2. In **Pagina dell'agente**, lascia la porta su **8257**. Devi cambiarla solo
   se un altro programma del PC la usa già; in quel caso, prova con **8364**.
3. Premi **Installa**.

![Il passo della procedura guidata per la pagina dell'agente, con la porta su 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

Alla fine, lascia spuntata la casella **Apri la pagina dell'agente per
collegarlo** e premi **Fine**.

![L'ultimo passo della procedura guidata, con Apri la pagina dell'agente per collegarlo spuntata](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

A questo punto l'agente funziona già come servizio di Windows: si avvia con il
PC, continua a lavorare anche se nessuno ha effettuato l'accesso e ha una
piccola **icona di BolloPrint** accanto all'orologio.

## 4. Collegalo al tuo laboratorio

La pagina dell'agente si apre nel browser. Dice che l'agente non appartiene
ancora a nessun laboratorio e mostra un **codice** breve. Tienilo d'occhio e
premi **Collega a BolloPrint**.

![La pagina dell'agente, con il suo codice e il pulsante Collega a BolloPrint](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

Si apre BolloPrint. Accedi con l'account del proprietario, se non l'avevi già
aperto. Se sei proprietario di più laboratori, ti chiede **A quale laboratorio
lo aggiungi?**

![Scegliere a quale laboratorio aggiungere l'agente](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Poi vedi la conferma: il nome del tuo PC e un **codice**. Controlla che sia lo
stesso codice della pagina dell'agente, dai all'agente un nome che riconosci
(meglio dove si trova, come «Ufficio», che «Agente 1») e premi **Aggiungi al
laboratorio**.

![Conferma in BolloPrint: il PC, il codice che coincide e il nome dell'agente](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Solo se hai premuto tu il pulsante
Conferma soltanto se hai appena premuto **Collega a BolloPrint** sul tuo PC.
Se qualcuno ti ha mandato un link per «aggiungere un agente», chiudilo.
:::

## 5. Verifica che funzioni

Arrivi in **Impostazioni → Stampanti → Agente locale**, con il tuo nuovo agente
nell'elenco, **Online**, con il logo di Windows. La pagina dell'agente, sul tuo
PC, ora dice **Collegato a** e il nome del tuo laboratorio.

![L'agente di Windows Online in BolloPrint, con il logo di Windows e la sua versione](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

In pochi minuti, le stampanti che trova nella tua rete cominciano a comparire in
**Stampanti in rete locale** (premi **Cerca ora** se ne hai appena accesa una).
Aggiungi quelle che vuoi: il
[tutorial sulla rete locale](/blog/connect-printers-local-network-agent) ti
guida marca per marca.

## L'icona accanto all'orologio

L'icona di BolloPrint è la tua scorciatoia per l'agente. Con un clic apri la
pagina dell'agente; con il tasto destro vedi se l'agente è in funzione, puoi
disinstallarlo o nascondere l'icona. Se non la vedi accanto all'orologio, è
sotto la freccetta **^** delle icone nascoste.

![Il menu dell'icona di BolloPrint nella barra delle applicazioni di Windows](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Nascondere l'icona non ferma niente: l'agente continua a funzionare e l'icona
torna la prossima volta che accedi. Trovi anche **Agente BolloPrint** nel menu
Start.

## Tenerlo aggiornato

Non devi fare nulla. Quando esce una nuova versione, l'agente la scarica,
verifica che sia davvero nostra e si riavvia con essa. Le tue stampanti, il loro
storico e il collegamento con il tuo laboratorio restano come sono.

Se un giorno vuoi aggiornarlo tu, scarica di nuovo il programma di installazione
dallo stesso posto e aprilo **sopra** quello che hai. Ricorda la tua cartella e
la tua porta, quindi basta premere **Avanti** fino alla fine, e resta lo stesso
agente nello stesso laboratorio. Non serve disinstallarlo prima né ricollegarlo.

## Spostarlo o toglierlo

Reinstallarlo sullo **stesso PC** non cambia nulla: l'agente ricorda chi è e
torna collegato.

Portarlo su **un altro PC** significa mettere un agente nuovo: installalo lì,
collegalo e aggiungigli le tue stampanti. Passano a lui con tutto il loro
storico. Poi elimina l'agente vecchio in BolloPrint (**⋮** → **Elimina** nella
sua riga) e disinstallalo dal PC vecchio.

Per toglierlo dal tuo laboratorio, eliminalo in BolloPrint (**⋮** → **Elimina**
nella sua riga). L'agente se ne accorge in pochi secondi e la sua pagina torna a
proporre **Collega a BolloPrint**; se lo colleghi di nuovo, entra come un agente
nuovo.

Per disinstallarlo, tasto destro sull'icona di BolloPrint → **Disinstalla…**,
oppure vai in **Impostazioni di Windows → App → App installate**, cerca
**BolloPrint Agent** e disinstallalo da lì. Vengono rimossi il programma, il
servizio, l'icona e il suo permesso nel firewall. Se non lo userai più,
eliminalo anche in BolloPrint.

## Qualcosa non va?

- **La pagina dell'agente non si apre**: guarda l'icona di BolloPrint con il
  tasto destro. Se dice che l'agente non risponde, riavvia il PC. Se così non si
  risolve, può darsi che un altro programma usi la porta: esegui di nuovo il
  programma di installazione e scegli **8364**.
- **«Il link è scaduto o è già stato usato»**: la conferma dura solo un paio di
  minuti. Premi di nuovo **Collega a BolloPrint**.
- **Non compare il tuo laboratorio durante il collegamento**: solo il
  proprietario del laboratorio può collegare un agente.
- **Non trova stampanti**: il PC e le stampanti non sono nella stessa rete (una
  VPN, la rete ospiti o un wifi separato lo impediscono). Aggiungile per IP e
  funzionano uguale.
- **Si disconnette tutte le notti**: il PC va in sospensione. In **Impostazioni
  di Windows → Sistema → Alimentazione**, imposta che non vada mai in
  sospensione quando è collegato alla corrente.

Tutto il resto, passo per passo, è nella guida
[**Agente su Windows**](/help/agente-en-windows).

Goditi le tue stampanti sempre sotto controllo, con il PC del laboratorio a fare da ponte.

![Bollo, la mascotte di BolloPrint, accanto al logo di Windows](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
