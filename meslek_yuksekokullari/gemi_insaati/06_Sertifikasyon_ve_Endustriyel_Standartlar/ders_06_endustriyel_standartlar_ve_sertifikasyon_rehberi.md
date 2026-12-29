[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Gemi İnşaatı: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Gemi İnşaatı · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Gemi İnşaatı** önlisans programındaki tekne/blok imalatı, CAD/nesting çizim, kaynak ve boru donatım, korozyon/boya koruma, stabilite ve tersane kalite kontrol birikimini; uluslararası IACS klas kurallarına, ISO kaynak/NDT sertifikasyonlarına ve doğrulanabilir bir tersane portfolyosuna dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Klas Kuralı / Sözleşme | Yetkili Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Klas Kuruluşu Kuralları** | **IACS Ortak Yapısal Kuralları (CSR) & Klas Sertifikası** | Türk Loydu, DNV, BV, LR, ABS, RINA | Tekne mukavemeti, malzeme testleri, kaynak denetimi, makine/donatım sörveyleri ve geminin denize elverişlilik onayı. |
| **Kaynakçı ve Prosedür Onayı** | **TS EN ISO 9606-1 (Kaynakçı) & ISO 15614-1 (WPS/PQR)** | TSE / ISO / Klas | Çelik/alüminyum tekne blok kaynağında pozisyon bazlı onaylı kaynakçı yeterliliği ve kaynak prosedür şartnamesi doğrulaması. |
| **Kaynaklı İmalat Kalitesi** | **TS EN ISO 3834-2** | TSE / ISO | Tersane ve alt yüklenicilerde kaynak koordinasyonu, sarf malzeme depolama (elektrot fırınlama) ve izlenebilirlik sistemi. |
| **Tahribatsız Muayene (NDT)** | **TS EN ISO 9712 (Seviye 1 / 2 / 3)** | TSE / ISO / ASNT | Tekne kaynak dikişlerinde görsel (VT), sıvı penetrant (PT), manyetik parçacık (MT), ultrasonik (UT) ve radyografik (RT) muayene yeterliliği. |
| **Korozyon ve Boya Standardı** | **IMO PSPC & ISO 8501-1 (Sa 2½)** | IMO / ISO / FROSIO / AMPP | Balast tankları ve su altı karina yüzey hazırlığı (kumlama), tuz/toz testi, nem/çiy noktası ve kuru film kalınlığı (DFT) ölçümü. |
| **Deniz Güvenliği & Çevre** | **SOLAS, MARPOL, Load Line & Hong Kong Sözleşmesi** | IMO | Bölmelendirme, yangın izolasyonu, balast suyu (BWM), enerji verimliliği (EEDI) ve güvenli/çevreye duyarlı gemi geri dönüşümü. |
| **Teknik Resim ve Çizim** | **TS EN ISO 128 & ISO 2553 (Kaynak Sembolleri)** | TSE / ISO | Tersane atölye/blok resmi, *shell expansion*, *nesting* planı ve uluslararası kaynak sembolü gösterimi. |
| **Tersane İSG & Kapalı Alan** | **6331 Sayılı Kanun, ISO 45001 & Hot Work / Confined Space İzni** | ÇSGB / ISO | Yüksekte çalışma, ağır kaldırma (vinç/sapan), tank/kapalı alan gaz ölçümü ($\text{O}_2$ %19,5–23,5; LEL < %10), LOTO ve sıcak iş izni. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Yol Haritası

Yeni inşa ve bakım-onarım tersaneleri, yat üretim tesisleri, klas gözetim firmaları ve çelik konstrüksiyon atölyeleri için çalışma dağılımı:

1. **Tekne İmalatı, Plan Okuma ve CAD/Nesting (%25):** Gemi hatları/endaze, enine-boyuna elemanlar (posta, tulani, kemere, omurga), blok birleştirme, ISO 2553 kaynak sembolleri ve sac açılım/yerleşim (*nesting*) fire azaltımı.
2. **Kaynak, Malzeme ve NDT (%30):** Gemi sac sınıfları (AH36, DH36, Grade A), MIG/MAG (FCAW), TIG ve tozaltı (SAW) kaynağı, WPS parametreleri (akım, gerilim, ısı girdisi), yaygın kaynak hataları (cüruf, porozite, çatlak, yanma oluğu) ve VT/MT/UT seçimi.
3. **Boya, Donatım, Boru ve Korozyon (%25):** Katodik koruma (tutya/anot hesabı), Sa 2½ raspa, çiy noktası (+3 °C kuralı), kuru film kalınlığı (DFT), deniz suyu boru devreleri ve şaft/pervane hizalama.
4. **Klas Sörveyleri, İSG ve Kapalı Alan Güvenliği (%20):** Sörvey aşamaları, ITP (Muayene ve Test Planı) şahit/durdurma noktaları (Hold/Witness Point), gaz ölçüm protokolü ve ağır kaldırma emniyeti.

---

## 3. Uygulamalı Hesaplama ve Blok Kaynak / Kapalı Alan Kontrol Listesi

### A. Tekne Sac Levhası Ağırlığı ve Blok Maliyet Hesabı
**Senaryo:** Bir gemi çift dip bloğu için **AH36** kalite çelikten **8 adet** sac levha kesilecektir. Her bir sacın ölçüleri: uzunluk $L = 12,0\text{ m}$, genişlik $W = 2,5\text{ m}$, kalınlık $t = 14\text{ mm}$ ($0,014\text{ m}$). Çeliğin yoğunluğu **$\rho = 7,85\text{ t/m}^3$** ve çelik birim fiyatı **34.000 TL/ton** ise toplam brüt ağırlığı ve malzeme maliyetini bulunuz.

**Çözüm:**
1. **Tek Sacın Hacmi ($m^3$):**
   $$V_1 = 12,0 \times 2,5 \times 0,014 = \mathbf{0,42\text{ m}^3}$$
2. **Tek Sacın ve 8 Sacın Toplam Ağırlığı:**
   $$m_1 = 0,42 \times 7,85 = \mathbf{3,297\text{ ton}}$$
   $$M_{\text{top}} = 8 \times 3,297 = \mathbf{26,376\text{ ton}}$$
3. **Toplam Brüt Çelik Maliyeti:**
   $$\text{Maliyet} = 26,376 \times 34.000 \approx \mathbf{896.784\text{ TL}}$$
- **Atölye Notu:** *Nesting* optimizasyonu ile sac firesi %12’den %7’ye indirilirse her 100 tonluk blokta **5 ton (~170.000 TL)** doğrudan tasarruf sağlanır.

### B. Balast Tankı Kapalı Alan Giriş ve Kaynak Öncesi Kontrol Listesi
- [ ] **Gaz Ölçümü & Havalandırma:** Kalibreli çoklu gaz dedektörüyle **$\text{O}_2$ = %19,5–23,5**, **LEL < %10**, **CO < 25 ppm**, **$\text{H}_2\text{S}$ < 10 ppm** doğrulandı; cebri havalandırma aktif.
- [ ] **İzin ve Gözcü:** **Kapalı Alan Giriş İzni** ve gerekiyorsa **Sıcak İş İzni** imzalı; girişte sürekli bekleyen eğitimli **gözcü (standby person)** ve kurtarma ekipmanı mevcut.
- [ ] **WPS & Kaynakçı:** Geçerli WPS sahada, kaynakçının ISO 9606-1 belgesi pozisyonla uyumlu; sac yüzeyi kuru, boyasız/yağsız (çinko/boya dumanı önlendi).
- [ ] **Boya / Raspa Ortamı (varsa):** Çelik yüzey sıcaklığı **çiy noktasından (dew point) en az +3 °C yüksek** ve bağıl nem ≤ %85.

---

## 4. Profesyonel Portfolyo ve Belgelendirme Kontrol Listesi

- [ ] **CAD / Nesting & Blok Çizim Seti:** Kaynak sembollü (ISO 2553), ölçülendirilmiş ve ağırlık merkezli (*CoG*) 3 örnek parça/blok çizimi.
- [ ] **ITP (Muayene ve Test Planı) Örneği:** Sac giriş → kesim → çatım → kaynak → NDT → boya aşamalarında Hold/Witness noktaları.
- [ ] **Kaynak Hata & NDT Karar Tablosu:** Görsel/MT/UT rapor şablonu ve kabul/ret kriterleri özeti.
- [ ] **Sertifika Takvimi:** ISO 9712 Seviye 1/2 (VT/PT/MT), AutoCAD/Rhino/ShipConstructor, yüksekte çalışma ve kapalı alan eğitim planı.

---

## 5. Kariyer Merdiveni ve DGS Geçiş Seçenekleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Gemi İnşaatı Teknikeri, Donatım/CAD Çizeri, QC Yardımcısı | Parça kontrolü, nesting, ölçü/şakül doğrulama ve sörvey evrak takibi. |
| **Deneyimli (2–5 yıl)** | Blok/Boru Formanı, Kaynak & NDT Teknikeri (ISO 9712), Boya Denetçisi | ITP uygulaması, klas sörveyörü eşliği, taşeron koordinasyonu ve iş emri yönetimi. |
| **Yönetici (5+ yıl)** | Tersane Üretim/Donatım Şefi, Proje Planlama Sorumlusu | Dock/kızak takvimi, maliyet ve fire kontrolü, İSG ve klas kabul süreçleri. |
| **DGS / Lisans Geçişi** | Gemi İnşaatı ve Gemi Makineleri Mühendisliği, Gemi Makineleri İşletme Müh., Makine Müh. | ÖSYM DGS ile lisans tamamlama (güncel kılavuz esastır). |

---

## 6. Öz Değerlendirme Soruları

1. Bir **çift dip balast tankına** kaynak veya muayene için girmeden önce hangi 4 atmosferik gaz/parametre ölçülür?
   - *Yanıt İpucu:* Oksijen (**$\text{O}_2$**), yanıcı/patlayıcı gazlar (**LEL**), karbonmonoksit (**CO**) ve hidrojen sülfür (**$\text{H}_2\text{S}$**).
2. Gemi boyama uygulamalarında **çiy noktası +3 °C kuralı** neden uygulanır?
   - *Yanıt İpucu:* Çelik yüzeyinde görünmeyen mikroskobik yoğuşmayı (nem filmini) önlemek için; ıslak yüzeye sürülen boya yapışmaz, kabarma ve erken korozyon yapar.
3. **ISO 9712** kapsamında yüzeydeki kılcal çatlakları saptamak için çelik (ferromanyetik) ve alüminyum teknelerde sırasıyla hangi NDT yöntemleri tercih edilir?
   - *Yanıt İpucu:* Ferromanyetik çelikte **Manyetik Parçacık (MT)**, alüminyum/paslanmaz (ferromanyetik olmayan) malzemelerde ise **Sıvı Penetrant (PT)**.
4. Gemi inşa çeliğinde kullanılan **AH36** kısaltmasındaki `36` sayısı neyi ifade eder?
   - *Yanıt İpucu:* Çeliğin yüksek dayanımlı (Higher Strength) olduğunu ve minimum akma dayanımının yaklaşık **355 MPa** (~36 kgf/mm²) düzeyinde bulunduğunu.
5. **ITP (Muayene ve Test Planı)** dokümanında **Hold Point (Durdurma Noktası)** ile **Witness Point (Şahit Noktası)** farkı nedir?
   - *Yanıt İpucu:* Hold Point’te klas/kalite onayı olmadan bir sonraki imalat adımına geçilemez; Witness Point’te ilgili tarafa haber verilir, gelmezse çalışma durmadan devam edebilir.

---

## Kaynakça

- International Association of Classification Societies (IACS) & Türk Loydu. *Common Structural Rules (CSR)* ve *Klas İnşa Kuralları*.
- IMO. *SOLAS*, *MARPOL*, *Performance Standard for Protective Coatings (PSPC)* ve *Hong Kong Sözleşmesi*.
- TSE / ISO. *TS EN ISO 9606-1*, *TS EN ISO 15614-1*, *TS EN ISO 3834-2*, *TS EN ISO 9712*, *TS EN ISO 2553*, *ISO 8501-1*.
- T.C. Mevzuat Bilgi Sistemi. *6331 Sayılı İş Sağlığı ve Güvenliği Kanunu* ve *Yapı/Tersane İşlerinde İSG Rehberleri*.
