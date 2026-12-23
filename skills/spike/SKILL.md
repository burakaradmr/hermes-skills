---
name: spike
description: "Fikri üretimden önce doğrulamak için atılabilir deneyler."
version: 1.0.0
author: Burak Karademir
adapted_from: gsd-build/get-shit-done
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [spike, prototype, experiment, feasibility, throwaway, exploration, research, planning, mvp, proof-of-concept]
    related_skills: [sketch, subagent-driven-development]
---

# Spike

Kullanıcı gerçek bir geliştirmeye bağlanmadan önce bir fikri **yoklamak** istediğinde bu
beceriyi kullan — fizibiliteyi doğrulamak, yaklaşımları karşılaştırmak veya hiçbir
araştırmanın yanıtlayamayacağı bilinmeyenleri ortaya çıkarmak. Spike'lar tasarım gereği
atılabilirdir. Borçlarını ödediklerinde onları at.

Kullanıcı "şunu bir deneyeyim", "X çalışıyor mu görmek istiyorum", "bunu bir spike'la",
"Y'ye bağlanmadan önce", "Z'nin hızlı bir prototipi", "bu hiç mümkün mü?" veya
"A ile B'yi karşılaştır" gibi şeyler söylediğinde bunu yükle.

## Bunu Ne Zaman KULLANMAMALI

- Yanıt dokümanlardan veya kodu okuyarak öğrenilebiliyorsa — sadece araştırma yap, inşa etme
- İş üretim yoluysa — bunun yerine `plan` becerisini kullan
- Fikir zaten doğrulanmışsa — doğrudan uygulamaya geç

## Kullanıcıda tam GSD sistemi kuruluysa

`gsd-spike` kardeş bir beceri olarak görünüyorsa (`npx get-shit-done-cc --hermes` ile
kurulmuşsa), kullanıcı tam GSD iş akışını istediğinde **`gsd-spike`**'ı tercih et: kalıcı
`.planning/spikes/` durumu, oturumlar arası MANIFEST takibi, Given/When/Then karar biçimi ve
GSD'nin geri kalanıyla bütünleşen commit kalıpları. Bu beceri, tam sistemi kurmamış (veya
istemeyen) kullanıcılar için hafif, bağımsız sürümdür.

## Temel yöntem

Ölçekten bağımsız olarak her spike bu döngüyü izler:

```
decompose  →  research  →  build  →  verdict
   ↑__________________________________________↓
                  iterate on findings
```

### 1. Ayrıştır

Kullanıcının fikrini **2-5 bağımsız fizibilite sorusuna** böl. Her soru bir spike'tır.
Bunları Given/When/Then çerçevesiyle bir tablo olarak sun:

| # | Spike | Doğrular (Given/When/Then) | Risk |
|---|-------|----------------------------|------|
| 001 | websocket-streaming | Bir WS bağlantısı verildiğinde, LLM token akıttığında, istemci < 100ms içinde parça alır | Yüksek |
| 002a | pdf-parse-pdfjs | Çok sayfalı bir PDF verildiğinde, pdfjs ile ayrıştırıldığında, yapılandırılmış metin çıkarılabilir | Orta |
| 002b | pdf-parse-camelot | Çok sayfalı bir PDF verildiğinde, camelot ile ayrıştırıldığında, yapılandırılmış metin çıkarılabilir | Orta |

**Spike türleri:**
- **standart** — bir soruyu yanıtlayan tek yaklaşım
- **karşılaştırma** — aynı soru, farklı yaklaşımlar (ortak numara, harf son eki `a`/`b`/`c`)

**İyi spike soruları:** gözlemlenebilir çıktısı olan belirli fizibilite soruları.
**Kötü spike soruları:** fazla geniş, gözlemlenebilir çıktısı yok ya da sadece "X hakkındaki dokümanları oku".

**Riske göre sırala.** Fikri öldürme olasılığı en yüksek spike ilk çalışır. Zor kısım
çalışmıyorsa kolay parçaları prototiplemenin anlamı yok.

**Ayrıştırmayı atla** yalnızca kullanıcı neyi spike'lamak istediğini tam olarak biliyorsa ve
bunu söylüyorsa. O zaman fikrini tek spike olarak al.

### 2. Hizala (çok spike'lı fikirler için)

Spike tablosunu sun. Sor: "Hepsini bu sırayla mı geliştirelim, yoksa ayarlayalım mı?"
Herhangi bir kod yazmadan önce kullanıcının çıkarmasına, yeniden sıralamasına veya yeniden
çerçevelemesine izin ver.

### 3. Araştır (her spike için, inşa etmeden önce)

Spike'lar araştırmasız değildir — doğru yaklaşımı seçecek kadar araştırır, sonra inşa
edersin. Her spike için:

1. **Özetle.** 2-3 cümle: bu spike nedir, neden önemli, temel risk.
2. **Yarışan yaklaşımları ortaya çıkar** gerçek bir seçim varsa:

   | Yaklaşım | Araç/Kütüphane | Artılar | Eksiler | Durum |
   |----------|----------------|---------|---------|-------|
   | ... | ... | ... | ... | bakımlı / terk edilmiş / beta |

3. **Birini seç.** Nedenini belirt. 2+ yaklaşım inandırıcıysa spike içinde hızlı varyantlar oluştur.
4. **Araştırmayı atla** dış bağımlılığı olmayan saf mantık için.

Araştırma adımı için Hermes araçlarını kullan:

- `web_search("python websocket streaming libraries 2025")` — adayları bul
- `web_extract(urls=["https://websockets.readthedocs.io/..."])` — gerçek dokümanları oku (markdown döndürür)
- `terminal("pip show websockets | grep Version")` — projenin venv'inde ne kurulu olduğunu kontrol et

