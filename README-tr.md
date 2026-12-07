<p align="right">
  🇹🇷 <b>Türkçe</b> | <a href="README.md">🇬🇧 English</a>
</p>

<p align="center">
  <img src="assets/icon.jpg" width="110" alt="Piezano's Hub ikonu">
</p>

<h1 align="center">Piezano's Hub</h1>

<h4 align="center">Amerika'daki İtalyan restoranı Piezano's için geliştirilmiş restoran yönetim uygulaması.</h4>

<p align="center">
  <a href="#-özellikler">Özellikler</a> •
  <a href="#-ekran-görüntüleri">Ekran Görüntüleri</a> •
  <a href="#-teknolojiler">Teknolojiler</a> •
  <a href="https://apps.apple.com/us/app/piezanos-hub/id6797128147">App Store</a>
</p>

> **Not:** Bu bir müşteri projesidir ve kaynak kodu kapalıdır. Bu depo, uygulamanın ne yaptığını ve nasıl geliştirildiğini tanıtmak için hazırlanmıştır.

## 📖 Hakkında

Piezano's Hub, Piezano's çalışanlarının ve mağaza müdürlerinin her gün kullandığı iç yönetim uygulamasıdır. Restoranın günlük işlerini tek bir yerde toplar: haftalık vardiyalar, stok sayımı, kasa takibi ve tedarikçi fiyat karşılaştırması. Bütün bunlar birden fazla şube için ayrı ayrı yönetilir.

Uygulamayı freelance geliştirici olarak baştan sona ben tasarlayıp geliştirdim: iOS, Android ve web için Flutter uygulaması, Firebase altyapısı ve App Store yayını.

## 🚀 Özellikler

*   **💲 Tedarikçi Fiyat Karşılaştırması:** Sysco, US Foods ve Holt'un haftalık fiyat listelerini (CSV / Excel) içe aktarır, aynı ürünü tedarikçiler arasında eşleştirir, en ucuz seçeneği ve tahmini haftalık tasarrufu gösterir. Siparişler tedarikçi bazında dışa aktarılabilir.
*   **📦 Stok Sayımı ve Eksikler:** Çalışanlar stokları ürün ürün sayar, sayım otomatik kaydedilir. Uygulama günün sayımını bir öncekiyle karşılaştırır, azalan veya biten ürünleri işaretler ve ne kadar sipariş verilmesi gerektiğini hesaplar.
*   **📊 Stok Analizi:** Bir önceki güne göre kullanım, ürün bazında minimum/maksimum seviyeler ve kullanılmayan ürünlerin listesi.
*   **💵 Kasa Takibi:** Kasa kapanışı için banknot sayacı. Kayıtlar şube ve gün bazında tutulur.
*   **🗓️ Vardiya Planlama:** Kapsama kurallarıyla (her saat dilimi için minimum personel) haftalık vardiya planı, yayınlamadan önce kontrol ve dışa aktarma.
*   **📈 Gelir ve Raporlar:** Günlük gelir ve sipariş özeti, PDF veya Excel olarak dışa aktarılan raporlar.
*   **👥 Roller ve Onaylar:** Çalışan ve müdür için ayrı ekranlar, kullanıcı yönetimi ve yeni hesaplar için müdür onayı.
*   **🏬 Çoklu Şube:** Her şubenin stok, kasa ve vardiya verileri ayrı tutulur.

## 📸 Ekran Görüntüleri

<p align="center">
  <img src="assets/hub.jpg" width="200" alt="Ana Ekran">
  &nbsp;
  <img src="assets/price-compare.jpg" width="200" alt="Fiyat Karşılaştırma">
  &nbsp;
  <img src="assets/cash-tracking.jpg" width="200" alt="Kasa Takibi">
</p>

<p align="center">
  <img src="assets/stock-count.jpg" width="200" alt="Stok Sayımı">
  &nbsp;
  <img src="assets/stock-analytics.jpg" width="200" alt="Stok Analizi">
</p>

## 🛠 Teknolojiler

*   **Uygulama:** Flutter & Dart (iOS, Android, Web)
*   **Altyapı:** Firebase Authentication, Cloud Firestore, Firebase Storage, Firebase Hosting
*   **State ve Navigasyon:** Provider, go_router
*   **Veri:** CSV ve Excel içe aktarma, PDF ve Excel dışa aktarma

## 📲 İndir

Piezano's çalışanları için [App Store](https://apps.apple.com/us/app/piezanos-hub/id6797128147)'da yayında.

---

<p align="center">Geliştirici: <a href="https://www.linkedin.com/in/mustafa-mert-altınsoy-66aaa0333/">Mustafa Mert Altınsoy</a></p>
