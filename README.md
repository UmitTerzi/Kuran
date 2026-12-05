# Kur'an & Meal

Arapça metin ve Türkçe meali bir arada sunan, **kurulum veya dosya yükleme gerektirmeyen**, tamamen çevrimdışı çalışan Kur'an okuma uygulaması.

Uygulamayı açın ve okumaya başlayın. Arapça metin ve meal uygulamanın içinde hazır gelir.

**Canlı uygulama:** https://umitterzi.github.io/Kuran/

---

## Özellikler

- **Hazır içerik:** 114 sure, 6236 ayetin Arapça metni ve Diyanet Vakfı meali uygulamanın içine gömülüdür. Dosya indirmeye veya yüklemeye gerek yoktur.
- **Çevrimdışı çalışır:** İlk açılıştan sonra internet olmadan da kullanılabilir.
- **Telefona kurulur:** PWA olduğu için ana ekrana eklenir, uygulama gibi açılır.
- **Üç farklı gezinme:** Sure, cüz (30) veya sayfa (604) bazında okuyun. Ekranı sola/sağa kaydırarak ya da alttaki oklarla ilerleyin.
- **Arama:** Arapça metinde (harekeler ve yazım farkları yok sayılarak) veya meallerde anlık arama yapın. Eşleşmeler vurgulanır.
- **Kaydet ★:** Ayetin üstündeki yıldızla ayetleri işaretleyin, üst menüden yalnızca kaydettiklerinizi görün.
- **Paylaş:** Ayetin Arapçasını, mealini ve kaynağını arkadaşlarınıza gönderin. Telefonda cihazın paylaşım menüsü açılır, desteklemeyen tarayıcılarda metin panoya kopyalanır.
- **Çoklu meal:** İsterseniz başka mealler ekleyin, ayet kartlarında alt alta karşılaştırın veya tek bir öncelikli meal gösterin.
- **Okuma ayarları:** Arapça ve meal yazı boyutu ayrı ayrı ayarlanır. Açık ve koyu tema vardır.
- **Gizlilik:** Sunucu, hesap veya takip yoktur. Eklediğiniz mealler ve kaydettiğiniz ayetler yalnızca kendi cihazınızda saklanır.

## Kullanım

1. Uygulamayı açın. Açılış penceresindeki **Okumaya Başla** düğmesine dokunun.
2. **Sure / Cüz / Sayfa** sekmelerinden gezinme türünü seçin.
3. Arama kutusuna Arapça veya Türkçe bir kelime yazarak arayın.
4. Ayetin üstündeki **☆** ile kaydedin, **paylaş** simgesiyle gönderin.
5. Telefonunuza kurmak için açılış penceresindeki **Uygulamayı Kaydet** düğmesini kullanın. Düğme çalışmazsa tarayıcı menüsünden *Ana ekrana ekle* veya *Uygulamayı yükle* seçeneğini kullanın.

### Başka meal eklemek

1. Üst menüdeki **Meal indir** düğmesine dokunun. Google Drive'daki meal dosyaları klasörü açılır.
2. İstediğiniz meal dosyasını cihazınıza indirin.
3. Arama kutusunun yanındaki **ayarlar (sürgü) düğmesine** dokunun, **Meal Ekle** bölümünden **Meal dosyası seç** ile dosyayı seçin. İsterseniz önce meal adı yazabilirsiniz.

Eklenen mealler cihazda saklanır, **Sil** düğmesiyle kaldırılabilir. Uygulamaya gömülü meal silinemez.

## Desteklenen meal dosya biçimleri

**JSON**, aşağıdaki şemalardan biri:

```json
{ "name": "Meal adı", "verses": { "1:1": "…", "1:2": "…" } }
```

```json
{ "name": "Meal adı", "sures": [ { "number": 1, "ayetler": [[1, "…"], [2, "…"]] } ] }
```

```json
{ "name": "Meal adı", "ayahs": [ { "surah": 1, "ayah": 1, "translation": "…" } ] }
```

Doğrudan `"1:1": "…"` anahtarlarından oluşan düz nesne de kabul edilir.

**TXT**, her satırda bir ayet:

```
1:1: Rahmân ve rahîm olan Allah'ın adıyla.
1:2: Hamd, âlemlerin Rabbi Allah'a mahsustur.
```

## Dosya yapısı

```
index.html      Uygulamanın tamamı (arayüz, kod, Arapça metin ve gömülü meal)
manifest.json   PWA tanımı
sw.js           Çevrimdışı çalışmayı sağlayan service worker
icons/          Uygulama simgeleri
```

Derleme veya bağımlılık yoktur. Arayüz yazı tipleri (Inter, Scheherazade New) Google Fonts'tan yüklenir. İnternet yokken sistem yazı tipleri kullanılır.

## GitHub Pages ile yayınlama

1. Dosyaları bir GitHub deposuna yükleyin.
2. **Settings → Pages** bölümünde kaynak olarak ana dalı (`main`) ve `/ (root)` klasörünü seçin.
3. Birkaç dakika sonra uygulama `https://<kullanıcı-adı>.github.io/<depo-adı>/` adresinde yayında olur.

Güncelleme yaparken `sw.js` içindeki `CACHE_NAME` sürümünü (`kuran-meal-pwa-v3` gibi) artırın. Böylece kullanıcıların cihazındaki eski önbellek yenilenir.

Yerelde denemek için `index.html` dosyasını tarayıcıda açmanız yeterlidir. Service worker ve "uygulamayı kaydet" özelliği yalnızca `https` veya `localhost` üzerinden çalışır.

## Notlar

- Meal metinlerinin hakları ilgili yayıncı ve kurumlara aittir. Depoyu yayımlamadan önce kullandığınız Arapça metin ve meal kaynaklarının kullanım koşullarını kontrol edip bu bölüme kaynak bilgisini ekleyin.
- Hata veya öneri için depoda bir *issue* açabilirsiniz.
