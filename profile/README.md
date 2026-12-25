<h1><a name="looskis"></a><a href="https://www.loo.ski/"><img width="100%" alt="Looski open source" src="art/open-source.jpg"></a></h1>

We build tools that run on the hardware you own. Start with a single Mac, put a few together, or explore the research behind our systems.

[Computing](#computing-and-research) · [Infrastructure](#tools-and-infrastructure) · [Records](#records-and-spreadsheets) · [Messaging](#messages-and-reminders) · [Install](#installation-shortcuts)

## Computing and research

| | Project | What it does |
| --- | --- | --- |
| <img alt="" width="44" height="44" src="art/tarski.png"> | [Tarski OS](https://github.com/looskis/tarski) | Share compute and storage across a cluster of Macs with an experimental operating system. |
| <img alt="" width="44" height="44" src="art/runski.png"> | [Runski CI](https://github.com/looskis/runski) | Run GitHub Actions jobs on Apple silicon or try managed Linux ARM64 runners. [How it works](https://www.loo.ski/insights/runski-idle-macs-github-actions-runners) |
| <img alt="" width="44" height="44" src="art/atlaski.png"> | [Atlaski](https://github.com/looskis/atlaski) | Compare two designs for a rack that fits six Mac minis and their network gear. |
| <img alt="" width="44" height="44" src="art/labski.png"> | [Labski](https://github.com/looskis/labski) | Reproduce AI inference experiments on local hardware. |
| <img alt="" width="44" height="44" src="art/vecski.png"> | [Vecski](https://github.com/looskis/vecski) | Translate embeddings between models and measure retrieval quality. [How it works](https://www.loo.ski/insights/vecski-embedding-model-migration) |
| <img alt="" width="44" height="44" src="art/pulseki.png"> | [Pulseki](https://github.com/looskis/pulseki) | Export Mac hardware metrics to Prometheus. [How it works](https://www.loo.ski/insights/pulseki-macos-monitoring-prometheus-grafana) |

## Tools and infrastructure

| | Project | What it does |
| --- | --- | --- |
| <img alt="" width="44" height="44" src="art/safeski.png"> | [Safeski](https://github.com/looskis/safeski) | Protect credentials with the Mac’s Secure Enclave. |
| <img alt="" width="44" height="44" src="art/guardski.png"> | [Guardski](https://github.com/looskis/guardski) | Keep security checks and audit records on premises. |
| <img alt="" width="44" height="44" src="art/kueueski.png"> | [Kueueski](https://github.com/looskis/kueueski) | Inspect BullMQ queues from the command line. |
| <img alt="" width="44" height="44" src="art/pingski.png"> | [Pingski](https://github.com/looskis/pingski) | Send native macOS notifications over HTTP. |
| <img alt="" width="44" height="44" src="art/homebrew-tap.png"> | [Homebrew tap](https://github.com/looskis/homebrew-tap) | Install Looski tools from the shared tap. |

## Records and spreadsheets

| | Project | What it does |
| --- | --- | --- |
| <img alt="" width="44" height="44" src="art/scribeski.png"> | [Scribeski](https://github.com/looskis/scribeski) | Transcribe visits and draft notes for social workers to review on a Mac. |
| <img alt="" width="44" height="44" src="art/gridski.png"> | [Gridski](https://github.com/looskis/gridski) | Work with open Excel files on macOS through MCP, including unsaved changes. |
| <img alt="" width="44" height="44" src="art/moolaski.png"> | [Moolaski](https://github.com/looskis/moolaski) | Build and check financial models in Excel with an agent skill. |
| <img alt="" width="44" height="44" src="art/looski-suite.png"> | [Looski Suite](https://github.com/looskis/looski-suite) | Try a self-hosted suite for contacts, projects and support. Development preview. |

## Messages and reminders

| | Project | What it does |
| --- | --- | --- |
| <img alt="" width="44" height="44" src="art/blueski.png"> | [Blueski](https://github.com/looskis/blueski) | Use the Messages app on a Mac through a local API or the command line. |
| <img alt="" width="44" height="44" src="art/greenski.png"> | [Greenski](https://github.com/looskis/greenski) | Use an unofficial WhatsApp linked device. Read the account warning before pairing. |
| <img alt="" width="44" height="44" src="art/taski.png"> | [Taski](https://github.com/looskis/taski) | Use one iCloud Reminders list as an inbox for an agent. |

## Installation shortcuts

<details>
<summary>Commands and downloads</summary>

| Project | Install |
| --- | --- |
| [scribeski](https://github.com/looskis/scribeski) | [Download for Mac](https://github.com/looskis/scribeski/releases/latest) |
| [safeski](https://github.com/looskis/safeski) | `git clone https://github.com/looskis/safeski && cd safeski && scripts/install.sh` |
| [vecski](https://github.com/looskis/vecski) | `brew tap looskis/vecski https://github.com/looskis/vecski && brew install vecski` |
| [runski](https://github.com/looskis/runski) | `git clone https://github.com/looskis/runski && cd runski && swift build -c release` |
| [pulseki](https://github.com/looskis/pulseki) | `brew install looskis/tap/pulseki` |
| [blueski](https://github.com/looskis/blueski) | `brew install looskis/tap/blueski` |
| [taski](https://github.com/looskis/taski) | `brew install looskis/tap/taski` |
| [gridski](https://github.com/looskis/gridski) | `cargo install --git https://github.com/looskis/gridski` |
| [moolaski](https://github.com/looskis/moolaski) | `npx skills add looskis/moolaski` |
| [greenski](https://github.com/looskis/greenski) | `brew install looskis/tap/greenski` |
| [Tarski OS](https://github.com/looskis/tarski) | [Mac quickstart](https://github.com/looskis/tarski/blob/main/docs/mac-quickstart.md) |

</details>

See each project for setup instructions and release status.

[Visit Looski](https://www.loo.ski/)
