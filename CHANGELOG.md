# Changelog

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/);
версии следуют [Semantic Versioning](https://semver.org/lang/ru/).

## [v1.0.1] — 2026-12-05

### Исправлено

- внутренние `uses:` в reusable workflow закреплены по полному commit SHA:
  `actions/checkout`, `astral-sh/setup-uv`, `aquasecurity/trivy-action`;
- образ Gitleaks закреплён по `@sha256` digest.

### Добавлено

- `workflow-ref` по умолчанию — `v1.0.1`; версия workflow и версия
  gate-скриптов совпадают;
- шаг `render_reports.py` формирует human-readable отчёт в артефакте
  `security-reports-<run_id>`.

### Изменено

- Dependabot обновляет actions раз в месяц и группирует их в один PR.

### Совместимость

Вызывающий репозиторий должен передавать в `uses` и `workflow-ref` один и тот
же commit SHA (для production) или один и тот же тег. Смешивание версий
приводит к несовпадению workflow и `release_gate.py` и обнаруживается
fail-closed.

## [v1.0.0] — 2026-11-28

### Добавлено

- первый перенос security pipeline из `devsecops-baseline`;
- `workflow_call` с входами `workflow-repository`, `workflow-ref`,
  `python-version`, `app-path`, `dockerfile`, `severity-threshold`,
  `waivers-file`;
- Bandit, Semgrep, pip-audit, Checkov, Gitleaks, Docker build, Trivy, Syft SBOM;
- `release_gate.py` с waivers и fail-closed политикой;
- `check_pinning.py` и workflow `Pinning`.

### Известные ограничения

- внутренние actions использовали mutable-теги; исправлено в `v1.0.1`.
