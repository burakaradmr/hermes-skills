---
name: test-driven-development
description: "TDD: RED-GREEN-REFACTOR döngüsü; önce test, sonra kod."
version: 1.1.0
author: Burak Karademir
adapted_from: obra/superpowers
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [testing, tdd, development, quality, red-green-refactor]
    related_skills: [systematic-debugging, subagent-driven-development]
---

# Test Odaklı Geliştirme (TDD)

## Genel Bakış

Önce testi yazın. Başarısız olduğunu izleyin. Geçmesi için en az düzeyde kod yazın.

**Temel ilke:** Testin başarısız olduğunu izlemediyseniz, doğru şeyi test ettiğini bilemezsiniz.

**Kuralların lafzını ihlal etmek, kuralların ruhunu ihlal etmektir.**

## Ne Zaman Kullanılır

**Her zaman:**
- Yeni özellikler
- Hata düzeltmeleri
- Yeniden düzenleme
- Davranış değişiklikleri

**İstisnalar (önce kullanıcıya sorun):**
- Tek kullanımlık prototipler
- Üretilen kod
- Yapılandırma dosyaları

"Sadece bu seferlik TDD'yi atlayayım" mı düşünüyorsunuz? Durun. Bu bir mazeret üretmedir.

## Demir Kural

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Testten önce kod mu yazdınız? Silin. Baştan başlayın.

**İstisna yok:**
- "Referans" olarak saklamayın
- Test yazarken onu "uyarlamayın"
- Ona bakmayın
- Silmek, silmek demektir

Testlerden sıfırdan uygulayın. Nokta.

## RED-GREEN-REFACTOR Döngüsü

### RED — Başarısız Test Yazın

Ne olması gerektiğini gösteren tek bir en küçük test yazın.

**İyi test:**
```python
def test_retries_failed_operations_3_times():
    attempts = 0
    def operation():
        nonlocal attempts
        attempts += 1
        if attempts < 3:
            raise Exception('fail')
        return 'success'

    result = retry_operation(operation)

    assert result == 'success'
    assert attempts == 3
```
Net isim, gerçek davranışı test eder, tek şeyi sınar.

**Kötü test:**
```python
def test_retry_works():
    mock = MagicMock()
    mock.side_effect = [Exception(), Exception(), 'success']
    result = retry_operation(mock)
    assert result == 'success'  # What about retry count? Timing?
```
Belirsiz isim, gerçek kodu değil mock'u test eder.

**Gereksinimler:**
- Test başına tek davranış
- Açık ve tanımlayıcı isim (İsimde "ve" mi var? Bölün)
- Gerçek kod, mock değil (gerçekten kaçınılmaz değilse)
- İsim davranışı tanımlar, uygulamayı değil

### RED'i Doğrulayın — Başarısız Olduğunu İzleyin

**ZORUNLU. Asla atlamayın.**

```bash
# Use terminal tool to run the specific test
pytest tests/test_feature.py::test_specific_behavior -v
```

Doğrulayın:
- Test başarısız oluyor (yazım hatalarından kaynaklanan hatalar değil)
- Hata mesajı beklenen mesaj
- Başarısız oluyor çünkü özellik henüz yok

**Test hemen geçiyor mu?** Mevcut davranışı test ediyorsunuz. Testi düzeltin.

**Test hata mı veriyor?** Hatayı düzeltin, doğru şekilde başarısız olana kadar yeniden çalıştırın.

### GREEN — En Az Kod

Testi geçirecek en basit kodu yazın. Fazlası değil.

**İyi:**
```python
def add(a, b):
    return a + b  # Nothing extra
```

**Kötü:**
```python
def add(a, b):
    result = a + b
    logging.info(f"Adding {a} + {b} = {result}")  # Extra!
    return result
```

Özellik eklemeyin, başka kodu yeniden düzenlemeyin veya testin ötesinde "iyileştirme" yapmayın.

**GREEN'de hile yapmak serbest:**
- Dönüş değerlerini sabit kodlayın
- Kopyala-yapıştır yapın
- Kodu çoğaltın
- Uç durumları atlayın

Bunları REFACTOR'ta düzelteceğiz.

### GREEN'i Doğrulayın — Geçtiğini İzleyin

**ZORUNLU.**

```bash
# Run the specific test
pytest tests/test_feature.py::test_specific_behavior -v

# Then run ALL tests to check for regressions
pytest tests/ -q
```

Doğrulayın:
- Test geçiyor
- Diğer testler hâlâ geçiyor
- Çıktı temiz (hata veya uyarı yok)

**Test başarısız mı?** Kodu düzeltin, testi değil.

**Diğer testler başarısız mı?** Regresyonları hemen düzeltin.

### REFACTOR — Temizleyin

Yalnızca yeşile döndükten sonra:
- Tekrarı kaldırın
- İsimleri iyileştirin
- Yardımcı işlevler çıkarın
- İfadeleri sadeleştirin

