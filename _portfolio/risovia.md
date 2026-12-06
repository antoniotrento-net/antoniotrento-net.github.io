---
layout: portfolio
title: "Risovia — Assistenti AI con fonti documentali"
heading: "Risovia — Assistenti AI per manuali e procedure"
date: 2026-12-05
description: "Assistenti AI configurabili per manuali, cataloghi e procedure. Cercano nei documenti, citano le fonti e mantengono il contesto su web e Telegram."
software:
  name: Risovia
  category: BusinessApplication
  operating_system: "Web, Telegram"
  url: https://risovia.github.io/it/
image: "/assets/images/portfolio/risovia/risovia-index-vermiglio.jpg"
image-header: "/assets/images/portfolio/risovia/risovia-cover-vermiglio.jpg"
image-paint: "/assets/images/portfolio/risovia/risovia-cover-vermiglio.jpg"
og_image: "og/risovia-vermiglio.jpg"
tags: [AI, RAG, Python, FastAPI, PostgreSQL, Docker, Telegram]
---

**Risovia è una piattaforma per costruire assistenti AI con documenti, istruzioni e impostazioni proprie.** L’ho sviluppata per rispondere a domande su manuali, cataloghi e procedure. La risposta può citare il passaggio da cui proviene, e la stessa conversazione conserva il contesto per le domande successive.

