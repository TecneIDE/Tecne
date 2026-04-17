# Tecnè

> *Τέχνη — l'arte del fare, la maestria artigianale.*

**Tecnè** è un IDE desktop agent-first costruito con Electron + React. Gli agenti AI non sono un plugin — sono collaboratori di primo livello: hanno personalità, ruoli, skill, e lavorano insieme in team direttamente dentro l'ambiente di sviluppo.

---

## Funzionalità principali

### Agenti AI
- Crea agenti con nome, avatar emoji, ruolo e personalità definita
- Assegna skill (istruzioni markdown + script bash/node) a ogni agente
- Auto-generazione `CLAUDE.md` al set dell'agente attivo nel progetto
- Chat con streaming in tempo reale, sessioni per-agente per-progetto
- Compattazione automatica del contesto quando si avvicina al limite

### Multi-Provider AI
Supporto nativo per 5 provider configurabili:
- **Claude** (Anthropic) — API key o OAuth via `claude` CLI
- **OpenAI** — API key (`gpt-4o` e modelli custom)
- **Gemini** (Google) — API key o OAuth via `gemini` CLI
- **Ollama** — endpoint HTTP locale (LLM auto-hosted)
- **Qwen** (Alibaba) — API key o OAuth via `qwen` CLI

### Team di Agenti
- Crea team di N agenti con un leader designato
- Chat di gruppo con tagging `@NomeAgente` per messaggi diretti
- Streaming parallelo da più agenti simultaneamente
- Delegation A2A: un agente può taggare un altro nella risposta
- Approval workflow: `[APPROVAL_REQUEST]` mostra un banner di conferma
- Pipeline sequenziale: `/agent A, B: messaggio` → A risponde, poi B con il contesto di A

### IDE
- Editor Monaco con temi custom, font configurabili, go-to-definition, hover widget
- File tree con context menu (rename, delete, new file/folder), dirty indicator, auto-refresh
- New File wizard stack-aware (boilerplate per Java, Angular, React, Python, Go...)
- Terminale integrato (node-pty + xterm.js) con shell nativa
- Run Configurations stack-aware (Shell, Node, Maven, Gradle, Tomcat, Docker, Python, Go)
- Quick Open (Ctrl+P), Search in File (Ctrl+F) con highlight e replace
- Tab isolation per progetto, dirty indicator, auto-save silenzioso
- Diff editor "Compare with HEAD"

### Project Intelligence
- Rilevamento automatico stack (linguaggio, framework, build tool) con badge in StatusBar
- Branch git live e dirty indicator nel tab
- 9 template progetto con git init
- File watcher con debounce e auto-reload

### Automazioni & Orchestrazione
- Trigger automazioni per-agente: on file save, on message, on terminal output
- SubAgents configurabili in `.tecne/subAgents/`
- Auto-discovery agenti di terze parti (`.claude/`, `.qwen/`, `.agent/`, `.agents/`)
- Framework Scaffolding CLI con preview (Angular `ng generate`, Spring, etc.)

### UX
- Layout 3 pannelli resizabile (sidebar | editor | chat+agent)
- Focus mode, onboarding tour interattivo 8 step
- Keymap con 6 profili (Default, Windows, Eclipse, macOS, Visual Studio, IntelliJ)
- Binding personalizzabili con key recording
- Temi Monaco accoppiati al tema app (5 temi custom)
- Settings completi: API key, provider, editor, keymap, MCP servers, profilo utente

---

## Installazione

### Download (consigliato)

Scarica l'installer dalla [pagina Releases](../../releases) per il tuo sistema operativo:

| Piattaforma | File | Note |
|---|---|---|
| **Windows x64** | `Tecnè Setup 0.15.0.exe` | Installer NSIS, aggiornamenti automatici |
| **Windows ARM64** | incluso nell'installer | selezionabile durante l'installazione |
| **macOS** | `Tecnè-0.15.0.dmg` | richiede firma notarize |
| **Linux** | `Tecnè-0.15.0.AppImage` | eseguibile direttamente |

**Windows:** esegui `Tecnè Setup 0.15.0.exe`, segui la procedura guidata. L'app si installa in `C:\Users\<utente>\AppData\Local\Programs\Tecne` con shortcut sul desktop e nel menu Start.

### Requisiti di sistema

| | Minimo | Consigliato |
|---|---|---|
| **OS** | Windows 10 64-bit / macOS 11 / Ubuntu 20.04 | Windows 11 / macOS 13+ / Ubuntu 22.04 |
| **RAM** | 4 GB | 8 GB+ |
| **Disco** | 500 MB liberi | 2 GB+ |
| **CPU** | x64 o ARM64 | — |

