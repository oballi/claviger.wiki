# claviger

**Chrome ve Firefox için açık kaynak 2FA doğrulayıcı.** claviger TOTP, HOTP ve Steam Guard kodlarını kendi cihazındaki şifreli bir kasada tutar; bir site kod istediğinde doğru kodu önüne getirir.

**Dil:** [[English|Home]] · Türkçe

> **Durum: 1.0.** claviger'ı [GitHub Releases](https://github.com/oballi/claviger/releases/latest) sayfasından indirebilirsin. Tarayıcı mağazası sayfaları hazırlanıyor. Her durumda dışa aktarılmış bir yedeğin olsun.

## Öne çıkanlar

| Alan | Ne sunar |
| --- | --- |
| Kodlar | Her biri için geri sayımlı TOTP, HOTP ve Steam Guard kodları |
| Bu site | Bir siteye bağladığın hesaplar, o sitedeyken en üstte görünür; adlardan tahmin yapılmaz |
| İstediğinde doldurma | Alt+Shift+O ya da kod kutusuna sağ tıklayıp "claviger ile doldur"; yalnızca bağlı https siteler |
| Hesap ekleme | Ekrandaki QR'ı tara, görsel dosyası kullan, görsel yapıştır (Ctrl+V) ya da kurulum anahtarını yaz |
| Düzen | Gruplar, sabitlenmiş hesaplar, arama, sürükle-bırak sıralama modu |
| Güvenlik | Her hesap AES-256-GCM ile şifreli, ana parola (Argon2id), isteğe bağlı kurtarma kodu, ayarlanabilir otomatik kilit |
| Güvenlik ağları | Son silinenler (30 gün), günlük şifreli yerel kopyalar (son 7'si tutulur), yedek hatırlatması |
| Taşıma ve yedek | Google Authenticator, Aegis, 2FAS, Bitwarden ve diğer uygulamalardan içe aktarma (bkz. [[İçe ve dışa aktarma|Import and Export (TR)]]); `.claviger`, Aegis ya da `otpauth://` olarak dışa aktarma; QR ile telefona taşıma |
| Gizlilik | Hesap, sunucu ya da analitik yok; tek ağ isteği isteğe bağlı saat kontrolü |

## Sayfalar

- [[Kurulum|Installation (TR)]]: GitHub sürümünden kurulum, sağlama toplamları, güncelleme
- [[Başlarken|Getting Started (TR)]]: kurulum sihirbazı ve popup'ın temelleri
- [[Hesap ekleme|Adding Accounts (TR)]]: QR tarama, görseller, elle giriş, Steam, HOTP
- [[Popup'ı kullanma|Using the Popup (TR)]]: kopyalama, Bu site, arama, klavye, görünümler, doldurma
- [[İçe ve dışa aktarma|Import and Export (TR)]]: desteklenen kaynaklar ve biçimler, kopya hesaplar, telefona taşıma
- [[Yedekleme ve kurtarma|Backups and Recovery (TR)]]: yedekler, otomatik kopyalar, son silinenler, kurtarma kodu
- [[Güvenlik|Security (TR)]]: güvenlik modeli, bilinen sınırlar, izinler, bildirim
- [[Ayarlar|Settings (TR)]]: Tercihler ve Güvenlik sekmeleri
- [[SSS ve sorun giderme|FAQ and Troubleshooting (TR)]]
- [[Katkıda bulunma|Contributing (TR)]]

## Bağlantılar

- Depo: https://github.com/oballi/claviger
- Sürümler: https://github.com/oballi/claviger/releases
- Güvenlik politikası: [SECURITY.md](https://github.com/oballi/claviger/blob/main/SECURITY.md)
- Değişiklik günlüğü: [CHANGELOG.md](https://github.com/oballi/claviger/blob/main/CHANGELOG.md)
