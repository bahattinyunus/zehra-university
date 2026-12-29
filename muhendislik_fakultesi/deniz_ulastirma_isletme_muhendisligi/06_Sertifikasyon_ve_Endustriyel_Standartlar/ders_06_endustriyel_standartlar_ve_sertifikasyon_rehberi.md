[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Deniz Ulaştırma İşletme Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Deniz Ulaştırma İşletme Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Açık denizde bir geminin güvenliği ve liman verimliliği; uluslararası sözleşmelere, köprüüstü disiplinine ve ölçülebilir emisyon/stabilite hesaplarına tavizsiz uyumla sağlanır.”*

Bu modül, **Deniz Ulaştırma İşletme Mühendisliği** (seyir, gemi stabilitesi, yük elleçleme, filo işletmeciliği ve deniz hukuku) akademik birikimini IMO uluslararası sözleşmelerine, STCW zabitan yeterlilik belgelerine ve liman devleti denetimi (PSC) standartlarına dönüştürür.

---

## 1. Küresel Denizcilik Sözleşmeleri ve Sertifikasyon Matrisi

| Kategori | Sözleşme / Kod / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Can Güvenliği** | **SOLAS 1974 (ve Ekleri)** | IMO | Yapı, yangın güvenliği, can kurtarma teçhizatı, seyir ve yük emniyeti. |
| **Deniz Kirliliğini Önleme** | **MARPOL 73/78 (Ek I–VI)** | IMO | Petrol, zararlı kimyasal, pis su, çöp ve hava emisyonu ($\text{SO}_x$, $\text{NO}_x$, CII/EEXI). |
| **Zabitan Yeterlilik & Eğitim** | **STCW 78/95/2010 (Manila)** | IMO / UAB | Uzakyol vardiya zabiti/kaptanlık sertifikaları (GMDSS, ECDIS, ARPA, BRM). |
| **Emniyetli İşletim Yönetimi** | **ISM Code** | IMO | Gemide ve karada Emniyet Yönetim Sistemi (SMS), DOC ve SMC belgeleri. |
| **Deniz Güvenliği** | **ISPS Code** | IMO | Gemi ve liman tesislerinde güvenlik seviyeleri (MARSEC 1–3) ve ISSC sertifikası. |
| **Çalışma ve Yaşam Koşulları** | **MLC 2006 (Denizcilik Çalışma)** | ILO | Dinlenme saatleri, sağlık, sözleşme ve gemi insanı hakları standardı. |
| **Tehlikeli ve Dökme Yükler** | **IMDG Code · IMSBC · IBC / IGC** | IMO | Konteyner tehlikeli yükleri, katı dökme yükler ve kimyasal/LNG taşıma kuralları. |
| **Çatışmayı Önleme & Denetim** | **COLREG 1972 & PSC (Paris/Tokyo MoU)** | IMO / MoU | Denizde çatışmayı önleme tüzüğü ve liman devleti uygunluk denetimleri. |

---

## 2. Sertifikasyon, Vardiya ve Liman Devleti Denetimi Odak Alanları

1. **STCW Kariyer ve Zorunlu Ek Belgeler (%25):** GMDSS (GOC), ECDIS jenerik ve tip-özel onay, İleri Yangınla Mücadele, Can Kurtarma Araçları, Tıbbi Bakım, Tanker (Yağ/Kimyasal/Gaz) Temel/İleri belgeleri ve 5 yılda bir yenileme eğitimleri.
2. **Seyir, COLREG ve Köprüüstü Kaynak Yönetimi (%25):** Geçiş planlaması (*Berth-to-Berth Passage Plan*), UKC (omurga altı su derinliği) hesabı, CATZOC harita güvenilirliği ve BRM iletişim protokolleri.
3. **Yük Elleçleme ve Stabilite Uyumluluğu (%25):** Enine metasantr yüksekliği ($GM_0$), serbest yüzey etkisi (FSE), kesme kuvveti ve eğilme momenti (SF/BM) limitleri, IMDG ayrım (*segregation*) tablosu.
4. **Karbonsuzlaşma ve PSC Hazırlığı (%25):** MARPOL Ek VI kapsamında 2020 kükürt sınırı (`%0,50 m/m`, ECA bölgelerinde `%0,10`), SEEMP III, EEXI/CII (A–E derecelendirmesi), Balast Suyu Yönetimi (BWM) ve EU ETS/FuelEU Maritime uyumu.

---

## 3. Çözümlü Mühendislik Vakası: MARPOL Ek VI CII (Karbon Yoğunluğu İndeksi) Hesabı

**Senaryo:** Bir dökme yük gemisinin (`DWT = 60.000 ton`) yıllık seferinde kat ettiği toplam mesafe $D = 55\,000\ \text{deniz mili (NM)}$'dir. Gemi yıl boyunca $2\,800\ \text{ton}$ VLSFO (`CF = 3,151 ton CO₂ / ton yakıt`) ve limanlarda $300\ \text{ton}$ MGO (`CF = 3,206 ton CO₂ / ton yakıt`) tüketmiştir. 2025 yılı için IMO tarafından bu gemi sınıfına atanan **gerekli (referans) AER/CII** değeri $3{,}90\ \text{g CO}_2/(\text{ton}\cdot\text{NM})$ olup `D` sınıfı alt sınırı yaklaşık `4,30`, `C` bandı ise `3,55–4,30` aralığındadır.

**Çözüm:**

1. **Yıllık Toplam $\text{CO}_2$ Emisyonu ($M_{\text{CO}_2}$):**
   $$M_{\text{CO}_2} = (2\,800 \times 3{,}151) + (300 \times 3{,}206)$$
   $$M_{\text{CO}_2} = 8\,822{,}8 + 961{,}8 = \mathbf{9\,784{,}6\ \text{ton CO}_2}$$
   (Gram cinsinden: $9{,}7846 \times 10^9\ \text{g CO}_2$.)

2. **Kapasite-Mesafe Çarpımı ($W$):**
   $$W = \text{DWT} \times D = 60\,000\ \text{ton} \times 55\,000\ \text{NM} = \mathbf{3{,}30 \times 10^9\ \text{ton}\cdot\text{NM}}$$

3. **Gerçekleşen CII (AER) Değeri ve Derece:**
   $$\text{CII}_{\text{attained}} = \frac{M_{\text{CO}_2}}{W} = \frac{9{,}7846 \times 10^9}{3{,}30 \times 10^9} \approx \mathbf{2{,}97\ \text{g CO}_2/(\text{ton}\cdot\text{NM})}$$

4. **MARPOL Uyum Değerlendirmesi:**
   - Gemi `2,97` değeriyle referans `3,90`'ın **%23,8 altındadır** ve üst bant olan **A veya B sınıfı** (örnek eşiklere göre **A sınıfı**) derecesine girer; herhangi bir zorunlu düzeltici eylem planı (SEEMP III revizyonu) gerekmez.
   - *(Karşılaştırma: Geminin tek bir yılda E veya üç yıl üst üste D alması halinde, işletmeci ID/bayrak devleti onaylı düzeltici eylem planı sunmak zorundadır.)*

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **Berth-to-Berth Geçiş Planı:** UKC hesabı, dönüş yarıçapı, raporlama noktaları ve acil demirleme yerleri.
- [ ] **Yükleme & Stabilite Dosyası:** Draft sörveyi, serbest yüzey düzeltmeli $GM$, GZ eğrisi ve SF/BM kontrolü.
- [ ] **IMDG Ayrım & Acil Müdahale Planı:** Sınıf 1–9 konteyner istif planı ve EmS kod referansları.
- [ ] **SEEMP III / CII & PSC Öz-Denetim Çizelgesi:** Paris MoU tutulabilir (*detainable*) maddeler kontrol listesi.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | 3. / 2. Zabit · Operasyon Uzmanı | Seyir vardiyası, emniyet teçhizatı bakımı, kargo/ECDIS takibi. |
| **Kıdemli (L5)** | 1. Zabit (Chief Officer) · DPA Yrd. | Stabilite, yükleme/boşaltma güvenliği, ISPS ve ISM uygulamaları. |
| **Lider (L6)** | Uzakyol Kaptanı · Filo Operasyon Md. | Geminin mutlak emniyeti, ticari kiralama (chartering) ve PSC yönetimi. |
| **Üst Düzey (L7+)** | DPA / Teknik Direktör / Armatör Danışmanı | Filo dekarbonizasyon stratejisi, sigorta (P&I/H&M) ve denizcilik regülasyonu. |

---

## 5. Öz-Değerlendirme Soruları

1. Paris MoU kapsamında bir geminin Liman Devleti Denetiminde (PSC) alıkonulmasına (*detention*) en sık yol açan ISM, yangın güvenliği ve MARPOL uygunsuzlukları nelerdir?
2. MARPOL Ek VI'da tanımlanan ECA (Emisyon Kontrol Alanları) içinde maksimum yakıt kükürt sınırı nedir ve buna uyum sağlayan üç farklı mühendislik/operasyon çözümü hangileridir?
3. Yukarıdaki CII vakasında gemi boş seyir (ballast) süresini artırıp toplam yakıtını %35 artırırken mesafeyi sabit tutsaydı yeni CII değeri kaç olurdu ve sınıfı hangi yöne düşerdi?
4. ISM Code kapsamında şirketin atadığı DPA (*Designated Person Ashore*) rolünün gemi ile üst yönetim arasındaki yasal ve operasyonel işlevi nedir?
5. Bir dökme yük gemisinin yükleme sırasında omurga altı su derinliği (UKC) hesabında *squat* (gömülme) etkisinin ihmal edilmesi hangi tehlikeyi doğurur?

---

## Kaynakça

1. IMO. (2024). *SOLAS Consolidated Edition*, *MARPOL Consolidated Edition*, & *STCW Convention and Code*.
2. IMO. (2022). *Guidelines on the Operational Carbon Intensity Rating of Ships (CII Guidelines – Resolution MEPC.354(78))*.
3. IMO. (2018). *International Safety Management (ISM) Code* & *ISPS Code*.
4. ILO. (2006). *Maritime Labour Convention (MLC 2006)*.
5. IMO. (2022). *International Maritime Dangerous Goods (IMDG) Code*.
6. Paris MoU. (2024). *Annual Report on Port State Control*.
