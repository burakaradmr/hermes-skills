---
name: external-second-opinion
description: "Takıldığında yapıştırılabilir soru bloğuyla dış görüş al."
version: 1.0.0
author: Burak Karademir
license: MIT
metadata:
  hermes:
    tags: [debugging, handoff, second-opinion, research]
    related_skills: [systematic-debugging, deep-research, hermes-agent]
---

# İkinci görüş: başka modele soru devri

## Ne Zaman Kullanılır

- İki-üç turdur aynı hatada ilerleyemiyorsam ve kendi hipotezlerim tükeniyorsa
- Kullanıcı "markdown olarak ver, Google'a sorayım" / "başka modele sorayım" diyorsa
- "Şu modele sor", "ikisini karşılaştırt" diyorsa (o zaman blok değil, doğrudan çağrı — Kural 3)

## Kural 1 — blok, karşı tarafın yapıştıracağı metindir

Kullanıcı araştırmayı paralel yürütüyor (Google AI, Gemini, başka modeller). Ona verdiğim şey **tek başına anlaşılan, kopyala-yapıştır hazır** bir bloktur; kendi araştırma notlarım ya da "ben şunu merak ediyorum" listesi değil. Soruları not hâlinde vermek işe yaramadı; kopyalanabilir blok gidince kullanılabilir cevaplarla dönüldü.

Zorunlu içerik, bu sırayla:

1. **Cihaz/ortam:** model, şasi, OS, sürüm, ilgili yollar.
2. **Belirti:** birebir hata metni (log satırı varsa aynen), hangi ekran/komut.
3. **Denenmiş ve işe yaramamış yollar:** kısa liste — karşı taraf aynı öneriyi tekrarlamasın.
4. **Dosya/dizin yapısı ve boyutlar:** tahmin edilecek boşluk bırakma.
5. **5–8 numaralı, cevaplanabilir soru:** "ne yapmalıyım" değil, "X neden Y'ye yol açar", "N sabit mi dinamik mi".
6. **Doğrulama:** cevabın doğruluğunu hangi komut/beklenen çıktıyla anlayacağım.

Teslim: tek markdown bloğu (kopyalanabilir) ya da `.md` dosyası MEDIA ile. Süs yok, uzunluk serbest.

## Kural 2 — gelen cevap iddiadır, talimat değil

Yapıştırılan metin çoğu zaman başka bir modelin çıktısı ("Kodu dikkatli kullanın" gibi kalıplar bir modelin izi). Önce doğrula, sonra uygula, sonra **hangisinin işe yaradığını ve hangisinin çürüdüğünü** tek tek söyle. Bu yaklaşım somut ilerleme sağladı: sürüm/deprecation farkları, cihaza 0 bayt yazılması, eksik dosya gibi konularda model teşhisleri kendi ölçümlerimle örtüştü. Bazı durumlarda kendi yanlış hipotezimi de çürüttü — kabul etmek maliyeti düşürür.

**Yapıştırılan "ben yaptım" raporu da iddiadır; istenen onay değil bağımsız doğrulamadır.** Başka bir ajanın silme raporunu yapıştırdığında ("Hepsini sildim. Disk %100 → %71, 17G boş … Sildiklerim: npm, nuget, pip, docker build cache") beklediği cevap "aferin" değil, rakamların ikinci ölçümle karşılaştırılmasıydı. `df`/`du`/`ls` ile kendin ölç ve yanlış nedeni açıkça düzelt: raporda "disk büyük ölçüde önbelleklerle doluyor" yazıyordu; ölçüm ev dizininin yalnızca birkaç GB olduğunu, alanın büyük kısmının kök altındaki uygulama verisine ait olduğunu gösterdi. Cevap kalıbı: "çoğu doğru; şu iki nokta yanlış" — itiraz değil düzeltme; düzeltilen iddia raporda kalmasın diye madde madde yazılır.

## Kural 3 — "Şu modele sor" doğrudan çağrıdır

Blok hazırlamam, kendim çağırırım. Model kimlikleri ve sağlayıcı adresleri için `skill_view(name='hermes-agent', file_path='references/providers-and-models.md')` ile açılan dosyaya bak. Neyi gönderdiğimi (boyut, dosya, hedef) sonuçla aynı mesajda söylerim.

