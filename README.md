# Mudanya Balık Evi — Web Sitesi

Mudanya İskelesi yanında (Mudanya/Bursa) yer alan, **18 kişilik deniz kenarı terası** ve **22 kişilik iç salonuyla** toplam **40 kişilik** sahil restoranı **Mudanya Balık Evi** için geliştirilmiş, tek sayfalık (single-page), duyarlı (responsive) ve etkileşimli statik web sitesi.

Herhangi bir harici framework veya derleme (build) aracı gerektirmez; saf **HTML5**, **CSS3** ve **Vanilla JavaScript** ile hazırlanmıştır.

---

## Özellikler

- **Yapışkan Navigasyon & Mobil Menü:** Kaydırma duyarlı üst menü (sticky header) ve küçük ekranlar için erişilebilir açılır/kapanır mobil navigasyon.
- **Hero Bölümü:** Deniz kenarı atmosferini yansıtan tam genişlikli kapak alanı, hızlı aksiyon butonları ve kapasite/günlük av özet kartları.
- **Bugünün Tezgâhı (Otomatik 3 Günlük Menü Döngüsü):**
  - Sistem, yılın gününe göre 3 farklı günlük menü arasında her gün otomatik geçiş yapar:
    1. **1. Menü · İskele Klasikleri** *(Hamsi Tava, Levrek Izgara, Mezgit Fileto Tava, Mudanya Usulü Midye Dolma, Mevsim Salatası)*
    2. **2. Menü · Marmara Izgara Seçkisi** *(Lüfer Izgara, Çipura Izgara, Barbunya Tava, Mudanya Usulü Midye Dolma, Roka Salatası)*
    3. **3. Menü · Sabah Avı Tava & Buğulama** *(Palamut Tava, İstavrit Tava, Tekir Tava, İskorpit Buğulama, Çoban Salatası)*
  - Güncel tarih (`tr-TR`) ve tezgâhtaki ürün adedi otomatik güncellenir.
  - Kategori filtreleme: **Tümü**, **Taze Balıklar**, **Ara Sıcak & Midye** ve **Salata**.
- **Sekmeli Sabit Menü:** *Mezeler*, *Salatalar*, *Çorba & Tatlı*, *Yan Ürünler* ve *İçecekler* kategorileri arasında anlık geçiş.
- **Teras & Salon Tanıtımı + Lightbox Galeri:**
  - Teras (18 kişi) ve Salon (22 kişi) kartlarından tek tıkla ilgili alanı seçerek rezervasyon formuna yönlendirme.
  - Mekân, sofra ve otopark/vale fotoğrafları için klavye (`Esc`) ve arka plan tıklamasıyla kapatılabilen tam ekran fotoğraf önizleme (Lightbox).
- **Etkileşimli Online Rezervasyon Sistemi:**
  - Oturma alanı (*Teras* / *Salon*), hızlı tarih seçimi (*Bugün* / *Yarın*), 1–12 kişi seçici ve 7 saat dilimi (`13:00` – `22:00`).
  - Saat 21:00 sonrasında varsayılan tarih otomatik olarak ertesi güne ayarlanır; geçmiş tarihler engellenir.
  - Yarın veya ileri bir tarih seçildiğinde o güne ait planlanan/tahmini menü önizlemesi (**Yarının / Seçili Günün Tezgâhı**) otomatik olarak gösterilir.
  - Canlı özet paneli, form doğrulama ve `MBE-XXXX` formatında rezervasyon kodu üretimi.
  - `localStorage` (`mudanya_balik_evi_reservations_v1`) desteği ile son 5 rezervasyonu tarayıcıda saklama ve tek tıkla iptal etme.
- **Hakkımızda & İletişim / Ulaşım:** BUDO iskelesi ve Bursa merkez ulaşım bilgisi, özel otopark & vale görseli, çalışma saatleri (`10:00 – 23:00`), adres, telefon ve e-posta bağlantıları.
- **Duyarlı Tasarım & Erişilebilirlik:** Masaüstü, tablet (`≤ 980px`) ve mobil (`≤ 760px`) uyumlu yerleşim; `aria-*` nitelikleri, semantik HTML ve görsellerde `loading="lazy"`.

---

## Kullanılan Teknolojiler & Tasarım Sistemi

