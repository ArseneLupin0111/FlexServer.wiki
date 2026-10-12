# FlexServer Wiki

English documentation for **FlexServer by FlexTechnology** — a self-hosted dashboard for monitoring and operating a VPS fleet, with a NestJS API, a React interface, and an optional Go host agent.

## Getting started

1. [Installation](Installation): try the application from source or with Docker Compose.
2. [Configuration](Configuration): choose demo/local mode, storage, and authentication settings.
3. [Usage](Usage): add VPS records and configure SSH trust, agents, and Docker.
4. [Security and Operations](Security-and-Operations): read before connecting real infrastructure or exposing the dashboard publicly.

## Reference

| Page | Contents |
| --- | --- |
| [Architecture](Architecture) | Components, data flow, and storage |
| [Troubleshooting](Troubleshooting) | Startup, login, SSH, agents, Docker, and terminal issues |
| [Changelog](https://github.com/ArseneLupin0111/FlexServer/blob/main/CHANGELOG.md) | Change history in the main repository |

## Scope and limitations

- **Demo** uses simulated data and does not open real SSH connections. The dashboard is at `/vps`; `/` is the public landing page.
- **Local** is intended for real infrastructure and requires an administrator password and a session secret. Use separate storage; switching modes does not turn demo records into real VPS instances.
- The web terminal is disabled by default. Docker monitoring, logs, and management actions have separate permission/capability requirements; agents are not granted Docker access by default.
- Prices shown on the landing page are proposals, not service contracts or evidence that billing has been implemented.
- The repository currently has no `LICENSE` file; do not assume the software has been released under an open-source license.

This wiki was prepared on **October 12, 2026**, against source commit [`92608b7`](https://github.com/ArseneLupin0111/FlexServer/tree/92608b77ab0336aa912010ba2c1f067286fa6974). Some source documentation and scripts still use the former repository name; wiki links use the current repository.

## Sources and support

- [Repository](https://github.com/ArseneLupin0111/FlexServer)
- [README](https://github.com/ArseneLupin0111/FlexServer/blob/main/README.md)
- [Report bugs / suggest features](https://github.com/ArseneLupin0111/FlexServer/issues) — do not post tokens, passwords, private keys, or vulnerability details in public issues.