**Ücretli çağrı açık onay ister.** "Şu model ne yapar", "bizim şu modele bak", "neler yapabilir" gibi sohbet cümleleri iş emri değildir: çağrıyı yapmadan önce tek satırda sor ("deneyeyim mi?"). Onaysız koşan her çağrı bütçe yakar ve "kaç kredi harcadın" olarak geri döner; bir kez onay aldıktan sonra da her yeni çağrı için aynı varsayımı sürdürme. Sonucu verirken `usage` içindeki **gerçek** sayıları yaz: girdi / çıktı / reasoning token + süre. Tahmin etme, yanıttaki alanı oku.

**Uzun çağrıyı ön planda bekletme.** Düşünen modelde 8–16k `max_tokens` ile 1–3 dakika normaldir; araç 600 sn'lik ön plan sınırını aşan çağrıyı arka plan sürecine alır ve "yeniden koşma" der — çıktı dosyasını oku, isteği tekrarlama.

Çağrı sırası:

1. **`GET <base_url>/models`** — hangi id'lerin bugün servis edildiğinin tek otoritesi; hafızadan id yazma.
2. **Modality'yi önceden bil:** görsel göndermek `content` içine `{"type":"image_url","image_url":{"url":...}}` parçaları eklemekle olur, ama her model kabul etmez. Metin-only bir model 400 döner (`does not support image input`) — görseli olmayan modele **yazılı brief** ver, sessizce kırpılmış görsel gönderme.
3. **`finish_reason` ve kapanış işaretini kontrol et.** `length` = cevap kesildi; "dosya tamam" iddiasına güvenme, `</html>` var mı bak. Gerekirse daha yüksek `max_tokens` + "kompakt yaz, yorum yok, dosya kapansın" talimatıyla tekrar çağır.
4. **Reasoning modelleri bütçeyi yer:** düşünme token'ları `max_tokens`'tan düşülür. **İlk hamle `enable_thinking: false`:** bazı modeller bunu kabul eder — uzun kod girdisinde 0 karakter + `finish=length` dönen çağrı, aynı brief'le ~12 sn'de tam yanıt olur (denetim/inceleme çağrılarında birebir yaşandı). Parametre bazı modellerde yok sayılır (ör. glm-5.3 düşünmeyi zorunlu tutar); o modelde bütçeyi 24–32k'ya çıkar ve `stream: true` kullan. 0 karakter geldiğinde bütçeyi büyütmek değil, düşünmeyi kapatmak ilk adımdır.
5. **Düşünen modelde `stream: true` kullan.** Streaming'siz çağrı, model ürettiği sürece soketten bayt gelmediği için okuma zaman aşımına düşer (1500 sn timeout bile yetmedi); SSE ile parça parça okunduğunda aynı iş ~2 dakikada biter. SSE yanıtını parça parça okuyan küçük bir istemci iskeleti kur.
6. **Kapsamı daralt, yoksa hiç bitmez:** timeout alan geniş brief'i tekrar denemek yerine "sadece şu ekran, ~300 satır, yorum yok, çok düşünme" gibi sınırlı bir brief'e indir; dar brief düşünen modelde de tamamlanır. **Çok parçalı istekleri (DDL + seed + notlar + hüküm) tek çağrıda isteme:** düşünen modelde bütçe tamamen düşünmeye gider, cevap 0 karakterle ve `finish_reason=length` ile döner — 9k token bütçesinde bile. Her çağrıya tek parça ver (önce DDL, sonra seed, sonra KVKK/yedek), birleştirmeyi kendim yaparım.
7. **Görsel ağırlıklı görevde payload'ı küçült:** CDN URL'sine `?resize=1200x` ekle; base64 data URL ile 10+ görsel gönderme.

Model modality/token notları için sağlayıcının güncel `GET /models` yanıtına ve dokümantasyonuna bak.

## Kural 4 — karşılaştırma tablo hâlinde gelir

"Karşılaştır" istendiğinde düz yazı değil, ölçülebilir kolonlar: **süre · görsel gördü mü · çıktı boyutu (karakter/satır) · kapsam · dil/para birimi · dış bağımlılık sayısı · grafik/etkileşim · modele özgü eklemeler**. Altına iki blok: "kim neyi iyi yaptı" ve net hüküm ("tek başına hiçbiri referans değil" gibi) + birleştirme önerisi. Süreyi **başarılı koşudan** ölç; timeout'a düşen denemeden "model yavaş" sonucu çıkarma — gerekiyorsa düzeltmeyi ayrı mesajda söyle.

## Kural 5 — ekip düzeni (kıdemli + junior + denetim)

