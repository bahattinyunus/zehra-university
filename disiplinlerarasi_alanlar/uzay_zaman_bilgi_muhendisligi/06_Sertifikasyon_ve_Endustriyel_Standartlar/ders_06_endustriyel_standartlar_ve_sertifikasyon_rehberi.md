[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Uzay Zaman Bilgi Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Uzay Zaman Bilgi Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Dağıtık uzay-zaman sistemlerinde doğruluk yalnızca 'nerede' değil, aynı zamanda nanosaniye hassasiyetinde 'ne zaman' sorusuna verilen izlenebilir yanıttır.”*

Bu modül, **Uzay Zaman Bilgi Mühendisliği** (jeo-uzamsal veri mühendisliği, GNSS/PNT, zaman-serisi veri tabanları, sentetik açıklıklı radar/uydu gözlemi ve dağıtık saat senkronizasyonu) birikimini küresel birlikte çalışabilirlik standartlarına, zaman senkronizasyon protokollerine ve kurumsal veri güvenliği sertifikasyonlarına dönüştürür.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Uzamsal Metaveri & API** | **ISO 19115 / OGC API – Features & STAC** | ISO / OGC | Uydu görüntüleri ve vektör katmanlar için birlikte çalışabilir kataloglama ve sorgulama. |
| **Koordinat Referans** | **ISO 19111 / EPSG / WGS84 / ITRF2020** | ISO / IERS | Jeodezik datum dönüşümleri, tektonik plaka hareketleri ve epoch hizalama. |
| **Hassas Zaman Senkronizasyonu** | **IEEE 1588 (PTP) / RFC 5905 (NTPv4)** | IEEE / IETF | Nanosaniye/mikrosaniye düzeyinde dağıtık düğüm ve telekom saat eşlemesi. |
| **Konumlandırma & PNT** | **RINEX 4.0 / RTCM 3.3 / NMEA 0183** | IGS / RTCM | Ham GNSS taşıyıcı faz verisi, RTK düzeltmeleri ve çoklu takımyıldız uyumu. |
| **Yörünge ve Telemetri** | **CCSDS ODM/TDM & ISO/IEC 19514** | CCSDS / ISO | Uydu efemeris, zaman korelasyonu ve sistem modelleme standartları. |
| **Veri Kalitesi ve Yazılım** | **ISO/IEC 25012 & ISO/IEC 25010** | ISO/IEC | Zaman damgası bütünlüğü, mekansal doğruluk ve güvenilir sistem mimarisi. |
| **Güvenlik ve Gizlilik** | **ISO/IEC 27001 / NIST CSF 2.0** | ISO / NIST | Konum/zaman verisinde spoofing/jamming tespiti ve kritik altyapı güvenliği. |
| **Bulut & Konteyner** | **CKA / Cloud-Optimized GeoTIFF (COG) / GeoParquet** | CNCF / OGC | Ölçeklenebilir bulut-yerel mekansal-zamansal veri hattı mimarisi. |

---

## 2. Sertifikasyon Hazırlık ve Doğrulama Alanları

1. **Referans Çerçevesi ve Zaman Ölçeği Dönüşümleri (%30):** UTC, TAI, GPS zamanı (artık saniye farkı), ITRF2020–WGS84–TUREF dönüşümleri ve tektonik hız düzeltmesi.
2. **Ağ Zamanlama ve GNSS/PNT Güvenilirliği (%25):** IEEE 1588v2 PTP donanım zaman damgalama, saat sürüklenmesi (allan deviation), GNSS aldatma (spoofing) ve karıştırma (jamming) algılama.
3. **Dağıtık Uzay-Zaman Veri Mimarisi (%25):** H3/S2 hiyerarşik ızgaralama, STAC kataloglama, COG/Zarr/GeoParquet depolama ve zaman-serisi indeksleme (BRIN, TimescaleDB/PostGIS).
4. **Güvenlik, Kalite ve Yasal Uyum (%20):** Konum verisi anonimleştirme (KVKK/GDPR), ISO 19157 konumsal doğruluk raporlaması (RMSE/CE90) ve SRE gözlemlenebilirlik.

---

## 3. Çözümlü Mühendislik Vakası: Dağıtık Sensör Ağında Zaman Hatası, Konum Sapması ve Cephesel Saat Bütçesi

**Senaryo:** Otonom liman vinçleri ve kıyı radarlarını senkronize eden 5G/özel ağlı bir uzay-zaman izleme sisteminde hedef yatay zamanlama doğruluğu en fazla $\Delta t_{\text{max}} = \pm 500\ \text{ns}$ olarak belirlenmiştir. Ayrıca ağdaki bir uç istasyon GNSS kesintisine (holdover) girdiğinde yerel rubidyum osilatörünün frekans kararlılığı $1 \times 10^{-10}\ \text{s/s}$ (günlük yaşlanma ihmal edilmiş basit model) düzeyindedir. Sistemde ayrıca ışık hızı ($c = 2{,}99792458 \times 10^8\ \text{m/s}$) üzerinden TDoA (varış zamanı farkı) konumlandırma yapılmaktadır.

**Çözüm:**

1. **Zaman Hatasının Konum Hatasına Dönüşümü:**
   $$\Delta x = c \cdot \Delta t = (2{,}99792458 \times 10^8\ \text{m/s}) \times (500 \times 10^{-9}\ \text{s}) \approx \mathbf{149{,}9\ \text{m}}$$
   - Dolayısıyla 500 ns eşik değeri radar/telemetri olay sıralaması için yeterli olsa da **metre altı TDoA konumlandırma** için yetersizdir. 1 metrelik konum doğruluğu için gereken maksimum saat farkı:
     $$\Delta t_{1\text{m}} = \frac{1\ \text{m}}{2{,}99792458 \times 10^8\ \text{m/s}} \approx \mathbf{3{,}34\ \text{ns}}$$

2. **GNSS Kesintisinde Holdover Süresi Hesabı:**
   - 500 ns sınırına ulaşılana kadar geçecek maksimum süre:
     $$t_{\text{holdover}} = \frac{500 \times 10^{-9}\ \text{s}}{1 \times 10^{-10}\ \text{s/s}} = 5\,000\ \text{s} \approx \mathbf{1{,}39\ \text{saat}}$$
   - Eğer 3,34 ns sınırı korunacaksa holdover süresi yalnızca **33,4 saniye** olur; bu durum fiber üzerinden IEEE 1588v2 (White Rabbit / G.8275.1 PTP profili) yedeklemesinin zorunluluğunu ortaya koyar.

3. **Zaman Ölçeği Kontrolü:**
   - GPS zamanı 1980 başlangıcından beri sürekli olup UTC'den **18 saniye** ileridedir (2017–2026 arası sabit artık saniye farkı; TAI − UTC = **37 saniye**). Çok sensörlü log birleştirmelerinde bu farkın açıkça metadata'da belirtilmemesi 18 saniyelik kritik hizalama hatasına yol açar.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **STAC + COG / GeoParquet Veri Hattı:** Sürüm kontrollü, metadata doğrulamalı ve ISO 19115 uyumlu uydu/zaman serisi deposu.
- [ ] **PTP / GNSS Zaman Doğrulama Raporu:** Allan sapması grafiği, holdover bütçesi ve spoofing alarm kuralları.
- [ ] **Koordinat/Epoch Dönüşüm Modülü:** `PROJ` / Python ile ITRF2020 ↔ TUREF dönüşümü ve artık hata (RMSE) analizi.
- [ ] **PostGIS / H3 Dağıtık Sorgu Kıyaslaması:** Milyonlarca olay kaydında uzay-zaman indeksleme p95 gecikme testi.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Jeouzamsal / Zaman Serisi Veri Müh. | ETL hattı, WGS84/EPSG dönüşümü, STAC indeksleme ve temel kalite testleri. |
| **Kıdemli (L5)** | Senior Spatiotemporal / PNT Engineer | GNSS/PTP senkron mimarisi, bulut-yerel CBS optimizasyonu ve doğrulama. |
| **Kurmay (L6)** | Staff Geo-Platform Architect | Çoklu takımyıldız füzyonu, kritik altyapı zamanlama SLA'ları ve güvenlik. |
| **Başmimar (L7+)** | Principal PNT / Earth Observation Lead | Ulusal/küresel dijital ikiz, uzay-zaman yönetişim ve Ar-Ge liderliği. |

---

## 5. Öz-Değerlendirme Soruları

1. Bir uydu gözlem katalogunda aynı coğrafi bölgeye ait 2005 ve 2025 tarihli yüksek çözünürlüklü iki ortofotoyu karşılaştırırken ITRF/TUREF epoch farkının ve tektonik hareketin dikkate alınmaması ne kadarlık bir sistematik kaymaya yol açabilir?
2. IEEE 1588v2 (PTP) ile standart NTPv4 arasındaki temel mimari fark nedir ve donanım zaman damgalama (hardware timestamping) nanosaniye doğruluğunu nasıl sağlar?
3. Yukarıdaki vakada rubidyum osilatörü yerine daha ekonomik bir OCXO ($5 \times 10^{-9}\ \text{s/s}$) kullanılsaydı 500 ns holdover süresi kaç saniyeye düşerdi?
4. GPS zamanı, TAI ve UTC arasındaki artık saniye (leap second) farkı neden gerçek zamanlı havacılık ve dağıtık veri tabanı sistemlerinde kritik bir çökme veya sıralama riski oluşturur?
5. ISO 19157 kapsamında bir mekansal-zamansal veri setinin kalite değerlendirmesinde "tamlık" (completeness), "mantıksal tutarlılık" ve "zamansal doğruluk" bileşenleri nasıl ölçülür?

---

## Kaynakça

1. OGC. (2022). *OGC API – Features – Part 1: Core* & *STAC (SpatioTemporal Asset Catalog) Specification*.
2. ISO. (2014). *ISO 19115-1: Geographic information – Metadata* & *ISO 19157: Data quality*.
3. IEEE. (2019). *IEEE Std 1588-2019: Standard for a Precision Clock Synchronization Protocol for Networked Measurement and Control Systems (PTP)*.
4. IGS & RTCM. (2021). *RINEX Version 4.00 Specification* & *RTCM 10403.3*.
5. ITU-T. (2022). *Recommendation G.8275.1: Precision time protocol telecom profile for phase/time synchronization*.
6. CCSDS. (2023). *Orbit Data Messages (ODM) Blue Book 502.0-B-3*.
