# Tüm depo denetimi düzeltmelerini yere indirmek

Tüm depo denetimi bulgular üretir; bu, sahibinin `main` dalında sürprizle karşılaşmadan
güvenebileceği commit'lere nasıl dönüştükleridir.

## 1. Dal aç, asla main değil

```bash
git checkout -b <konu>-duzeltmeleri
```

Dalı inceleme turuna göre değil düzeltme sınıfına göre adlandır (kapı sağlamlaştırma,
kimlik doğrulama, ayrıştırma). Sahibi inceler ve birleştirir; sana söylenmedikçe varsayılan
dala asla push etme.

## 2. Bulguları tek tek dönüştür, kaynak ve test aynı commit'te

Commit'leri dosyaya göre değil uyumlu değişime göre grupla. Bir düzeltme commit'i üretim
düzenlemesini **ve** bunu kanıtlayan doğrulamayı taşır; böylece herhangi bir commit temizce
geri alınabilir.

```bash
git add src/<gate>.js src/test/<gate>.test.js
git commit -m "fix(<area>): <behavior in one line>" -m "<why the old behavior was wrong>"
```

İncelemede iyi okunan sıra: önce davranış düzeltmeleri, sonra onları keskinleştiren testler,
ardından kalan sınırları belirten dokümanlar.

## 3. Doğru bir düzeltme genellikle test paketini kırar — sinyal budur

Denetim "bir test güvenlik açığını kodluyor" bulduysa, kodu düzelttiğin an test paketi
kırılır. Beklenen hata listesi:

- tehlikeli davranışı beklenen olarak doğrulayan test,
- aynı kestirmeye dayanan her uçtan uca test.

Bu doğrulamaları güvenli davranışa göre güncelle ve eski kodda başarısız olacak bir gerileme
testi ekle. Eski bir testi yeşile çevirmek için ürünü geriye doğru "düzeltme".

## 4. Fail-closed dönüşümleri açık bir olumsuz sinyal gerektirir

İzin veren bir dalı redde çevirmek, gerçek trafiği kırma olasılığı en yüksek değişikliktir.
İşe yarayan kalıp:

- kötü: bir kararın *yokluğunu* ret say (`if (result.empty) deny`). Meşru "görüş yok, geçir"
  durumu da çıktı üretmez, bu yüzden artık her normal çağrı başarısız olur.
- iyi: üreticinin geçişi açıkça belirtmesini sağla (başlatıldığı bir env bayrağı altında
  `{"pass": true}` işareti), böylece boş çıktı gerçekten üreticinin çöktüğü anlamına gelir.

Kural: kanıt yokluğu yalnızca üreticinin konuşması gerektiğinde hatadır. Önce işareti ekle,
sonra tüketiciyi boşta redde çevir ve her iki yol için de bir test tut.

## 5. Kapsam kontrolünün ondan kaçan araçları kapsadığını kanıtla

Araç adı listesine bağlı bir dosya kapsamı kontrolü, dosya yolu bildirmeyen her aracı (MCP
yazıcıları, üçüncü taraf entegrasyonları) tamamen denetimsiz bırakır. Bir kapsam etkinken bu
araçları geçirmek yerine reddet ve gerçek bir çağrıyla doğrula: planlanan yol geçer, yolsuz
yazıcı kararlı bir neden koduyla reddedilir ve aynı ailenin salt okunur bir varyantı yine de
geçer.

## 6. Yalnızca yerelde değil uzakta da doğrula

```bash
git push -u origin <branch>
gh api repos/<owner>/<repo>/branches/<branch> --jq '.name + " @ " + .commit.sha[0:7]'
gh api "repos/<owner>/<repo>/commits?sha=<branch>&per_page=4" --jq '.[] | .sha[0:7] + "  " + (.commit.message | split("\n")[0])'
```

Dalgı, uç SHA'yı, test sayılarını (geçen/başarısız/atlanan) ve PR bağlantısını bildir.
"Atlanan" için raporda bir gerekçe olmalı — genellikle CI'ın kurmadığı bir çalışma zamanına
ihtiyaç duyan tarayıcı testleri.

## 7. Hâlâ açık olanı belirt

Denetim temiz bir sağlık raporu değildir. Depoda kasıtlı olarak kapatmadığın boşlukları
(kimlik doğrulamasız yerel sunucu, atlanan tarayıcı testleri, testsiz kurulum aracı, UI
testlerindeki kaynak metin doğrulamaları) listeleyen kısa bir `docs/<topic>-notes.md` tut ve
README'nin güvenlik bölümünden buna bağlantı ver. Sahibinin, ürünün garantilerini daha iyi
bilen bir kitleye fazla iddia etmesini engelleyen budur.
