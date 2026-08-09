# 📖 Ruskanna - Kişisel Blog & İnceleme Platformu

Ruskanna; kişisel günlük logları, detaylı kitap ve film incelemeleri, fotoğraf galerileri, YouTube video entegrasyonları ve dinamik yönetici paneli içeren modern, minimalist ve duyarlı bir blog platformudur.

---

## ✨ Öne Çıkan Özellikler

- **Dinamik Kategori & Menü Yönetimi:** Admin panelinden istediğiniz kategoriyi ekleyebilir, düzenleyebilir veya silebilirsiniz. Elle kategori yazma zorunluluğu yoktur.
- **Gelişmiş İçerik Türleri:**
  - 📝 **Günlük Loglar:** Kişisel notlar, yazılar ve fotoğraflar.
  - 📚 **Kitap İncelemeleri:** Puanlama, artı/eksi listesi, yazar, yıl ve değerlendirme detayları.
  - 🎬 **Film İncelemeleri:** Yönetmen, puan, detaylı kriterler ve YouTube fragman/video gömme desteği.
- **Yönetici Paneli (Admin Dashboard):**
  - Güvenli giriş ekranı (**Kullanıcı Adı:** `admin`, **Şifre:** `ruskanna2026`).
  - İnceleme puanı, artı/eksi listesi ve hazır kapak görselleri ile içerik yayınlama.
  - Menü ve kategorileri yönetme paneli.
  - İstatistikler ve içerik silme / varsayılana sıfırlama işlevleri.
- **Okur Deneyimi:**
  - Favori / Yer imleri (Bookmarks) ekleme ve kaydetme.
  - Canlı yorum yapma ve beğeni sayacı.
  - Kategori ve anahtar kelime ile anlık arama / filtreleme.
  - Mobil uyumlu, estetik ve tipografik tasarım.

---

## 🚀 Yerel Kurulum (Local Setup)

Projeyi bilgisayarınızda çalıştırmak için aşağıdaki adımları takip edebilirsiniz:

```bash
# 1. Depoyu klonlayın
git clone https://github.com/kullanici-adiniz/ruskanna-blog.git

# 2. Proje klasörüne gidin
cd ruskanna-blog

# 3. Bağımlılıkları yükleyin
npm install

# 4. Geliştirici sunucusunu başlatın
npm run dev
```

Tarayıcınızda `http://localhost:3000` veya gösterilen port adresini açarak uygulamayı görüntüleyebilirsiniz.

---

## 🛠️ Derleme ve GitHub Pages Yayını

Projeyi derlemek ve canlıya almak için:

```bash
# Production derlemesi oluşturma (dist klasörüne çıktı verir)
npm run build
```

### GitHub Pages'te Yayınlama
Proje `vite.config.ts` içinde `base: './'` ayarına sahip olduğu için GitHub Pages üzerinde sorunsuz çalışır:

1. Projenizi GitHub'a yükleyin.
2. Repository ayarlarından **Settings > Pages** sekmesine gidin.
3. **Build and deployment > Source** kısmını **GitHub Actions** veya **Deploy from a branch** (`main` / `gh-pages`) olarak seçin.

---

## 🔐 Admin Giriş Bilgileri

- **Giriş URL / Butonu:** Sayfa altındaki (Footer) "Yönetici Girişi" bağlantısı veya tarayıcı adresine `#admin` ekleyerek erişilebilir.
- **Kullanıcı Adı:** `admin`
- **Şifre:** `ruskanna2026`

---

## 💻 Teknolojiler

- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS v4, Lucide Icons
- **Animasyonlar:** Motion
- **Depolama:** LocalStorage (Tarayıcı içi kalıcı veri yönetimi)
