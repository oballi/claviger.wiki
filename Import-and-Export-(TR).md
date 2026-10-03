# İçe ve dışa aktarma

**Dil:** [[English|Import and Export]] · Türkçe

İkisi de yönetim sayfasında **Yedekleme** bölümündedir. Dışa aktarma ana parolanı yeniden ister.

## İçe aktarma

**Yedekleme** → **İçe aktar** bölümüne git ve şunlardan birini yap:

- bir yedek dosyası bırak ya da **Dosya seç**'e tıkla (bir seferde en fazla 20 dosya, en fazla 5 MB),
- **Ctrl+V** ile bir QR görseli yapıştır,
- **Metin yapıştır**'ı aç, yedek metnini ya da `otpauth://` bağlantılarını yapıştır ve **Önizle**'ye tıkla.

Dosya parola korumalıysa claviger **Dosya parolası** ister. Sonra kaydetmeden önce tam olarak neyin ekleneceğini görürsün: her hesap **Yeni**, **Zaten kayıtlı** ya da neden aktarılamadığıyla işaretlenir. Hesapları seç ve **n hesabı ekle**'ye tıkla. Zaten kayıtlı hesaplar kopyalanmaz. İçe aktarmadan önce kasanın otomatik bir kopyası alınır.

### Desteklenen kaynaklar

| Kaynak | Düz | Şifreli | Not |
| --- | --- | --- | --- |
| Google Authenticator | ✓ | – | Dışa aktarma QR'ları (görsel, ekran görüntüsü ya da ekrandan tarama) veya `otpauth-migration://` bağlantıları |
| Authenticator eklentisi | ✓ | ✓ | Authenticator tarayıcı eklentisinin yedek dosyası |
| Aegis | ✓ | ✓ | |
| 2FAS | ✓ | ✓ | |
| Proton Authenticator | ✓ | ✓ | |
| Bitwarden | ✓ | – | Yalnızca şifresiz `.json` dışa aktarımı |
| andOTP | ✓ | ✓ | Şifreli yedekler için andOTP 0.6.3 veya üstü gerekir. İkili (şifreli) yedekleri tek tek seç. |
| FreeOTP+ | ✓ | – | |
| Stratum (Authenticator Pro) | ✓ | ✓ | |
| Raivo | ✓ | – | |
| claviger | – | ✓ | `.claviger` yedeği |
| `otpauth://` bağlantıları | ✓ | – | Her satıra bir bağlantı |

**Telefondaki Google Authenticator'dan:** uygulamada Dışa aktar'a dokun, çıkan QR'ın ekran görüntüsünü **İçe aktar**'a yapıştır (ya da **Ekrandan QR tara** ile ekrandan tara).

Bir dosya tanınmazsa claviger bunu söyler ve hiçbir şey eklemez.

## Dışa aktarma

**Yedekleme** → **Dışa aktar** bölümüne git ve bir biçim seç:

| Biçim | Şifreli | Ne için |
| --- | --- | --- |
| **Şifreli claviger yedeği** (önerilen) | Evet | Kendi yedeklerin ve başka cihaza taşıma. **Kasa parolasını kullan** ya da **Farklı bir parola kullan**. |
| **Aegis (şifreli)** | Evet | Aegis'te açmak. Bu dışa aktarma için seçtiğin, kasa parolasından farklı bir parola gerekir. |
| **Düz metin otpauth listesi** | Hayır | Başka bir uygulamaya hemen aktarmak |
| **Aegis (düz JSON)** | Hayır | Aegis ve diğer uygulamalar okuyabilir |

Düz dışa aktarmalar şifresizdir: dosyayı bulan herkes kodlarını üretebilir. İndirmeden önce "Gizli anahtarların açıkta olacağını anlıyorum" kutusunu işaretlemen gerekir.

`.claviger` yedeği gruplarını da saklar. Okunamayan kayıtlar yedeğe girmez ve bu sana bildirilir.

## Kopya hesapları bulma

claviger kopya hesap bulursa **Hesaplar** sayfasında "n yinelenen hesap bulundu" yazar ve **İncele** düğmesi çıkar:

- **Birebir aynı hesaplar** (aynı anahtar ve ayarlar): birini **Tut** ve **Birleştir**'e tıkla. Kalanlar **Son silinenler**'e taşınır; birleştirmeyi geri alabilirsin.
- **Aynı anahtar, farklı ayarlar:** farklı kodlar üretirler, bu yüzden birleştirilmezler.
- **Benzer adlar, farklı anahtarlar:** çoğu zaman sıfırlama sonrası kalan eski kopyadır. Hangisinin çalıştığına bak, diğerini sil.

## Hesapları telefona taşıma

Bunlar ekranda QR kod gösterir ve kısa süre sonra kendiliğinden gizlenir. Onları tarayan herkes kodlarını üretebilir; yalnızca kendi telefonunla tara ve claviger'da bir şey silmeden önce telefonda bir kodu kontrol et.

- **Tek hesap:** yönetim sayfasında hesabı düzenle ve **Telefona taşımak için QR göster**'i seç.
- **Birden çok hesap:** **Yedekleme** → **Telefona taşı (Google Authenticator biçimi)** → **Hesapları seç…** → **QR'ları göster**. Google Authenticator ve uyumlu uygulamalar bunları tarayabilir. Bu bir yedek değildir.

Google Authenticator biçiminin sınırları: yalnızca TOTP ve HOTP; 6 ya da 8 hane (7 haneli kodlar desteklenmez); TOTP için yalnızca 30 saniyelik kodlar. Steam kodları yalnızca Steam desteği olan uygulamalara (ör. Aegis) taşınabilir.
