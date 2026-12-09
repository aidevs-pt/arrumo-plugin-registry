# Contributing

Thank you for helping improve the official Arrumo plugin registry. Bug reports, fixes, translations, documentation and
ideas are all welcome. You can write in English, Spanish or Portuguese.

## Before you start

- **Found a security problem?** Don't open an issue. Follow [SECURITY.md](SECURITY.md).
- **Questions and ideas** go to [Discussions](https://github.com/aidevs-pt/arrumo-video-editor/discussions). **Bugs** go to this repository's
  issues, one per problem.
- **For anything larger than a small fix,** open an issue first so we can agree on the approach
  before you spend time on it.
- Everyone taking part follows our [Code of Conduct](CODE_OF_CONDUCT.md).

## Develop

Install Python 3.12 or later.

```sh
python -m pip install jsonschema==4.19.2
python tools/check_catalog.py catalog.json
python -m unittest discover -s tests
```

## Guidelines

- **Only DEVS AI adds or changes catalog entries and releases.** To propose a new official
  plugin, open an issue with a link to its repository.
- **A plugin release reaches every compatible Arrumo at once.** The stable app and the beta read
  the same catalog, so a release added here is offered to both right away. Test it with the
  current stable version of Arrumo before adding it. A release that needs a newer manifest schema
  is only offered to apps that understand that schema.
- **A release is added only when its package changed.** An Arrumo build finds the release it
  bundles by the package's SHA-256 and stops when two releases of a plugin share one. A change to
  a plugin's tests or workflows alone needs no release.
- **The catalog's format doesn't gain fields.** Installed copies of Arrumo refuse a catalog with
  fields they don't know.
- **Small, focused commits** with [Conventional Commits](https://www.conventionalcommits.org/)
  messages, such as `fix(render): keep the last frame when a clip ends early`.
- **Tests for behaviour changes.** Bug fixes include a test that fails without the fix.
- **Never commit credentials, footage, exports or machine-specific settings.**

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make your change, with tests and documentation.
3. Open a pull request and fill in the template. CI must pass.
4. The first time you contribute, a bot asks you to sign the
   [Contributor License Agreement](CLA.md) by replying with a comment. You sign it once per
   repository.
5. A maintainer reviews the change. We squash-merge, so the pull request title becomes the commit
   message.

## Labels

Maintainers label issues and pull requests so you can find work and see where things stand:

- **Kind:** `bug`, `enhancement`, `documentation`, `refactor`, `tests`, `ci`, `security`,
  `performance`, and `breaking change` for changes to a public contract. `dependencies` marks
  automated dependency updates.
- **Platform:** `platform: windows`, `platform: macos` or `platform: linux` when only one system is
  affected.
- **Status:** `status: stacked` builds on another open pull request, so merge that one first;
  `status: blocked` waits on something outside it; `status: needs maintainer` needs an action only
  a maintainer can take.
- **Getting started:** `good first issue` and `help wanted` mark work that is ready to pick up.

You don't need to label your own pull request. If you think a label applies, say so in the
description.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE) and owned by DEVS.AI UNIPESSOAL LDA. The [CLA](CLA.md) lets DEVS AI distribute your contribution under this
license and under other terms in the future; you keep the copyright to your work.
