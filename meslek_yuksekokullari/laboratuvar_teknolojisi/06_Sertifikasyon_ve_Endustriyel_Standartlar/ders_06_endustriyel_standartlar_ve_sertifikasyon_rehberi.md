[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Laboratuvar Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Laboratuvar Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Ölçüm belirsizliği bilinmeyen ve izlenebilirliği kurulmamış bir analiz sonucu, bilimsel bir veri değil yalnızca bir tahmindir.” — **Analitik Kalite İlkesi***

Bu modül, **Laboratuvar Teknolojisi** önlisans birikimini TÜRKAK/ISO 17025 akreditasyon gerekliliklerine, İyi Laboratuvar Uygulamaları’na (GLP), kimyasal güvenlik mevzuatına ve doğrulanabilir bir analitik kalite portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Deney/Kalibrasyon Akreditasyonu** | **TS EN ISO/IEC 17025:2017** | ISO / TÜRKAK | Laboratuvar yetkinliği, tarafsızlık, metot validasyonu, ölçüm belirsizliği ve metrolojik izlenebilirlik. |
| **İyi Laboratuvar Uygulamaları** | **OECD GLP / İLU Yönetmeliği** | OECD / ÇŞİDB / TİTCK | Klinik dışı güvenlik çalışmalarında ham veri bütünlüğü, SOP takibi ve arşivleme. |
| **Kimyasal Sınıflandırma** | **SEA Yönetmeliği (GHS/CLP) & KKDİK** | ÇŞİDB | Kimyasal etiketleme, piktogramlar, H/P ifadeleri ve 16 bölümlük Güvenlik Bilgi Formu (SDS/GBF). |
| **Kalite & Çevre Yönetimi** | **ISO 9001 / ISO 14001** | ISO / TSE | Doküman kontrolü, DÖF (CAPA), tehlikeli kimyasal/solvent atık ayrımı ve bertarafı. |
| **Referans Malzeme & Yeterlilik Testi** | **ISO 17034 / ISO/IEC 17043** | ISO / TÜRKAK | Sertifikalı referans madde (CRM) kullanımı ve laboratuvarlar arası karşılaştırma (PT/EQA). |
| **Laboratuvar İSG** | **6331 Sayılı Kanun / ISO 45001 / WHO Biosafety** | ÇSGB / WHO | Çeker ocak yüz hızı (≈ 0,4–0,5 m/s), göz duşu, kimyasal dökülme kiti ve KKE. |
| **Su ve Çevre Analizleri** | **TS EN ISO 5667 / EPA / Standard Methods** | ISO / EPA / APHA | Numune alma, koruma (asitlendirme/soğutma) ve saklama süresi kuralları. |
| **Mesleki Yeterlilik** | **MYK Kimya / Laboratuvar Analiz Elemanı** | MYK | Titrasyon, tartım, spektrofotometri ve numune hazırlama uygulamalı belgesi. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

TÜRKAK iç tetkik hazırlığı, endüstriyel Ar-Ge/kalite kontrol (ilaç, gıda, çevre, kimya) sınavları dört temel alana dayanır:

1. **Çözelti Hazırlama, Stokiyometri ve Tartım (%30):** Molarite, normalite, ppm/ppb, seyreltme (`C₁V₁ = C₂V₂`), analitik terazi okuma ve pipet/balon joje toleransları (Sınıf A).
2. **Enstrümantal Analiz ve Kalibrasyon (%25):** pH metre çok noktalı kalibrasyon (pH 4–7–10), UV-Vis Beer-Lambert yasası (`A = ε·b·c`), GC/HPLC ve AAS temel prensipleri.
3. **Kalite Güvence ve ISO 17025 (%25):** Kör (blank) analizi, spike/geri kazanım (%Recovery), bağıl standart sapma (%RSD), kalibrasyon eğrisi (`R² ≥ 0,995`) ve veri bütünlüğü (ALCOA+).
4. **Güvenlik, Numune Kabulü ve Atık Yönetimi (%20):** Halojenli/halojensiz organik solvent ayrımı, asit üzerine su dökmeme kuralı, SDS ve soğuk zincir takibi.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Bir çevre laboratuvarında nitrat (NO₃⁻) analizi öncesi iki işlem gerçekleştirilecektir:
- **(a) Stok Seyreltme:** **1.000 mg/L (ppm)** sertifikalı NO₃⁻ stok çözeltisinden **250 mL** hacminde **20 mg/L** çalışma standardı hazırlanacaktır. Alınması gereken stok hacmini hesaplayınız.
- **(b) Metot Doğrulama (Geri Kazanım & Kesinlik):** Gerçek numunenin başlangıç konsantrasyonu `C_0 = 2,00 mg/L`’dir. Numuneye `C_eklenen = 10,00 mg/L` standart eklenmiş (spike) ve 4 tekrarlı ölçümde `11,85`, `12,10`, `11,70` ve `11,95 mg/L` bulunmuştur (örnek standart sapma `s = 0,17 mg/L`). Geri kazanım yüzdesini ve %RSD değerini hesaplayıp kabul ölçütleriyle (`%85–115` geri kazanım, `%RSD ≤ 5`) karşılaştırınız.

**Çözüm:**

**(a) Seyreltme Hesabı (`C₁ × V₁ = C₂ × V₂`):**
- `1.000 × V₁ = 20 × 250`
- `V₁ = 5.000 / 1.000 = 5,00 mL`
- Sınıf A 5,00 mL pipet ile alınan stok, 250 mL balon jojeye aktarılır ve işaret çizgisine kadar saf su ile tamamlanır.

**(b) Geri Kazanım (%Recovery) ve Tekrarlanabilirlik (%RSD):**
- Ortalama ölçülen değer: `x̄ = (11,85 + 12,10 + 11,70 + 11,95) / 4 = 47,60 / 4 = 11,90 mg/L`
- `%Recovery = ((x̄ − C_0) / C_eklenen) × 100 = ((11,90 − 2,00) / 10,00) × 100 = %99,0` → **Uygun (%85–115).**
- `%RSD = (s / x̄) × 100 = (0,17 / 11,90) × 100 = %1,43` → **Uygun (≤ %5).**

**Kayıt Notu:** Tüm tartım ve hacim değerleri silinmez kalemle/LIMS üzerinde zaman damgalı ve imzalı (ALCOA+) kaydedilir; CRM lot numarası ve son kullanma tarihi eklenir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **SOP (Standart Çalışma Prosedürü) Örneği:** pH metre kalibrasyonu veya UV-Vis ölçümü için adım adım prosedür.
- [ ] **Kalibrasyon & Kontrol Kartı (Shewhart):** Excel/Calc üzerinde x̄ ± 2s (uyarı) ve x̄ ± 3s (eylem) limit grafiği.
- [ ] **Çözelti Hazırlama Hesap Defteri:** Molarite, % kütle/hacim ve seri seyreltme örnekleri (10 çözüm).
- [ ] **Atık & SDS Envanter Tablosu:** Laboratuvarda sık kullanılan 10 kimyasalın GHS piktogramı ve depolama uyumu.
- [ ] **Uygunsuzluk / CAPA Formu:** Kalibrasyon dışı bir cihaz için kök neden ve düzeltici faaliyet örneği.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Laboratuvar Teknikeri / Analist | Numune kabulü, çözelti hazırlama, temel yaş kimya ve cihaz ön kontrolü. |
| **Deneyimli (2–5 yıl)** | Kıdemli Analist / QC Teknikeri | GC/HPLC/ICP/UV-Vis rutin analizleri, QC kontrol kartı ve ISO 17025 kayıtları. |
| **Lider (5+ yıl)** | Laboratuvar Şefi / Kalite Yöneticisi Yardımcısı | Metot validasyonu, TÜRKAK denetim hazırlığı, PT yönetimi ve cihaz satın alma. |
| **DGS / İleri Kariyer** | Kimya / Biyoloji / Gıda Müh. / Moleküler Biyoloji | DGS ile lisans tamamlama; ISO 17025 baş tetkikçiliği veya GLP çalışma yöneticiliği. |

---

## 6. Öz Değerlendirme Soruları

1. **Deney ve kalibrasyon laboratuvarlarının teknik yeterliliğini uluslararası düzeyde belgeleyen temel standart hangisidir?**
   a) ISO 17025 · b) ISO 12647 · c) ISO 28000 · d) TS 500
