# Popup'ı kullanma

**Dil:** [[English|Using the Popup]] · Türkçe

## Kod kopyalama

- Kopyalamak için koda tıkla. Satırda **Kopyalandı** yazar.
- Pano varsayılan olarak kopyaladıktan 1 dakika sonra temizlenir (30 sn ya da hiçbir zaman da seçilebilir; bkz. [[Ayarlar|Settings (TR)]]). Bu sürede başka bir şey kopyalarsan o da silinir.
- **Sonraki kod:** bir sürenin son 7 saniyesinde sonraki kod, geçerli kodun yanında soluk görünür; o anda kopyalarsan sonraki kod kopyalanır. Süre bitmek üzereyken satırda saniye sayacı görünür.
- **HOTP** hesaplarında yeni kod üreten bir düğme vardır.

## Popup bölümleri

| Bölüm | İçinde ne var |
| --- | --- |
| Bu site | Açık sekmedeki siteye bağlı hesaplar, site adıyla. Hesap adlarından tahmin yapılmaz. |
| Sabitlenenler | Sabitlediğin hesaplar (grup yokken) |
| Tüm hesaplar | Geri kalan her şey (grup yokken) |
| Grupların | Grup kullanıyorsan her grup için açılıp kapanan bir bölüm ve **Grupsuz** |

Arama yaptığında liste **Sonuçlar**'ı gösterir. En altta **Son silinenler · n** bağlantısı silinen hesapları açar.

## Satır menüsü

Her hesabın bir menüsü vardır:

- **Bu siteye bağla** (açık site henüz bağlı değilse)
- **Sabitle** / **Sabitlemeyi kaldır**
- **Düzenle…**: servis, hesap, grup ve bağlı siteler
- **Gruba taşı** (grupların varsa)
- **Sil…**: hesap 30 gün **Son silinenler**'de kalır ve silmeden önce otomatik bir kopya alınır. Sildikten hemen sonra bir **Geri al** düğmesi çıkar (bkz. [[Yedekleme ve kurtarma|Backups and Recovery (TR)]]).

## Gruplar ve sıralama

- Grupları hesabı düzenlerken (**+ Yeni grup**) ya da yönetim sayfasında **Hesaplar** → **Gruplar** bölümünde oluştur. En fazla 30 grup, ad 1–40 karakter.
- Grubu silmek hesapları silmez; hesaplar **Grupsuz**'a geçer.
- **Sırala** sıralama modunu açar: hesapları sürükle ya da ↑ ↓ ile taşı. Başka grubun başlığına bırakınca hesap o gruba geçer. Bitince **Bitti**'ye tıkla. Açık sitenin hesabı en üstte sabit kalır.

## Arama ve klavye

Popup açılınca arama kutusu odaklanır.

| Tuş | İşlem |
| --- | --- |
| `/` ya da herhangi bir harf | Aramaya git (harfler aramaya yazılır) |
| ↑ ↓ | Hesaplar arasında gezin |
| Enter | Seçili kodu kopyala |
| Shift+Enter | Seçili kodu sayfaya doldur (yalnızca bağlı siteler) |
| Esc | Aramayı temizle; tekrar basınca popup'ı kapat |

## Görünümler

**Tercihler** → **Kod görünümü** bölümünden seçilir:

| Görünüm | Davranış |
| --- | --- |
| Normal | Kodlar görünür |
| Kompakt | Daha sıkışık bir liste |
| Gizli | Kodlar gizli kalır; göz simgesi bir kodu 10 sn gösterir, tıklayınca kopyalanır |

claviger'ı **Popup** (Küçük, Orta ya da Büyük), **Pencere** ya da **Yan panel** olarak da açabilirsin. Pencere ve yan panel, kod kopyalarken kapanmaz. Bkz. [[Ayarlar|Settings (TR)]].

## Sayfaya kod doldurma

claviger yalnızca sen istediğinde, yalnızca **https** sayfalarda ve yalnızca **sayfanın sitesine bağlı** bir hesap için kod doldurur. Yazmadan hemen önce sayfayı yeniden kontrol eder ve gizli anahtarı asla sayfaya göndermez.

Üç yol:

1. **Klavye kısayolu:** **Alt+Shift+O** ("Bu sitenin 2FA kodunu doldur").
2. **Sağ tık menüsü:** kod kutusuna sağ tıkla ve **claviger ile doldur**'u seç.
3. **Popup'ta:** hesabı seç ve **Shift+Enter**'a bas.

Notlar:

- Kısayol ve sağ tık menüsü yalnızca sayfayla eşleşen tek bir bağlı hesap varsa doldurur. Yoksa araç çubuğu simgesinde kısa süre **?** görünür; doldurma başarısız olursa **!** görünür.
- Kasa kilitliyse kısayol, kilidi açabilmen için popup'ı açar.
- Popup'tan doldururken alan bulunamazsa kod kopyalanır ("Alan bulunamadı, kod kopyalandı.").
- Bağlama alt alan adlarına da güvenir: bir siteye bağlı hesap o sitenin tüm alt alan adlarında önerilir.
- Kısayolu Chrome'da `chrome://extensions/shortcuts` adresinden, Firefox'ta eklenti yönetimi → dişli → **Eklenti kısayollarını yönet** ile değiştirebilirsin.

## Kilitleme

Hemen kilitlemek için popup başlığındaki **Kilitle**'ye tıkla. Doldurma kısayolu gibi bir **Kilitleme kısayolu** da atayabilirsin (varsayılan olarak atanmamış).
