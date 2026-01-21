🎖️ Şafak Sayar
Modern Android askerlik geri sayım uygulaması. Türk askerleri için geliştirilmiş, şafak hesaplama sistemi ile gerçek terhis tarihini gösterir.
✨ Özellikler

Şafak Hesaplama: İzin hakları ve yol izinleri düşülerek gerçek kalan gün hesabı
Plaka Sistemi: Son 81 günde Türkiye il plakaları ile motivasyon
Aşamalar (Milestones): 300, 200, 99, 81, 30 gün gibi özel günleri takip et
Widget Desteği: Ana ekrandan anlık geri sayım
Bildirimler: Günlük hatırlatıcı ve milestone bildirimleri
Detaylı İstatistikler: Geçen/kalan günler, hafta sayısı, ilerleme yüzdesi

🛠️ Teknolojiler

Kotlin - Programlama dili
Jetpack Compose - Modern UI
Material Design 3 - Tasarım sistemi
Hilt - Dependency Injection
Room - Veritabanı
Coroutines & Flow - Asenkron işlemler
WorkManager - Arka plan işleri
AdMob - Reklam entegrasyonu

🏛️ Mimari
Clean Architecture + MVVM pattern kullanılarak geliştirilmiştir.
app/
├── data/           # Veritabanı ve repository
├── domain/         # İş mantığı ve use case'ler
├── presentation/   # UI katmanı (Compose)
├── util/           # Yardımcı sınıflar
├── worker/         # Background worker'lar
└── widget/         # Ana ekran widget'ı


