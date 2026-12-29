[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Optik Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Optik Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Hassas optikte bir yüzeyin kalitesi kelimelerle değil; ISO 10110 dalga cephesi hatası, yüzey pürüzlülüğü ve çizik-çukur tolerans kodlarıyla konuşulur.”*

Bu modül, **Optik Mühendisliği** alanında tasarlanan görüntüleme mercekleri, lazer rezonatörleri, fiber optik bileşenler, ince film kaplamalar ve fotonik sistemlerin uluslararası teknik çizim, görüntü kalitesi, lazer güvenliği ve çevresel dayanım standartlarıyla uyumunu sistematize eder.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Optik Teknik Çizim** | **ISO 10110 Serisi** | ISO | Mercek ve prizmalarda malzeme kusuru (`1/`), gerilim (`0/`), yüzey şekli (`3/`), merkezkaç (`4/`) ve kusur (`5/`) kodlaması. |
| **Yüzey Kusurları (ABD/TR)** | **MIL-PRF-13830B** | DoD | Klasik çizik-çukur (*Scratch-Dig*, ör. `20-10`, `60-40`) lazer/görüntüleme yüzey kalite belirlemesi. |
| **Lazer Güvenliği** | **IEC 60825-1 / ANSI Z136.1** | IEC / ANSI | Lazer ürünlerinin Sınıf 1, 1M, 2, 3R, 3B, 4 sınıflandırması, `MPE` ve `NOHD` güvenlik mesafesi hesabı. |
| **Görüntüleme Performansı** | **ISO 9334 / 9335 & ISO 12233** | ISO | Optik Modülasyon Transfer Fonksiyonu (MTF) ve dijital kamera uzamsal çözünürlük (SFR) ölçümü. |
| **Optik Kaplama Dayanımı** | **ISO 9211-1..4** | ISO | Yansıma önleyici (AR) ve ayna kaplamalarda yapışma, aşınma, tuz sisi ve lazer hasar eşiği (LIDT). |
| **Lazer Hasar Eşiği** | **ISO 21254-1 / -2** | ISO | Yüksek enerjili lazer optiklerinde (`J/cm²` veya `W/cm²`) 1-on-1 ve S-on-1 hasar eşiği testi. |
| **Çevresel Dayanım** | **ISO 9022 Serisi** | ISO | Optik cihazlarda nem, sıcaklık şoku, toz, titreşim ve mantar direnci laboratuvar testleri. |
| **Fiber Optik & Fotobiyoloji** | **IEC 61280 / IEC 62471** | IEC | Fiber zayıflama/geri yansıma (ORL) testleri ve geniş bantlı LED/aydınlatma göz güvenliği. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Bir optik alt sistemin üretim ve kabul doğrulaması dört temel ölçüte dayanır:

1. **ISO 10110 Dalga Cephesi ve Şekil Toleransı (`3/`):** Interferometrik ölçümde yüzey şekli hatası `3/A(B/C)` olarak gösterilir (`A`: toplam güç+düzensizlik saçak sayısı, `B`: düzensizlik, `C`: dönel simetrik olmayan hata; referans dalga boyu aksi belirtilmedikçe **`λ = 546.07 nm`** `e`-çizgisidir). Hassas lazer optiklerinde genellikle `≤ λ/10` (`RMS ~ λ/40`) hedeflenir.
2. **Yüzey Kusuru (`5/` ve Scratch-Dig):** Yüksek enerjili lazerlerde saçılma ve hasarı önlemek için **MIL-PRF-13830B `10-5`** veya **`20-10`** (`ISO 10110-7: 5/ 2×0.04` eşdeğeri) talep edilir; tüketici merceklerinde `60-40` standarttır.
3. **Lazer Sınıfı ve Göz Güvenliği (IEC 60825-1):** Görünmez `1064 nm` ve `1550 nm` lazerler insan retinası/korneası üzerinde farklı soğurulur (`1550 nm` göz güvenli dalga boyu bandı retina hasarını engeller ama kornea `MPE` sınırına tabidir). Açık ışınlı `Sınıf 3B/4` sistemlerde kilitli muhafaza (*interlock*), koruyucu gözlük (`OD` değeri **EN 207** uyumlu) ve **NOHD** hesabı zorunludur.
4. **Kırınım Sınırı ve MTF Doğrulaması:** Bir optik sistemin teorik maksimum açısal çözünürlüğü Rayleigh kriteri (`θ = 1.22 λ / D`) ve kesme uzamsal frekansı (`ν_c = 1 / (λ · F/#)`) ile doğrulanır.

---

## 3. Çözümlü Mühendislik Vakası: Lazer Göz Güvenliği (NOHD) ve Koruyucu Gözlük (OD) Hesabı

**Senaryo:** Bir laboratuvarda sürekli dalga (CW), $\lambda = 1064\text{ nm}$ (Nd:YAG), ortalama çıkış gücü $P = 2{,}0\text{ W}$, başlangıç demet çapı $a = 2{,}0\text{ mm}$ ve tam açılı demet ıraksaması $\phi = 1{,}5\text{ mrad}$ olan **Sınıf 4** bir lazer kullanılmaktadır. `0.25 s` ile `10 s` arası maruziyet için bu dalga boyunda izin verilen maksimum maruziyet değerinin (**MPE**) yaklaşık $50\text{ W/m}^2$ (`5.0 mW/cm²`) olduğu varsayılmıştır.
1. **Nominal Göz Tehlike Mesafesini (NOHD)** hesaplayınız.
2. Doğrudan `7 mm` göz bebeği (`A_pupil = 3.85 × 10⁻⁵ m²`) içine tam güç girmesi riskine karşı **EN 207 / IEC 60825-1** uyarınca gereken minimum optik yoğunluğu (**OD**) bulunuz.

**Çözüm:**
1. **Nominal Göz Tehlike Mesafesi (NOHD — Gaussian olmayan dairesel yaklaşım):**
   $$\text{NOHD} = \frac{1}{\phi}\left(\sqrt{\frac{4 P}{\pi \cdot \text{MPE}}} - a\right)$$
   İç terim:
   $$\sqrt{\frac{4 \times 2{,}0}{\pi \times 50}} = \sqrt{\frac{8{,}0}{157{,}08}} = \sqrt{0{,}05093} \approx 0{,}2257\text{ m}$$
   $$\text{NOHD} = \frac{0{,}2257 - 0{,}0020}{0{,}0015} \approx 149{,}1\text{ m}$$
   *Değerlendirme:* Çıplak gözle bakışta `149 m` mesafeye kadar tehlike sürer; bu nedenle ışın yolu kapalı tüplerle çevrilmeli ve sınıf 1 muhafaza veya gözlük zorunlu kılınmalıdır.
2. **Gerekli koruyucu gözlük optik yoğunluğu (OD):**
   Göz bebeğindeki en kötü durum ışın yoğunluğu:
   $$E_{\text{göz}} = \frac{P}{A_{\text{pupil}}} = \frac{2{,}0}{3{,}85 \times 10^{-5}} \approx 51\,948\text{ W/m}^2$$
   $$\text{OD} = \log_{10}\left(\frac{E_{\text{göz}}}{\text{MPE}}\right) = \log_{10}\left(\frac{51\,948}{50}\right) = \log_{10}(1\,039) \approx 3{,}02$$
   *Pratik seçim:* Güvenlik payıyla en az **OD ≥ 4** (`1064 nm` için EN 207 **`D LB4`** veya üzeri, yüksek darbe enerjisinde ek `M`/`R` dereceli) lazer koruyucu gözlük şart koşulmalıdır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları (LSO / Optik Mühendisliği Yetkinliği):**
1. **Geometrik ve Fiziksel Optik (%25):** Aberasyonlar, kırınım sınırı, MTF, polarizasyon ve interferometri.
2. **ISO 10110 & Tolerans Analizi (%25):** Çizim kodlaması, `3/` şekil hatası, `4/` merkezkaç, `5/` çizik-çukur ve Monte Carlo tolerans.
3. **Lazer Güvenliği ve Standartlar (%30):** IEC 60825-1, ANSI Z136.1, MPE, NOHD, EN 207 OD seçimi ve LIDT (ISO 21254).
4. **Kaplama, Ölçüm ve Çevresel Testler (%20):** ISO 9211, ISO 9022, spektrofotometri ve dalga cephesi testi.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **ISO 10110 Üretim Çizimi:** Tekli veya çiftli mercek için eksiksiz `0/`, `1/`, `2/`, `3/`, `4/`, `5/` ve kaplama notasyonu.
- [ ] **Zemax / Code V Tolerans & MTF Raporu:** As-built MTF düşüşü (`≥ %90` hedef), spot diyagram ve dalga cephesi RMS.
- [ ] **Lazer Güvenlik Dosyası (IEC 60825-1):** Sınıflandırma hesabı, `NOHD`, `OD` seçimi ve laboratuvar erişim/interlock planı.
- [ ] **ISO 9211 / 21254 Kaplama Şartnamesi:** Spektral yansıma eğrisi, aşınma ve lazer hasar eşiği kabul kriterleri.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Optik Test / Metroloji Mühendisi | Interferometre, spektrofotometre, MTF ölçümü ve ISO 10110 giriş kalite kontrol. |
| **Kıdemli (L5)** | Senior Optical Design Engineer | Mercek/lazer tasarımı, tolerans bütçelemesi ve tedarikçi üretim aktarımı. |
| **Kurmay (L6)** | Lead Photonics / LSO Architect | Savunma/uzay elektro-optik sistem mimarisi ve ISO 9022 / IEC 60825-1 uyumu. |
| **Başmimar (L7+)** | Principal Optical Systems Fellow | Litografi, LiDAR veya uzay teleskobu platform stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. **ISO 10110-5** standardında bir optik yüzey üzerindeki `3/ 2(0.5/0.2)` notasyonunun her bir bileşenini açıklayınız.
2. `1064 nm` ve `1550 nm` dalga boylu lazerler arasında insan gözü anatomisi ve `MPE` açısından temel güvenlik farkı nedir?
3. **IEC 60825-1** standardında `Sınıf 3B` ile `Sınıf 4` lazerler arasındaki temel tehlike farkını (dağınık yansıma ve yangın riski dahil) belirtiniz.
4. `λ = 550 nm` ve `F/2.0` olan kırınım sınırlı bir merceğin teorik MTF kesme frekansını (`çizgi çifti/mm`) hesaplayınız.
5. Yüksek güçlü darbeli lazer optiklerinde **ISO 21254** kapsamındaki *LIDT (Laser-Induced Damage Threshold)* testinde `1-on-1` ve `S-on-1` test modları arasındaki fark nedir?

---

## Kaynakça

1. ISO (2015–2023). *ISO 10110 Series: Optics and Photonics — Preparation of Drawings for Optical Elements and Systems*.
2. IEC (2014 / 2021). *IEC 60825-1: Safety of Laser Products — Part 1: Equipment Classification and Requirements*.
3. ANSI (2022). *ANSI Z136.1: Safe Use of Lasers*.
4. ISO (2011 / 2018). *ISO 21254-1 / -2 (Laser-Induced Damage Threshold)* & *ISO 9211 (Optical Coatings)*.
5. ISO (2012–2016). *ISO 9022 (Environmental Test Methods)* & *ISO 12233 (Resolution and Spatial Frequency Responses)*.
6. U.S. DoD. *MIL-PRF-13830B: Optical Components for Fire Control Instruments*.
