---
name: codebase-inspection
description: "Depodaki dilleri, dosya sayılarını ve kod satırlarını pygount ile ölç."
version: 2.0.0
author: Burak Karademir
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [LOC, Kod Analizi, pygount, Kod Tabanı, Metrikler, Depo]
prerequisites:
  commands: [pygount]
---

# Kod envanteri

Önce istenen kapsamı belirle. Çalışma dizini kaydedilmemiş değişiklikler ve izlenmeyen dosyalar içerebilir. Belirli bir sürüm isteniyorsa o sürümün temiz bir kopyasını kullan.

`pygount --version` ile aracı kontrol et. Eksikse izin verilen izole bir Python ortamında `python -m pip install pygount` kullan. Sistem Python'unun korumalarını değiştirme.

## Ölçüm

Depo kökünden çalıştır. Dışlama listesini projeye göre düzenle. Örneğin `build` elle yazılmış kaynak içeriyorsa listeden çıkar.

```bash
pygount --folders-to-skip=".git,node_modules,.venv,venv,dist,build,__pycache__,.next,coverage" --format=summary .
```

En büyük dosyalar veya tekrar üretilebilir karşılaştırma istenirse aynı komutta `--format=json` kullan. Önce bir kaydın alanlarına bak, sonra kod satırı sayısına göre sırala. İki sürümde aynı araç sürümünü ve dışlamaları kullan.

## Kontrol

- Üretilmiş dosyaları, bağımlılıkları ve beklenmedik dil sınıflarını örnekle. Hata çıktısını gizleme.
- Dil payını toplam kod satırı üzerinden hesapla. Toplam sıfırsa oran tanımsızdır. Örneğin yalnız Markdown içeren depoda içerik yorum sütununa gidebilir.
- Raporda kapsam, dışlamalar, dil başına dosya ve kod satırı, ayrıca sayımı etkileyen istisnalar yer alsın. Satır sayısından kalite veya geliştirme süresi çıkarma.
