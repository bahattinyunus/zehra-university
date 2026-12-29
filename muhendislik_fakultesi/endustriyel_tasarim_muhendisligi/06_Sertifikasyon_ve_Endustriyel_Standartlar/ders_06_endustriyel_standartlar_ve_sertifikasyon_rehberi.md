[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Endüstriyel Tasarım Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Endüstriyel Tasarım Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi bir endüstriyel ürün tasarımı yalnızca estetik form değildir; insan faktörü (ergonomi), üretilebilirlik (DFMA), geometrik tolerans, ürün güvenliği ve döngüsel eko-tasarım standartlarının kesişim noktasıdır.”*

Bu modül, **Endüstriyel Tasarım Mühendisliği** (ürün geliştirme, ergonomi, GD&T, CAD/CAM prototipleme, enjeksiyon/sac metal DFMA ve sürdürülebilir ürün yaşam döngüsü) alanındaki birikimi küresel ISO/EN tasarım, güvenlik, kalite ve eko-tasarım sertifikasyonlarına dönüştürür.

---

## 1. Küresel Ürün Tasarımı ve Kalite Standartları Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **İnsan Merkezli Tasarım & Ergonomi** | **ISO 9241-210 · ISO 11228 · EN 547** | ISO / CEN | Kullanılabilirlik mühendisliği, antropometrik erişim ve manuel taşıma güvenliği. |
| **Tasarım Süreç Yönetimi** | **ISO 9001 (Madde 8.3) & ISO 56002** | ISO | Tasarım girdisi/çıktısı, doğrulama, validasyon ve inovasyon yönetimi. |
| **Geometrik Tolerans (GD&T)** | **ISO 1101 / ISO 2768 · ASME Y14.5** | ISO / ASME | Datum referansı, form/konum toleransları ve küresel teknik resim dili. |
| **Ürün Güvenliği & CE** | **GPSR (AB 2023/988) · ISO 12100** | AB / ISO | Genel ürün güvenliği, risk azaltımı ve makine koruyucu tasarım ilkeleri. |
| **Otomotiv & Medikal Tasarım** | **IATF 16949 (APQP/PPAP) · ISO 13485** | IATF / ISO | Seri üretime geçiş onayı, FMEA (DFMEA/PFMEA) ve insan faktörleri (IEC 62366). |
| **Eko-Tasarım & Döngüsellik** | **ESPR (AB 2024/1781) · ISO 14006 · ISO 14040** | AB / ISO | Tamir edilebilirlik, Dijital Ürün Pasaportu (DPP) ve yaşam döngüsü analizi. |
| **Ambalaj ve Dayanım Testi** | **ISTA 3A · ASTM D4169 · IEC 60529 (IP)** | ISTA / ASTM / IEC | Düşme, titreşim, toz/su geçirmezlik (IP65/IP67) ve taşıma doğrulaması. |
| **Fikri Mülkiyet & Sertifikalar** | **WIPO Lahey / TÜRKPATENT · CSWP / CSSGB** | WIPO / Dassault | Endüstriyel tasarım tescili, ileri CAD ve Yalın Altı Sigma yetkinliği. |

---

## 2. Sertifikasyon, DFMEA ve Üretilebilirlik Odak Alanları

1. **İnsan Faktörleri ve Kullanılabilirlik Doğrulaması (%25):** ISO 7250 antropometrik veri (5.–95. persentil kadın/erkek), bilişsel yük testi, hata-geçirmezlik (*Poka-Yoke*) ve erişilebilirlik (EN 301 549).
2. **DFMA, GD&T ve Tolerans Yığını (%30):** Kalıptan çıkış açısı (draft angle ≥ 1°–2°), et kalınlığı homojenliği, geçme (ISO 286) ve en kötü durum / istatistiksel (RSS) tolerans zinciri.
3. **Risk Analizi, Güvenlik ve Test Doğrulama (%25):** DFMEA (S×O×D / AP önceliklendirme), keskin kenar/sıkışma koruması, IP/IK darbe dereceleri ve IEC 62366 kullanılabilirlik testi.
4. **Eko-Tasarım ve Fikri Mülkiyet (%20):** Tek malzemeli (mono-material) ayrıştırma, geri dönüştürülmüş içerik oranı, Dijital Ürün Pasaportu (DPP) veri mimarisi ve patent/tasarım serbestliği (FTO).

---

## 3. Çözümlü Mühendislik Vakası: Montajda İstatistiksel (RSS) ve En Kötü Durum Tolerans Yığını

**Senaryo:** Bir tüketici elektroniği ürününün alüminyum gövde kanalına (`D`) yan yana üç modüler enjeksiyon/CNC parça (`A`, `B`, `C`) yerleştirilecektir. Nominal ölçüler ve simetrik üretim toleransları (ASME Y14.5 / ISO 2768-m referanslı):
- Gövde kanalı iç genişliği: $D = 120{,}00 \pm 0{,}20\ \text{mm}$
- Parça A genişliği: $A = 40{,}00 \pm 0{,}15\ \text{mm}$
- Parça B genişliği: $B = 45{,}00 \pm 0{,}18\ \text{mm}$
- Parça C genişliği: $C = 34{,}50 \pm 0{,}12\ \text{mm}$

Hedef montaj boşluğu (*clearance*) $G = D - (A + B + C) > 0\ \text{mm}$ (sıkışma olmamalı) ve her iki montaj yaklaşımı değerlendirilmelidir.

**Çözüm:**

1. **Nominal Boşluk ($G_{\text{nom}}$):**
   $$G_{\text{nom}} = 120{,}00 - (40{,}00 + 45{,}00 + 34{,}50) = 120{,}00 - 119{,}50 = \mathbf{0{,}50\ \text{mm}}$$

2. **En Kötü Durum (Worst-Case) Tolerans Yığını:**
   $$t_{\text{WC}} = t_D + t_A + t_B + t_C = 0{,}20 + 0{,}15 + 0{,}18 + 0{,}12 = \mathbf{\pm 0{,}65\ \text{mm}}$$
   $$G_{\min,\text{WC}} = 0{,}50 - 0{,}65 = \mathbf{-0{,}15\ \text{mm}}\quad (\text{SIKIŞMA RİSKİ!})$$
   - En kötü durumda %100 değiştirilebilirlik garantisi **sağlanamamaktadır** (en fazla 0,15 mm çakışma oluşabilir).

3. **İstatistiksel Tolerans Yığını (RSS – $C_p \ge 1{,}0$, $\pm 3\sigma$ bağımsız normal dağılım):**
   $$t_{\text{RSS}} = \sqrt{0{,}20^2 + 0{,}15^2 + 0{,}18^2 + 0{,}12^2} = \sqrt{0{,}0400 + 0{,}0225 + 0{,}0324 + 0{,}0144}$$
   $$t_{\text{RSS}} = \sqrt{0{,}1093} \approx \mathbf{\pm 0{,}331\ \text{mm}}$$
   $$G_{\min,\text{RSS}} = 0{,}50 - 0{,}331 = \mathbf{+0{,}169\ \text{mm}}$$
   - Süreçler kontrol altında ($C_{pk} \ge 1{,}33$) ise montajın %99,73'ten fazlasında pozitif boşluk elde edilir; ancak yüksek güvenlikli veya sıkı sıfır-hata hedefinde (PPAP) nominal boşluk `0,70 mm`'ye çıkarılmalı ya da $B$ ve $D$ toleransları daraltılmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **ISO 9241-210 Kullanıcı Araştırması ve Ergonomi Dosyası:** Persona, görev analizi, antropometrik yerleşim ve test raporu.
- [ ] **GD&T / ASME Y14.5 Üretim Teknik Resmi ve Tolerans Analizi:** Kritik karakteristikler (CTQ), RSS/WC hesabı ve malzeme spesifikasyonu.
- [ ] **DFMEA ve ISO 12100 Risk Matrisi:** Hata modları, güvenlik korumaları ve tasarım revizyon öncesi/sonrası karşılaştırma.
- [ ] **ESPR / Eko-Tasarım & LCA Özeti:** Parça sayısı azaltma, sökülebilirlik skoru ve karbon ayak izi kıyası.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Endüstriyel / Ürün Tasarım Müh. | CAD modelleme, teknik resim (GD&T), prototip testi ve BOM hazırlığı. |
| **Kıdemli (L5)** | Senior Product / DFMA Engineer | Tolerans yığını, DFMEA, kalıp/tedarikçi onayı ve ergonomi validasyonu. |
| **Kurmay (L6)** | Tasarım Lideri / Principal Designer | Çok disiplinli ürün platformu, APQP/PPAP kapıları ve eko-tasarım uyumu. |
| **Üst Düzey (L7+)** | Ürün Geliştirme Direktörü / VP Design | Küresel tasarım dili, fikri mülkiyet portfolyosu ve sürdürülebilirlik stratejisi. |

---

## 5. Öz-Değerlendirme Soruları

1. Bir tüketici ürününün seri imalatında "En Kötü Durum" (Worst-Case) yerine RSS istatistiksel tolerans yığını kullanılması hangi ön koşullara (ör. süreç yeterliliği $C_{pk}$ ve bağımsızlık) bağlıdır?
2. AB Eko-Tasarım Tüzüğü (ESPR 2024/1781) ile gelen **Dijital Ürün Pasaportu (DPP)** gereksinimi endüstriyel tasarım mühendisinin malzeme seçimi ve sökülebilirlik kararlarını nasıl değiştirir?
3. Yukarıdaki tolerans vakasında tüm parçaların toleransları simetrik olarak `±0,10 mm` olacak şekilde daraltılırsa Worst-Case minimum boşluğu kaç mm olur ve sıkışma riski ortadan kalkar mı?
4. IEC 62366-1 insan faktörleri mühendisliği standardı medikal cihaz tasarımında kullanım hatasını (*use error*) azaltmak için hangi doğrulama aşamalarını şart koşar?
5. Bir tasarımın WIPO Lahey sistemi veya TÜRKPATENT kapsamında "tasarım tescili" alabilmesi için gereken iki temel kriter ("yenilik" ve "ayırt edici nitelik") patent kriterlerinden nasıl ayrılır?

---

## Kaynakça

1. ISO. (2019). *ISO 9241-210: Ergonomics of human-system interaction – Human-centred design*.
2. ISO. (2017). *ISO 1101: Geometrical product specifications (GPS)* & ASME. (2018). *ASME Y14.5*.
3. European Union. (2023). *Regulation (EU) 2023/988 (General Product Safety Regulation – GPSR)*.
4. European Union. (2024). *Regulation (EU) 2024/1781 (Ecodesign for Sustainable Products Regulation – ESPR)*.
5. Ulrich, K. T., Eppinger, S. D., & Yang, M. C. (2020). *Product Design and Development* (7th ed.). McGraw-Hill.
6. IEC. (2015). *IEC 62366-1: Medical devices – Application of usability engineering*.
