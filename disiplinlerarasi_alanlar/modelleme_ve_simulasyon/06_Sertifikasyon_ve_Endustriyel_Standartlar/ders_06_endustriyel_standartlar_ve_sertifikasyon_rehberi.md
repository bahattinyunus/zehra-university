[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Modelleme ve Simülasyon: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Modelleme ve Simülasyon · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir simülasyon çıktısı ancak doğrulama (verification), geçerleme (validation) ve belirsizlik nicellemesi (UQ) standartlarıyla belgelendiğinde mühendislik kararına temel oluşturabilir.”*

Bu modül, **Modelleme ve Simülasyon (M&S)** alanında geliştirilen dağıtık simülasyon federasyonlarının, dijital ikizlerin, sayısal çözümleyicilerin (CFD/FEA/DEVS) ve savunma/havacılık/tıp simülatörlerinin küresel birlikte çalışabilirlik ve güvenilirlik (V&V&A) standartlarıyla uyumunu sistematize eder.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Dağıtık Simülasyon (HLA)** | **IEEE 1516-2010 (HLA Evolved)** | IEEE | Çoklu simülatörün (`federate`) RTI üzerinden eşzamanlı ve FOM/SOM tabanlı çalıştırılması. |
| **Etkileşimli Simülasyon (DIS)** | **IEEE 1278.1 (DIS)** | IEEE | Gerçek zamanlı, merkezi olmayan ağ tabanlı sanal muharebe/eğitim varlık PDU alışverişi. |
| **M&S Geliştirme Süreci** | **IEEE 1730 (DSEEP)** | IEEE | Dağıtık simülasyon mühendisliği ve yürütme süreci için 7 aşamalı referans metodoloji. |
| **Model Güvenilirliği (V&V&A)** | **NASA-STD-7009B / DoDI 5000.61** | NASA / DoD | Kritik mühendislik simülasyonlarında doğrulama, geçerleme, akreditasyon ve belirsizlik raporlama. |
| **Tıbbi & Biyomekanik M&S** | **ASME V&V 40 / V&V 20** | ASME | CFD/FEA (`V&V 20`) ve tıbbi cihaz hesaplamalı model güvenilirlik (`V&V 40`) çerçevesi. |
| **Model Değişimi & Co-Sim** | **FMI 3.0 / SSP (Modelica)** | Modelica Assoc. | Farklı araçlar arasında Functional Mock-up Unit (FMU) ile kapalı kutu eş-simülasyon standardı. |
| **Süreç / Sistem Mimarisi** | **SysML / ISO/IEC 15288** | OMG / ISO | Sistem yaşam döngüsü ve model tabanlı sistem mühendisliği (MBSE) izlenebilirliği. |
| **Sertifikasyon & Uzmanlık** | **CMSP (Certified M&S Professional)** | N&T / NTSA | Modelleme ve simülasyon alanında uluslararası kabul görmüş mesleki yetkinlik sertifikası. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Güvenilir bir simülasyon çalışması dört temel teknik standardı sağlamalıdır:

1. **Doğrulama (Verification — "Denklemleri doğru mu çözüyoruz?"):** Ağ bağımsızlığı (*mesh convergence*) **Roache'un Izgara Yakınsama İndeksi (GCI)** ile ölçülür (`ASME V&V 20`), kod birim testleri ve analitik çözüm karşılaştırmaları (MMS — *Method of Manufactured Solutions*) belgelenir.
2. **Geçerleme (Validation — "Doğru denklemleri mi çözüyoruz?"):** Simülasyon sonuçları bağımsız fiziksel deney verileriyle karşılaştırılır; model hatası (`E`), deney belirsizliği (`u_D`), sayısal belirsizlik (`u_num`) ve girdi belirsizliği (`u_input`) birleştirilerek geçerleme belirsizliği `u_val` hesaplanır (`|E| ≤ u_val` hedefi).
3. **Dağıtık Zaman Yönetimi (IEEE 1516 HLA):** Fizik tabanlı nedensellik ihlallerini önlemek için *Time-Regulating* ve *Time-Constrained* federate rolleri ile **Lookahead** değeri açıkça tanımlanır.
4. **Tekrarlanabilirlik ve Dijital İkiz:** Rastgele sayı üreteçleri sabit tohumlarla (seed) kaydedilir; `FMI 3.0` tabanlı dijital ikiz paketlerinde sürüm, çözücü adımı (`Δt`) ve birim tutarlılığı otomatik kontrol edilir.

---

## 3. Çözümlü Mühendislik Vakası: ASME V&V 20 Izgara Yakınsama İndeksi (GCI) Hesabı

**Senaryo:** Bir ısı eşanjörünün basınç düşüşü (`ΔP`) 2. dereceden (`p = 2.0`) bir CFD çözücüsüyle üç sistematik olarak sıklaştırılmış ağda hesaplanmıştır (iyileştirme oranı `r = 2.0`, güvenlik katsayısı `F_s = 1.25`):
- Kaba ağ (`h₃ = 4.0 mm`): $f_3 = 1280\text{ Pa}$
- Orta ağ (`h₂ = 2.0 mm`): $f_2 = 1220\text{ Pa}$
- İnce ağ (`h₁ = 1.0 mm`): $f_1 = 1204\text{ Pa}$

**ASME V&V 20** uyarınca gözlenen yakınsama derecesini (`p_gözlenen`), ince ağ **GCI₁₂** yüzdesini ve Richardson ekstrapolasyon değerini hesaplayınız.

**Çözüm:**
1. **Gözlenen yakınsama derecesi (`p`):**
   $$p = \frac{\ln\left(\frac{f_3 - f_2}{f_2 - f_1}\right)}{\ln(r)} = \frac{\ln\left(\frac{1280 - 1220}{1220 - 1204}\right)}{\ln(2)} = \frac{\ln(60 / 16)}{\ln(2)} = \frac{\ln(3{,}75)}{0{,}6931} \approx 1{,}907$$
   *Değerlendirme:* `p = 1.907`, teorik `2.0` derecesine çok yakındır; çözüm asimptotik yakınsama bölgesindedir.
2. **İnce ve orta ağ arasındaki bağıl hata (`ε₂₁`):**
   $$\varepsilon_{21} = \left|\frac{f_2 - f_1}{f_1}\right| = \left|\frac{1220 - 1204}{1204}\right| = 0{,}01329\ (\%1{,}33)$$
3. **İnce ağ için GCI₁₂ (`F_s = 1.25`):**
   $$\text{GCI}_{12} = \frac{F_s \cdot |\varepsilon_{21}|}{r^p - 1} = \frac{1{,}25 \times 0{,}01329}{2^{1{,}907} - 1} = \frac{0{,}01661}{3{,}750 - 1} = 0{,}00604 = \%0{,}60$$
4. **Richardson ekstrapolasyonu (sıfır ağ aralığı tahmini):**
   $$f_{\text{ext}} = \frac{r^p f_1 - f_2}{r^p - 1} = \frac{3{,}75(1204) - 1220}{2{,}75} = 1198{,}2\text{ Pa}$$
   *Sonuç:* Sayısal ayrıklaştırma belirsizliği **%0,60** (`±7,2 Pa`) düzeyindedir; ince ağ tasarımı doğrulama açısından yeterlidir.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları (CMSP Yetkinlik Profili):**
1. **Modelleme Kuramı ve Sayısal Yöntemler (%25):** Sürekli/ayrık olay (DEVS), Monte Carlo, CFD/FEA ve sayısal kararlılık.
2. **Dağıtık Simülasyon ve Eş-Simülasyon (%25):** IEEE 1516 HLA, DIS, FMI 3.0 ve DSEEP yaşam döngüsü.
3. **V&V&A ve Belirsizlik Nicellemesi (%30):** ASME V&V 20/40, NASA-STD-7009B, GCI ve duyarlılık analizi (Sobol).
4. **Veri, Görselleştirme ve Proje Yönetimi (%20):** MBSE/SysML, senaryo yönetimi, dijital ikiz ve tekrarlanabilirlik.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **V&V Raporu (GCI + Deney Karşılaştırması):** Üç ağlı yakınsama grafiği ve hata çubuklu doğrulama eğrisi.
- [ ] **HLA / FMI Eş-Simülasyon Demosu:** FOM/SOM veya FMU paketini çalıştıran tekrarlanabilir senaryo betiği.
- [ ] **NASA-STD-7009 Güvenilirlik Değerlendirme Matrisi (CAS):** 8 faktörlü (girdi, veri, V&V, UQ vb.) skor tablosu.
- [ ] **Monte Carlo & Duyarlılık Analizi:** Sabit tohumlu python/MATLAB betiği ve girdi belirsizlik dağılımları.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Simülasyon / CAE / Analiz Mühendisi | Model kurma, mesh yakınsama testi ve temel V&V raporlaması. |
| **Kıdemli (L5)** | Senior M&S / Digital Twin Engineer | FMI/HLA entegrasyonu, belirsizlik nicellemesi ve deneysel geçerleme. |
| **Kurmay (L6)** | Lead Simulation Architect / V&V Authority | NASA-STD-7009 veya ASME V&V 40 akreditasyon süreçleri ve federasyon mimarisi. |
| **Başmimar (L7+)** | Principal M&S Fellow / Chief Scientist | Kurumsal dijital ikiz stratejisi ve sertifikasyon yerine geçen simülasyon (*CbA*). |

---

## 6. Öz Değerlendirme Soruları

1. **Doğrulama (Verification)** ile **Geçerleme (Validation)** arasındaki temel farkı ve birinin diğerini neden ikame edemeyeceğini açıklayınız.
2. **IEEE 1516 HLA** ile **IEEE 1278 DIS** protokollerini merkeziyetçilik, zaman yönetimi ve geniş ölçekli ağ kullanımı açısından karşılaştırınız.
3. GCI hesabında `p_gözlenen` değerinin negatif çıkması veya teorik dereceden büyük sapması hangi sayısal soruna işaret eder?
4. **FMI 3.0** standardında *Model Exchange* ve *Co-Simulation* kipleri arasındaki çözücü sorumluluğu farkı nedir?
5. **NASA-STD-7009B** güvenilirlik matrisi (CAS), karar vericilere bir simülasyon sonucunu neden yalnızca "tek bir sayı" yerine güven seviyesiyle sunar?

---

## Kaynakça

1. IEEE (2010 / 2012). *IEEE Std 1516-2010 (HLA)*, *IEEE Std 1278.1 (DIS)* & *IEEE Std 1730 (DSEEP)*.
2. ASME (2009 / 2018). *ASME V&V 20 (CFD/Heat Transfer)* & *ASME V&V 40 (Medical Devices Credibility)*.
3. NASA (2024). *NASA-STD-7009B: Standard for Models and Simulations*.
4. Modelica Association (2022). *Functional Mock-up Interface (FMI) Specification 3.0*.
5. U.S. DoD (2009). *DoDI 5000.61: DoD Modeling and Simulation (M&S) Verification, Validation, and Accreditation (VV&A)*.
6. Oberkampf, W. L., & Roy, C. J. (2010). *Verification and Validation in Scientific Computing*. Cambridge University Press.
