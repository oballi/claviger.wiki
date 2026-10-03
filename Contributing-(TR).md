# Katkıda bulunma

**Dil:** [[English|Contributing]] · Türkçe

Hata bildirimleri, düzeltmeler, çeviriler ve fikirler memnuniyetle karşılanır. Pull request açmadan önce [CONTRIBUTING.md](https://github.com/oballi/claviger/blob/main/CONTRIBUTING.md) dosyasını oku (dosya İngilizce). Proje [Davranış Kuralları](https://github.com/oballi/claviger/blob/main/CODE_OF_CONDUCT.md)'na uyar.

- **Güvenlik sorunları** herkese açık issue'larla değil, [SECURITY.md](https://github.com/oballi/claviger/blob/main/SECURITY.md) üzerinden bildirilir.
- **Büyük değişiklikler** (yeni özellikler, biçim değişiklikleri, yeni izinler): önce bir issue aç.
- Katkıların MIT Lisansı altında lisanslanır.

## Proje yapısı

| Yol | Ne |
| --- | --- |
| `packages/core` | Platformdan bağımsız TypeScript: OTP algoritmaları, şifreli kasa, içe ve dışa aktarma. Tarayıcı API'si kullanmaz. |
| `packages/ui` | Ortak React arayüzü (popup ve yönetim sayfaları) ve mesaj sözleşmesi |
| `apps/extension` | Tarayıcı eklentisi (WXT): arka plan servisi, tarayıcı entegrasyonu ve testler |

## Derleme ve test

Node.js 22+ ve pnpm 10 gerekir.

```sh
pnpm install
pnpm test        # tüm birim testleri
pnpm typecheck
pnpm lint        # eslint + prettier --check
pnpm coverage    # eşikler: satır/ifade/fonksiyon %90, dal %85
pnpm format      # commit'ten önce çalıştır

pnpm --filter @claviger/extension build          # Chrome  → apps/extension/.output/chrome-mv3
pnpm --filter @claviger/extension build:firefox  # Firefox → apps/extension/.output/firefox-mv3
```

Tek bir paketin testleri: `pnpm --filter @claviger/core test <desen>`.

## Temel kurallar (kısaca)

- `packages/core` platformdan bağımsız kalır: `chrome.*` ya da `browser.*` API'si yok.
- Davranış değişikliklerinde önce testi yaz; her hata düzeltmesi, düzeltme olmadan başarısız olan bir testle gelir.
- Kriptografi yalnızca WebCrypto ve `hash-wasm` ile.
- Güvenilmeyen girdi yalnızca `CoreError` fırlatabilir; hiçbir hesap sessizce düşürülmez; hata mesajlarına ya da kayıtlara gizli veri girmez.
- Depolamadaki uyumsuz değişiklikler biçim sürümünü artırır ve mevcut kasaları veri kaybı olmadan taşır ([docs/vault-format.md](https://github.com/oballi/claviger/blob/main/docs/vault-format.md)).
- Önce bir issue'da konuşmadan yeni izin eklenmez.
- Arayüz metinleri çeviri sözlüklerinde durur; her anahtar her dilde bulunmalı.

## Commit'ler ve pull request'ler

- [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:` (istersen kapsamla, ör. `fix(core): …`).
- Her pull request tek bir konu. `pnpm test`, `pnpm typecheck` ve `pnpm lint` geçmeli; CI bunları her PR'da çalıştırır.
- Neyi değiştirdiğini ve nasıl test ettiğini yaz. Arayüz değişikliklerine ekran görüntüsü ekle.

Sürümleme SemVer'e uyar: [docs/versioning.md](https://github.com/oballi/claviger/blob/main/docs/versioning.md).

## Çeviriler

claviger İngilizce ve Türkçe gelir. Yeni bir dil eklemek için [docs/i18n.md](https://github.com/oballi/claviger/blob/main/docs/i18n.md) belgesini izle. Kısaca:

1. `packages/ui/src/i18n/xx.ts` (popup metinleri) ve `packages/ui/src/manage/i18n/xx.ts` (yönetim metinleri) dosyalarını ekle.
2. Dili `packages/ui/src/i18n/locales.ts` içinde kaydet (`LOCALES` ve `LANGUAGE_VALUES`).
3. Sözlükleri `i18n.tsx` ve `manage/i18n/index.ts` içinde kaydet.
4. Tarayıcı düzeyindeki metinler (eklenti adı, sağ tık menüsü, kısayol açıklamaları) için `apps/extension/public/_locales/xx/messages.json` ekle.
5. `apps/extension/test/i18n-split.test.ts` içindeki anahtar eşleşme testleri geçmeli.

Eksik her anahtar için İngilizce kullanılır.
