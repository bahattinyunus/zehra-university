[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sulak Alan Bilimi ve Yönetimi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sulak Alan Bilimi ve Yönetimi · Kademe 06 Ders ve Uygulama Modülü*

> *“Sulak alanlar gezegenin böbrekleri ve biyolojik süpermarketleridir; onları ölçemeyen ve hukuken koruyamayan toplumlar su güvenliğini kaybeder.”*

Bu modül, **Sulak Alan Bilimi ve Yönetimi** disiplinindeki ekolojik, hidrolojik ve kimyasal birikimi uluslararası geçerliliğe sahip sözleşmelere, ulusal mevzuata, akreditasyon protokollerine ve doğrulanabilir bir mühendislik portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

| Kategori | Standart / Sözleşme / Sertifika | Kurum | Kapsam ve Uygulama Değeri |
| :--- | :--- | :--- | :--- |
| **Uluslararası Koruma** | **Ramsar Sözleşmesi (Kriter 1–9)** | Ramsar Sekreterliği | Uluslararası öneme sahip sulak alanların tanımlanması, akılcı kullanım ve yönetim planı. |
| **Ulusal Mevzuat** | **Sulak Alanların Korunması Yönetmeliği** | Tarım ve Orman Bakanlığı (DKMP) | Mutlak koruma, hassas koruma ve sürdürülebilir kullanım bölgesi (tampon) sınırlandırması. |
| **Su Kalitesi Direktifi** | **AB Su Çerçeve Direktifi (2000/60/EC)** | Avrupa Birliği / SYGM | Ekolojik durum sınıflandırması (biyolojik, hidromorfolojik ve fiziko-kimyasal kalite). |
| **Laboratuvar Akreditasyonu** | **TS EN ISO/IEC 17025** | ISO / TÜRKAK | Su, sediment ve makro-omurgasız analizlerinde izlenebilir ölçüm yeterliliği. |
| **Çevre ve Etki Yönetimi** | **ISO 14001 & ÇED Yönetmeliği** | ISO / ÇŞİDB | Havza ölçeğinde çevresel etki değerlendirmesi, izleme ve iyileştirme çevrimi. |
| **Biyoçeşitlilik Veri Standardı** | **Darwin Core & IUCN Kırmızı Liste** | TDWG / IUCN | Kuş sayımı, flora-fauna envanteri ve tehdit kategorisi raporlama. |
| **Mesleki Sertifikasyon** | **PWS (Professional Wetland Scientist)** | SWS (Society of Wetland Scientists) | Sulak alan sınır belirleme, fonksiyonel değerlendirme ve restorasyon yetkinliği. |
| **Restorasyon İzleme** | **SER Uluslararası İlkeleri & ISO 14064** | SER / ISO | Mavi karbon (turbalık/kıyı sazlığı) stok hesabı ve karbon kredisi doğrulaması. |

---

## 2. Sınır Belirleme, Bölgeleme ve Uyum Denetimi Süreci

Bir sulak alanın koruma altına alınması veya restorasyon projesinin uluslararası fonlara (GEF, Horizon Europe, GCF) sunulması dört temel teknik sütun gerektirir:

1. **Hidrolojik Karakterizasyon (%30):** Su bütçesi (yağış, buharlaşma-terleme, yüzeysel giriş/çıkış ve yeraltı suyu değişimi), hydroperiod süresi ve mevsimsel su seviyesi salınımının piezometre/limnigraf verileriyle belgelenmesi.
2. **Hidrik Toprak ve Biyo-indikatör Analizi (%25):** USACE veya ulusal sulak alan delineasyon kılavuzlarına göre redoks potansiyeli, gleyleşme, turba derinliği ile zorunlu (OBL) ve fakültatif-sulak (FACW) bitki örtüsünün %50 kuralına göre haritalanması.
3. **Su Kalitesi ve Ötrofikasyon Kontrolü (%25):** Toplam azot (TN), toplam fosfor (TP), çözünmüş oksijen (DO), klorofil-a ve biyolojik oksijen ihtiyacı (BOD₅) değerlerinin AB WFD eşikleriyle karşılaştırılması.
4. **Mevzuat, Paydaş ve Karbon Doğrulaması (%20):** Yönetim planı onay süreci, yerel balıkçılık/tarım baskılarının azaltılması, tampon bölge koordinatlarının CBS ortamında tapu/kadastro ile çakıştırılması.

---

## 3. Çözümlü Mühendislik Vakası: Yapay Sulak Alanda Azot/Fosfor Giderimi ve Su Bütçesi

**Senaryo:** Bir delta ekosisteminin çevresindeki tarımsal drenaj sularını Ramsar tampon bölgesi eşiklerine düşürmek için yüzeyaltı akışlı bir sazlık (yapay sulak alan) tasarlanacaktır. Günlük ortalama debi $Q = 1\,200\ \text{m}^3/\text{gün}$, giriş BOD₅ konsantrasyonu $C_{\text{in}} = 45\ \text{mg/L}$, hedeflenen çıkış konsantrasyonu $C_{\text{out}} = 10\ \text{mg/L}$, birinci mertebe alansal giderim hız sabiti (20 °C'de) $k_A = 0{,}065\ \text{m/gün}$ ve yıllık ortalama yağış-buharlaşma farkı $(P - ET) = -3\ \text{mm/gün}$ olarak ölçülmüştür.

**Çözüm (Kickuth / Kadlec–Knight $k$-$C^*$ Yaklaşımı, $C^* = 3\ \text{mg/L}$ arka plan kabulüyle):**

1. **Gerekli Etkin Alan Hesabı:**
   $$A = \frac{Q}{k_A} \ln\!\left(\frac{C_{\text{in}} - C^*}{C_{\text{out}} - C^*}\right) = \frac{1\,200}{0{,}065} \ln\!\left(\frac{45 - 3}{10 - 3}\right)$$
   $$A = 18\,461{,}5 \times \ln(6) \approx 18\,461{,}5 \times 1{,}7918 \approx 33\,079\ \text{m}^2 \approx 3{,}31\ \text{hektar}$$

2. **Kurak Mevsim Su Kaybı ve Hidrolik Yük Kontrolü:**
   - Günlük net buharlaşma kaybı: $Q_{\text{kayıp}} = 33\,079\ \text{m}^2 \times 0{,}003\ \text{m/gün} \approx 99{,}2\ \text{m}^3/\text{gün}$ (giriş debisinin yaklaşık **%8,3**'ü).
   - Alansal hidrolik yükleme oranı (HLR):
     $$\text{HLR} = \frac{1\,200}{33\,079} \approx 0{,}0363\ \text{m/gün} = 3{,}63\ \text{cm/gün}$$
   - Bu değer, yüzeyaltı akışlı sulak alanlar için tipik tasarım aralığı olan 2–6 cm/gün bandındadır.

3. **Güvenlik Payı ve Bölme (Hücre) Tasarımı:**
   - Kış sıcaklığındaki (10 °C) $k_A$ düşüşünü ($\theta = 1{,}04$) ve bakım sırasında bir hücrenin devre dışı kalabilmesini karşılamak amacıyla toplam alan %20 artırılarak **4,0 hektar** seçilir ve paralel **4 × 1,0 ha** hücre halinde inşa edilir.

**Mühendislik Değerlendirmesi:** Yaz aylarında buharlaşma konsantrasyon etkisi yaratacağı için çıkış tuzluluğu (EC) ve çözünmüş oksijen sürekli izlenmeli; çıkış suyu Ramsar hassas koruma zonu eşiklerini aşması durumunda deşarj yerine ikincil sulama havuzuna yönlendirilmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **Ramsar RIS (Ramsar Information Sheet) Taslağı:** Uluslararası öneme sahip alan ölçütlerini gerekçelendiren tam format rapor.
- [ ] **CBS Tampon Bölge Haritası:** QGIS/ArcGIS ortamında mutlak, hassas ve sürdürülebilir kullanım zonlarını gösteren koordinatlı harita.
- [ ] **Su Bütçesi ve Kalite Analiz Defteri:** Python/R ile mevsimsel su dengesi, WQI indeksi ve trend analizi (Mann–Kendall testi).
- [ ] **Restorasyon ve Mavi Karbon İzleme Planı:** 5 yıllık biyoçeşitlilik, sediment birikimi ve sera gazı ($\text{CH}_4$, $\text{CO}_2$) örnekleme SOP'si.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Saha Ekoloğu / Hidroloji Uzmanı | Su/sediment örnekleme, kuş/flora sayımı, laboratuvar QC ve CBS veri girişi. |
| **Kıdemli (L5)** | Sulak Alan Uzmanı / PWS Adayı | Delineasyon raporu, yapay sulak alan tasarımı ve ÇED izleme yönetimi. |
| **Lider (L6)** | Havza / Restorasyon Program Lideri | Ulusal/uluslararası fon yönetimi (GEF, AB LIFE), yönetim planı revizyonu. |
| **Üst Düzey (L7+)** | Baş Ekolog / Doğal Kaynaklar Direktörü | Ulusal su ve sulak alan politikası, mavi karbon portfolyosu ve kriz yönetimi. |

---

## 5. Öz-Değerlendirme Soruları

1. Ramsar Sözleşmesi'nde bir sulak alanın "Kriter 6" (düzenli olarak 20.000 veya daha fazla su kuşunu barındırma veya bir alt tür popülasyonunun %1'ini destekleme) kapsamında tescili için kaç yıllık izleme verisi önerilir ve veri kalitesi ISO/IEC 17025 / Darwin Core ile nasıl ilişkilendirilir?
2. Türkiye'deki Sulak Alanların Korunması Yönetmeliği'ne göre mutlak koruma bölgesi ile sürdürülebilir kullanım bölgesi arasındaki izin verilen faaliyet sınırları nelerdir?
3. Yukarıdaki mühendislik vakasında su sıcaklığı 20 °C'den 10 °C'ye düştüğünde ($\theta = 1{,}04$ ile $k_{A,10} = k_{A,20}\,\theta^{T-20}$) gerekli sulak alan yüzeyi yaklaşık yüzde kaç artar?
4. Turbalık restorasyonunda yeraltı su seviyesinin yükseltilmesi $\text{CO}_2$ emisyonlarını azaltırken $\text{CH}_4$ (metan) salınımı üzerinde nasıl bir ödünleşim yaratır?
5. Bir sulak alanın delineasyonunda hidrolojik koşullar kurak bir yıla denk gelmişse mühendisin tek başına bitki örtüsü yerine hangi hidrik toprak göstergelerini önceliklendirmesi gerekir?

---

## Kaynakça

1. Ramsar Convention Secretariat. (2016). *An Introduction to the Convention on Wetlands* (5th ed.). Gland, Switzerland.
2. Kadlec, R. H., & Wallace, S. (2009). *Treatment Wetlands* (2nd ed.). CRC Press.
3. Avrupa Birliği. (2000). *Directive 2000/60/EC (Water Framework Directive)*. Official Journal of the European Communities.
4. T.C. Tarım ve Orman Bakanlığı. *Sulak Alanların Korunması Yönetmeliği*, Resmî Gazete.
5. U.S. Army Corps of Engineers. (1987). *Corps of Engineers Wetlands Delineation Manual* (Technical Report Y-87-1).
6. ISO. (2017). *ISO/IEC 17025: General requirements for the competence of testing and calibration laboratories*.
