---
name: mcp-coding-agent-vetting
description: "OSS kodlama ajanı/MCP sunucusu değerlendirirken kullan."
version: 1.0.0
author: Burak Karademir
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [mcp, coding-agents, due-diligence, security, chatgpt]
    related_skills: [security-audit, vps-service-deploy, beyin-maintenance]
---

# Açık kaynak kodlama ajanı / MCP sunucusu değerlendirme

Kullanıcı "şu projeleri karşılaştır, hangisi işe yarar" dediğinde README'yi değil kodu oku; her iddiayı
dosya:satır ile kanıtla ve puanı kanıta dayandır. Kurulum veya çalıştırma yapmadan incele. Adaylar arasındaki
karşılaştırma yetmiyorsa **mevcut sisteminle** de kıyasla: hangi özellik onda daha iyi, hangisi bizde, aradaki
fark hangi dosya:satırla kanıtlanıyor.

## Ne Zaman Kullanılır

- Birden çok OSS MCP sunucusu / kodlama ajanı arasından seçim yapılacaksa
- "ChatGPT'yi doğrudan kodlama ajanı yapalım" gibi bir hedef için aday listesi varsa
- Fork / bileşen yeniden kullanımı / sıfırdan geliştirme karşılaştırması isteniyorsa

## Prosedür

### 1) Klonla, çalıştırma

```bash
mkdir -p ~/.hermes/cache/scratch/repos && cd $_
git clone --depth 1 https://github.com/<owner>/<repo>.git
```

Kurulum, `npm install`, container, servis başlatma **yok** — istenmediyse hiç yapma. Boyut ve dosya sayısını not et.

### 2) Lisans ve gerçek kod boyutu

- `LICENSE*` ilk satırı; AGPL-3.0 ise ağ üzerinden kullanımda kaynak sunma yükümlülüğü doğar, bunu kullanıcıya söyle.
- **LICENSE/COPYING yoksa ve `package.json` içindeki `license` alanı boşsa bu "lisans yok" demek değil, varsayılan telif hakkıdır.**
  Kodu kopyalayamazsın, fork edip yayımlayamazsın; yalnızca fikir/desen düzeyinde yararlanıp kodu clean-room
  yöntemiyle yeniden yazarsın. Lisans kaleminde bunu 0 kabul et; MIT/AGPL adaylarla aynı tabloya koyma.
- `vendor/`, `node_modules/`, `dist/`, `docs-site/`, test fixture'larını **hariç** tutarak dil bazında satır say.
  Şişkin JSON/CLI çıktıları gerçek kod sanılmasın.

### 3) Mimari testi: doğrudan araç mı, başka ajan mı?

Hedef "ChatGPT işi kendisi yapsın" ise en kritik ayrım budur:

```bash
grep -rnE "codex|claude|ollama|anthropic|api\.openai\.com|chat\.completions" \
  --include='*.ts' --include='*.js' --include='*.py' --include='*.mjs' <repo>/src <repo>/server <repo>/worker
```

- Yalnızca test/smoke dosyalarında geçiyorsa doğrudan araç sunucusudur (istenen).
- Üretim kodunda `spawn("codex"|"claude"|"pi")`, model profili, gateway veya harness-worker varsa bu bir
  **orkestratördür**: kullanıcının "başka LLM/ajan çalıştırmadan" koşulunu karşılamaz. Puanlamada ayrı tut.

### 4) Taşıma ve kimlik doğrulama

- `StreamableHTTPServerTransport` / streamable HTTP var mı? ChatGPT Apps/Connectors bunu HTTPS üzerinden ister;
  yalnızca SSE veya stdio olan aday ChatGPT'ye doğrudan bağlanamaz.
- OAuth (PKCE, metadata uç noktaları, token saklama) mu, statik bearer/API anahtarı mı? ChatGPT custom connector
  resmi olarak OAuth ile ya da kimlik doğrulamasız çalışır; **statik API anahtarını güvenlik kanıtı sayma** ve
  "API anahtarı var" diye ChatGPT uyumlu deme. Bearer varsa `timingSafeEqual`/`compare_digest` ara.
- Token'ın nerede saklandığı (ortam değişkeni, dosya izni, keychain) ve loglara sızıp sızmadığı.

### 5) Araç envanteri ve sınırlar (dosya:satır ile)

Aranan: dosya okuma/yazma/düzenleme (`apply_patch`), arama, terminal, git, test, deploy.
Her araç için kanıt satırı ver; başlık listesini README'den alma.

```bash
grep -rn "registerTool(\|server.tool(\|def .*tool" <repo>/src | head -40
grep -rnE "realpath|resolve\(|startsWith\(|is_relative_to" <repo>/src | head   # cwd/path sınırı
grep -rnE "timeout|maxBuffer|max_output_size|truncate" <repo>/src | head        # çıktı/zaman sınırı
grep -rnE "docker|chroot|sandbox|seatbelt|bubblewrap" <repo>/src | head        # izolasyon mu, pazarlama mı
```

