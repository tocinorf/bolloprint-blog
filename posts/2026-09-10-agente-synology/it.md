---
slug: install-bolloprint-agent-synology
title: "Synology: collega tutte le tue stampanti 3D"
description: "Un pacchetto DSM: lo installi dal Centro pacchetti e lo colleghi con un clic. Le tue Bambu Lab, Prusa o Klipper tramite la rete locale, senza cloud."
date: 2026-12-27
updated: 2026-12-27
tags: [tutorial]
---

Se hai un Synology in laboratorio, hai già dove mettere l'agente di
BolloPrint. È acceso giorno e notte, sta nella stessa rete delle stampanti
e fa già girare il resto dei tuoi piccoli servizi.

L'agente arriva come **pacchetto DSM**: si installa come qualsiasi altra
applicazione di Synology e compare nel menu principale di DSM. Niente Docker,
niente Container Manager, niente testi da incollare e niente codici da copiare.
Calcola dieci minuti.

:::info
Qui si parla solo di **installare l'agente su un Synology**. Cos'è l'agente,
quali marche supporta e come registri ogni stampante lo trovi nel
[tutorial sulla rete locale](/blog/connect-printers-local-network-agent). Quando
hai finito qui, continua da lì.
:::

## Perché sul NAS e non sul tuo portatile

Perché l'agente serve solo se è sveglio. Se lo metti sul computer che
spegni quando te ne vai, quelle ore non le vedi: né cosa ha stampato, né quanto
ci ha messo, né se la stampa si è fermata alle tre di notte. Il NAS è comunque già acceso.

Il resto viene in regalo: sta nella rete delle stampanti, ed è questo che gli
permette di trovarle da solo, ed è leggero: il NAS continua a fare tutto il resto
come sempre.

:::info 💡 No, non dovrai toccare il router
L'agente **chiama verso l'esterno**, verso BolloPrint, come quando apri una pagina
web. Non riceve mai connessioni da internet: niente porte aperte, niente IP
fisso, niente regole del firewall. Funziona allo stesso modo dietro un router di
casa o una fibra con CGNAT.
:::

## Cosa ti serve prima di cominciare

Meglio controllarlo adesso che a metà:

- **DSM 7 o successivo.** Lo vedi in **Pannello di controllo → Centro
  informazioni**. Con DSM 6 non funziona.
- **Il processore del tuo NAS.** Nello stesso **Centro informazioni**. Intel o
  AMD sono a 64 bit; se è ARM, la scheda del tuo modello sul sito di Synology
  dice se è a 64 o a 32 bit. Ti serve per scegliere il download.
- **Un utente amministratore di DSM.** Solo gli amministratori possono installare
  pacchetti e aprire la pagina dell'agente.
- **Essere proprietario del laboratorio in BolloPrint.** Quando colleghi l'agente
  compaiono solo i laboratori di cui sei proprietario.
- **Il NAS e le stampanti nella stessa rete.** In reti separate (VLAN) l'agente
  funziona lo stesso, ma dovrai aggiungere ogni stampante per IP.

## 1. Scarica il pacchetto

In BolloPrint, vai in **Impostazioni → Stampanti → Agente locale → Nuovo agente**
e scegli **Synology**.

C'è un pulsante di download per ogni tipo di processore: **Intel o AMD (64 bit)**,
**ARM (64 bit)** e **ARM (32 bit)**. Premi il tuo. Si scarica un file che
finisce in `.spk`: è un pacchetto DSM. Se non sai quale, il link proprio
sotto i pulsanti ti porta al sito di Synology per controllarlo sul tuo modello.

