# .github

> Her Bookios reposunun ortak DNA'sı: issue ve PR şablonları, katkı rehberi ve yeniden kullanılabilir CI iş akışları.

[English](README.en.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md)

## Nedir

GitHub'ın özel organizasyon reposu. Buradaki dosyalar, kendine ait dosyası olmayan her `bookios` reposunda geçerlidir. **Bu repo public'tir**: buraya iç veya gizli hiçbir şey girmez.

## İçinde neler var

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

## Bu reponun kuralları

- İş akışları AWS'ye OIDC rolleriyle girer, asla kayıtlı anahtarlarla değil.
- Buradaki değişiklikler her repoyu etkiler: küçük tutun ve duyurun.

## Nasıl çalışıyoruz

- `main` korumalıdır: her değişiklik 1 onaylı pull request ile, imzalı commit'lerle ve squash merge ile gelir.
- Branch adları: `feat/…`, `fix/…`, `docs/…`, `chore/…`.
- Commit mesajları: kısa, emir kipinde ve İngilizce (`Add dev VPC`, `Fix NAT route`).
- **Git'e asla gizli bilgi (secret) girmez.** Kişisel şifreler Bitwarden'da, servis şifreleri AWS Secrets Manager'da durur.
- İç araçlara yalnızca VPN (`gate.bookios.com`) üzerinden erişilir.

## İlgili repolar

- [`fundamentum`](https://github.com/bookios/fundamentum): altyapı (OpenTofu)
- [`fabrica`](https://github.com/bookios/fabrica): sunucu yapılandırması (Ansible)
- [`gubernator`](https://github.com/bookios/gubernator): dağıtımlar (Argo CD)
- [`formae`](https://github.com/bookios/formae): Helm chart'ları
- [`cor`](https://github.com/bookios/cor): backend: spine API ve worker'lar
- [`fenestra`](https://github.com/bookios/fenestra): web sitesi
- [`tabularium`](https://github.com/bookios/tabularium): backoffice
- [`auris`](https://github.com/bookios/auris): mobil uygulama
- [`codex`](https://github.com/bookios/codex): runbook'lar ve kararlar

## Durum

Workflow'lar, PR şablonu, katkı rehberi, profil ve Dependabot hazır.
