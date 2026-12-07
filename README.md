# La'mondes Cafe & Bakery — Web Sitesi

Kafe için hazırlanmış, mobil uyumlu statik web sitesi ve Supabase tabanlı yönetim paneli. Menü, galeri ve etkinlik içerikleri veritabanından yönetilir; ziyaretçiler siteyi QR kodla açabilir.

## Özellikler

- Ana sayfa, menü, galeri, hakkımızda, iletişim ve etkinlik sayfaları
- Ürün, kategori, fiyat, stok durumu ve galeri içerikleri için yönetim paneli
- Supabase ile kimlik doğrulama, PostgreSQL veritabanı ve görsel depolama
- RLS politikaları ve veritabanı kurulum betikleri
- Menü ve web sitesi bağlantıları için QR kodlar
- GitHub Pages ve Netlify gibi statik barındırma ortamları için yapılandırma

## Gereksinimler

- Yerel önizleme için Node.js
- Canlı veriler ve yönetim paneli için yapılandırılmış bir Supabase projesi

## Yerelde çalıştırma

```bash
git clone https://github.com/tayyipefe/cafe-menu.git
cd cafe-menu
node sunucu.js
```

Site `http://localhost:4000`, yönetim girişi `http://localhost:4000/admin/login` adresinde açılır. Dosyaları doğrudan `file://` üzerinden açmak yerine yerel sunucuyu kullanın.

## Supabase kurulumu

1. Supabase projesinde `supabase/00-HEPSI-BIRDEN.sql` dosyasını çalıştırın.
2. Proje URL'si ve herkese açık `anon` anahtarını `assets/js/config.js` içindeki yapılandırmaya ekleyin.
3. Ayrıntılı kurulum ve yayınlama adımları için [`BENIOKU.md`](BENIOKU.md) dosyasını izleyin.

`service_role` anahtarını istemci tarafındaki yapılandırmaya koymayın. Yayına almadan önce kurulum rehberindeki örnek içerik ve yasal metin kontrol listesini gözden geçirin.

## Proje yapısı

- `index.html`, `menu.html`, `galeri.html`, `hakkimizda.html`, `iletisim.html`, `quiz.html` — ziyaretçi sayfaları
- `admin/` — içerik yönetim paneli
- `assets/` — stiller, tarayıcı kodu ve görseller
- `supabase/` — şema, güvenlik politikaları, başlangıç verileri ve Edge Function
- `BENIOKU.md` — ayrıntılı yönetim, kurulum ve yayınlama rehberi
