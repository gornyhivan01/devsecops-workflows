# Ruleset и review

Документ фиксирует правила ветки `main` для `devsecops-workflows`.

## Текущий режим: учебная сдача

| Настройка | Значение |
|---|---|
| Изменения только через PR | да |
| Required approvals | **0** |
| Require review from Code Owners | **выключено** (иначе review может блокировать merge) |
| Required status check | `Pinning` |
| Linear history | **нет** (merge-коммиты разрешены) |
| Force-push / delete branch | запрещены |
| Bypass actors | нет |

`approvals=0` — осознанное исключение на период сдачи: автор изменений один,
GitHub не позволяет одобрить собственный PR, второй ревьювер недоступен
постоянно. Риск: изменение в reusable workflow может ослабить gate у
потребителей. Компенсация: PR-only, `Pinning`, CODEOWNERS только с
`@gornyhivan01`, запрет force-push, Dependabot и pinning по SHA. Merge-коммиты
разрешены: они сохраняют SHA релизного коммита, на который указывает тег `v*`.

Важно: `Require review from Code Owners` — отдельное требование. Если включить
его при `approvals=0`, GitHub всё равно может потребовать approval от code owner.
Поэтому до сдачи этот пункт выключен.

Сейчас CODEOWNERS содержит только `@gornyhivan01`: GitHub отклоняет
`@reSSSno`, пока у него нет Write. После выдачи Write и принятия приглашения
добавь его обратно во все строки CODEOWNERS.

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
| Linear history | **нет** (merge-коммиты разрешены) |
| Force-push / delete branch | запрещены |
| Bypass actors | нет |

После включения `approvals=1` автор PR не может смержить его без второго
участника. Это ожидаемая цена контроля.

## Как включить

1. Для production добавить `@reSSSno` в
   **Settings → Collaborators and teams** с ролью **Write** и вернуть его в
   `.github/CODEOWNERS`. Сейчас CODEOWNERS содержит только `@gornyhivan01`.
2. Открыть **Settings → Rules → Rulesets → New branch ruleset**.
3. Target: `main`.
4. Включить:
   - Require a pull request before merging;
   - Required approvals: `0` сейчас, `1` перед production;
   - Require review from Code Owners: **выключено** сейчас, включить перед production;
   - Require status checks to pass: `Pinning`;
   - Block force pushes;
   - Restrict deletions.
5. **Не включать** `Require linear history`: политика допускает
   merge-коммиты. Если правило уже включено, выключить его в
   **Rulesets → `main` → Edit**.
6. Сохранить ruleset и проверить на тестовом PR.

## Теги

- Теги `v*` создаются только maintainers.
- Релизный тег ставится на commit из `main`.
- Потребители закрепляют `uses:` и `workflow-ref` по commit SHA, а не по тегу.

## История изменений

- **2026-12-05.** Разрешены merge-коммиты, правило `Require linear history`
  убрано из политики. Причина: тег `v1.0.1` указывает на коммит релизной
  ветки `1139bbf`, который после merge входит в `main`; squash переписывает
  SHA и усложняет сверку тега, `uses:` и `workflow-ref`. Владелец:
  `@gornyhivan01`. Пересмотр: при изменении стратегии merge. Отключение
  правила в GitHub — ручной шаг в **Rulesets → `main` → Edit**.

## Исключения

Любое снижение `approvals` или отключение правила оформляется отдельным
решением с owner, причиной и сроком. Молчаливого bypass нет.

## Ссылки

- [CODEOWNERS](../.github/CODEOWNERS)
- [SECURITY.md](../SECURITY.md)
- [README.md](../README.md)
