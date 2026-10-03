# Güvenlik

**Dil:** [[English|Security]] · Türkçe

Bu sayfa [SECURITY.md](https://github.com/oballi/claviger/blob/main/SECURITY.md) dosyasının özetidir (dosya İngilizce). Depolama biçimi [docs/vault-format.md](https://github.com/oballi/claviger/blob/main/docs/vault-format.md) belgesinde anlatılır.

## Güvenlik açığı bildirme

**Güvenlik sorunlarını lütfen herkese açık issue'larda bildirme.** Gizli olarak bildir: deponun **Security** sekmesini aç ve **Report a vulnerability**'yi seç. Etkilenen sürümü ya da commit'i, tarayıcıyı ve işletim sistemini, yeniden üretme adımlarını ya da bir kavram kanıtını ve anladığın kadarıyla etkisini ekle. Hedef, bildirimleri 7 gün içinde yanıtlamak ve açıklama takvimini seninle birlikte belirlemek. İstemediğini söylemedikçe adın sürüm notlarında anılır. Güvenlik düzeltmelerini yalnızca en son 1.x sürümü alır.

## claviger neye karşı korur

| Tehdit | Koruma |
| --- | --- |
| Tarayıcı deposunun okunması (çalınan disk görüntüsü, eşitlenen profil, dosya kopyalayan zararlı yazılım) | Her hesap kaydı rastgele bir veri anahtarı altında AES-256-GCM ile şifrelenir. Bu anahtar, ana paroladan Argon2id ile türetilen bir anahtarla (varsayılan 64 MiB, 3 tur) ve istersen bir kurtarma koduyla sarılır. Kayıtlar depolama anahtarlarına bağlıdır; yerlerinin değiştirilmesi fark edilir. |
| Web sayfaları ve diğer eklentiler | Arka plan servisi yalnızca claviger'ın kendi sayfalarından gelen mesajlara yanıt verir. Kalıcı içerik betiği yoktur; doldurma, yalnızca o siteye bağladığın bir hesap için, yalnızca etkin sekmeye o anda küçük bir fonksiyon ekler. |
| Çevrimiçi parola tahmini | Üç hatalı paroladan sonra her deneme daha uzun bekletir (2 sn, iki katına çıkarak 60 sn'ye kadar). Hatalı denemeler yüzünden veri asla silinmez. |
| Omuz üstünden bakma ve gelişigüzel erişim | Dışa aktarma; parolayı, kilit tercihini, depolama alanını ya da kurtarma kodunu değiştirme parolayı yeniden ister. Gizli anahtarı göstermek de, sen kapatmadıkça ister. Her onay tek kullanımlıktır ve 60 saniye geçerlidir. |

## Kapsam dışı

- **Ele geçirilmiş tarayıcı ya da işletim sistemi.** Senin adına çalışan zararlı yazılım açık kasayı bellekten okuyabilir ya da parolanı yakalayabilir.
- **Kilitlenince belleği temizleme.** JavaScript, gizli verilerin bellekten silindiğini garanti edemez.
- **"Hiçbir zaman" kilit tercihi.** Kasa anahtarını bilerek diskte tutar; bilgisayara erişen herkes kodlarını görebilir.
- **Düz metin dışa aktarmalar.** Tasarım gereği şifresiz gizli anahtarlar içerir.

## Bilinen sınırlar (1.0 için kabul edilenler)

- **Çevrimdışı tahmin.** Deneme sınırı yalnızca arayüzü yavaşlatır. Kasa başlığının bir kopyasını ele geçiren biri Argon2id hızında çevrimdışı tahmin yapabilir; güçlü bir parola kullan.
- **Veri anahtarı değişmez:** parola ya da kurtarma kodu değişince veri anahtarı yenilenmez. Başlığın eski bir kopyası ve eski parola, o anahtarla korunan veriyi hâlâ açar. Anahtar yenileme 1.0 sonrasına planlandı.
- **Depoya yazabilenler.** Tarayıcının eklenti deposuna yazabilen biri silinmiş bir hesabı geri getirebilir ya da bir düzenlemeyi geri alabilir. Veriyi okuyamaz ya da sahtesini üretemez.
- **Kilit ayarları ve "Gizli anahtarı göstermeden önce parola iste"** veri anahtarıyla mühürlenir ve bu cihazda kalır. Depoya yazabilen biri en fazla eski bir mühürlü değeri geri yükleyebilir ya da bir süre veya ekran kilidi tercihini "Tarayıcı kapanınca"ya düşürebilir; değişiklik Ayarlar'da görünür.
- **Eşitlenen kasalar mühürlü kilit kaydını paylaşır**; aynı kasayı kullanan cihazlar arasında geçerlidir.
- **Doldurma alt alan adlarına güvenir.** Bağlı bir sitenin her alt alan adı kabul edilir; ana makine düzeyinde bağlama planlandı.

Tam metin için SECURITY.md dosyasına bak.

## Gizlilik

Hesap, sunucu ya da analitik yok. Kasa, tarayıcı eşitlemesini açmadıkça tarayıcının yerel deposunda kalır; açsan bile yalnızca şifreli veri eşitlenir. Tek ağ isteği, senin başlattığın isteğe bağlı saat kontrolüdür ve `www.google.com`'a bir kez bağlanır. Uzaktan kod ya da yazı tipi yüklenmez.

## Sağlamlaştırma

- Kriptografi yalnızca WebCrypto ve `hash-wasm` ile; kendi yazılmış ilkel yok.
- Sıkı bir eklenti içerik güvenliği politikası.
- Bağımlılıklar lockfile ile sabitlenir ve en azda tutulur.
- İçe aktarılan ve depolanan veri şemalar ve sınırlarla doğrulanır; hata mesajları asla gizli ya da çözülmüş veri içermez.

## İzinler

| İzin | Neden |
| --- | --- |
| `storage` | Şifreli kasayı, yerel kopyaları ve ayarları tutmak |
| `alarms`, `idle` | Kilit zamanlayıcıları, ekran kilidini algılama ve günlük yerel kopyalar |
| `activeTab`, `scripting` | Yalnızca sen istediğinde açık sayfaya kod yazmak |
| `clipboardWrite` | Kod kopyalamak |
| `contextMenus` | Sağ tık menüsündeki "claviger ile doldur" |
| `offscreen` (Chrome) | Seçtiğin süre sonunda panoyu temizlemek; arka plan servisinin panoya erişimi yok |
| `sidePanel` (Chrome) | O açılış biçimini seçersen claviger'ı yan panelde göstermek |
| `www.google.com` (isteğe bağlı) | Yalnızca saat kontrolünü çalıştırdığında istenir |
