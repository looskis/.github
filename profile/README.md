<p align="center">
  <img src="looskis.svg" alt="Looskis logo" width="96" height="96">
</p>

# Looskis

**Distribute intelligence.**

Looskis is a collection of open-source tools for Apple silicon: models, device
management, messaging, and anything in between. Each one is small, local, and
inspectable, so capable AI can run on the Macs people already own.

## Tools

| Project                                           | Area         | What it does                                                                     | Install                                                                  |
| ------------------------------------------------- | ------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [scribeski](https://github.com/looskis/scribeski) | Social work  | Transcribes sessions and drafts visit notes on the Mac, then fills the EHR form. | [Download for Mac](https://github.com/looskis/scribeski/releases/latest) |
| [safeski](https://github.com/looskis/safeski) | Keys and secrets | Secure Enclave keys and secrets for ssh, git, AI agents, and containers, released under policy with Touch ID and an audit log. | `git clone https://github.com/looskis/safeski && cd safeski && scripts/install.sh` |
| [vecski](https://github.com/looskis/vecski) | Embedding migration | Rust API for translating vectors between embedding models, with retrieval evaluation. Runs on macOS and Linux. [How it works](https://www.loo.ski/insights/vecski-embedding-model-migration). | `brew tap looskis/vecski https://github.com/looskis/vecski && brew install vecski` |
| [runski](https://github.com/looskis/runski) | CI runners | Native Swift GitHub Actions runner for spare Macs, with parallel slots and optional idle scheduling. [How it works](https://www.loo.ski/insights/runski-idle-macs-github-actions-runners). | `git clone https://github.com/looskis/runski && cd runski && swift build -c release` |
| [tarski](https://github.com/looskis/tarski) | Decision models | Select and calibrate diffusion-model read policies on labeled examples, with model weights fixed. [How it works](https://www.loo.ski/insights/tarski-diffusion-model-decision-policies). | `pip install git+https://github.com/looskis/tarski.git` |
| [pulseki](https://github.com/looskis/pulseki) | Monitoring | Native macOS metrics for Prometheus, with optional OTLP push. [How it works](https://www.loo.ski/insights/pulseki-macos-monitoring-prometheus-grafana). | `brew install looskis/tap/pulseki` |
| [blueski](https://github.com/looskis/blueski)     | iMessage     | Send and receive Messages through a loopback API and CLI. AppleScript only.      | `brew install looskis/tap/blueski`                                       |
| [taski](https://github.com/looskis/taski)         | Reminders    | Turn a private iCloud Reminders list into a durable task inbox for agents.       | `brew install looskis/tap/taski`                                         |
| [gridski](https://github.com/looskis/gridski)     | Excel        | MCP server for reading and editing the workbooks open in Excel for Mac.          | `cargo install --git https://github.com/looskis/gridski`                 |
| [moolaski](https://github.com/looskis/moolaski)   | Agent skills | Financial modeling skills for AI agents, built in Excel.                         | `npx skills add looskis/moolaski`                                        |
| [greenski](https://github.com/looskis/greenski)   | WhatsApp     | Linked-device WhatsApp daemon with blueski's API shape. Unofficial protocol.     | `brew install looskis/tap/greenski`                                      |

Also here: [kueueski](https://github.com/looskis/kueueski), a script-friendly
CLI for BullMQ queues. Homebrew formulae live in
[looskis/homebrew-tap](https://github.com/looskis/homebrew-tap).

## How we build

- **Local by default.** Tools run on your Mac. External services and data flows
  are documented per project, including optional telemetry export.
- **Native interfaces.** AppleScript, EventKit, Apple Events, and macOS system
  interfaces where they fit. Each project documents its API choices and limits.
- **One job each.** Small pieces that compose, installable with Homebrew where
  possible.

## Next

Local models tuned for Apple silicon, device management, and more ways for
agents to work through the apps people already use.

---

Built by [Looski](https://www.loo.ski): private AI on Apple silicon.