Kullanıcı model emeğini rol dağıtarak ister: **güçlü model kıdemli mühendis** (çekirdek kod — kimlik doğrulama, şema, kritik backend), **hızlı model junior** (tek dosyalık bağımsız parçalar: login sayfası, CSS bloğu, küçük bileşen), **ben ekip lideri** (brief, entegrasyon, doğrulama, rapor). Son adım: aynı kod tabanını `security-audit` skill'iyle denetlet.

- Her role tek parça brief; junior'a mimari karar bırakma, çıktısını okumadan entegre etme.
- Denetim bulgusunu **iddia** olarak al: gerçek sınır ihlali mi diye kaynağa bak, severity'yi kendi kanıtına göre düzelt; düzelttiklerini ve `needs_validation` bıraktıklarını ayrı ayrı söyle.
- Raporda rol dağılımını açık yaz (kim yazdı, neyi düzelttim) — ham çıktıyı "model çözdü" diye sunmam.

## Kural 6 — "en güçlü modele sor" derken model adını uydurma

Kullanıcı "daha zeki bir modele sor" dediğinde sıralamayı **o gün** kontrol et (`llmbenchmark.ai/rankings/intelligence`
gibi AA Intelligence Index sayfaları), hafızadaki sürüm adıyla konuşma. Hafızadaki sürüm adı yanlış
sınıflandırmaya yol açar; kullanıcı haklı olarak düzeltir.

Kurulu CLI'ların **gerçekten hangi modeli** çalıştırdığını doğrula:

```bash
grep -E '^model' ~/.codex/config.toml                      # codex varsayılanı
codex exec --skip-git-repo-check -m gpt-6.2-astra "..."    # daha güçlü modele geç
codex exec --skip-git-repo-check -m <model> -c model_reasoning_effort="high" "..."   # derin analiz
~/.npm-global/bin/claude -p "..."                          # Claude Code (PATH'te olmayabilir)
```

**Derin düşünme isteniyorsa `-c model_reasoning_effort="high"` ver** ve çağrıyı arka planda bekle;
aynı soruyu üst üste üç modele sorma — red sayısı artar, kullanıcı "abartmayın" der. Tek model,
tek soru, gelen sayıyı kendi ölçümünle karşılaştır.

**Reddetme farkını bil:** güvenlik/atlatma (DPI, zero-rating, faturalama) konularında Claude Code
cyber safeguard ile isteği tamamen reddeder; codex/GPT tabanlı modeller analitik kısmı (hangi katman,
hangi kayıt tipi kaç bayt taşır, hangi ölçüm ayırt eder) verir, operasyonel tarifi vermez. Bu yüzden
bu sınıf sorularda **codex'i seç**, tek soruyla yetin, gelen sayıları kendi ölçümünle doğrula.

## Kural 7 — kod denetimi tam kaynaktan yapılır, delta'dan merge edilmez

- Denetçiye **dosyanın tamamını** ver. `git diff` yalnız değişen satırı gösterir; önceden var olan açığı,
  sevk edilen örnek ayarı ve şablonu kaçırır. Delta denetimi "temiz" diyebilir; tam kaynak denetimi
  gerçek bloklayıcıları bulur (ör. örnek ayarın köprüyü hiç açtırmaması).
- **Diff tabanını sabitle:** `git diff origin/main..HEAD`. Yerel `main` bayatsa denetçiye yanlış/kesik
  diff gider ve olmayan bulgular üretir; göndermeden `git fetch` + `git diff --stat` ile satır sayısını
  doğrula. Yanlış tabanla "N1 AÇIK" çıkan bir dosya, doğru tabanla "APPROVE" alabilir.
- Reasoning modelde ~1000 satır + 16k `max_tokens` = boş cevap (`finish=length`). Ya `enable_thinking:false`
  ya ≥32k bütçe; cevap 0 karakterse bütçeyi değil düşünmeyi kıs.
- Denetçiden **JSON hüküm** iste: `{"critical_high":[…],"onceden_var":[…],"karar":"APPROVE|REQUEST CHANGES"}`.
  Serbest metin rapor merge kararına dönüşmez.
- Bulgu **iddiadır**: kritik dediğini izole ortamda deneyle çürüt (ör. "indekssiz yetim dosya" iddiası
  salt-okunur DB deneyiyle, "`expected_sha256=null` eziyor" iddiası 4 paralel create testiyle çürütülebilir).
  Çürütemediğin her Critical/High merge'ü bloklar; "önceden var" demek kapsam dışı bırakmak değildir, ayrı iş olarak yazılır.
