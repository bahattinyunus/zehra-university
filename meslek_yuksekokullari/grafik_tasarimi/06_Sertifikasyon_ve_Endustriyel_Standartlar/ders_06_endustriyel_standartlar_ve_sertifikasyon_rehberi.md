[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Grafik Tasarımı: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Grafik Tasarımı · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi tasarım sadece nasıl göründüğü değil; baskı makinesinde doğru renkle çıkması, her ekranda okunması ve yasal erişilebilirlik ölçütlerini karşılamasıdır.” — **Modern Baskı ve Dijital Tasarım İlkesi***

Bu modül, **Grafik Tasarımı** önlisans birikimini küresel ofset baskı standartlarına, dijital erişilebilirlik kurallarına, yazılım/yetkinlik sertifikasyonlarına ve fikri mülkiyet bilincine dayalı profesyonel bir portfolyoya dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ofset Baskı & Renk** | **ISO 12647-2 / FOGRA39 (veya FOGRA51)** | ISO / Fogra | Kuşe ve mat kâğıtlarda CMYK renk ayrımı, toplam mürekkep limiti (TAC ≤ %300–320) ve nokta kazancı kontrolü. |
| **Baskı Öncesi PDF** | **ISO 15930 (PDF/X-1a, PDF/X-4)** | ISO | Font gömme, şeffaflık düzleştirme, CMYK/spot renk bütünlüğü ve matbaa uyumlu teslim standardı. |
| **Dijital Erişilebilirlik** | **WCAG 2.2 (Seviye AA / AAA)** | W3C | Web ve mobil arayüzlerde renk kontrastı (AA: 4,5:1 normal / 3:1 büyük metin), okunabilirlik ve odak görünürlüğü. |
| **Yazılım Sertifikası** | **Adobe Certified Professional (ACP)** | Adobe / Certiport | Photoshop, Illustrator, InDesign ve Premiere Pro uygulama yeterliliği; 3 yıl geçerli uluslararası belge. |
| **Mesleki Yeterlilik** | **MYK Grafik Tasarım / Matbaa Ulusal Yeterlilikleri** | MYK | Baskı öncesi hazırlık, mizanpaj ve üretim dosyası doğrulama standardı. |
| **Fikri Mülkiyet & Lisans** | **5846 Sayılı FSEK / 6769 Sayılı SMK** | Kültür Bak. / TÜRKPATENT | Telif hakları, font/görsel ticari lisanslama, marka ve endüstriyel tasarım tescili. |
| **Ambalaj & Kalite** | **ISO 9001 / GS1 Barkod (EAN-13 / QR)** | ISO / GS1 | Ambalaj tasarımında okunabilir barkod boyutları, sessiz alan (quiet zone) ve BBD/lot bilgisi yerleşimi. |
| **Kişisel Veri & İSG** | **6698 Sayılı KVKK / 6331 Sayılı Kanun** | KVKK / ÇSGB | Ajans/müşteri görsellerinde açık rıza, ekran ergonomisi ve baskı atölyesi kimyasal güvenliği. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

Adobe ACP, ajans teknik mülakatları ve baskı öncesi kalite testlerinde ölçülen dört temel eksen:

1. **Renk Yönetimi ve Baskı Öncesi Hazırlık (%30):** RGB–CMYK dönüşümü, ICC profil atama, overprint/trapping, bıçak izi (dieline), kesim/taşma payı (bleed = 3 mm) ve PDF/X preflight kontrolleri.
2. **Tipografi, Izgara (Grid) ve Kompozisyon (%25):** Hiyerarşi, optik hizalama, satır uzunluğu, tracking/kerning, modüler grid ve çoklu dil karakter desteği.
3. **Vektörel Çizim, Görsel Düzenleme ve Arayüz (%25):** Bezier düğüm optimizasyonu, tahribatsız düzenleme (maske/akıllı nesne), 300 ppi baskı vs. 72/144 ppi dijital dışa aktarım ve WCAG kontrast kontrolü.
4. **Telif, Marka Kimliği ve Üretim Disiplini (%20):** Ticari font lisansları, kurumsal kimlik kılavuzu (brand book) oluşturma, dosya adlandırma/sürümleme ve baskı onay (proof) süreçleri.

**Başarı Ölçütü:** Adobe ACP sınavları 50 dakikalık canlı yazılım ve kavram testinden oluşur (genellikle 700/1000 geçme puanı). Baskı işlerinde ise renk farkı toleransı (ΔE₀₀) çoğunlukla ≤ 2,0–3,0 aralığında tutulur.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Bir kurumsal sağlık dergisi için hem **A4 ofset baskı** (210 × 297 mm) hem de **dijital PDF/web arayüzü** hazırlanmaktadır.
- **(a)** Baskıda tam zemin görseli her kenardan 3 mm taşma payı (bleed) alacaktır. 300 ppi etkin çözünürlükte minimum piksel boyutunu bulunuz.
- **(b)** Dijital arayüzde beyaz arka plan (`#FFFFFF`, bağıl parlaklık L = 1,0000) üzerinde üç farklı metin rengi test edilmiştir: koyu lacivert `#0F2A4A` (L = 0,0225), orta gri `#767676` (L = 0,1812) ve açık gri `#94A3B8` (L = 0,3595). WCAG 2.2 AA (normal metin ≥ 4,5:1) uygunluğunu denetleyiniz.

**Çözüm:**

**(a) Baskı Görseli Minimum Piksel Hesabı (1 inç = 25,4 mm):**
- Taşmalı genişlik: `210 + 3 + 3 = 216 mm` → `216 / 25,4 = 8,504 inç`
- Taşmalı yükseklik: `297 + 3 + 3 = 303 mm` → `303 / 25,4 = 11,929 inç`
- 300 ppi piksel boyutu:
  - Genişlik: `8,504 × 300 ≈ 2.551 px`
  - Yükseklik: `11,929 × 300 ≈ 3.579 px`

**(b) WCAG 2.2 Kontrast Oranı Hesabı:** Formül: `CR = (L₁ + 0,05) / (L₂ + 0,05)` (L₁ açık renk).
- `#0F2A4A` vs `#FFFFFF`: `(1,0000 + 0,05) / (0,0225 + 0,05) = 1,05 / 0,0725 = 14,48:1` → **AA ve AAA’yı geçer.**
- `#767676` vs `#FFFFFF`: `(1,0000 + 0,05) / (0,1812 + 0,05) = 1,05 / 0,2312 = 4,54:1` → **AA normal metni sınırda geçer.**
- `#94A3B8` vs `#FFFFFF`: `(1,0000 + 0,05) / (0,3595 + 0,05) = 1,05 / 0,4095 = 2,56:1` → **Başarısız (AA büyük metin 3:1 bile sağlanmaz).**

**Karar:** Gövde metinleri `#0F2A4A`, ikincil tarih/etiket metinleri en açık `#767676` olarak sabitlenir; `#94A3B8` yalnızca dekoratif ayırıcı çizgilerde kullanılır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Baskı Öncesi PDF/X-4 Paketi:** Taşma payı, kesim çizgileri, ICC profili ve preflight onay raporu içeren 1 katalog/dergi işi.
- [ ] **Kurumsal Kimlik Kılavuzu (Brand Guidelines):** Logo güvenli alanı, minimum boyut, CMYK/RGB/Pantone/HEX kodları ve tipografi hiyerarşisi.
- [ ] **Ambalaj Bıçak İzi Dosyası:** CMYK baskı + spot lak/varak katmanlı ve EAN-13 barkodlu 1 ambalaj projesi.
- [ ] **WCAG 2.2 Erişilebilirlik Tablosu:** Dijital tasarım renk paletinin kontrast doğrulama matrisi.
- [ ] **Lisans Envanteri:** Kullanılan tüm font, fotoğraf ve vektörlerin ticari lisans kayıt listesi.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Grafik Tasarımcı / Baskı Öncesi Operatörü | Uygulama tasarımları, revizyon, sosyal medya setleri ve PDF/X dosya hazırlığı. |
| **Deneyimli (2–5 yıl)** | Kıdemli Tasarımcı / UI Tasarımcısı | Kampanya görsel dili, ambalaj üretimi, WCAG denetimi ve matbaa baskı başı onayı. |
| **Lider (5+ yıl)** | Art Director / Tasarım Ekip Lideri | Marka stratejisi, kreatif kalite kontrolü, ajans-müşteri yönetimi ve tasarım sistemi. |
| **DGS / İleri Kariyer** | İletişim/Grafik Tasarımı Lisansı / Kreatif Direktör | DGS ile lisans tamamlama; UX/UI sertifikasyonu veya bağımsız stüdyo kurulumu. |

---

## 6. Öz Değerlendirme Soruları

1. **Ofset baskıya gönderilen kuşe kâğıt işlerinde Avrupa standardına karşılık gelen yaygın ICC profili hangisidir?**
   a) sRGB IEC61966-2.1 · b) FOGRA39 / PSO Coated v3 (FOGRA51) · c) Display P3 · d) Rec. 709
