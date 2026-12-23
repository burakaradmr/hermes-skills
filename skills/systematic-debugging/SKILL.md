---
name: systematic-debugging
description: "4 aşamalı kök neden hata ayıklama: düzeltmeden önce anla."
version: 1.1.0
author: Burak Karademir
adapted_from: obra/superpowers
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [debugging, troubleshooting, problem-solving, root-cause, investigation]
    related_skills: [test-driven-development, subagent-driven-development]
---

# Sistematik Hata Ayıklama

## Genel Bakış

Rastgele düzeltmeler zaman kaybettirir ve yeni hatalar doğurur. Hızlı yamalar altta yatan sorunları örter.

**Temel ilke:** Düzeltmeye yönelmeden ÖNCE her zaman kök nedeni bulun. Semptom düzeltmeleri başarısızlıktır.

**Bu sürecin lafzını ihlal etmek, hata ayıklamanın ruhunu ihlal etmektir.**

## Demir Kural

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

Aşama 1'i tamamlamadıysanız düzeltme öneremezsiniz.

## Geri Bildirim Döngüsü Kuralı

Geri bildirim döngüsü, hata ayıklama işinin ta kendisidir. Bir teori kurmak için kod okumaya başlamadan önce, kullanıcının tam semptomunda kırmızıya dönebilecek ve hata düzeltildiğinde yeşile dönecek **sıkı** bir komut oluşturun ya da bulun. Sıkı bir döngü hızlıdır, deterministiktir, ajan tarafından çalıştırılabilir ve bu hatayı yakalayacak kadar özgüldür — yalnızca "çökmüyor" demek yeterli değildir.

Temiz bir yeniden üretim zorsa, döngüyü kurmak için orantısız çaba harcayın. Kırmızıya dönebilen bir döngü olmadan tahmin yürütmek, bu becerinin önlemek için var olduğu başarısızlık biçimidir.

## Ne Zaman Kullanılır

HERHANGİ bir teknik sorunda kullanın:
- Test hataları
- Üretim ortamındaki hatalar
- Beklenmeyen davranışlar
- Performans sorunları
- Derleme hataları
- Entegrasyon sorunları

**Özellikle şu durumlarda kullanın:**
- Zaman baskısı altındayken (acil durumlar tahmini cazip kılar)
- "Sadece şu küçük düzeltme" açık göründüğünde
- Birden fazla düzeltmeyi zaten denediğinizde
- Önceki düzeltme işe yaramadığında
- Sorunu tam olarak anlamadığınızda

**Şu durumlarda atlamayın:**
- Sorun basit görünse bile (basit hataların da kök nedenleri vardır)
- Acele ediyorsanız (aceleye gelmek yeniden çalışmayı garanti eder)
- Biri "ŞİMDİ düzeltilsin" diyorsa (sistematik yaklaşım, oradan oraya savrulmaktan daha hızlıdır)

## Dört Aşama

Bir sonraki aşamaya geçmeden önce her aşamayı TAMAMLAMANIZ gerekir.

---

## Aşama 1: Kök Neden Araştırması

**HERHANGİ bir düzeltmeyi denemeden ÖNCE:**

### 1. Hata Mesajlarını Dikkatle Okuyun

- Hata veya uyarı mesajlarının üzerinden atlamayın
- Genellikle çözümün tam kendisini içerirler
- Yığın izlerini (stack trace) eksiksiz okuyun
- Satır numaralarını, dosya yollarını ve hata kodlarını not edin

**Eylem:** İlgili kaynak dosyalarda `read_file` kullanın. Hata dizesini kod tabanında bulmak için `search_files` kullanın.

### 2. Sıkı Bir Geri Bildirim Döngüsü Kurun

- Kullanıcının tam semptomunu tek bir komutla tetikleyebiliyor musunuz?
- Komut bu hata için başarısız oluyor ve yalnızca hata düzeltildiğinde geçiyor mu?
- Tekrar tekrar çalıştırılabilecek kadar hızlı mı?
- Deterministik mi? Kararsız hatalar için, ayıklamaya yetecek kadar yüksek bir yeniden üretim oranına çıkarabiliyor musunuz?
- Yeniden üretilemiyorsa → daha fazla veri toplayın, tahmin yürütmeyin.

