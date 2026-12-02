# Akıllı Kampüs — Fotoğraflı ve Konum Tabanlı Sorun Bildirim Uygulaması

**Akıllı Kampüs**, öğrencilerin kampüs içerisinde karşılaştıkları altyapı, elektrik, internet, temizlik ve donanım gibi sorunları fotoğraflayarak GPS koordinatları ve adres bilgisiyle birlikte cihazın yerel depolama alanına kaydetmelerini sağlayan bir React Native (Expo) mobil uygulamasıdır.

## Uygulamanın Amacı

- Kampüs içi arıza ve sorunların hızlıca kayıt altına alınmasını sağlamak,
- Cihaz donanım özelliklerini (kamera, galeri, konum servisleri, titreşim ve yerel dosya sistemi) tek bir iş akışında birleştirmek,
- İnternet bağlantısı kesildiğinde dahi cihaz üzerinde kalıcı olarak erişilebilen bir kayıt yapısı sunmak.

## Temel Özellikler

- **Ana Sayfa ve Canlı İstatistikler:** Toplam bildirim ve bekleyen bildirim sayılarını `useFocusEffect` ile güncel olarak gösterir.
- **Fotoğraf Ekleme ve Kalıcı Saklama:** Kamera ile anlık fotoğraf çekme veya galeriden görsel seçme; seçilen görseli `expo-file-system` ile uygulamanın kalıcı dizinine kopyalama.
- **Konum ve Adres Çözümleme:** `expo-location` ile GPS koordinatlarını (enlem/boylam) alma ve ters coğrafi kodlama (*Reverse Geocoding*) ile okunabilir adres bilgisine dönüştürme.
- **Yerel Veri Yönetimi:** Bildirim verilerini `AsyncStorage` üzerinde JSON biçiminde kalıcı olarak saklama ve silme.
- **Arama ve Kategori Filtreleme:** Kayıtlı bildirimler arasında başlık/açıklama metnine ve kategoriye göre anlık filtreleme yapma.
- **Harita ve Detay Görüntüleme:** Seçilen bildirimin konumunu `react-native-maps` (`MapView` ve `Marker`) üzerinde işaretleme, harici harita uygulamasında açma ve bildirimi silme.
- **Dokunsal Geri Bildirim:** Bildirim başarıyla kaydedildiğinde `expo-haptics` ile titreşim geri bildirimi verme.

## Kullanılan Teknolojiler ve Kütüphaneler

| Teknoloji / Kütüphane | Kullanım Amacı |
| :--- | :--- |
| **React Native & Expo** | Mobil uygulama geliştirme ve test ortamı |
| **Expo Router** | Dosya tabanlı sayfa yönlendirme ve navigasyon |
| **expo-image-picker** | Kamera ile fotoğraf çekme ve galeriden görsel seçme |
| **expo-location** | GPS koordinatı alma ve adres çözümleme (*Reverse Geocoding*) |
| **expo-file-system** | Fotoğraf dosyalarını cihazda kalıcı olarak saklama |
| **@react-native-async-storage/async-storage** | Bildirim kayıtlarını yerel depolamada saklama |
| **react-native-maps** | Detay ekranında harita ve konum işaretçisi gösterme |
| **expo-haptics** | Kayıt işleminde dokunsal (titreşim) geri bildirim sağlama |

## Proje Klasör Yapısı

```text
akilli-kampus/
├── app/
│   ├── _layout.js          # Stack navigasyon yapısı
│   ├── index.js            # Ana sayfa ve istatistik kartları
│   ├── yeni-bildirim.js    # Yeni bildirim oluşturma formu
│   ├── bildirimler.js      # Bildirim listeleme, arama ve filtreleme
│   └── bildirim/
│       └── [id].js         # Dinamik bildirim detay ve harita sayfası
├── components/
│   └── Buton.js            # Yeniden kullanılabilir buton bileşeni
├── utils/
│   └── storage.js          # AsyncStorage ve FileSystem işlemleri
├── assets/
├── app.json
├── package.json
└── README.md
```

## Kurulum ve Çalıştırma

1. **Projeyi klonlayın ve proje klasörüne girin:**

   ```bash
   git clone https://github.com/KULLANICI_ADI/akilli-kampus.git
   cd akilli-kampus
   ```

2. **Bağımlılıkları yükleyin:**

   ```bash
   npm install
   ```

3. **Uygulamayı Expo Go ile başlatın:**

   ```bash
   npx expo start --go --clear
   ```

   *Aynı yerel ağda bağlantı sorunu yaşanıyorsa aşağıdaki komutu kullanabilirsiniz:*

   ```bash
   npx expo start --go --tunnel
   ```

4. Mobil cihazınızdaki **Expo Go** uygulaması ile terminalde oluşan QR kodu okutun.

## Test Kontrol Listesi Özeti

- [x] **T01–T05:** Uygulama açılışı, kamera/galeri erişimi, izin reddi uyarısı ve iptal durumu kontrolleri.
- [x] **T06–T08:** GPS koordinatı alma, ters coğrafi kodlama ile adres çözümleme ve eksik veri doğrulaması.
- [x] **T09–T12:** Bildirim kaydetme, uygulama yeniden başlatıldığında verilerin kalıcılığı, kategori filtreleme ve arama.
- [x] **T13–T16:** Harita üzerinde konum işaretleme, harici harita yönlendirmesi, dokunsal geri bildirim ve silme işlemi.