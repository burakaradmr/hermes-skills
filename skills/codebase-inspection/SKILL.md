---
name: codebase-inspection
description: "pygount ile kod tabanı incele: LOC, dil, oran."
version: 1.0.0
author: Burak Karademir
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [LOC, Kod Analizi, pygount, Kod Tabanı, Metrikler, Depo]
    related_skills: [github]
prerequisites:
  commands: [pygount]
---

# pygount ile Kod Tabanı İncelemesi

`pygount` kullanarak depolarda kod satırı sayısı, dil dağılımı, dosya sayısı ve kod-yorum oranlarını analiz et.

## Ne Zaman Kullanılır

- Kullanıcı LOC (kod satırı) sayısı sorduğunda
- Kullanıcı bir deponun dil dağılımını istediğinde
- Kullanıcı kod tabanının boyutu veya bileşimi hakkında sorduğunda
- Kullanıcı kod-yorum oranlarını istediğinde
- Genel "bu depo ne kadar büyük" sorularında

## Ön Koşullar

```bash
pip install --break-system-packages pygount 2>/dev/null || pip install pygount
```

## 1. Temel Özet (En Sık Kullanılan)

Dosya sayıları, kod satırları ve yorum satırlarıyla birlikte tam dil dağılımını al:

```bash
cd /path/to/repo
pygount --format=summary \
  --folders-to-skip=".git,node_modules,venv,.venv,__pycache__,.cache,dist,build,.next,.tox,.eggs,*.egg-info" \
  .
```

**ÖNEMLİ:** Bağımlılık/derleme dizinlerini hariç tutmak için mutlaka `--folders-to-skip` kullan; aksi hâlde pygount bunların içine girer ve çok uzun sürer ya da takılabilir.

## 2. Yaygın Klasör Hariç Tutmaları

Proje türüne göre ayarla:

```bash
# Python projects
--folders-to-skip=".git,venv,.venv,__pycache__,.cache,dist,build,.tox,.eggs,.mypy_cache"

# JavaScript/TypeScript projects
--folders-to-skip=".git,node_modules,dist,build,.next,.cache,.turbo,coverage"

# General catch-all
--folders-to-skip=".git,node_modules,venv,.venv,__pycache__,.cache,dist,build,.next,.tox,vendor,third_party"
```

## 3. Belirli Bir Dile Göre Filtrele

```bash
# Only count Python files
pygount --suffix=py --format=summary .

# Only count Python and YAML
pygount --suffix=py,yaml,yml --format=summary .
```

## 4. Dosya Bazında Ayrıntılı Çıktı

```bash
# Default format shows per-file breakdown
pygount --folders-to-skip=".git,node_modules,venv" .

# Sort by code lines (pipe through sort)
pygount --folders-to-skip=".git,node_modules,venv" . | sort -t$'\t' -k1 -nr | head -20
```

## 5. Çıktı Biçimleri

```bash
# Summary table (default recommendation)
pygount --format=summary .

# JSON output for programmatic use
pygount --format=json .

# Pipe-friendly: Language, file count, code, docs, empty, string
pygount --format=summary . 2>/dev/null
```

## 6. Sonuçları Yorumlama

Özet tablodaki sütunlar:
- **Dil** — algılanan programlama dili
- **Dosyalar** — o dile ait dosya sayısı
- **Kod** — gerçek kod satırları (çalıştırılabilir/bildirimsel)
- **Yorum** — yorum veya belge niteliğindeki satırlar
- **%** — toplam içindeki yüzde

Özel sözde diller:
- `__empty__` — boş dosyalar
- `__binary__` — ikili dosyalar (görseller, derlenmiş dosyalar vb.)
- `__generated__` — otomatik üretilmiş dosyalar (sezgisel tespit)
- `__duplicate__` — içeriği birebir aynı dosyalar
- `__unknown__` — tanınmayan dosya türleri

## Tuzaklar

1. **Her zaman .git, node_modules ve venv dizinlerini hariç tut** — `--folders-to-skip` olmadan pygount her şeyin içine girer; büyük bağımlılık ağaçlarında dakikalar sürebilir veya takılabilir.
2. **Markdown 0 kod satırı gösterir** — pygount Markdown içeriğinin tamamını yorum sayar, kod değil. Bu beklenen bir davranıştır.
3. **JSON dosyaları düşük kod sayısı gösterir** — pygount JSON satırlarını ihtiyatlı sayabilir. Doğru JSON satır sayısı için doğrudan `wc -l` kullan.
4. **Büyük monorepolar** — çok büyük depolarda her şeyi taramak yerine belirli dilleri hedeflemek için `--suffix` kullanmayı düşün.
