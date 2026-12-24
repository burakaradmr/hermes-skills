---
name: test-driven-development
description: "Yeni davranış veya hata düzeltmesi için önce başarısız testi yaz, sonra kodu değiştir."
version: 2.0.0
author: Burak Karademir
adapted_from: obra/superpowers
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [testing, tdd, development, quality, red-green-refactor]
    related_skills: [systematic-debugging, requesting-code-review]
---

# Test odaklı geliştirme

Tek bir gözlenebilir davranış seç. Beklenen sonuç belirsizse sözleşmeyi, çağıranları ve mevcut testleri kontrol et. Salt metin düzenlemesine yapay birim testi ekleme.

1. **Kırmızı.** Projenin kendi test çatısını kullan. En küçük gerçek girdiyi ver ve dışarıdan gözlenen sonucu doğrula. İlgili testi çalıştır. Beklenen iddianın başarısız olduğunu gör. Eksik bağımlılık veya sözdizimi hatası bu aşamayı tamamlamaz.
2. **Yeşil.** Davranışı sağlayan en küçük genel çözümü yaz. Testteki örneğe özel sabit döndürme. Aynı komutu tekrar çalıştır.
3. **Sadeleştir.** Tekrarı gider, sınır değerini ve komşu davranışı dene. İlgili test grubunu yeniden çalıştır.

## Test ilk denemede geçerse

Yanlış kod yolunu veya fazla geniş bir taklidi test ediyor olabilirsin. Gerçek çağrı yolunu kontrol et. Kod zaten yazılmışsa mevcut çalışmayı koru. Mümkünse yeni testi düzeltme öncesi sürümün ayrı bir kopyasında çalıştır. Bu mümkün değilse ilk başarısızlığı gözlemlemediğini bildir.

## Örnek

Kural — 500 TL ve üzeri siparişlerde kargo ücretsiz. Mevcut kod yalnız 500 TL üzerini kabul ediyor.

```python
def test_free_shipping_at_threshold():
    assert shipping_fee(500) == 0
```

Önce 500 için eski ücretin döndüğünü gör. Eşik koşulunu düzelt. 499 ve 501 için de mevcut sözleşmeyi koru. Sonuçta önceki hata mesajını, son test komutunu ve geçen/kalan test sayılarını ver.
