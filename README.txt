ORAR TR PWA

YAYINA ALMA
1. ZIP dosyasını çıkarın.
2. İçindeki orar-tr-pwa klasörünün dosyalarını GitHub deponuzun kök dizinine yükleyin.
   (index.html, manifest.json, sw.js ve icons klasörü aynı seviyede olmalı.)
3. GitHub deposunda Settings > Pages bölümüne girin.
4. Deploy from a branch seçin; branch olarak main, klasör olarak /(root) seçin.
5. Kaydedin ve GitHub Pages adresinizi açın.

KURULUM
Android Chrome üzerinden yayınlanan HTTPS adresini açın.
Tarayıcı menüsünden "Uygulamayı yükle" veya "Ana ekrana ekle" seçeneğini kullanın.

ÖNEMLİ
- Uygulama, https://sites.orar.tr/register adresini iframe içinde gösterir.
- Kayıt sayfası internet bağlantısı gerektirir.
- Hedef sunucu iframe gösterimini X-Frame-Options veya Content-Security-Policy ile engelliyorsa
  iframe açılmaz. Bu engel GitHub Pages tarafındaki HTML/CSS ile aşılamaz.
- Bu paket mevcut kayıt sisteminin backend'ini değiştirmez.
