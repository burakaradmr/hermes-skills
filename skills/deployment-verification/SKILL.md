---
name: deployment-verification
description: "Dağıtım sonrasında hedef sürümü, kullanıcı akışını ve hizmetin durumunu çalışan ortamda doğrula."
version: 1.0.0
author: Burak Karademir
license: MIT
metadata:
  hermes:
    tags: [deployment, verification, operations]
    related_skills: [production-readiness, systematic-debugging]
---

# Yayın sonrası doğrulama

Beklenen commit veya imaj özeti, ortam, kullanıcı adresi, yayın zamanı ve kritik akışı kaydet. Kademeli dağıtım varsa hangi grubun yeni sürümü görmesi gerektiğini belirle.

## Üç ayrı soruyu yanıtla

1. **Hangi sürüm çalışıyor?** Dağıtım kaydıyla çalışan sürümün uygulama içindeki sürüm bilgisini veya sürüme özgü çıktısını karşılaştır. Yönetim panelinin başarılı sonucu tek başına yeterli kanıt sağlamaz. Sürüm ayırt edilemiyorsa bunu açıkça yaz.
2. **Kullanıcı işini tamamlayabiliyor mu?** Kullanıcının girdiği adresten başla. Yönlendirme sonrasındaki adres, beklenen içerik ve kritik API yanıtını kontrol et. HTTP 200 dönen giriş veya hata sayfasını başarı sayma. Önce salt okunur kontrolleri kullan. Yazma gereken akışta yalnız izinli test hesabı ve sentetik veri kullan. Gerçek ödeme veya bildirim oluşturma.
3. **Bir gerileme var mı?** Erişimin varsa benzer yükte yayın öncesi ve sonrası hata oranı, gecikme ve yeniden başlatmaları karşılaştır. Ölçüm aralığını ve örnek sayısını belirt. Trafik yoksa gerileme olmadığını iddia etme.

## Sonuç

Her kontrol için beklenen, gözlenen, zaman ve kanıt kaynağını yaz. Özel verileri çıkar. Doğrudan çelişki varsa **başarısız**, gerekli kanıt yoksa **kısmen doğrulandı**, tüm gerekli koşullar karşılandıysa **doğrulandı** de. Hiçbir kontrol yapılamadıysa **doğrulanamadı** de.

Örnek — dağıtım kaydı v2 gösteriyor ama hedef gruptaki ziyaretçi v1 görüyor. Sürüm doğrulaması başarısız. Önbellek ve trafik yönlendirmesini ayrı ayrı kontrol etmeyi öner. Yalnız doğrulama istenmişse yeniden dağıtım, geri dönüş veya önbellek temizliği yapma.
