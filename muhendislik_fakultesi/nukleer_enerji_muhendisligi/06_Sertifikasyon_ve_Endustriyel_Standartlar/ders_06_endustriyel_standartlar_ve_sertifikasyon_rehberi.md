[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Nükleer Enerji Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Nükleer Enerji Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Nükleer mühendislikte emniyet, sonradan eklenen bir katman değil; fiziğin ve tasarım kültürünün birinci ilkesidir.” — **IAEA Güvenlik Kültürü İlkesi***

Bu modül, **Nükleer Enerji Mühendisliği** eğitimini uluslararası nükleer güvenlik ilkelerine (IAEA), ulusal lisanslama mevzuatına (NDK), basınçlı kap ve kalite kodlarına (ASME Section III, NQA-1), radyasyondan korunma kurallarına (ICRP/ALARA) ve küresel uzmanlık sertifikasyonlarına dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Nükleer güç santrallerinde (NGS), küçük modüler reaktörlerde (SMR), radyoizotop tesislerinde ve hızlandırıcılarda "Derinlemesine Savunma" (Defence-in-Depth) felsefesi katı uluslararası ve ulusal düzenlemelerle denetlenir.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Nükleer Düzenleme** | **7381 Sayılı Nükleer Düzenleme Kanunu & NDK Yönetmelikleri** | NDK (Türkiye) | Yer seçimi, inşaat, işletme, atık yönetimi ve radyasyondan korunma lisanslaması. |
| **Uluslararası Güvenlik Çerçevesi** | **IAEA Safety Standards (SF-1, SSR-2/1, SSR-2/2, GSR Part 3)** | IAEA | Derinlemesine savunma, tasarım güvenliği, işletme emniyeti ve doz sınırları. |
| **Nükleer Basınçlı Bileşenler** | **ASME Boiler & Pressure Vessel Code — Section III (N-Stamp)** | ASME | Sınıf 1, 2 ve 3 reaktör basınç kabı, buhar üreteci ve borulama tasarımı. |
| **Nükleer Kalite Güvencesi** | **ASME NQA-1 / IAEA GSR Part 2 / ISO 19443** | ASME / IAEA / ISO | Nükleer tedarik zincirinde izlenebilirlik, güvenlik kültürü ve kayıt yönetimi. |
| **Radyasyondan Korunma İlkeleri** | **ICRP 103 / Radyasyondan Korunma Sorumlusu (RKS)** | ICRP / NDK | Gerekçelendirme, ALARA optimizasyonu ve mesleki/halk doz limitleri. |
| **Nükleer I&C ve Emniyet Yazılımı** | **IEC 61513 / IEC 60880 / IEEE 603** | IEC / IEEE | Reaktör koruma sistemi (RPS) enstrümantasyonu, kontrolü ve Kategori A yazılım doğrulaması. |
| **Olasılıksal Güvenlik Analizi** | **ASME/ANS RA-S (PRA Standardı) / IAEA SSG-3** | ASME / ANS / IAEA | Seviye 1–3 PSA/PRA ile çekirdek erime sıklığı (CDF) ve büyük erken salım (LERF) hesabı. |
| **Nükleer Yakıt Taşıma & Atık** | **IAEA SSR-6 / 10 CFR 71** | IAEA / US NRC | Kullanılmış yakıt ve radyoaktif maddelerin güvenli paketlenmesi ve taşınması. |
| **Profesyonel Yetkinlik** | **CHP (Certified Health Physicist) / Reaktör Operatör Lisansı** | ABHP / NDK–NRC | Radyasyon güvenliği uzmanlığı ve ana kontrol odası (MCR) operatör sertifikasyonu. |
| **Rus/Avrupa VVER & RCC-M** | **NP-001 (OPB-88/97) / RCC-M / KTA** | Rostekhnadzor / AFCEN / KTA | VVER-1200 (Akkuyu), EPR ve Batı Avrupa tasarımlarında mekanik ve güvenlik kodları. |

---

## 2. Derinlemesine Savunma (Defence-in-Depth) ve Doz Limitleri

IAEA SSR-2/1 kapsamında radyolojik salımı engellemek için 5 bağımsız koruma katmanı uygulanır:
1. **Düzey 1:** Normal işletmeden sapmaların önlenmesi (sağlam tasarım, yüksek kalite, NQA-1 / ISO 19443).
2. **Düzey 2:** Beklenen işletme olaylarının kontrolü ve arızaların tespiti (kontrol sistemleri, gözetim).
3. **Düzey 3:** Tasarım temelli kazaların (DBA) kontrolü (acil soğutma — ECCS, reaktör koruma sistemi).
4. **Düzey 4:** Tasarım uzantısı/ağır kazaların yönetimi ve koruma kabının (containment) bütünlüğü.
5. **Düzey 5:** Dış acil durum planlaması ve radyolojik sonuçların azaltılması.

### ICRP 103 & Ulusal Temel Doz Limitleri Özeti

| Maruziyet Kategorisi | Efektif Doz Limiti | Ek Kısıt / Not |
| :--- | :---: | :--- |
| **Mesleki (Radyasyon Görevlisi)** | Ardışık 5 yıl ortalaması **20 mSv/yıl** | Tek bir yılda en fazla **50 mSv**; göz merceği 20 mSv/yıl (5 yıl ort.) |
| **Toplum (Halk)** | **1 mSv/yıl** | İstisnai koşullarda 5 yıl ortalaması 1 mSv'i aşmamak kaydıyla |
| **Örnek Güvenlik Hedefi (Yeni NGS)** | `CDF < 10⁻⁵ /reaktör-yıl` | `LERF < 10⁻⁶ /reaktör-yıl` (tipik modern Gen III+ hedefi) |

---

## 3. Çözümlü Mühendislik Vakası: ALARA ve Gama Radyasyonu Zırhlama Hesabı

**Senaryo:** Bakım alanında noktasal bir `Co-60` kaynağı (`E_γ ≈ 1,25 MeV` ortalama) çalışılan konumda zırhsız olarak `Ḋ_0 = 8,0 mSv/saat` doz hızı oluşturmaktadır. Çalışanın bu bölgede yıllık `40 saat` bakım yapması planlanmakta ve ALARA tasarım hedefi olarak bu işten alınacak yıllık efektif dozun `D_hedef ≤ 2,0 mSv` ile sınırlandırılması istenmektedir. Kurşun (Pb) için `1,25 MeV` enerjide yaklaşık yarı değer kalınlığı `HVL = 1,20 cm` ve birikme faktörünün (buildup) etkisiyle güvenli ön tasarım marjı olarak `+2 cm` ek pay (veya doğrudan yaklaşık `B` düzeltmeli değerlendirme) uygulanacaktır.

**Çözüm ve Radyasyon Korunma Değerlendirmesi:**

1. **İzin Verilen Maksimum Doz Hızı (`Ḋ_izin`):**
   - `Ḋ_izin = D_hedef / t = 2,0 mSv / 40 saat = 0,05 mSv/saat` (`50 µSv/saat`)
2. **Gerekli Zayıflatma Faktörü (`AF`):**
   - `AF = Ḋ_0 / Ḋ_izin = 8,0 / 0,05 = 160`
3. **Gerekli Yarı Değer Kalınlığı Sayısı (`n`):**
   - `2^n = 160` → `n = log₂(160) = ln(160) / ln(2) = 5,075 / 0,693 = 7,32` yarı değer kalınlığı
4. **Temel Kurşun Zırh Kalınlığı (`x_0`):**
   - `x_0 = n × HVL = 7,32 × 1,20 cm = 8,79 cm`
   - Birikme (buildup) ve mühendislik toleransı dahil edilince: **`x_tasarım ≈ 10,8 cm` (pratik seçim: `11 cm` kurşun)**.
5. **Doğrulama (MCNP / Geant4):** `11 cm` dar demet karşılığı `2^(11/1,2) ≈ 575` kat azaltım sağlar; geniş demet birikme faktörü (`B ≈ 2,5–3,0`) dikkate alındığında etkin azaltım yaklaşık `190–230` kat olur ve hedef `AF = 160` güvenle aşılır. Nihai onay öncesinde birikme faktörü tam **MCNP** veya **MicroShield** simülasyonuyla doğrulanmalı ve görev alanına dozimetre + zaman/mesafe kontrolü eklenmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **Nötronik & Termohidrolik Analiz Dosyası:** OpenMC/Serpent/MCNP reaktivite/k_eff hesabı veya RELAP5/TRACE geçiş analizi.
- [ ] **Zırhlama ve ALARA Hesap Raporu:** Gama/nötron doz hızı haritası, HVL/TVL ve buildup doğrulaması.
- [ ] **Basit Seviye-1 PSA / Olay Ağacı (Event Tree):** Bir LOCA veya güç kaybı (SBO) senaryosu için hata ağacı ve CDF kestirimi.
- [ ] **ISO 19443 / NQA-1 Kalite Uyum Özeti:** Tasarım doğrulama, uygunsuzluk raporu (NCR) ve izlenebilirlik matrisi örneği.

### Nükleer Enerji Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Nükleer Analiz / Radyasyon Korunma / Devreye Alma Müh. | Dozimetri, nötronik/termohidrolik modelleme ve kalite dokümantasyonu. |
| **Kıdemli (L5)** | Senior Safety / Licensing / Reactor Physicist | NDK lisans dosyası (SAR), PSA analizi, yakıt yükleme ve RKS sorumluluğu. |
| **Kurmay (L6)** | Nuclear Safety Lead / Chief Licensing Engineer | Derinlemesine savunma denetimi, ASME/ISO 19443 uyumu ve otorite müzakereleri. |
| **Başmimar (L7+)** | Principal Reactor Architect / Başdanışman | SMR/Gen IV reaktör tasarımı, yakıt çevrimi ve ulusal nükleer güvenlik politikası. |

---

## 5. Öz-Değerlendirme Soruları

1. Bir nükleer santralde "güvenlik kültürü" kavramı neden yalnızca teknik prosedürlerden ibaret değildir; IAEA GSR Part 2 bu kültürü nasıl ölçer ve yönetir?
2. Geniş demet (broad-beam) gama zırhlama hesabında birikme faktörünün (`B` — buildup factor) ihmal edilmesi doz hızı kestirimini hangi yönde saptırır?
3. ISO 19443 standardı, standart ISO 9001 kalite yönetim sistemine nükleer tedarik zinciri özelinde hangi kritik şartları ekler (ITNS kavramı dahil)?
4. Olasılıksal Güvenlik Analizinde (PSA) Seviye 1, Seviye 2 ve Seviye 3 analizleri sırasıyla hangi çıktıları üretir?
5. Havacılık yazılımlarındaki DO-178C ile nükleer santral reaktör koruma yazılımlarındaki IEC 60880 arasındaki benzerlik ve ortak doğrulama ilkeleri nelerdir?

---

## Kaynakça

- **T.C. Nükleer Düzenleme Kurumu (NDK).** *7381 Sayılı Nükleer Düzenleme Kanunu* ve ikincil güvenlik/lisanslama yönetmelikleri.
- **IAEA.** *Safety Standards Series: SF-1, SSR-2/1 (Tasarım), GSR Part 2 (Yönetim Sistemi), GSR Part 3 (Radyasyondan Korunma)*.
- **ICRP.** *Publication 103: The 2007 Recommendations of the International Commission on Radiological Protection*.
- **ASME.** *Boiler and Pressure Vessel Code, Section III* ve *ASME NQA-1: Quality Assurance Requirements for Nuclear Facility Applications*.
- **ISO.** *ISO 19443: Quality management systems — Specific requirements for the application of ISO 9001 by organizations in the supply chain of the nuclear energy sector*.
- **Lamarsh, J. R. & Baratta, A. J.** *Introduction to Nuclear Engineering*. Pearson.