2. **WCAG 2.2 Seviye AA’ya göre normal boyutlu gövde metinleri için asgari kontrast oranı kaçtır?**
   a) 2,5:1 · b) 3,0:1 · c) 4,5:1 · d) 7,0:1
3. **100 × 150 mm ölçüsünde, her kenardan 3 mm taşma paylı bir broşür 300 ppi’de kaç piksel genişlikte olmalıdır?**
   a) 1.181 px · b) 1.252 px · c) 1.500 px · d) 1.772 px
4. **Matbaa teslim dosyasında siyah ince gövde metinlerinin 4 renk (C+M+Y+K) yerine tek kanal K (%100 Black) ve overprint ayarlanmasının temel nedeni nedir?**
   a) Dosya boyutunu büyütmek · b) Renk kayması (register) hatasında bulanıklaşmayı önlemek · c) Ekran parlaklığını artırmak · d) Spot lak oluşturmak
5. **5846 Sayılı FSEK kapsamında ticari bir projede “Personal Use Only” lisanslı bir fontu kullanmanın hukuki sonucu nedir?**

**Yanıt Anahtarı:** 1-b · 2-c · 3-b (`106 / 25,4 × 300 ≈ 1.252 px`) · 4-b · 5- Telif hakkı ihlali doğurur; maddi/manevi tazminat ve ürün toplatma riskine yol açar, mutlaka ticari lisans alınmalıdır.

---

## Kaynakça

- ISO 12647-2: *Graphic technology — Process control for the production of half-tone colour separations, proof and production prints*.
- ISO 15930 (PDF/X): *Graphic technology — Prepress digital data exchange*.
- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2*, World Wide Web Consortium.
- Adobe Systems, *Adobe Certified Professional (ACP) Exam Objectives*.
- 5846 Sayılı *Fikir ve Sanat Eserleri Kanunu* ve 6769 Sayılı *Sınai Mülkiyet Kanunu*.