### Configurazione AI al primo avvio

Al primo avvio viene mostrato un tour interattivo. Per iniziare a usare gli agenti, configura almeno un provider in **Settings → API Keys**:

**Claude (Anthropic)**
1. Ottieni una API key su [console.anthropic.com](https://console.anthropic.com)
2. Settings → API Keys → Claude → incolla la chiave → Save
3. Oppure: installa [Claude CLI](https://claude.ai/download), fai `claude login`, poi Settings → Claude → Use OAuth

**OpenAI**
1. Ottieni una API key su [platform.openai.com](https://platform.openai.com)
2. Settings → API Keys → OpenAI → incolla la chiave → Save

**Ollama (locale, gratuito)**
1. Installa [Ollama](https://ollama.com) e scarica un modello: `ollama pull llama3`
2. Settings → API Keys → Ollama → Endpoint: `http://localhost:11434` → Save

---

## Sviluppo locale

### Prerequisiti

- [Node.js](https://nodejs.org) 20+
- [Git](https://git-scm.com)
- Windows: nessun requisito aggiuntivo (node-pty usa prebuild)
- macOS/Linux: build tools standard (`xcode-select --install` su macOS)

### Setup

```bash
git clone https://github.com/<owner>/agent-ide.git
cd agent-ide
npm install
```

### Avvio in modalità sviluppo

```bash
npm run dev
```

L'app Electron si apre con HMR attivo sul renderer. Le modifiche ai componenti React si riflettono immediatamente; le modifiche al main process richiedono riavvio.

### Build di produzione

```bash
npm run build
```

Output in `out/` — main bundle ~532 kB, renderer ~1.3 MB (Monaco incluso).

### Build installer

```bash
# Windows
npm run package:win

# macOS
npm run package:mac
```

Output in `dist/`. L'installer Windows richiede solo Node.js e npm, nessun Visual Studio (node-pty usa prebuild).

---

## Struttura del progetto

```
├── electron/
│   ├── main/
│   │   ├── index.ts          # Entry point, window, IPC registration
│   │   ├── db.ts             # sql.js SQLite WASM
│   │   └── ipc/              # Handler IPC per modulo
│   │       ├── agents.ts     # CRUD agenti + CLAUDE.md generation
│   │       ├── teams.ts      # Team chat, streaming parallelo, A2A
│   │       ├── claude.ts     # Streaming Claude API + OAuth
│   │       ├── settings.ts   # Multi-provider settings
│   │       ├── fs.ts         # Filesystem (con path traversal protection)
│   │       ├── terminal.ts   # PTY management (node-pty)
│   │       └── ...
│   └── preload/index.ts      # ContextBridge → window.electronAPI
├── src/renderer/
│   ├── components/           # React components
│   │   ├── layout/           # AppShell, Sidebar, TitleBar, TabBar
│   │   ├── chat/             # ChatPanel, MessageBubble, ChatInput
│   │   ├── teams/            # TeamChatPanel, TeamPanel
│   │   ├── agents/           # AgentPanel, AgentForm, AvatarPicker
│   │   ├── editor/           # Monaco EditorPanel
│   │   ├── terminal/         # TerminalPanel (xterm.js)
│   │   └── settings/         # SettingsModal e sezioni
│   ├── store/                # Zustand stores (agents, projects, chat, teams, ui)
│   └── lib/                  # Utilities (cn, keymap, claude-md, emoji)
├── src/shared/types.ts        # Tutti i tipi dominio + IPC payload
└── electron-builder.yml       # Configurazione build/packaging
```

---

## Dati e privacy

- **Database locale**: `%APPDATA%\Roaming\Tecnè\tecne.db` (Windows) — nessun dato inviato a server propri
- **Skills**: `%APPDATA%\Roaming\Tecnè\skills\`
- **Progetto**: `.tecne/` nella cartella del progetto (agents, subagents, skills, automations)
- Le chiamate AI vanno direttamente ai provider configurati (Anthropic, OpenAI, Google, ecc.)

---

## Contribuire

Il progetto segue **Conventional Commits** e un workflow spec-driven (`specify → plan → tasks → implement`). Vedi [CLAUDE.md](CLAUDE.md) per convenzioni di sviluppo, architettura IPC e pattern obbligatori.

```
main          ← stable, tagged releases
  └── develop ← integrazione feature
        └── feature/nome-feature
```

---

## Licenza

Privato — tutti i diritti riservati. © 2026 Samuele Simeone.