Doküman sayfası olmayan kütüphaneler için depoyu klonla ve `README.md` / `examples/`
dosyalarını `read_file` ile oku. Context7 MCP (kullanıcıda yapılandırılmışsa) da iyi bir
kaynaktır — önce `mcp_*_resolve-library-id`, sonra `mcp_*_query-docs`.

### 4. İnşa et

Spike başına bir dizin. Bağımsız tut.

```
spikes/
├── 001-websocket-streaming/
│   ├── README.md
│   └── main.py
├── 002a-pdf-parse-pdfjs/
│   ├── README.md
│   └── parse.js
└── 002b-pdf-parse-camelot/
    ├── README.md
    └── parse.py
```

**Kullanıcının etkileşebileceği bir şeye yönel.** Tek çıktı "çalışıyor" diyen bir günlük
satırıysa spike başarısız olur. Kullanıcı spike'ın çalıştığını *hissetmek* ister. Varsayılan
seçimler, tercih sırasıyla:

1. Girdi alıp gözlemlenebilir çıktı basan çalıştırılabilir bir CLI
2. Davranışı gösteren minimal bir HTML sayfası
3. Tek uç noktalı küçük bir web sunucusu
4. Soruyu tanınabilir doğrulamalarla sınayan bir birim testi

**Hızdan çok derinlik.** Tek bir mutlu yol çalıştırmasından sonra asla "çalışıyor" deme. Uç
durumları test et. Şaşırtıcı bulguların peşine düş. Karar ancak araştırma dürüstse güvenilirdir.

Spike özellikle gerektirmedikçe **kaçın**: karmaşık paket yönetimi, derleme araçları/paketleyiciler, Docker, env dosyaları, yapılandırma sistemleri. Her şeyi sabit kodla — bu bir spike.

**Tek spike inşa etmek** — tipik bir araç dizisi:

```
terminal("mkdir -p spikes/001-websocket-streaming")
write_file("spikes/001-websocket-streaming/README.md", "# 001: websocket-streaming\n\n...")
write_file("spikes/001-websocket-streaming/main.py", "...")
terminal("cd spikes/001-websocket-streaming && python main.py")
# Observe output, iterate.
```

**Paralel karşılaştırma spike'ları (002a / 002b) — devret.** İki yaklaşım paralel
yürüyebiliyorsa ve ikisi de gerçek mühendislik gerektiriyorsa (10 satırlık prototipler
değil), `delegate_task` ile dağıt:

```
delegate_task(tasks=[
    {"goal": "Build 002a-pdf-parse-pdfjs: ...", "toolsets": ["terminal", "file", "web"]},
    {"goal": "Build 002b-pdf-parse-camelot: ...", "toolsets": ["terminal", "file", "web"]},
])
```

Her alt ajan kendi kararını döndürür; karşılaştırmayı sen yazarsın.

### 5. Karar

Her spike'ın `README.md` dosyası şununla biter:

```markdown
## Verdict: VALIDATED | PARTIAL | INVALIDATED

### What worked
- ...

### What didn't
- ...

### Surprises
- ...

### Recommendation for the real build
- ...
```

**VALIDATED** = temel soru kanıtla "evet" olarak yanıtlandı.
**PARTIAL** = X, Y, Z kısıtları altında çalışıyor — bunları belgele.
**INVALIDATED** = çalışmıyor, şu nedenle. Bu başarılı bir spike'tır.

## Karşılaştırma spike'ları

İki yaklaşım aynı soruyu yanıtladığında (002a / 002b), ikisini **arka arkaya** inşa et,
sonunda kafa kafaya bir karşılaştırma yap:

```markdown
## Head-to-head: pdfjs vs camelot

| Dimension | pdfjs (002a) | camelot (002b) |
|-----------|--------------|----------------|
| Extraction quality | 9/10 structured | 7/10 table-only |
| Setup complexity | npm install, 1 line | pip + ghostscript |
| Perf on 100-page PDF | 3s | 18s |
| Handles rotated text | no | yes |

**Winner:** pdfjs for our use case. Camelot if we need table-first extraction later.
```

## Sınır modu (sırada neyin spike'lanacağını seçmek)

Spike'lar zaten varsa ve kullanıcı "sırada ne spike'layayım?" diyorsa, mevcut dizinleri
dolaş ve şunları ara:

- **Entegrasyon riskleri** — aynı kaynağa dokunan ama bağımsız test edilmiş iki doğrulanmış spike
- **Veri aktarımları** — spike A'nın çıktısının spike B'nin girdisiyle uyumlu olduğu varsayıldı; hiç kanıtlanmadı
- **Vizyon boşlukları** — varsayılan ama kanıtlanmamış yetenekler
- **Alternatif yaklaşımlar** — PARTIAL veya INVALIDATED spike'lar için farklı açılar

2-4 adayı Given/When/Then olarak öner. Kullanıcının seçmesine izin ver.

## Çıktı

- Depo kökünde `spikes/` (kullanıcı GSD geleneklerini kullanıyorsa `.planning/spikes/`) oluştur
- Spike başına bir dizin: `NNN-descriptive-name/`
- Spike başına `README.md`; soruyu, yaklaşımı, sonuçları, kararı kaydeder
- Kodu atılabilir tut — üretim için "temizlemek" 2 gün süren bir spike kötü bir spike'tı

## Atıf

GSD (Get Shit Done) projesinin `/gsd-spike` iş akışından uyarlanmıştır — MIT © 2025 Lex
Christopherson ([gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done)). Tam
GSD sistemi kalıcı spike durumu, MANIFEST takibi ve daha geniş bir şartname odaklı
geliştirme hattıyla entegrasyon sunar; `npx get-shit-done-cc --hermes --global` ile kurun.
