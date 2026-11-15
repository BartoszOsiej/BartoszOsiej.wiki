# Update Flow

This page documents **which repositories publish updates to which**, including
how this documentation site stays in sync with the source projects.

## Repository map

| Repository | Owner | Role |
|---|---|---|
| [BartoszOsiej/Shortlink](https://github.com/BartoszOsiej/Shortlink) | BartoszOsiej (fork of ghost0development) | Source: LinkShort URL shortener |
| Novactorio | private | Source: browser factory game |
| [BartoszOsiej/NV2_ENGINE](https://github.com/BartoszOsiej/NV2_ENGINE) | BartoszOsiej | Source: NV2 Engine / VIVIA |
| [Hartwell-Labs/Aurora](https://github.com/Hartwell-Labs/Aurora) | Hartwell Labs | Source: Aurora browser OS |
| [Hartwell-Labs/CyberForge](https://github.com/Hartwell-Labs/CyberForge) | Hartwell Labs | Source: CyberForge security tools |
| [Hartwell-Labs/talus-process-monitor](https://github.com/Hartwell-Labs/talus-process-monitor) | Hartwell Labs | Source: Talus eBPF endpoint security |
| [Hartwell-Labs/externum](https://github.com/Hartwell-Labs/externum) | Hartwell Labs | Source: Externum language |
| [Hartwell-Labs/TrustNode](https://github.com/Hartwell-Labs/TrustNode) | Hartwell Labs | Source: TrustNode validator |
| [BartoszOsiej/Meshcore](https://github.com/BartoszOsiej/Meshcore) | BartoszOsiej | Source: Meshcore P2P chat |
| [BartoszOsiej/BartoszOsiej.wiki](https://github.com/BartoszOsiej/BartoszOsiej/wiki) | BartoszOsiej | **Content** — GitHub Wiki, one `.md` per page |
| [BartoszOsiej/wiki-site](https://github.com/BartoszOsiej/wiki-site) | BartoszOsiej | **This site** — generator and Cloudflare Worker |

## Update flow diagram

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌──────────────┐
│ Source repo │   │ Source repo │   │ Source repo │   │ Source repo  │
│ (code, tags)│   │ (code, tags)│   │ (code, tags)│   │ (code, tags) │
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────┬───────┘
       │ facts           │ facts           │ facts           │ facts
       └─────────────────┴────────┬────────┴─────────────────┘
                                  ▼
                BartoszOsiej/BartoszOsiej.wiki  (markdown pages)
                                  │  git push
                                  ▼
                BartoszOsiej/wiki-site (Cloudflare Worker)
                     build.js → static HTML + .md twins
                                  │  hourly / on demand
                                  ▼
                    https://wiki.hartwell-labs.pl
```

## How updates reach this site

| # | Source | What flows in | When |
|---|---|---|---|
| 1 | Source repositories | Code changes, releases, new CLI flags and test results | When a project changes |
| 2 | `BartoszOsiej.wiki` | Documentation pages edited as Markdown | On every push to the wiki |
| 3 | `wiki-site` | Generator, theme and deployment config | When the site itself changes |
| 4 | GitHub Actions | Hourly build and `wrangler deploy` | Every hour and on demand |

### Publishing a docs update

1. Edit the relevant page in the GitHub Wiki:
   - `projects/fastapi-url/` — LinkShort
   - `projects/factorio-web-game/` — Novactorio
   - `projects/nv2-engine/` — NV2 Engine / VIVIA
   - `projects/cybersec-tools/` — CyberForge
   - `projects/talus-process-monitor/` — Talus
   - `projects/externum/` — Externum
2. Commit to the wiki (or edit directly on GitHub).
3. The `wiki-site` workflow clones the wiki, runs `build.js` and deploys the
   Worker — no manual build step.

The site also emits machine-readable artifacts on every build:

- `/llms.txt` and `/.well-known/llms.txt` — page index;
- `/llms-full.txt` — the whole wiki in one file;
- `<page>.md` — a Markdown twin of every rendered page.

## Deployment pipeline (wiki-site)

| Stage | Detail |
|---|---|
| Content | GitHub Wiki (`BartoszOsiej.wiki.git`) |
| Generator | `build.js` (Markdown → static HTML, custom theme) |
| Hosting | Cloudflare Worker `hartwell-wiki` with static assets |
| Domain | `wiki.hartwell-labs.pl` |
| Build trigger | Hourly schedule + `workflow_dispatch` |

## GitHub account note

- `BartoszOsiej` is the personal account; new security products live under
  the `Hartwell-Labs` organisation.
- `ghost0development` is the older account from which `FastAPI-url` was
  forked.