![Nuovo agente → Synology in BolloPrint: tre pulsanti di download, uno per tipo di processore, e sotto i tre passi dell'installazione](/blog/media/2026-09-10-agente-synology/01-new-agent-synology.png)

Nota cosa **non** c'è in quella schermata: né codice, né chiave, niente da
creare. L'agente nasce quando lo colleghi, al passo 3.

## 2. Installalo dal Centro pacchetti

Apri DSM nel browser ed entra nel **Centro pacchetti**. In alto a
destra, premi **Installazione manuale**, poi **Sfoglia**, scegli il `.spk` che
hai appena scaricato e premi **Avanti**.

![Installazione manuale nel Centro pacchetti di DSM: il pacchetto dell'agente scelto e il pulsante Avanti](/blog/media/2026-09-10-agente-synology/02-manual-install.png "60%")

DSM ti avvisa che il pacchetto non è pubblicato da Synology. Accetta per andare avanti.

La procedura guidata ti mostra una sola impostazione: la **porta della pagina
dell'agente**, con **8257** già inserita. Lasciala così, a meno che DSM non ti
dica che è occupata; in quel caso, metti **8364**. Premi **Avanti** e, nel
riepilogo, **Fatto**.

![La procedura guidata di installazione del pacchetto: la porta della pagina dell'agente, 8257, e cosa fare dopo](/blog/media/2026-09-10-agente-synology/03-install-wizard.png "60%")

In un minuto il pacchetto risulta **In esecuzione** e **BolloPrint Agent** compare
nel menu principale di DSM.

:::info 💡 «Questo pacchetto non è compatibile con il tuo modello»
Hai scaricato il pacchetto di un altro processore. Torna in BolloPrint e scarica
l'altro.
:::

## 3. Collegalo al tuo laboratorio

Questo è il passo che sostituisce il vecchio «copia questo codice e incollalo là».

Apri il **menu principale** di DSM (l'icona in alto a sinistra) e premi
**BolloPrint Agent**. In una nuova scheda si apre la pagina dell'agente stesso:
dice che non appartiene ancora a nessun laboratorio e mostra un **codice** breve.

![Il menu principale di DSM con l'icona di BolloPrint Agent evidenziata](/blog/media/2026-09-10-agente-synology/04a-dsm-main-menu.webp "75%")

![La pagina dell'agente, non ancora collegato, con il suo codice e il pulsante Collega a BolloPrint](/blog/media/2026-09-10-agente-synology/04-agent-page.png "60%")

Premi **Collega a BolloPrint**. Si apre BolloPrint (accedi, se serve) e ti
chiede a quale laboratorio va. Poi ti mostra il **dispositivo** —il nome del tuo
NAS e «Synology»— e il **codice**. Verifica che sia **lo stesso** che mostrava
la pagina dell'agente e premi **Aggiungi al laboratorio**.

![BolloPrint chiede di confermare l'agente: il dispositivo, AST-SYN01 · Synology, lo stesso codice della pagina dell'agente e Aggiungi al laboratorio](/blog/media/2026-09-10-agente-synology/05-confirm.png "60%")

Torni alla pagina dell'agente, che ora dice **Collegato a** e il tuo laboratorio.

:::warning 🔐 Conferma solo quello che hai appena premuto tu
Se mai ti arriva un link per «aggiungere un agente» che non hai chiesto,
chiudilo. Un agente si collega solo dalla sua pagina, e su un Synology quella
pagina la apre solo un amministratore del tuo NAS.
:::

## 4. Verifica che funzioni

In BolloPrint, **Impostazioni → Stampanti → Agente locale**: lì c'è l'agente,
con il nome del tuo NAS e il logo di Synology, **Online**. È questo che conta:
vuol dire che tutto il circuito funziona.

![L'agente di Synology Online in Impostazioni → Stampanti → Agente locale, con sotto le stampanti che ha trovato nella rete locale](/blog/media/2026-09-10-agente-synology/06-agent-online.png "75%")

In un minuto o giù di lì comincia a trovare stampanti nella tua rete. Compaiono in
**Stampanti in rete locale** e le registri da lì; quelle che non compaiono
da sole, con **Aggiungi per IP**. Marca per marca, è tutto nel
[tutorial sulla rete locale](/blog/connect-printers-local-network-agent).

## Aggiornarlo

**Non devi quasi mai fare nulla:** l'agente si aggiorna da solo. Quando esce
una versione nuova, la scarica, verifica che sia nostra e si riavvia con quella.

Solo se BolloPrint ti dice che l'agente ha bisogno di un **aggiornamento manuale**
lo fai tu, e si tratta di **installare il pacchetto nuovo sopra quello che hai**:
scaricalo di nuovo dallo stesso punto di BolloPrint (**Agente locale → Nuovo agente →
Synology**) e, nel **Centro pacchetti → Installazione manuale**, scegli il
file nuovo. DSM vede che è già installato e lo aggiorna, senza chiederti di nuovo
la porta. L'agente resta collegato allo stesso laboratorio, con le stesse
stampanti e tutto il loro storico. Non c'è da collegare niente di nuovo.

Quando il pacchetto sarà nel catalogo del Centro pacchetti di Synology, sarà il
Centro pacchetti stesso ad avvisarti e aggiornare sarà questione di un clic.

:::warning Non disinstallarlo per aggiornarlo
Disinstallare cancella l'identità dell'agente: quello che installi dopo è un agente
**nuovo** da collegare di nuovo. Per aggiornare, installa sempre
sopra.
:::

## Spostarlo o ricominciare da zero

Un agente non si «trasferisce», ma non serve nemmeno: quelle che si spostano sono le
stampanti, e si spostano con tutto il loro storico.

1. Installa il pacchetto sul NAS nuovo e collegalo. Compare come un secondo
   agente.
2. Apri ogni stampante con **Modifica** nel suo menu **⋮** e passala all'agente
   nuovo.
3. Quando quello vecchio resta senza stampanti, **eliminalo** dal menu **⋮**
   della sua riga.

Per togliere l'agente del tutto: in DSM, **Centro pacchetti → BolloPrint Agent
→ Azione → Disinstalla**, e poi **elimina** l'agente dal suo menu **⋮** in
BolloPrint. Anche al contrario va bene: appena lo elimini in BolloPrint,
l'agente se ne accorge, dimentica il collegamento e la sua pagina torna a proporre
**Collega a BolloPrint**. In nessun caso si perde nulla: se più avanti aggiungi di
nuovo una delle sue stampanti, torna con il suo numero e il suo storico.

## Se qualcosa non va

| Quello che vedi | Cosa succede di solito |
|---|---|
| La procedura guidata dice che la porta 8257 è occupata | La usa un'altra applicazione del NAS. Metti 8364 e vai avanti. |
| «Non è compatibile con il tuo modello» | Il pacchetto di un altro processore. Scarica quello giusto. |
| Aprendo BolloPrint Agent ti chiede di accedere a DSM | Aprilo dal menu principale di DSM, con l'accesso di un amministratore. |
| La pagina dice che l'agente non risponde | Il pacchetto è fermo o si sta avviando. Nel Centro pacchetti, **Azione → Esegui**, e aspetta qualche secondo. |
| Durante il collegamento non compare il tuo laboratorio | Compaiono solo i laboratori di cui sei **proprietario**. Chiedi al proprietario di collegarlo. |
| «Questa richiesta di collegamento non è valida», oppure è scaduta | Torna alla pagina dell'agente e premi di nuovo **Collega a BolloPrint**. |
| Dopo aver riavviato il NAS ci mette un po' a tornare | Dagli qualche minuto: si avvia con DSM e riprova da solo finché il NAS non ha internet. |
| Non trova nessuna stampante | Stessa rete? Se no, aggiungile per IP. Se ne hai appena accesa una, premi **Cerca ora**. Se hai attivato il firewall di DSM, consenti le porte di BolloPrint Agent (compare nell'elenco delle applicazioni quando crei una regola). |

## Preferisci Docker?

Se il tuo NAS usa già Container Manager e preferisci avere tutto in container,
l'agente funziona anche come container. I passi sono in
[Agente su Docker](/blog/install-bolloprint-agent-docker). Per la maggior parte dei laboratori il
pacchetto è più semplice: è un'applicazione di DSM come tutte le altre e si
collega con un clic.

Goditi le tue stampanti sempre sotto controllo, con il tuo Synology a fare da ponte.

![Bollo, la mascotte di BolloPrint, accanto al logo di Synology](/blog/media/2026-09-10-agente-synology/10-bollo.webp "60%")

## Per saperne di più

- [Agente su Synology](/help/agente-en-synology) — la guida completa: installare, aggiornare, spostare, disinstallare e cosa fare se qualcosa non va
- [L'agente locale](/help/el-agente-local) — cosa fa, più agenti e diagnostica
- [Stampanti in rete locale](/help/impresoras-por-red-local) — registrare le macchine
- [Stampanti compatibili](/help/impresoras-compatibles) — cerca qui il tuo modello