Dikkat: Araç tanımları çoğu TypeScript projesinde zod şemasıyla kurulur; `name: "..."` araması boş dönebilir —
server/registry dosyasını doğrudan oku, grep sonucunun boş olmasını "araç yok" sanma.

### 6) Entegrasyon ve işletim

- Mevcut altyapıya hazır bileşen: Cloudflare Tunnel (HTTPS bitişi), Coolify API (deploy), git, systemd.
  Coolify aracı yoksa "deploy" puanı düşer; ayrı bir MCP ile tamamlanabilir.
- Linux/VPS: Docker zorunlu mu, macOS/Windows yolları gömülü mü (`D:\\`, launchd), tek kullanıcı mı çok kullanıcı mı?
- Token verimliliği: bağlam enjeksiyonu, çıktı kırpma, her çağrıda tam depo dökümü, gereksiz LLM turu.
- Kod kalitesi: test sayısı/kapsamı, CI, tip güvenliği, hata yönetimi, bakım izleri.

### 6b) Mevcut sistemle kıyas (gap matrisi)

Kullanıcı "bizden daha iyi ne yapıyorlar" diyorsa adayları kendi uygulamanla aynı matrise koy. Kendi
envanterini sözleşmeden/koddan çıkar (`openapi.json` operation sayısı, terminal profilleri, çıktı sınırı,
sandbox) ve her satıra iki kanıt yaz: adayın dosya:satırı + bizim dosya:satırımız.