**Döngü kurmanın yolları — kabaca şu sırayla deneyin:**

1. Hataya ulaşan dikişte **başarısız test**: birim, entegrasyon veya uçtan uca.
2. Çalışan bir geliştirme sunucusuna karşı **HTTP betiği / curl**.
3. Fikstür girdisiyle **CLI çağrısı**, stdout/stderr çıktısını beklenen çıktıyla karşılaştırma.
4. DOM, konsol veya ağ üzerinde doğrulama yapan **başsız tarayıcı betiği** (Playwright/Puppeteer).
5. **Yakalanmış bir izi yeniden oynatma**: HAR, istek yükü, olay günlüğü, kuyruk mesajı veya webhook gövdesi.
6. Sistemin en küçük yararlı dilimini ayağa kaldırıp başarısız yolu çağıran **tek kullanımlık test düzeneği**.
7. Hata geniş bir girdi uzayında aralıklı yanlış çıktı üretiyorsa **özellik / fuzz döngüsü**.
8. Hata iki bilinen durum arasında ortaya çıktıysa `git bisect run` için uygun **ikili arama düzeneği**.
9. Eski ile yeni sürümü, iki yapılandırmayı, iki sağlayıcıyı veya iki veri kümesini karşılaştıran **fark döngüsü**.
10. Son çare olarak **insan katılımlı betik**: insan adımlarını betiğe dökün ve sonucunu yakalayın ki döngü yapılı kalsın.

**Döngü kurulduktan sonra onu sıkılaştırın:**

- Daha hızlı yapın: kurulumu önbelleğe alın, kapsamı daraltın, ilgisiz başlatmayı atlayın.
- Sinyali keskinleştirin: genel bir başarı yerine tam semptomu doğrulayın.
- Daha deterministik yapın: zamanı sabitleyin, rastgeleliği tohumlayın, dosya sistemini izole edin, ağı dondurun.

Deterministik olmayan hatalarda acil hedef mükemmellik değil, daha yüksek bir yeniden üretim oranıdır. Tetikleyiciyi 100 kez çalıştırın, paralelleştirin, yük ekleyin, zaman pencerelerini daraltın veya uyku (sleep) enjekte edin. %50 flaky hata ayıklanabilir; %1 flaky hata genellikle ayıklanamaz.

**Eylem:** Sıkı döngüyü çalıştırmak için `terminal` aracını kullanın:

```bash
# Run a specific failing test
pytest tests/test_module.py::test_name -v

# Or run a scripted repro
python scripts/repro_bug.py

# Or run a high-repetition flaky repro
for i in {1..100}; do pytest tests/test_flake.py::test_name -q || break; done
```

### 3. Son Değişiklikleri Kontrol Edin

- Buna yol açabilecek ne değişti?
- Git diff, son commit'ler
- Yeni bağımlılıklar, yapılandırma değişiklikleri

**Eylem:**

```bash
# Recent commits
git log --oneline -10

# Uncommitted changes
git diff

# Changes in specific file
git log -p --follow src/problematic_file.py | head -100
```

### 4. Çok Bileşenli Sistemlerde Kanıt Toplayın

**SİSTEM birden fazla bileşen içeriyorsa (API → servis → veritabanı, CI → derleme → dağıtım):**

**Düzeltme önermeden ÖNCE tanılama enstrümantasyonu ekleyin:**

HER bir bileşen sınırı için:
- Bileşene hangi verinin girdiğini kaydedin
- Bileşenden hangi verinin çıktığını kaydedin
- Ortam/yapılandırma yayılımını doğrulayın
- Her katmandaki durumu kontrol edin

Kanıt toplamak için bir kez çalıştırın; nerede kırıldığını gösterin.
SONRA kanıtı analiz edip başarısız bileşeni belirleyin.
SONRA o belirli bileşeni inceleyin.

### 5. Veri Akışını İzleyin

**Hata çağrı yığınının derinliklerindeyse:**