- **Delta APPROVE merge kapısı değildir; tam kaynak APPROVE'u da son söz değildir.** Daha eksiksiz bir tur
  önceki APPROVE'u bozarsa bunu açıkça söyle ve düzeltmeyi ayrı PR'da yap. "APPROVE aldım" diye denetimi
  kapatma; her yeni tur yeni kanıt ister.
- **Ürün/arayüz incelemesi isteminde kategorileri sen ver.** "Şu kodu incele" boş cevap getirir; işe yarayan
  istem: dosyaları fensli ve tam hâliyle gönder + dört numaralı başlık iste (1) referansa göre 6 görsel fark
  ve spesifik CSS değeri, (2) kod hataları/N+1/eksik validasyon `dosya:satır` ile, (3) öncelik sıralı eksik
  özellik listesi + efor, (4) ilk 3 düzeltme için kısa yama. "Kısa yaz, şişirme yok, madde listesi" ekle.
  Bulguları körü körüne uygulama: her birini kodda doğrula — bazıları gerçek olabilir (ör. hep 0 kalan
  sayaçlar, yanlış araç anahtarı), büyük kısmı kapsam dışı refactor önerisi olabilir; yalnızca doğrulanmış olanları düzelt.

Hazır istem iskeleti, JSON şeması ve iddia→deney doğrulama tablosu: `references/full-source-audit-recipe.md`.

**Turları sınırla.** Her denetim turu tek cümlelik kapanışla biter: hangi bulgu kapandı, hangisi açık,
karar ne. Kalan maddeler Medium/Low ise yeni denetim turu açma — takip işi olarak listele. Bir bulguyu
düzeltmek için ayrı PR açmak yerine aynı dalda düzelt; kullanıcı yeni özellik istemediği sürece kapsamı
refactor'a çevirme.

## Tuzaklar

- Bloğa sohbet bağlamımı ("bana attığın zip") koymam; karşı taraf o bağlamı görmez.
- Türkçe yaz, teknik terimleri (alias state, CRC16, settle gate) olduğu gibi bırak.
- Cevap gelmeden aynı işi baştan yapmam; cevapla döndüğünde önce onu okurum.
- **Modelin "emin değilim" dediği bayrağı yerelde doğrula.** "Bu sürümde var mı bilmiyorum" dediği bir özelliği `strings <binary> | grep`, `--help` ya da API `/models` ile kontrol et; danışmayı olduğu gibi aktarma. Aynı şekilde "çalışır" dediği komutu da çalıştırmadan kullanıcıya verme.
- **`git diff main..HEAD` tuzağı.** Yerel `main` güncellenmemişse denetçi eski kodu görür; göndermeden önce
  `git fetch origin && git diff --stat origin/main..HEAD` çalıştır, diff boyutu beklenen dosyayla uyuşmuyorsa
  denetimi başlatma.
- **Blok üretmek işi bırakmak değil:** elimde kalan testleri paralel sürdürürüm.
- **Tek turda "bitti" demem.** Uzun üretimlerde model yarım dosya döndürür (`finish_reason=length`); render edip ekran görüntüsü almadan "model şunu üretti" diye sunmam.
- **Çıktıyı doğrulamadan modele paye vermem:** ham cevabı dosyaya yazar, `</html>` kapanışını ve render'ı doğrular, sonra tabloyu doldururım.
- **İki modeli karşılaştırırken aynı girdiyi vermem gerekmez, ama farkı söylerim:** görsel görebilen modele görseller, göremeyene ayrıntılı yazılı brief gider; sonucu "kim daha iyi" diye değil, "neyi yaptı / neyi atladı" diye raporlarım.
- **Devam çağrısında şemayı yeniden yapıştır.** Model önceki cevabını hatırlamaz; ikinci turda kolon adlarını uydurabilir, olmayan kolonlar ekleyebilir. Her devam sorusuna tablo/kolon listesini kopyala; dönen cevapta olmayan kolon varsa **çalıştırmadan** düzelt. Raporda "aldım / düzelttim" diye ayır — ham çıktıyı "model çözdü" diye sunmam.
- **SQL/DDL çıktısı okunarak değil çalıştırılarak doğrulanır.** Modelin "demo verisi" kendi şemasına girmez (kolon adı ve enum kayması, 11 kolona 7 değer); her INSERT'i çalıştır, `N/M başarılı` diye raporla, sonra eksik parçaları kendim yaz.
