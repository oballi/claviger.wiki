# SSS ve sorun giderme

**Dil:** [[English|FAQ and Troubleshooting]] · Türkçe

### Ana parolamı unuttum.

Kurtarma kodu oluşturduysan: popup'ın kilit ekranında **Parolamı unuttum**'a tıkla, **Kurtarma kodu**'nu ve bir **Yeni ana parola** gir. Sana yeni bir kurtarma kodu verilir; eskisi geçersiz olur. Bkz. [[Yedekleme ve kurtarma|Backups and Recovery (TR)]].

Kurtarma kodu yoksa kasa açılamaz; parolayı kimse sıfırlayamaz. Dışa aktarılmış bir yedeğin varsa yeni bir kasa kurup yedeği kendi parolasıyla içe aktarabilirsin.

### Chrome eklenti klasörünü taşıdım, hesaplarım gitti.

Bu yalnızca elle kurulumda olur. **Paketlenmemiş öğe yükle** ile kurulan eklentinin verileri klasöre bağlıdır. Eklentiyi **eski klasör yolundan** yeniden yükle. Eski klasör artık yoksa yeniden kurulum yap ve dışa aktardığın yedeği içe aktar. Bkz. [[Kurulum|Installation (TR)]].

### Firefox: yeniden başlatınca eklenti kayboldu.

Sürüm zip'ini elle kurmuşsun; Firefox onu yalnızca geçici eklenti olarak kabul eder ve kapanırken kaldırır. Bunun yerine claviger'ı [Firefox Eklentileri](https://addons.mozilla.org/firefox/addon/claviger/) sayfasından kur ([[Kurulum|Installation (TR)]] sayfasındaki "Elle kurulumdan mağaza sürümüne geçiş" bölümüne bak). Zip'i kullanmaya devam edeceksen `about:debugging#/runtime/this-firefox` → **Geçici Eklenti Yükle** ile yeniden yükle; hesapların yerinde değilse içe aktarabilmek için dışa aktarılmış bir yedeğin olsun.

### Site kodlarımı kabul etmiyor.

1. **Saati kontrol et.** TOTP kodları saate bağlıdır. **Tercihler** → **Saat kontrolü** → **Kontrol et**. Bilgisayarının saati farklıysa claviger kodları buna göre düzeltir ve popup'ta "Saat farkı düzeltiliyor" yazar. **Düzeltmeyi kaldır** ile geri alabilirsin.
2. **Hesap ayarlarını kontrol et.** Site varsayılan olmayan ayarlar kullandıysa tür, algoritma, hane ve süre uymalı (eklerken **Gelişmiş**). QR'ı taramak ya da `otpauth://` bağlantısını yapıştırmak bunları doğru doldurur.
3. **Doğru kopyayı kullan.** Kopya hesapların varsa sıfırlamadan kalan eski bir kopya olabilir. [[İçe ve dışa aktarma|Import and Export (TR)]] sayfasında "Kopya hesapları bulma"ya bak.
4. **HOTP:** sayaç kaydıysa hesabın yeni kod düğmesiyle yeni bir kod üret.

### Doldurma hiçbir şey doldurmuyor.

- Yalnızca **https** sayfalarda ve yalnızca o siteye **bağlı** hesaplar için çalışır. Hesabı popup'taki satır menüsünden **Bu siteye bağla** ile bağla.
- Kısayol ve sağ tık menüsü yalnızca tek bir bağlı hesap eşleşirse doldurur. Araç çubuğu simgesinde **?** görürsen hiç ya da birden çok hesap eşleşmiştir; popup'ı aç ve istediğin hesapta **Shift+Enter**'a bas.
- Kasa kilitliyse kısayol önce popup'ı açar.

### "Yalnızca bu cihaz" mı, "Tarayıcı senkronizasyonu" mu?

| | Yalnızca bu cihaz | Tarayıcı senkronizasyonu |
| --- | --- | --- |
| Kasa nerede | Bu tarayıcının yerel deposu | Tarayıcı hesabının eşitleme alanı, oturum açtığın tüm cihazlarda |
| Boyut sınırı | – | En fazla ~100 KB |
| Şifreleme | Şifreli | Cihazdan çıkmadan önce şifrelenir; parola hiçbir yere gönderilmez |
| Cihaz değiştirme | Yedek alırsın | Kendiliğinden |

Her iki durumda da kilit ayarları, **Son silinenler** ve otomatik kopyalar her cihazda ayrı kalır, eşitlenmez. Kasa senkronizasyondayken kasayı silersen eşitlenen tüm cihazlardan silinir. Değiştirmek için **Yedekleme** → **Depolama**. Eşitleme alanı dolmak üzereyse popup bunu söyler.

### Tarayıcı senkronizasyonu yedek yerine geçer mi?

Hayır. Eşitleme, silmeler dahil kasanın aynısını taşır. Bir `.claviger` yedeği dışa aktar ve güvenli bir yerde sakla.

### "Çok fazla hatalı deneme. n sn sonra tekrar dene."

Üç hatalı paroladan sonra her deneme daha uzun bekletir, en fazla 60 saniye. Hiçbir şey silinmez.

### "Güncelleme gerekli."

Kasa daha yeni bir claviger sürümüyle oluşturulmuş. Eklentiyi güncelle; eski sürümler daha yeni bir sürümün yazdığı veriyi asla değiştirmez.

### "Kasa okunamıyor." / "Bazı hesaplar okunamadı."

Hiçbir şey silinmedi. [[Yedekleme ve kurtarma|Backups and Recovery (TR)]] sayfasındaki "Bozulmuş kasa" bölümüne ve **Hesaplar** sayfasındaki **Bakım gerekiyor.** uyarısına bak.

### Mağaza sürümleri nerede?

[Chrome Web Mağazası](https://chromewebstore.google.com/detail/claviger/lnpdgnhoakebbhkdhchedgpfnmcpadbg) ve [Firefox Eklentileri](https://addons.mozilla.org/firefox/addon/claviger/). Yeni bir sürüm, mağazalar onu incelerken [GitHub Releases](https://github.com/oballi/claviger/releases) sayfasından birkaç gün sonra mağazalara ulaşabilir.
