# Tayfun — Android & GitHub Pages Kurulum Rehberi

**Tayfun**, son dakika haberlerini, altın ve döviz kurlarını, bilim, teknoloji, kültür bölümlerini ve canlı hava durumunu tek ekranda sunan **PWA (Progressive Web App)** uygulamasıdır. Play Store veya Android Studio gerekmeden **GitHub Pages** üzerinden yayınlayıp Android telefonunuza gerçek uygulama gibi yükleyebilirsiniz.

## Paket İçeriği
- `index.html` — Uygulamanın tamamı
- `manifest.json` — Android ana ekran ve tam ekran uygulama ayarları
- `sw.js` — Çevrimdışı önbellek ve kurulum desteği (Service Worker)
- `icon-192.svg` / `icon-512.svg` — Uygulama simgesi

## 1. GitHub'a Yükleme
1. [github.com](https://github.com) hesabınıza giriş yapın ve **New repository** deyin.
2. Repo adını örneğin `tayfun` yapın, **Public** seçin ve oluşturun.
3. **Add file → Upload files** seçeneğiyle bu klasördeki **tüm dosyaları** (`index.html`, `manifest.json`, `sw.js`, `icon-192.svg`, `icon-512.svg`, `README.md`) yükleyin ve **Commit changes** butonuna basın.

## 2. GitHub Pages'i Açma
1. Repo sayfasında **Settings → Pages** menüsüne girin.
2. **Source** altında `Deploy from a branch` seçin.
3. **Branch** olarak `main` ve klasör olarak `/ (root)` seçip **Save** deyin.
4. 1-2 dakika içinde uygulamanız şu adreste yayına girer:
   `https://<kullanici-adiniz>.github.io/tayfun/`

## 3. Android Telefona Uygulama Olarak Yükleme
1. Android telefonunuzda **Chrome** ile yukarıdaki GitHub Pages adresini açın.
2. Sağ üstteki **⋮ (üç nokta)** menüsüne dokunun.
3. **Uygulamayı yükle** veya **Ana ekrana ekle** seçeneğine basın.
4. **Tayfun** simgesi telefonunuzun ana ekranına gelir ve tarayıcı çubuğu olmadan tam ekran uygulama gibi açılır!
