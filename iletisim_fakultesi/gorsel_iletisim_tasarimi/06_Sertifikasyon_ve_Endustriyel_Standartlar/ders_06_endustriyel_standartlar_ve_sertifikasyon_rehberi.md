[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Görsel İletişim Tasarımı: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Görsel İletişim Tasarımı · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Görsel İletişim Tasarımı** birikimini uluslararası baskı ve renk yönetimi normlarına (**ISO 12647-2**, **ICC profilleri**, **$\Delta E$**), dijital erişilebilirlik ve kullanıcı deneyimi standartlarına (**WCAG 2.2 AA**, **ISO 9241-210**), fikri mülkiyet mevzuatına (**5846 Sayılı FSEK**, **Creative Commons**) ve sektörel sertifikasyonlara (**Adobe Certified Professional**, **İLEDAK/YÖKAK**) dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Küresel Standartlar, Akreditasyonlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Dijital Erişilebilirlik** | **WCAG 2.2 AA (W3C)** | W3C | Kontrast oranları (metin ≥ 4,5:1), odak görünürlüğü, hedef boyutu ve kapsayıcı arayüzler. |
| **Baskı & Renk Yönetimi** | **ISO 12647-2 · ICC · FOGRA39/51** | ISO / ICC / Fogra | Ekran–baskı renk tutarlılığı, ofset baskı toleransları, $\Delta E_{2000}$ sapma denetimi. |
| **Kullanıcı Odaklı Tasarım** | **ISO 9241-210 · NN/g UX Certification** | ISO / Nielsen Norman | Araştırma, prototipleme, kullanılabilirlik testi ve etkileşim ergonomisi. |
| **Yazılım Sertifikasyonu** | **Adobe Certified Professional (Ps/Ai/Id)** | Adobe / Certiport | Endüstri standardı piksel, vektör ve dizgi/baskı öncesi üretim doğrulaması. |
| **Tasarım Sistemleri** | **W3C Design Tokens · SVG · OpenType** | W3C / Unicode | Çok platformlu renk/tipografi değişkenleri ve ölçeklenebilir görsel altyapı. |
| **Program Akreditasyonu** | **İLEDAK / YÖKAK** | İLEDAK / YÖKAK | İletişim ve görsel tasarım programlarında kalite güvence akreditasyonu. |
| **Fikri Mülkiyet & Lisans** | **5846 Sayılı FSEK · Creative Commons** | TBMM / CC | Eser sahipliği, mali/manevi haklar, yazı tipi (font) lisansı ve yeniden kullanım kuralları. |

---

## 2. Sınav, Teknik Üretim ve Portfolyo Hazırlık Planı

1. **Tipografi, Grid ve Görsel Hiyerarşi (%25):** Modüler ölçek, satır uzunluğu (50–75 karakter), optik denge, baseline grid ve çok dilli karakter desteği.
2. **Renk Bilimi ve Baskı Öncesi (Prepress) (%25):** RGB/CMYK/Pantone dönüşümü, `300 DPI` çözünürlük, taşma payı (*bleed* 3–5 mm), güvenlik alanı ve PDF/X-4 çıkışı.
3. **Dijital Ürün, Erişilebilirlik ve UX (%25):** WCAG 2.2 AA kontrast kontrolü, Figma bileşen/değişken mimarisi (*design tokens*), duyarlı (responsive) düzenler.
4. **Kavram, Hikâye Anlatıcılığı ve Telif Etiği (%25):** Brief çözümlemesi, müşteri savunusu, yapay zekâ destekli görsel üretimde şeffaflık ve font/görsel lisans belgelendirmesi.

---

## 3. Çözümlü Uygulamalı Vaka: Baskı Çözünürlüğü (Prepress) ve WCAG 2.2 AA Kontrast Kontrolü

**Bölüm A – A3 Poster Baskı Boyutu ve Piksel Hesabı:**
Bir sergi için **A3 (`297 × 420 mm`)** poster hazırlanacaktır. Matbaa **`3 mm` taşma payı (*bleed*)** ve **`300 DPI` (`piksel/inç`)** çözünürlük istemektedir (`1 inç = 25,4 mm`).
- **Taşma paylı net ölçü:** Genişlik $= 297 + 2(3) = 303\text{ mm}$; Yükseklik $= 420 + 2(3) = 426\text{ mm}$.
- **İnç karşılığı:** $303 / 25{,}4 \approx 11{,}93\text{ inç}$; $426 / 25{,}4 \approx 16{,}77\text{ inç}$.
- **Gerekli piksel boyutu (300 DPI):**
  - Genişlik: $11{,}93 \times 300 \approx \mathbf{3.579\text{ px}}$
  - Yükseklik: $16{,}77 \times 300 \approx \mathbf{5.031\text{ px}}$
- **Ek kontrol:** Metinler *CMYK* (`ISO Coated v2 / FOGRA39`), zengin siyah yerine gövde metinlerde `%100 K`, toplam mürekkep yoğunluğu (**TAC**) `≤ %300` ve teslim dosyası **`PDF/X-4`** olarak dışa aktarılır.

**Bölüm B – WCAG 2.2 AA Kontrast Oranı Doğrulaması:**
Bir web arayüzünde beyaz arka plan (`#FFFFFF`, göreli parlaklık $L_1 = 1{,}00$) üzerinde iki farklı metin rengi test edilmektedir:
$$\text{Kontrast Oranı} = \frac{L_1 + 0{,}05}{L_2 + 0{,}05}$$
- **Açık gri metin (`#94A3B8`, $L_2 \approx 0{,}36$):** $\frac{1{,}00 + 0{,}05}{0{,}36 + 0{,}05} = \frac{1{,}05}{0{,}41} \approx \mathbf{2{,}56:1}$ → **KALDI** *(normal metin için min `4,5:1`, büyük metin için min `3,0:1`)*
- **Koyu arduvaz metin (`#334155`, $L_2 \approx 0{,}05$):** $\frac{1{,}00 + 0{,}05}{0{,}05 + 0{,}05} = \frac{1{,}05}{0{,}10} = \mathbf{10{,}50:1}$ → **GEÇTİ (AAA uyumlu)**

*(Ayrıca bilgiyi **yalnızca renkle** iletmemek — ör. hata durumunda kırmızı renge ek olarak ikon ve metin — renk körlüğü kapsayıcılığı için zorunludur.)*

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Küratörlü 4–6 Vaka Çalışması:** Problem, araştırma, eskiz/iterasyon, tasarım sistemi ve ölçülen etki.
- [ ] **Marka Kılavuzu (*Brand Guidelines*):** Logo güvenlik alanı, renk değerleri (CMYK/RGB/HEX/Pantone) ve tipografi kuralları.
- [ ] **Baskı Öncesi Teknik Dosya:** Bleed, crop marks, font outline ve renk profili doğrulanmış `PDF/X-4`.
- [ ] **Erişilebilirlik Denetim Özeti:** WCAG 2.2 AA kontrast ve dokunma hedefi (`≥ 24×24 CSS px` AA; ideal `44×44 px`) raporu.
- [ ] **Lisans & Telif Kayıt Tablosu:** Projede kullanılan tüm yazı tipleri, stok görseller ve CC/ticari lisans kanıtları.

---

## 5. Görsel İletişim Tasarımı Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Junior Graphic / UI Designer | Kurumsal kimlik uygulaması, sosyal medya/baskı üretimi ve prepress takibi. |
| **Kıdemli (L5)** | Senior Designer / Brand & Product Designer | Uçtan uca tasarım sistemi, müşteri sunumu, WCAG/UX kalite kontrolü. |
| **Lider (L6)** | Art Director / Design Lead | Kreatif yön, çok disiplinli ekip yönetimi ve marka tutarlılığı. |
| **Üst Düzey (L7+)** | Creative Director / Head of Design / Partner | Görsel kültür stratejisi, stüdyo liderliği ve uluslararası tasarım ödülleri/danışmanlık. |

---

## 6. Öz Değerlendirme Soruları

1. **RGB renk uzayında parlak görünen neon bir mavi tonu CMYK ofset baskıya dönüştürüldüğünde neden donuklaşır? Bu sorun tasarım sürecinde nasıl önlenir?**
2. **Baskı dosyasında `3 mm` taşma payı (*bleed*) bırakılmaması giyotin kesim sonrasında hangi fiziksel hataya yol açar?**
3. **WCAG 2.2 AA kapsamında gövde metni ile büyük metin (`≥ 18 pt` normal / `≥ 14 pt` kalın) arasındaki minimum kontrast eşiği farkının ergonomik nedeni nedir?**
4. **Ticari bir marka kimliğinde 'ücretsiz indirilen' bir yazı tipinin lisans sözleşmesi (EULA) incelenmeden gömülmesi (*embedding*) FSEK açısından hangi riski doğurur?**
5. **Üretken yapay zekâ araçlarıyla oluşturulmuş konsept görsellerin nihai tasarım portfolyosunda şeffafça etiketlenmesi ve telif sınırlarının kontrol edilmesi neden mesleki etik gereğidir?**

---

## Kaynakça

- W3C. (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*.
- ISO. (2013). *ISO 12647-2: Graphic technology – Process control for the production of half-tone colour separations, proof and production prints*.
- ISO. (2019). *ISO 9241-210: Ergonomics of human-system interaction – Human-centred design*.
- Bringhurst, R. (2019). *The Elements of Typographic Style* (4th ed.). Hartley & Marks.
- Müller-Brockmann, J. (1996). *Grid Systems in Graphic Design*. Niggli.
- T.C. Kültür ve Turizm Bakanlığı. *5846 Sayılı Fikir ve Sanat Eserleri Kanunu (FSEK)*.
