# Keskin Nişancı · mobil (v26)

Telefonda yatay oynanan HTML5 keskin nişancı oyunu. Kurulum gerektirmez, internet bağlantısı olmadan da çalışır.

## GitHub Pages'e yükleme
1. Bu klasördeki tüm dosyaları deponun köküne yükle: `index.html`, `manifest.webmanifest`, `sw.js` ve üç ikon dosyası.
2. Depoda **Settings → Pages** bölümünü aç. Kaynak olarak `main` dalını ve `/ (root)` klasörünü seç.
3. Birkaç dakika sonra oyun `https://<kullanıcı-adı>.github.io/<depo-adı>/` adresinde açılır.

## Telefona uygulama gibi ekleme
- **iPhone (Safari):** Paylaş → Ana Ekrana Ekle.
- **Android (Chrome):** Menü → Ana ekrana ekle (ya da Uygulamayı yükle).

Ana ekrandan açınca oyun tam ekran çalışır ve ilk açılıştan sonra çevrimdışı da oynanır.

## Güncelleme
Yeni sürüm yüklerken `sw.js` içindeki `CACHE` adını değiştir (örneğin `keskin-nisanci-v27`). İnternet varken oyun her açılışta yeni `index.html` dosyasını çeker.

Kayıtlar (puanlar, atölye, ayarlar) telefonun tarayıcı hafızasında tutulur.
