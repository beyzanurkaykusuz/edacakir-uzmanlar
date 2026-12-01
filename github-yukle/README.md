# Psk. Eda Çakır Danışmanlık Merkezi — Uzman Kartları

Bu depo, **Psk. Eda Çakır Danışmanlık Merkezi** uzman kadrosu bağlantı sayfası ve yönetim panelini içerir.

## Dosya Yapısı
- `index.html` — Danışanların göreceği ana uzman kartları sayfası (bilgisayar ve mobil uyumlu).
- `panel.html` — Yeni uzman ekleme, düzenleme ve `data.js` dışa aktarma yönetim paneli.
- `data.js` — Tüm uzman bilgileri ve merkez iletişim ayarları (ileride doğrudan GitHub üzerinden de düzenlenebilir).
- `styles.css` — Marka renkleri, arka plan ve kart tasarımları.
- `assets/` — Resmi logo ve uzman fotoğrafları.
- `.nojekyll` — GitHub Pages'in dosyaları doğrudan yayınlaması için gerekli ayar dosyası.

## GitHub Pages ile Ücretsiz Link Alma
1. GitHub'da yeni bir repository (ör. `edacakir-uzmanlar`) oluşturun.
2. Bu klasörün içindeki tüm dosya ve klasörleri (`index.html`, `panel.html`, `styles.css`, `data.js`, `assets`, `.nojekyll`) depoya yükleyin (**Add file → Upload files**).
3. Depoda **Settings → Pages** bölümüne girin.
4. **Build and deployment → Source** kısmını `Deploy from a branch`, branch'i `main` ve klasörü `/ (root)` seçip **Save** butonuna basın.
5. 1-2 dakika içinde `https://kullaniciadiniz.github.io/edacakir-uzmanlar/` linkiniz aktif olacaktır.

## İleride Yeni Uzman Ekleme / Güncelleme
1. `assets/photos/` klasörüne yeni uzmanın fotoğrafını yükleyin.
2. Canlı sitedeki `/panel.html` sayfasından yeni uzmanı ekleyip **`data.js İndir`** butonuna basın (veya GitHub'da doğrudan `data.js` dosyasını kalem ikonuyla düzenleyin).
3. Güncellenen `data.js` dosyasını GitHub'a yüklediğinizde canlı link otomatik olarak güncellenir.
