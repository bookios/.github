# .github

> Общая ДНК всех репозиториев Bookios: шаблоны issue и PR, руководство для участников и переиспользуемые CI-процессы.

[English](README.en.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md)

## Что это

Особый репозиторий организации на GitHub. Файлы отсюда действуют во всех репозиториях `bookios`, где нет своих. **Этот репозиторий публичный**: ничего внутреннего или секретного сюда не кладём.

## Что внутри

```
.github/workflows/build-image.yml   reusable: build ARM64 image, push to ECR through OIDC, then scan it
                                    (Trivy pinned by commit; secret or fixable critical CVE fails)
.github/workflows/tofu-check.yml    reusable: tofu fmt + validate on pull requests
.github/workflows/security-scan.yml reusable: Trivy scan for secrets, vulnerable dependencies
                                    (fails) and misconfigurations (report); every repo calls it
                                    from its own security.yml on PRs, main and every Monday
.github/dependabot.yml              weekly updates for the actions used here
.github/pull_request_template.md
CONTRIBUTING.md                     branches, commits, reviews
profile/README.md                   the public face of github.com/bookios
```

## Правила этого репозитория

- Процессы входят в AWS через роли OIDC, никогда через сохранённые ключи.
- Изменения здесь влияют на все репозитории: делайте их небольшими и предупреждайте команду.

## Как мы работаем

- `main` защищена: любое изменение проходит через pull request с 1 одобрением, подписанные коммиты и squash merge.
- Имена веток: `feat/…`, `fix/…`, `docs/…`, `chore/…`.
- Сообщения коммитов: коротко, в повелительном наклонении, на английском (`Add dev VPC`, `Fix NAT route`).
- **Никаких секретов в Git.** Личные пароли хранятся в Bitwarden, секреты сервисов — в AWS Secrets Manager.
- Внутренние инструменты доступны только через VPN (`gate.bookios.com`).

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

Workflow, шаблон PR, руководство, профиль и Dependabot готовы.
