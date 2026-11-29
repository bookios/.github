# .github

> Общая ДНК всех репозиториев Bookios: шаблоны issue и PR, руководство для участников и переиспользуемые CI-процессы.

[English](README.en.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md)

## Что это

Особый репозиторий организации на GitHub. Файлы отсюда действуют во всех репозиториях `bookios`, где нет своих. **Этот репозиторий публичный**: ничего внутреннего или секретного сюда не кладём.

## Что внутри

Планируемая структура:

```
.github/ISSUE_TEMPLATE/       сообщение об ошибке, запрос функции
.github/pull_request_template.md
.github/workflows/            переиспользуемые процессы: сборка образа ARM64 → ECR,
                              план OpenTofu комментарием в PR, линт и тесты
CONTRIBUTING.md               ветки, коммиты, ревью
profile/README.md             публичное лицо github.com/bookios
```

## Правила этого репозитория

- Процессы входят в AWS через роли OIDC, никогда через сохранённые ключи.
- Изменения здесь влияют на все репозитории: делайте их небольшими и предупреждайте команду.

## Как мы работаем

- `main` защищена: любое изменение проходит через pull request с 1 одобрением, подписанные коммиты и squash merge.
- Имена веток: `feat/…`, `fix/…`, `docs/…`, `chore/…`.
- Сообщения коммитов: коротко, в повелительном наклонении, на английском (`Add dev VPC`, `Fix NAT route`).
- **Никаких секретов в Git.** Личные пароли хранятся в Bitwarden, секреты сервисов — в OpenBao.
- Внутренние инструменты доступны только через VPN (`gate.bookios.com`), вход — через Keycloak.

## Связанные репозитории

- [`fundamentum`](https://github.com/bookios/fundamentum): инфраструктура (OpenTofu)
- [`fabrica`](https://github.com/bookios/fabrica): настройка серверов (Ansible)
- [`gubernator`](https://github.com/bookios/gubernator): развёртывания (Argo CD)
- [`formae`](https://github.com/bookios/formae): Helm-чарты
- [`cor`](https://github.com/bookios/cor): бэкенд: API spine и воркеры
- [`fenestra`](https://github.com/bookios/fenestra): веб-сайт
- [`tabularium`](https://github.com/bookios/tabularium): бэк-офис
- [`auris`](https://github.com/bookios/auris): мобильное приложение
- [`codex`](https://github.com/bookios/codex): ранбуки и решения

## Статус

Пусто.
