---
name: spike
description: "Teknik bir belirsizliği küçük, süre sınırı olan bir deneyle ölç ve karar öner."
version: 2.0.0
author: Burak Karademir
adapted_from: gsd-build/get-shit-done
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [spike, prototype, experiment, feasibility, throwaway, exploration, research, planning, mvp, proof-of-concept]
---

# Fizibilite deneyi

Uygulama geliştirmeden önce kararı değiştirecek tek soruyu seç. Kullanıcı doğrudan uygulanabilir bir değişiklik istiyorsa gereksiz bir deney aşaması ekleme.

1. Soruyu ölçülebilir yap. Başarı eşiğini, zaman bütçesini, veri boyutunu ve ortamı deneyden önce yaz. Önerdiğin eşikleri kullanıcı gereksinimlerinden ayır.
2. En riskli varsayımı önce dene. Ayrı bir geçici dizinde temsili veya sentetik veri kullan. Canlı kaynakları değiştirme. Ücretli servis ve dış veri aktarımını verilen yetkiyle sınırla.
3. Bir normal durum, bir sınır durumu ve bir başarısızlık dene. Alternatifleri aynı veri ve koşullarda ölç. İlk çalıştırmayı sonraki ölçümlerden ayır.
4. Süre dolunca dur. Tekrarlama komutunu ve ölçümleri kaydet. Prototipi kendiliğinden üretim koduna taşıma.

## Örnek karar

Soru — 10 bin satır yerel olarak 2 saniyede işlenebilir mi? Örnek ölçümde ilk açılış 2,6 sn, sıcak çalıştırmalar 1,1 ve 1,2 sn. İlk açılış da kapsama giriyorsa eşik karşılanmadı. Sonraki deneyde başlatma süresini ayrı ölç.

**Çıktı** — soruyu, ölçüm tablosunu, kararı (karşılandı / karşılanmadı / kanıt yetersiz), sınırları ve bir sonraki en küçük adımı ver.
