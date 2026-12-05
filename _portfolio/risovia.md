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
image: "/assets/images/portfolio/risovia/risovia-index.jpg"
image-header: "/assets/images/portfolio/risovia/risovia-cover.jpg"
image-paint: "/assets/images/portfolio/risovia/risovia-cover.jpg"
og_image: "og/risovia.jpg"
tags: [AI, RAG, Python, FastAPI, PostgreSQL, Docker, Telegram]
---

**Risovia è una piattaforma per costruire assistenti AI con documenti, istruzioni e impostazioni proprie.** L’ho sviluppata per rispondere a domande su manuali, cataloghi e procedure, conservare il contesto nella stessa conversazione e mostrare da quale fonte arriva una risposta.

[Prova la demo su Telegram](https://t.me/meetlytestingbot) · [Esplora il sito di Risovia](https://risovia.github.io/it/)

## Da Meetly a Risovia

Il progetto è partito da [Meetly](/portfolio/meetly/), un assistente che raccoglie i dati per prenotare un appuntamento. Per Risovia ho riutilizzato l’idea di una conversazione che avanza per passi e l’ho applicata alla consultazione di documenti. Oggi la stessa installazione può ospitare un assistente per le schede di un catalogo e uno per le procedure interne, ciascuno con la sua raccolta e le sue istruzioni. Il modulo appuntamenti originale resta un’applicazione separata.

Il passaggio ha cambiato il problema di progetto. In una prenotazione posso verificare se mancano una data o un indirizzo email. In una risposta documentale devo capire a quale prodotto o procedura si riferisce la domanda, trovare il passaggio utile e lasciare a chi legge un modo per verificarlo.

## Un esempio dalla demo

Il profilo **Aurora Caffè** usa un catalogo e manuali dimostrativi sulle macchine da caffè. Se chiedo «Mi prepari una checklist di apertura e chiusura?», il sistema può recuperare la guida sulla pulizia a inizio e fine turno. La fonte distingue i controlli esterni e il programma di apertura dalla sequenza prevista dal manuale per la chiusura.

La domanda dopo può essere «Puoi dividerla tra chi apre e chi chiude?». Risovia recupera il riferimento alla checklist dalla conversazione. Chi legge può aprire il testo del documento e verificare quali attività spettano all’operatore. I prodotti e le procedure del profilo sono dati di esempio.

![Guida del profilo dimostrativo Aurora Caffè, con domande raggruppate per argomento](/assets/images/portfolio/risovia/aurora-guide.webp)

*Schermata della guida Risovia con la raccolta dimostrativa di Aurora Caffè.*

## Come funziona la ricerca documentale

Ho separato indicizzazione, ricerca e generazione per poter verificare ogni passaggio. Quando si aggiunge un documento, il worker lo divide in frammenti e calcola embedding multilingue sulla CPU locale. PostgreSQL con pgvector conserva i vettori accanto ai documenti. La ricerca combina somiglianza semantica e corrispondenze lessicali, così una domanda formulata a parole proprie può ritrovare una guida con un titolo diverso.

Il modello riceve i passaggi recuperati ed elabora la risposta. Il backend controlla che i riferimenti puntino a fonti effettivamente recuperate per la richiesta. Se la generazione fallisce o le citazioni non sono valide, l’app può mostrare un estratto originale come risultato di ricerca documentale. Questa scelta mantiene verificabile il risultato anche quando il modello non riesce a completare il lavoro.

| Componente | Responsabilità |
| --- | --- |
| **Python e FastAPI** | Profili degli assistenti, conversazioni, biblioteca e pannello di amministrazione |
| **PostgreSQL e pgvector** | Documenti, vettori, cronologia e memoria delle conversazioni |
| **Worker e modello multilingue ONNX** | Preparazione dei frammenti e calcolo locale degli embedding |
| **Provider linguistico configurabile** | Generazione della risposta dai passaggi recuperati |
| **Docker Compose** | Avvio separato di API, database, worker e servizio Telegram |

## Memoria, impostazioni e canali

La memoria conserva nella stessa chat i dettagli che servono per proseguire, come l’obiettivo, le opzioni valutate e le decisioni. Mantengo separati i fatti dichiarati nella conversazione e le informazioni dei documenti. Per esempio, un prodotto largo 60 centimetri citato nel catalogo non diventa la misura del bancone del cliente.

Chi amministra un profilo può configurare tono, lingua, livello di dettaglio, visibilità delle fonti, pulsanti e immagini. L’anteprima permette di provare una modifica con i documenti del profilo prima di salvarla. Le impostazioni del profilo valgono sul web e su Telegram, con cronologie separate per i due canali.

Il servizio Telegram registra i messaggi in ingresso e gestisce i tentativi di consegna. Per la demo può girare in locale con il polling, senza pubblicare l’app web. Il sito bilingue è una vetrina statica su GitHub Pages. Il codice dell’applicazione è in un repository privato.

## Cosa puoi provare

Apri il [bot demo su Telegram](https://t.me/meetlytestingbot), che compare come **Meetly Test**. Dopo l’avvio, invia `/usa officina` per scegliere Aurora Caffè. Chiedi la checklist e poi fai una domanda più specifica nella stessa chat. Il comando `/memoria` mostra il contesto conservato.

I [casi d’uso](https://risovia.github.io/it/casi-d-uso/) includono anche assistenza clienti per un articolo danneggiato, verifiche su un’esportazione software e onboarding di un nuovo collega. La demo mostra risposte e richieste di assistenza. Ordini, rimborsi, pagamenti e prenotazioni operative richiedono integrazioni dedicate.
