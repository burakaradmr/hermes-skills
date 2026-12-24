---
name: systematic-debugging
description: "Bir hata, aralıklı test veya gerileme için nedeni tekrarlanabilir kanıtla daralt."
version: 2.0.0
author: Burak Karademir
adapted_from: obra/superpowers
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [debugging, troubleshooting, problem-solving, root-cause, investigation]
    related_skills: [test-driven-development]
---

# Sistematik hata ayıklama

## 1. Hatayı yeniden üret

Beklenen ve gerçekleşen davranışı, sürümü, girdiyi ve en kısa tekrar adımını kaydet. Sorun canlı sistemdeyse önce mevcut kayıtları ve anonim örnekleri kullan. Veri değiştirecek denemeleri izole et.

Aralıklı hatada aynı koşulda sınırlı sayıda tekrar yap. Hata sayısını toplam denemeyle birlikte ver. Saat, rastgelelik, test sırası ve eşzamanlılık gibi etkenleri kaydet.

## 2. İlk sapmayı bul

Başarılı ve başarısız örneği yan yana koy. Girdiyi çağırandan sonuca kadar izle. Arayüz, istek, sunucu ve veri katmanları arasında ilk yanlış değerin görüldüğü sınırı bul. En son değişiklikle zaman ilişkisi tek başına yeterli kanıt sağlamaz.

## 3. Tek değişkeni sınayarak ele

Her denemeden önce varsayımı ve doğruysa görmen gereken sonucu yaz. Bir koşulu değiştir, aynı girdiyi yeniden dene. Sonuç değişmiyorsa varsayımı güncelle.

Örnek — test tek başına geçiyor, tüm pakette kalıyor. Önce A→B ve B→A sıralarını karşılaştır. Sadece A→B bozuluyorsa A'nın bıraktığı saat, ortam veya paylaşılan durumu tek tek izole et.

## 4. Nedeni doğrula

Düzeltme istendiyse hatayı yakalayan bir regresyon testi ekle. En küçük düzeltmeden sonra aynı koşulları ve yakın bir sağlam örneği tekrar dene. Aralıklı hatada önceki deneme sayısını koru. Birkaç başarılı koşu kesin çözüm kanıtı sağlamaz.

Sonucu **gözlem → neden → doğrulama → kalan risk** sırasıyla ver. Tekrar üretemediysen denediklerini ve olasılıkları ayıracak sıradaki ölçümü bildir.
