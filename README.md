# FitLife - Fitness & Aktivite Takip Uygulaması

**FitLife**, kullanıcıların günlük aktivitelerini takip etmelerini, seviyelerine uygun antrenman programlarını zamanlayıcı eşliğinde uygulamalarını ve Vücut Kitle İndeksi (VKİ) hesaplamalarını sağlayan modern bir Flutter mobil uygulamasıdır.

---

## Temel Özellikler

- **Aktivite Özeti Paneli:** Adım, yakılan toplam kalori ve su tüketimi gibi günlük verileri şık kartlarla izleme.
- **Haftalık Hedef Takibi:** İlerleme çubuğu (progress bar) ile haftalık motivasyon takibi.
- **Özelleştirilmiş Antrenmanlar:** Farklı zorluk seviyelerinde (Başlangıç, Orta, İleri) hazırlanmış detaylı egzersiz listeleri.
- **İnteraktif Antrenman Zamanlayıcısı:** Geri sayım sayacı, duraklat/sıfırla kontrolleri ve tamamlandığında otomatik kalori ekleme mekanizması.
- **Vücut Kitle İndeksi (VKİ) Hesaplayıcı:** Boy ve kilo girdilerine göre anlık VKİ skoru ve referans kategori durum değerlendirmesi.
- **Modern Koyu Tema:** Material 3 tabanlı, göz yormayan karanlık arayüz tasarımı.

---

## Ekran Görüntüleri

<div align="center">
  <img src="screenshot/mobilscreenshot/giris.png" alt="Özet Ekranı" width="48%"/>
  <img src="screenshot/mobilscreenshot/antrenman.png" alt="Antrenman Listesi" width="48%"/>
  <br/><br/>
  <img src="screenshot/mobilscreenshot/antrenman_icerigi.png" alt="Antrenman Detayı" width="48%"/>
  <img src="screenshot/mobilscreenshot/indeks_hesaplama.png" alt="VKİ Hesaplama" width="48%"/>
</div>

---

## Kullanılan Teknolojiler

- **Flutter & Dart**
- **Material 3 Design**
- **State Yönetimi:** ValueNotifier & ValueListenableBuilder
- **Asenkron Programlama:** Timer (Kronometre mantığı)

---

## Proje Yapısı

```plaintext
mobilproje/
├── lib/
│   └── main.dart                        # Uygulama yapısı, arayüzler ve state yönetimi
├── screenshot/
│   └── mobilscreenshot/
│       ├── giris.png
│       ├── antrenman.png
│       ├── antrenman_icerigi.png
│       └── indeks_hesaplama.png
├── pubspec.yaml                         # Bağımlılıklar ve yapılandırma
└── README.md                            # Proje dokümantasyonu
```

---

## Geliştirici

**Meryem Sıla Tokur**
[GitHub](https://github.com/silatokur) • [LinkedIn](https://www.linkedin.com/in/meryem-s%C4%B1la-tokur-911570449/)
