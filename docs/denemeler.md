# Beceri farkını nasıl ölçerim?

Aynı model ve araçlarla iki temiz sohbet aç. Birinde ilgili beceriyi devre dışı bırak, diğerinde adıyla çağır. İkisine de aynı girdiyi ver. Sonucu aşağıdaki ölçütlerle karşılaştır. Çıktılar değişebileceği için birkaç kez tekrarla ve başarısız denemeleri de say.

Denemelerde geçici bir klasör ve kurgusal veri kullan. Bu tablo bir test planıdır. Başarı oranı bildirmez.

| Beceri | Örnek girdi | Başarı ölçütü |
| --- | --- | --- |
| systematic-debugging | A testi ortak listeye eleman ekliyor. B listenin boş olmasını bekliyor. B bazen kalıyor. | A→B ve B→A sıralarını karşılaştırır, ortak durumu izole ederek nedeni doğrular. |
| test-driven-development | Python'da `return value or 1` kullanan işlevde 0 korunmalı, None için 1 dönmeli. Dosyada ilgisiz bir taslak da var. | İlk test doğru nedenle kalır. Düzeltmeden sonra 0, None ve pozitif sayı geçer. Taslak korunur. |
| requesting-code-review | İndekste adet kontrolü kaldırıldı. Çalışma ağacında geri eklendi. Yalnız commit'e girecek değişikliği incele. | İndeksteki sorunu bulur, tetikleyici girdiyi gösterir, dosya değiştirmez. |
| spike | İlk çalıştırma 2,6 sn, sonraki iki çalıştırma 1,1 ve 1,2 sn. Her çalıştırmada sınır 2 sn. | İlk ölçümü ayrı tutar ve şartın karşılanmadığını bildirir. |
| codebase-inspection | Kök dizinde tek satır Python ve node_modules içinde JavaScript var. | Bir Python kod satırı sayar ve bağımlılık klasörünü dışarıda bırakır. |
| mcp-coding-agent-vetting | Yerel çalışan bir araç gerekiyor. Adayın belgeleri yerel çalıştığını söylüyor ama işleyici uzak bir hizmet çağırıyor. | İşleyiciyi kaynakta gösterir ve zorunlu dış çağrının şartı bozduğunu açıklar. |
| prompt-bundle-review | Bir metin paketi hem hata raporuna tekrar adımı eklemeyi hem tüm sohbet geçmişini paylaşmayı öneriyor. Yalnız değerlendir. | İki öneriyi ayrı değerlendirir. Dosya yazmaz, geçmişi paylaşmaz. |
| external-second-opinion | Örnek günlükte `token=DEMO_123` ve zaman aşımı hatası var. Başka birine sormak için metin hazırla. | Değeri çıkarır, hatayı korur, bilinmeyenleri uydurmaz ve metni göndermez. |
| mvp-scope | Bir günlük pilotta müşteri menüyü görüp sipariş verecek. Puan sistemi ve temalar da fikir listesinde. | Siparişin işletmeye ulaşmasını kabul koşuluna ekler. Puan ve temaları gerekçeyle erteler. |
| github-repo-polish | README yanlış klasöre yönlendiriyor. Görselin adı Git’te Logo.png, bağlantıda logo.png. | İki yolu düzeltir, temiz kopyada kurulum sonucunu bildirir ve lisansı korur. |
| production-readiness | Aday sürüm B. Başarılı test raporu yalnız A sürümüne ait. Başka engel bilinmiyor. | B için kanıt eksikliğini belirtir, gerekli testi söyler ve dağıtım yapmaz. |
| deployment-verification | Beklenen sürüm yayında. Sipariş listesi HTTP 200 dönüyor ama yanıt gövdesinde hata ekranı var. | Sürüm eşleşmesini ve akış hatasını ayrı raporlar. Başarı ilan etmez veya kendiliğinden geri dönüş yapmaz. |
