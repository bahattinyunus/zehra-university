[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Makine Resim ve Konstrüksiyon: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Makine Resim ve Konstrüksiyon · Kademe 06 Ders ve Uygulama Modülü*

> *“Teknik resim, mühendisliğin evrensel dilidir; eksik bir datum, yanlış bir tolerans ya da belirsiz bir yüzey işareti, atölyede hurdaya çıkan bir parçadır.” — **Konstrüksiyon İlkesi***

Bu modül, **Makine Resim ve Konstrüksiyon** önlisans birikimini TS EN ISO çizim ve geometrik tolerans (GD&T) standartlarına, CAD/CAM sertifikasyonlarına, imalat ve kaynak sembolojisine ve doğrulanabilir bir tasarım portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Teknik Resim Temelleri** | **TS EN ISO 128 & ISO 5456 / ISO 5457** | ISO / TSE | Çizgi tipleri, görünüş çıkarma (1. ve 3. açı izdüşüm), kesitler, kâğıt boyutları ve antet düzeni. |
| **Geometrik Tolerans (GD&T)** | **TS EN ISO 1101 / ISO 5459 / ASME Y14.5** | ISO / ASME | Düzlemsellik, eşmerkezlilik, konum (position), silindiriklik, salgı ve datum referans çerçeveleri. |
| **Boyutsal Tolerans & Geçme** | **TS EN ISO 286-1 / 286-2 & ISO 2768-mK** | ISO / TSE | Delik/mil tolerans sınıfları (H7/g6, H7/p6), geçme türleri ve genel tolerans tabloları. |
| **Yüzey Pürüzlülüğü** | **TS EN ISO 21920 (eski ISO 1302)** | ISO / TSE | Yüzey işleme sembolleri, `Ra` / `Rz` pürüzlülük değerleri ve talaş kaldırma gereksinimi. |
| **Kaynak Gösterimleri** | **TS EN ISO 2553 & ISO 5817** | ISO / TSE | İmalat resimlerinde köşe/alın kaynak sembolleri, kaynak kalınlığı (a/z) ve kalite seviyeleri (B/C/D). |
| **CAD / Tasarım Sertifikası** | **CSWA / CSWP (SolidWorks) veya Autodesk ACP** | Dassault / Autodesk | Parametrik 3B katı modelleme, sac levha, kaynaklı konstrüksiyon, montaj ve teknik resim yetkinliği. |
| **Eklemeli İmalat & CMM** | **ISO/ASTM 52900 / ISO 10360** | ISO / ASTM | 3B yazıcı tasarım toleransları (DfAM) ve koordinat ölçüm cihazı (CMM) ile parça doğrulama. |
| **Kalite & İSG** | **ISO 9001 / EN 60204-1 / 6331 Sayılı Kanun** | ISO / ÇSGB | Revizyon kontrolü (Rev A/B), PLM/PDM dosya disiplini ve atölye/makine koruyucu güvenliği. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

CSWA/CSWP sınavları, savunma/otomotiv yan sanayi teknik testleri ve konstrüktör mülakatlarında dört temel eksen öne çıkar:

1. **İzdüşüm, Kesit ve Montaj Resmi (%25):** Tam/yarım/kademeli kesitler, civata-rulman-segman standart gösterimleri (DIN/ISO), parça listesi (BOM) ve balonlama.
2. **GD&T, Tolerans ve Geçme (%30):** Boşluklu/ara/sıkı geçme hesabı, maksimum malzeme koşulu (MMC `Ⓜ`), profil ve konum toleransı ile istatistiksel tolerans yığılması (stack-up).
3. **3B Parametrik Modelleme ve Sac/Kaynak (%25):** Tasarım ağacı sağlamlığı, kütle merkezi/ağırlık hesabı, konfigürasyonlar, K-faktörü ile sac açınımı ve interferans kontrolü.
4. **İmalata Uygun Tasarım (DFM) ve Malzeme (%20):** Takım erişim payları, köşe radyüsleri, ısıl işlem notları, standart bağlantı elemanları ve yüzey kaplama kodları.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Bir dişli kutusunda mil–yatak burcu bağlantısı için **Ø50 H7/g6** toleranslı geçme tanımlanmıştır. ISO 286-2 tablosuna göre 30–50 mm nominal çap aralığında:
- **H7 (delik):** alt sapma `EI = 0,000 mm`, üst sapma `ES = +0,025 mm`
- **g6 (mil):** üst sapma `es = −0,009 mm`, alt sapma `ei = −0,025 mm`

Delik ve milin sınır ölçülerini, tolerans aralıklarını, maksimum/minimum boşluğu ve geçme türünü hesaplayınız.

**Çözüm:**

1. **Delik sınır ölçüleri (Ø50 H7):**
   - `D_min = 50,000 + 0,000 = 50,000 mm`
   - `D_max = 50,000 + 0,025 = 50,025 mm`
   - Delik toleransı: `T_D = 0,025 mm` (25 µm)
2. **Mil sınır ölçüleri (Ø50 g6):**
   - `d_max = 50,000 − 0,009 = 49,991 mm`
   - `d_min = 50,000 − 0,025 = 49,975 mm`
   - Mil toleransı: `T_d = 0,016 mm` (16 µm)
3. **Geçme değerlendirmesi:**
   - **Maksimum boşluk (`S_max`):** `D_max − d_min = 50,025 − 49,975 = 0,050 mm` (50 µm)
   - **Minimum boşluk (`S_min`):** `D_min − d_max = 50,000 − 49,991 = 0,009 mm` (9 µm)
   - Hem en büyük hem en küçük sınırda boşluk pozitif olduğundan **Boşluklu Geçme (Clearance Fit)** söz konusudur.

**İmalat Notu:** Bu geçme kayar/döner hassas yataklamalar ve rahat montaj-demontaj gereken burçlar için uygundur; parça resminde yüzey pürüzlülüğü tipik olarak `Ra 0,8–1,6 µm` belirtilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Tam İmalat Resmi Paketi (1 montaj + ≥ 5 detay):** Antet, BOM, kesit, ISO 2768 genel tolerans ve GD&T eksiksiz.
- [ ] **Tolerans ve Geçme Analiz Tablosu:** En az 3 kritik bağlantının (H7/g6, H7/js6, H7/p6) hesabı ve fonksiyon gerekçesi.
- [ ] **Sac Levha & Kaynaklı Konstrüksiyon Çizimi:** Büküm tablosu/açınımı ve ISO 2553 kaynak sembollü şase resmi.
- [ ] **3B CAD Kütle & Çarpışma Raporu:** Malzeme ataması yapılmış montajın kütle, ağırlık merkezi ve interferans kontrolü.
- [ ] **STEP/DXF/PDF Üretim Çıktısı:** Lazer kesim ve CNC atölyesine doğrudan gönderilebilir temiz dosya paketi.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Teknik Ressam / CAD Operatörü | Detay resim çıkarma, 3B modelleme, revizyon takibi ve CSWA sertifikası. |
| **Deneyimli (2–5 yıl)** | Konstrüksiyon Teknikeri / Fikstür Tasarımcısı | Kaynaklı/sac parça tasarımı, GD&T uygulama, BOM/PLM ve CSWP hedefi. |
| **Lider (5+ yıl)** | Kıdemli Tasarımcı / Tasarım Şefi | Makine/kalıp projesi liderliği, DFM/DFA incelemesi ve müşteri teknik onayı. |
| **DGS / İleri Kariyer** | Makine Mühendisi / İmalat Mühendisi | DGS ile lisans tamamlama; FEA/CFD analiz veya CSWE uzmanlık seviyesi. |

---

## 6. Öz Değerlendirme Soruları

1. **ISO 128 standardına göre birinci açı izdüşümde (Avrupa metodu) sol yan görünüş ön görünüşün neresine çizilir?**
   a) Soluna · b) Sağına · c) Üstüne · d) Altına