Bu sırada testleri yeşil tutun. Davranış eklemeyin.

**Yeniden düzenleme sırasında testler başarısız olursa:** Hemen geri alın. Daha küçük adımlar atın.

### Tekrarlayın

Sıradaki davranış için sıradaki başarısız test. Her seferinde bir döngü.

## Yatay Dilimlerden Kaçının

Önce tüm testleri yazıp sonra tüm uygulamayı **yazmayın**. Bu yatay dilimlemedir: RED, "hayal edilmiş bir yığın test yazmak" hâline gelir; GREEN ise "yığını geçirmek" olur. Testler, uygulama hangi davranışın ve arayüzün gerçekten önemli olduğunu size öğretmeden önce tasarlandığı için kırılgan testler üretir.

Bunun yerine dikey iz mermileri kullanın:

```text
WRONG:
  RED:   test1, test2, test3, test4
  GREEN: impl1, impl2, impl3, impl4

RIGHT:
  RED→GREEN: test1→impl1
  RED→GREEN: test2→impl2
  RED→GREEN: test3→impl3
```

İz mermisi, tek bir uçtan uca davranış dilimidir. Yolun çalıştığını kanıtlar, arayüz hakkında size bilgi verir ve bir sonraki testi az önce öğrendiklerinize dayandırır.

## Sıra Neden Önemli

**"Çalıştığını doğrulamak için testleri sonra yazarım"**

Koddan sonra yazılan testler hemen geçer. Hemen geçmek hiçbir şeyi kanıtlamaz:
- Yanlış şeyi test ediyor olabilir
- Davranışı değil uygulamayı test ediyor olabilir
- Unuttuğunuz uç durumları kaçırabilir
- Hatayı yakaladığını hiç görmediniz

Test önce yazmak, testin başarısız olduğunu görmenizi zorlar ve böylece gerçekten bir şeyi test ettiğini kanıtlar.

**"Tüm uç durumları zaten elle test ettim"**

Elle test etmek gelişigüzeldir. Her şeyi test ettiğinizi düşünürsünüz ama:
- Neyi test ettiğinize dair kayıt yoktur
- Kod değiştiğinde yeniden çalıştıramazsınız
- Baskı altında durumları unutmak kolaydır
- "Denememde çalıştı" ≠ kapsamlı

Otomatik testler sistematiktir. Her seferinde aynı şekilde çalışırlar.

**"X saatlik çalışmayı silmek israftır"**

Batık maliyet yanılgısı. O zaman zaten geçti. Şimdiki seçiminiz:
- Silip TDD ile yeniden yazmak (yüksek güven)
- Tutup testleri sonradan eklemek (düşük güven, muhtemelen hatalı)

"İsraf", güvenemediğiniz kodu korumaktır.

**"TDD dogmatiktir, pragmatik olmak uyarlamak demektir"**

TDD pragmatiktir:
- Commit'ten önce hataları yakalar (sonradan ayıklamaktan daha hızlı)
- Regresyonları önler (testler kırılmaları anında yakalar)
- Davranışı belgeler (testler kodun nasıl kullanılacağını gösterir)
- Yeniden düzenlemeyi mümkün kılar (serbestçe değiştirin, testler kırılmaları yakalar)

"Pragmatik" kestirmeler = üretimde hata ayıklama = daha yavaş.

**"Sonradan yazılan testler aynı hedeflere ulaşır — önemli olan ruh, tören değil"**

Hayır. Sonradan yazılan testler "Bu ne yapıyor?" sorusunu yanıtlar. Önce yazılan testler "Bu ne yapmalı?" sorusunu yanıtlar.

Sonradan yazılan testler, uygulamanızdan etkilenir. Gerekeni değil, yaptığınızı test edersiniz. Önce yazılan testler, uygulamaya geçmeden önce uç durumların keşfedilmesini sağlar.

## Yaygın Mazeretler

| Mazeret | Gerçek |
|---------|--------|
| "Test etmek için çok basit" | Basit kod da bozulur. Test 30 saniye sürer. |
| "Sonra test ederim" | Hemen geçen testler hiçbir şey kanıtlamaz. |
| "Sonradan test etmek aynı hedeflere ulaşır" | Sonradan test = "bu ne yapıyor?"; önce test = "bu ne yapmalı?" |
| "Zaten elle test ettim" | Gelişigüzel ≠ sistematik. Kayıt yok, yeniden çalıştırılamaz. |
| "X saati silmek israf" | Batık maliyet yanılgısı. Doğrulanmamış kodu tutmak teknik borçtur. |
| "Referans olarak saklayayım, testleri önce yazarım" | Onu uyarlarsınız. Bu, sonradan test etmek demektir. Silmek silmek demektir. |
| "Önce biraz keşfetmem gerek" | Tamam. Keşfi çöpe atın, TDD ile başlayın. |
| "Test zor = tasarım belirsiz" | Testi dinleyin. Test etmesi zor = kullanması zor. |
| "TDD beni yavaşlatır" | TDD hata ayıklamadan daha hızlıdır. Pragmatik = önce test. |
| "Elle test daha hızlı" | Elle test uç durumları kanıtlamaz. Her değişiklikte yeniden test edersiniz. |
| "Mevcut kodun testi yok" | Onu iyileştiriyorsunuz. Dokunduğunuz kod için test ekleyin. |

