<h1 align="center">relay-forge</h1>

<p align="center">A Clash / Mihomo free node subscription that refreshes itself every 30 minutes via GitHub Actions.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Roijuyy/relay-forge?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/Roijuyy/relay-forge" alt="Last commit">
  <img src="https://img.shields.io/github/issues/Roijuyy/relay-forge" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/Roijuyy/relay-forge" alt="Top language">
</p>

---

## Table of Contents

- [About](#about)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)
- [Disclaimer](#disclaimer)

## About

relay-forge is a repository that builds a Clash-format subscription of free proxy nodes. A Python generator collects public free node sources, tests the nodes, drops the ones that time out or fail, and groups the remaining nodes by health score. A GitHub Actions workflow runs this pipeline on a schedule and commits the result back to the repository.

The project is a mirror of [sunmiao4458/free-proxy-airport](https://github.com/sunmiao4458/free-proxy-airport), re-authored under this owner. See [Provenance and credits](#provenance-and-credits).

## What it does

On each scheduled run, the workflow:

1. Aggregates public free node sources.
2. Runs real latency tests against the collected nodes.
3. Removes nodes that time out or are invalid.
4. Sorts the surviving nodes by health score and assigns them to automatic groups.
5. Writes the subscription file to `output/clash.yaml` and `docs/clash.yaml`.

The workflow is named `AI Self-Healing Proxy v7` and is described as running every 30 minutes.

## Features

- Real latency testing, with automatic removal of nodes that exceed the timeout
- Node health scoring used to order nodes
- Automatic proxy groups for HK, JP, US, and AI
- FALLBACK group that degrades automatically when a node fails
- Routing rules for OpenAI / ChatGPT / Claude / Anthropic traffic
- Output in Clash YAML, compatible with Clash Verge and Mihomo clients

<details>
<summary>Upstream node sources</summary>

The generator aggregates nodes from these public sources:

| Source | Notes |
|--------|-------|
| openRunner clash-freenode | Clash node list |
| snakem982 proxypool | Proxy pool aggregator |
| Flikify Free Node | Free node list |
| free-clash-v2ray | Published via GitHub Pages |

These sources are third-party and their availability and content can change without notice.

</details>

## Quick start

### Requirements

- A GitHub account (for GitHub Actions and, optionally, GitHub Pages)
- Python 3 to run the generator locally
- A Clash-compatible client such as Clash Verge or Mihomo

### Get the subscription

The generated file is `docs/clash.yaml`. The `docs/` folder contains a `.nojekyll` marker, so it is intended to be served as a static site, for example through GitHub Pages.

1. Fork or clone this repository.
2. Enable GitHub Pages for the repository and serve the `docs/` folder.
3. Copy the published URL of `clash.yaml`.
4. In your client, open **Profiles -> Add URL** and paste the URL.

If you do not want to host the file, you can open `output/clash.yaml` or `docs/clash.yaml` directly in a local client that accepts a file import.

## Usage

### Run the generator locally

The generator is a single script at the repository root:

```bash
git clone https://github.com/Roijuyy/relay-forge.git
cd relay-forge
python generator.py
```

After it finishes, the refreshed subscription is written to `output/clash.yaml` and `docs/clash.yaml`.

> The tree does not include a dependency file such as `requirements.txt`. If `generator.py` fails with an import error, install the missing packages it imports.

### Scheduled refresh

The workflow at `.github/workflows/update.yml` runs the pipeline on a schedule. Its name is `AI Self-Healing Proxy v7`. Review the file to see the exact trigger and the steps that commit the output.

```yaml
# .github/workflows/update.yml (named "AI Self-Healing Proxy v7")
# Runs the generator on a schedule and commits the refreshed output files.
```

### Using the subscription

Add the hosted `clash.yaml` URL as a profile in Clash Verge or Mihomo. Clients will then use the auto-grouped nodes and the FALLBACK group. Refresh the profile in your client to pick up the latest run.

## Project structure

```text
relay-forge/
├── .github/
│   └── workflows/
│       └── update.yml      # GitHub Actions workflow (AI Self-Healing Proxy v7)
├── docs/
│   ├── .nojekyll           # Disables Jekyll processing for GitHub Pages
│   └── clash.yaml          # Published subscription file
├── output/
│   └── clash.yaml          # Generated subscription output
├── generator.py            # Node collection, testing, and config generation
└── README.md
```

## Development

Clone the repository and run the generator to test changes:

```bash
git clone https://github.com/Roijuyy/relay-forge.git
cd relay-forge
python generator.py
git status
```

Check `git diff output/clash.yaml docs/clash.yaml` to review the generated changes before committing.

To run the workflow on your own fork, push your changes to the default branch and let the scheduled run execute, or review `.github/workflows/update.yml` for the trigger configuration.

## Contributing

Contributions are welcome. A typical flow:

```bash
git clone https://github.com/<your-username>/relay-forge.git
cd relay-forge
git checkout -b feature/your-change
# make your changes to generator.py or the workflow
python generator.py
git add .
git commit -m "Describe your change"
git push origin feature/your-change
```

Then open a pull request against `Roijuyy/relay-forge`. Keep changes focused, and describe what you tested and how.

## License

No LICENSE file is present in this repository's file tree, so no license is granted by this README. If you want to use, modify, or redistribute the code, contact the repository owner first. The upstream project's license terms should be checked at its own repository.

## Provenance and credits

This repository mirrors [sunmiao4458/free-proxy-airport](https://github.com/sunmiao4458/free-proxy-airport), a Python project described as a self-healing Clash free subscription generated by GitHub Actions. Credit for the original design, the generator, and the node-source integrations belongs to its author and contributors.

The commit history in this repository has been re-authored to the owner of this repository, Roijuyy. It does not reflect the upstream commit authorship.

## Disclaimer

Free proxy nodes come from public, unvetted sources. They may be unreliable, slow, or unsafe. Do not send sensitive data through them.

Use this project only in compliance with your local laws and regulations and the terms of service of any services you access.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Roijuyy/relay-forge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Roijuyy/relay-forge star, fork and clone history" src="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Roijuyy/relay-forge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Roijuyy/relay-forge sponsor" src="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Roijuyy/relay-forge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
