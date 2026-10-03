# Ayarlar

**Dil:** [[English|Settings]] · Türkçe

Popup'ı aç ve **Yönetim ve ayarlar**'a (dişli simgesi) tıkla. Yönetim sayfasında dört bölüm var: **Hesaplar**, **Tercihler**, **Güvenlik** ve **Yedekleme** (Yedekleme için bkz. [[Yedekleme ve kurtarma|Backups and Recovery (TR)]] ve [[İçe ve dışa aktarma|Import and Export (TR)]]).

## Tercihler

claviger'ın nasıl göründüğü ve nasıl açıldığı. Bu ayarlar parola istemez.

### Görünüm

| Ayar | Seçenekler | Varsayılan |
| --- | --- | --- |
| Tema | Sistem, Açık, Koyu | Sistem |
| Dil | Sistem, Türkçe, English | Sistem |
| Kod görünümü | Normal, Kompakt, Gizli | Normal |

- **Tema** popup ve yönetim sayfasında birlikte uygulanır. Popup ve yönetim sayfası başlıklarında tek tıkla açık/koyu geçiş düğmesi de var.
- **Dil:** Sistem, tarayıcının dillerini izler; uymazsa İngilizce kullanılır. Tarayıcı menüsündeki ve kısayol açıklamalarındaki metinler tarayıcının diline bağlıdır ve buradan değişmez.
- **Gizli:** kodlar gizli kalır; göz simgesi bir kodu 10 sn gösterir, tıklayınca kopyalanır.

### Açılış

| Ayar | Seçenekler | Varsayılan |
| --- | --- | --- |
| Açılış biçimi | Popup, Pencere, Yan panel | Popup |
| Popup boyutu | Küçük, Orta, Büyük | Orta |

Pencere ve yan panel, kod kopyalarken kapanmaz. Popup boyutu yalnızca popup biçiminde geçerlidir; sonraki açılışta uygulanır.

### Kısayollar ve kodlar

- **Popup'ta klavye:** `/` arama, harf yaz → arama, ↑↓ gezin, Enter kopyala, Shift+Enter doldur, Esc temizle/kapat.
- **Klavye kısayolu: Alt+Shift+O** açık sitenin kodunu doldurur. Chrome'da `chrome://extensions/shortcuts` adresinden, Firefox'ta eklenti yönetimi → dişli → **Eklenti kısayollarını yönet** ile değiştirilir.
- **Kilitleme kısayolu:** varsayılan olarak atanmamış; aynı yerden bir tuş ata.
- **Saat kontrolü:** kodlar tutmuyorsa **Kontrol et**, bilgisayarının saatini bir kez Google'ın sunucusuyla karşılaştırır. Tarayıcı `www.google.com` için izin ister; istek yalnızca sen istediğinde çalışır. Saat farklıysa kodlar buna göre düzeltilir (**Düzeltmeyi kaldır** bunu geri alır). Saat doğruysa kontrol kapatılır.

## Güvenlik

Kasayı koruyan değişiklikler ana parolanı ister.

### Erişim

| Ayar | Ne yapar |
| --- | --- |
| Ana parola → **Parolayı değiştir** | Değiştirmek hesaplarına dokunmaz; yalnızca kasa anahtarı yeni parolayla korunur. En az 8 karakter. |
| Kurtarma kodu → **Kod oluştur** / **Yeni kod oluştur** | Yeni kod oluşturunca eskisi geçersiz olur. |

### Kilit

Kasa ne zaman kendiliğinden kilitlensin:

- Tarayıcı kapanınca (varsayılan)
- Tarayıcı kapanınca veya ekran kilitlenince (Firefox'ta: 5 dk boşta kalınca)
- Belirli bir süre kullanılmayınca: 15 dk, 1 saat, 4 saat
- Hiçbir zaman (bu bilgisayara erişen biri kodlarını görebilir)

### Pano ve gizli anahtarlar

| Ayar | Seçenekler | Varsayılan |
| --- | --- | --- |
| Panoyu temizle | 30 sn sonra, 1 dk sonra, Hiçbir zaman | 1 dk sonra |
| Gizli anahtarı göstermeden önce parola iste | Açık / kapalı | Açık |

- Pano temizlenmeden önce başka bir şey kopyalarsan o da silinir.
- "Gizli anahtarı göstermeden önce parola iste" açıkken bir hesabın kurulum anahtarını ve QR kodunu görüntülemek her seferinde parola ister. Kapatırsan bu bilgisayara erişen biri kasa açıkken tüm gizli anahtarları kopyalayabilir.

### Tehlikeli bölge

**Kasayı sil** tüm hesapları bu cihazdan kalıcı olarak siler (kasa tarayıcı senkronizasyonundaysa eşitlenen tüm cihazlardan). Onaylamak için **SİL** yaz. Önce yedek al.

## Yedekleme bölümündeki ayarlar

- **Depolama:** **Tarayıcı senkronizasyonuna taşı** / **Yalnızca bu cihaza taşı**. Ne kadar alan kullanıldığını da gösterir.
- **Yedek hatırlatması:** Kapalı, 14, 30 (varsayılan) ya da 90 gün.
