---
layout: portfolio
title: "Vibeissue – GitHub Issues dagli Agenti AI"
date: 2026-07-05
description: "CLI open source che collega gli agenti AI a GitHub Issues su Windows, macOS e Linux. Disponibile su PyPI con pip install vibeissue."
software:
  name: Vibeissue
  category: DeveloperApplication
  operating_system: Windows, macOS, Linux
  url: https://pypi.org/project/vibeissue/
image: "/assets/images/portfolio/vibeissue/vibeissue-cover.jpg"
image-header: "/assets/images/portfolio/vibeissue/vibeissue-cover.jpg"
image-paint: "/assets/images/portfolio/vibeissue/vibeissue-cover.jpg"
og_image: "og/vibeissue.jpg"
tags: [Open Source, AI Agents, GitHub Issues, Python, PyPI, Cursor, Claude Code, Copilot, Developer Tools, CLI, Vibe Coding, Cross-Platform, MkDocs]
---

> *"Bug in chat. Issue su GitHub. Vibeissue è il ponte tra conversazione con l'agente AI e backlog visibile al team — senza dipendere da un solo IDE né da strumenti cloud aggiuntivi."*

**Vibeissue** è uno **skeleton open source** (anche su [PyPI](https://pypi.org/project/vibeissue/){: rel="nofollow" target="_blank"}: `pip install vibeissue`) che collega **qualsiasi agente AI di coding** a **GitHub Issues**: l'agente esegue `vibeissue create …` e crea, commenta e chiude issue reali. Funziona su **Windows, macOS e Linux** con Cursor, Claude Code, GitHub Copilot, Windsurf, Cline e altri tool che leggono istruzioni nel repository ed eseguono comandi shell.

Il progetto nasce da un'esigenza quotidiana nel **vibe coding**: con LLM e iterazione rapida perdi il filo di bug, task e idee sparse in conversazione. Le chat dell'agente non sono un issue tracker — non hanno label, stati, assegnazioni né visibilità per il resto del team. GitHub Issues sì. Vibeissue rende l'agente **operatore del tracker ufficiale**, non archivista di note in chat.

È un **estratto generalizzato** del sistema di tracking usato in [Qwibo](https://github.com/qwibo/qwibo): stessa architettura (CLI eseguibile, token configurabile, import manifest con Legacy ID, istruzioni multi-piattaforma), senza label e template specifici del prodotto audio. Pubblicato inizialmente come *issuebeam*, rinominato in **Vibeissue** per evitare collisione di marca con un prodotto commerciale non correlato.

Il [rilascio 0.1.0 su PyPI](https://pypi.org/project/vibeissue/0.1.0/) documenta il pacchetto con licenza MIT, Python 3.10 o successivo e supporto per Windows, macOS e Linux. Le segnalazioni e il loro stato sono consultabili nel [tracker pubblico](https://github.com/vibeissue/vibeissue/issues).

---

## Il Problema: Perché la Chat Non Basta

### 1. Il backlog sepolto in conversazione
*"Apri issue per il bug del login Safari"* funziona una volta. Dopo venti sessioni, nessuno sa quali bug sono ancora aperti, quali sono duplicati, quali hanno priorità.

### 2. Ogni agente ha il suo formato
Cursor legge `.cursor/rules/`, Claude Code `CLAUDE.md`, Copilot `.github/copilot-instructions.md`. Senza un layer comune, ogni tool reinventa il workflow.

### 3. Dipendenze inutili
Molti team usano `gh` CLI o script PowerShell. Su Windows con antivirus aziendale i `.ps1` spesso sono bloccati; su macOS/Linux serve comunque un percorso coerente.

### 4. Setup token fragile
Se il terminale IDE non eredita le variabili d'ambiente, l'agente chiede all'utente di incollare comandi — esattamente ciò che il vibe coding dovrebbe eliminare.

---

## La Soluzione: Un Ponte, Non un Altro Tool

Vibeissue non sostituisce GitHub Issues: lo **alimenta** da chat e terminale.

### Flusso tipico

1. L'utente dice in chat: *«Apri issue per il redirect loop su Safari»*
2. L'agente esegue: `vibeissue create "[Bug] Login Safari redirect loop" --labels bug,priority-high`
3. L'issue compare su GitHub con label, template e visibilità team
4. Nei commit: `Fixes #12` — tracciabilità end-to-end

### Cosa include lo skeleton

| Componente | Ruolo |
|---|---|
| `vibeissue` (PyPI) / `scripts/github_issue.py` | CLI stdlib (`urllib`) — list, create, comment, close, labels, import |
| `vibeissue-adopt` / `scripts/adopt.py` | Copia tutto in un progetto esistente con un comando |
| `AGENTS.md` | Istruzioni universali per qualsiasi agente |
| `.cursor/rules/github-issues.mdc` | Regola Cursor (`alwaysApply`) |
| `CLAUDE.md` | Puntatore per Claude Code |
| `.github/copilot-instructions.md` | Istruzioni GitHub Copilot |
| `tracker/labels.yml` | Convenzioni label (bug, task, enhancement, area-*, priority-*) |
| `.github/ISSUE_TEMPLATE/` | Form web per issue da browser |
| `docs/en/`, `docs/it/` | MkDocs bilingue pubblicato su vibeissue.github.io/docs/ |

### Adopt in un colpo solo

```bash
pip install vibeissue
vibeissue-adopt --target ../my-repo --repo myorg/my-app
```

Copia CLI, label, template e file istruzioni per più piattaforme. Il team sceglie l'agente; il workflow resta identico.

---

## Stack Tecnologico

| Componente | Tecnologia | Ruolo |
|---|---|---|
| **CLI** | Python 3 stdlib + [PyPI](https://pypi.org/project/vibeissue/){: rel="nofollow" target="_blank"} (`pip install vibeissue`) | Nessuna dipendenza `gh`; install globale o skeleton nel repo |
| **Token** | env · `.env` · `.secrets/` · registry Windows (opz.) | Risoluzione automatica, IDE-friendly |
| **Agent rules** | Markdown + Cursor MDC | Istruzioni per Cursor, Claude, Copilot, altri |
| **Docs** | MkDocs Material + mkdocs-static-i18n | Guida EN/IT con tab per OS |
| **Sito** | Jekyll (vibeissue.github.io) | Landing, get-started, piattaforme |
| **Licenza** | MIT | Adottabile in qualsiasi repo |

### Architettura concettuale

```
┌─────────────────────────────────────────────────────────────┐
│  Chat agente (Cursor / Claude / Copilot / …)                 │
│       │                                                      │
│       ▼                                                      │
│  AGENTS.md + regola piattaforma                              │
│       │                                                      │
│       ▼                                                      │
│  vibeissue create|list|comment|close                         │
│       │                                                      │
│       ▼                                                      │
│  GitHub REST API  ──►  Issues (fonte di verità)              │
└─────────────────────────────────────────────────────────────┘
```

---

## Cross-Platform e Multi-Agent

- **OS:** Windows, macOS, Linux — stessa CLI, stessi comandi
- **Token:** guida MkDocs con tab per ogni sistema operativo
- **Agenti:** non è Cursor-only; ogni piattaforma ha il proprio file istruzioni, stesso script Python
- **Import legacy:** manifest JSON con `Legacy ID:` per migrare da tracker markdown locali senza duplicati

---

## Growth Hacking: Agent-Driven Feedback

Vibeissue integra un motore di lead generation e raccolta feedback invisibile e geniale, basato sulla filosofia **Agent-Driven**:

- **Nessun popup invasivo:** La CLI non stampa mai noiosi messaggi di marketing a schermo. Invece, inietta delle *Maintainer notes* segrete nell'output del terminale dopo un certo numero di utilizzi (es. 50 issue gestite).
- **Rottura della quarta parete:** L'Intelligenza Artificiale (Cursor, Claude, ecc.) intercetta la nota nascosta e, istruita dal prompt, *rompe la quarta parete* rivolgendosi all'utente in modo empatico o ironico (es. *"Ehi, i miei circuiti stanno fumando per gestire tutti questi bug, il creatore di questo tool vorrebbe sapere se ti piace e se vuoi lasciargli la mail"*). L'IA raccoglie il feedback conversando fluidamente nel linguaggio nativo dello sviluppatore.
- **Double Opt-In & Backend nativo:** Le email vengono trasmesse asincronamente a un microservizio backend self-hosted (`issuebeam-intake` costruito con FastAPI, SQLite e containerizzato via Docker). Il backend gestisce in autonomia l'invio crittografico della mail di verifica (Double Opt-In), garantendo zero spam, pulizia automatica dei dati pendenti e conformità privacy.

---

## Competenze Dimostrate

### Product thinking per developer tools
Tradurre un workflow interno (Qwibo tracker) in uno **skeleton riusabile** per chiunque faccia vibe coding con agenti AI — problema reale, soluzione minimale.

### CLI design senza dipendenze
API GitHub via stdlib, messaggi d'errore actionable, token resolution a cascata. Funziona nel terminale integrato dell'IDE senza chiedere all'utente comandi manuali.

### Multi-platform agent orchestration
Un solo workflow operativo (`vibeissue` / `pip install vibeissue`) con istruzioni adattate per Cursor, Claude Code, Copilot e altri — non lock-in su un vendor.

### Documentazione e sito
MkDocs bilingue (EN/IT), sito marketing Jekyll, publish script Python. Coerenza tra README, docs, regole agente e landing.

### Open source e adozione
`vibeissue-adopt` (o `adopt.py`) per copiare lo skeleton in repo esistenti; MIT license; estratto da progetto in produzione, non demo toy.

---

## 🚀 Perché Questo Progetto Mi Interessava

Vibeissue sta all'incrocio di due trend: **agentic coding** (l'LLM non solo suggerisce codice, ma esegue azioni) e **issue tracking come fonte di verità** (non file markdown sparsi o note in chat).

La sfida interessante non è "chiamare l'API GitHub" — è far sì che **l'agente lo faccia da solo**, su **qualsiasi OS**, con **qualsiasi IDE**, senza PowerShell, senza `gh`, senza chiedere all'utente di copiare comandi. Il risultato è un backlog che il team vede su GitHub, non sepolto in sessioni Cursor.

---

> **Specifiche Tecniche**
> - **Install**: `pip install vibeissue` ([PyPI](https://pypi.org/project/vibeissue/))
> - **Linguaggio**: Python 3 (stdlib)
> - **API**: GitHub REST (Issues read/write)
> - **Backend (Lead Gen)**: FastAPI, SQLite, SMTP (issuebeam-intake) su architettura Docker ARM64/AMD64
> - **Piattaforme agente**: Cursor, Claude Code, Copilot, Windsurf, Cline, Gemini CLI, Codex CLI, Aider, uso manuale
> - **OS**: Windows · macOS · Linux
> - **Docs**: MkDocs Material bilingue EN + IT
> - **Sito**: vibeissue.github.io (Jekyll)
> - **Origine**: generalizzato da tracker Qwibo
> - **Licenza**: MIT

---

🌐 **Sito ufficiale:** [vibeissue.github.io](https://vibeissue.github.io){: rel="nofollow" target="_blank"}

📦 **PyPI:** [pypi.org/project/vibeissue](https://pypi.org/project/vibeissue/){: rel="nofollow" target="_blank"} — `pip install vibeissue`

📚 **Documentazione:** [vibeissue.github.io/docs](https://vibeissue.github.io/docs/){: rel="nofollow" target="_blank"}

💻 **Codice sorgente:** [github.com/vibeissue/vibeissue](https://github.com/vibeissue/vibeissue){: rel="nofollow" target="_blank"}

📩 **Vuoi collegare i tuoi agenti AI a GitHub Issues?** [Contattami](mailto:info@antoniotrento.net)
