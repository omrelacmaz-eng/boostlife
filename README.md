# Boostlife — Basit Tek Sayfa Site

Bu klasör, Boostlife için hazır **tek dosyalık** bir web sitesi içerir. Saniyeler içinde yayına alabilirsiniz.

## Yapı
```
boostlife-site/
├─ index.html
├─ style.css
└─ assets/
   ├─ logo.svg
   ├─ placeholder-1.svg
   └─ placeholder-2.svg
```

## Hızlı Düzenleme
- `index.html` içinde:
  - Başlık, açıklama ve metinleri güncelleyin.
  - Amazon mağaza URL'sini **AMAZON_STORE_URL** sabitine ekleyin.
  - E-posta adresini `info@boostlife.example` yerine kendi adresinizle değiştirin.
- Görselleri `assets/` klasörüne kopyalayın ve `<img src="assets/....">` olarak kullanın.

## Yayına Alma

### 1) GitHub Pages (ücretsiz)
1. GitHub'da yeni bir repo oluşturun: `boostlife-site`
2. Bu klasörün içeriğini yükleyin.
3. **Settings → Pages** bölümünden `Deploy from a branch` seçin.
4. Branch: `main`, Folder: `/root`. Kaydedin.
5. 1-2 dakika içinde `https://kullaniciadiniz.github.io/boostlife-site/` adresinde yayınlanır.

### 2) Netlify (sürükle-bırak)
1. https://app.netlify.com/ adresinden giriş yapın.
2. **Add new site → Deploy manually** deyip bu klasörü sürükleyip bırakın.
3. Netlify size anında bir URL verir, domain bağlayabilirsiniz.

### 3) Vercel
1. https://vercel.com/ sitesine girin, **New Project** deyin.
2. GitHub reposunu bağlayın veya projenizi yükleyin.
3. Framework/Build gerektirmez; tek sayfa HTML olduğu için direkt yayınlanır.

## SEO ve Analytics (opsiyonel)
- `<head>` içine Google Analytics/GA4 kodunuzu ekleyin.
- Basit meta etiketler şimdiden eklendi, dilerseniz Open Graph görselleri ekleyin.

---
Güncelleme zamanı: 2025-09-24T19:38:17.619026
