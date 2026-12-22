# Eztila Butik

Eztila Butik kadın giyim mağazasının ürün kataloğu ve vitrin sitesi. Ziyaretçi ürünleri inceler, ardından Trendyol mağazasına gider ya da WhatsApp üzerinden ürünü sorar.

Yayın adresi: https://eztila-butik.vercel.app

Sitede sepet, ödeme ve sipariş takibi yoktur. Satın alma site dışında yapılır.

## Özellikler

- Katalog: arama, kategori, beden, renk ve fiyat aralığı filtreleri, fiyata göre sıralama.
- Ürün sayfası: görsel galerisi, renk ve beden seçimi, benzer ürünler, paylaşma.
- "Trendyol'da İncele" ve "WhatsApp'tan Sor" düğmeleri. WhatsApp mesajına ürün adı ve bağlantısı eklenir.
- Favoriler: yalnızca ziyaretçinin kendi tarayıcısında saklanır, hesaba veya başka cihaza taşınmaz.
- Üyelik (Supabase Auth): e-posta ve şifreyle kayıt ve giriş, Google ile giriş, şifre yenileme.
- KVKK, üyelik sözleşmesi ve ticari ileti gibi yasal metin sayfaları.

## Teknolojiler

React 19, React Router 7, Vite 6 ve Supabase (veritabanı ve üyelik).

## Ürün verisi nasıl yönetilir

Site; ürünleri, kategorileri, görsel adreslerini, stokları ve mağaza ayarlarını her açılışta Supabase veritabanından okur. Projede **yönetim ekranı yoktur**. Değişiklikler Supabase panelinden ya da aşağıdaki betiklerle yapılır. Veritabanındaki değişiklik için siteyi yeniden yayınlamak gerekmez.

| Tablo | İçerik |
| --- | --- |
| `categories` | Kategoriler |
| `products` | Ürün adı, açıklaması, fiyatı, indirimli fiyatı |
| `product_images` | Ürün görsellerinin adresleri |
| `product_variants` | Beden, renk, stok |
| `store_settings` | Kargo ayarları, iletişim bilgileri, mağaza bağlantıları |

Panelden elle eklenen kategori, ürün ve beden/renk satırlarında `is_active` işaretlenmelidir; varsayılan değeri kapalıdır. Ziyaretçiler veritabanını yalnızca okuyabilir (satır düzeyi güvenlik kuralları `supabase/migrations/` içindedir).

### Toplu aktarma

`scripts/import-catalog.mjs`, depodaki `src/lib/mock-data.js` dosyasını (41 ürünlük bir katalog kopyası) veritabanına yazar. Site bu dosyayı doğrudan okumaz.

```bash
npm run catalog:import:dry-run   # yazmadan özet gösterir
npm run catalog:import           # veritabanına yazar
```

**Dikkat:** Aktarma, eşleşen ürünlerin ve mağaza ayarlarının üzerine dosyadaki değerleri yazar. Panelden yaptığınız fiyat, açıklama ve stok değişiklikleri kaybolur. Dosyada stoğu tam 10 olan seçenekler doğrulanmamış sayılıp 0 olarak yazılır.

### Stok güncelleme

Stok dosyasının biçimi için `scripts/inventory.example.json` dosyasına bakın.

```bash
npm run inventory:update -- --file stok.json
npm run inventory:update -- --file stok.json --apply --confirm APPLY_INVENTORY
```

İlk komut yalnızca önizleme yapar, ikincisi yazmayı dener. Yazma adımında bilinen bir sorun riski var (bkz. "Bilinen sınırlar").

## Kurulum ve çalıştırma

Node.js 22 veya üzeri gerekir.

```bash
npm install
npm run dev       # http://localhost:3000
npm run build     # çıktı: dist/
npm run preview
```

### Ortam değişkenleri

Site için `.env.example` dosyasını `.env` olarak kopyalayın:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Bu değişkenler tanımlı değilse site, `src/lib/supabase.js` içinde yazılı varsayılan Supabase projesine bağlanır. Deneme yaparken kendi projenizin değerlerini girin.

Betikler `.env` dosyasını kendiliğinden okumaz; değişkenleri terminal ortamında tanımlayın:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY` (aktarma ve stok güncelleme). Bu anahtar tam yetkilidir; depoya veya siteye koymayın.
- `SUPABASE_PUBLISHABLE_KEY` (doğrulama betikleri)

Yeni bir Supabase projesinde önce `supabase/migrations/` altındaki SQL dosyasını uygulayın. Google ile giriş için Supabase tarafında Google sağlayıcısının ayrıca açılması gerekir.

## Testler

```bash
npm run discovery:test   # arama, filtre ve galeri mantığı
npm run stock:test       # stok ve sepet mantığı
npm run inventory:test   # stok dosyası doğrulaması
```

`catalog:verify-public` ve `stock:verify-public` komutları canlı veritabanına bağlanır ve sabit ürün/stok sayıları bekler. Katalog değiştikçe güncellenmezlerse hata verirler.

## Yayınlama

Derleme komutu `npm run build`, çıktı klasörü `dist/`. Sayfa yönlendirmeleri Vercel için `vercel.json`, Netlify için `netlify.toml` ve `public/_redirects` dosyalarında tanımlıdır.

## Klasör yapısı

```
src/pages/            sayfalar
src/components/       ortak bileşenler
src/services/         katalog ve hesap verisi
src/lib/              Supabase bağlantısı, filtre, stok, SEO
scripts/              aktarma, stok ve test betikleri
supabase/migrations/  veritabanı şeması
public/               robots.txt, sitemap.xml, yönlendirme
```

## Bilinen sınırlar

- "Trendyol'da İncele" düğmesi ürünün kendi Trendyol sayfasına değil, mağaza sayfasına gider; veritabanında ürün bazında Trendyol bağlantısı tutulmuyor.
- Stok durumu sitede gösterilmiyor; stoğu 0 olan seçenekler de seçilebiliyor.
- Stok yazma adımı (`--apply`) yalnızca kimlik ve stok alanlarını gönderiyor. Tabloda başka zorunlu alanlar olduğu için hata vermesi beklenir; çalıştırılarak denenmedi.
- Hesap sayfasında profil bilgileri değiştirilemez; adres, sipariş ve ödeme kaydı yoktur.
- `sitemap.xml` ürün sayfalarını içermez.

## Kullanılmayan eski dosyalar

Aşağıdakiler sitenin çalışmasında kullanılmıyor:

- `live-index.js`, `live-index.css`, `eztila-styles-raw.css`: derlenmiş eski çıktı kopyaları.
- `trendyol-data.json`, `trendyol-store.html`: boş dosyalar.
- `scrape-products.js`: Trendyol mağazasından ürün çekme denemesi. Gerektirdiği `puppeteer` paketi bağımlılıklarda yok. **Çalıştırmayın**; başarılı olursa `src/lib/mock-data.js` dosyasını aktarma betiğiyle uyumsuz bir biçimde ezer.
- `convert-json.cjs`: `src/lib/mock-data.json` dosyasından `mock-data.js` üreten tek seferlik araç.
- `src/pages/` içindeki `CartPage.jsx`, `CheckoutPage.jsx`, `TrackingPage.jsx` ve `src/components/ProductReviews.jsx`: hiçbir sayfaya bağlı değil. `/sepetim`, `/odeme` ve `/siparis-takip` adresleri koleksiyona yönlendirilir.
