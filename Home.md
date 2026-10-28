# Kanban Toolkit documentation

An open-source Kanban board for a team’s flow and for the wider view that management makes of the same
work — on a machine you own.

**The site and the demo:** https://kanbantoolkit.com

This wiki is generated from [`docs/`](https://github.com/malcolmbastien/kanbantoolkit/blob/main/docs) in the repository by `npm run docs:wiki`. The
files there are the source, and the version that ships with the code — **edit those, never these
pages.**

## Install and run it

| | |
| --- | --- |
| **[Install](Install)** | Node 26, three commands, and what the first run writes. |
| **[Configure](Configure)** | Every environment variable, its default, and what an unset one does. |
| **[Identity](Identity)** | Signing in through an issuer, and provisioning people from a directory. |
| **[TLS](TLS)** | The proxy and the headers — the one thing every operator must get right. |
| **[Upgrade](Upgrade)** | What a release does to your database, and how to go back. |
| **[Backup](Backup)** | The copy, the schedule, and the drill that proves it. |
| **[Container](Container)** | The same path with `docker compose up -d` as the whole install. |

## Read the code

| | |
| --- | --- |
| **[Architecture](Architecture)** | The layers, the workspace boundary, and how a request becomes work. |
| **[Runtimes](Runtimes)** | Worker and Node from one codebase, and the rule that keeps it honest. |
| **[API](API)** | Every route, what it answers, and how a session is carried. |
| **[REST-API](REST-API)** | `/api/v1`: the supported surface, and the promise that it does not move. |
| **[MCP](MCP)** | The agent’s door: the tool list, both transports, and the rule it writes by. |
| **[Data-model](Data-model)** | What a workspace is made of. |
| **[Admin](Admin)** | Instance and workspace, the two axes, and the roles each answers. |
| **[Collaboration](Collaboration)** | How two people edit at once without losing a change. |
| **[Public-site](Public-site)** | What the project’s site says, and why each page exists. |

## The project

| | |
| --- | --- |
| **[Roadmap](Roadmap)** | What is built, what is next, and what is deliberately not planned. |
| **[Contributing](https://github.com/malcolmbastien/kanbantoolkit/blob/main/CONTRIBUTING.md)** | Running it, the checks that gate a merge, and what a pull request needs. |
| **[Security](https://github.com/malcolmbastien/kanbantoolkit/blob/main/SECURITY.md)** | How to report a vulnerability, and what is out of scope. |
| **[House rules](https://github.com/malcolmbastien/kanbantoolkit/blob/main/AGENTS.md)** | The rules the project is built by, including the services it does not use. |
| **[Licence](https://github.com/malcolmbastien/kanbantoolkit/blob/main/LICENSE)** | AGPL-3.0-or-later. |

## How these pages are kept honest

- Every page exists once, in `docs/`, and this wiki is rendered from it — there is no second copy to
  drift.
- `npm run docs:check` fails when a link does not resolve, when a page is missing from the index, or
  when a command the pages quote is not one the project runs.
- The operator's pages say which release they were last verified against.