- Hatalı değer nerede oluşuyor?
- Bu işlevi hatalı değerle kim çağırdı?
- Kaynağı bulana kadar yukarı doğru izlemeyi sürdürün
- Semptomda değil, kaynakta düzeltin

**Eylem:** Referansları izlemek için `search_files` kullanın:

```python
# Find where the function is called
search_files("function_name(", path="src/", file_glob="*.py")

# Find where the variable is set
search_files("variable_name\\s*=", path="src/", file_glob="*.py")
```

### Aşama 1 Tamamlanma Kontrol Listesi

- [ ] Hata mesajları eksiksiz okundu ve anlaşıldı
- [ ] Sıkı bir döngü komutu var ve en az bir kez çalıştırıldı
- [ ] Döngü kırmızıya dönebiliyor: yakındaki bir başarısızlığı değil, kullanıcının tam semptomunu doğruluyor
- [ ] Döngü deterministik veya kararsız bir hata, ayıklamaya yetecek kadar yüksek yeniden üretim oranına sahip
- [ ] Son değişiklikler belirlendi ve gözden geçirildi
- [ ] Kanıt toplandı (günlükler, durum, veri akışı)
- [ ] Sorun belirli bir bileşene/koda izole edildi
- [ ] Kök neden hipotezleri ifade edilip test edilebilir durumda

**DURUN:** NEDEN olduğunu anlamadan Aşama 2'ye geçmeyin.

---

## Aşama 2: Örüntü Analizi

**Düzeltmeden önce örüntüyü bulun:**

### 0. Yeniden Üretimi Küçültün

Döngü kırmızıya döndüğünde, yeniden üretimi hâlâ kırmızıya dönen en küçük senaryoya indirin. Girdileri, çağıranları, yapılandırmayı, veriyi ve adımları **tek tek** çıkarın; her çıkıştan sonra döngüyü yeniden çalıştırın. Yalnızca başarısızlık için taşıyıcı olan öğeleri koruyun.

Kalan öğelerden herhangi biri çıkarıldığında döngü yeşile dönüyorsa iş tamamdır. En küçük yeniden üretim hipotez uzayını daraltır ve çoğu zaman en temiz regresyon testine dönüşür.

### 1. Çalışan Örnekler Bulun

- Aynı kod tabanındaki benzer çalışan kodu bulun
- Bozuk olana benzeyen ne çalışıyor?

**Eylem:** Karşılaştırılabilir örüntüler bulmak için `search_files` kullanın:

```python
search_files("similar_pattern", path="src/", file_glob="*.py")
```

### 2. Referanslarla Karşılaştırın

- Bir örüntüyü uyguluyorsanız, referans uygulamayı TAMAMEN okuyun
- Göz gezdirmeyin — her satırı okuyun
- Uygulamadan önce örüntüyü tam olarak anlayın

### 3. Farkları Belirleyin

- Çalışan ile bozuk olan arasında ne fark var?
- Ne kadar küçük olursa olsun her farkı listeleyin
- "Bunun önemi olamaz" diye varsaymayın

### 4. Bağımlılıkları Anlayın

- Bu başka hangi bileşenlere ihtiyaç duyuyor?
- Hangi ayarlar, yapılandırma, ortam?
- Hangi varsayımlarda bulunuyor?

---

## Aşama 3: Hipotez ve Test

**Bilimsel yöntem:**

### 1. Sıralı Yanıtlanabilir Hipotezler Oluşturun

- Herhangi birini test etmeden önce 3–5 makul hipotez üretin.
- Bunları olasılık ve yanıtlamanın maliyetine göre sıralayın.
- Her hipotezin yaptığı tahmini belirtin: "Eğer neden X ise, Y'yi değiştirmek veya gözlemlemek Z'yi gerçekleştirmelidir."
- Test edilebilir bir tahmin üretmeyen hipotezi eleyin ya da keskinleştirin.

Kullanıcı varsa, test öncesinde sıralı listeyi gösterin. Alan bilgileri sıralamayı anında değiştirebilir. Kullanıcı bilgisayar başında değilse sıralamanızla devam edin.

### 2. En Az Müdahaleyle Test Edin

