# DRN Kozmetik - Fason Kozmetik Üretimi Web Sitesi

## 📋 Proje Hakkında

DRN Kozmetik için hazırlanmış, modern ve profesyonel tek sayfalık (single-page) web sitesi.

## ✨ Özellikler

### 🎨 Tasarım
- Modern, responsive tasarım (mobil, tablet, desktop uyumlu)
- Cosmed marka renkleri (pembe-mor gradient)
- Smooth scroll animasyonlar
- Interactive hover efektleri
- Mobile-first yaklaşım

### 📱 Bölümler
1. **Hero Section** - Dikkat çekici giriş alanı
2. **İstatistikler** - Şirket başarı metrikleri
3. **Hizmetler** - 6 farklı hizmet kategorisi
4. **Ürün Kategorileri** - 4 ana ürün grubu
5. **Hakkımızda** - Şirket tanıtımı ve değerler
6. **S.S.S.** - Sıkça sorulan sorular (accordion)
7. **İletişim** - Form, iletişim bilgileri ve harita
8. **Footer** - Detaylı footer bölümü

### 🚀 Teknik Özellikler
- ✅ SEO optimize edilmiş (meta tags, og:tags)
- ✅ Tek dosya - bağımlılık yok
- ✅ Pure HTML/CSS/JavaScript
- ✅ Font Awesome icons (emoji ile)
- ✅ Google Maps entegrasyonu
- ✅ WhatsApp float button
- ✅ Form'dan WhatsApp'a otomatik yönlendirme
- ✅ Intersection Observer ile akıllı animasyonlar
- ✅ Accordion FAQ sistemi

## 📞 İletişim Bilgileri

- **Telefon:** +90 545 292 21 02
- **WhatsApp:** +90 545 292 21 02
- **Adres:** Tuzla, İstanbul, Türkiye
- **Çalışma Saatleri:** Pazartesi-Cuma 09:00-17:00

## 🚀 Kurulum ve Kullanım

### Yerel Bilgisayarda Test Etme
1. `index.html` dosyasını çift tıklayarak tarayıcıda açın
2. Tüm özellikler offline çalışır

### Hosting'e Yükleme

#### A) Basit Hosting (Shared Hosting)
1. Web hosting sağlayıcınıza giriş yapın (örn: Turhost, Natro, Hostinger)
2. cPanel veya File Manager'ı açın
3. `public_html` veya `www` klasörüne gidin
4. `index.html` dosyasını yükleyin
5. Domain'inizi ziyaret edin

#### B) GitHub Pages (Ücretsiz)
1. GitHub hesabı oluşturun
2. Yeni repository oluşturun (örn: `drnkozmetik-website`)
3. `index.html` dosyasını yükleyin
4. Settings > Pages > Source: "main branch" seçin
5. Site otomatik yayınlanır: `https://kullaniciadi.github.io/drnkozmetik-website`

#### C) Netlify (Ücretsiz - Önerilen)
1. https://netlify.com adresine gidin
2. Hesap oluşturun
3. "Add new site" > "Deploy manually"
4. `index.html` dosyasını sürükleyip bırakın
5. Otomatik yayınlanır ve ücretsiz SSL sertifikası alır

#### D) Vercel (Ücretsiz)
1. https://vercel.com adresine gidin
2. GitHub ile giriş yapın
3. Repository'yi import edin
4. Otomatik deploy olur

## 🎯 Domain Bağlama

Alan adınız (drnkozmetik.com.tr) varsa:

### Netlify/Vercel için:
1. Dashboard'da "Domain settings" bölümüne gidin
2. "Add custom domain" tıklayın
3. Domain sağlayıcınızın DNS ayarlarına gidin
4. Verilen DNS kayıtlarını ekleyin
5. 24 saat içinde aktif olur

### Shared Hosting için:
1. Domain sağlayıcınızda nameserver'ları hosting'inize yönlendirin
2. Hosting'de domain'i ekleyin
3. Dosyaları yükleyin

## 🔧 Özelleştirme

### Renk Değiştirme
CSS'de `:root` bölümündeki değişkenleri değiştirin:
```css
:root {
    --primary-pink: #E91E63;
    --primary-purple: #9C27B0;
    --text-dark: #2c3e50;
}
```

### İletişim Bilgilerini Güncelleme
1. Telefon numarasını değiştirin: `+905452922102` → yeni numara
2. WhatsApp linklerini güncelleyin: `https://wa.me/905452922102`
3. Adres bilgisini düzenleyin
4. Google Maps iframe'ini güncelleyin

### Logo Ekleme
`<div class="logo">` içine logo image ekleyin:
```html
<div class="logo">
    <img src="logo.png" alt="DRN Kozmetik">
</div>
```

### Sosyal Medya Linkleri
Footer'daki sosyal medya linklerini aktif edin:
```html
<a href="https://facebook.com/drnkozmetik">📘</a>
<a href="https://instagram.com/drnkozmetik">📷</a>
```

## 📊 Performans

- ⚡ Sayfa yükleme: <1 saniye
- 📱 %100 mobil uyumlu
- ♿ Accessibility optimized
- 🔍 SEO friendly

## 🐛 Sorun Giderme

### WhatsApp butonu çalışmıyor
- Telefon numarasının doğru olduğundan emin olun
- Uluslararası format kullanın: +905452922102

### Harita görünmüyor
- İnternet bağlantınızı kontrol edin
- Google Maps iframe URL'sini güncelleyin

### Mobilde menü açılmıyor
- JavaScript'in aktif olduğundan emin olun
- Tarayıcı console'da hata var mı kontrol edin

## 📄 Lisans

© 2024 DRN Kozmetik. Tüm hakları saklıdır.

## 🤝 Destek

Sorularınız için:
- WhatsApp: +90 545 292 21 02
- Web: www.drnkozmetik.com.tr

---

**Not:** Bu web sitesi production-ready durumda ve direkt olarak kullanılabilir. Herhangi bir framework veya kütüphane gerektirmez.