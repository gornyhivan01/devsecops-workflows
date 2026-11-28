# Ruleset и review

Документ фиксирует правила ветки `main` для `devsecops-workflows`.

## Текущий режим: учебная сдача

| Настройка | Значение |
|---|---|
| Изменения только через PR | да |
| Required approvals | **0** |
| Require review from Code Owners | включено, но review не блокирует merge |
| Required status check | `Pinning` |
| Linear history | да |
| Force-push / delete branch | запрещены |
| Bypass actors | нет |

`approvals=0` — осознанное исключение на период сдачи: автор изменений один,
GitHub не позволяет одобрить собственный PR, второй ревьювер недоступен
постоянно. Риск: изменение в reusable workflow может ослабить gate у
потребителей. Компенсация: PR-only, `Pinning`, Code Owners, линейная история,
запрет force-push, Dependabot и pinning по SHA.

Владелец исключения: `@gornyhivan01`. Пересмотр: перед production-использованием
или при появлении доступного ревьювера.

## Production-режим

Перед использованием workflow в production:

| Настройка | Значение |
|---|---|
| Required approvals | **1** |
| Require review from Code Owners | **обязательно** |
| Dismiss stale approvals | да |
| Require conversation resolution | да |
| Required status checks | `Pinning`, плюс проверки вызывающего сервиса |
| Linear history | да |
| Force-push / delete branch | запрещены |
| Bypass actors | нет |

После включения `approvals=1` автор PR не может смержить его без второго
участника. Это ожидаемая цена контроля.

## Как включить

1. Добавить `@reSSSno` в **Settings → Collaborators and teams** с ролью
   **Write**: Code Owners должны иметь доступ для review.
2. Открыть **Settings → Rules → Rulesets → New branch ruleset**.
3. Target: `main`.
4. Включить:
   - Require a pull request before merging;
   - Required approvals: `0` сейчас, `1` перед production;
   - Require review from Code Owners;
   - Require status checks to pass: `Pinning`;
   - Require linear history;
   - Block force pushes;
   - Restrict deletions.
5. Сохранить ruleset и проверить на тестовом PR.

## Теги

- Теги `v*` создаются только maintainers.
- Релизный тег ставится на commit из `main`.
- Потребители закрепляют `uses:` и `workflow-ref` по commit SHA, а не по тегу.

## Исключения

Любое снижение `approvals` или отключение правила оформляется отдельным
решением с owner, причиной и сроком. Молчаливого bypass нет.

## Ссылки

- [CODEOWNERS](../.github/CODEOWNERS)
- [SECURITY.md](../SECURITY.md)
- [README.md](../README.md)