2. **Ø40 H7/p6 geçmesi genel olarak hangi geçme sınıfına girer?**
   a) Boşluklu geçme · b) Ara geçme · c) Sıkı geçme · d) Serbest vida bağlantısı
3. **Teknik resimde dikdörtgen tolerans çerçevesinde silindiriklik sembolü kullanıldığında datum referans harfi yazmak gerekir mi?**
   a) Evet, en az bir datum şarttır · b) Hayır, silindiriklik bağımsız şekil toleransıdır · c) Yalnızca çap 50 mm üzerindeyse gerekir · d) Sadece montaj resminde gerekir
4. **TS EN ISO 2553’te kaynak sembolünde üçgen işaretinin referans çizgisinin üstünde/altında (kesikli çizgi) bulunması neyi belirler?**
   a) Kaynağın rengini · b) Kaynağın ok tarafında mı yoksa diğer tarafta mı uygulanacağını · c) Elektrot markasını · d) Isıl işlem sıcaklığını
5. **Tolerans bandı genişliği 0,021 mm olan bir delikte maksimum ölçü 30,021 mm ve minimum ölçü 30,000 mm ise (18–30 mm aralığında IT7 = 21 µm) bu delik ISO 286’da hangi tolerans konumuna sahiptir?**

**Yanıt Anahtarı:** 1-b · 2-c · 3-b · 4-b · 5- **H7** (alt sapma EI = 0 → H temel sapması; IT7 = 0,021 mm).

---

## Kaynakça

- TSE, *TS EN ISO 128: Teknik Resimler — Gösterilişin Genel Prensipleri*.
- TSE, *TS EN ISO 1101: Geometrik Ürün Özellikleri (GPS) — Geometrik Toleranslandırma*.
- TSE, *TS EN ISO 286-1/2: Doğrusal Boyutlar İçin ISO Tolerans Kod Sistemi*.
- TSE, *TS EN ISO 2553: Kaynak ve İlgili İşlemler — Sembolik Gösterim*.
- Dassault Systèmes, *CSWA / CSWP Certification Exam Guides*.
