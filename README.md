# hermes-skills

![Hermes Agent için 12 Türkçe beceri ve kullanım alanları](docs/kapak.png)

[Hermes Agent](https://hermes-agent.nousresearch.com) için 12 Türkçe beceri. Her biri belirli bir işte ajanın hangi adımları izleyeceğini ve sonucu nasıl doğrulayacağını anlatan bir `SKILL.md` dosyası.

[Kurulum](#kurulum) · [Beceriler](#beceriler) · [Deneme senaryoları](docs/denemeler.md) · [MIT](LICENSE)

## Kurulum

Önce `hermes skills list` ile aynı adlı bir beceri kurulu mu kontrol et. Ardından istediğin beceriyi seç.

```bash
hermes skills install burakaradmr/hermes-skills/skills/external-second-opinion
```

Başka bir beceri için komutun sonundaki `external-second-opinion` yerine tablodaki adı yaz. Hermes paketi tarar ve varsa `references/` klasörünü de indirir.

Yeni bir sohbette şöyle deneyebilirsin.

> external-second-opinion kullan. Giriş testi tek başına geçiyor ama tüm testleri birlikte çalıştırınca bazen kalıyor. Başka bir geliştiriciye gönderebileceğim kısa bir soru hazırla. Eksik bilgileri işaretle.

Beklenen çıktı, gözlemleri varsayımlardan ayıran ve sorunun kaynağını daraltacak bir deney isteyen kısa bir metin. Bu örnekte dışarıya veri gönderilmez.

## Beceriler

| İhtiyaç | Beceri | Beklenen çıktı |
| --- | --- | --- |
| İlk sürümün kapsamını seçmek | [mvp-scope](skills/mvp-scope/SKILL.md) | Kullanıcı akışı, ertelenen işler ve kabul koşulları |
| Hatanın nedenini bulmak | [systematic-debugging](skills/systematic-debugging/SKILL.md) | Tekrar adımları ve olası nedenleri ayıran deney |
| Bir davranışı testle geliştirmek | [test-driven-development](skills/test-driven-development/SKILL.md) | Önce hatayı yakalayan, düzeltmeden sonra geçen test |
| Commit öncesi değişiklikleri incelemek | [requesting-code-review](skills/requesting-code-review/SKILL.md) | Dosya, satır, etki ve doğrulama adımıyla bulgular |
| Bir fikrin uygulanabilirliğini ölçmek | [spike](skills/spike/SKILL.md) | Küçük bir deney, ölçümler ve karar |
| Depodaki kodu saymak | [codebase-inspection](skills/codebase-inspection/SKILL.md) | Dil dağılımı, kod satırları ve sayımın kapsamı |
| Bir ajan veya MCP sunucusu seçmek | [mcp-coding-agent-vetting](skills/mcp-coding-agent-vetting/SKILL.md) | Kaynak koduna dayalı izin ve özellik karşılaştırması |
| Hazır prompt paketini değerlendirmek | [prompt-bundle-review](skills/prompt-bundle-review/SKILL.md) | Tekrarlanan, çelişen ve denemeye değer kurallar |
| İkinci görüş almak | [external-second-opinion](skills/external-second-opinion/SKILL.md) | Paylaşılabilir soru veya gelen yanıt için doğrulama planı |
| GitHub sayfasını düzenlemek | [github-repo-polish](skills/github-repo-polish/SKILL.md) | Doğrulanmış kurulum adımları, görseller ve bağlantılar |
| Yayına çıkma kararı vermek | [production-readiness](skills/production-readiness/SKILL.md) | Aday sürümün riskleri, eksik kanıtlar ve yayın kararı |
| Yayını kullanıcı gözünden kontrol etmek | [deployment-verification](skills/deployment-verification/SKILL.md) | Çalışan sürüm, kritik işlem ve hizmet durumu |

## Örnek çalışma akışı

Bir randevu uygulamasının ilk sürümünü hazırladığını düşün. İlgili aşamada şu isteklerden birini kullanabilirsin.

1. `mvp-scope` — “İki günüm var. Müşteri boş saat seçip onay alabilsin. Hangi işleri erteleyebilirim?”
2. `github-repo-polish` — “README’yi ilk kez çalıştıracak biri için düzenle. Kurulumu temiz bir kopyada dene.”
3. `production-readiness` — “Bu sürüm randevu tablosunu değiştiriyor. Yayına çıkmadan önce geri dönüş planını kontrol et.”
4. `deployment-verification` — “Yayın tamamlandı. Beklenen sürümün açıldığını ve boş saatlerin listelendiğini randevu oluşturmadan doğrula.”

Beceriler ayrı ayrı kurulabilir. Kod sayımı için [pygount](https://pypi.org/project/pygount/) gerekir. MCP inceleme becerisi Linux için işaretlidir.

## Kaynaklar

Hata ayıklama, test odaklı geliştirme ve kod inceleme akışları [obra/superpowers](https://github.com/obra/superpowers), fizibilite deneyi ise [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) temel alınarak uyarlandı. Kod inceleme becerisinin kaynakları arasında MorAlekss de yer alıyor.
