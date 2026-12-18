# Arapça Öğren – APK Derleme Rehberi

Bu klasör, telefonuna kuracağın Android uygulamasının tam kaynak kodudur
(640 kayıt: 432 kelime, 64 fiil, 144 cümle).

## Yol 1 (önerilen): GitHub ile bulutta derle – bilgisayara bir şey kurmadan

1. https://github.com adresinde ücretsiz hesap aç, **New repository** de, adı `arapca-ogren` olsun (Private olabilir).
2. Bu klasörün **içindekileri** repoya yükle: depoda **Add file → Upload files** ile tüm dosyaları sürükle.
   - Gizli klasör olan `.github` da yüklenmeli (içinde `workflows/android.yml` var).
   - Yükleme sırasında `.github` görünmüyorsa ZIP'i bilgisayarında açıp `.github` klasörünü ayrıca sürükle.
3. Üstteki **Actions** sekmesine gir → **APK derle** → **Run workflow**.
4. Yaklaşık 5-8 dakika sonra yeşil tik çıkınca çalıştırmaya tıkla, en alttaki **Artifacts** bölümünden **ArapcaOgren-APK** dosyasını indir (zip içinde `app-debug.apk`).
5. APK'yı telefona aktar, aç. Telefon "bilinmeyen kaynaklardan yükleme" izni isteyecek, izin ver. Kurulumda Play Protect uyarısı çıkarsa **Yine de yükle** de.

Derleme kırmızı hata verirse Actions sayfasındaki hata satırlarını bana yapıştır, düzeltelim.

## Yol 2: Kendi bilgisayarında (Android Studio)

Gerekenler: Node.js 18+, Android Studio, JDK 17.

```
npm install
cp node_modules/@capacitor/core/dist/capacitor.js www/capacitor.js
npx cap add android
```
Sonra `android/app/src/main/AndroidManifest.xml` içinde `</manifest>` satırından önce şu izinleri ekle:
RECORD_AUDIO, POST_NOTIFICATIONS, VIBRATE, RECEIVE_BOOT_COMPLETED, SCHEDULE_EXACT_ALARM, USE_EXACT_ALARM
(`<uses-permission android:name="android.permission.RECORD_AUDIO" />` biçiminde).
```
npx cap sync android
npx cap open android      # Android Studio açılır → Build > Build APK(s)
```

## İlk açılışta
- **Bildirim izni** ve **mikrofon izni** istenecek, ikisine de izin ver.
- **Arapça ses:** Telefon Ayarlar → Genel yönetim → Metinden konuşmaya → Google → Arapça ses verisini indir.
- **Konuşma tanıma:** Google uygulaması yüklü ve güncel olmalı. Arapça (ar-SA) genelde internet ister; çevrimdışı için Ayarlar → Google → Ses → Çevrimdışı konuşma tanıma → Arapça indir.
- **Bildirim gelmezse:** Ayarlar → Uygulamalar → Arapça Öğren → Pil → "Sınırsız" yap (Xiaomi/Samsung/Huawei'de pil tasarrufu bildirimleri geciktirebilir).

## Dosya yapısı
- `www/` – uygulamanın kendisi (`app.js`, `style.css`, `data.js` = tüm kelime/cümle verisi)
- `.github/workflows/android.yml` – bulutta APK üreten adımlar
- `resources/` – uygulama ikonu
- `capacitor.config.json`, `package.json` – Capacitor ayarları

## İçeriği değiştirmek
`www/data.js` içindeki kayıtlar `{id, t, c, ar, tr, tk}` biçimindedir
(t: w=kelime, v=fiil, s=cümle; c=kategori; ar=Arapça; tr=okunuş; tk=Türkçe). Düzenleyip repoya yüklediğinde yeni APK derlenir.
