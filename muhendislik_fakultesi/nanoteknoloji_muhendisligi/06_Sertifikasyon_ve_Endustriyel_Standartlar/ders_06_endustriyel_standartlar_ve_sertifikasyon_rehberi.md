[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Nanoteknoloji Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Nanoteknoloji Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Aşağıda daha çok yer var; ancak o ölçekte kontrol, ölçülebilirlik ve güvenlik her şeyden önce gelir.” — **Richard Feynman (uyarlama)***

Bu modül, **Nanoteknoloji Mühendisliği** yetkinliklerini nano-malzeme terminolojisi, boyut/yüzey karakterizasyonu (DLS, TEM, BET, XRD), temiz oda (cleanroom) sınıfları, nano-toksikoloji/İSG protokolleri ve yarıiletken/biyomedikal düzenleyici standartlara dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Nanometre ölçeğinde (1–100 nm) yüzey/hacim oranı üstel biçimde arttığı için klasik yığın (bulk) malzeme test yöntemleri yetersiz kalır; güvenilir ticarileşme, ISO/TC 229 ve ASTM E56 standartlarına uyumlu karakterizasyon ve güvenlik belgeleriyle sağlanır.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Nanoteknoloji Terminoloji** | **ISO/TS 80004 Serisi** | ISO/TC 229 | Nano-nesne, nanopartikül, nanolif ve nano-plaka için uluslararası yasal ve bilimsel tanımlar. |
| **Nano-Karakterizasyon (DLS / SAXS)** | **ISO 22412 / ISO 17867 / ASTM E2490** | ISO / ASTM | Dinamik ışık saçılımı (DLS) ve küçük açı X-ışını saçılımıyla parçacık boyut dağılımı ve PDI. |
| **Yüzey Alanı & Gözeneklilik** | **ISO 9277 (BET) / ISO 15901** | ISO | Gaz adsorpsiyonuyla özgül yüzey alanı (m²/g) ve mezogözenek dağılımı karakterizasyonu. |
| **Temiz Oda Standartları** | **ISO 14644-1 / ISO 14644-2** | ISO/TC 209 | Yarıiletken ve nanolithografi üretim alanlarında parçacık sayımına dayalı ISO Class 1–9 sınıfları. |
| **Nano-Güvenlik & İSG** | **ISO/TS 12901 / NIOSH Nanomaterials** | ISO / NIOSH | Mühendislik ürünü nanomalzemelerde kontrol bandı (control banding), solunum koruması ve maruziyet. |
| **Kimyasal Kayıt & AB Mevzuatı** | **REACH (Ekleri — Nanoformlar) / KKDİK** | ECHA / ÇŞİDB | Nanoformların ayrı karakterizasyonu, güvenlik bilgi formu (SDS) ve çevresel kader değerlendirmesi. |
| **Biyouyumluluk (Nanotıp)** | **ISO 10993 Serisi / FDA Nano Guidance** | ISO / FDA | İlaç taşıyıcı nanopartikül ve nano-kaplamalı implantların sitotoksisite ve hemouyumluluk testleri. |
| **Yarıiletken & ESD Kontrolü** | **SEMI Standartları / ANSI/ESD S20.20** | SEMI / ESDA | Wafer üretimi, ince film biriktirme (ALD/CVD/PVD) ve elektrostatik deşarj (ESD) kontrolü. |
| **Yüzey & Mikroskopi Kalibrasyonu** | **ISO 19749 (SEM) / ISO 21363 (TEM)** | ISO | Taramalı ve geçirmeli elektron mikroskobisiyle istatistiksel olarak anlamlı boyut ölçümü. |
| **Laboratuvar Akreditasyonu** | **ISO/IEC 17025** | ISO/IEC / TÜRKAK | Temiz oda ölçümü ve nano-karakterizasyon laboratuvarlarında izlenebilir kalibrasyon güvencesi. |

---

## 2. Temiz Oda Sınıflandırması (ISO 14644-1) ve Hazırlık Planı

Nanofabrikasyon, sensör ve mikroelektronik projelerinde ortam kirliliği doğrudan üretim verimini (yield) belirler:

| ISO Sınıfı | ≥ 0,1 µm Maks. Parçacık / m³ | ≥ 0,5 µm Maks. Parçacık / m³ | Tipik Uygulama Alanı |
| :--- | :---: | :---: | :--- |
| **ISO Class 3** | 1.000 | 35 | İleri EUV litografi ve kuantum/nano-transistör üretimi |
| **ISO Class 5** | 100.000 | 3.520 | Steril nano-ilaç dolumu, MEMS ve optoelektronik |
| **ISO Class 6** | 1.000.000 | 35.200 | İnce film kaplama, sensör paketleme ve Ar-Ge laboratuvarı |
| **ISO Class 7** | Sınır belirtilmez | 352.000 | Biyomedikal cihaz montajı ve ön hazırlık alanları |

### Örnek Sertifikasyon ve Sınav Hazırlık Planı
1. **Nano-Fizik, Yüzey Bilimi ve Ölçek Etkileri (%25):** Kuantum sınırlama, yüzey enerjisi, Gibbs–Thomson etkisi, plazmonik ve zeta potansiyel kararlılığı.
2. **Sentez ve Nanofabrikasyon (%25):** Yukarıdan aşağıya (litografi, RIE) ve aşağıdan yukarıya (sol-jel, hidrotermal, ALD, CVD) yöntemler ile ISO 14644 temiz oda kuralları.
3. **İleri Karakterizasyon ve Metroloji (%30):** XRD (Scherrer), SEM/TEM/AFM, DLS, XPS, Raman, FTIR ve ölçüm artefaktlarının ayırt edilmesi.
4. **Nano-Toksikoloji, REACH ve Regülasyon (%20):** ISO/TS 12901 risk bantlaması, SDS güncellemesi, atık yönetimi ve ISO 10993 biyouyumluluk.

---

## 3. Çözümlü Mühendislik Vakası: XRD Scherrer Denklemi ile Kristalit Boyutu Hesabı

**Senaryo:** Fotokatalitik kaplama için sol-jel yöntemiyle sentezlenen anataz `TiO₂` nanopartiküllerinin Cu-Kα radyasyonlu (`λ = 0,15406 nm`) X-ışını kırınım (XRD) deseninde (101) kırınım piki `2θ = 25,30°` konumunda ölçülmüştür. Yarı yükseklikteki tam genişlik (FWHM) ölçümü `B_ölçülen = 0,58°` ve aynı koşullarda standart `LaB₆` referansıyla belirlenen cihaz genişlemesi `B_cihaz = 0,12°`'dir. Şekil faktörü `K = 0,90` alınacaktır.

**Çözüm ve Karakterizasyon Yorumu:**

1. **Cihaz Kaynaklı Genişlemenin Düzeltilmesi (Gauss Yaklaşımı):**
   - `β_derece = √(B_ölçülen² − B_cihaz²) = √(0,58² − 0,12²) = √(0,3364 − 0,0144) = √0,3220 = 0,567°`
2. **Radyana Dönüşüm:**
   - `β = 0,567 × (π / 180) = 0,00990 rad`
   - `θ = 25,30° / 2 = 12,65°` → `cos(12,65°) = 0,9757`
3. **Scherrer Denklemi ile Ortalama Kristalit Boyutu (`D`):**
   - `D = (K × λ) / (β × cos θ)`
   - `D = (0,90 × 0,15406) / (0,00990 × 0,9757) = 0,13865 / 0,00966 = 14,35 nm`
4. **Mühendislik ve Standart Kararı:** Elde edilen **14,4 nm** değeri ortalama *kristalit* boyutunu verir (parçacıkların aglomere olması hâlinde DLS ile ölçülen hidrodinamik çap çok daha büyük çıkabilir). AB/REACH nanoform beyanı ve **ISO/TS 80004** sınıflandırması için XRD sonucu mutlaka **TEM (ISO 21363)** istatistiksel boyut dağılımı ve **BET (ISO 9277)** yüzey alanı verisiyle çapraz doğrulanmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **Çoklu Karakterizasyon Raporu:** Aynı numune için XRD (Scherrer) + TEM (en az 100 parçacık sayımı) + DLS (PDI & zeta potansiyel) + BET kıyaslaması.
- [ ] **Nanofabrikasyon Proses Reçetesi:** Temiz oda protokolü, ince film kalınlık/pürüzlülük (AFM) ve tekrarlanabilirlik tablosu.
- [ ] **ISO/TS 12901 Nano-Güvenlik Dosyası:** Risk bandı değerlendirmesi, HEPA filtrasyon gereksinimi ve KKD (P3/N100) prosedürü.
- [ ] **REACH/KKDİK Nanoform Bilgi Özeti:** Yüzey modifikasyonu, çözünürlük ve dağılım metaverisi şablonu.

### Nanoteknoloji Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Karakterizasyon / Temiz Oda / Ar-Ge Müh. | SEM/TEM/DLS ölçümü, sentez tekrarlanabilirliği ve temiz oda İSG uyumu. |
| **Kıdemli (L5)** | Senior Nanomaterials / Process Engineer | Pilot ölçek büyütme, ALD/litografi reçete kilitleme ve REACH/ISO 10993 dosyaları. |
| **Kurmay (L6)** | Fab Operations Lead / Nano-Metrology Manager | Çok hatlı verim (yield) optimizasyonu, SEMI/ISO denetimleri ve patent stratejisi. |
| **Başmimar (L7+)** | Principal Scientist / Deep-Tech CTO | Kuantum malzemeler, yeni nesil enerji/sensör platformları ve ticarileşme. |

---

## 5. Öz-Değerlendirme Soruları

1. Bir nanopartikül süspansiyonunda TEM (ISO 21363) ile 20 nm ölçülen ortalama çapın, DLS (ISO 22412) ölçümünde 85 nm çıkmasının iki temel fiziksel nedeni nedir?
2. XRD Scherrer analizinde cihaz genişlemesinin (`B_cihaz`) çıkarılmaması kristalit boyutunu gerçek değerine göre nasıl saptırır?
3. ISO 14644-1 uyarınca temiz odada ISO Class 5'ten Class 3'e geçildiğinde havalandırma, filtrasyon (ULPA/HEPA) ve personel giysi disiplini nasıl değişir?
4. REACH kapsamında bir nanomalzeme için klasik yığın (bulk) kimyasal Güvenlik Bilgi Formu (SDS) neden yeterli kabul edilmez?
5. ISO/TS 12901 kontrol bandı (control banding) yaklaşımı, toz hâlindeki karbon nanotüp ile sıvı matris içine gömülü nanopartikül riskini nasıl ayırt eder?

---

## Kaynakça

- **ISO/TC 229.** *ISO/TS 80004* (Terminoloji), *ISO 22412* (DLS), *ISO 21363* (TEM) ve *ISO/TS 12901* (İSG).
- **ISO/TC 209.** *ISO 14644-1: Cleanrooms and associated controlled environments*.
- **ISO.** *ISO 9277 (BET)* ve *ISO 10993 (Tıbbi Cihazların Biyolojik Değerlendirmesi)*.
- **ECHA.** *Guidance on Information Requirements and Chemical Safety Assessment — Appendix for Nanoforms (REACH)*.
- **SEMI & ESDA.** *SEMI Manufacturing Standards* ve *ANSI/ESD S20.20*.
- **Cullity, B. D. & Stock, S. R.** *Elements of X-Ray Diffraction*. Pearson.
