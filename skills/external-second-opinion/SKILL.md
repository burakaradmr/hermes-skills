---
name: external-second-opinion
description: "Takıldığında dış görüş için paylaşılabilir bir soru hazırla veya gelen cevabı doğrula."
version: 2.0.0
author: Burak Karademir
license: MIT
metadata:
  hermes:
    tags: [debugging, handoff, second-opinion, research]
    related_skills: [systematic-debugging]
---

# İkinci görüş

Kullanıcı bir soru taslağı istiyorsa yalnızca kopyalanabilir metni hazırla. Başka bir hizmete gönderim, ücretli çağrı veya tüm depoya erişim için kullanıcının verdiği yetkiyi aşma.

## Soruyu hazırla

Çelişkiyi tek cümlede ifade et. Yalnız gerekli veriyi seç. Anahtarları, kişisel verileri, müşteri adlarını, özel adresleri ve ilgisiz kayıtları çıkar. Gerekirse aynı hatayı gösteren sentetik örnek oluştur. Özel veriyi ayıramıyorsan yerel incelemeyle sınırlı kal.

```text
Amaç ve kısıtlar —
En küçük tekrar adımı ve ortam —
Beklenen / gözlenen —
Denenenler ve sonuçları —
Hangi iki açıklama olası? Bunları ayıran en ucuz testi ve her durumda
beklenen gözlemi yaz. Eksik bilgiyi belirt.
```

## Cevabı değerlendir

Her önemli iddiayı kaynak, ölçüm veya izole bir deneyle sınamaya çalış. Önerilen komutları otomatik çalıştırma. Eski bir sürüm için verilen yanıtı güncel koda uygulamadan önce sürüm farkını kontrol et.

Kod incelemesinde [kanıt tablosunu](references/full-source-audit-recipe.md) kullan. Doğrulanan, çürütülen ve açık kalan iddiaları ayır. Son kararı değiştiren kanıtı öne çıkar.
