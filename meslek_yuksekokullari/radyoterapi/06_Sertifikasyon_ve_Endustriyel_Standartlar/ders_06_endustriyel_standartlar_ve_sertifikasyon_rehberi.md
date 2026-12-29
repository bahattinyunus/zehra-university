[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Radyoterapi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Radyoterapi · Kademe 06 Ders ve Uygulama Modülü*

> *“Radyoterapide tedavi başarısı, hedef tümöre verilen dozun milimetrik hassasiyetle doğrulanmasına ve çevredeki sağlam dokuların her fraksiyonda aynı disiplinle korunmasına bağlıdır.” — **Radyasyon Onkolojisi Kalite İlkesi***

Bu modül, **Radyoterapi** önlisans birikimini NDK mevzuatına, ESTRO/IAEA/AAPM TG-142 kalite güvence (QA) standartlarına, LINAC/brakiterapi emniyet kurallarına ve doğrulanabilir bir klinik portfolyoya dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Radyasyon Mevzuatı** | **7381 Sayılı Nükleer Düzenleme Kanunu & Radyasyondan Korunma Yön.** | NDK | Lisans, sığınak (bunker) zırhlama, yıllık doz sınırı (görevli 20 mSv/yıl ort., halk 1 mSv/yıl) ve RKS. |
| **LINAC Kalite Kontrol (QA)** | **AAPM TG-142 / TG-100 & ESTRO Kılavuzları** | AAPM / ESTRO | Günlük output (±%3), lazer hizalama (±1–2 mm), kapı interlock, CBCT/EPID görüntüleme ve MLC testi. |
| **Mutlak Dozimetri & Rehber** | **IAEA TRS-398 / IAEA SSG-46** | IAEA | İyon odası kalibrasyonu, foton/elektron demet karakterizasyonu ve radyoterapi hasta güvenliği. |
| **Cihaz Güvenliği & R&V** | **IEC 60601-2-1 / ISO 13485** | IEC / ISO | Lineer hızlandırıcı (LINAC) elektriksel/mekanik güvenlik ve kayıt-doğrulama (R&V) veri bütünlüğü. |
| **Klinik Akreditasyon** | **SKS / TÜSKA / JCI** | Sağlık Bak. / TÜSKA | Çift kimlik doğrulama, tedavi öncesi time-out, düşme önleme ve hasta bilgilendirme kayıtları. |
| **Görüntüleme Veri Standardı** | **DICOM-RT (RT Plan, RT Struct, RT Dose)** | NEMA / DICOM | TPS (tedavi planlama sistemi) – R&V – IGRT cihazları arasında hatasız plan aktarımı. |
| **Acil Durum & ALARA** | **TYD (BLS) & ICRP 103** | SB / ICRP | Acil durdurma (Emergency Off) butonu, bunker kapı güvenliği ve brakiterapi kaynak takılma prosedürü. |
| **Veri Gizliliği & Etik** | **6698 Sayılı KVKK / Hasta Hakları Yön.** | KVKK / SB | Onkoloji tedavi kayıtları, CT simülasyon görüntüleri ve immobilizasyon mahremiyeti. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

Radyasyon onkolojisi klinikleri, medikal fizik destek ekipleri ve DGS hazırlığında dört temel eksen öne çıkar:

1. **Radyoterapi Fiziği ve Dozimetri (%30):** Foton/elektron etkileşimleri, yüzde derin doz (PDD), d_max (6 MV ≈ 1,5 cm, 18 MV ≈ 3,3 cm), monitör birimi (MU), çıkış faktörü (OF) ve ters kare yasası.
2. **İmmobilizasyon, Simülasyon ve IGRT (%25):** Termoplastik maske, vakum yatak, izosentrik lazer kurulumu, 2D kV/MV ve 3D CBCT eşleştirme toleransları, nefes tutma (DIBH) teknikleri.
3. **Tedavi Teknikleri ve Brakiterapi (%25):** 3D-CRT, IMRT/VMAT, SRS/SBRT yüksek hassasiyetli doğrulama ve HDR brakiterapi güvenliği (alan monitörü ve kaynak doğrulaması).
4. **QA, Mevzuat ve Hasta Güvenliği (%20):** Günlük/sabah warm-up kontrolleri, TLD/OSL dozimetre takibi, gebelik sorgusu, cilt yan etkisi izlemi ve acil durdurma tatbikatı.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Küratif amaçlı bir tümör tedavisinde **toplam 60 Gy** doz, **30 fraksiyon** hâlinde (**fraksiyon başına d = 2,0 Gy**, günde 1 fraksiyon) uygulanacaktır.
- **(a)** Tümör dokusu için **α/β = 10 Gy** kabul edilerek **Biyolojik Etkin Doz (BED)** değerini hesaplayınız.
- **(b)** Basitleştirilmiş tek alan foton demetinde referans kalibrasyon `1,00 cGy/MU` (`D = 200 cGy`), hedef derinlikte **PDD = %80 (0,80)** ve alan çıkış faktörü **OF = 1,00** olarak verilmişse ışınlanması gereken **Monitör Birimini (MU)** hesaplayınız.

**Çözüm:**

**(a) Biyolojik Etkin Doz (`BED = n × d × (1 + d / (α/β))`):**
- `n × d = 30 × 2,0 = 60 Gy`
- `BED = 60 × (1 + 2,0 / 10) = 60 × 1,2 = 72,0 Gy₁₀`
- *(Aynı fiziksel doz geç yanıt veren normal dokuda `α/β = 3 Gy` için `BED = 60 × (1 + 2/3) = 100,0 Gy₃` verir; fraksiyonasyon bu farktan yararlanır.)*

**(b) Monitör Birimi (MU) Hesabı:**
- `MU = Doz (cGy) / (Kalibrasyon × OF × PDD)`
- `MU = 200 / (1,00 × 1,00 × 0,80) = 250 MU`

**Güvenlik Kontrolü:** Tedavi başlatılmadan önce ikinci bir kontrolle hasta kimliği, alan/enerji, MU değeri, aksesuar/bolus ve izosentrik lazer sapmaları (≤ 1–2 mm) R&V ekranında doğrulanır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **AAPM TG-142 Günlük QA Çizelgesi:** Output, enerji sabitliği, lazer, ODI, kapı interlock ve kamera/interkom test formu.
- [ ] **İmmobilizasyon ve Kurulum Kartı:** Baş-boyun, pelvis, meme/DIBH için örnek setup fotoğraf/şema ve tolerans tablosu.
- [ ] **DICOM-RT & R&V Kontrol Listesi:** Plan onayı, aksesuar eşleştirme ve tedavi öncesi time-out protokolü.
- [ ] **Kişisel Dozimetre & NDK Kayıt Dosyası:** Aylık/yıllık TLD/OSL özet çizelgesi ve alarm eşikleri.
- [ ] **Acil Durum & Brakiterapi Güvenlik Kartı:** Bunker kapısı, emergency-off butonları ve radiation area monitor adımları.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Radyoterapi Teknikeri | Günlük warm-up/QA, BT simülasyon desteği, setup ve IGRT çekimleri. |
| **Deneyimli (2–5 yıl)** | Kıdemli Radyoterapi Teknikeri | VMAT/SBRT/SRS hassas kurulumları, brakiterapi desteği ve öğrenci rehberliği. |
| **Sorumlu (5+ yıl)** | Klinik Sorumlu Tekniker | Cihaz randevu optimizasyonu, NDK/TÜSKA denetim hazırlığı ve kalite kültürü liderliği. |
| **DGS / İleri Kariyer** | Fizik / Hemşirelik / Sağlık Yönetimi | DGS ile lisans tamamlama; medikal fizik yüksek lisansı veya uygulama uzmanlığı. |

---

## 6. Öz Değerlendirme Soruları

1. **AAPM TG-142’ye göre standart bir LINAC’ta günlük photon/electron output sabitliği için kabul edilen genel tolerans sınırı nedir?**
   a) ±%1 · b) ±%3 · c) ±%10 · d) ±%15
