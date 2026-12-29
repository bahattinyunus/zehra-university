[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Gemi Makineleri İşletme Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Gemi Makineleri İşletme Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Makine dairesinde güvenilirlik şansa bırakılmaz; her bar yağ basıncı, her egzoz sıcaklığı ve her sintine ppm değeri STCW vardiyası, MARPOL uyumu ve planlı bakım disipliniyle denetlenir.”*

Bu modül, **Gemi Makineleri İşletme Mühendisliği** (dizel/dual-fuel ana makineler, yardımcı sistemler, deniz elektriği/otomasyonu, yakıt-yağ analizi ve bakım yönetimi) birikimini STCW III/1–III/2 zabitan yeterliliklerine, MARPOL Ek I/VI emisyon sınırlarına ve klas periyodik sörvey standartlarına dönüştürür.

---

## 1. Küresel Gemi Makineleri ve İşletme Standartları Matrisi

| Kategori | Standart / Sözleşme / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Makine Zabiti Yeterliliği** | **STCW III/1 (3./4. Müh.) · III/2 (Başmüh./2. Müh.)** | IMO / UAB | Uzakyol makine vardiya, yüksek voltaj (HV) ve IGF/LNG özel eğitim onayları. |
| **Sintine ve Petrol Kirliliği** | **MARPOL Ek I (OWS ≤ 15 ppm)** | IMO | Sintine separatörü, 15 ppm alarm/durdurma valfi ve Yağ Kayıt Defteri (ORB). |
| **Egzoz Emisyon & Yakıt** | **MARPOL Ek VI ($\text{NO}_x$ Tier I–III / $\text{SO}_x$ / BDN)** | IMO | Yakıt kükürt limiti (%0,50 / %0,10 ECA), $\text{NO}_x$ Teknik Kodu ve EGCS scrubber. |
| **Deniz Yakıt Kalitesi** | **ISO 8217:2024** | ISO | VLSFO, HSFO, MGO ve biyoyakıt viskozite, yoğunluk, katı partikül ve alüminyum/silikon (cat fines) sınırı. |
| **Alternatif Yakıt Güvenliği** | **IGF Code (LNG / Metanol / Hidrojen)** | IMO | Çift cidarlı yakıt boruları, gaz algılama, ESD ve havalandırma güvenliği. |
| **Otomasyon ve Yangın Güvenliği** | **SOLAS II-1/II-2 · IACS UR E/M (UMS)** | IMO / IACS | İnsansız makine dairesi (UMS), sabit yangın söndürme ($\text{CO}_2$/su sisi) ve acil jeneratör. |
| **Balast ve Biyokirlilik** | **BWM Sözleşmesi (D-2 Standardı)** | IMO | UV/elektroklorlama arıtım sistemi, D-2 canlı organizma limitleri ve log doğrulaması. |
| **Bakım ve Yağ Analizi** | **ISM Code (Madde 10) · ISO 10816 / 20816** | IMO / ISO | Planlı bakım sistemi (PMS), kritik yedek parça ve titreşim/yağ izleme. |

---

## 2. Sertifikasyon, Vardiya Yönetimi ve Sörvey Hazırlık Alanları

1. **STCW III/1–III/2 ve Yüksek Gerilim (HV) Yetkinliği (%25):** 3.3/6.6/11 kV gemi şalt sistemlerinde LOTO (kilitleme/etiketleme), ark parlaması güvenliği, senkronizasyon ve izolasyon direnci (Megger ≥ 1 MΩ) kontrolü.
2. **MARPOL Ek I & Ek VI Sıfır Hata Uyumu (%30):** Yağ Kayıt Defteri (ORB Part I) tutarlılığı, 15 ppm sintine sensörü kalibrasyonu, yakıt geçiş (*fuel changeover*) logu ve kedi kumu (*cat fines* Al+Si ≤ 60 mg/kg) filtrasyon kontrolü.
3. **Kestirimci ve Planlı Bakım (PMS / CBM) (%25):** Silindir liner aşınması, enjektör/valf zamanlaması, soğutma suyu kimyası (pH, klorür, nitrit), türboşarj yıkama ve şaft/rulman titreşim trend analizi.
4. **Klas Sörveyleri ve Acil Durum Tatbikatı (%20):** CMS (Continuous Machinery Survey), acil dümen/jeneratör devreye alma (45 s kuralı), yangın pompası basınç testi ve `quick-closing valve` doğrulaması.

---

## 3. Çözümlü Mühendislik Vakası: Ana Makine Özgül Yakıt Tüketimi (SFOC), Yakıt Değişimi ve Enerji Verimi

**Senaryo:** Bir konteyner gemisinin 2 zamanlı ana makinesi normal sürekli sefer gücünde (NCR = %80 MCR) $P = 16\,000\ \text{kW}$ mekanik güç üretmektedir. Deniz tecrübesi ve makine üretici eğrisine göre özgül yakıt tüketimi $\text{SFOC} = 172\ \text{g/kWh}$ olup yakıtın alt ısıl değeri $\text{LHV} = 40{,}6\ \text{MJ/kg}$'dır. Gemi ECA (Emisyon Kontrol Alanı) sınırına yaklaşmaktadır; yüksek kükürtlü/standart VLSFO'dan (`%0,48 S`) ULSFO/MGO (`%0,08 S`) yakıtına geçiş yapılacaktır.

**Çözüm:**

1. **Saatlik ve Günlük Yakıt Tüketimi:**
   $$\dot{m}_f = P \cdot \text{SFOC} = 16\,000\ \text{kW} \times 0{,}172\ \text{kg/kWh} = \mathbf{2\,752\ \text{kg/saat}}\ (2{,}752\ \text{ton/saat})$$
   $$M_{f,\text{gün}} = 2{,}752 \times 24 = \mathbf{66{,}05\ \text{ton/gün}}$$

2. **Ana Makine Termik Verimi ($\eta_{\text{th}}$):**
   - Harcanan yakıt gücü (kW cinsinden):
     $$P_{\text{yakıt}} = \frac{2\,752\ \text{kg/saat}}{3\,600\ \text{s/saat}} \times 40\,600\ \text{kJ/kg} \approx \mathbf{31\,036\ \text{kW}}$$
   $$\eta_{\text{th}} = \frac{P}{P_{\text{yakıt}}} = \frac{16\,000}{31\,036} \approx \mathbf{0{,}5155\ (\%51{,}6)}$$
   - *(Modern büyük 2 zamanlı dizel makinelerin %50–53 bandındaki yüksek termik verimi doğrulanmıştır.)*

3. **MARPOL Ek VI Kükürt ve Termal Şok Kontrolü:**
   - ECA girişinden en az önce tüm yakıt hattı ve servis tankındaki kükürt oranının `%0,10 m/m` altına inmesi için yıkama hacmi (tipik 4–12 saat önceden) planlanmalıdır.
   - Yüksek viskoziteli sıcak VLSFO'dan (ör. 120–140 °C) düşük viskoziteli soğuk MGO'ya (≤ 40 °C) geçişte yakıt pompası sıkışmasını (*plunger seizure*) önlemek için sıcaklık değişim hızı **en fazla 2 °C/dakika** ile sınırlandırılır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **PMS & CMS Bakım Dosyası:** Ana makine/jeneratör çalışma saati takibi, yedek parça kritiklik sınıfı ve bakım kartı.
- [ ] **MARPOL Ek I/VI Uyum Kılavuzu:** Örnek ORB Part I girişleri, ECA geçiş kontrol listesi ve BDN (Bunker Delivery Note) denetim föyü.
- [ ] **Yağ & Soğutma Suyu Trend Raporu:** Demir/bakır/krom/sodyum aşınma metalleri, TBN ve su/yakıt seyrelme yorumu.
- [ ] **UMS & HV Emniyet Prosedürü:** LOTO uygulama şeması, acil jeneratör 45 saniye testi ve sintine alarm doğrulaması.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | 4. / 3. Mühendis (STCW III/1) | Yardımcı makineler, sintine/arıtma, yağ analizi ve vardiya izleme. |
| **Kıdemli (L5)** | 2. Mühendis (Second Engineer) | Ana makine bakımı, iş planlama, yedek parça ve makine ekibi yönetimi. |
| **Lider (L6)** | Başmühendis (Chief Engineer – III/2) | Makine dairesi mutlak sorumluluğu, enerji verimliliği, yakıt/klas denetimi. |
| **Üst Düzey (L7+)** | Teknik Enspektör (Superintendent) / Filo Md. | Havuzlama (dry-dock), retrofit (scrubber/dual-fuel) ve teknik bütçe. |

---

## 5. Öz-Değerlendirme Soruları

1. MARPOL Ek VI kapsamında $\text{NO}_x$ Tier III limitleri hangi deniz alanlarında ve hangi inşa tarihinden sonraki yeni gemi motorları için zorunludur? Uyum sağlayan iki teknolojiyi yazınız.
2. Yukarıdaki mühendislik vakasında yakıtın viskozite düşüşü nedeniyle yakıt ısıtıcısını kontrol etmeden soğuk MGO'ya hızla geçilmesi yüksek basınçlı yakıt pompasında hangi mekanik arızayı doğurur?
3. ISO 8217 yakıt analiz raporunda özellikle `Al + Si` (*cat fines*) değerinin yüksek çıkması durumunda hangi arıtma sistemi (seperatör sıcaklık/debi ayarı) devreye alınmalıdır?
4. Paris MoU denetimlerinde 15 ppm sintine separatörü çıkışında "bypass hortumu" (*magic pipe*) tespiti gemi ve şirket için hangi ağır yasal ve cezai sonuçlara yol açar?
5. IGF Code'a göre LNG veya metanol kullanan çift yakıtlı bir geminin makine dairesinde çift cidarlı borulama ve gaz dedektör ağı neden zorunludur?

---

## Kaynakça

1. IMO. (2024). *STCW Convention and Code (Chapter III)* & *MARPOL Annex I & VI*.
2. ISO. (2024). *ISO 8217:2024 – Petroleum products – Fuels (class F) – Specifications of marine fuels*.
3. IMO. (2015). *International Code of Safety for Ships using Gases or other Low-flashpoint Fuels (IGF Code)*.
4. IMO. (2008). *NOx Technical Code 2008*.
5. IACS. *Unified Requirements M (Machinery Installations) & E (Electrical Installations)*.
6. Woodyard, D. (2009). *Pounder's Marine Diesel Engines and Gas Turbines* (9th ed.). Butterworth-Heinemann.
