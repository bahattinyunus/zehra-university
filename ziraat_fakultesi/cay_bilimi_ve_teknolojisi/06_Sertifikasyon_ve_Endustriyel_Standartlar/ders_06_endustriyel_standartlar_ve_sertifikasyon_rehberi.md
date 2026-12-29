[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Çay Bilimi ve Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Çay Bilimi ve Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, **Çay Bilimi ve Teknolojisi** (*Camellia sinensis*) uzmanlığını; bahçe tesisinden soldurma, kıvırma, fermantasyon (oksidasyon), kurutma, tasnif ve duyusal tadım (cupping) aşamalarına kadar uluslararası gıda güvenliği, sürdürülebilirlik ve kalite standartlarına bağlayan kapsamlı bir uygulama rehberidir.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

Çay endüstrisinde küresel ticaret ve tüketici güveni; fizikokimyasal bileşen limitleri, duyusal değerlendirme protokolleri ve etik tedarik sertifikalarına dayanır.

| Kategori | Standart / Sertifikasyon | Yetkili Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Çay Kalite ve Test** | **ISO 3720 (Siyah Çay) / ISO 11287 (Yeşil Çay)** | ISO | Su ekstraktı (≥ %32), toplam kül (%4–8), asitte çözünmeyen kül (≤ %1,0) ve ham lif (≤ %16,5) gibi kimyasal saflık eşiklerini tanımlar. |
| **Duyusal Analiz** | **ISO 3103 (Çay Demleme Hazırlığı)** | ISO | Beyaz porselen kap, standart su/çay oranı (2 g / 100 mL) ve 6 dakika demleme süresi ile tekrarlanabilir profesyonel tadım protokolüdür. |
| **Ulusal Kodeks** | **TGK Siyah Çay Tebliği (2015/30)** | TOB | Türkiye'de üretilen ve satışa sunulan siyah çaylarda nem (≤ %10), selüloz, ekstrakt, tağşiş yasağı ve sınıflandırma (nevi) kriterlerini belirler. |
| **Sürdürülebilir Tedarik** | **Rainforest Alliance (RA) / Ethical Tea Partnership** | RA / ETP | Eksenel erozyon kontrolü, pestisit azaltımı, adil ücret, çocuk işçi yasağı ve yağmur suyu/biyoçeşitlilik korumasını denetler. |
| **Gıda Güvenliği** | **ISO 22000 / FSSC 22000 / BRCGS** | ISO / FSSC / BRCGS | Çay fabrikalarında HACCP, metal detektör/mıknatıs kontrolü, küf/mikotoksin (oktatoksin-A) ve yabancı madde önleme sistemidir. |
| **Organik Çay** | **TR 5262 / AB 2018/848 / JAS** | TOB / AB / Japonya | Özellikle Doğu Karadeniz'in don etkili doğal tarım alanlarında sentetik girdisiz ve kar yağışıyla zararlı baskılanan organik üretimi belgelendirir. |
| **Pestisit ve Ağır Metal** | **AB MRL & Codex / ISO 15598** | AB / FAO-WHO / ISO | Antrakinon, glifosat, pirolizidin alkaloidleri (PA) ve kurşun-kadmiyum limitlerini sınırlandırır. |

---

## 2. Sınav, Denetim ve Tadım Yetkinliği Planı

Çay kalite müdürü, ISO 22000 iç denetçisi ve sertifikalı çay tadım uzmanı (tea taster) hazırlığı için önerilen yetkinlik ağırlıkları:

1. **Çay Tarımı ve Biyokimyası (%20):** Asidik toprak (pH 4,5–5,5), budama/gençleştirme, kateşin, kafein, teanin ve polifenol oksidaz enzim kimyası.
2. **İşleme Teknolojisi ve Proses Kontrol (%30):** Soldurma oranı (%45–50 nem kaybı), kıvırma/rotorvane, oksidasyon (25–28°C, ≥ %90 BN), kurutma ve elektrostatik sap ayrımı.
3. **Analiz, Kodeks ve Gıda Güvenliği (%25):** ISO 3720 kimyasal testler, MRL/PA kontrolü, HACCP ve yabancı madde yönetimi.
4. **Duyusal Değerlendirme ve Harmanlama (%25):** ISO 3103 demleme, renk-parlaklık-dem gücü-aroma-burukluk skorlaması ve sezonluk harman (blend) standardizasyonu.

---

## 3. Çözümlü Uygulama Vakası: Çay Fabrikasında Soldurma, Kütle Dengesi ve Randıman Hesabı

**Senaryo:** Doğu Karadeniz'de faaliyet gösteren bir siyah çay fabrikasına günlük **40.000 kg** yaş çay yaprağı alınmaktadır. Yaş yaprağın başlangıç nem oranı **%77,0** (kuru madde %23,0)'dır. Soldurma sonunda yaprağın hedef nem oranı **%68,0** olacak şekilde planlanmıştır. Son kurutma aşamasında ise TGK uyumlu **%3,5** son nemli kuru çay (kuru siyah çay) elde edilecektir. Ayrıca eleme ve sap ayırma prosesinde kuru çay üzerinden **%4,0** proses tozu/atık kaybı varsayılmaktadır.

**Çözüm:**
1. **Soldurma Sonu Yaprak Kütlesi (M_sold):**
   Kuru madde (KM) korunur:
   `KM = 40.000 × (1 − 0,77) = 40.000 × 0,23 = 9.200 kg`.
   Soldurma sonunda kuru madde oranı `1 − 0,68 = 0,32` olacağından:
   `M_sold = 9.200 ÷ 0,32 = 28.750 kg`.
   Soldurmada uzaklaştırılan su miktarı: `40.000 − 28.750 = 11.250 kg` (yaklaşık %28,1 ağırlık kaybı — kaliteli kıvırma için tipik %25–30 aralığında).
2. **Kurutma Sonu Ham Kuru Çay Kütlesi (M_kuru):**
   Son nem %3,5 olduğundan kuru madde oranı `0,965`'tir:
   `M_kuru = 9.200 ÷ 0,965 ≈ 9.533,7 kg`.
3. **Tasnif Sonrası Satılabilir Çay ve Fabrika Randımanı:**
   %4,0 elek altı/sap kaybı düşüldüğünde:
   `M_sat = 9.533,7 × (1 − 0,04) ≈ 9.152,3 kg`.
   Yaş çaydan satılabilir kuru çaya net dönüşüm oranı (randıman):
   `Randıman = (9.152,3 ÷ 40.000) × 100 ≈ %22,88` (yani 1 kg kuru çay için yaklaşık `4,37 kg` yaş yaprak).
4. **Kalite Kontrol Uyarısı:** Fırın çıkış nemi %5'in üzerine çıkarsa depolamada küf ve okratoksin riski doğar; ISO 3720 uyarınca su ekstraktı düşerse hasatta kart yaprak oranının yüksek olduğu raporlanır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **ISO 3720 / TGK Analiz Raporu:** Nem, toplam kül, suda çözünür kül, ham selüloz ve su ekstraktı laboratuvar sonuçları.
- [ ] **ISO 3103 Tadım ve Harman Kartı:** En az 3 farklı nevi (ör. 1., 2. ve 3. sürgün) için renk, aroma, burukluk ve parlaklık skor tablosu.
- [ ] **FSSC 22000 HACCP Akış Şeması:** Yaş yaprak alımından paketlemeye kadar kritik kontrol noktaları (kurutma sıcaklığı, metal tutucu, nem limitleri).
- [ ] **Sürdürülebilirlik ve İzlenebilirlik Planı:** Üretici alım yeri kodu, organik/RA parsel uyumu ve antrakinon önleme kontrol listesi (özellikle baca gazı sızıntısı önleme).

---

## 5. Kariyer Merdiveni ve Öz Değerlendirme

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Yaş Yaprak Eksperi / Kalite Kontrol Uzmanı | Alım yeri kalite puanlaması, nem ölçümü ve hijyen takibi. |
| **Kıdemli (L5)** | İmalat Sorumlusu / Çay Tadım Uzmanı (Cupping) | Soldurma-oksidasyon yönetimi, ISO 3103 harman oluşturma ve BRCGS denetimleri. |
| **Lider (L6)** | Fabrika Müdürü / Tedarik Zinciri Lideri | Günlük kapasite, enerji/biyokütle verimliliği ve RA/organik sertifikasyon yönetimi. |
| **Üst Düzey (L7+)** | Çay Teknolojisi Ar-Ge Direktörü / Baş Tadımcı | Fonksiyonel çay ürünleri, küresel marka konumlandırması ve ihracat standartları. |

### Öz Değerlendirme Soruları
1. Siyah çayda soldurma oranı yetersiz kaldığında kıvırma ve oksidasyon aşamalarında hangi fiziksel ve duyusal kusurlar oluşur?
2. ISO 3720 standardında su ekstraktı ve asitte çözünmeyen kül limitleri hangi hile veya proses hatalarını yakalamayı hedefler?
3. Kurutma fırınlarında doğrudan yakma gazının çayla temas etmesi Avrupa Birliği pazarında hangi kimyasal kontaminant (ör. antrakinon / PAH) riskine yol açar?
4. Doğu Karadeniz çay bahçelerinde kışın kar yağışının organik tarım sertifikasyonuna sağladığı doğal avantajı bitki sağlığı açısından açıklayınız.

---

## Kaynakça
- ISO 3720 (2011). *Black tea — Definition and basic requirements*.
- ISO 3103 (2019). *Tea — Preparation of liquor for use in sensory tests*.
- ISO 11287 (2011). *Green tea — Definition and basic requirements*.
- Tarım ve Orman Bakanlığı (2015). *Türk Gıda Kodeksi Siyah Çay Tebliği (Tebliğ No: 2015/30)*.
- Rainforest Alliance (2020). *Sustainable Agriculture Standard — Farm and Supply Chain Requirements*.
