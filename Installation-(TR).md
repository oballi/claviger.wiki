# Kurulum

**Dil:** [[English|Installation]] · Türkçe

claviger'ı tarayıcının mağazasından kur. Mağaza sürümleri kendiliğinden güncellenir.

| Tarayıcı | En düşük sürüm | Mağaza |
| --- | --- | --- |
| Chrome, Edge, Brave | 116 | [Chrome Web Mağazası](https://chromewebstore.google.com/detail/claviger/lnpdgnhoakebbhkdhchedgpfnmcpadbg) |
| Firefox | 140 | [Firefox Eklentileri](https://addons.mozilla.org/firefox/addon/claviger/) |

Edge'de sorulduğunda diğer mağazalardan eklentilere izin ver.

Yeni bir sürüm, mağazalar onu incelerken [GitHub Releases](https://github.com/oballi/claviger/releases) sayfasından birkaç gün sonra mağazalara ulaşabilir.

## Elle kurulumdan mağaza sürümüne geçiş

claviger'ı bir GitHub sürümünden elle kurduysan, mağaza sürümü Chrome'da onun verilerini görmez, Firefox'ta da görmeyebilir. Hesaplarını şöyle taşı:

1. Eski claviger'da: yönetim sayfası → **Yedekleme** → **Dışa aktar** → **Şifreli claviger yedeği** (bkz. [[İçe ve dışa aktarma|Import and Export (TR)]]).
2. claviger'ı mağazadan kur ve kurulum sihirbazını tamamla.
3. Yönetim sayfası → **Yedekleme** → **İçe aktar** → yedek dosyasını seç.
4. Hesaplarının geldiğini kontrol et, sonra eski kopyayı kaldır (Chrome: `chrome://extensions`; Firefox: yeniden başlatınca kendiliğinden gider).

## GitHub sürümünden elle kurulum

Bir sürümü mağazalara ulaşmadan denemek için. Dosyaları [son GitHub sürümünden](https://github.com/oballi/claviger/releases/latest) indir.

| Tarayıcı | En düşük sürüm | Sürüm dosyası |
| --- | --- | --- |
| Chrome, Edge, Brave | 116 | `claviger-<sürüm>-chrome.zip` |
| Firefox | 140 | `claviger-<sürüm>-firefox.zip` |

### Chrome, Edge, Brave

1. `claviger-<sürüm>-chrome.zip` dosyasını indir ve silmeyeceğin bir klasöre aç. Tarayıcı eklentiyi o klasörden yükler.
2. `chrome://extensions` sayfasını aç ve **Geliştirici modu**'nu aç.
3. **Paketlenmemiş öğe yükle**'yi seç ve klasörü göster.

**Klasörün yerini değiştirme.** Eklentinin verileri bu klasöre bağlıdır. Klasörü taşır ya da adını değiştirip yeniden yüklersen tarayıcı onu başka bir eklenti sayar ve kasan orada olmaz.

### Firefox

Sürüm zip'i imzalı olmadığı için Firefox onu yalnızca **geçici eklenti** olarak kabul eder; Firefox kapanınca kaldırılır.

1. `claviger-<sürüm>-firefox.zip` dosyasını indir.
2. `about:debugging#/runtime/this-firefox` sayfasını aç.
3. **Geçici Eklenti Yükle**'yi seç ve zip dosyasını göster.

Eklenti her yeniden başlatmada kaldırıldığı için dışa aktarılmış bir yedeğin olsun (bkz. [[Yedekleme ve kurtarma|Backups and Recovery (TR)]]).

### İndirmeyi doğrula

Her sürümde dosyaların sağlama toplamlarını listeleyen bir `SHA256SUMS.txt` vardır. İndirdiğin dosyanın toplamını onunla karşılaştır, örneğin:

```sh
sha256sum claviger-<sürüm>-chrome.zip
```

### Elle kurulumu güncelleme

1. **Önce yedek al:** yönetim sayfası → **Yedekleme** → **Dışa aktar** → **Şifreli claviger yedeği** (bkz. [[İçe ve dışa aktarma|Import and Export (TR)]]).
2. **Chrome, Edge, Brave:** yeni sürümü **aynı klasöre** aç (eski dosyaların üzerine yaz), sonra `chrome://extensions` sayfasında claviger kartındaki yeniden yükle düğmesine tıkla. Yeni bir klasörden yükleme: eklentinin verileri klasöre bağlıdır.
3. **Firefox:** yeni zip'i yukarıdaki gibi geçici eklenti olarak yükle.
4. Popup'ı aç ve hesaplarının yerinde olduğuna bak. Değilse yedeğini içe aktar.

## Kaynaktan kurulum

Node.js 22+ ve pnpm 10 gerekir.

```sh
pnpm install
pnpm --filter @claviger/extension build          # Chrome  → apps/extension/.output/chrome-mv3
pnpm --filter @claviger/extension build:firefox  # Firefox → apps/extension/.output/firefox-mv3
```

- **Chrome (116+):** `chrome://extensions` → **Geliştirici modu** → **Paketlenmemiş öğe yükle** → `apps/extension/.output/chrome-mv3` klasörünü seç.
- **Firefox (140+):** `about:debugging#/runtime/this-firefox` → **Geçici Eklenti Yükle** → `apps/extension/.output/firefox-mv3` içindeki herhangi bir dosyayı seç.

Firefox paketini bir kaynak arşivinden birebir yeniden üretip bir sürümle karşılaştırmak için [docs/build-from-source.md](https://github.com/oballi/claviger/blob/main/docs/build-from-source.md) belgesine bak. Ayrıca bkz. [README](https://github.com/oballi/claviger/blob/main/README.tr.md) ve sürüm politikası [docs/versioning.md](https://github.com/oballi/claviger/blob/main/docs/versioning.md).

Sonraki adım: [[Başlarken|Getting Started (TR)]]
