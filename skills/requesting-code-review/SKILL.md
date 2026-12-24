---
name: requesting-code-review
description: "Commit veya PR öncesi değişiklikleri incele, somut hataları ve eksik testleri bildir."
version: 3.0.0
author: Burak Karademir
adapted_from: obra/superpowers + MorAlekss
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [code-review, security, verification, quality, pre-commit]
    related_skills: [test-driven-development, systematic-debugging]
---

# Değişiklik incelemesi

Önce istenen kapsamı belirle. Yalnız inceleme istendiyse dosyaları değiştirme, commit veya yayın yapma.

1. Yerel iş için `git status --short`, `git diff` ve `git diff --cached` çıktılarını ayır. Yeni dosyalar diff'te görünmeyebilir. Sadece commit'e girecek içeriğe bakıyorsan indeksi esas al. PR için hedef dalı doğrula ve ortak atadan itibaren üç noktalı diff kullan.
2. Değişikliğin amaçladığı davranışı bir cümleyle yaz. Değişen fonksiyonun çağıranlarını, ilgili testleri ve hata yolunu oku. Yapılandırma ve bağımlılık değişikliklerini de incele.
3. En riskli varsayımı çürütmeye çalış. Yetki hangi noktada denetleniyor? Boş girdi, tekrarlanan istek veya yarım kalan işlem hangi durumda yanlış sonuç verir? Gizli değer görürsen içeriğini aktarmadan yerini bildir.
4. Projedeki test komutunu doğrula. Güvenilir yerel ortamda önce ilgili testi çalıştır. Ortak sözleşme değiştiyse kapsamı genişlet. Test önceden de başarısız olabilir. Mümkünse aynı girdiyi temiz tabanda karşılaştır. Çalıştırmadığın testi belirt.

## Çıktı

Bulguları etkisine göre sırala. Her biri için dosya ve satır, tetikleyici girdi, gözlenen sonuç, beklenen sonuç ve en küçük doğrulama testini ver. Kanıtlanmamış şüpheleri ayrı tut.

Örnek bulgu — `cart.py:42` satırındaki varsayılan değer, adet 0 gönderildiğinde 1 seçiyor. Sepetten kaldırılan ürün tekrar ekleniyor. 0 ve eksik alanı ayrı test et.

Bulgu yoksa incelediğin kapsamı ve kalan belirsizliği yaz. Düzeltme de istendiyse [doğrulama listesini](references/landing-audit-fixes.md) kullan.
