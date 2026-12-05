# devsecops-workflows

Переиспользуемый security pipeline для Python-сервисов: SAST, SCA, secret scan,
container scan, SBOM и fail-closed release gate с waivers.

## Быстрый старт

В вызывающем репозитории:

```yaml
name: Security

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  security:
    uses: gornyhivan01/devsecops-workflows/.github/workflows/reusable-security.yml@v1.0.1
    with:
      python-version: "3.12"
      app-path: app
      dockerfile: Dockerfile
      waivers-file: security-waivers.yaml
```

Для production закрепите `uses` и `workflow-ref` по одному и тому же commit SHA,
а не по тегу: иначе workflow и `release_gate.py` окажутся разных версий.

## Входы

| Input | По умолчанию | Назначение |
|---|---|---|
| `workflow-repository` | `gornyhivan01/devsecops-workflows` | репозиторий с gate и конфигом |
| `workflow-ref` | `v1.0.1` | ref этого репозитория |
| `python-version` | `3.12` | версия Python |
| `app-path` | `app` | путь к пакету приложения |
| `dockerfile` | `Dockerfile` | путь к Dockerfile |
| `severity-threshold` | `CRITICAL,HIGH` | severity для Trivy |
| `waivers-file` | `security-waivers.yaml` | waivers вызывающего репозитория |

## Что должно быть у вызывающего сервиса

- `uv.lock` и `pyproject.toml`;
- пакет `app/` или другой `app-path`;
- `Dockerfile`;
- `security-waivers.yaml` — политика исключений принадлежит сервису.

## Что делает workflow

1. Checkout вызывающего репозитория.
2. Checkout этого репозитория для `release_gate.py` и `.gitleaks.toml`.
3. Bandit, Semgrep, pip-audit, Checkov, Gitleaks.
4. Docker build, Trivy, Syft SBOM (CycloneDX и SPDX).
5. `security/release_gate.py` — fail-closed gate с waivers.
6. Артефакт `security-reports-<run_id>` на 14 дней.

## Waivers

Waiver действителен только с `owner`, `reason` и будущим `expires_at`.
Просроченный waiver ломает gate. Пример:

```yaml
waivers:
  - id: CVE-2099-0001
    scanner: trivy
    packages: [demo]
    owner: gornyhivan01
    reason: demo only
    expires_at: 2027-02-28
```

## Pinning и обновления

- actions закреплены по полному commit SHA;
- Docker-образы (в вызывающих репозиториях) — по `@sha256` digest;
- `.github/dependabot.yml` обновляет actions раз в месяц одним сгруппированным
  PR;
- `.github/workflows/pinning.yml` запускает `security/check_pinning.py` и
  блокирует возврат тегов.

## Governance

- [CODEOWNERS](.github/CODEOWNERS) — владельцы workflow и security-кода;
  сейчас только `@gornyhivan01`, `@reSSSno` — после выдачи Write;
- [SECURITY.md](SECURITY.md) — как сообщить об уязвимости;
- [docs/ruleset.md](docs/ruleset.md) — правила `main`, review и теги.

На период сдачи `Required approvals=0`; Code Owners review запрашивается, но
не блокирует merge. Перед production включается `approvals=1` и обязательный
Code Owners review. Это зафиксировано в [docs/ruleset.md](docs/ruleset.md).

## Ограничения

- workflow рассчитан на Python-сервис с `uv.lock` и Dockerfile;
- ожидается layout в корне репозитория;
- если этот репозиторий private, вызывающему нужен доступ через токен или
  GitHub App;
- release/GHCR/Cosign в этот workflow не входят — это отдельный release pipeline.

## Проверка gate локально

```bash
uv run --no-project --with pyyaml \
  python security/release_gate.py reports \
  --waivers security-waivers.yaml
```

## Версии

- `v1.0.1` — внутренние actions закреплены по commit SHA, Gitleaks — по digest,
  добавлен `render_reports.py`, `workflow-ref` по умолчанию — `v1.0.1`.
- `v1.0.0` — первый перенос из `devsecops-baseline`; внутренние actions
  использовали mutable-теги, поэтому версия не рекомендуется для production.

История изменений — [CHANGELOG.md](CHANGELOG.md).