[Prova la demo su Telegram](https://t.me/meetlytestingbot) · [Esplora il sito di Risovia](https://risovia.github.io/it/)

**In questa scheda** · [Dal prototipo al prodotto](#origini) · [La demo Aurora Caffè](#esempio) · [L’architettura](#architettura) · [Memoria e interfaccia](#dialogo) · [Configurazione e operatività](#configurazione) · [Come provarlo](#prova)

## Dal prototipo al prodotto
{: #origini}

### Il punto di partenza era una prenotazione

Il lavoro è iniziato con [Meetly](/portfolio/meetly/), un assistente che raccoglie i dati per prenotare un appuntamento. Per gestire più messaggi serviva già uno stato. La persona poteva rispondere a una domanda, correggere un dato appena fornito o scegliere una delle opzioni proposte. La conversazione doveva arrivare a una conferma con informazioni precise. Il modulo appuntamenti originale resta un’applicazione separata e conserva il suo flusso.

Risovia nasce quando ho portato quella logica nella consultazione dei documenti. In un catalogo, ogni nuova domanda può cambiare il prodotto da cercare o aggiungere un vincolo. In una procedura interna, una persona può chiedere prima quali passaggi seguire e poi come distribuirli tra due ruoli. Mi servivano una ricerca collegata alla conversazione e un modo per mostrare quali documenti sostenevano la risposta. Il modello linguistico poteva formulare il testo, mentre all’applicazione spettavano il recupero dei contenuti, la verifica dei riferimenti e la gestione dello stato.

### Un profilo per ogni raccolta

Ho organizzato il prodotto in profili. Chi configura un assistente gli assegna un’identità, una raccolta documentale e le regole del dialogo. Per esempio, un profilo per il catalogo può rispondere a domande di confronto fra modelli. Un profilo per l’onboarding può usare le procedure per preparare un programma per un nuovo collega. Il nome, la lingua, il tono e il tipo di risposta fanno parte della configurazione del singolo profilo.

La divisione serve anche a orientare la ricerca. Un articolo che spiega come gestire un reso appartiene alla raccolta di assistenza clienti. Una guida sulla gestione di una cartella condivisa appartiene alla raccolta di supporto software. Una domanda simile può avere risposte diverse a seconda dell’organizzazione. Nella demo i profili condividono la stessa installazione e hanno raccolte distinte. Se il progetto viene usato con documenti riservati, il disegno degli accessi e delle autorizzazioni va definito per quell’installazione.

### Che cosa volevo rendere verificabile

La prima prova consiste nel partire da una domanda scritta con parole comuni e ritrovare una fonte riconoscibile. Una persona può chiedere come lasciare una macchina dopo l’ultimo caffè del turno senza conoscere il titolo del manuale. Chi legge la risposta deve poter risalire al passaggio pertinente e capire quali indicazioni sono applicabili. Una seconda prova consiste nel fare un chiarimento nella stessa chat, come cambiare ordine o formato della risposta. Una terza riguarda chi mantiene l’assistente, che deve poter cambiare il tono o i documenti senza riscrivere il motore.

Questi tre percorsi corrispondono a punti diversi del prodotto. La chat raccoglie le domande e i chiarimenti. La biblioteca permette di esplorare gli articoli disponibili. Il pannello permette di configurare i profili e leggere le conversazioni. Il sito pubblico mostra i casi d’uso e porta alla demo. Ho mantenuto queste funzioni riconoscibili perché la stessa persona può consultare un’assistenza, aprire una fonte e tornare alla conversazione senza dover capire come è organizzata l’infrastruttura.

## La demo Aurora Caffè
{: #esempio}

### Dalla checklist alla fonte

Il profilo **Aurora Caffè** usa un catalogo e manuali dimostrativi sulle macchine da caffè. Una domanda come «Mi prepari una checklist di apertura e chiusura?» può recuperare la guida sulla pulizia a inizio e fine turno. Il testo distingue i controlli esterni, i livelli accessibili e il programma di apertura dalla sequenza prevista dal manuale per la chiusura. Una risposta può organizzare queste indicazioni in due gruppi e indicare il documento usato.

A quel punto posso chiedere «Puoi dividerla tra chi apre e chi chiude e aggiungere un controllo da registrare?». La nuova richiesta eredita la checklist dalla conversazione e specifica come presentarla. La fonte resta quella da cui derivano le attività, mentre l’assegnazione ai ruoli è un modo per organizzare il lavoro. Se serve un dettaglio come il prodotto di pulizia approvato per un modello, la ricerca deve trovare l’indicazione applicabile. Una risposta generica sulla pulizia lascia aperta quella verifica.

Ho scelto questo esempio perché un turno ha un inizio, una fine e responsabilità concrete. Si vede subito la differenza tra leggere una procedura, riorganizzare i passaggi in una risposta e dichiarare che un controllo è stato eseguito. La demo riguarda le prime due attività. I prodotti e le procedure sono fittizi e permettono di provare il percorso senza usare documenti aziendali. [Leggi la domanda, la risposta di esempio e il passaggio della fonte](https://risovia.github.io/it/casi-d-uso/#aurora).

![Guida del profilo dimostrativo Aurora Caffè, con domande raggruppate per argomento](/assets/images/portfolio/risovia/aurora-guide.webp)

*Schermata della guida Risovia con la raccolta dimostrativa di Aurora Caffè.*

### La stessa architettura in altri ambiti

**Emporio Verde** aiuta a preparare una segnalazione per un articolo danneggiato. Nel caso dimostrativo la fonte chiede il riferimento dell’ordine, una descrizione e fotografie quando si possono ottenere in sicurezza. Una seconda domanda può chiedere un messaggio pronto da inviare, lasciando uno spazio per il numero d’ordine. La prima risposta recupera la procedura e la seconda la adatta al formato richiesto. Il riferimento all’ordine deve venire dalla persona o, in un’installazione futura, da un’integrazione autorizzata.

**Nimbus Desk** usa la raccolta di supporto software per spiegare come verificare un’esportazione. Il documento elenca controlli su contenuto, apertura dei file e disponibilità in un ambiente controllato. In un secondo messaggio posso chiedere una scheda da compilare durante la prova, con campi per il periodo coperto e l’esito. Il risultato è una traccia di lavoro che una persona può usare quando effettua la verifica.

**Orizzonte Team** consulta procedure interne. La domanda di partenza può essere un programma per la prima settimana di un nuovo collega. La guida dedica il primo giorno a referente, agenda, strumenti e accessi, e propone attività guidate per i giorni successivi. Un chiarimento sul ruolo o sul tempo disponibile cambia l’organizzazione del programma. È un caso in cui la memoria e l’uso della fonte si vedono bene insieme. [Esplora i quattro esempi](https://risovia.github.io/it/casi-d-uso/).

## L’architettura della ricerca documentale
{: #architettura}

### Indicizzare ciò che serve leggere

Ho suddiviso il lavoro fra API, worker, database e servizio Telegram. FastAPI espone le funzioni dell’applicazione. Il worker prepara i documenti per la ricerca. PostgreSQL conserva i documenti, i frammenti indicizzati e le conversazioni, e l’estensione pgvector rende interrogabili i vettori che rappresentano i frammenti. I servizi vengono avviati con Docker Compose.

Un documento entra nella raccolta di un profilo con il suo titolo e la sua fonte. Durante l’indicizzazione viene diviso in frammenti. Per ciascun frammento viene calcolato un embedding, una rappresentazione numerica utile a confrontarlo con la domanda. Risovia usa un modello multilingue esportato in ONNX che gira sulla CPU locale. La generazione della risposta è un passaggio distinto e usa il provider configurato nell’installazione. Questa divisione mi permette di cambiare il provider di generazione mantenendo la ricerca esistente. Per cambiare modello di embedding serve invece ricostruire l’indice con vettori prodotti dallo stesso modello.

Dividere i documenti in frammenti aiuta a individuare una sezione di un manuale lungo senza inviare il documento intero al modello. La fonte deve rimanere associata al frammento, altrimenti sarebbe difficile spiegare da dove proviene il testo. Anche la lingua e il lessico delle domande contano. Nei manuali possono convivere denominazioni italiane, nomi commerciali e sigle. Una ricerca che riconosce il significato generale deve dare peso anche a un codice o a un nome scritto esattamente.

### Preparare una raccolta su cui fare affidamento

Per mettere in funzione un profilo parto dalle domande che il servizio riceve e individuo i documenti che contengono già una risposta. Per un catalogo possono essere schede prodotto e condizioni dichiarate. Per il supporto sono utili le guide, le procedure di verifica e le informazioni da raccogliere prima di aprire una segnalazione. A questo punto preparo le fonti con titoli riconoscibili e le assegno al profilo. L’amministrazione di Risovia prevede l’inserimento di documenti TXT e Markdown e l’importazione di PDF da cui si può estrarre il testo. Un archivio di scansioni richiede una fase di riconoscimento del testo prima dell’indicizzazione.

È utile conservare nel testo l’ambito del documento. Una procedura per un modello specifico dovrebbe riportare il modello. Un articolo che descrive un servizio dovrebbe dichiarare a quale servizio e condizione si riferisce. Se una domanda di prova fa emergere due documenti simili, posso partire dai titoli e dal loro contenuto per capire perché compaiono entrambi. Aggiungere una fonte pertinente significa anche poterci tornare quando arriva una segnalazione sulla risposta.

Il profilo Aurora permette di vedere questa struttura dalla biblioteca dimostrativa. Gli articoli sono raggruppati per categoria e si possono cercare anche nel contenuto. Aprire una scheda da quella vista aiuta a capire che cosa l’assistente ha materialmente a disposizione prima di giudicare la risposta. Per chi crea un profilo, questo è anche un controllo sulla qualità della raccolta. Un titolo riconoscibile e un testo leggibile aiutano tanto la consultazione manuale quanto la ricerca dalla chat.

### Cercare per significato e per parole

La ricerca combina similarità vettoriale e ricerca testuale. La prima aiuta quando la domanda è una parafrasi. La seconda aiuta con termini specifici, come il nome di un prodotto o la denominazione di una procedura. I risultati delle due ricerche vengono ordinati e combinati. I passaggi selezionati restano legati al profilo attivo, così il dominio della risposta è definito prima di chiamare il modello.

Un dialogo introduce un passaggio ulteriore. «E per il secondo modello?» può essere una richiesta completa per una persona che ha letto il messaggio precedente, ma isolata ha poco valore per la ricerca. Risovia ricostruisce il riferimento insieme al contesto recente e, quando ha informazioni sufficienti, riformula ciò che deve cercare. La domanda originale resta parte della conversazione. Questo consente di distinguere quello che l’utente ha scritto da quello che il sistema deve cercare per rispondergli.

### Controllare i riferimenti e gestire gli errori

Il modello riceve i passaggi recuperati ed elabora la risposta. Il backend verifica che i riferimenti proposti appartengano all’insieme delle fonti recuperate per la richiesta. Questo controllo dà un vincolo verificabile alla forma della risposta. La lettura della fonte resta il modo per capire se il passaggio giustifica ogni dettaglio e se è pertinente al caso specifico.

Ho previsto anche un risultato documentale per i casi in cui il provider è assente, la generazione fallisce oppure le citazioni proposte risultano invalide. Quando la ricerca ha trovato un estratto utile, l’interfaccia può restituire quel passaggio come risultato di ricerca. Se i documenti a disposizione sono insufficienti, il comportamento dipende dalla modalità configurata. Un profilo che risponde soltanto con conoscenze documentate può usare un messaggio di ripiego per lasciare esplicita la mancanza di fonti. Per una domanda su un prezzo o una condizione contrattuale, questo comportamento evita di far passare una formulazione plausibile per una regola aziendale.

| Componente | Responsabilità |
| --- | --- |
| Python e FastAPI | Profili, chat, biblioteca e amministrazione |
| PostgreSQL e pgvector | Documenti, vettori, cronologia e memoria |
| Worker e modello multilingue ONNX | Suddivisione dei documenti e calcolo locale degli embedding |
| Provider linguistico configurabile | Generazione della risposta con i passaggi recuperati |
| Docker Compose | Avvio di API, database, worker e servizio Telegram |

## Memoria e interfaccia
{: #dialogo}

### Conservare il contesto della stessa chat

Risovia usa la cronologia recente insieme a una memoria strutturata. La memoria raccoglie obiettivo, fatti dichiarati, opzioni discusse, scelte e prossimo passo. Questo serve quando una richiesta distribuisce dettagli su più messaggi. Se una persona sta confrontando due prodotti e più avanti indica quanto spazio ha, il nuovo dato deve aggiornare il confronto. La memoria permette anche di riprendere la stessa chat in un secondo momento.

Nell’interfaccia web lo storico appartiene all’identità del browser. Su Telegram i messaggi appartengono alla conversazione con il bot. Le due cronologie restano separate. La distinzione è importante anche quando il profilo e le impostazioni sono gli stessi. Il comando `/memoria` permette di leggere il contesto conservato su Telegram, `/storico` apre lo storico e `/reset` fa partire una nuova conversazione. Sul web l’app espone una sezione per il contesto della chat e un comando per iniziarne una nuova. L’avvio di una nuova chat lascia disponibile lo storico precedente.

### La scelta del pulsante deve corrispondere al testo

Durante una prova, un pulsante con un’etichetta relativa allo spazio richiesto inviava un dato numerico che la persona non aveva fornito. Quel valore poteva entrare nel contesto e influenzare il consiglio successivo. Ho corretto il flusso facendo corrispondere il testo registrato all’etichetta visibile. L’app conserva la scelta come tale e può poi chiedere esplicitamente le misure utili.

Questo episodio ha chiarito anche il rapporto con i documenti. Se il catalogo dice che una macchina è larga 60 centimetri, quella misura descrive il prodotto. La misura del bancone deve essere dichiarata dalla persona. Una domanda che prova a capire se la macchina entra deve confrontare informazioni di provenienza diversa e lasciare espliciti i dati mancanti. Una memoria comoda da usare deve anche essere leggibile e correggibile nel corso del dialogo.

### Immagini e allegati nel flusso della risposta

La chat può accettare, quando il profilo lo consente, foto JPEG, PNG o WebP. Un’immagine può aiutare a leggere un’etichetta e a cercare la procedura di riferimento se il provider supporta la visione. Gli allegati appartengono alla conversazione. Il catalogo di immagini che l’assistente può mostrare nelle risposte è una raccolta separata e gestita dal pannello. Un modello può suggerire un’immagine del catalogo, e il backend verifica che il riferimento corrisponda a un contenuto disponibile per quel profilo.

Nella demo Aurora sono presenti schede illustrative delle macchine. Si possono usare insieme a un confronto dei modelli, per accompagnare la spiegazione con un riferimento visivo. Un allegato inviato da una persona e un’immagine approvata per la risposta hanno quindi provenienza, accesso e scopo distinti. Questa scelta riguarda anche lo storico. Se chi amministra riapre una chat con gli accessi previsti, deve poter capire quali contenuti erano in ingresso e quali erano stati mostrati dall’assistente.

## Configurazione e operatività
{: #configurazione}

### Provare una modifica prima di pubblicarla

Nel pannello ogni profilo ha impostazioni proprie per tono, lingua, livello di dettaglio, formato, visibilità dei riferimenti, memoria e strumenti come immagini e richieste di assistenza. Un assistente dedicato al supporto può privilegiare passaggi brevi. Un assistente dedicato alla formazione può proporre una spiegazione più ampia. Le modalità di conoscenza permettono di scegliere quanto spazio dare a spiegazioni generali pertinenti e quando attenersi alle sole fonti documentate.

L’anteprima esegue il motore con la bozza delle impostazioni e i documenti del profilo. Chi amministra può ripetere una domanda nota e leggere il risultato prima di salvare le nuove impostazioni operative. La conversazione di anteprima viene registrata con il suo canale e compare separatamente dalle chat clienti. In questo modo è possibile provare una modifica al tono, alla lingua o alle fonti mantenendo chiara la provenienza delle prove.

La biblioteca pubblica ha una propria impostazione. Mostrare una citazione in chat e aprire l’accesso agli interi documenti sono due scelte distinte. Anche il collegamento al sito di un profilo ha un perimetro preciso. Gli approfondimenti partono da pagine già importate e indicizzate, con un URL di fonte riconoscibile. Inserire un dominio configura il riferimento da usare per questi collegamenti. L’acquisizione delle pagine resta un passaggio separato.

### Gestire correzioni e revisioni dei documenti

La documentazione cambia mentre la gente continua a fare domande. Una guida può essere corretta, un prezzo può essere aggiornato e un articolo può essere ritirato. Ho separato il lavoro di indicizzazione dal dialogo in modo che la preparazione di una nuova revisione avvenga in background. Per un documento già consultabile, la revisione indicizzata precedente resta quella servita fino a quando il nuovo contenuto è pronto. Il tempo fra salvataggio e disponibilità del testo fa parte dello stato di elaborazione.

Dal punto di vista di chi mantiene l’assistente, una verifica utile è ripetere la stessa domanda dopo l’aggiornamento. Apro la risposta e controllo quale passaggio viene citato. Se la risposta contiene un dettaglio vecchio, verifico prima se il worker ha terminato e poi se esistono altre fonti che lo riportano. Questo percorso mi permette di decidere se intervenire sui documenti, sull’indicizzazione o sulle istruzioni del profilo. Le domande ripetibili sono utili anche quando si cambia il tono, perché permettono di rivedere la forma della risposta a parità di contenuti.

### Rendere consultabile il lavoro di assistenza

La vista amministrativa organizza le conversazioni per assistente, utente e chat. Chi gestisce più profili può concentrarsi sul settore interessato e cercare la conversazione senza mescolare i risultati con le anteprime. Il lettore mostra i messaggi più recenti e carica quelli precedenti quando servono. Una chat lunga si può quindi consultare a ritroso mantenendo accessibili il contesto, le immagini e le scelte effettuate.

Il pannello può registrare una richiesta di assistenza con le informazioni raccolte nel dialogo. Una persona può poi verificare il caso e decidere il passo successivo. Registrare il ticket e risolvere la richiesta sono fasi del flusso. Il sistema documentale può aiutare a preparare una segnalazione per un prodotto danneggiato, mentre servono integrazioni operative per eseguire il rimborso, vedere i dati dell’ordine o notificare un operatore tramite strumenti esterni.

### Come è separata la demo dall’applicazione

Lo stesso profilo si può usare dall’interfaccia web e su Telegram. Il servizio Telegram usa una coda persistente per i messaggi ricevuti, con deduplicazione e tentativi di consegna. L’ordine per chat conta quando una persona invia più messaggi di seguito. Preparare una risposta e consegnarla al canale sono due operazioni. Se l’invio deve essere ritentato, il servizio può usare la risposta già calcolata.

La demo Telegram funziona in polling sulla macchina che esegue l’applicazione. Il bot raggiunge Telegram tramite connessioni in uscita. Il sito della demo ha un compito diverso. È una vetrina bilingue Jekyll con il racconto del prodotto, la guida e le domande da provare, pubblicata su GitHub Pages. L’applicazione e il suo codice stanno in un repository privato. Questa separazione consente di aggiornare la spiegazione pubblica del progetto e avviare la prova dal telefono, mantenendo distinti il sito statico e il servizio che elabora i messaggi.

### Che cosa ho verificato nello sviluppo

Le verifiche del progetto coprono il comportamento dell’applicazione e diversi punti della conversazione. Per la ricerca, i casi da controllare comprendono domande in ambito, domande fuori ambito e assenza di fonti coerenti. Per la memoria, ho considerato riprese della stessa chat, cambi di argomento, riferimenti a una scelta precedente e isolamento fra conversazioni. Gli scenari con pulsanti verificano che ciò che arriva al motore corrisponda a ciò che la persona può leggere. Sono controlli mirati al tipo di errore che può anche passare inosservato in una singola risposta ben formulata.

Per l’infrastruttura, le prove automatiche usano un database temporaneo dedicato. Questo permette di preparare documenti, simulare problemi durante l’indicizzazione e controllare la persistenza senza scrivere sulle conversazioni della demo. Ho verificato anche le interfacce browser e il pannello di anteprima. I risultati del progetto riguardano il comportamento osservato in questi scenari. Una nuova adozione richiede di verificare le proprie fonti, le domande reali degli utenti e il modo in cui l’organizzazione aggiorna manuali e procedure.

## Come provarlo
{: #prova}

1. Apri il [bot demo su Telegram](https://t.me/meetlytestingbot), che compare come **Meetly Test**, e premi **Avvia**.
2. Invia `/usa officina` per scegliere Aurora Caffè. Prova con «Mi prepari una checklist di apertura e chiusura?».
3. Chiedi «Puoi dividerla tra chi apre e chi chiude?» nella stessa conversazione. Usa `/memoria` per leggere il contesto.
4. Confronta la risposta con [l’esempio e la fonte sul sito](https://risovia.github.io/it/casi-d-uso/#aurora). Per cambiare settore usa `/assistenti` e scegli uno degli altri profili dimostrativi.

Il percorso si può provare anche con un articolo danneggiato, la verifica di un’esportazione o l’inserimento di un collega. In ogni caso vale la pena partire da una domanda pratica, chiedere un chiarimento e aprire il passaggio che sostiene la risposta. Il [sito di Risovia](https://risovia.github.io/it/) raccoglie questi esempi e la [guida a fonti, memoria e configurazione](https://risovia.github.io/it/guida/).


Una sequenza di prova utile prende in esame tre aspetti. Prima verifico che la risposta citi un documento riconoscibile e che il suo contenuto corrisponda alla situazione descritta. Poi uso una domanda breve che dipende dal messaggio precedente, per esempio «Adattala a chi chiude», e guardo se la chat conserva il riferimento giusto. Infine faccio una domanda per cui la fonte è incompleta, come chiedere un prezzo senza indicare il modello. In quel caso mi aspetto una richiesta di chiarimento oppure un’indicazione del dato mancante. Sono tre verifiche diverse che un visitatore può fare in pochi minuti con il materiale dimostrativo.
