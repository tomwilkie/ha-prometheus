# Repository purpose

`ha-prometheus` is a fork of Home Assistant core's built-in Prometheus integration, packaged as a
HACS custom integration with the same `prometheus` domain, so that it replaces the built-in one.
It exists to carry changes before core releases them. [README.md](README.md) is the user
documentation and lists what the fork adds.

# Layout

| Path | Contents |
|---|---|
| `custom_components/prometheus/__init__.py` | The integration, as core wrote it, plus the fork's changes |
| `custom_components/prometheus/manifest.json` | The custom integration's manifest, including the release version |
| `custom_components/prometheus/README.md` | Core's metric naming guidelines, which the fork follows |
| `custom_components/prometheus/brand/` | The icon and logo from `home-assistant/brands`, which HACS and hassfest look for in a custom integration |
| `tests/test_init.py` | Core's tests, pointed at `custom_components.prometheus`, plus tests of the fork's changes |
| `hacs.json` | HACS metadata, including the minimum Home Assistant version |
| `.github/workflows/` | `ci.yml` (ruff and pytest), `validate.yml` (hassfest and the HACS action), `pr-title.yml` (Conventional Commit titles), `release.yml` (release-please) |
| `release-please-config.json`, `.release-please-manifest.json` | release-please settings, and the last released version |
| `CHANGELOG.md` | Written by release-please. Don't edit it by hand |

# Design rules

- **Change core's code as little as possible.** Upstream changes merge cleanly only while the
  code stays as core wrote it. Don't reformat it or fix its lint, and keep the fork's changes
  small enough to send to core as a pull request.
- **Follow core's metric guidelines** in `custom_components/prometheus/README.md`. An enum is one
  series per value, with the value in a label, `1` for the current value and `0` for the others,
  through `_enum_metric`.
- **Track the Home Assistant release.** The code, `hacs.json` and the `pytest-homeassistant` pin
  all name the same core release, because the code uses core APIs that change between releases.

# Sync from core

The history was extracted from `home-assistant/core` with `git filter-repo`, which rewrites
deterministically, so running the same command on a later core release reproduces the shared
history with the same commit IDs and adds the new commits on top:

```sh
git clone --single-branch --branch CORE_TAG --no-tags https://github.com/home-assistant/core.git core
cd core
uvx git-filter-repo --force \
  --path homeassistant/components/prometheus.py --path homeassistant/components/prometheus/ \
  --path tests/components/test_prometheus.py --path tests/components/prometheus/ --path LICENSE.md \
  --path-rename homeassistant/components/prometheus.py:custom_components/prometheus/__init__.py \
  --path-rename homeassistant/components/prometheus/:custom_components/prometheus/ \
  --path-rename tests/components/test_prometheus.py:tests/test_init.py \
  --path-rename tests/components/prometheus/:tests/
```

Replace `CORE_TAG` with the release, for example `2026.12.2`. Then, in a branch of this repo,
fetch the result's `HEAD` and merge it. Expect conflicts in `manifest.json`, where core's keys
give way to the custom integration's, in the test module's imports, and in `LICENSE.md`, which is
`LICENSE` here. Bump `pytest-homeassistant` in `requirements_test.txt` and `homeassistant` in
`hacs.json` to the same release. When core ships one of the fork's changes, drop the fork's copy.

# Development

Use `uv` with Python 3.14, the version Home Assistant requires:

```sh
uv venv -p 3.14
uv pip install -r requirements_test.txt
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

Run all four before you commit, because CI runs the same ones. The tests use
`pytest-homeassistant`, core's own test helpers, published to PyPI for each release. Its
`bluetooth` extra pins the Bluetooth library that its fixtures patch.

To try a change on a real instance, copy `custom_components/prometheus/` into the instance's
`/config/custom_components/` and restart Home Assistant.

# Releases

HACS offers users the GitHub releases, and release-please makes them. Don't bump `version` in
`manifest.json` or push tags by hand.

1. A pull request titled `fix: …` or `feat: …` merges into `main`.
2. `release.yml` opens or updates the release pull request, which bumps `version` in
   `manifest.json` and `.release-please-manifest.json` and adds to `CHANGELOG.md`. It merges
   itself once its checks pass.
3. On that merge, `release.yml` tags `v<version>` and publishes the GitHub release.

Titles typed `chore`, `ci`, `docs`, `test`, `build` or `refactor` don't release, and Renovate types
its updates `chore(deps)`.

# Dependencies

- `prometheus-client` is pinned in Home Assistant's package constraints, so the manifest asks for a
  minimum version rather than a pin, as hassfest requires, and Home Assistant's pin decides the
  installed version. `requirements_test.txt` pins the same version, because the
  `pytest-homeassistant` package doesn't install it. Keep both at core's pin for the release the
  code tracks.

# Git workflow

`main` is protected, so every change goes through a pull request, which is squash-merged with
its title as the commit message. Titles are Conventional Commits, `<type>(<area>): <lowercase
summary>`. The type decides whether the change is released (see Releases), and `pr-title.yml`
rejects any other form.

This repo is public. Before every commit, check the change for credentials, home addresses,
public IP addresses and real entity IDs. Test data uses made-up entities.
