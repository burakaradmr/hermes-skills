# Kişisel ajan API'si — özellik kıyas matrisi

Bir OSS MCP/SSH ajanını kendi API'nle kıyaslarken bu boyutları ayrı ayrı ölç. Her satırda iki kanıt
bulunmalı: adayın dosya:satırı ve bizim dosya:satırımız. Yoksa "daha iyi" demeyiz.

## Boyutlar ve kod probları

### 1. Kalıcı shell / oturum
- Aday: `grep -rnE 'persistent|session|Map\(|cleanup|idle|PTY|requestShell' <repo>/src | head -30`
- Bak: oturum nesnesi yeniden kullanılıyor mu, idle temizliği var mı, komutlar arası cwd/env taşınıyor mu,
  PTY var mı, zaman aşımında SIGINT.
- Bizim karşılığımız genelde `systemd-run --scope` tek atım; komutlar arası durum taşınmaz. Bunu "yok" yaz.

### 2. Terminal deneyimi
- Profil mi keyfi argv mi? `shell`/`install` profili var mı? Ağ yalnızca install'da mı açık?
- İç içe `parameters.args` düzleştiriliyor mu; yoksa zorunlu argüman 422 döner.
- Arka plan işi + artımlı çıktı (`tail`, `offset`) var mı; yoksa uzun build'lerde model kör kalır.

### 3. Çıktı / token bütçesi
- `grep -rnE 'maxBytes|MAX_OUTPUT|truncat|maxBuffer|compact|JSON.stringify' <repo>/src | head -20`
- İyi desen: akış başına bayt sınırı + süreç öldürme, kesimde "N bayt kesildi" ipucu, kompakt JSON,
  cursor/pagination. Kötü desen: sessiz `[:N]` kesimi ve UTF-8'in ortadan bölünmesi.
- Bizde genelde tek sabit (ör. 64 KiB) vardır; çağrı başına bütçe ve ipucu yoksa "kısmi" işaretle.

### 4. Aşamalı araç keşfi
- `grep -rnE 'search_tools|get_tool_schema|list_tool|invoke_tool|minimal|custom' <repo>/src | head -20`
- Ölç: tam şema sayısı vs meta-araç sayısı. 50+ şemayı her turda yüklemek yerine 3-5 meta-araç
  (kategori → arama → şema → çağrı) varsa token kazancı gerçektir; ama istemci/plugin desteği gerekir.

### 5. Teşhis
- `grep -rnE 'diagnos|health|critical|disk|memory|load' <repo>/src | head`
- Kritik eşik ve `critical_issues` var mı? Bizim `status` alanları temel kalıyorsa "kısmi" yaz.

### 6. Dosya aktarımı
- `grep -rnE 'sftp|rsync|upload|download|checksum|compress|highWaterMark' <repo>/src | head -25`
- Yerel API'de aktarım yoksa bu satır "kapsam dışı" olabilir; kullanıcı uzak VPS yönetmeyecekse öneriye çevirme.

### 7. Kimlik/host-key güvenliği
- `grep -rnE 'hostVerifier|known_hosts|fingerprint|AcceptAny|TOFU|strictHostKey' <repo>/src | head -20`
- Varsayılan `AcceptAny` ise "kod var" deme; TOFU/known_hosts varsayılan mı, env ile mi açılıyor yaz.
- Bizim yerel sandbox'ımız (bwrap) bu eksenin karşılığı değildir; ayrı satırda göster.

### 8. Yerel izolasyon, onay, audit
- `grep -rnE 'bwrap|sandbox|approval|audit|capability|session_revoke' <repo>/src <repo>/app | head -20`
- SSH istemcilerinde genelde komut sandbox'ı yoktur; hesap sınırına güvenirler. Bizde bwrap + onay + audit
  varsa bu bizim üstünlüğümüzdür, ama aynı satırda "onlarda yok" diye yazmak için kod taraması gerekir.

### 9. Bakım / test
- Test sayısı, CI, lisans, son push, yıldız. Yıldız tek başına puan değil.
- Lisanssız repo: kod kopyalanamaz; yalnızca desen. MIT: port maliyeti stack'e göre yazılır.

## Lisans hızlı kararı

| Durum | Yeniden kullanım |
|---|---|
| MIT / Apache-2.0 | Kod alınabilir; telif ve lisans metni korunur |
| AGPL-3.0 | Ağ üzerinden kullanımda kaynak sunma yükümlülüğü; çoğu kişisel API için uygun değil |
| LICENSE yok / `license` alanı boş | Varsayılan telif; kod alınamaz, yalnızca clean-room desen |

## Önceliklendirme

- **P0:** yüksek günlük fayda, düşük/orta emek (çıktı kesim ipucu, artımlı job çıktısı, teşhis eşikleri).
- **P1:** yüksek fayda, yüksek emek (kalıcı shell, aşamalı keşif + plugin sürümü).
- **P2:** yalnızca kullanıcı gerçekten ihtiyaç duyuyorsa (uzak SSH, SFTP/rsync, bağlantı havuzu).
- **Önermediklerim:** vault, çok kullanıcılı RBAC, kontrol düzlemi onayı, tüneller, DB ajanları, Windows/PowerShell,
  kurumsal politika — kişisel tek kullanıcılı ajanda karmaşıklık maliyeti faydadan büyük.
