---
slug: install-bolloprint-agent-docker
title: "Docker: collega tutte le tue stampanti 3D"
description: "Su un NAS, un mini-PC o un Raspberry Pi con Docker: incolla il docker-compose di BolloPrint e collega Bambu Lab, Prusa o Klipper tramite la rete locale."
date: 2026-12-29
updated: 2026-12-29
tags: [tutorial]
---

L'**agente locale** è il piccolo programma che parla con le tue stampanti tramite
la tua rete e comunica a BolloPrint quello che vede. Se nel laboratorio c'è già un
computer che usa **Docker**, quel computer è tutto ciò che serve all'agente.

- **Qualsiasi computer con Docker**: un NAS, un mini-PC, il PC del laboratorio, un
  Raspberry Pi o un server che hai già. Anche con **Portainer**.
- **Un solo file, già compilato**: BolloPrint ti dà il manifesto con le chiavi
  del tuo agente già dentro. Non c'è niente da modificare.
- **Non tocchi il router**: niente porte aperte, niente IP fisso, niente regole
  del firewall.
- **Si aggiorna da solo**: quando esce una nuova versione, la installa lui.

:::info 💡 Il tuo computer è un Synology, un QNAP, un TrueNAS, un PC con Windows o Home Assistant?
Allora guarda prima il suo pacchetto: si installa come qualsiasi altra applicazione
e si collega con un clic, senza manifesto. Li trovi tutti nel
[tutorial sulla rete locale](/blog/connect-printers-local-network-agent). Docker è per tutto il resto.
:::

## Cosa ti serve

- Un computer del laboratorio **sempre acceso**.
- **Docker** con **Docker Compose**, oppure **Portainer**.
- L'ideale è che il computer sia **nella stessa rete delle stampanti**, così
  l'agente le trova da solo.

L'agente è leggero: non ha bisogno di un computer potente, il manifesto gli mette
un limite di 512 MB di memoria e l'immagine funziona allo stesso modo su Intel/AMD e su ARM.

:::info 💡 Docker Desktop su Windows o Mac
Lì Docker gira dentro una macchina virtuale che non vede la tua rete, quindi le
stampanti non vengono rilevate da sole. L'agente funziona esattamente uguale;
devi solo aggiungere ogni stampante tramite il suo IP. Su Windows, il
[programma di installazione per Windows](/blog/install-bolloprint-agent-windows) non ha questa limitazione.
:::

## 1. Crea l'agente in BolloPrint

In BolloPrint, vai su **Impostazioni → Stampanti**, apri la scheda **Agente
locale** e premi **Nuovo agente**. Ti chiede **Dove lo installerai?**: scegli
**Docker**, sotto **Con un container**.