- En üst sıradaki hipotezi mümkün olan en küçük sonda ile test edin.
- Her seferinde yalnızca bir değişkeni değiştirin.
- Aynı anda birden fazla şeyi düzeltmeyin.
- Mümkün olduğunda hata ayıklayıcı/REPL incelemesini tercih edin; bir kesme noktası on günlük satırından iyidir.
- Günlük ekliyorsanız, her geçici satırı `[DEBUG-a4f2]` gibi benzersiz bir önekle etiketleyin; böylece temizlik tek bir aramayla yapılır.

### 3. Devam Etmeden Önce Doğrulayın

- İşe yaradı mı? → Aşama 4
- İşe yaramadı mı? → YENİ hipotez kurun
- Üzerine daha fazla düzeltme EKLEMEYİN

### 4. Bilmediğinizde

- "X'i anlamıyorum" deyin
- Biliyormuş gibi yapmayın
- Kullanıcıdan yardım isteyin
- Daha fazla araştırma yapın

---

## Aşama 4: Uygulama

**Semptomu değil, kök nedeni düzeltin:**

### 1. Başarısız Test Durumu Oluşturun

- Mümkün olan en basit yeniden üretim
- Mümkünse otomatik test
- Düzeltmeden ÖNCE olmalı
- `test-driven-development` becerisini kullanın

### 2. Tek Bir Düzeltme Uygulayın

- Belirlenen kök nedeni ele alın
- Bir seferde TEK değişiklik
- "Burada da düzelteyim" türü iyileştirmeler yok
- Paketlenmiş yeniden düzenleme yok

### 3. Düzeltmeyi Doğrulayın

```bash
# Run the specific regression test
pytest tests/test_module.py::test_regression -v

# Run full suite — no regressions
pytest tests/ -q
```

### 4. Düzeltme İşe Yaramazsa — Üç Kuralı

- **DURUN.**
- Sayın: Kaç düzeltme denediniz?
- 3'ten azsa: Aşama 1'e dönün, yeni bilgiyle yeniden analiz edin
- **3 veya daha fazlaysa: DURUN ve mimariyi sorgulayın (aşağıdaki 5. adım)**
- Mimari tartışma yapmadan 4. düzeltmeyi denemeyin

### 5. 3+ Düzeltme Başarısız Olduysa: Mimariyi Sorgulayın

**Mimari bir soruna işaret eden örüntü:**
- Her düzeltme farklı bir yerde yeni paylaşılan durum/eşleşme (coupling) ortaya çıkarıyor
- Düzeltmeleri uygulamak "büyük çaplı yeniden düzenleme" gerektiriyor
- Her düzeltme başka yerlerde yeni semptomlar doğuruyor

**DURUN ve temelleri sorgulayın:**
- Bu örüntü esasen sağlam mı?
- "Sırf ataletle" mi ona bağlı kalıyoruz?
- Semptomları düzeltmeye devam etmek yerine mimariyi yeniden düzenlemeli miyiz?

**Daha fazla düzeltme denemeden önce kullanıcıyla görüşün.**

Bu başarısız bir hipotez DEĞİLDİR — bu yanlış bir mimaridir.

---

## Kırmızı Bayraklar — DURUN ve Süreci İzleyin

Kendinizi şöyle düşünürken yakalarsanız:
- "Şimdilik hızlı bir düzeltme, sonra incelerim"
- "X'i değiştirip işe yarıyor mu bakalım"
- "Birden fazla değişiklik ekleyip testleri çalıştırayım"
- "Testi atlayayım, elle doğrularım"
- "Muhtemelen X, hadi onu düzelteyim"
- "Tam anlamadım ama bu işe yarayabilir"
- "Örüntü X diyor ama ben farklı uyarlarım"
- "Ana sorunlar şunlar: [araştırma yapmadan düzeltmeleri listeler]"
- Veri akışını izlemeden çözüm önermek
- **"Bir deneme daha" (zaten 2+ denemişken)**
- **Her düzeltme farklı bir yerde yeni bir sorun ortaya çıkarıyor**

**Bunların HEPSİ şu anlama gelir: DURUN. Aşama 1'e dönün.**

