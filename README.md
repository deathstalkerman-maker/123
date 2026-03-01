# Basit HTML Oyunu: Balon Patlatma

Bu proje tek dosyalık (`index.html`) basit bir oyun içerir. Amaç 30 saniye içinde çıkan balonlara dokunup mümkün olduğunca yüksek skor yapmaktır.

## Bilgisayarda çalıştırma

1. Bu klasöre girin.
2. `index.html` dosyasını çift tıklayıp tarayıcıda açın.

Alternatif olarak küçük bir sunucu ile çalıştırabilirsiniz:

```bash
python3 -m http.server 8000
```

Sonra tarayıcıdan `http://localhost:8000` adresini açın.

## Android telefona indirme / kurma

## `index.html` dosyasını nasıl indireceğim?

Eğer bu proje bir Git deposundaysa, dosyayı indirmek için en kolay yollar:

### Yöntem A: GitHub arayüzünden
1. GitHub'da `index.html` dosyasını aç.
2. Sağ üstte **Raw** (veya **Download raw file**) butonuna bas.
3. Açılan sayfada sağ üst menüden **İndir** de.

### Yöntem B: Bilgisayarda terminal ile
Proje klasöründe:

```bash
cp index.html ~/Downloads/index.html
```

Bu komut dosyayı `İndirilenler` klasörüne kopyalar.

### Yöntem C: Telefona direkt gönder
1. Bilgisayarda `index.html` dosyasını bul.
2. WhatsApp Web / Telegram Desktop / e-posta ile kendine gönder.
3. Telefonda dosyayı indirip aç.

### Seçenek 1: Sadece dosya olarak kullan (en hızlı)
1. Bilgisayardan `index.html` dosyasını WhatsApp, Telegram, e-posta veya Google Drive ile telefonunuza gönderin.
2. Telefonda dosyayı indirin.
3. Chrome ile dosyayı açın (`Dosyalar` uygulamasından dosyaya dokunabilirsiniz).
4. Chrome menüsü (`⋮`) > **Ana ekrana ekle** ile kısayol oluşturun.

> Not: Dosya direkt açıldığı için internet gerekmez.

### Seçenek 2: Mini web uygulaması (APK olmadan)
1. Oyunu bir hosting'e yükleyin (GitHub Pages, Netlify, Vercel vb.).
2. Telefonda URL'yi açın.
3. Chrome menüsü (`⋮`) > **Ana ekrana ekle**.

Böylece uygulama gibi tam ekranda kullanabilirsiniz.

### Seçenek 3: APK yapmak istersen
Eğer gerçekten Play Store dışı APK olarak kurmak istersen, bu HTML dosyasını `Capacitor` veya `Cordova` ile Android uygulamasına dönüştürebilirsin.
Genel adımlar:
1. Node.js kur
2. Capacitor projesi başlat
3. `index.html` dosyasını `www`/`dist` klasörüne koy
4. Android platformu ekle ve Android Studio'da derle

İstersen bir sonraki adımda sana bu oyun için **hazır Capacitor adımlarını** da tek tek verebilirim.
