# RUKUS

<p align="center">
  <img src="assets/icon.png" width="112" alt="RUKUS app icon" />
</p>

<p align="center">
  <strong>MAKE NOISE. MAKE MOVES.</strong><br />
  A desktop AI agent that helps you get things done.
</p>

<p align="center">
  <a href="https://github.com/crytonsolo/rukus/actions/workflows/ci.yml"><img alt="Build and test" src="https://github.com/crytonsolo/rukus/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-c6ff36?labelColor=101010"></a>
</p>

RUKUS brings voice and text AI assistance to your desktop. Ask it to open apps, find controls, point to buttons, click, scroll, type and help move through everyday tasks — while keeping you in control of what it can access and do.

Built for **macOS, Windows and Linux**.

> RUKUS is an independently maintained rebrand and continuation of the open-source [OpenSky](https://github.com/saadkamal/opensky) desktop agent. This repository is being progressively adapted to the RUKUS identity. See [Upstream and credits](#upstream-and-credits).

---

## The RUKUS approach

**Make noise. Make moves.** The product should feel direct, capable and unmistakably RUKUS — without getting in the way of the work.

- **Talk or type.** Use voice or text to give your desktop a task.
- **Get things moving.** Open apps, scroll, type, point to controls and interact with supported desktop elements.
- **Choose your AI.** Connect a supported provider, use your own API key, or connect a compatible local server.
- **Keep control.** Review actions and permissions. Stop an operation whenever you need to.
- **Choose your setup.** Use supported local speech and model options where available, or connect hosted AI services.

Capabilities and provider availability vary by operating system and connection. Read the [product guide](PRODUCT.md) and [security notes](SECURITY.md) before enabling screen or microphone access.

## Get RUKUS

RUKUS-branded release packages are not published yet. Until the first verified RUKUS release is available, build from source using the instructions below. Do not use OpenSky release installers as if they were RUKUS builds.

## Quick start

### Requirements

- macOS, Windows or Linux
- Node.js **22.13 or later**
- npm
- On Linux, the desktop dependencies and permissions described in the [Linux setup guide](docs/linux.md)

### Run from source

```bash
git clone https://github.com/crytonsolo/rukus.git
cd rukus
npm install
npm start
```

For a reproducible dependency install, use `npm ci` when the repository lockfile is in sync with the package manifest.

### Build a package

```bash
npm run pack
npm run dist
```

These commands build for the current platform. Platform signing, packaging dependencies and local model resources may require additional setup. See the platform guides before attempting a distributable build.

## Choose how RUKUS connects

Depending on the platform and the version being run, setup can offer:

| Connection | What it means |
| --- | --- |
| ChatGPT | Sign in with a supported ChatGPT account. |
| Local AI | Run supported model and speech components on your own computer. |
| API key | Connect a supported hosted AI provider using your own key. |
| Compatible server | Connect a local or remote server that exposes a compatible API. |

Provider support, available models, voice modes and billing are specific to each integration. Check the in-app settings and the [connection guide](PRODUCT.md) for current details.

## Privacy and permissions

RUKUS may request access to your microphone, screen, accessibility controls or other operating-system features to provide desktop assistance. Grant only the permissions you need, understand which provider receives each request, and review the action before approving anything consequential.

- [Security and privacy](SECURITY.md)
- [Local models and speech](docs/local.md)
- [Desktop commands](docs/commands.md)
- [Linux permissions and setup](docs/linux.md)

## Project documentation

| Guide | What you'll find |
| --- | --- |
| [Product guide](PRODUCT.md) | Product behaviour and supported workflows |
| [Security](SECURITY.md) | Permissions, data handling and action approval |
| [Commands](docs/commands.md) | Built-in desktop commands |
| [Local AI](docs/local.md) | Local model and speech setup |
| [Linux setup](docs/linux.md) | Linux-specific setup and desktop integration |
| [Browser support](docs/browser.md) | Browser workflow information |
| [Contributing](CONTRIBUTING.md) | Development and contribution guidance |
| [Roadmap](ROADMAP.md) | Project direction and planned work |

Some documentation and screenshots still contain the upstream OpenSky name while the rebrand is in progress. They describe inherited functionality and will be updated as those areas are reviewed. Where a guide conflicts with the current RUKUS application, follow the behaviour of the checked-out version and report the discrepancy.

## Development

Useful commands:

| Command | Purpose |
| --- | --- |
| `npm start` | Start the desktop app |
| `npm test` | Run the Node.js test suite |
| `npm run check` | Check formatting and run tests |
| `npm run pack` | Build an unpacked app |
| `npm run dist` | Build platform distribution packages |
| `npm run smoke` | Run the desktop smoke test |

Some checks and packaging tasks require platform-specific dependencies, local model resources or credentials. Do not commit API keys, tokens, personal data or generated secrets.

## Brand system

RUKUS uses a compact, high-contrast visual system:

| Token | Value | Use |
| --- | --- | --- |
| Acid lime | `#C6FF36` | Primary accent and calls to action |
| Near black | `#101010` | Main background |
| Charcoal | `#202020` | Elevated surfaces |
| Warm off-white | `#F4F1E9` | Primary text and light surfaces |

**Voice:** confident, clear, energetic and human.  
**Tagline:** Make noise. Make moves.

The R/ mark is the primary symbol. Use the full RUKUS wordmark where the product name needs to be explicit. Keep contrast high and avoid adding decorative gradients or visual clutter.

## Upstream and credits

RUKUS is based on [OpenSky](https://github.com/saadkamal/opensky), originally created by Saad Kamal and its contributors. The upstream project provided the desktop-agent foundation and existing implementation.

This repository retains the upstream MIT license and applicable copyright notices. RUKUS branding and modifications do not imply endorsement by the original author. Please read [LICENSE](LICENSE) before using, modifying or redistributing the project.

## Contributing

Bug reports, thoughtful improvements and platform testing are welcome. Before opening a pull request, run the relevant tests and describe the operating system and steps to reproduce any issue.

- [Open an issue](https://github.com/crytonsolo/rukus/issues)
- [Review the contribution guide](CONTRIBUTING.md)

---

<p align="center">
  <strong>RUKUS</strong><br />
  Make noise. Make moves.
</p>
