[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Nükleer Tıp Teknikleri: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Nükleer Tıp Teknikleri · Kademe 06 Ders ve Uygulama Modülü*

> *“Nükleer tıpta güvenli teşhis, her radyofarmasötik dozun doğru zamanda, doğru zırhlama altında ve ALARA ilkesinden taviz vermeden uygulanmasıyla mümkündür.” — **Radyasyon Güvenliği İlkesi***

Bu modül, **Nükleer Tıp Teknikleri** önlisans birikimini Nükleer Düzenleme Kurumu (NDK) mevzuatına, ICRP/IAEA radyasyondan korunma ilkelerine, SPECT/PET-BT kalite kontrol protokollerine ve doğrulanabilir bir klinik portfolyoya dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Radyasyon Mevzuatı** | **7381 Sayılı Nükleer Düzenleme Kanunu & Radyasyondan Korunma Yön.** | NDK | Lisanslama, denetimli/gözetimli alanlar, yıllık doz sınırları (görevli: 20 mSv/yıl ort., halk: 1 mSv/yıl). |
| **Radyasyon Korunma İlkesi** | **ALARA & ICRP 103** | ICRP / IAEA | Gerekçelendirme, optimizasyon (Zaman–Mesafe–Zırhlama) ve doz sınırlaması. |
| **Uluslararası Klinik Rehberler** | **IAEA SSG-46 / EANM & SNMMI Kılavuzları** | IAEA / EANM | SPECT/CT ve PET/CT çekim protokolleri, hasta hazırlığı ve tanısal referans düzeyleri (DRL). |
| **Cihaz Kalite Kontrolü** | **NEMA NU 1 / NU 2 & IEC 60601** | NEMA / IEC | Gama kamera (üniformite, rezolüsyon, COR), PET/CT ve doz kalibratörü doğruluk/lineerlik testleri. |
| **Radyoaktif Atık & Taşıma** | **Radyoaktif Atık Yönetimi / ADR Sınıf 7** | NDK / UAB | Yarı ömre göre bekletme/bozunma (decay-in-storage), yüzey kontaminasyon ve paketleme (TI). |
| **Sağlıkta Kalite & Akreditasyon** | **SKS / TÜSKA / JCI** | Sağlık Bak. / TÜSKA | Sıcak oda güvenliği, radyofarmasötik kalite kontrol, el/ayakkabı monitörizasyonu ve hasta kimlik doğrulama. |
| **Temel Yaşam Desteği** | **TYD (BLS) & Radyoaktif Dökülme Prosedürü** | SB / NDK | Çekim/enjeksiyon sırasında acil müdahale ve kontaminasyon dekontaminasyon tatbikatı. |
| **Veri & Gizlilik** | **6698 Sayılı KVKK / DICOM & PACS** | KVKK / SB | Tıbbi görüntülerin güvenli arşivlenmesi, anonimleştirme ve hasta hakları uyumu. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

NDK radyasyondan korunma eğitim değerlendirmeleri, hastane alımları ve klinik yeterlik sınavlarında dört temel eksen öne çıkar:

1. **Radyasyon Fiziği ve Dozimetri (%30):** Yarı ömür (T₁/₂), aktivite birimleri (Bq/mCi), zırhlama (HVL/TVL, kurşun/tungsten), ters kare yasası ve kişisel dozimetre (TLD/OSL) takibi.
2. **Radyofarmasi ve Sıcak Oda Uygulamaları (%25):** Mo-99/Tc-99m jeneratör sağımı, F-18 FDG enjeksiyon güvenliği, doz kalibratörü günlük konstansi kontrolü ve kontaminasyon taraması (Geiger-Müller).
3. **Görüntüleme Cihazları ve Kalite Kontrol (%25):** Gama kamera kolimatör seçimi (LEHR/HEGP), SPECT/PET-CT rekonstrüksiyon, günlük üniformite ve aylık/yıllık test kayıtları.
4. **Mevzuat, Hasta Güvenliği ve Atık (%20):** Denetimli alan uyarı işaretleri, hamile/emziren hasta sorgulaması, enjeksiyon sonrası talimatlar ve dökülme kiti müdahalesi.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Sıcak odada **Tc-99m** (`T₁/₂ = 6,0 saat`) içeren bir şırınganın saat **08:00**’de ölçülen aktivitesi **740 MBq (20 mCi)**’dir.
- **(a)** Hasta çekimi ertelendiğinde saat **20:00**’de (12 saat sonra) şırıngada kalan aktiviteyi hesaplayınız.
- **(b)** Enjekte edilmiş bir hastanın **1,0 m** mesafesinde ölçülen doz hızı **40 µSv/saat** ise **2,0 m** mesafedeki doz hızını Ters Kare Yasası ile bulunuz.

**Çözüm:**

**(a) Radyoaktif Bozunma Hesabı (`A(t) = A₀ × (1/2)^(t / T₁/₂)`):**
- Geçen süre: `t = 20:00 − 08:00 = 12 saat` → `n = 12 / 6 = 2 yarı ömür`.
- Kalan aktivite:
  - `A(12) = 740 MBq × (1/2)² = 740 / 4 = 185 MBq` (`5 mCi`).
- Klinik karar: Eğer protokol 740 MBq gerektiriyorsa bu şırınga artık yetersizdir; yeniden doz kalibrasyonu/sağım planlanır.

**(b) Ters Kare Yasası (`I₁ × d₁² = I₂ × d₂²`):**
- `I₂ = I₁ × (d₁ / d₂)² = 40 × (1 / 2)² = 40 / 4 = 10 µSv/saat`
- **ALARA Yorumu:** Kaynakla mesafeyi yalnızca 2 katına çıkarmak radyasyon doz hızını **4 kat azaltır**; ayrıca kurşun/tungsten şırınga kalkanı ve kısa bekleme süresi ile personel dozu en aza indirilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Günlük Doz Kalibratörü & Gama Kamera QC Defteri:** Konstansi, background, üniformite ve kalibrasyon tarih çizelgesi.
- [ ] **Radyasyon Doz Takip Tablosu:** Kişisel TLD/OSL aylık/yıllık kümülatif doz özeti ve 20 mSv karşılaştırması.
- [ ] **Radyoaktif Dökülme Müdahale Kartı (SOP):** Alan kapatma, KKE, dekontaminasyon ve RKS/NDK bildirim adımları.
- [ ] **Tc-99m & F-18 Decay Çizelgesi:** Enjeksiyon saatine göre kalan aktivite ve hacim düzeltme şablonu.
- [ ] **Çekim Öncesi Hasta Güvenlik Listesi:** Kimlik, gebelik/laktasyon, kan şekeri (PET-BT < 150–200 mg/dL) ve kontrast sorgusu.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Nükleer Tıp Teknikeri | Hasta hazırlığı, sıcak oda doz çekimi, gama kamera/PET-BT çekimi ve QC kaydı. |
| **Deneyimli (2–5 yıl)** | Kıdemli Nükleer Tıp Teknikeri | Mo-99/Tc-99m sağım, kalite kontrol testleri, yeni cihaz kurulum ve PACS/DICOM akışı. |
| **Sorumlu (5+ yıl)** | Birim Sorumlu Teknikeri | Nöbet/randevu optimizasyonu, NDK denetim dosyası, atık takibi ve SKS koordinasyonu. |
| **DGS / İleri Kariyer** | Fizik / Sağlık Yönetimi / Hemşirelik Lisansı | DGS ile lisans tamamlama; radyofarmasi üretim tesisleri veya medikal uygulama uzmanlığı. |

---

## 6. Öz Değerlendirme Soruları

1. **NDK mevzuatına göre radyasyon görevlileri için ardışık 5 yılın ortalaması olmak üzere yıllık etkin doz sınırı kaç mSv’dir?**
   a) 1 mSv · b) 5 mSv · c) 20 mSv · d) 100 mSv
