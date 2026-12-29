[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Jeofizik Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Jeofizik Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Yerin altını göremeden üstüne kurulan her yapı, bilinmezliğe atılmış bir imzadır.” — **Sismoloji ve Yerbilimleri İlkesi***

Bu modül, **Jeofizik Mühendisliği** bilgi birikimini sismik risk değerlendirmesi, zemin dinamiği, mikrobölgeleme, hidrokarbon/jeotermal/maden arama ve tahribatsız altyapı inceleme alanlarındaki uluslararası ve ulusal standartlara, yasal yönetmeliklere ve sertifikasyonlara dönüştürmek için hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Jeofizik mühendisliği çıktıları (Vs30, hâkim titreşim periyodu, sıvılaşma potansiyeli, sismik kesitler ve rezistivite tomografileri) doğrudan yapısal tasarım spektrumunu ve milyonlarca dolarlık sondaj kararlarını belirler.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Deprem & Zemin Sınıflaması** | **TBDY 2018 (Bölüm 16)** | AFAD | Türkiye Bina Deprem Yönetmeliği yerel zemin sınıfları (ZA–ZF) ve `(Vs)30` kayma dalgası hızı esasları. |
| **Uluslararası Zemin Dinamiği** | **Eurocode 8 (EN 1998-1 & EN 1998-5)** | CEN | Avrupa sismik tasarım spektrumu, zemin büyütmesi ve sıvılaşma değerlendirme ölçütleri. |
| **Sismik Kırılma & Yüzey Dalgası** | **ASTM D5777 / ASTM D7400 / ASTM D8295** | ASTM International | Sismik kırılma, kuyu içi (downhole) ölçüm ve MASW/yüzey dalgası ile Vs profili elde etme standartları. |
| **Elektrik Özdirenç (ERT) & GPR** | **ASTM D6431 / ASTM D6432** | ASTM International | Yer radarı (GPR) ve doğru akım elektrik özdirenç yöntemlerinin saha uygulama ve raporlama protokolleri. |
| **Zemin ve Temel Etüt Esasları** | **Zemin ve Temel Etüdü Uygulama Esasları ve Rapor Formatı** | ÇŞİDB | İmar ve yapı ruhsatı süreçlerinde jeofizik araştırma kapsamı, veri sunumu ve onay zorunluluğu. |
| **Mikrobölgeleme Standartları** | **İmar Planına Esas Jeolojik–Jeoteknik Etüt Genelgesi** | ÇŞİDB | Kentsel ölçekte Vs30, HVSR/mikrotremor, sismik yansıma ve heyelan/sıvılaşma haritalaması. |
| **Petrol, Gaz & Sismik Veri** | **SEG-Y Rev 2.1 / SEG-D** | SEG | 2B/3B sismik yansıma ham ve işlenmiş verilerinin küresel değişim ve arşiv formatları. |
| **Kaynak Raporlama & İlerleme** | **UMREK / JORC (Jeofizik Uzmanlığı)** | UMREK / JORC | Maden arama sahalarında gravite, manyetik, IP ve EM verilerinin şeffaf ve denetlenebilir raporlanması. |
| **Arkeojeofizik & Kültür Mirası** | **EAC Guidelines for Geophysics in Archaeology** | Europae Archaeologiae Consilium | Tahribatsız manyetometre, GPR ve ERT araştırmalarında örnekleme aralığı ve yorum ilkeleri. |
| **İş Sağlığı ve Güvenliği (Saha)** | **ISO 45001 / IAGC Safety Guidelines** | ISO / IAGC | Patlayıcı/vibroseis sismik kaynak güvenliği, açık arazi ve deniz araştırmalarında İSG standartları. |

---

## 2. Sertifikasyon Alanları ve Hazırlık Planı

Jeofizik mühendisliği uygulama yelpazesi üç ana kulvara ayrılır: **Mühendislik Jeofiziği (Zemin/Yapı)**, **Kaynak Arama Jeofiziği (Enerji/Maden)** ve **Sismoloji/Afet Riski**. Tipik bir mesleki yeterlilik hazırlık dağılımı şu şekildedir:

1. **Sismik Yöntemler ve Zemin Dinamiği (%30):** P ve S dalga yayılımı, kırılma/MASW/ReMi ters çözüm (inversion), `(Vs)30` hesabı, mikrotremor (Nakamura HVSR) analizi veTBDY 2018 yerel zemin sınıfı tayini.
2. **Elektrik, Elektromanyetik ve Yer Radarı (%25):** Schlumberger/Wenner/Dipol-Dipol ERT dizilimleri, yapay polarizasyon (IP), MT/TEM derinlik penetrasyonu ve GPR anten frekansı seçimi.
3. **Potansiyel Alanlar (Gravite ve Manyetik) (%20):** Serbest hava, Bouguer ve topoğrafya düzeltmeleri, kutba indirgeme (RTP), analitik sinyal ve derinlik kestirimleri.
4. **Raporlama, Veri Etiği ve Mevzuat (%25):** SEG-Y/LAS veri standartları, ÇŞİDB zemin etüt raporu imzası, TMMOB JFMO mesleki denetim esasları ve belirsizlik beyanı.

### Örnek Saha Veri Toplama ve Kalite Kontrol (QC) Süreci

```mermaid
flowchart LR
    A["Çalışma Amacı & Hedef Derinlik"] --> B["Yöntem Seçimi (MASW/ERT/GPR/Sismik)"]
    B --> C["ASTM / TBDY Saha Dizilimi & Kalibrasyon"]
    C --> D["Gürültü Analizi & Yığınlama (Stacking)"]
    D --> E["Ters Çözüm & RMS Hata Doğrulaması"]
    E --> F["Sondaj Verisiyle Bütünleştirilmiş Rapor"]
```

---

## 3. Çözümlü Mühendislik Vakası: TBDY 2018 `(Vs)30` ve Yerel Zemin Sınıfı Tayini

**Senaryo:** Yeni yapılacak bir hastane binası için ASTM D8295 ve TBDY 2018 uyumlu MASW + düşey sismik profil ölçümü gerçekleştirilmiş ve ilk 30 metredeki tabaka kalınlıkları (`d_i`) ile kayma dalgası hızları (`V_si`) aşağıdaki gibi belirlenmiştir:

| Tabaka | Derinlik Aralığı (m) | Kalınlık `d_i` (m) | Kayma Dalgası Hızı `V_si` (m/s) | Geçiş Süresi `d_i / V_si` (s) |
| :--- | :---: | :---: | :---: | :---: |
| 1 (Dolgu / Üst Alüvyon) | 0 – 6 | 6 | 190 | 0,03158 |
| 2 (Orta Sıkı Kumlu Kil) | 6 – 18 | 12 | 310 | 0,03871 |
| 3 (Sıkı Çakıl / Ayrışmış Kaya) | 18 – 30 | 12 | 560 | 0,02143 |
| **Toplam** | **0 – 30** | **30** | — | **0,09172** |

**Çözüm ve Yönetmelik Değerlendirmesi:**

1. **TBDY 2018 Eşdeğer Kayma Dalgası Hızı Hesabı (Harmonik Ortalama):**
   - `(Vs)30 = 30 / Σ(d_i / V_si)`
   - `(Vs)30 = 30 / 0,09172 = 327,1 m/s`
2. **Aritmetik Ortalama Hatasından Kaçınma:**
   - Eğer yanlışlıkla kalınlık ağırlıklı aritmetik ortalama alınsaydı: `(6×190 + 12×310 + 12×560) / 30 = 386,0 m/s` bulunacak ve zemin olduğundan daha rijit görünecekti. Bu nedenle deprem yönetmeliklerinde dalga seyahat süresini koruyan **harmonik ortalama** zorunludur.
3. **TBDY 2018 Yerel Zemin Sınıfı Tayini:**
   - **ZB:** 760 < `(Vs)30` ≤ 1500 m/s
   - **ZC:** 360 < `(Vs)30` ≤ 760 m/s
   - **ZD:** 180 ≤ `(Vs)30` ≤ 360 m/s
   - **ZE:** `(Vs)30` < 180 m/s
   - Elde edilen `327,1 m/s` değeri nedeniyle saha **ZD** sınıfındadır (not: yanlışlıkla aritmetik ortalama kullanılsaydı ZC sınıfı seçilecek ve yapısal tasarım taban kesme kuvveti güvensiz yönde küçülecekti).
4. **Mühendislik Kararı:** Nihai tasarım için **ZD** sınıfı seçilmelidir; ayrıca 1. tabakanın düşük hızı nedeniyle SPT/CPT verileri ve yeraltı su seviyesi (YASS) ile birlikte **sıvılaşma potansiyeli analizi** yapılmalı ve zemin hâkim titreşim periyodu mikrotremor (HVSR) ölçümüyle doğrulanmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **TBDY 2018 Uyumlu Zemin Dinamiği Raporu:** MASW dispersiyon eğrisi, ters çözüm RMS hatası, `(Vs)30` tablosu ve HVSR grafiği.
- [ ] **Çok Yöntemli Entegre Kesit:** Sondaj logları ile çakıştırılmış 2B ERT veya sismik tomografi yorumu.
- [ ] **GPR Altyapı/Kültür Mirası Haritası:** Hiperbolik hız analizi, derinlik dönüşümü ve anomali haritalaması.
- [ ] **Sismik Veri İşleme Defteri:** Python/ObsPy veya Seismic Unix ile filtreleme, spektral analiz ve SEG-Y meta veri doğrulama.

### Jeofizik Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Saha Jeofizik / Veri İşlem Mühendisi | Ölçüm alımı, gürültü temizleme, temel ters çözüm ve rapor ekleri. |
| **Kıdemli (L5)** | Kıdemli Mühendislik / Arama Jeofizikçisi | Yöntem seçimi, 2B/3B ters çözüm doğrulaması, TBDY/ASTM imza yetkisi. |
| **Kurmay (L6)** | Jeofizik Proje Müdürü / Başsismolog | Enerji/maden sahalarında sondaj kararı ve kentsel mikrobölgeleme liderliği. |
| **Başmimar (L7+)** | Teknik Direktör / Yetkin Kişi (Competent Person) | Uluslararası arama stratejileri, ulusal deprem izleme ağları ve danışmanlık. |

---

## 5. Öz-Değerlendirme Soruları

1. TBDY 2018'de `(Vs)30` hesabı yapılırken neden aritmetik ortalama yerine harmonik ortalama kullanılır? Fiziksel anlamını dalga seyahat süresi üzerinden açıklayınız.
2. Yüksek nemli ve killi bir zeminde 400 MHz ve 900 MHz GPR antenleri arasında araştırma derinliği ile çözünürlük ödünleşimi nasıl değişir?
3. Jeofizik ters çözümde (inversion) tek çözüm olmama (non-uniqueness) problemi nedir ve mühendislik pratiğinde sondaj/kuyu logları ile nasıl sınırlandırılır?
4. Mikrotremor (HVSR) yönteminde `H/V` pik genliği ≥ 2 ve keskin frekans tepesi gözlendiğinde zemin–anakaya empedans kontrastı hakkında hangi çıkarım yapılır?
5. Bir maden arama projesinde UMREK/JORC standartlarına göre jeofizik anomalinin "sondaj hedefi" olarak raporlanabilmesi için hangi QA/QC belgeleri zorunludur?

---

## Kaynakça

- **AFAD.** *Türkiye Bina Deprem Yönetmeliği (TBDY 2018)* — Bölüm 16: Deprem Etkisi Altında Temel Zemini ve Temellerin Tasarımı.
- **ASTM International.** *ASTM D5777* (Sismik Kırılma), *ASTM D6431* (ERT), *ASTM D6432* (GPR) ve *ASTM D8295* (S-Dalgası Hız Profili).
- **CEN.** *Eurocode 8: Design of structures for earthquake resistance (EN 1998-1, EN 1998-5)*.
- **SEG (Society of Exploration Geophysicists).** *SEG-Y Rev 2.1 Data Exchange Format Standard*.
- **UMREK.** *Ulusal Maden Kaynak ve Rezerv Raporlama Kodu* ve ilgili jeofizik uygulama kılavuzları.
- **Reynolds, J. M.** *An Introduction to Applied and Environmental Geophysics* (2. Baskı). Wiley.