2. **6 MV foton demetinin doku eşdeğeri ortamda maksimum doz derinliği (d_max) yaklaşık kaç cm’dir?**
   a) 0,5 cm · b) 1,5 cm · c) 5,0 cm · d) 10,0 cm
3. **NDK mevzuatına göre halk (radyasyonla doğrudan çalışmayan bireyler) için yıllık etkin doz sınırı kaç mSv’dir?**
   a) 1 mSv · b) 5 mSv · c) 20 mSv · d) 50 mSv
4. **Hızlandırıcı, planlama sistemi (TPS) ve doğrulama sistemi (R&V) arasında radyoterapi planlarının güvenli aktarım standardı hangisidir?**
   a) PDF/X-4 · b) DICOM-RT · c) GS1-128 · d) UBL-TR
5. **50 Gy toplam doz 25 fraksiyonda (d = 2,0 Gy) uygulandığında α/β = 10 Gy tümör dokusu için BED değeri kaç Gy₁₀’dur?**

**Yanıt Anahtarı:** 1-b · 2-b · 3-a · 4-b · 5- `BED = 50 × (1 + 2/10) = 60,0 Gy₁₀`.

---

## Kaynakça

- 7381 Sayılı *Nükleer Düzenleme Kanunu* ve NDK *Radyasyondan Korunma Yönetmeliği*.
- AAPM, *Task Group 142 Report: Quality assurance of medical accelerators*.
- IAEA, *TRS-398: Absorbed Dose Determination in External Beam Radiotherapy* ve *SSG-46*.
- ESTRO, *Core Curriculum and Quality Assurance Guidelines in Radiotherapy*.
- Khan, F. M. & Gibbons, J. P., *Khan's The Physics of Radiation Therapy*.
