# hermes-skills

![Hermes Agent için sekiz Türkçe beceri ve kullanım alanları](docs/kapak.png)

[Hermes Agent](https://hermes-agent.nousresearch.com) için sekiz Türkçe beceri. Her biri belirli bir işte ajanın hangi adımları izleyeceğini ve sonucu nasıl doğrulayacağını anlatan bir `SKILL.md` dosyası.

[Kurulum](#kurulum) · [Beceriler](#beceriler) · [Deneme senaryoları](docs/denemeler.md) · [MIT](LICENSE)

## Kurulum

Önce `hermes skills list` ile aynı adlı bir beceri kurulu mu kontrol et. Ardından istediğin beceriyi seç.

```bash
hermes skills install burakaradmr/hermes-skills/skills/external-second-opinion
```

Başka bir beceri kurmak için komutun sonundaki adı değiştir. Hermes paketi tarar ve varsa `references/` klasörünü de indirir.

Yeni bir sohbette şöyle deneyebilirsin.

> external-second-opinion kullan. Giriş testi tek başına geçiyor ama tüm testleri birlikte çalıştırınca bazen kalıyor. Başka bir geliştiriciye gönderebileceğim kısa bir soru hazırla. Eksik bilgileri işaretle.

Beklenen çıktı, gözlemleri varsayımlardan ayıran ve sorunun kaynağını daraltacak bir deney isteyen kısa bir metin. Bu örnekte dışarıya veri gönderilmez.

## Beceriler

| İhtiyaç | Beceri | Beklenen çıktı |
| --- | --- | --- |
| Hatanın nedenini bulmak | [systematic-debugging](skills/systematic-debugging/SKILL.md) | Tekrar adımları ve olası nedenleri ayıran deney |
| Bir davranışı testle geliştirmek | [test-driven-development](skills/test-driven-development/SKILL.md) | Önce hatayı yakalayan, düzeltmeden sonra geçen test |
| Commit öncesi değişiklikleri incelemek | [requesting-code-review](skills/requesting-code-review/SKILL.md) | Dosya, satır, etki ve doğrulama adımıyla bulgular |
| Bir fikrin uygulanabilirliğini ölçmek | [spike](skills/spike/SKILL.md) | Küçük bir deney, ölçümler ve karar |
| Depodaki kodu saymak | [codebase-inspection](skills/codebase-inspection/SKILL.md) | Dil dağılımı, kod satırları ve sayımın kapsamı |
| Bir ajan veya MCP sunucusu seçmek | [mcp-coding-agent-vetting](skills/mcp-coding-agent-vetting/SKILL.md) | Kaynak koduna dayalı izin ve özellik karşılaştırması |
| Hazır prompt paketini değerlendirmek | [prompt-bundle-review](skills/prompt-bundle-review/SKILL.md) | Tekrarlanan, çelişen ve denemeye değer kurallar |
| İkinci görüş almak | [external-second-opinion](skills/external-second-opinion/SKILL.md) | Paylaşılabilir soru veya gelen yanıt için doğrulama planı |

## Örnek çalışma akışı

Sepete sıfır adet gönderildiğinde ürün tekrar ekleniyor.

1. `systematic-debugging` ile sıfırın hangi adımda bire dönüştüğünü bul.
2. `test-driven-development` ile sıfır ve eksik değer için ayrı testler yazıp hatayı düzelt.
3. `requesting-code-review` ile değişikliğin diğer çağrıları etkileyip etkilemediğini incele.

Beceriler ayrı ayrı kurulabilir. Kod sayımı için [pygount](https://pypi.org/project/pygount/) gerekir. MCP inceleme becerisi Linux için işaretlidir.

## Kaynaklar

Hata ayıklama, test odaklı geliştirme ve kod inceleme akışları [obra/superpowers](https://github.com/obra/superpowers), fizibilite deneyi ise [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) temel alınarak uyarlandı. Kod inceleme becerisinin kaynakları arasında MorAlekss de yer alıyor.
