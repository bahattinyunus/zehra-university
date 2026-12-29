[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Yapay Zeka Destekli 3B Baskı: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Yapay Zeka Destekli 3B Baskı · Kademe 06 Ders ve Uygulama Modülü*

> *“Eklemeli imalatı yapay zeka ile kontrol etmek; yalnızca daha karmaşık geometriler üretmek değil, her katmandaki gözenekliliği ve mekanik güvenilirliği istatistiksel olarak sertifikalandırmaktır.”*

Bu modül, **Yapay Zeka Destekli 3B Baskı** (üretken topoloji optimizasyonu, LPBF/DED metal eklemeli imalat, kapalı devre eriyik havuzu izleme ve makine öğrenmesi destekli kalite tahmini) birikimini küresel havacılık, medikal ve otomotiv sertifikasyon standartlarına bağlar.

---

## 1. Küresel Eklemeli İmalat ve Yapay Zeka Standartları Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Temel Terminoloji & Süreç** | **ISO/ASTM 52900 & 52901** | ISO / ASTM | Eklemeli imalat süreç sınıflandırması (LPBF, DED, FDM, SLA) ve satın alma kriterleri. |
| **Makine & Proses Kalifikasyonu** | **ISO/ASTM 52930 & 52920** | ISO / ASTM | LPBF metal yazıcıların IQ/OQ/PQ yeterliliği ve kalite yönetim gereksinimleri. |
| **Havacılık / Uzay Onayı** | **AS9100D · NASA-STD-6030 · ECSS-Q-ST-70-80** | IAQG / NASA / ECSS | Kritik uçuş parçalarında toz izlenebilirliği, tanıklık kuponları ve CT tarama. |
| **Tahribatsız Muayene (NDT)** | **ASTM E3166 / ISO 15708** | ASTM / ISO | Mikro-BT (X-ray CT) ile iç gözenek, ergimeme (*lack of fusion*) ve çatlak tespiti. |
| **Tıbbi İmplant Sertifikasyonu** | **ISO 13485 · ASTM F3001 (Ti-6Al-4V)** | ISO / ASTM | Hasta-özel ortopedik implantlarda biyouyumluluk ve yorulma doğrulaması. |
| **Yapay Zeka Yönetişimi** | **ISO/IEC 42001 & NIST AI RMF** | ISO / NIST | Üretim içi kusur tespit modellerinin sürümleme, veri kayması ve risk yönetimi. |
| **Toz ve İş Güvenliği** | **NFPA 484 & ISO/ASTM 52931** | NFPA / ISO | Reaktif metal tozlarının (Ti, Al) patlama/yanma ve solunum güvenliği kontrolü. |
| **Dijital Dosya & Veri Akışı** | **ISO/ASTM 52915 (3MF) & ISO 10303 (STEP)** | ISO / 3MF | Topoloji optimizasyon geometrisi, malzeme gradyanı ve dilimleme metadata standardı. |

---

## 2. Sertifikasyon, Kapalı Devre İzleme ve Model Doğrulama Süreci

1. **Hammadde ve Dijital İplik (%25):** Toz kimyasal bileşimi, partikül boyutu dağılımı (PSD), yeniden kullanım çevrim sayısı, oksijen/azot alımı ve `3MF`/G-code hash izlenebilirliği.
2. **Proses Kalifikasyonu ve Enerji Yoğunluğu (%25):** Lazer gücü ($P$), tarama hızı ($v$), tarama aralığı ($h$) ve katman kalınlığı ($t$) parametre penceresinde yoğunluk ≥ %99,5 doğrulaması.
3. **Yapay Zeka Tabanlı Kusur Tespiti (%30):** Eş-eksenli pirometre, yüksek hızlı kamera veya akustik emisyon verisiyle eğitilmiş derin öğrenme modellerinin Recall/F1 doğrulaması, açıklanabilirlik (Grad-CAM) ve veri kayması (*drift*) alarmları.
4. **Mekanik Test, NDT ve Model Risk Onayı (%20):** Çekme/yorulma kuponları (ASTM E8/E466), CT karşılaştırması ve güvenlik kritik parçalarda "insan onaylı" (human-in-the-loop) serbest bırakma kapısı.

---

## 3. Çözümlü Mühendislik Vakası: LPBF Hacimsel Enerji Yoğunluğu (VED) ve AI Kusur Tespit Eşiği

**Senaryo:** Havacılık sınıfı bir Ti-6Al-4V braketi Lazer Toz Yataklı Ergime (LPBF) yöntemiyle üretilmektedir. Nominal proses parametreleri: lazer gücü $P = 280\ \text{W}$, tarama hızı $v = 1\,200\ \text{mm/s}$, tarama aralığı $h = 0{,}12\ \text{mm}$, katman kalınlığı $t = 0{,}030\ \text{mm}$. Ti-6Al-4V için yoğun ve hatasız pencere VED = 45–80 $\text{J/mm}^3$ aralığındadır. Ayrıca yapay zeka tabanlı katman içi kusur sınıflandırıcısı test setinde (1.000 katman, 100 gerçek kusurlu katman) `TP = 92`, `FN = 8`, `FP = 45`, `TN = 855` sonucu üretmiştir.

**Çözüm:**

1. **Hacimsel Enerji Yoğunluğu (VED) Doğrulaması:**
   $$\text{VED} = \frac{P}{v \cdot h \cdot t} = \frac{280\ \text{W}}{1\,200\ \text{mm/s} \times 0{,}12\ \text{mm} \times 0{,}030\ \text{mm}}$$
   $$\text{Payda} = 1\,200 \times 0{,}0036 = 4{,}32\ \text{mm}^3/\text{s}$$
   $$\text{VED} = \frac{280}{4{,}32} \approx \mathbf{64{,}8\ \text{J/mm}^3}$$
   - Bu değer 45–80 $\text{J/mm}^3$ penceresinin ortasındadır; aşırı anahtar deliği (*keyhole*) veya ergimeme riski minimize edilmiştir.
   - Lazer gücü %35 düşüp `182 W` olursa $\text{VED} = 42{,}1\ \text{J/mm}^3$ değerine iner ve *lack-of-fusion* (ergimeme) gözenekleri başlar.

2. **AI Kusur Modeli Performans ve Güvenlik Analizi:**
   - **Duyarlılık (Recall):** $\text{Recall} = \frac{\text{TP}}{\text{TP} + \text{FN}} = \frac{92}{100} = \mathbf{0{,}92\ (\%92)}$
   - **Kesinlik (Precision):** $\text{Precision} = \frac{\text{TP}}{\text{TP} + \text{FP}} = \frac{92}{92 + 45} \approx \mathbf{0{,}672\ (\%67{,}2)}$
   - **F1 Skoru:** $F_1 = 2 \cdot \frac{0{,}672 \times 0{,}92}{0{,}672 + 0{,}92} \approx \mathbf{0{,}776}$

**Mühendislik Değerlendirmesi:** Kritik uçuş parçalarında `FN = 8` (%8 kaçırılan kusur) kabul edilemez. ISO/IEC 42001 ve NASA-STD-6030 yaklaşımı uyarınca model tek başına serbest bırakma kararı veremez; karar eşiği Recall ≥ %99 olacak şekilde çekilmeli ve işaretlenen parçalar ikincil ASTM E3166 X-ray CT doğrulamasına yönlendirilmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **ISO/ASTM 52920 Uyumlu Proses Kartı (MPS):** Toz lotu, VED penceresi, gaz akışı ve çekme/CT test planı.
- [ ] **Topoloji Optimizasyonu + DFAM Raporu:** Destek azaltma, termal çarpılma telafisi ve `3MF` çıktısı.
- [ ] **Model Kartı (Model Card) ve Kusur Veri Seti:** Eğitim/test dağılımı, karışıklık matrisi ve drift eşiği.
- [ ] **NFPA 484 Güvenlik Prosedürü:** Reaktif toz elleçleme, inertleme (argon) ve statik elektrik topraklama kontrolü.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Eklemeli İmalat / Görüntü İşleme Müh. | Dilimleme, baskı izleme, veri etiketleme ve boyutsal ölçüm. |
| **Kıdemli (L5)** | Senior AM / ML Quality Engineer | Proses kalifikasyonu (OQ/PQ), AI kusur modeli geliştirme ve CT korelasyonu. |
| **Lider (L6)** | AM Certification Lead / Staff Architect | AS9100/NASA-STD-6030 uyum mimarisi, kapalı devre kontrol ve tedarik onayı. |
| **Üst Düzey (L7+)** | Principal AM Engineer / Fabrika Direktörü | Çok sahalı dijital üretim ağı, sertifikasyon stratejisi ve Ar-Ge yönetimi. |

---

## 5. Öz-Değerlendirme Soruları

1. ISO/ASTM 52900 standardında belirtilen 7 eklemeli imalat kategorisinden hangileri yüksek enerjili metal parça üretiminde havacılık kalifikasyonuna en uygundur?
2. Yukarıdaki LPBF vakasında tarama hızı `1.200 mm/s`'den `1.800 mm/s`'ye çıkarılıp lazer gücü sabit bırakılırsa VED kaç $\text{J/mm}^3$ olur ve hangi tip mikro-kusur beklenir?
3. Emniyet kritik bir 3B baskı üretim hattında yapay zeka kusur tespit modelinin neden doğruluk (*accuracy*) metriği yerine Recall ve FN maliyeti üzerinden kalibre edilmesi gerekir?
4. NASA-STD-6030'a göre bir uçuş parçasının yalnızca CAD/topoloji simülasyonuyla değil aynı üretim tabanındaki tanıklık kuponlarıyla (witness coupons) doğrulanmasının amacı nedir?
5. Titanyum veya alüminyum tozu kullanan bir LPBF laboratuvarında NFPA 484 uyumu ihmal edilirse hangi felaket senaryosu ortaya çıkar?

---

## Kaynakça

1. ISO/ASTM. (2021). *ISO/ASTM 52900: Additive manufacturing – General principles – Fundamentals and vocabulary*.
2. ISO/ASTM. (2023). *ISO/ASTM 52920: Additive manufacturing – Qualification principles – Requirements for industrial additive manufacturing sites*.
3. NASA. (2021). *NASA-STD-6030: Additive Manufacturing Requirements for Spaceflight Systems*.
4. ASTM International. (2020). *ASTM E3166: Standard Guide for Nondestructive Examination of Metal Additively Manufactured Aerospace Parts*.
5. ISO/IEC. (2023). *ISO/IEC 42001: Artificial intelligence – Management system*.
6. NFPA. (2022). *NFPA 484: Standard for Combustible Metals*.