2. **ALARA ilkesinde dış radyasyondan korunmanın üç temel parametresi hangisidir?**
   a) Sıcaklık – Basınç – Nem · b) Zaman – Mesafe – Zırhlama · c) Akım – Gerilim – Direnç · d) Kütle – Hız – İvme
3. **Nükleer tıpta en yaygın kullanılan PET radyofarmasötiği F-18 FDG’nin yaklaşık yarı ömrü nedir?**
   a) 6 saat · b) 110 dakika · c) 8 gün · d) 30 yıl
4. **Radyoaktif kaynakla aradaki mesafe 3 katına çıkarıldığında doz hızı nasıl değişir?**
   a) 3 kat azalır · b) 6 kat azalır · c) 9 kat azalır · d) Değişmez
5. **Başlangıç aktivitesi 400 MBq olan ve yarı ömrü 6 saat olan Tc-99m’in 18 saat sonunda kalan aktivitesi kaç MBq’dir?**

**Yanıt Anahtarı:** 1-c · 2-b · 3-b · 4-c (`1/3² = 1/9`) · 5- 18 saat = 3 yarı ömür → `400 / 2³ = 400 / 8 = 50 MBq`.

---

## Kaynakça

- 7381 Sayılı *Nükleer Düzenleme Kanunu* ve NDK *Radyasyondan Korunma Yönetmeliği*.
- ICRP Publication 103, *The 2007 Recommendations of the International Commission on Radiological Protection*.
- IAEA, *Safety Guide SSG-46: Radiation Protection and Safety in Medical Uses of Ionizing Radiation*.
- EANM, *Procedure Guidelines for Nuclear Medicine (SPECT/PET-CT)*.
- NEMA *NU 1 / NU 2* Performans Ölçüm Standartları ve *6698 Sayılı KVKK*.
