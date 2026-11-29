# .github

> Her Bookios reposunun ortak DNA'sı: issue ve PR şablonları, katkı rehberi ve yeniden kullanılabilir CI iş akışları.

[English](README.en.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md)

## Nedir

GitHub'ın özel organizasyon reposu. Buradaki dosyalar, kendine ait dosyası olmayan her `bookios` reposunda geçerlidir. **Bu repo public'tir**: buraya iç veya gizli hiçbir şey girmez.

## İçinde neler var

Planlanan yapı:

```
.github/ISSUE_TEMPLATE/       hata bildirimi, özellik isteği
.github/pull_request_template.md
.github/workflows/            yeniden kullanılabilir iş akışları: ARM64 image derle → ECR,
                              OpenTofu planını PR yorumu olarak yaz, lint ve testler
CONTRIBUTING.md               branch'ler, commit'ler, review'lar
profile/README.md             github.com/bookios'un public yüzü
```

## Bu reponun kuralları

- İş akışları AWS'ye OIDC rolleriyle girer, asla kayıtlı anahtarlarla değil.
- Buradaki değişiklikler her repoyu etkiler: küçük tutun ve duyurun.

## Nasıl çalışıyoruz

- `main` korumalıdır: her değişiklik 1 onaylı pull request ile, imzalı commit'lerle ve squash merge ile gelir.
- Branch adları: `feat/…`, `fix/…`, `docs/…`, `chore/…`.
- Commit mesajları: kısa, emir kipinde ve İngilizce (`Add dev VPC`, `Fix NAT route`).
- **Git'e asla gizli bilgi (secret) girmez.** Kişisel şifreler Bitwarden'da, makine şifreleri OpenBao'da durur.
- İç araçlara yalnızca VPN (`gate.bookios.com`) üzerinden erişilir ve Keycloak ile giriş yapılır.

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

Boş.
