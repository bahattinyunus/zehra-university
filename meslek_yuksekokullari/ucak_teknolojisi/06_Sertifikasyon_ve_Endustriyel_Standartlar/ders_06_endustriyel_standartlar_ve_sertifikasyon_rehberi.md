[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Uçak Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Uçak Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Uçak Teknolojisi** ön lisans birikimini hava aracı bakım teknisyenliği (B1/B2/A lisansı), yetkilendirilmiş bakım kuruluşları (Part-145), sürekli uçuşa elverişlilik (Part-CAMO), havacılık kalite sistemleri (AS9100/AS9110) ve insan faktörleri standartlarına dönüştürür. Sivil havacılık bakımında hiçbir parça veya işlem belgesiz, kalibrasyonsuz ya da yetkisiz onaylanamaz; **CRS (Certificate of Release to Service)** imzası, doğrudan uçuş emniyetinin hukuki ve teknik teminatıdır.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Bakım Teknisyeni Lisansı** | **EASA Part-66 / SHY-66 (Kat. A, B1.1, B1.2, B2, C)** | EASA / SHGM | 13 temel modül sınavı, tip eğitimi ve onaylı bakım deneyimi (AML); 5 yılda bir yenileme ve güncellik şartı. |
| **Bakım Kuruluşu Onayı** | **EASA Part-145 / SHY-145** | EASA / SHGM | Hat/üs bakımı, kalibre edilmiş alet kontrolü, CRS (bakım çıkış sertifikası) yetkisi ve iç kalite denetimi. |
| **Bakım Eğitim Onayı** | **EASA Part-147 / SHY-147** | EASA / SHGM | Tanınmış temel eğitim ve tip eğitimi kuruluşları; mezuniyette gerekli temel deneyim süresinin kısaltılması. |
| **Havacılık Kalite Sistemi** | **AS9100D / AS9110C / ISO 9001** | IAQG / SAE | Havacılık üretim (AS9100) ve bakım-onarım-revizyon/MRO (AS9110) için sıfır hata ve izlenebilirlik standardı. |
| **Bakım Dokümantasyonu** | **ATA 100 / iSpec 2200 / S1000D** | A4A / ASD | AMM, IPC, SRM, WDM, MEL/CDL ve SB/AD (Uçuşa Elverişlilik Direktifi) kodlama ve revizyon okuma disiplini. |
| **Emniyet & İnsan Faktörleri** | **SHT-SMS / Part-145 Human Factors (Dirty Dozen)** | ICAO / SHGM | Yorgunluk, dikkat dağınıklığı, baskı, iletişim eksikliği ve norm dışılık kaynaklı bakım hatalarını önleme (2 yıl). |
| **Tahribatsız Muayene (NDT)** | **EN 4179 / NAS 410 (ET, UT, MT, PT, RT)** | CEN / AIA | Gövde, kanat kökü ve iniş takımlarında yorulma çatlaklarının tespiti için havacılık özel NDT onayı. |
| **ESD, FOD & İSG** | **ANSI/ESD S20.20 / FOD Önleme / 6331 Sayılı Kanun** | ESD Assoc. / ÇSGB | Aviyonik kartlarda elektrostatik deşarj koruması, alet gölge panosu (shadow board), yakıt tankı güvenliği ve LOTO. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **SHY/Part-66 Temel Modüller (%30):** Matematik/Fizik (M1–M2), Elektrik/Elektronik (M3–M4), Dijital/Malzeme-Donanım (M5–M6), Bakım Uygulamaları (M7 — emniyet teli, perçinleme, torklama, boru/kablo tesisatı).
2. **Hava Aracı Sistemleri ve Dokümantasyon (%30):** Aerodinamik/Yapı (M11), Gaz Türbinli Motorlar (M15), Pervane (M17), ATA bölüm numaraları (ör. 24 Elektrik, 27 Uçuş Kumanda, 29 Hidrolik, 32 İniş Takımı, 49 APU) ve MEL/AD uygulama kuralları.
3. **Havacılık Mevzuatı (M10) ve Emniyet (%20):** SHY-145, SHY-66, Part-CAMO, CRS imza kuralları, bağımsız muayene (dual inspection) gerektiren kritik görevler ve FOD kontrolü.
4. **İnsan Faktörleri (M9) ve Teknik İngilizce (%20):** "Dirty Dozen" (12 insan hatası faktörü), SHELL modeli, vardiya devir teslim (handover) protokolü ve AMM okuma yeterliliği.

---

## 3. Çözümlü Uygulamalı Vaka: Tork Anahtarı Uzatma Aparatı (Adapter) Düzeltme Hesabı

**Senaryo:** Bir teknisyen, AMM’de **$T_{\text{hedef}} = 60\text{ N}\cdot\text{m}$** sıkma torku belirtilen bir motor bağlantı civatasını ulaşılması güç bir bölgede uzatma aparatı (crowfoot adapter) ile sıkmaktadır.
- **Veri:** Kullanılan kalibre edilmiş tork anahtarının etkili kol uzunluğu (tutma noktası merkezinden kare sürücü merkezine) $L_1 = 300\text{ mm}$’dir. Takılan düz uzatma aparatının uzunluğu (kare sürücü merkezinden civata merkezine) $L_2 = 60\text{ mm}$ olup anahtarla **aynı doğrultuda ($0^\circ$ açı)** kullanılmaktadır.

**Çözüm:**
1. **Tork Ayar Değeri ($T_{\text{ayar}}$):**
   Aynı doğrultuda uzatma takıldığında kol uzadığı için tork anahtarına girilmesi gereken ayar değeri **daha düşük** olmalıdır:
   $$T_{\text{ayar}} = T_{\text{hedef}} \times \frac{L_1}{L_1 + L_2} = 60 \times \frac{300}{300 + 60} = 60 \times \frac{300}{360} = 50\text{ N}\cdot\text{m}$$
2. **Kontrol ve Doğrulama:**
   Eğer teknisyen düzeltme yapmadan anahtarı doğrudan $60\text{ N}\cdot\text{m}$’ye ayarlasaydı civataya uygulanan gerçek tork $60 \times \frac{360}{300} = 72\text{ N}\cdot\text{m}$ (+%20 aşırı tork) olacak ve civata akma/kesilme riski doğacaktı.
   (Not: Uzatma aparatı anahtara tam **$90^\circ$ dik** takılırsa kol boyu değişmeyeceği için $T_{\text{ayar}} = T_{\text{hedef}} = 60\text{ N}\cdot\text{m}$ olur.)

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **SHY-66 Modül & Sınav Takip Çizelgesi:** Geçilen/hedeflenen 13 modülün yüzdesel başarı (`%75` geçme eşiği) ve tarih tablosu.
- [ ] **ATA 100 / iSpec 2200 Hızlı Başvuru Kartı:** En kritik 25 ATA sistem kodunu ve AMM/IPC/SRM görev akışını özetleyen rehber.
- [ ] **Bakım Uygulamaları (M7) Fotoğraflı Kayıt Dosyası:** Çift telli emniyet teli (safety wire — inç başına 6–8 büküm), perçin, kablo demetleme ve krimp kontrol örnekleri.
- [ ] **Tork & Kalibrasyon Hesap Şablonu:** $0^\circ$ uzatmalı ve $90^\circ$ açılı adaptör formülleri ile cihaz geçerlilik tarihi takibi.
- [ ] **Vardiya Devir & Dual Inspection Kontrol Listesi:** Uçuş kumanda/motor gibi kritik işler için bağımsız ikinci kontrol formu.

---

## 5. Uçak Teknolojisi Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Bakım Destek Personeli / Kat. A Adayı | Periyodik yağlama, görsel kontrol, alet envanteri, task card uygulama desteği. |
| **Deneyimli (2–5 yıl)** | SHY/EASA Part-66 B1 veya B2 Teknisyen | Tip onaylı CRS imzalama, arıza giderme (troubleshooting), motor/aviyonik değişimi. |
| **Lider (5+ yıl)** | Kat. C / Baş Teknisyen / Hangar Şefi / Kalite Denetçisi | Üs bakımı (C/D check) çıkış onayı, Part-145 denetimi, SMS ve AD/SB takibi. |
| **DGS / İleri Kariyer** | Uçak / Havacılık-Uzay Mühendisi / CAMO Uzmanı | DGS ile mühendisliğe geçiş; sürekli uçuşa elverişlilik ve yapısal modifikasyon liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. **EASA/SHY Part-66** lisansındaki **Kategori A, B1 ve B2** yetki kapsamlarını birer somut bakım görevi örneğiyle karşılaştırınız.
2. **Part-145** bakım ortamında **CRS (Certificate of Release to Service)** belgesi neden imzalanır ve imzadan önce **kalibrasyon tarihi geçmiş bir tork anahtarı** fark edilirse ne yapılmalıdır?
3. **Human Factors "Dirty Dozen"** içinden bakım hatalarına en sık yol açan üç faktörü ve bunlara karşı kullanılan birer bariyeri yazınız.
4. Etkili kol uzunluğu $250\text{ mm}$ olan bir tork anahtarına $0^\circ$ doğrultuda $50\text{ mm}$’lik uzatma aparatı takılmıştır. Civatada **$90\text{ N}\cdot\text{m}$** tork elde etmek için anahtar kaça ayarlanmalıdır?
5. Bir bakım görevinde **MEL (Minimum Equipment List)** ile **AD (Airworthiness Directive)** arasındaki öncelik ve zorunluluk farkını açıklayınız.

---

## Kaynakça

- T.C. Sivil Havacılık Genel Müdürlüğü (SHGM). *SHY-66 Hava Aracı Bakım Personeli Lisans Yönetmeliği*, *SHY-145 Onaylı Bakım Kuruluşları* ve *SHT-SMS*.
- EASA. *Easy Access Rules for Continuing Airworthiness (Regulation (EU) No 1321/2014 — Annex I, II, III, IV)*.
- IAQG / SAE International. *AS9100D* ve *AS9110C: Quality Management Systems — Requirements for Aviation Maintenance Organizations*.
- CEN. *EN 4179 / NAS 410: Aerospace Series — Qualification and Approval of Personnel for Non-Destructive Testing*.
- ICAO. *Doc 9824: Human Factors Guidelines for Aircraft Maintenance Manual*.