- **Teknolojiler:** HTML5, CSS3 (CSS Değişkenleri, Grid, Flexbox, `clamp()`, `backdrop-filter`), Vanilla JavaScript (ES6+, `localStorage`, DOM API)
- **Yazı Tipleri (Google Fonts):**
  - `Abril Fatface` — Ana başlıklar
  - `Cinzel` — Marka adı, navigasyon ve butonlar
  - `Montserrat` — Gövde metinleri ve menü açıklamaları
- **Renk Paleti:**
  - Marmara Laciverti: `#12293d` / `#0b1c2b`
  - Deniz Mavisi: `#23577a`
  - Gün Batımı Terracotta: `#c8643c`
  - Zeytin: `#4f6b4b`
  - Kireç Beyazı / Krem & Kum: `#faf8f4` / `#f3efe7`

---

## Proje Yapısı

```text
mudanyabalikevi-main/
├── index.html          # Sayfa iskeleti, menü grupları, rezervasyon formu ve iletişim bölümü
├── styles.css          # Sahil editoryal tema stilleri, bileşenler ve responsive kurallar
├── script.js           # Günlük menü döngüsü, filtreleme, sekmeler, rezervasyon ve lightbox
├── README.md           # Proje dokümantasyonu
└── images/             # Logo, mekân, manzara ve yemek görselleri (16 adet)
    ├── logo.png
    ├── arkaplan.jpg
    ├── hero-terrace.jpg
    ├── salon-interior.jpg
    ├── deniz-manzarasi.jpg
    ├── otopark-vale.png
    ├── gunluk-taze-balik.png
    ├── zengin-mezeler.png
    ├── hamsi-tava.jpg
    ├── levrek-izgara.jpg
    ├── lufer-izgara.jpg
    ├── barbunya-tava.jpg
    ├── palamut-tava.jpg
    ├── kalamar.jpg
    ├── midye-dolma.jpg
    └── mevsim-salatasi.jpg
```

---

## Kurulum ve Çalıştırma

Proje tamamen statik dosyalardan oluştuğu için kurulum gerektirmez:

1. **Doğrudan açma:** `index.html` dosyasını herhangi bir modern web tarayıcısında açabilirsiniz.
2. **Yerel sunucu ile çalıştırma (önerilen):**
   ```bash
   # Python ile
   python -m http.server 8000

   # veya Node.js (serve) ile
   npx serve .
   ```
   Ardından tarayıcıda `http://localhost:8000` adresine gidin.

> **Not:** Google Fonts yazı tiplerinin yüklenebilmesi için internet bağlantısı gerekir; çevrimdışı ortamda sistem yedek yazı tipleri devreye girer.

---

## İçerik Güncelleme & Özelleştirme

- **Günlük Tezgâh Menüsünü Düzenleme:** `index.html` dosyasında `BUGÜNÜN TEZGÂHI BAŞLANGIÇ` yorum bloğu altındaki `data-menu-group="menu-1"`, `menu-2` ve `menu-3` kapsayıcılarındaki `<article class="catch-card">` kartlarını düzenleyebilir veya yenilerini ekleyebilirsiniz. Filtreleme için `data-category` özniteliği şu değerleri destekler:
  - `balik` (Taze Balıklar)
  - `deniz-mahsulu` (Ara Sıcak & Midye)
  - `salata` (Salata)
- **Sabit Menüyü Düzenleme:** `index.html` içindeki `#diger-menu` bölümünde bulunan `.menu-panel` listelerindeki ürün adlarını ve fiyatları doğrudan güncelleyebilirsiniz.
- **İletişim Bilgilerini Güncelleme:** `#iletisim` bölümündeki örnek telefon (`0 (555) 555 55 55`) ve e-posta (`info@mudanyabalikevi.com`) alanlarını yayınlamadan önce gerçek restoran bilgileriyle değiştirmeniz önerilir.
- **Rezervasyon Altyapısı:** Rezervasyon kayıtları şu an tarayıcı tarafında (`localStorage`) tutulmaktadır. Canlı kullanımda gerçek masa takibi ve bildirim için `script.js` içindeki form gönderim (`submit`) olayına bir backend API, e-posta servisi veya WhatsApp yönlendirmesi entegre edilebilir.
