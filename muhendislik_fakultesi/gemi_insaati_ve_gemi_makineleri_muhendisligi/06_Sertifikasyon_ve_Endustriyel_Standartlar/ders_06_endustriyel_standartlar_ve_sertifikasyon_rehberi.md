[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Gemi İnşaatı ve Gemi Makineleri Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Gemi İnşaatı ve Gemi Makineleri Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir gemi inşa projesinde her kaynak dikişi, her saç kalınlığı ve her stabilite koşulu; klas kuruluşu onayı, uluslararası mukavemet kuralları ve IMO enerji verimliliği denklemleriyle denize elverişli hale gelir.”*

Bu modül, **Gemi İnşaatı ve Gemi Makineleri Mühendisliği** (hidrostatik/stabilite, gemi mukavemeti, hidrodinamik/pervane tasarımı, tersane kaynak kalitesi ve gemi makine daireleri) birikimini IACS klas kurallarına (Türk Loydu, DNV, ABS, BV, Lloyd's Register), IMO EEDI/SOLAS sözleşmelerine ve kaynak/NDT sertifikasyonlarına dönüştürür.

---

## 1. Küresel Gemi İnşaatı ve Klas Standartları Matrisi

| Kategori | Standart / Klas Kuralı / Sözleşme | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Klaslama Kuralları (IACS)** | **Türk Loydu · DNV · ABS · BV · LR** | IACS Üyeleri | Tekne yapısı, makine dairesi, elektrik, seyir ve denizde güvenlik onayı. |
| **Ortak Yapısal Kurallar** | **IACS CSR (BC & OT)** | IACS | Dökme yük ve petrol tankerlerinde zorunlu tekne mukavemeti ve yorulma hesabı. |
| **Can Güvenliği ve Yük Hattı** | **SOLAS 1974 (II-1/II-2) & ICLL 1966** | IMO | Hasar stabilitesi, bölmeleme (s-faktörü), fribord ve yangın bölmeleri. |
| **Hasarsız Stabilite** | **IMO 2008 IS Code** | IMO | GZ eğrisi alanları ($A_{30}, A_{40}$), başlangıç $GM_0$ ve hava kriteri. |
| **Tasarım Enerji Verimliliği** | **MARPOL Ek VI – EEDI / EEXI** | IMO | Yeni inşa ve mevcut gemilerde zorunlu tasarım $\text{CO}_2$ verimlilik sınırı. |
| **Kaynak ve Malzeme Kalitesi** | **EN ISO 3834 · ISO 9606 · IACS UR W** | ISO / IACS | Tersane kaynak prosedürü (WPS/WPQR), kaynakçı belgesi ve gemi çeliği (AH36/DH36). |
| **Tahribatsız Muayene (NDT)** | **ISO 9712 (UT/RT/MT/PT) & IACS Rec.47** | ISO / IACS | Gövde sac kaynaklarında radyografik/ultrasonik muayene ve kusur kabul limiti. |
| **Korozyon ve Çevre** | **IMO PSPC (Balast Tankı) & BWM / HKC** | IMO | Kaplama ömrü (15 yıl), balast suyu arıtma ve Hong Kong Gemi Geri Dönüşümü. |

---

## 2. Sertifikasyon, Klas Onayı ve Tersane Denetimi Odak Alanları

1. **Plan Onayı ve Yapısal Mukavemet (%30):** Orta kesit modülü ($Z$), boyuna eğilme momenti ($M_s + M_w$), yerel burkulma, sonlu elemanlar analizi (FEA – ince/kaba ağ) ve yorulma ömrü (20–25 yıl).
2. **Stabilite, Fribord ve Hasar Analizi (%25):** 2008 IS Code kriterleri, tahıl stabilitesi, olasılıksal hasar stabilitesi ($A \ge R$ indeksi) ve eğimlendirme deneyi (*inclining experiment*).
3. **Tersane Üretim Kalitesi ve NDT (%25):** Blok montaj toleransları, WPS/WPQR onayları, kaynak dikişi UT/RT haritalaması, basınç/sızdırmazlık testi ve PSPC nem/yüzey hazırlığı (Sa 2.5).
4. **Deniz Tecrübesi (Sea Trial) ve Teslim (%20):** ITTC hız-güç düzeltmeleri, dönüş dairesi/zig-zag manevra testleri (IMO MSC.137(76)), gürültü/titreşim (ISO 20283) ve EEDI sertifikasyonu.

---

## 3. Çözümlü Mühendislik Vakası: IMO 2008 IS Code Enine Stabilite ve Orta Kesit Gerilme Kontrolü

**Senaryo:** Yeni inşa bir genel kargo gemisinin boyuna mukavemet ve stabilite doğrulamasında şu veriler elde edilmiştir:
- **Stabilite (tam yüklü kalkış durumu):** Deplasman $\Delta = 12\,500\ \text{ton}$, omurga üzerinden metasantr yüksekliği $KM = 8{,}40\ \text{m}$, düzeltilmemiş ağırlık merkezi $KG = 7{,}15\ \text{m}$, yakıt/balast tanklarından gelen serbest yüzey momenti toplamı $\sum \text{FSM} = 3\,125\ \text{t}\cdot\text{m}$.
- **Mukavemet (orta kesit):** Toplam tasarım eğilme momenti (sakin su + dalga) $M_t = M_s + M_w = 280\ \text{MN}\cdot\text{m}$, mevcut güverte kesit modülü $Z = 1{,}85\ \text{m}^3$. Kullanılan yüksek dayanımlı gemi çeliği AH36'dır ($\sigma_y = 355\ \text{MPa}$, klas izin verilen toplam eğilme gerilmesi $\sigma_{\text{izin}} = 175 / k = 175 / 0{,}72 \approx \mathbf{243\ \text{MPa}}$; fakat sade kontrol için ayrıca $\sigma_{\text{izin}} = 175\ \text{MPa}$ normal çelik A-grade kıyaslaması yapılır).

**Çözüm:**

1. **Serbest Yüzey Düzeltmeli Metasantr Yüksekliği ($GM_{\text{eff}}$):**
   $$\Delta GM_{\text{FSE}} = \frac{\sum \text{FSM}}{\Delta} = \frac{3\,125\ \text{t}\cdot\text{m}}{12\,500\ \text{t}} = \mathbf{0{,}25\ \text{m}}$$
   $$GM_{\text{eff}} = KM - KG - \Delta GM_{\text{FSE}} = 8{,}40 - 7{,}15 - 0{,}25 = \mathbf{1{,}00\ \text{m}}$$
   - IMO 2008 IS Code minimum başlangıç şartı olan $GM_{\text{eff}} \ge 0{,}15\ \text{m}$ fazlasıyla sağlanmıştır.

2. **Güverte Boyuna Eğilme Gerilmesi ($\sigma$):**
   $$\sigma = \frac{M_t}{Z} = \frac{280\ \text{MN}\cdot\text{m}}{1{,}85\ \text{m}^3} \approx \mathbf{151{,}4\ \text{MPa}}$$
   - Hem AH36 ($\sigma_{\text{izin}} \approx 243\ \text{MPa}$, güvenlik kullanım oranı **%62**) hem de standart A-grade çelik ($\sigma_{\text{izin}} = 175\ \text{MPa}$) için sınır içindedir (**UYGUN**).

3. **Güvenli Çift Yönlü Değerlendirme:**
   - Gemi hafif yükte (ballast) yüksek $GM$ nedeniyle çok sert yalpalama yapabilir ($T_\phi$ kısalır); bu durum yük emniyeti ve mürettebat konforu için SOLAS Cargo Securing Manual (CSM) bağlama kuvvetlerini artırır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **Klas Plan Onayı Dosyası (Örnek Orta Kesit):** Kesit modülü hesabı, IACS CSR kontrolü ve malzeme kalitesi (AH36/Grade A).
- [ ] **2008 IS Code Stabilite Kitapçığı Özeti:** Eğimlendirme deneyi, FSE tablosu ve GZ sağaltıcı kol eğrileri.
- [ ] **Tersane Kaynak & NDT Kalite Planı (ITP):** ISO 3834, WPS/WPQR listesi ve blok bazlı UT/RT kabul kriterleri.
- [ ] **EEDI & Sea Trial Ön Raporu:** Direnç/güç tahmini, hız düzeltmesi ve manevra ölçüm şablonu.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Gemi İnşa / Dizayn / Kalite Müh. | 3B/CAD modelleme, hidrostatik, sac/profil nest ve saha kaynak kontrolü. |
| **Kıdemli (L5)** | Senior Naval Architect / Klas Sörveyör | FEA mukavemet, hasar stabilitesi, EEDI ve plan onay sorumluluğu. |
| **Kurmay (L6)** | Dizayn Müdürü / Tersane Üretim Lideri | Proje bütçe-takvim, kontrat şartnamesi ve sea trial yönetimi. |
| **Başmimar (L7+)** | Chief Naval Architect / Teknik Direktör | Yeni nesil metanol/amonyak/elektrikli gemi platformu ve klas liderliği. |

---

## 5. Öz-Değerlendirme Soruları

1. IMO 2008 IS Code kapsamında genel kargo gemileri için zorunlu olan minimum GZ eğrisi alanları (0°–30°, 0°–40°, 30°–40°) ve maksimum GZ açısı şartları nelerdir?
2. Yukarıdaki mukavemet vakasında normal Grade A çelik yerine yüksek dayanımlı AH36 ($k = 0{,}72$) kullanılması güverte sac ağırlığını azaltırken **yorulma ömrü** ve **burkulma** açısından hangi yeni riski doğurur?
3. Bir gemi tesliminde gerçekleştirilen eğimlendirme deneyinin (*inclining experiment*) temel amacı nedir ve hangi çevresel koşullarda (rüzgar, akıntı, serbest sıvı) yapılmalıdır?
4. IACS üyesi klas kuruluşlarında (ör. Türk Loydu, DNV) "sınıf askıya alma" (*suspension of class*) hangi teknik nedenlerle ortaya çıkar ve sigorta kapsamını nasıl etkiler?
5. IMO PSPC standardının balast tanklarında zorunlu kıldığı yüzey temizliği (Sa 2.5), tuz kontrolü ve kuru film kalınlığı (NDFT 320 $\mu\text{m}$) hedefleri hangi yapısal arızayı önler?

---

## Kaynakça

1. IACS. (2024). *Common Structural Rules for Bulk Carriers and Oil Tankers (CSR BC & OT)* & *Rec. 47 (Shipbuilding and Repair Quality Standard)*.
2. IMO. (2008). *International Code on Intact Stability (2008 IS Code)* & *SOLAS Chapter II-1/II-2*.
3. Türk Loydu. (2024). *Çelik Tekneli Gemilerin Klaslanması Kuralları*.
4. DNV. (2024). *Rules for Classification: Ships (DNV-RU-SHIP)*.
5. IMO. (2022). *Guidelines on the Method of Calculation of the Attained EEDI (Resolution MEPC.364(79))*.
6. ISO. (2021). *ISO 3834-2: Quality requirements for fusion welding* & *ISO 9712 (NDT Qualification)*.
