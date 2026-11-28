# Security Policy

## Поддерживаемые версии

| Версия | Поддержка |
|---|---|
| `v1.x` | да |
| более ранние | нет |

## Как сообщить об уязвимости

**Не открывайте публичный issue.** Используйте приватный канал:

1. GitHub → вкладка **Security** → **Advisories** → **Report a vulnerability**.
2. Либо напишите maintainer напрямую через GitHub.

В сообщении укажите:

- версию или commit SHA;
- шаги воспроизведения;
- влияние и затронутый компонент;
- PoC, если его безопасно приложить.

Не присылайте реальные секреты, токены, пароли и PII. Для демонстрации
используйте синтетические данные.

## Что мы делаем

| Шаг | Срок (best effort) |
|---|---|
| Подтверждение получения | 3 рабочих дня |
| Первичная оценка и severity | 7 рабочих дней |
| Исправление/митигация High/Critical | 30 дней |
| Публичное раскрытие | после исправления и согласования |

## Область

В scope:

- reusable workflow `.github/workflows/reusable-security.yml`;
- `security/release_gate.py`;
- `security/check_pinning.py`;
- `.gitleaks.toml`;
- правила pinning и waivers.

Вне scope: инфраструктура GitHub, сторонние actions, Docker Hub/GHCR,
PyPI и социальная инженерия.

## Safe harbor

Исследования против собственного развёртывания и синтетических данных
приветствуются. Не атакуйте чужие системы и не создавайте нагрузку на публичные
сервисы.

## Ссылки

- [README.md](README.md)
- [docs/ruleset.md](docs/ruleset.md)
- [baseline security policy](https://github.com/gornyhivan01/devsecops-baseline/blob/main/SECURITY.md)