## Kırmızı Bayraklar — DURUN ve Baştan Başlayın

Bunlardan birini yaptığınızı fark ederseniz, kodu silin ve TDD ile yeniden başlayın:

- Testten önce kod
- Uygulamadan sonra test
- Test ilk çalıştırmada hemen geçiyor
- Testin neden başarısız olduğunu açıklayamama
- Testlerin "sonradan" eklenmesi
- "Sadece bu seferlik" diye mazeret üretmek
- "Zaten elle test ettim"
- "Sonradan test etmek aynı amaca hizmet eder"
- "Referans olarak saklarım" ya da "mevcut kodu uyarlarım"
- "Zaten X saat harcadım, silmek israf"
- "TDD dogmatik, ben pragmatik davranıyorum"
- "Bu farklı çünkü..."

**Bunların HEPSİ şu anlama gelir: Kodu silin. TDD ile baştan başlayın.**

## Doğrulama Kontrol Listesi

İşi tamamlandı olarak işaretlemeden önce:

- [ ] Her yeni işlev/metot için bir test var
- [ ] Uygulamadan önce her testin başarısız olduğunu izledim
- [ ] Her test beklenen nedenle başarısız oldu (yazım hatası değil, eksik özellik)
- [ ] Her testi geçirmek için en az düzeyde kod yazdım
- [ ] Tüm testler geçiyor
- [ ] Çıktı temiz (hata veya uyarı yok)
- [ ] Testler gerçek kodu kullanıyor (mock'lar yalnızca kaçınılmazsa)
- [ ] Uç durumlar ve hatalar kapsandı

Tüm kutuları işaretleyemiyor musunuz? TDD'yi atladınız. Baştan başlayın.

## Takıldığınızda

| Sorun | Çözüm |
|-------|-------|
| Nasıl test edeceğimi bilmiyorum | İstediğiniz API'yi yazın. Önce doğrulama ifadesini yazın. Kullanıcıya sorun. |
| Test çok karmaşık | Tasarım çok karmaşık. Arayüzü sadeleştirin. |
| Her şeyi mock'lamak gerekiyor | Kod çok eşleşmiş (coupled). Bağımlılık enjeksiyonu kullanın. |
| Test kurulumu çok büyük | Yardımcı işlevler çıkarın. Hâlâ karmaşıksa tasarımı sadeleştirin. |

## Hermes Agent Entegrasyonu

### Testleri Çalıştırmak

Her adımda testleri çalıştırmak için `terminal` aracını kullanın:

```python
# RED — verify failure
terminal("pytest tests/test_feature.py::test_name -v")

# GREEN — verify pass
terminal("pytest tests/test_feature.py::test_name -v")

# Full suite — verify no regressions
terminal("pytest tests/ -q")
```

### delegate_task ile

Uygulama için alt ajanlar görevlendirirken TDD'yi hedefte zorunlu kılın:

```python
delegate_task(
    goal="Implement [feature] using strict TDD",
    context="""
    Follow test-driven-development skill:
    1. Write failing test FIRST
    2. Run test to verify it fails
    3. Write minimal code to pass
    4. Run test to verify it passes
    5. Refactor if needed
    6. Commit

    Project test command: pytest tests/ -q
    Project structure: [describe relevant files]
    """,
    toolsets=['terminal', 'file']
)
```

### systematic-debugging ile

Hata mı buldunuz? Onu yeniden üreten başarısız bir test yazın. TDD döngüsünü izleyin. Test, düzeltmeyi kanıtlar ve regresyonu önler.

Test olmadan hataları asla düzeltmeyin.

## Test Karşıtı Örüntüler

- **Gerçek davranış yerine mock davranışını test etme** — mock'lar etkileşimleri doğrulamalı, test edilen sistemin yerini almamalı
- **Uygulama ayrıntılarını test etme** — iç metot çağrılarını değil, davranışı/sonuçları test edin
- **Yalnızca mutlu yol** — uç durumları, hataları ve sınırları her zaman test edin
- **Kırılgan testler** — testler yapıyı değil davranışı doğrulamalı; yeniden düzenleme onları kırmamalı

## Son Kural

```
Production code → test exists and failed first
Otherwise → not TDD
```

Kullanıcının açık izni olmadan istisna yok.
