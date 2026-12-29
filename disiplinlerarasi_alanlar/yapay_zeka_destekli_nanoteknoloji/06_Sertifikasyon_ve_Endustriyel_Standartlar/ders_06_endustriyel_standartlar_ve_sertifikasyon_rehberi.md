[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Yapay Zeka Destekli Nanoteknoloji: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Yapay Zeka Destekli Nanoteknoloji · Kademe 06 Ders ve Uygulama Modülü*

> *“Nanometre ölçeğinde tek bir atomik kusur makroskopik performansı belirler; yapay zeka keşfi hızlandırır, karakterizasyon standardı ise gerçeği tesciller.”*

Bu modül, **Yapay Zeka Destekli Nanoteknoloji** (makine öğrenmesi potansiyelleri/GNN ile malzeme keşfi, tersine nanopartikül tasarımı, otonom sentez laboratuvarları ve nano-toksikoloji değerlendirmesi) alanındaki yeterlilikleri küresel ISO/TC 229, OECD nanoteknoloji güvenliği, temiz oda ve yapay zeka yönetişim standartlarıyla birleştirir.

---

## 1. Küresel Nanoteknoloji ve Yapay Zeka Standartları Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Nanomalzeme Terminolojisi** | **ISO/TS 80004 Serisi (ISO/TC 229)** | ISO | Nanonesne, nanoplaka, nanopartikül ve nano-yapılı malzeme resmi tanımları. |
| **Karakterizasyon Protokolü** | **ISO/TS 19749 & ISO 22412 (DLS)** | ISO | SEM/TEM görüntüleme, dinamik ışık saçılımı (DLS) ve boyut dağılım ölçümü. |
| **Nano-Toksikoloji & Güvenlik** | **OECD Test Guidelines (TG 318, 412, 413)** | OECD | Nanomalzeme dağılımı, inhalasyon toksisitesi ve çevresel yazgı doğrulaması. |
| **Kimyasal Kayıt (AB)** | **REACH Annexes (AB 2018/1881 – Nanoforms)** | ECHA / AB | Nanoforların yüzey alanı, kaplama ve çözünürlük bazlı yasal kayıt zorunluluğu. |
| **Temiz Oda ve Fabrika** | **ISO 14644-1 (Class 1–9)** | ISO | Yarıiletken ve nano-fabrikasyon ortamlarında partikül sayısı sınırlandırması. |
| **İş Sağlığı ve Maruziyet** | **ISO/TS 12901 & NIOSH Nano REL** | ISO / NIOSH | Karbon nanotüp (CNT) ve $\text{TiO}_2$ için solunabilir maruziyet limitleri (1 $\mu\text{g/m}^3$ CNT). |
| **Laboratuvar & AI Veri** | **ISO/IEC 17025 · FAIR4ML · OPTIMADE** | ISO / Topluluk | Atomistik veri setleri, kristal yapı API'si ve ölçüm belirsizliği izlenebilirliği. |
| **AI Model Yönetişimi** | **ISO/IEC 42001 & EU AI Act** | ISO / AB | Ters tasarım modellerinde belirsizlik nicelleme ve kritik kullanım risk yönetimi. |

---

## 2. Sertifikasyon, Karakterizasyon ve AI Doğrulama Alanları

1. **Veri Kalitesi ve Atomistik Standardizasyon (%25):** DFT veri setlerinde (Materials Project, NOMAD, OQMD) fonksiyonel (PBE/HSE06) tutarlılığı, OPTIMADE sorgulanabilirliği ve veri sızıntısının (aynı kristal prototipinin eğitim/testte olması) önlenmesi.
2. **Fiziksel Karakterizasyon ve ISO Ölçüm Zinciri (%30):** XRD faz doğrulama, XPS kimyasal bağlanma, DLS hidrodinamik çap ile TEM çekirdek çapı karşılaştırması ve BET özgül yüzey alanı ölçümü.
3. **Nano-Güvenlik ve REACH/NIOSH Uyumu (%25):** Tasarımda güvenlik (*Safe-by-Design*), toz maruziyet kontrolü (HEPA/ULPA H14 filtrasyon, negatif basınçlı eldiven kabini) ve yaşam döngüsü değerlendirmesi (LCA).
4. **Yapay Zeka Belirsizliği ve Sentez Tekrarlanabilirliği (%20):** Aktif öğrenme (*active learning*) döngülerinde belirsizlik kalibrasyonu (topluluk/ensemble varyansı), otonom laboratuvarda sentezlenebilirlik skoru ve kör doğrulama.

---

## 3. Çözümlü Mühendislik Vakası: Nanopartikül Özgül Yüzey Alanı (SSA) ve NIOSH/REACH Maruziyet Değerlendirmesi

**Senaryo:** Yapay zeka destekli bir ters tasarım modeli, yüksek verimli kataliz için küresel $\text{TiO}_2$ nanopartikül çapını $d = 20\ \text{nm}$ olarak önermektedir. Anataz $\text{TiO}_2$ yoğunluğu $\rho = 3{,}90\ \text{g/cm}^3 = 3\,900\ \text{kg/m}^3$'tür. AB REACH nanoform kriterlerine göre **hacimce özgül yüzey alanı (VSSA)** $\ge 60\ \text{m}^2/\text{cm}^3$ olan katı maddeler özel nanoform değerlendirmesine tabidir. Ayrıca sentez odasında 8 saatlik solunabilir $\text{TiO}_2$ ölçümü $0{,}42\ \text{mg/m}^3$ çıkmıştır (NIOSH tavsiye edilen maruziyet limiti ultra-ince $\text{TiO}_2$ için $\text{REL} = 0{,}3\ \text{mg/m}^3$).

**Çözüm:**

1. **Küresel Nanopartikül İçin Teorik Özgül Yüzey Alanı (SSA ve VSSA):**
   $$\text{VSSA} = \frac{A_{\text{küre}}}{V_{\text{küre}}} = \frac{\pi d^2}{\frac{1}{6}\pi d^3} = \frac{6}{d} = \frac{6}{20 \times 10^{-9}\ \text{m}} = 3{,}0 \times 10^8\ \text{m}^{-1} = \mathbf{300\ \text{m}^2/\text{cm}^3}$$
   $$\text{SSA} = \frac{6}{\rho \cdot d} = \frac{3{,}0 \times 10^8\ \text{m}^{-1}}{3\,900\ \text{kg/m}^3} \approx 76\,923\ \text{m}^2/\text{kg} = \mathbf{76{,}9\ \text{m}^2/\text{g}}$$

2. **REACH / AB Nanoform Sınıflandırması:**
   - Hesaplanan $\text{VSSA} = 300\ \text{m}^2/\text{cm}^3$, AB eşiğini ($60\ \text{m}^2/\text{cm}^3$) **5 kat** aşmaktadır. Bu nedenle AI modeli tarafından önerilen yeni formülasyon doğrudan REACH nanoform karakterizasyonu, BET doğrulaması ve OECD TG 412/413 toksikoloji değerlendirmesi gerektirir.

3. **Maruziyet Oranı ve Kontrol Kararı:**
   $$\text{Maruziyet İndeksi} = \frac{0{,}42\ \text{mg/m}^3}{0{,}30\ \text{mg/m}^3} = \mathbf{1{,}40}\quad (\%40\ \text{limit aşımı})$$
   - **Mühendislik Aksiyonu:** ISO/TS 12901 kontrol hiyerarşisi uyarınca kuru toz aktarımı kapalı sisteme (eldiven kabini veya ıslak dispersiyon) alınmalı, yerel egzoz (HEPA H14) kurulmalı ve yeniden ölçüm $< 0{,}15\ \text{mg/m}^3$ (%50 eylem eşiği) altına indirilmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **FAIR & OPTIMADE Uyumlu Malzeme Veri Seti:** DFT parametreleri, kristal simetrisi ve belirsizlik etiketleriyle belgelenmiş depo.
- [ ] **GNN / ML Potansiyel Doğrulama Raporu:** DFT referansına karşı MAE/RMSE, dış-dağılım (OOD) testi ve sentezlenebilirlik analizi.
- [ ] **ISO/TS 80004 & BET/DLS/TEM Karakterizasyon Dosyası:** İki bağımsız yöntemle çap dağılımı ve VSSA hesabı.
- [ ] **Safe-by-Design Risk Kartı:** NIOSH/REACH maruziyet hesabı, bertaraf SOP'si ve kontrol bandı (*control banding*) seviyesi.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Hesaplamalı Malzeme / Nano Lab Uzm. | DFT/ML veri hazırlığı, DLS/SEM ölçümü ve temiz oda protokol uygulaması. |
| **Kıdemli (L5)** | Senior AI Materials / Nano Scientist | Aktif öğrenme boru hattı, otonom sentez optimizasyonu ve karakterizasyon doğrulama. |
| **Lider (L6)** | R&D Lead / Nano-Safety & Quality Mgr. | REACH/OECD uyum stratejisi, pilot ölçek büyütme ve ISO 14644 denetimleri. |
| **Üst Düzey (L7+)** | Principal Scientist / VP Materials AI | Keşif platformu mimarisi, patent/düzenleme politikası ve küresel standart üyelikleri. |

---

## 5. Öz-Değerlendirme Soruları

1. ISO/TS 80004 terminolojisi kapsamında bir malzemenin "nanoform" sayılmasında tek başına ortalama çap ($d$) neden yeterli değildir; VSSA ve sayısal boyut dağılımı ($D_{50}$) neden birlikte raporlanır?
2. Yukarıdaki vakada partikül çapı `20 nm`'den `100 nm`'ye çıkarılsaydı VSSA kaç $\text{m}^2/\text{cm}^3$ olurdu ve AB REACH $60\ \text{m}^2/\text{cm}^3$ sınırına göre durumu nasıl değişirdi?
3. Bir yapay zeka kristal keşif modelinde eğitim ve test kümelerini rastgele ayırmak yerine neden kompozisyon veya uzay grubu bazlı (*grouped split*) ayırma yapılmalıdır?
4. NIOSH tarafından ultra-ince $\text{TiO}_2$ ($0{,}3\ \text{mg/m}^3$) ve ince $\text{TiO}_2$ ($2{,}4\ \text{mg/m}^3$) için neden birbirinden 8 kat farklı maruziyet limitleri belirlenmiştir?
5. ISO 14644-1 uyarınca temiz oda sınıfı seçilirken nano-elektronik bir sensör üretiminde hangi partikül boyut kanalları ($\ge 0{,}1\ \mu\text{m}$ – $\ge 0{,}5\ \mu\text{m}$) izlenmelidir?

---

## Kaynakça

1. ISO/TC 229. *ISO/TS 80004 Series: Nanotechnologies – Vocabulary*.
2. European Commission. (2018). *Commission Regulation (EU) 2018/1881 (REACH Annexes for Nanoforms)*.
3. OECD. (2017–2023). *Guidelines for the Testing of Chemicals – Manufactured Nanomaterials (TG 318, TG 412, TG 413)*.
4. NIOSH. (2011). *Current Intelligence Bulletin 63: Occupational Exposure to Titanium Dioxide*.
5. ISO. (2015). *ISO 14644-1: Cleanrooms and associated controlled environments – Classification of air cleanliness*.
6. ISO. (2012). *ISO/TS 12901-1: Occupational risk management applied to engineered nanomaterials*.
