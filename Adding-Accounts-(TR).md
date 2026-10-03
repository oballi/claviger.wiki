# Hesap ekleme

**Dil:** [[English|Adding Accounts]] · Türkçe

Popup'ı aç ve **Hesap ekle**'ye (+ düğmesi) tıkla. Üç seçenek çıkar: **Ekrandan QR tara**, **Elle gir** ve **İçe aktar**.

## Ekrandan QR tara

1. Sitenin 2FA kurulum QR'ını gösteren sekmeyi aç.
2. claviger simgesi → **Hesap ekle** → **Ekrandan QR tara**.
3. claviger görünen sekmenin görüntüsünü alır ve bir tarama sayfası açar. QR kod otomatik bulunur.
4. Hesabın yanındaki **Ekle**'ye tıkla. Bir QR birden çok hesap taşıyorsa (örneğin Google Authenticator dışa aktarımı) **Önizle ve içe aktar**'ı seç.

Bir şey bulunamazsa **Alan seçerek tara**'yı seç, QR'ın çevresine bir kutu çiz ve **Seçili alanı tara**'ya tıkla. Klavyede görüntüye odaklanıp ok tuşlarıyla kutuyu taşı, Shift ile boyutlandır.

Tarama sayfasında varsayılan olarak işaretli bir **Bu siteye bağla (alan adı)** kutusu vardır; böylece hesap, taradığın sitede **Bu site** altında görünür.

Bazı sayfalarda tarama yapılamaz. O zaman QR'ın ekran görüntüsünü al ve görsel olarak içe aktar (aşağıda).

## QR görseli: yapıştır ya da yükle

- **Yapıştır:** **Hesap ekle** ekranında bir QR görselini **Ctrl+V** ile yapıştır.
- **Yükle:** yönetim sayfasında **Yedekleme** → **İçe aktar** bölümüne bir görsel dosyası bırak ya da **Dosya seç**'i kullan. Orada da Ctrl+V ile QR görseli yapıştırabilirsin.
- Dosya seçicide desteklenen görsel türleri: PNG, JPEG, WebP, GIF. Bir seferde en fazla 20 dosya.
- QR görselleri kendi cihazında çözülür.

## Elle gir

**Elle gir**'i seç:

| Alan | Not |
| --- | --- |
| Kurulum anahtarı veya otpauth:// bağlantısı | Kurulum anahtarı (Base32: yalnızca A–Z ve 2–7) ya da tam bir `otpauth://` bağlantısı |
| Servis | Örneğin sitenin adı |
| Hesap | Örneğin kullanıcı adın ya da e-postan |
| Bu siteye bağla (alan adı) | Popup bir sitedeyken açıldıysa varsayılan olarak işaretli |

Kurulum anahtarı alanına bir **`otpauth://` bağlantısı yapıştırırsan** form kendiliğinden dolar (servis, hesap, tür ve gelişmiş değerler).

**Gelişmiş** ek ayarları gösterir. Site başka bir şey söylemiyorsa varsayılanlarda bırak:

| Ayar | Seçenekler | Varsayılan |
| --- | --- | --- |
| Tür | TOTP, HOTP, Steam | TOTP |
| Algoritma | SHA1, SHA256, SHA512 | SHA1 |
| Hane | 6, 7, 8 | 6 |
| Süre (sn) | 1–300 (yalnızca TOTP) | 30 |

Aynı adla başka bir hesap varsa claviger uyarır ve **Yine de kaydet** seçeneğini sunar. Birebir aynı hesap (aynı anahtar ve ayarlar) iki kez eklenmez.

## Steam Guard

Steam Guard kodları **Steam** türünü kullanır: **Gelişmiş** → **Tür** → **Steam**'i seç ve hesabın kurulum anahtarını gir. `encoder=steam` içeren bir `otpauth://` bağlantısı da Steam olarak tanınır. Steam hesapları içe aktarmayla da gelebilir (bkz. [[İçe ve dışa aktarma|Import and Export (TR)]]).

## HOTP (sayaç tabanlı)

**Gelişmiş** → **Tür** → **HOTP**'yi seç. HOTP hesabının popup'ta sayacı ilerletip sıradaki kodu üreten bir "yeni kod" düğmesi vardır. Bir `otpauth://hotp/...` bağlantısı yapıştırırsan içindeki sayaç kullanılır.

## Siteye bağlama

Bir siteye bağlı hesap, o sitede popup'ı açınca **Bu site** altında görünür; sayfaya da yalnızca bağlı hesaplar doldurulabilir. Bağlamanın yolları:

- Eklerken **Bu siteye bağla** işaretli kalsın.
- Popup'ta hesabın satır menüsünü aç ve **Bu siteye bağla**'yı seç.
- Yönetim sayfasında hesabı düzenle ve **Siteler** altına site ekle (Enter veya virgülle eklenir). Popup'ta **Düzenle…** **Bağlı siteler**'i gösterir ve bağlantıyı kaldırmana izin verir.

Bkz. [[Popup'ı kullanma|Using the Popup (TR)]].
