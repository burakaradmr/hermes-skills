# Tam kaynak denetimi — istem iskeleti ve doğrulama tablosu

Bir PR/dosyayı harici güçlü modele denetletirken kullanılan iskelet. Amaç: "temiz görünüyor" değil,
kanıtlı APPROVE/REQUEST CHANGES.

## 1. Girdi hazırlığı

```bash
git fetch origin
git diff --stat origin/main..HEAD        # beklenen dosya listesi + satır sayısı
git diff origin/main..HEAD > /tmp/pr.diff
wc -l /tmp/pr.diff                       # denetçiye söyleyeceğin sayı
```

- Tam denetimde diff **tek başına yetmez**: ana dosyayı (ör. uygulama giriş betiği) ve örnek ayarı da gönder.
- Diff'i kırpma; modelin bağlamı yetmiyorsa ikiye böl ama **hükmü tam kaynak** üzerinden al.

## 2. Model ve çağrı ayarları

| Durum | Ayar |
|---|---|
| ~1000 satır tam dosya | `max_tokens` ≥ 32000 **veya** `enable_thinking: false` |
| Cevap 0 karakter + `finish=length` | bütçeyi değil düşünmeyi kıs; sonra tekrar |
| glm-5.x | `enable_thinking` yok sayılır → 24–32k + `stream: true` |
| Uzun çağrı | arka planda çalıştır, çıktı dosyasını oku; aynı isteği tekrar gönderme |

## 3. İstem iskeleti

```
Bağımsız güvenlik/kod denetçisisin. <uygulama> kaynağının TAMAMI aşağıda — delta değil.

Doğrulanmış çekirdek davranışları (ben ölçtüm): <komut/davranış listesi>
Ölçülen test sonuçları: <N test × M sürüm, hangi senaryolar>
Önceki turda verdiğin bulgular: <id + başlık listesi> — her biri için KAPANDI/AÇIK yaz.

GÖREV: (a) Critical/High var mı, kanıtla; (b) bloklayıcı mı; (c) orta/düşük; (d) merge kararı.
Önceden var olan tasarım risklerini "onceden_var" olarak ayır, kapsam dışı bırakma.

Yalnız JSON:
{"critical_high":[{"onem":"","baslik":"","kanit":"","cozum":""}],
 "onceden_var":[""],"orta_dusuk":[""],
 "karar":"APPROVE|REQUEST CHANGES","gerekce":""}
```

## 4. Bulgu → deney doğrulama tablosu

| Denetçi iddiası | Nasıl çürütülür / doğrulanır |
|---|---|
| "Fallback indekssiz dosya bırakıyor" | İzole bir kopyada durum veritabanını salt-okunur yap, yazmayı dene: hata + diskte dosya yoksa iddia yanlış |
| "`expected_sha256: null` mevcut dosyayı ezer" | Aynı id'ye 4 paralel create: 1×201 + 3×409 ve tek dosya ise yanlış |
| "Frontmatter BOM/boşlukla atlatılır" | `\ufeff---`, ` ---`, `--- ` varyantlarıyla POST: hepsi 400 ise yanlış |
| "Config örneği açılmıyor" | Örnek ayarı gerçek çalışma yoluna çevirip `kontrol` koş: SystemExit çıkıyorsa **doğru** |
| "Gerçek dosya şemayı bozuyor" | Üretimdeki gizlilik/politika dosyasını kopyala, `kontrol` koş |

Kural: denetçinin "Critical"i deneyle çürütülmedikçe Critical sayılmaz; ama **doğrulanmış** bloklayıcı
(örnek ayar açılmıyor gibi) merge'den önce düzeltilir ve test eklenir.

## 5. Merge kapısı kontrol listesi

- [ ] Tam kaynak denetimi çalıştı (delta değil), doğru taban (`origin/main..HEAD`)
- [ ] Açık Critical/High yok; her kapatılan bulgu için test/kanıt var
- [ ] Test matrisi desteklenen tüm sürümlerde yeşil (sayı ve sürümler raporda)
- [ ] Örnek ayar + üretim ayarı ile `kontrol` geçiyor
- [ ] Dağıtım sabit commit + dosya SHA256 ile yapılabiliyor
- [ ] Merge sonrası `main` SHA'sı ve dosya özeti raporlandı
