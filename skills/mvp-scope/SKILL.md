---
name: mvp-scope
description: "Bir ürün fikrini süre ve kaynaklara göre ilk kullanıcıyla denenebilir bir MVP kapsamına indir."
version: 1.0.0
author: Burak Karademir
license: MIT
metadata:
  hermes:
    tags: [product, planning, mvp]
    related_skills: [spike, test-driven-development]
---

# İlk sürümün kapsamı

Kullanıcının öğrenmek istediği şeyi bul. Tek bir teknik soruya yanıt aranıyorsa küçük bir deney yeterli olabilir. Ürün kapsamı isteniyorsa önce en kısa tamamlanabilir kullanıcı yolunu çıkar.

1. **Kullanıcı ve sonuç.** “Kim, hangi durumda, bugün nasıl çözdüğü hangi işi tamamlayacak?” sorusunu tek cümlede yanıtla. Belirtilen süre, ekip, veri ve platform sınırlarını kaydet. Varsayımları işaretle.
2. **Başarı ölçütü.** İlk denemede gözlenebilecek bir davranış seç. Hangi sonucun fikri zayıflatacağını da belirt. Kullanıcıdan gelmeyen sayısal hedefleri öneri olarak işaretle.
3. **Uçtan uca akış.** Girdi → esas işlem → görünür sonuç → bir hata durumu yaz. Her özellik için “çıkarırsak bu denemeden hâlâ aynı şeyi öğrenir miyiz?” diye sor. Zorunlu güvenlik, erişilebilirlik ve veri koruma gereksinimlerini koru.
4. **Sınır.** Özellikleri şimdi, elle yürütülebilir ve sonra olarak ayır. Her ertelemenin gerekçesini yaz. Örnek veriyle doğrulanamayacak iddiaları belirt. Kritik bağımlılık belirsizse önce onu sınayacak en küçük deneyi öner.

## Teslim

Bir cümlelik hedef, sıralı akış, kapsam kararı ve gözle doğrulanabilir kabul koşulları ver. Uygulama istenmediyse planla bitir.

Örnek — Bir günlük randevu pilotunda müşteri uygun bir saat seçer ve onay görür. Aynı saat ikinci kişiye verilmez. Hatırlatma elle gönderilebilir, sadakat puanı ertelenir. Sahte takvimle yapılan deneme gerçek takvim eşitlemesini kanıtlamaz.