**3+ düzeltme başarısız olduysa:** Mimariden kuşkulanın (Aşama 4, 5. adım).

## Yaygın Mazeretler

| Mazeret | Gerçek |
|---------|--------|
| "Sorun basit, sürece gerek yok" | Basit sorunların da kök nedenleri vardır. Basit hatalar için süreç hızlıdır. |
| "Acil durum, sürece zaman yok" | Sistematik hata ayıklama, dene-yanıl yöntemiyle oradan oraya savrulmaktan DAHA HIZLIDIR. |
| "Önce şunu deneyeyim, sonra incelerim" | İlk düzeltme örüntüyü belirler. En baştan doğru yapın. |
| "Düzeltmenin çalıştığını doğruladıktan sonra test yazarım" | Test edilmemiş düzeltmeler kalıcı olmaz. Önce test, bunu kanıtlar. |
| "Aynı anda birden fazla düzeltme zaman kazandırır" | Neyin işe yaradığını izole edemezsiniz. Yeni hatalara yol açar. |
| "Referans çok uzun, örüntüyü uyarlarım" | Kısmi anlama hataları garanti eder. Eksiksiz okuyun. |
| "Sorunu görüyorum, düzelteyim" | Semptomları görmek ≠ kök nedeni anlamak. |
| "Bir deneme daha" (2+ başarısızlıktan sonra) | 3+ başarısızlık = mimari sorun. Yeniden düzeltmeyin, örüntüyü sorgulayın. |

## Hızlı Başvuru

| Aşama | Temel Etkinlikler | Başarı Ölçütleri |
|-------|-------------------|------------------|
| **1. Kök Neden** | Hataları oku, yeniden üret, değişiklikleri kontrol et, kanıt topla, veri akışını izle | NE ve NEDEN olduğunu anlamak |
| **2. Örüntü** | Çalışan örnekler bul, karşılaştır, farkları belirle | Neyin farklı olduğunu bilmek |
| **3. Hipotez** | Teori kur, en az müdahaleyle test et, tek seferde bir değişken | Doğrulanmış ya da yeni hipotez |
| **4. Uygulama** | Regresyon testi oluştur, kök nedeni düzelt, doğrula | Hata çözüldü, tüm testler geçiyor |

## Hermes Agent Entegrasyonu

### Araştırma Araçları

Aşama 1'de bu Hermes araçlarını kullanın:

- **`search_files`** — Hata dizelerini bulun, işlev çağrılarını izleyin, örüntüleri konumlandırın
- **`read_file`** — Hassas analiz için kaynak kodu satır numaralarıyla okuyun
- **`terminal`** — Testleri çalıştırın, git geçmişini kontrol edin, hataları yeniden üretin
- **`web_search`/`web_extract`** — Hata mesajlarını, kütüphane belgelerini araştırın

### delegate_task ile

Karmaşık, çok bileşenli hata ayıklama için araştırma alt ajanları görevlendirin:

```python
delegate_task(
    goal="Investigate why [specific test/behavior] fails",
    context="""
    Follow systematic-debugging skill:
    1. Read the error message carefully
    2. Reproduce the issue
    3. Trace the data flow to find root cause
    4. Report findings — do NOT fix yet

    Error: [paste full error]
    File: [path to failing code]
    Test command: [exact command]
    """,
    toolsets=['terminal', 'file']
)
```

### test-driven-development ile

Hata düzeltirken:
1. Hatayı yeniden üreten bir test yazın (RED)
2. Kök nedeni bulmak için sistematik olarak ayıklayın
3. Kök nedeni düzeltin (GREEN)
4. Test, düzeltmeyi kanıtlar ve regresyonu önler

## Gerçek Dünya Etkisi

Hata ayıklama oturumlarından:
- Sistematik yaklaşım: düzeltme için 15-30 dakika
- Rastgele düzeltme yaklaşımı: 2-3 saat oradan oraya savrulma
- İlk seferde düzeltme oranı: %95'e karşı %40
- Eklenen yeni hatalar: neredeyse sıfıra karşı yaygın

**Kestirme yok. Tahmin yok. Sistematik her zaman kazanır.**
