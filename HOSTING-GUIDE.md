# 🚀 DRN Kozmetik Web Sitesi - Hosting Talimatları

## Hızlı Başlangıç

Web siteniz hazır! Şimdi yayına almak için 4 kolay seçeneğiniz var.

---

## Seçenek 1: Netlify (ÖNERİLEN - ÜCRETSİZ) ⭐

### Neden Netlify?
✅ Tamamen ücretsiz
✅ Otomatik SSL sertifikası (HTTPS)
✅ Hızlı CDN
✅ Kolay domain bağlama
✅ 5 dakikada yayında

### Adım Adım:

1. **Netlify'a Git**
   - https://netlify.com adresine git
   - "Sign up" ile hesap aç (GitHub, GitLab veya email ile)

2. **Site Yükle**
   - Ana sayfada "Add new site" butonuna tıkla
   - "Deploy manually" seç
   - `index.html` dosyasını sürükle bırak

3. **Yayınlandı! 🎉**
   - 10 saniye içinde siteniz yayında
   - Size verilen link: `https://random-name-123.netlify.app`

4. **Domain Bağla (Opsiyonel)**
   - Site settings > Domain management
   - "Add custom domain" tıkla
   - `www.drnkozmetik.com.tr` yaz
   - Verilen DNS kayıtlarını domain sağlayıcınıza ekle
   - 24 saat içinde aktif

### Domain DNS Ayarları
```
Tip: A Record
Host: @
Value: 75.2.60.5

Tip: CNAME
Host: www
Value: your-site.netlify.app
```

---

## Seçenek 2: Vercel (ÜCRETSİZ)

### Adım Adım:

1. **Vercel'e Git**
   - https://vercel.com
   - GitHub ile giriş yap

2. **Dosyaları Yükle**
   - "Add new" > "Project"
   - "Upload" seç
   - Klasörü sürükle bırak

3. **Deploy**
   - "Deploy" butonuna tıkla
   - 30 saniye içinde hazır!

---

## Seçenek 3: GitHub Pages (ÜCRETSİZ)

### Adım Adım:

1. **GitHub Hesabı**
   - https://github.com
   - Hesap oluştur

2. **Repository Oluştur**
   - "New repository"
   - İsim: `drnkozmetik-website`
   - Public seç
   - "Create repository"

3. **Dosya Yükle**
   - "uploading an existing file" linkine tıkla
   - `index.html` dosyasını sürükle
   - "Commit changes"

4. **Pages Aktif Et**
   - Settings > Pages
   - Source: "main" branch seç
   - Save

5. **Site Adresi**
   - `https://kullaniciadi.github.io/drnkozmetik-website`

---

## Seçenek 4: Shared Hosting (ÜCRETLI)

### Türk Hosting Firmaları
- **Turhost**: turhost.com
- **Natro**: natro.com
- **Hostinger**: hostinger.com.tr

### Adım Adım:

1. **Hosting Satın Al**
   - En ucuz paket yeterli (yıllık ~200-500 TL)
   - Domain dahil paket tercih et

2. **cPanel'e Giriş**
   - Hosting sağlayıcı mail atacak
   - cPanel linkine tıkla
   - Kullanıcı adı ve şifre ile gir

3. **Dosya Yükleme**
   - "File Manager" aç
   - `public_html` klasörüne git
   - Varsa `index.html`'i sil
   - "Upload" butonuna tıkla
   - Yeni `index.html` dosyasını yükle

4. **Domain Ayarları**
   - Domain sağlayıcıda nameserver'ları güncelle
   - Hosting'in nameserver'larını kullan
   - 24-48 saat içinde aktif

---

## 🔧 Domain Bağlama (Detaylı)

### Domain Nerede Alınır?
- **GoDaddy Turkey**: godaddy.com/tr-tr
- **Turhost**: turhost.com
- **Natro**: natro.com

### drnkozmetik.com.tr Domain'i Bağlama:

#### Netlify/Vercel için:
1. Netlify/Vercel dashboard'a git
2. Site settings > Domain
3. "Add custom domain"
4. `drnkozmetik.com.tr` yaz

5. Domain sağlayıcınıza git:
   - DNS yönetimi bölümü
   - Mevcut kayıtları sil
   - Netlify/Vercel'in verdiği kayıtları ekle

```
Örnek Netlify DNS:
A Record: @ → 75.2.60.5
CNAME: www → your-site.netlify.app
```

#### GitHub Pages için:
1. Repository settings > Pages
2. Custom domain: `drnkozmetik.com.tr`
3. Save

4. Domain sağlayıcıda:
```
A Record: @ → 185.199.108.153
A Record: @ → 185.199.109.153
A Record: @ → 185.199.110.153
A Record: @ → 185.199.111.153
CNAME: www → kullaniciadi.github.io
```

---

## ✅ Kontrol Listesi

Yayına almadan önce kontrol et:

- [ ] index.html dosyası hazır mı?
- [ ] Telefon numaraları doğru mu? (+905452922102)
- [ ] WhatsApp linkleri çalışıyor mu?
- [ ] Google Maps görünüyor mu?
- [ ] Mobilde düzgün görünüyor mu?
- [ ] Tüm linkler çalışıyor mu?

---

## 🐛 Sık Karşılaşılan Sorunlar

### "Site açılmıyor"
- 24-48 saat bekle (DNS yayılması)
- Tarayıcı cache'i temizle (Ctrl+F5)
- Farklı tarayıcı dene

### "HTTPS hatası"
- Netlify/Vercel otomatik SSL verir (30 dk bekle)
- GitHub Pages için "Enforce HTTPS" aktif et

### "WhatsApp butonu çalışmıyor"
- Telefon numarasını kontrol et
- Format: `+905452922102` (+ ve ülke kodu şart)

### "Domain bağlanmıyor"
- DNS kayıtlarını kontrol et
- 48 saat bekle
- Domain sağlayıcıya destek talebi aç

---

## 💡 İpuçları

1. **Ücretsiz ile başla**: İlk önce Netlify dene
2. **Domain sonra**: Önce test et, sonra domain bağla
3. **Yedek al**: `index.html` dosyasını her zaman yedekle
4. **SSL kullan**: HTTPS her zaman açık olsun
5. **Analytics**: Google Analytics ekle (isteğe bağlı)

---

## 📞 Yardım

### Hosting desteği için:
- **Netlify**: https://docs.netlify.com
- **Vercel**: https://vercel.com/docs
- **GitHub**: https://docs.github.com/pages

### Web sitesi desteği:
- WhatsApp: +90 545 292 21 02

---

## 🎯 Sonraki Adımlar

1. ✅ Hosting'i seç ve siteyi yükle
2. ✅ Domain'i bağla (varsa)
3. ✅ Test et (mobil + desktop)
4. ✅ Google Search Console'a ekle
5. ✅ Analytics kur
6. ✅ Sosyal medyadan paylaş!

**Başarılar! 🚀**