![La finestra Nuovo agente locale: i pacchetti per Synology, QNAP, Windows, Home Assistant e TrueNAS, e Docker e Kubernetes sotto Con un container](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Dagli un nome che tra sei mesi ti dica ancora qualcosa: **dove si trova, non
cos'è**. «Piano terra» o «Capannone 2» vanno bene; «Agente 1», no. Poi premi
**Crea agente**.

![Passo 2 di 3: il nome dell'agente, Piano terra, e il pulsante Crea agente](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Copia il manifesto

Ora BolloPrint ti mostra il **manifesto**: un breve `docker-compose.yml` con il
codice del tuo agente, la sua identità e la versione giusta **già scritti dentro**.
Lascia selezionata la scheda **Docker Compose**, premi **Copia** e conservalo in un
posto sicuro. Poi premi **Salva**.

![Il manifesto Docker Compose del nuovo agente, con le sue due chiavi (qui sfocate) e il pulsante Copia](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Copialo adesso: le chiavi si mostrano una volta sola
Non le conserviamo, quindi non possiamo mostrartele di nuovo. Se perdi il
manifesto, niente paura: apri l'agente con **Modifica** (nel suo menu **⋮**), vai
in **Installazione** e premi **Rigenera le chiavi**. Se non si è mai collegato, non
si scollega nulla.
:::

Ci sono due righe che conviene capire, anche se non le toccherai:

- `BP_AGENT_CODE` e `BP_AGENT_INSTANCE_ID` sono **le chiavi dell'agente**: in quale
  laboratorio lavora e chi è. Trattale come una password.
- `network_mode: host` è ciò che permette all'agente di **vedere la tua rete** per
  trovare le stampanti. Non apre nessuna porta.

## 3. Avvialo sul tuo computer

Incolla il manifesto **così com'è**. Scegli il modo in cui usi Docker:

**Docker Compose.** Crea una cartella, per esempio `bolloprint-agent`, salva
dentro il manifesto come `docker-compose.yml` e, da quella cartella, esegui:

```
docker compose up -d
```

**Portainer.** Vai su **Stacks → Add stack**, chiamalo `bolloprint-agent`,
incolla il manifesto nel **Web editor** e premi **Deploy the stack**.

Quello che incolli è il manifesto intero, che somiglia a questo. Il tuo contiene
le tue due chiavi dove qui c'è `<…>`: copia sempre quello di BolloPrint, non questo.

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
      BP_AGENT_CODE: <il codice del tuo agente>
      BP_AGENT_INSTANCE_ID: <l'identità del tuo agente>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**Il gestore di container del tuo NAS.** Se il tuo NAS ne ha uno suo (il **Container
Manager** di Synology, per esempio), crea un nuovo **progetto** e incolla il
manifesto come suo `docker-compose.yml`. È Docker Compose con l'interfaccia.

## 4. Verifica che sia online

Tornando in BolloPrint, la riga dell'agente dice **Non installato** finché non si
collega per la prima volta. Non è un errore: semplicemente non l'hai ancora avviato.
Il suo pulsante **Installa** ti dà la versione breve di questi passi, se ti serve.

![Il nuovo agente Docker, Non installato, con il suo pulsante Installa, sopra un altro agente Online](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

In meno di un minuto dall'avvio del container passa a **Online**, con il nome del
computer su cui gira e la sua versione. Non ti chiederà di autorizzare nulla:
quell'installazione è già autorizzata.

![L'agente Docker Online, con il logo di Docker, il nome del computer e la sua versione](/blog/media/2026-11-03-docker-agent/06-online.png)

Se non risulta online, guarda cosa dice l'agente su quel computer:

```
docker logs bolloprint_agent --tail 50
```

Quasi sempre è una di queste tre cose: il manifesto è stato incollato **a metà**,
il computer **non ha internet** oppure un **firewall** blocca l'uscita.

Da qui in poi, le tue stampanti compaiono da sole in **Stampanti in rete locale**,
pronte per **Aggiungi**. Il resto del percorso, marca per marca, lo trovi in
[collega le tue stampanti tramite la tua rete](/blog/connect-printers-local-network-agent).

## Tenerlo aggiornato

Dalla versione **2026.1.1** l'agente **si aggiorna da solo**: scarica la versione
nuova, verifica che sia davvero nostra e si riavvia con essa. Non lo fa mai
mentre una delle sue stampanti sta stampando. Non devi toccare il tuo file.

Solo se BolloPrint ti chiede di aggiornarlo a mano (un agente installato tempo fa,
prima dell'aggiornamento automatico) devi fare qualcosa, ed è poco: cambiare
**solo la versione** alla fine della riga `image:` e reinstallarlo.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

La versione giusta è quella della riga `image:` nella scheda **Installazione**
dell'agente (**⋮ → Modifica**). Poi, dalla cartella del tuo `docker-compose.yml`:

```
docker compose pull
docker compose up -d
```

In Portainer, apri lo stack, cambia la versione, attiva **Re-pull image and
redeploy** e premi **Update the stack**.

![La scheda Installazione dell'agente: il manifesto con CHANGE_ME al posto delle chiavi, e Rigenera le chiavi in basso](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Non incollare il manifesto della scheda Installazione sopra il tuo file
Per un agente già esistente, BolloPrint mostra **CHANGE_ME** al posto delle chiavi,
perché non le conserva. Se lo incolli sopra il tuo file, l'agente perde le sue
chiavi. Cambia solo la versione.
:::

## Spostarlo su un altro computer

L'identità dell'agente sta **dentro il manifesto**, quindi lo stesso file
avviato su un'altra macchina **è lo stesso agente**, con tutte le sue stampanti e
senza nessuna autorizzazione da dare.

1. Fermalo sul computer vecchio: `docker compose down` nella sua cartella, oppure
   elimina lo stack in Portainer.
2. Copia il `docker-compose.yml` su quello nuovo e avvialo lì con
   `docker compose up -d`.

Ferma il vecchio **prima**: due computer con le stesse chiavi nello stesso momento
si rubano la connessione a vicenda, di continuo.

## Quando rigenerare le chiavi

**Rigenera le chiavi** (nella scheda **Installazione** dell'agente) crea un codice e
un'identità nuovi e ti mostra un nuovo manifesto. Usalo solo se **hai perso il
manifesto** o pensi che **qualcun altro abbia le tue chiavi**. Scollega all'istante
l'agente in funzione, finché non installi il nuovo manifesto al posto di quello
vecchio.

Per aggiornare l'agente non ti serve mai.

## Domande frequenti

### Mi serve un agente per ogni stampante?

No. **Un agente gestisce tutto il parco macchine.** Tienine più di uno solo se hai reti
separate o sedi diverse, uno per ogni sede.

### Posso usare lo stesso manifesto su due computer?

No. Per due computer, crea due agenti in BolloPrint, ciascuno con il suo manifesto.

### Cosa succede se spengo il computer?

Niente. Quando torna, l'agente si ricollega da solo. E se ti cade internet,
l'agente continua a leggere le stampanti e invia tutto quando torna la linea.

### Come lo tolgo?

Eliminalo in BolloPrint (**⋮ → Elimina** nella sua riga) e poi ferma ed elimina il
container sul tuo computer (`docker compose down`). Le sue stampanti conservano il
loro numero e il loro storico se le aggiungi di nuovo più avanti.

:::info 💡 Ti serve aiuto?
Apri una richiesta all'[assistenza](/help/soporte), da **Aiuto** in BolloPrint. Le
ultime righe di
`docker logs bolloprint_agent` sono la prima cosa che ti chiederemo.
:::

## Documentazione correlata

- [Agente su Docker](/help/agente-en-docker): tutti i passi e tutti i dettagli
- [L'agente locale](/help/el-agente-local): quale installazione ti conviene
- [Stampanti in rete locale](/help/impresoras-por-red-local): aggiungere le tue stampanti
- [Stampanti compatibili](/help/impresoras-compatibles): cerca il tuo modello