Boyutlar (kişisel ajan API'si için): kalıcı shell/oturum · terminal deneyimi · çıktı/token bütçesi ·
aşamalı araç keşfi · teşhis · dosya aktarımı · host-key/kimlik güvenliği · yerel sandbox · onay/audit ·
bakım/test. Her boyutu `✅ bizde iyi / ⚠️ kısmi / ❌ yok` diye işaretle; "onlarda var" demek için kod kanıtı,
"bizde var" demek için gerçek test/curl kanıtı iste.

- **Bizde olmayanı abartma, onlarda olmayanı gizleme.** SSH istemcilerinin host-key doğrulaması ile bizim
  yerel bwrap sandbox'ı aynı eksen değildir; ikisini ayrı satırlarda göster.
- **Kişisel kullanım filtresi:** çok kullanıcılı RBAC, vault, kontrol düzlemi onayı, tünel/DB ajanları,
  kurumsal politika gibi kullanıcıya gerçek günlük fayda sağlamayanları öneri listesine koyma; raporda
  "önermediklerim" başlığında tek satırla gerekçelendir.
- **Yeniden kullanım kararı lisans + stack ile verilir:** MIT olsa bile Node/Rust kodu Python API'ye doğrudan
  girmez; port maliyetini yaz. Lisanssız depodan kod alma, yalnızca deseni clean-room uygula.
- Çıktı: P0 (düşük emek/yüksek fayda) → P1 (orta) → P2 (yalnız ihtiyaç doğarsa); her maddeye hangi dosyadan
  ilham alındığını ve tahmini emeği ekle. Ayrıntılı boyut listesi ve kod probları: `references/feature-benchmark.md`.

### 7) Çok adaylı tarama (paralel)

8+ aday varsa hepsini tek bağlamda okumak yerine 2–3 depoyu bir alt ajana ver:

- Her ajana **aynı rubriği**, depo yollarını ve "her iddiaya dosya:satır" şartını baştan ver; "özet" değil kanıt iste.
- Alt ajan raporu kendi beyanıdır: lisans ilk satırı, transport sembolü, auth karşılaştırması ve exec yolu gibi
  **pivot iddiaları ana oturumda 2–3 grep ile doğrula**; puanları ancak ondan sonra tabloya koy.
- Alt ajanlara kurulum/çalıştırma yetkisi verme; inceleme salt okunur kalır.

### 8) Puanlama (100)

| Kategori | Puan |
|---|---|
| Güvenlik ve izolasyon | 25 |
| ChatGPT uyumluluğu (uzak MCP + OAuth/HTTPS) | 20 |
| Kodlama araçlarının yeterliliği | 20 |
| Linux/VPS uyumluluğu | 10 |
| Token ve kaynak verimliliği | 10 |
| Kod kalitesi ve sürdürülebilirlik | 10 |
| Lisans uygunluğu | 5 |

Her puana tek cümle gerekçe + kanıt (dosya:satır). Yıldız sayısı, README iddiası, demo GIF puan gerekçesi değildir.

### 9) Teslim

- Puan tablosu + kısa gerekçeler, "okunan ile kod arasındaki farklar" listesi (README ne diyor / kod ne yapıyor)
- **Gap matrisi:** özellik · bizim durum + dosya:satır · en iyi aday + dosya:satır · fark
- İlk üç aday, her biri için hedefe uygunluk/neden; lisanssız adayları yeniden kullanım dışı işaretle
- P0/P1/P2 öneriler + "önermediklerim" (kişisel kullanıma faydasız kurumsal özellikler)
- Fork / bileşen yeniden kullanımı / sıfırdan geliştirme karşılaştırması (bakım yükü, lisans, güvenlik yüzeyi)
- Kırmızı bayraklar: onaysız kabuk, path traversal koruması yok, sabit token, kapatılmamış debug endpoint

## Tuzaklar

- **README ile kodu karıştırma.** "Sandbox", "OAuth", "40+ tool" iddiaları koddaki karşılığıyla doğrulanır;
  doğrulanamayanı "kodda görülmedi" diye yaz, ima etme. Aynı şekilde boş grep sonucu "yok" demek değildir —
  yanlış desen olabilir, dosyayı aç.
- **Orkestratörü doğrudan ajan sanma; tersini de yapma.** `harness-worker`, `agent-manager`, `model-gateway`,
  `pi`/`codex` spawn eden projeler genelde başka bir LLM'i çalıştırır. Ancak spawn/handoff aracının **varlığı tek
  başına orkestratör kanıtı değildir**: dosya/exec araçları yerelde uygulanıyor ve varsayılan mod doğrudan yazmaya
  izin veriyorsa (ör. `writeMode` varsayılanı `workspace`), ChatGPT işi kendisi yapar, `handoff_*` yalnızca opsiyondur.
  Kararı config varsayılanı + araç implementasyonunun yeri ile ver; yalnızca grep sonucuna bakma.
- **README araç listesini sayıyla karşılaştır.** Tanımlı araç sayısı ile README tablosundaki sayı tutmuyorsa
  (ör. 92 tanımlı, 71 listeli) bunu kırmızı bayrak olarak yaz; eksik listelenen araçlar genelde en riskli olanlardır.
- **AGPL'i MIT gibi puanlama.** 5 puanlık lisans kaleminde ağ kullanımı yükümlülüğünü açıkça yaz.
- **Toplam puan sert şartı gizlemesin.** Hedef "ChatGPT'ye OAuth'lu uzak MCP" ise statik bearer'lı veya yalnızca stdio aday toplamda yüksek çıksa da kullanılamaz. Tabloya ayrı bir "senaryo şartını karşılıyor mu" kolonu koy; ilk üç adayı ham puan sırasıyla değil, bu sert kapılardan geçenler arasından seç ve puanı yine göster.
- **Yıldız = güvenlik yanılgısı.** Popülerlik kanıt değil; auth, path sınırı, exec filtresi ayrı ayrı ölçülür.
- **`--depth 1` klon yeterli, kurulum değil.** Değerlendirme sırasında `npm install`/`docker compose up`
  çalıştırma; kullanıcının canlı servislerine ve makinesine dokunma.
- **Tek kök dizin listesi yazma.** Entegrasyon önerirken proje başına sabit yol listesi yerine üst kök/konfigürasyon
  öner; kullanıcının mevcut köprü ve kanca düzenini bozacak ikinci bir yol açma.
- **Lisans dosyası yokluğunu "serbest" sanma.** LICENSE/COPYING yoksa varsayılan telif vardır; kod kopyalama,
  fork ve dağıtım yapılamaz. Yalnızca davranış/desen clean-room uygulanır — bunu lisans kaleminde ve raporda yaz.
- **Yıldız/aktiviteyi güvenlik veya olgunluk kanıtı sayma.** Aktif depo eski güvenlik açığı taşıyabilir; az yıldızlı
  depo iyi host-key doğrulaması yapabilir. Karar daima kod satırı + test/çalıştırma kanıtıyla.
- **Mevcut sistemle kıyası atlama.** Yalnızca adayları sıralamak "bizden iyi mi" sorusunu yanıtlamaz; kendi
  uygulamanın ilgili dosya:satırını matrise koymadan üstünlük/zayıflık iddiası kurma.
- **Kurumsal özellikleri kişisel kullanıcıya önerme.** Vault, çok kullanıcılı RBAC, kontrol düzlemi onayı,
  tünel/DB ajanları gibi kalemleri "iyi uygulanmış" diye listeye koymak kullanıcının istemediği karmaşıklığı
  geri getirir; ayrı "önermediklerim" başlığında gerekçesiyle tut.

## Raporlama

Kullanıcı Türkçe ve tablo/liste sever: puan tablosu, üç aday, karar gerekçesi, uygulama adımları ayrı
başlıklar. "Kuruldu/çalışıyor" deme — bu beceri yalnızca inceleme yapar; kurulum ayrı onay ister.
