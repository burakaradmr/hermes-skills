---
name: production-readiness
description: "Yayın öncesinde aday sürümün canlıya çıkmaya hazır olup olmadığını kanıtlarla değerlendir."
version: 1.0.0
author: Burak Karademir
license: MIT
metadata:
  hermes:
    tags: [release, operations, readiness]
    related_skills: [requesting-code-review, deployment-verification]
---

# Yayın öncesi karar

Aday sürümü, hedef ortamı, çalışan sürümü ve kritik kullanıcı işlemini belirle. Tek değişikliğin kod incelemesiyle tüm sürümün yayın kararını ayır. Değerlendirme sırasında canlıya dağıtım yapma.

## Risklere göre kanıt topla

Önce iki sürümün farkını ve dağıtım tanımını incele. Yalnız ilgili kontrolleri seç.

| Alan | Aranacak kanıt |
| --- | --- |
| Derleme | Aday commit ile eşleşen çıktı, gerekli testler ve kritik akışın deneme ortamındaki sonucu |
| Yapılandırma | Gerekli ayar adları, servis erişimi ve eksik ayarda davranış. Gizli değerleri rapora alma. |
| Veri değişikliği | Eski ve yeni uygulamanın geçiş sırasında aynı şemayla çalışması, veri kurtarma veya ileri düzeltme planı |
| İşletim | Kullanıcı hatasını gösterecek ölçüm, mevcut referans değer, yayını durdurma koşulu ve sorumlu |
| Geri dönüş | Önceki sürümün erişilebilirliği ve yeni veriyle uyumluluğu, geri dönüşün nasıl doğrulanacağı |

Her satırı geçti, başarısız, bilinmiyor veya ilgisiz olarak işaretle. Kanıtın kaynağını ve hangi sürüme ait olduğunu yaz. Önceki commit'in başarılı testlerini yeni aday için kullanma.

## Karar

- **Beklet** — kritik bir koşul başarısız. Etkiyi ve engeli kaldıracak en küçük adımı belirt.
- **Kanıt eksik** — kritik bir koşul doğrulanamadı. Gereken testi veya kaydı belirt.
- **Hazır** — kritik koşulların tamamı doğrulandı. Kalan riskleri ve yayın sonrası ilk doğrulamayı yaz.

Örnek — yeni sürüm eski uygulamanın okuduğu sütunu kaldırıyor. Eski imaja dönmek sütunu geri getirmeyecek. Önce iki sürümle uyumlu geçişi doğrula, o zamana kadar yayını beklet.
