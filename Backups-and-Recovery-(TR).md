# Yedekleme ve kurtarma

**Dil:** [[English|Backups and Recovery]] · Türkçe

claviger'da birkaç güvenlik ağı var. Cihazı ya da tarayıcı profilini kaybedersen seni yalnızca **dışa aktarılmış bir yedek** korur.

| Güvenlik ağı | Nerede durur | Neye karşı korur |
| --- | --- | --- |
| Şifreli yedek (`.claviger`) | Senin sakladığın bir dosya | Cihazın, tarayıcının ya da eklenti verilerinin kaybı |
| Otomatik kopyalar | Bu cihaz | Hatalar, kötü bir içe aktarma, bozulmuş kasa |
| Son silinenler | Bu cihaz, 30 gün | Yanlış hesabı silmek |
| Kurtarma kodu | Nereye kaydettiysen | Ana parolayı unutmak |

## Şifreli yedek

Yönetim sayfası → **Yedekleme** → **Dışa aktar** → **Şifreli claviger yedeği** → **Yedeği indir**. **Kasa parolasını kullan** ya da **Farklı bir parola kullan**'ı seç, sonra ana parolanla onayla.

Geri yüklemek için dosyayı **Yedekleme** → **İçe aktar** bölümünden içe aktar (bkz. [[İçe ve dışa aktarma|Import and Export (TR)]]). Zaten kayıtlı hesaplar kopyalanmaz.

## Yedek hatırlatması

Bir süredir yedek almadıysan küçük bir hatırlatma çıkar: **Yedekle** ya da **Şimdi değil** (7 gün gizler). Süreyi **Yedekleme** → **Yedek hatırlatması** bölümünden ayarla: Kapalı, 14, 30 (varsayılan) ya da 90 gün. Otomatik kopyalar yedek sayılmaz, çünkü aynı cihazdadır.

## Otomatik kopyalar

Her gün ve riskli işlemlerden önce (içe aktarma, silme, taşıma, geri yükleme, onarma, kurtarma, yinelenenleri birleştirme) bu cihazda kasanın şifreli bir kopyası alınır. Son 7 kopya tutulur. Boş kasanın kopyaları tutulmaz.

**Yedekleme** → **Otomatik kopyalar** onları listeler. **Geri yükle** yalnızca eksik hesapları ekler; hiçbir şey silinmez. Başka bir kasaya ait kopya, o kasanın ana parolasını ister. Kasan boşsa ve bir kopya varsa claviger "Otomatik kopyadan geri yükle" seçeneğini sunar.

## Son silinenler

Silinen hesaplar 30 gün şifreli olarak saklanır, sonra listeden kaldırılır. Başka cihazlara eşitlenmezler ve orada kod gösterilmez.

- **Popup:** en alttaki **Son silinenler · n** bağlantısı → **Geri yükle**.
- **Yönetim sayfası:** **Hesaplar** → **Son silinenler**: **Geri yükle**, **Listeden kaldır** ya da **Tümünü listeden kaldır…**.
- Sildikten hemen sonra popup **Geri al** seçeneğini sunar.

## Kurtarma kodu

Parolanı unutursan kasanı açmanın tek yolu kurtarma kodudur.

- **Oluştur ya da yenile:** **Güvenlik** → **Kurtarma kodu** → **Kod oluştur** / **Yeni kod oluştur**. Yeni kod oluşturunca eskisi geçersiz olur.
- Kodunu kaydettiğini onaylamadıysan **Güvenlik** bölümü bunu hatırlatır; **Kaydettim**'e tıkla ya da yeni bir kod oluştur.

## Parolanı unuttuysan

1. Popup'ın kilit ekranında **Parolamı unuttum**'a tıkla. Yönetim sayfası açılır.
2. **Kurtarma kodu**'nu ve bir **Yeni ana parola** gir, sonra **Kasayı aç**.
3. claviger sana yeni bir kurtarma kodu gösterir; eski kodun artık geçersizdir. Yenisini kaydet.

Kurtarma kodu yoksa unutulan parola kurtarılamaz: geliştiriciler dahil kimse onu sıfırlayamaz. Dışa aktarılmış bir yedeği geri yüklemek için de o yedeğin parolası gerekir.

## Bozulmuş kasa

Kasa okunamazsa hiçbir şey silinmez. Yönetim sayfası bozuk veriyi silmeden kenara almanı (onaylamak için **KENARA AL** yaz) ve yeni bir kasa kurmanı sağlar; sonra **Yedekleme** bölümünden bir yedeği ya da otomatik kopyayı geri yükleyebilirsin. Eklentiyi kaldırırsan bu veriler de silinir; bir yedeğin yoksa eklentiyi kaldırma ve sorunu bildir.
