# Kur'an & Meal — Çevrimdışı Çoklu Meal Okuyucu (PWA)

Kur'an-ı Kerim metnini farklı meallerle karşılaştırarak okumak, yerel `JSON` / `TXT` meal dosyalarını yönetmek ve çevrimdışı çalışmak için tasarlanmış tek sayfalık **Progressive Web App (PWA)** uygulaması.

## Özellikler

- **Çevrimdışı Çalışma & Ana Ekrana Kurulum:** `manifest.json` ve `sw.js` (`Service Worker`) ile uygulama kabuğu ve yazı tipleri önbelleğe alınır; mobil ve masaüstü tarayıcılarda bağımsız (`standalone`) pencere olarak kurulabilir.
- **Çoklu Meal Yönetimi:** Yeni meal dosyaları yüklendiğinde mevcut kütüphane silinmez. JSON ve TXT meal formatları ayrıştırılarak ayet anahtarı (`sure:ayet`, örn. `2:255`) üzerinden eşleştirilir.
- **Karşılaştırma Modları:** Tüm yüklü mealleri tek bir ayet kartı altında kaynak adıyla birlikte **Alt Alta** karşılaştırabilir veya **Tek Meal** görünümüne geçip öncelikli meali belirleyebilirsiniz.
- **Sure, Cüz ve Sayfa Gezinmesi:**
  - Sure (`1–114`)
  - Cüz (`1–30`)
  - Sayfa (`1–604`)
- **Arapça ve Meal Arama:** Arapça metinlerde hareke ve harf varyasyonlarını normalize eden arama ile meal metinlerinde eşzamanlı arama.
- **Kaydedilen Ayetler & Yazı Boyutu Kontrolü:** Ayet kaydetme/filtreleme, açık/koyu tema, ayrı Arapça ve meal font boyutu ayarları.
- **Yedekleme ve Dışa Aktarma:**
  - Arapça veri birleştirme ve `JSON` indirme
  - Aktif meali `JSON` veya `TXT` olarak indirme
  - Tüm verileri ve ayarları kapsayan **Tam Yedek JSON** içe/dışa aktarımı

## Proje Yapısı

```text
.
├── index.html          # Ana uygulama arayüzü, durum yönetimi ve veri işleme mantığı
├── manifest.json       # PWA manifest yapılandırması
├── sw.js               # Çevrimdışı önbellekleme ve ağ yedekleme Service Worker'ı
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── icon-maskable-512.png
```

## Kurulum ve Çalıştırma

Service Worker ve PWA kurulum özelliklerinin tarayıcı güvenlik politikaları gereği `https://` veya `http://localhost` üzerinden çalışması gerekir.

### Yerel Olarak Çalıştırma

Herhangi bir statik sunucu ile klasörü ayağa kaldırabilirsiniz:

```bash
# Python ile
python3 -m http.server 8080

# veya Node.js (npx) ile
npx serve .
```

Ardından tarayıcıda `http://localhost:8080` adresini açın.

### Canlı Ortama Yayınlama

Dosyaları (klasör yapısını koruyarak) **GitHub Pages**, **Cloudflare Pages**, **Netlify** veya **Vercel** gibi statik hosting servislerine yükleyerek mobil cihazlardan **Ana Ekrana Ekle / Uygulamayı Yükle** seçeneğiyle kurabilirsiniz.

## Desteklenen Veri Formatları

### 1. Arapça Metin (`JSON`)
`by_page/001.json` benzeri `ayahs` dizisi içeren sayfa yapıları, `surahs` içeren yapılar veya tekil ayet/sayfa nesneleri içe aktarılabilir:

```json
{
  "page": 1,
  "printed_page": 1,
  "juz": 1,
  "ayahs": [
    {
      "surah": 1,
      "ayah": 1,
      "sajda": false,
      "text": "...",
      "text_unicode": "..."
    }
  ]
}
```

### 2. Meal Dosyaları (`JSON` veya `TXT`)
- **JSON:** `verses` (`{ "1:1": "..." }`), `sures` dizisi, `ayahs` dizisi veya doğrudan `"1:1": "..."` anahtar-değer çiftleri desteklenir.
- **TXT:** Her satırda `sure:ayet: meal metni` (veya `|` / sekme ayracı) biçimindeki satırlar işlenir:

```text
1:1: Rahmân ve Rahîm olan Allah'ın adıyla.
1:2: Hamd, âlemlerin Rabbi Allah'a mahsustur.
```

## Lisans

Bu projeyi kendi ihtiyaçlarınıza göre düzenleyebilir ve dağıtabilirsiniz; repo köküne tercih ettiğiniz lisansı (örneğin `MIT`) ekleyebilirsiniz.