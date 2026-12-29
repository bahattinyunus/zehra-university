[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🎓 Buz ve Kar Dansı Performansı: Lisansüstü Literatür ve Araştırma Metodolojisi
### *Buz ve Kar Dansı Performansı · Kademe 05 Ders ve Uygulama Modülü*

> *“Mükemmellik tek seferlik bir eylem değil; ölçülü antrenman, misafirperverlik ve sürekli disiplinin alışkanlığıdır.” — **Aristoteles***

Bu modül, **Buz ve Kar Dansı Performansı** (buz dansı, artistik buz pateni, senkronize paten ve kar üzerinde estetik-performans disiplinleri) alanında yüksek lisans, doktora veya disiplinlerarası sanat-bilim araştırması yürütecek araştırmacıların; hakemli literatürü sistematik incelemesi, biyomekanik-estetik ölçüm kurgulaması ve fonlanabilir araştırma önerisi geliştirmesi için tasarlanmıştır.

---

## 1. Amiral Hakemli Dergiler ve Yayın Platformları

| Yayın / Konferans | Odak ve Bilimsel Konum |
| :--- | :--- |
| **Journal of Sports Sciences** | Artistik sporlar, fizyolojik profil, algısal-motor beceri ve puanlama güvenirliği |
| **Journal of Biomechanics / Sports Biomechanics** | Buz-bıçak sürtünmesi, dönüş açısal momentumu, iniş darbe kuvvetleri (GRF) ve kaldırış (lift) kinematiği |
| **Frontiers in Psychology (Movement Science & Sport Psychology)** | Estetik algı, müzik-hareket senkronizasyonu, yargıç yanlılığı ve performans kaygısı |
| **International Journal of Sports Physiology and Performance** | 4 dakikalık serbest program enerji katkısı, laktat profili ve sezonluk yüklenme |
| **British Journal of Sports Medicine (BJSM)** | Buz pateninde aşırı kullanım sakatlıkları (bel, kalça, ayak bileği), beyin sarsıntısı ve koruyucu ekipman |
| **ISU Communication / Congress & ECSS** | Uluslararası Paten Birliği (ISU) IJS kural değişikliklerinin puan dağılımı ve performans evrimine etkileri |

---

## 2. İleri Araştırma ve Doğrulama Yöntemleri

- **3B Hareket Yakalama ve IMU Sensör Füzyonu:** Çok kameralı optoelektronik veya giyilebilir atalet sensörleriyle (IMU) kenar açısı (edge angle), dönüş hızı (°/s), lift yüksekliği ve eksen eğiliminin nicelenmesi.
- **Yargıç Güvenirliği ve IJS (ISU Judging System) İstatistiği:** Çoklu yargıç arasında Sınıf İçi Korelasyon Katsayısı (ICC), Krippendorff α ve sıra korelasyonu (Spearman ρ) ile GOE (Grade of Execution) ve PCS (Program Components) tutarlılığının sınanması.
- **Fizyolojik ve Akustik-Koreografik Analiz:** Taşınabilir gaz analizörü (VO₂) ve kan laktat ölçümlerinin müzik temposu (BPM) ve teknik eleman yoğunluğuyla zaman-senkronlu eşleştirilmesi.
- **Karma Yöntem (Mixed-Methods) Tasarım:** Nicel teknik puan trendleriyle (IJS protokol PDF'leri), koreograf/sporcu derinlemesine görüşmelerinin triangülasyonu.

---

## 3. Açık Problemler ve Doktora Araştırma Gündemi

- **Estetik Puanlamada Yapay Zeka ve Yanlılık Azaltımı:** Bilgisayarlı görü (pose estimation) ile buz dansı tutuşları, kenar derinliği ve senkronizasyon sapmalarının objektif metriklerle desteklenmesi.
- **Buz-Bıçak Etkileşimi ve Enerji Ekonomisi:** Buz sıcaklığı (−3°C ile −7°C arası) ve bıçak içi oyuk yarıçapının (ROH) itiş kuvveti ve kayma sürtünmesine etkisi.
- **Erken Yaşta Uzmanlaşma ve Sürdürülebilir Kariyer:** Estetik sporlarda göreceli enerji eksikliği (REDs), beden algısı ve uzun dönem eklem yüklenmesinin boylamsal izlenmesi.
- **Partner Senkronizasyonu Biyomekaniği:** İkili buz dansında (lift, twizzle, adım dizisi) iki sporcu arasındaki kuvvet paylaşımı ve denge kontrolü.

---

## 4. Çözümlü Uygulama Vakası: IJS Puanlamasında Yargıçlar Arası Güvenirlik ve Budanmış Ortalama (Trimmed Mean)

**Senaryo:** Bir uluslararası buz dansı yarışmasında **9 yargıç** bir çiftin *Twizzle* elemanı için **GOE** (Grade of Execution, −5 ile +5 arası) puanı vermiştir: `[+2, +3, +3, +4, +3, +5, +3, +2, +1]`. Elemanın taban değeri (**Base Value — BV**) **6,84 puan**dır ve her +1 GOE kademesi bu elemanda BV'nin **%10'u** kadar ek değer üretmektedir. Ayrıca bir araştırmacı puanların yaygınlığını ölçerek yargıç uzlaşısını değerlendirecektir.

**Çözüm:**
1. **Budanmış Ortalama (Trimmed Mean) Hesabı:**
   ISU kuralı gereği en düşük ve en yüksek birer puan çıkarılır.
   Sıralı dizi: `[+1, +2, +2, +3, +3, +3, +3, +4, +5]`.
   Çıkarılanlar: `+1` (min) ve `+5` (maks).
   Kalan 7 puan toplamı: `2 + 2 + 3 + 3 + 3 + 3 + 4 = 20`.
   Budanmış ortalama GOE: `20 ÷ 7 ≈ +2,857`.
2. **Nihai Eleman Puanı (BV + GOE):**
   `GOE puanı = 6,84 × (%10 × 2,857) = 6,84 × 0,2857 ≈ +1,95 puan`.
   `Toplam Eleman Puanı = 6,84 + 1,95 = 8,79 puan`.
3. **Araştırma/İstatistiksel Yorum:** Ham 9 puanın ortalaması `26 ÷ 9 ≈ 2,89`, medyanı `3,00`, aralığı (range) ise `4` puandır (`+1` ile `+5` arası). Budanmış ortalama uç değerlerin (+1 ve +5) etkisini bastırsa da, yüksek aralık (≥ 3 kademe fark) lisansüstü bir araştırmada "yargıç kalibrasyonu" veya "görüş açısı kaynaklı sistematik sapma" hipotezini test etmek için önemli bir bulgu oluşturur.

---

## 5. Lisansüstü Tez Önerisi ve Öz Değerlendirme

- [ ] **Veri Seti ve Etik Onay:** Açık erişimli ISU yarışma protokolleri veya sporcu/görüntü verisi için üniversite etik kurul onayı ve aydınlatılmış onam formu.
- [ ] **Tekrarlanabilir Analiz Protokolü:** PRISMA-ScR (sistematik tarama) akış şeması, kamera kalibrasyon raporu ve açık istatistik kodu (R/Python).
- [ ] **Yayın ve Hibe Planı:** Q1/Q2 dergi hedeflemesi, iş paketleri (WP), kilometre taşları ve ISU/TÜBİTAK 1002 proje bütçesi.

### Öz Değerlendirme Soruları
1. Buz dansında yargıçların verdiği GOE puanlarının budanmış ortalama ile hesaplanması istatistiksel açıdan hangi tür hatayı azaltır, hangi bilgiyi gizleyebilir?
2. 4 dakikalık serbest programda taşınabilir gaz analizörü kullanımının yaratabileceği ekolojik geçerlilik sınırlamalarını ve alternatif ölçüm yöntemlerini açıklayınız.
3. IJS sisteminde teknik eleman puanı (TES) ile program bileşenleri puanı (PCS) arasındaki korelasyon yüksek olduğunda hakemlerde "hale etkisi" (halo effect) olup olmadığını hangi araştırma tasarımıyla test edersiniz?
4. İkili buz dansında twizzle senkronizasyon hatasını ölçmek için manuel video kodlama ile IMU sensör füzyonunun doğruluk ve maliyet karşılaştırmasını yapınız.

---

## Kaynakça
- International Skating Union (ISU). *Special Regulations & Technical Rules — Single & Pair Skating and Ice Dance* (Güncel Sezon).
- King, D., et al. (2004). *Biomechanical analysis of figure skating jumps and spins*. Sports Biomechanics.
- Looney, M. A. (2004). *Evaluating judge performance in sport*. Journal of Applied Measurement, 5(1), 31–47.
- Mountjoy, M., et al. (2023). *2023 IOC consensus statement on Relative Energy Deficiency in Sport (REDs)*. BJSM, 57(17), 1073–1097.
- Page, M. J., et al. (2021). *The PRISMA 2020 statement: an updated guideline for reporting systematic reviews*. BMJ.
