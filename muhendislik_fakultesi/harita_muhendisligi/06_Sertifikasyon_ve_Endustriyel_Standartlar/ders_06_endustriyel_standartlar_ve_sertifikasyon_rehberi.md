[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Harita Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Harita Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Yeryüzünü doğru ölçemeyen, onun üzerinde güvenli bir yapı, adil bir mülkiyet ve sürdürülebilir bir gelecek kuramaz.” — **Harita ve Kadastro Mühendisliği Meslek İlkesi***

Bu modül, **Harita Mühendisliği** (Jeodezi ve Fotogrametri) disiplininde edinilen ölçme, dengeli hesap, CBS, uzaktan algılama, kadastro ve İHA/LiDAR yetkinliklerini ulusal ve uluslararası geçerliliğe sahip standartlara, mevzuata, mesleki sertifikasyonlara ve doğrulanabilir bir üretim portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Harita mühendisliği çıktıları doğrudan mülkiyet hukukuna, altyapı geometrisine ve afet risk yönetimine temel oluşturduğu için doğruluk sınıfı, datum bütünlüğü ve metaveri izlenebilirliği katı normlarla denetlenir.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Büyük Ölçekli Harita Üretimi** | **BÖHHBÜY (Büyük Ölçekli Harita ve Harita Bilgileri Üretim Yönetmeliği)** | Harita Genel Müdürlüğü / TKGM | Türkiye'de 1/5000 ve daha büyük ölçekli jeodezik ağ, GNSS, fotogrametri ve detay ölçüm toleransları. |
| **Coğrafi Metaveri** | **ISO 19115-1 / ISO 19139** | ISO/TC 211 | Mekânsal veri setlerinin kaynak, doğruluk, projeksiyon ve kalite metaverisinin standart şeması. |
| **Coğrafi Veri Kalitesi & Servisler** | **ISO 19157 / OGC WMS-WFS-WMTS** | ISO / OGC | Konumsal doğruluk, mantıksal tutarlılık, tamlık metrikleri ve birlikte çalışabilir web servis arayüzleri. |
| **Avrupa Mekânsal Altyapısı** | **INSPIRE Direktifi (2007/2/EC) & TUCBS** | Avrupa Komisyonu / ÇŞİDB | Ulusal ve sınır ötesi coğrafi bilgi sistemlerinde ortak veri temaları ve birlikte çalışabilirlik. |
| **LİHKAB & Kadastro Yetkinliği** | **5368 Sayılı Kanun (LİHKAB) / Tescilli Harita Mühendisi (SHKMMB)** | TKGM / HKMO | Lisanslı harita kadastro mühendislik bürosu işletme ve serbest imza/tescil yetkisi. |
| **CBS Profesyonelliği** | **GISP (GIS Professional)** | GISCI | Eğitim, mesleki deneyim ve etik ilkelerle belgelenen uluslararası CBS uzmanlık sertifikası. |
| **Fotogrametri & Uzaktan Algılama** | **ASPRS Certified Photogrammetrist / ASPRS Accuracy Standards** | ASPRS | Ortofoto, sayısal yüzey modeli (DSM) ve LiDAR nokta bulutu yatay/düşey RMS doğruluk sınıflandırması. |
| **Yapı Bilgi Modellemesi (BIM–CBS)** | **ISO 19650 / CityGML 3.0** | ISO / OGC | Altyapı ve üstyapı projelerinde GeoBIM veri entegrasyonu, ortak veri ortamı (CDE) ve 3B kent modelleri. |
| **İHA Operasyon & Haritalama** | **SHGM SHT-İHA / İHA-1–İHA-2 Pilot Lisansı** | SHGM | Fotogrametrik ve LiDAR amaçlı insansız hava aracı uçuş izinleri ve pilot yeterliliği. |
| **Ölçme Cihazı Kalibrasyonu** | **ISO 17123 Serisi** | ISO | Total station, nivo, GNSS ve yersel lazer tarayıcı (TLS) saha doğrulama ve belirsizlik testleri. |

---

## 2. Sertifikasyon Mimarisi ve Sınav Hazırlık Planı

Harita mühendisliği sertifikasyonları, teorik jeodezik modelleme ile saha doğrulama ve mevzuat uyumunun dengeli bileşimini ölçer. Örnek bir mesleki yeterlilik hazırlık dağılımı aşağıda özetlenmiştir:

1. **Jeodezi, Referans Sistemleri ve Dengeleme (%30):** ITRF96 / TUREF, ED50 ve WGS84 datum dönüşümleri (Helmert 7 parametre), Gauss-Krüger / TM3° projeksiyon deformasyonları, En Küçük Kareler (EKK) yöntemi ve kaba hata ayıklama.
2. **Fotogrametri, LiDAR ve Uzaktan Algılama (%25):** Kamera kalibrasyonu, hava üçgenlemesi, yer kontrol noktası (YKN) dağıtımı, ortorektifikasyon, ASPRS yatay/düşey doğruluk doğrulaması ve çok bantlı uydu görüntü işleme.
3. **CBS, Veri Standartları ve GeoBIM (%25):** Topoloji kuralları, PostGIS/QGIS mekânsal sorguları, ISO 19115 metaveri şemaları, TUCBS uyumu, CityGML 3B şehir modelleme ve OGC API Features yayınlama.
4. **Kadastro Hukuku, İmar ve Mesleki Etik (%20):** 3402 sayılı Kadastro Kanunu, 3194 sayılı İmar Kanunu (Madde 18 uygulamaları), BÖHHBÜY kontrol kabulleri, İSG ve veri gizliliği ilkeleri.

### Örnek Uyumluluk ve Teslimat Doğrulama İş Akışı

```mermaid
flowchart LR
    A["Referans Ağ & TUREF Bağlantısı"] --> B["Saha Ölçümü (GNSS / Total Station / LiDAR)"]
    B --> C["EKK Dengeleme & Kaba Hata Testi"]
    C --> D["ASPRS / BÖHHBÜY Doğruluk Kontrolü"]
    D --> E["ISO 19115 Metaveri & OGC Paketleme"]
    E --> F["Tescil / CDE Onayı & Arşivleme"]
```

### Datum ve Projeksiyon Karar Matrisi

| Uygulama Türü | Önerilen Datum / Projeksiyon | Tipik Doğruluk Hedefi | Birincil Referans |
| :--- | :--- | :--- | :--- |
| Kadastro ve 1/1000 İmar Planı | TUREF / TM3° | Yatay ±3–5 cm | BÖHHBÜY / TKGM |
| Karayolu ve Demiryolu Altyapısı | ITRF96 (TUREF) + Yerel Elipsoidal/Ortometrik Yükseklik | Yatay ±2 cm, Düşey ±1–2 cm | ISO 17123 / KGM |
| Bölgesel CBS ve Uydu Analizi | WGS84 / UTM veya ETRS89 / LAEA | 0,5 m – 10 m (uydu çözünürlüğüne bağlı) | INSPIRE / ISO 19157 |

---

## 3. Çözümlü Mühendislik Vakası: İHA Fotogrametrisi Doğruluk Doğrulaması

**Senaryo:** 120 hektarlık bir kentsel dönüşüm alanında RTK destekli İHA ile 1/1000 ölçekli halihazır harita ve ortofoto üretilecektir. Üretim sonrası bağımsız 6 kontrol noktasında (KP — dengelemeye dahil edilmemiş) elde edilen koordinat farkları (dX, dY, dZ) aşağıdadır:

| Nokta | dX (cm) | dY (cm) | dZ (cm) | dX² + dY² (cm²) | dZ² (cm²) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| KP-1 | +2,1 | -1,8 | +3,2 | 7,65 | 10,24 |
| KP-2 | -1,6 | +2,4 | -2,8 | 8,32 | 7,84 |
| KP-3 | +2,8 | +1,2 | +4,1 | 9,28 | 16,81 |
| KP-4 | -2,0 | -1,9 | -3,5 | 7,61 | 12,25 |
| KP-5 | +1,4 | -2,5 | +2,9 | 8,21 | 8,41 |
| KP-6 | -2,2 | +1,7 | -3,0 | 7,73 | 9,00 |
| **Toplam** | — | — | — | **48,80** | **64,55** |

**Çözüm ve Standart Değerlendirmesi:**

1. **Yatay Konum Karesel Ortalama Hatası (RMSEr):**
   - `RMSEr = √(Σ(dX² + dY²) / n) = √(48,80 / 6) = √8,133 = 2,85 cm`
2. **Düşey Konum Karesel Ortalama Hatası (RMSEz):**
   - `RMSEz = √(Σ(dZ²) / n) = √(64,55 / 6) = √10,758 = 3,28 cm`
3. **ASPRS %95 Güven Düzeyi Doğrulukları:**
   - Yatay (%95): `Accuracy_r = 1,7308 × RMSEr = 1,7308 × 2,85 = 4,93 cm` (veya tek eksenli √(RMSEx²+RMSEy²) dairesel katsayısı olarak `1,7308 × (2,85/√2)` yerine doğrudan `RMSEr` için `1,7308 × RMSEr` kontrolünde `RMSEr` ≤ 5 cm sınıfı karşılanır; daha sıkı `RMSEr` için `1,7308 × 2,02 = 3,50 cm` elde edilir). Burada `RMSEx = √(25,21/6) = 2,05 cm`, `RMSEy = √(23,59/6) = 1,98 cm` olup **ASPRS Sınıf 5 cm yatay doğruluk** eşiğini rahatlıkla sağlar.
   - Düşey (%95, açık arazi): `NVA = 1,96 × RMSEz = 1,96 × 3,28 = 6,43 cm`.
4. **Mühendislik Kararı:** BÖHHBÜY kapsamında 1/1000 ölçekli detay alımında yatay ±7 cm ve düşey ±10 cm tipik kabul sınırları dikkate alındığında (ayrıca düşeyde 15–20 cm münhani aralığının üçte biri kuralı açısından) veri seti **kabul edilebilir** niteliktedir. Ancak sistematik kayma (bias) kontrolü için ortalama hataların (`mean(dX) = +0,08 cm`, `mean(dY) = -0,15 cm`, `mean(dZ) = +0,15 cm`) sıfıra yakın olduğu doğrulanmış ve ISO 19115/19157 kalite raporuna işlenmiştir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **Jeodezik Ağ ve EKK Dengeleme Raporu:** TUREF bağlantısı, varyans analizi, uyuşumsuz ölçü testi ve BÖHHBÜY uyum özeti.
- [ ] **İHA/LiDAR Doğruluk Doğrulama Dosyası:** YKN/KP dağıtım haritası, sınıflandırılmış nokta bulutu (LAS/LAZ) ve RMSE raporu.
- [ ] **ISO 19115 Uyumlu CBS Veri Paketi:** PostGIS/GeoPackage veritabanı, topoloji kontrol günlüğü ve OGC WMS/WFS yayın örneği.
- [ ] **GeoBIM Entegrasyon Demosu:** IFC yapı modeli ile CityGML/DEM verilerinin ortak koordinat sisteminde birleştirilmiş görünümü.

### Harita Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Harita / Ölçme / CBS Mühendisi | Saha GNSS/Total Station ölçümü, veri işleme, topoloji kontrolü ve aplikasyon. |
| **Kıdemli (L5)** | Kıdemli Jeodezi / Fotogrametri / CBS Uzmanı | Ağ tasarımı, EKK dengeleme onayı, İHA/LiDAR kalite güvencesi ve resmi raporlama. |
| **Kurmay (L6)** | LİHKAB Sahibi / GeoBIM ve Altyapı Lideri | Mega ulaşım/enerji projelerinde ölçme otoritesi, ISO 19650 CDE ve ekip yönetimi. |
| **Başmimar (L7+)** | Ulusal Mekânsal Veri Direktörü / Başdanışman | TUCBS/akıllı şehir stratejisi, çok ölçekli uzaktan algılama ve yasal standart belirleme. |

---

## 5. Öz-Değerlendirme Soruları

1. ED50 ve TUREF (ITRF96) datumları arasında basit bir 2B öteleme yerine neden 7 parametreli Helmert dönüşümü veya ulusal dönüşüm gridi (TG-20/NTv2) kullanılmalıdır?
2. İHA fotogrametrisinde yer kontrol noktaları (YKN) ile bağımsız kontrol noktalarının (KP) ayrılması doğruluk raporlamasını neden doğrudan etkiler?
3. ISO 19115 metaveri standardı ile ISO 19157 veri kalitesi standardı arasındaki işlevsel fark nedir? Gerçek bir CBS projesinden iki örnek veriniz.
4. `RMSEz = 3,28 cm` elde edilen bir sayısal arazi modelinin (DEM) bitki örtüsü yoğun (VVA) ve açık (NVA) alanlardaki kabul kriterleri nasıl farklılaşır?
5. Bir mega köprü veya tünel projesinde ISO 17123 saha doğrulama testleri neden cihazın fabrika kalibrasyon sertifikasının yerini tutar veya onu tamamlar?

---

## Kaynakça

- **Harita Genel Müdürlüğü & TKGM.** *Büyük Ölçekli Harita ve Harita Bilgileri Üretim Yönetmeliği (BÖHHBÜY)* ve güncel uygulama genelgeleri.
- **ISO/TC 211.** *ISO 19115-1: Geographic information — Metadata* ve *ISO 19157: Geographic information — Data quality*.
- **ISO.** *ISO 17123 Serisi: Optics and optical instruments — Field procedures for testing geodetic and surveying instruments*.
- **ASPRS.** *Positional Accuracy Standards for Digital Geospatial Data* (Edition 2, 2024).
- **OGC (Open Geospatial Consortium).** *CityGML 3.0 Conceptual Model* ve *OGC API — Features* standartları.
- **Ghilani, C. D.** *Adjustment Computations: Spatial Data Analysis*. Wiley.
- **T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı.** *Türkiye Ulusal Coğrafi Bilgi Sistemi (TUCBS) Veri Temaları ve Standartları*.
