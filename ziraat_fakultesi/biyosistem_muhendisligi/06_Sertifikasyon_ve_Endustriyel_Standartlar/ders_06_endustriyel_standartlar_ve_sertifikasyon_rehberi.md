[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Biyosistem Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Biyosistem Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu rehber, **Biyosistem Mühendisliği** eğitiminde edinilen tarımsal yapılar, sulama-drenaj, yenilenebilir enerji, biyogaz, hassas tarım ve çevre kontrolü yetkinliklerini; uluslararası mühendislik standartlarına, enerji/su akreditasyonlarına ve proje onay süreçlerine taşır.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

Biyosistem mühendisleri; su altyapısı, sera mühendisliği, hayvan barınakları ve biyoenerji tesislerinde güvenlik, verimlilik ve sürdürülebilirlik standartlarını birlikte uygular.

| Kategori | Standart / Sertifikasyon | Yetkili Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Basınçlı Sulama Sistemleri** | **ISO 9261 / ISO 15886 / TS EN** | ISO / TSE | Damla sulama boruları, emitör debi-basınç katsayıları, yağmurlama başlıkları dağılım eşdeğerliği (CU/DU) testleridir. |
| **Sera ve Tarımsal Yapılar** | **EN 13031-1 (Seralar) / Eurocode 1-3** | CEN / TSE | Sera konstrüksiyonunda rüzgar, kar ve bitki yükü güvenlik sınıfları, havalandırma ve çelik tasarım esaslarıdır. |
| **Hayvan Barınakları & Refah** | **DIN 18910 / Welfare Quality** | DIN / AB | Ahır ve kümeslerde termal çevre kontrolü, minimum havalandırma debisi (m³/saat/hayvan) ve amonyak (NH₃) limitleridir. |
| **Su ve Enerji Yönetimi** | **ISO 14046 (Su Ayak İzi) / ISO 50001** | ISO | Tarımsal işletmelerde mavi-yeşil-gri su ayak izi hesabı ve pompa/soğutma/ısıtma enerji verimliliği yönetimidir. |
| **Hassas Tarım & Otomasyon** | **ISO 11783 (ISOBUS) / MQTT-LoRaWAN** | ISO / AEF | Toprak nem sensörleri, VRT sulama kontrolörleri ve meteoroloji istasyonları arasında standart veri haberleşmesidir. |
| **Biyoenerji ve Karbon** | **ISCC / ISO 14064 / AB RED II** | ISCC / ISO / AB | Biyogaz/biyokütle tesislerinde sera gazı emisyon azaltımı doğrulaması ve digestat (fermente gübre) kalite standardıdır. |
| **Tarımsal Danışmanlık & Yetki** | **TMMOB ZMO / SMM Belgesi / ÇKS-CBS** | ZMO / TOB | Sulama projeleri, arazi toplulaştırma, drenaj ve tarımsal yapı projelerinde yasal mühendis imzası (SMM) yetkisidir. |

---

## 2. Sınav ve Mühendislik Yetkinlik Dağılımı

DSİ, Tarım ve Kırsal Kalkınmayı Destekleme Kurumu (TKDK/IPARD) proje danışmanlığı ve mühendislik akreditasyon süreçleri için önerilen hazırlık planı:

1. **Hidrolik, Sulama ve Drenaj (%30):** Evapotranspirasyon (FAO-56 Penman-Monteith), boru sürtünme kayıpları (Hazen-Williams / Darcy-Weisbach), pompa seçimi ve drenaj modülü hesabı.
2. **Tarımsal Yapılar ve İklimlendirme (%25):** Isı transferi (U-değeri), sera ısıtma-soğutma (pad-fan), psikrometri ve statik yük güvenliği.
3. **Biyoenerji, Atık ve Çevre (%20):** Anaerobik çürütme (biyogaz verimi), gübre yönetimi, koku/emisyon kontrolü ve güneş enerjili sulama (GES).
4. **Sensörler, CBS ve Proje Yönetimi (%25):** Uzaktan algılama (ET/NDVI), SCADA/IoT entegrasyonu, IPARD teknik şartname ve fizibilite (NPV/IRR).

---

## 3. Çözümlü Uygulama Vakası: Güneş Enerjili Damla Sulama Pompası ve PV Panel Boyutlandırması

**Senaryo:** 5 hektarlık meyve bahçesi için tasarlanan damla sulama sisteminde günlük maksimum su ihtiyacı **ETc = 6 mm/gün**, sistem uygulama randımanı **Ea = %90**, toplam dinamik yükseklik **TDH = 45 m**, pompa-motor birleşik verimi **η_p = %62** ve bölgedeki tasarım dönemi ortalama eşdeğer güneşlenme süresi **PSH = 5,5 saat/gün**'dür. Sistem kayıp katsayısı (sıcaklık, kablo, inverter/sürücü) **PR = 0,78** alınacaktır.

**Çözüm:**
1. **Günlük Brüt Sulama Suyu Hacmi (Q_gün):**
   - Net ihtiyaç: `50.000 m² × 0,006 m = 300 m³/gün`.
   - Brüt ihtiyaç: `Q_gün = 300 ÷ 0,90 = 333,3 m³/gün`.
2. **Günlük Hidrolik Enerji ve Elektrik Enerjisi İhtiyacı:**
   - Su yoğunluğu `ρ = 1.000 kg/m³`, yerçekimi ivmesi `g = 9,81 m/s²`:
     `E_hid = (ρ × g × Q_gün × TDH) ÷ 3.600.000 (kWh/gün)`
     `E_hid = (1.000 × 9,81 × 333,3 × 45) ÷ 3.600.000 ≈ 40,87 kWh/gün`.
   - Gerekli elektrik enerjisi:
     `E_el = E_hid ÷ η_p = 40,87 ÷ 0,62 ≈ 65,92 kWh/gün`.
3. **Nominal PV Dizi Gücü (P_PV) ve Pompa Debisi:**
   - `P_PV = E_el ÷ (PSH × PR) = 65,92 ÷ (5,5 × 0,78) = 65,92 ÷ 4,29 ≈ 15,37 kWp`.
   - Uygulamada 550 Wp standart monokristal panellerden `15.370 ÷ 550 ≈ 27,95` → **28 adet panel** (`28 × 0,55 = 15,4 kWp`) seçilir.
   - Ortalama 5,5 saatte basılacak debi: `333,3 ÷ 5,5 ≈ 60,6 m³/saat` (veya `16,8 L/s`).
4. **Mühendislik Doğrulaması:** MPPT özellikli solar pompa sürücüsü ve aşırı basınç emniyet valfi eklenmeli; ISO 9261 uyarınca en uzak emitörde basınç sapması işletme basıncının **±%10** sınırını aşmamalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Hidrolik Sulama Projesi:** EPANET veya benzeri yazılımla doğrulanmış basınç-hız çizelgesi ve parsel boru çapı seçimi.
- [ ] **Sera/Ahır Isı Dengesi Tablosu:** EN 13031-1 veya DIN 18910 uyumlu U-değeri ve kış/yaz havalandırma debisi hesabı.
- [ ] **Solar Sulama veya Biyogaz Fizibilitesi:** Yıllık enerji üretimi, CO₂ azaltımı ve geri ödeme süresi (Payback) analizi.
- [ ] **IPARD / TKDK Teknik Şartname Örneği:** Metraj, keşif ve kalite uygunluk beyanı dosyası.

---

## 5. Kariyer Merdiveni ve Öz Değerlendirme

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Sulama/Sera Proje Mühendisi / Saha Kontrolör | Ölçüm, topografya, boru metrajı ve sensör kurulumu. |
| **Kıdemli (L5)** | Biyosistem Tasarım Uzmanı / Enerji Verimliliği Uzmanı | Otomatik fertigasyon, sera iklim kontrolü ve biyogaz tesis tasarımı. |
| **Lider (L6)** | Sulama Altyapı Müdürü / IPARD Proje Yöneticisi | Anahtar teslim tarımsal tesis yönetimi, ihale ve akreditasyon denetimi. |
| **Üst Düzey (L7+)** | Agrotech CTO / Sürdürülebilir Su-Enerji Başdanışmanı | Bölgesel havza su yönetimi, otonom sera yatırımları ve karbon sertifikasyonu. |

### Öz Değerlendirme Soruları
1. ISO 9261 standardında tanımlanan emitör imalat varyasyon katsayısı (CV) değerinin basınçlı sulama dağılım eşdeğerliği (DU) üzerindeki etkisini açıklayınız.
2. EN 13031-1 standardı uyarınca yüksek rakımlı bölgelerde sera çelik konstrüksiyonu tasarlanırken hangi kritik yük kombinasyonları önceliklendirilir?
3. Bir büyükbaş hayvan ahırında kış aylarında minimum havalandırma debisi belirlenirken nem uzaklaştırma mı yoksa amonyak seyreltme mi daha kısıtlayıcıdır? Gerekçelendiriniz.
4. Güneş enerjili sulama tasarımında pompa verimi (%62) yerine daha düşük verimli (%45) bir pompa seçilmesinin gereken PV panel alanına ve yatırım maliyetine etkisini hesaplayınız.

---

## Kaynakça
- ISO 9261. *Agricultural irrigation equipment — Emitters and emitting pipe — Specification and test methods*.
- CEN (2019). *EN 13031-1: Greenhouses — Design and construction — Commercial production greenhouses*.
- Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998). *Crop evapotranspiration — Guidelines for computing crop water requirements (FAO Irrigation and Drainage Paper 56)*.
- DIN 18910. *Thermal insulation for closed livestock buildings*.
- ISO 14046 (2014). *Environmental management — Water footprint — Principles, requirements and guidelines*.
