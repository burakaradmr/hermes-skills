# hermes-skills

Hermes Agent'ı kendi sunucumda 7/24 çalıştırırken biriken beceriler.

Bunlar demo değil. Her biri gerçek işte kullanıldı; gece yarısı bir şey kırıldıktan sonra ortaya çıkan tuzaklar, işe yaramayınca atılan adımlar ve sonunda çalışan hâliyle kaldı. `SKILL.md` okuyan her harness'ta çalışır — [Hermes Agent](https://hermes-agent.nousresearch.com) için yazıldı.

## Kurulum

```bash
git clone https://github.com/burakaradmr/hermes-skills.git
cp -r hermes-skills/skills/* ~/.hermes/skills/
```

Tek beceri için klasörü `references/` ile birlikte kopyala:

```bash
cp -r hermes-skills/skills/systematic-debugging ~/.hermes/skills/
```

Profil kullanıyorsan hedef `~/.hermes/profiles/<profil>/skills/`. Kopyaladıktan sonra yeni sohbet aç ya da Hermes'i yeniden başlat.

## Beceriler

### Hata ayıklama ve kod kalitesi

| Beceri | Ne yapar |
|---|---|
| **[systematic-debugging](skills/systematic-debugging)** | 4 aşamalı kök neden takibi. Rastgele yama yok: mekanizmayı anla, hipotezi kanıtla, düzeltmeyi sonra yap. |
| **[test-driven-development](skills/test-driven-development)** | RED-GREEN-REFACTOR. Test önce yazılır, kırmızı görülmeden kod yazılmaz. |
| **[requesting-code-review](skills/requesting-code-review)** | Commit öncesi tek geçiş: sır taraması, kalite kapıları, statik kontroller, gerekirse otomatik düzeltme. |
| **[spike](skills/spike)** | Fikri üretime bağlamadan önce atılabilir deneyle doğrula; ölç, karar ver, deneyi at. |

### Kod tabanı ve araç değerlendirme

| Beceri | Ne yapar |
|---|---|
| **[codebase-inspection](skills/codebase-inspection)** | pygount ile dil, satır ve oran envanteri — büyük repoya ilk bakış. |
| **[mcp-coding-agent-vetting](skills/mcp-coding-agent-vetting)** | Açık kaynak kodlama ajanı / MCP sunucusu değerlendirme: güvenlik, token saklama, bağlam maliyeti, puan tablosu. |

### Agent operasyonu

| Beceri | Ne yapar |
|---|---|
| **[prompt-bundle-review](skills/prompt-bundle-review)** | Yapıştırılan prompt paketini kurmadan önce sahiplenme: çelişkiler, gizli maliyet, güvenlik. |
| **[external-second-opinion](skills/external-second-opinion)** | Tıkanınca kopyala-yapıştır hazır soru bloğu — dış modele bağlamı ve kanıtı tek seferde ver. |

## Gereksinimler

Çoğu sadece Markdown talimatı; ek bağımlılık istemez. `codebase-inspection` için `pygount` gerekir:

```bash
pip install pygount
```

## Notlar

- `description` alanları 60 karakteri geçmez; Hermes araç listesinde görünen tetikleyici cümle budur, uzatınca eşleşme bozulur.
- Bir beceriyi kopyalarken yanındaki `references/` klasörünü atlama — asıl ayrıntı ve kontrol listeleri orada.
- Beceriler birbirini tamamlar: `systematic-debugging` → `test-driven-development` → `requesting-code-review` aynı iş akışının parçalarıdır; teker teker değil, birlikte kullanıldığında işe yarar.

## Lisans

MIT — bkz. [LICENSE](LICENSE). Kullan, fork'la, geliştir.

Bazı akışlar MIT lisanslı [obra/superpowers](https://github.com/obra/superpowers) (`systematic-debugging`, `test-driven-development`, `requesting-code-review`) ve [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) (`spike`) projelerinden uyarlanmıştır.
