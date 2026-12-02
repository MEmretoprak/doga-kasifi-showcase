<div align="center">

# Doğa Kaşifi

### Cross-Platform Nature & Wildlife Exploration Mobile App

🇬🇧 **English** | [🇹🇷 Türkçe](README.tr.md)

[![Status](https://img.shields.io/badge/Stage-Prototype_%2F_MVP-f59e0b?style=for-the-badge)](https://github.com/MEmretoprak)
[![Visibility](https://img.shields.io/badge/Source_Code-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![Flutter](https://img.shields.io/badge/Flutter-Material_3-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.9+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)

</div>

---

> [!NOTE]
> **Showcase Repository (Early Prototype):** The source code for **Doğa Kaşifi** (`doga_kasifi_app`) is hosted in a private repository. This public showcase documents the concept, implemented Flutter MVP foundation, and planned feature roadmap.

---

## Overview

**Doğa Kaşifi** *(Nature Explorer)* is a cross-platform **Flutter** mobile application concept built around discovering wildlife, capturing scenic moments in nature, and sharing geo-tagged outdoor observations with a community of explorers.

The project is currently at the **UI & core navigation prototype (MVP)** stage, establishing a dark-first Material 3 interface, bottom-tab navigation structure, custom pixel-art visual assets, and geolocation dependencies (`location` & `geocoding`) ready for upcoming capture and cloud-sync modules.

---

## Implemented MVP Foundation

- **Dark-First Material 3 Theme:** Custom eco-green (`#4CAF50`) Material 3 seed color scheme designed for high-contrast outdoor and media viewing.
- **3-Tab Bottom Navigation Architecture:**
  - **Feed (`Ana Akış`):** Community stream layout scaffold for browsing shared nature & wildlife observations.
  - **Share (`Paylaş`):** Dynamic scenic capture screen featuring randomized custom pixel-art nature backgrounds and quick photo-entry CTA.
  - **Profile (`Profil`):** Explorer profile layout scaffold for personal posts and discovery stats.
- **Geolocation Package Setup:** Integrated `location` and `geocoding` packages for GPS coordinate acquisition and coordinate-to-address resolution.

---

## Application Flow & Planned Architecture

```mermaid
flowchart LR
    subgraph Current["Implemented Prototype (Flutter)"]
        Shell["Bottom Navigation Shell (Material 3 Dark)"]
        Feed["Feed Tab (Ana Akış)"]
        Share["Share Tab (Dynamic Pixel-Art UI)"]
        Profile["Profile Tab (Profilim)"]
        Geo["Location & Geocoding Packages"]
    end

    subgraph Planned["Planned Modules (Roadmap)"]
        Cam["Camera / Gallery Capture"]
        ID["Wildlife & Species Identification"]
        Cloud[("Cloud Backend & Feed Sync")]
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

## Roadmap

- [x] Material 3 dark theme and green brand palette
- [x] Multi-tab navigation shell (`Feed`, `Share`, `Profile`)
- [x] Randomized custom pixel-art scenic backgrounds on the Share screen
- [x] Location & reverse-geocoding package configuration
- [ ] Camera & gallery photo capture workflow
- [ ] Wildlife / species recognition integration
- [ ] Cloud database & image storage for live community feed
- [ ] Explorer profile stats, personal discovery log & badges

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Flutter, Dart (`^3.9.2`) |
| **Design System** | Material 3 (Dark Theme), Cupertino Icons |
| **Location Services** | `location` (`^5.0.3`), `geocoding` (`^2.1.1`) |
| **Assets** | Custom pixel-art nature backgrounds (`assets/images/`) |

---

## Contact

For updates or collaboration inquiries, feel free to reach out via [GitHub (@MEmretoprak)](https://github.com/MEmretoprak).
