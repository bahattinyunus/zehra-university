[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Ulaşım Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Ulaşım Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Ulaşım mühendisliği yalnızca asfalt ve ray döşemek değil; zamanı, güvenliği, erişilebilirliği ve karbon ayak izini dengeli bir ağda yönetmektir.” — **Ulaştırma Planlama İlkesi***

Bu modül, **Ulaşım Mühendisliği** bilgi birikimini geometrik yol tasarımı (AASHTO, KGM), kapasite ve hizmet düzeyi analizi (HCM), yol güvenliği denetimi (ISO 39001, iRAP), demiryolu sinyalizasyon emniyeti (EN 50126/50129), üstyapı ve akıllı ulaşım sistemleri (ITS) standartlarına dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Bölgesel otoyollardan yüksek hızlı demiryollarına ve kentsel sinyalize kavşaklardan liman/havalimanı entegrasyonuna kadar her ulaşım altyapısı, ölçülebilir kapasite, kaza azaltım ve dayanıklılık standartlarına göre onaylanır.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Karayolu Geometrik Tasarım** | **AASHTO Green Book & KGM Karayolu Tasarım El Kitabı** | AASHTO / KGM | Tasarım hızı, görüş mesafesi, yatay/düşey kurp, dever ve enkesit standartları. |
| **Kapasite ve Hizmet Düzeyi** | **HCM 7 (Highway Capacity Manual)** | TRB | Otoyol, çok şeritli yol, sinyalize/dönel kavşak ve yaya tesislerinde LOS A–F analizi. |
| **Yol Trafik Güvenliği Yönetimi** | **ISO 39001 / Yol Güvenliği Denetçisi (RSA)** | ISO / KGM–EU | Karayolu güvenliği yönetim sistemi, kaza kara noktası analizi ve proje aşaması güvenlik denetimi. |
| **Üstyapı (Asfalt/Beton) Tasarımı** | **AASHTO 1993 / AASHTOWare Pavement ME / KTŞ** | AASHTO / KGM | Esnek/rijit üstyapı kalınlığı, eşdeğer tek dingil yükü (ESAL) ve bitümlü sıcak karışım şartnamesi. |
| **Demiryolu RAMS & Emniyet** | **EN 50126 / EN 50128 / EN 50129 (CENELEC)** | CENELEC | Raylı sistem güvenilirlik, kullanılabilirlik, sürdürülebilirlik ve sinyalizasyon (ERTMS/ETCS) SIL 4. |
| **Sinyalizasyon & Trafik Kontrol** | **MUTCD / TS EN 12368 / TS EN 12675** | FHWA / CEN / TSE | Trafik levhaları, yol çizgileri, sinyal lambaları ve sinyal kontrolör güvenlik standartları. |
| **Akıllı Ulaşım Sistemleri (ITS)** | **ISO/TC 204 / ETSI C-ITS / GTFS** | ISO / ETSI | Araç–altyapı haberleşmesi (V2X), adaptif sinyal kontrolü ve toplu taşıma açık veri standardı. |
| **Ulaştırma Uzmanlık Sertifikaları** | **PTOE (Professional Traffic Operations Engineer)** | TPCB / ITE | Trafik operasyonları, kavşak analizi, güvenlik ve ITS tasarım yetkinlik sertifikası. |
| **Erişilebilirlik & Aktif Ulaşım** | **TS 9111 / Bisiklet Yolları Yönetmeliği** | TSE / ÇŞİDB | Engelsiz yaya geçitleri, hissedilebilir yüzeyler ve güvenli kentsel bisiklet ağı standartları. |
| **Sürdürülebilir Kentsel Hareketlilik** | **SUMP (Sustainable Urban Mobility Plan) / ISO 37120** | AB / ISO | Toplu taşıma payı, karbon azaltımı ve çok modlu kentsel ulaşım performans göstergeleri. |

---

## 2. Hizmet Düzeyi (LOS) ve Ulaştırma Sınav Hazırlık Planı

HCM 7 kapsamında trafik kalitesi, yolcunun/sürücünün algıladığı gecikme, yoğunluk veya hızla **A'dan F'ye** sınıflandırılır (sinyalize kavşaklarda kontrol gecikmesi `d`, sn/taşıt):

| Hizmet Düzeyi (LOS) | Sinyalize Kavşak Gecikmesi (sn/taşıt) | Operasyonel Anlam |
| :---: | :---: | :--- |
| **LOS A** | ≤ 10 | Serbest akım; çok düşük gecikme |
| **LOS B** | > 10 – 20 | Kararlı akım; çoğu taşıt yeşil dalgada ilerler |
| **LOS C** | > 20 – 35 | Kabul edilebilir kentsel tasarım hedefi |
| **LOS D** | > 35 – 55 | Yoğun saat kentsel sınırı; kuyruklar belirgin |
| **LOS E** | > 55 – 80 | Kapasite sınırı; yüksek gecikme ve değişkenlik |
| **LOS F** | > 80 (veya v/c > 1,0) | Aşırı doygunluk ve tıkanıklık |

### Örnek Sertifikasyon ve Sınav Hazırlık Planı
1. **Ulaştırma Planlaması ve Talep Modelleme (%25):** 4-aşamalı model (üretim, dağılım, tür seçimi, atama), Origin–Destination (O–D) matrisi ve SUMP stratejileri.
2. **Trafik Mühendisliği ve Kapasite (%25):** HCM 7, Webster optimal devre süresi, doygun akım hızı, koordinasyon (yeşil dalga) ve mikro-simülasyon (VISSIM/SUMO).
3. **Geometrik Tasarım, Üstyapı ve Raylı Sistem (%30):** Yatay/düşey kurp, görüş mesafesi, ESAL hesabı, üstyapı tabaka tasarımı ve demiryolu gabari/eğim kısıtları.
4. **Yol Güvenliği, ITS ve Mevzuat (%20):** ISO 39001, RSA güvenlik denetimi, kara nokta istatistiği ve V2X/GTFS veri standartları.

---

## 3. Çözümlü Mühendislik Vakası: Sinyalize Kavşak İçin Webster Optimal Devre Süresi ve Kapasite Analizi

**Senaryo:** Dört kollu, iki fazlı (Faz 1: Doğu–Batı, Faz 2: Kuzey–Güney) kentsel bir sinyalize kavşakta yoğun saat verileri aşağıdaki gibidir:
- Faz 1 kritik akım hacmi: `q_1 = 720 taşıt/saat`, doygun akım hızı: `s_1 = 1800 taşıt/saat`
- Faz 2 kritik akım hacmi: `q_2 = 540 taşıt/saat`, doygun akım hızı: `s_2 = 1800 taşıt/saat`
- Faz başına toplam kayıp zaman: `l_1 = l_2 = 4,0 s` (toplam `L = 8,0 s`)

**Çözüm ve HCM / Webster Değerlendirmesi:**

1. **Akım Oranları (`y_i = q_i / s_i`) ve Toplam Akım Oranı (`Y`):**
   - `y_1 = 720 / 1800 = 0,40`
   - `y_2 = 540 / 1800 = 0,30`
   - `Y = y_1 + y_2 = 0,40 + 0,30 = 0,70` (`Y < 1,0` olduğundan doygunluk öncesi çözüm mümkündür.)
2. **Webster Optimal Devre Süresi (`C_0`):**
   - `C_0 = (1,5 × L + 5) / (1 − Y)`
   - `C_0 = (1,5 × 8 + 5) / (1 − 0,70) = 17 / 0,30 = 56,7 s` → Pratik seçim: **`C = 60 s`**
3. **Efektif Yeşil Süre Dağıtımı (Kullanılabilir yeşil `G_e = C − L = 60 − 8 = 52 s`):**
   - `g_1 = G_e × (y_1 / Y) = 52 × (0,40 / 0,70) = 29,7 s ≈ 30 s`
   - `g_2 = G_e × (y_2 / Y) = 52 × (0,30 / 0,70) = 22,3 s ≈ 22 s`
4. **Doygunluk Derecesi (`X_i = q_i × C / (s_i × g_i)`) Kontrolü:**
   - Faz 1: `X_1 = (720 × 60) / (1800 × 30) = 43.200 / 54.000 = 0,80`
   - Faz 2: `X_2 = (540 × 60) / (1800 × 22) = 32.400 / 39.600 = 0,82`
5. **Mühendislik Kararı:** Dengeli `X ≈ 0,80–0,82` doygunluk derecesi, kavşağın aşırı kuyruklanma olmadan çalışmasını sağlar. Nihai proje onayı öncesinde yaya geçit asgari yeşil süresi, bisikletli güvenliği ve **HCM 7 kontrol gecikmesi (`LOS`)** mikro-simülasyonla doğrulanmalı ve **TS EN 12675** sinyal güvenlik aralıkları (sarı + tüm kırmızı) kontrol edilmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **HCM 7 Kavşak & Koridor Analiz Raporu:** Webster hesabı, LOS tablosu ve SUMO/VISSIM simülasyon çıktısı.
- [ ] **Geometrik Yol ve Görüş Mesafesi Dosyası:** Civil 3D/OpenRoads yatay-düşey eksen, dever ve AASHTO/KGM kontrol listesi.
- [ ] **Yol Güvenliği Denetim (RSA) Raporu:** Kaza risk matrisi, yaya/bisiklet çatışma noktaları ve iyileştirme önerileri.
- [ ] **GTFS / SUMP Mobilite Analizi:** QGIS/Python ile toplu taşıma erişilebilirlik izokron haritası ve tür seçimi senaryosu.

### Ulaşım Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Trafik / Ulaştırma / Altyapı Mühendisi | Trafik sayımı, sinyal zamanlaması, yol geometrisi çizimi ve simülasyon desteği. |
| **Kıdemli (L5)** | Senior Traffic / Highway / Rail Engineer | HCM/PTOE analiz onayı, RSA denetimi, üstyapı ve kavşak tasarım sorumluluğu. |
| **Kurmay (L6)** | Ulaşım Planlama Müdürü / ITS Lideri | Kent ölçeğinde SUMP, C-ITS/adaptif sinyal ağı ve raylı sistem entegrasyonu. |
| **Başmimar (L7+)** | Mega Altyapı Direktörü / Başdanışman | Bölgesel yüksek hızlı tren, otoyol ve sürdürülebilir lojistik koridor stratejisi. |

---

## 5. Öz-Değerlendirme Soruları

1. Bir kavşakta devre süresini (`C`) gereğinden fazla uzatmak (ör. 60 s yerine 150 s) kapasiteyi bir miktar artırsa da ortalama gecikme ve yaya uyumu üzerinde nasıl olumsuz etki yaratır?
2. KGM/AASHTO standartlarına göre ıslak zeminde frenleme mesafesi (SSD) hesabı yapılırken algı–reaksiyon süresi (`t_r = 2,5 s`) hangi sürücü senaryosunu temsil eder?
3. Yol güvenliği denetimi (RSA) ile mevcut bir kavşaktaki kaza kara noktası incelemesi arasındaki zamanlama ve amaç farkı nedir?
4. Demiryolu sinyalizasyonunda CENELEC EN 50129 kapsamında SIL 4 gerekliliği neden karayolu trafik ışıklarına göre çok daha yüksek doğrulama maliyeti getirir?
5. Bir kentin karbon emisyonunu azaltmayı hedefleyen SUMP planında yalnızca yeni şerit eklemek neden çoğu zaman "tetiklenmiş talep (induced demand)" etkisiyle ters sonuç verir?

---

## Kaynakça

- **TRB (Transportation Research Board).** *Highway Capacity Manual (HCM 7th Edition)*.
- **AASHTO.** *A Policy on Geometric Design of Highways and Streets (Green Book)* ve *Guide for Design of Pavement Structures*.
- **Karayolları Genel Müdürlüğü (KGM).** *Karayolu Tasarım El Kitabı* ve *Karayolu Teknik Şartnamesi (KTŞ)*.
- **ISO.** *ISO 39001: Road traffic safety (RTS) management systems*.
- **CENELEC.** *EN 50126 / EN 50128 / EN 50129: Railway applications — RAMS and Safety-related electronic systems*.
- **Roess, R. P., Prassas, E. S. & McShane, W. R.** *Traffic Engineering*. Pearson.
