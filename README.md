# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for my repositories.

| Preset | Use it as | What it adds |
|---|---|---|
| [`base.json`](base.json) | `github>pscheid92/renovate-config:base` | `config:recommended`, schedules in Europe/Berlin time, pull requests assigned to pscheid92 |
| [`default.json`](default.json) | `github>pscheid92/renovate-config` | `base`, GitHub Actions pinned to commits, a weekly schedule, all non-major updates in one pull request |
| [`go-library.json`](go-library.json) | `github>pscheid92/renovate-config:go-library` | `default`, no updates of the `go` directive, updates for `go run …@vX.Y.Z` tools and `GOLANGCI_LINT_VERSION` |
| [`automerge.json`](automerge.json) | `github>pscheid92/renovate-config:automerge`, next to one of the others | Renovate merges non-major updates itself once the checks pass; only for repositories with good pull request CI where merging deploys nothing |

A repository's `renovate.json` extends one of them and adds only what is its own:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>pscheid92/renovate-config"]
}
```

To drop one part, name it in `ignorePresets`, for example `"ignorePresets": ["group:allNonMajor"]`.

## Changing a preset

A change to `main` reaches every repository at its next Renovate run, without a pull request there. The
[validate workflow](.github/workflows/validate.yml) checks the presets on every push and pull request; open a pull
request rather than pushing to `main`.