2. **Bir laboratuvarda veri bütünlüğünü ifade eden ALCOA+ ilkelerinde “C” (Contemporaneous) ne anlama gelir?**
   a) Hesaplanmış · b) Eşzamanlı (işlem anında) kaydedilmiş · c) Gizli · d) Sıkıştırılmış
3. **10 mg/L’lik stoktan 100 mL’lik balon jojede 0,5 mg/L’lik standart hazırlamak için kaç mL stok alınmalıdır?**
   a) 0,5 mL · b) 2,5 mL · c) 5,0 mL · d) 10,0 mL
4. **Klorlu/halojenli organik solvent atıklarının halojensiz solventlerle karıştırılmamasının temel nedeni nedir?**
   a) Renginin değişmesi · b) Bertaraf/yakma maliyetinin ve toksik dioksin riskinin artması · c) Hacmin küçülmesi · d) pH’ın düşmesi
5. **UV-Vis spektrofotometride 1,0 cm ışık yolu ve ε = 500 L/(mol·cm) olan bir maddenin absorbansı A = 0,25 ölçülmüştür. Derişimi (mol/L) kaçtır?**

**Yanıt Anahtarı:** 1-a · 2-b · 3-c (`10 × V₁ = 0,5 × 100 → 5,0 mL`) · 4-b · 5- `c = A / (ε·b) = 0,25 / (500 × 1) = 0,0005 mol/L (5×10⁻⁴ M)`.

---

## Kaynakça

- TSE, *TS EN ISO/IEC 17025: Deney ve Kalibrasyon Laboratuvarlarının Yeterliliği İçin Genel Şartlar*.
- OECD, *Principles on Good Laboratory Practice (GLP)*.
- ÇŞİDB, *Maddelerin ve Karışımların Sınıflandırılması, Etiketlenmesi ve Ambalajlanması (SEA) Yönetmeliği*.
- TÜRKAK, *Ölçüm Belirsizliği ve Metrolojik İzlenebilirlik Rehberleri*.
- Skoog, D. A. vd., *Analitik Kimyanın Temelleri*.
