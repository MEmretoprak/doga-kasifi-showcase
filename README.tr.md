<div align="center">

# Doğa Kaşifi

### Çapraz Platform Doğa ve Canlı Keşif Mobil Uygulaması

[🇬🇧 English](README.md) | 🇹🇷 **Türkçe**

[![Durum](https://img.shields.io/badge/A%C5%9Fama-Prototip_%2F_MVP-f59e0b?style=for-the-badge)](https://github.com/MEmretoprak)
[![Görünürlük](https://img.shields.io/badge/Kaynak_Kod-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![Flutter](https://img.shields.io/badge/Flutter-Material_3-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.9+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)

</div>

---

> [!NOTE]
> **Vitrin (Showcase) Reposu (Erken Prototip):** **Doğa Kaşifi** (`doga_kasifi_app`) projesinin kaynak kodları gizli (private) bir repoda tutulmaktadır. Bu herkese açık vitrin; projenin konseptini, geliştirilen Flutter MVP temelini ve planlanan yol haritasını özetlemektedir.

---

## Proje Özeti

**Doğa Kaşifi**, doğadaki canlıları keşfetme, doğa manzaralarını fotoğraflama ve konum etiketli gözlemleri bir toplulukla paylaşma fikri etrafında tasarlanmış çapraz platform bir **Flutter** mobil uygulamasıdır.

Proje şu anda **arayüz ve temel navigasyon prototipi (MVP)** aşamasındadır; koyu temalı Material 3 arayüzü, alt sekme navigasyon mimarisi, özgün pixel-art görsel varlıkları ve sonraki aşamalara hazır konum (`location` & `geocoding`) altyapısı kurulmuştur.

---

## Geliştirilen MVP Temeli

- **Koyu Odaklı Material 3 Teması:** Doğa ve fotoğraf odaklı görüntüleme için yeşil (`#4CAF50`) vurgulu Material 3 koyu tema yapılandırması.
- **3 Sekmeli Alt Navigasyon Mimarisi:**
  - **Ana Akış:** Topluluk tarafından paylaşılan doğa ve canlı gözlemleri için akış ekranı iskeleti.
  - **Paylaş:** Her açılışta rastgele seçilen özel pixel-art doğa arka planları ve hızlı manzara ekleme çağrısına sahip paylaşım ekranı.
  - **Profil:** Kullanıcının kendi keşifleri ve bilgileri için profil ekranı iskeleti.
- **Konum Paketleri Altyapısı:** GPS koordinatı alma ve koordinatı adrese dönüştürme için `location` ve `geocoding` paket entegrasyonu.

---

## Uygulama Akışı ve Planlanan Mimari

```mermaid
flowchart LR
    subgraph Current["Geliştirilen Prototip (Flutter)"]
        Shell["Alt Navigasyon Kabuğu (Material 3 Koyu Tema)"]
        Feed["Ana Akış Sekmesi"]
        Share["Paylaşım Sekmesi (Dinamik Pixel-Art Arayüz)"]
        Profile["Profil Sekmesi"]
        Geo["Konum & Geocoding Paketleri"]
    end

    subgraph Planned["Planlanan Modüller (Yol Haritası)"]
        Cam["Kamera / Galeri Fotoğraf Çekimi"]
        ID["Canlı ve Tür Tanıma Modülü"]
        Cloud[("Bulut Veritabanı & Akış Senkronizasyonu")]
    end

    Shell --> Feed
    Shell --> Share
    Shell --> Profile
    Share -.-> Cam
    Cam -.-> ID
    Geo -.-> Cloud
    ID -.-> Cloud
    Cloud -.-> Feed
    Cloud -.-> Profile
```

---

## Yol Haritası

- [x] Material 3 koyu tema ve yeşil renk paleti
- [x] 3 sekmeli alt navigasyon yapısı (`Ana Akış`, `Paylaş`, `Profil`)
- [x] Paylaşım ekranında rastgele seçilen özel pixel-art arka plan görselleri
- [x] Konum (`location`) ve ters coğrafi kodlama (`geocoding`) paket yapılandırması
- [ ] Kamera ve galeri üzerinden fotoğraf ekleme akışı
- [ ] Doğa canlılarını / türleri tanıma entegrasyonu
- [ ] Canlı topluluk akışı için bulut veritabanı ve görsel depolama
- [ ] Kullanıcı keşif günlüğü, istatistikler ve rozet sistemi

---

## Teknoloji Yığını

| Katman | Teknolojiler |
| :--- | :--- |
| **Çatı ve Dil** | Flutter, Dart (`^3.9.2`) |
| **Tasarım Sistemi** | Material 3 (Koyu Tema), Cupertino Icons |
| **Konum Servisleri** | `location` (`^5.0.3`), `geocoding` (`^2.1.1`) |
| **Görsel Varlıklar** | Özel pixel-art doğa arka planları (`assets/images/`) |

---

## İletişim

Proje güncellemeleri veya iş birliği için [GitHub (@MEmretoprak)](https://github.com/MEmretoprak) üzerinden iletişime geçebilirsiniz.
