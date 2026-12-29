[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Grafik Tasarımı: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Grafik Tasarımı · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Grafik tasarım ve görsel iletişim endüstrisi, yaratıcı kavramı baskı makinelerinde, ambalaj hatlarında ve küresel dijital platformlarda sıfır sapmayla çoğaltmayı gerektirir. Bu modül, **Grafik Tasarımı** öğrencilerinin **ISO 12647 (ofset/baskı)**, **PDF/X-4**, **Pantone/ICC renk yönetimi**, **WCAG 2.2 AA/AAA**, **GS1 barkod ve ambalaj mevzuatı**, **OpenType** ve **5846 sayılı FSEK / 6769 sayılı SMK** standartlarına dayalı profesyonel üretim ve sertifikasyon yetkinliğini pekiştirir.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Yürütücü Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Baskı & Renk Kontrolü** | **ISO 12647-2 / FOGRA39 & FOGRA51 (PSO)** | ISO / Fogra | Kuşe ve birinci hamur kâğıtlarda ofset baskı renk uzayı, tram noktası kazancı (TVI) ve $\Delta E_{00}$ sapma toleransları. |
| **Baskı Öncesi Dosya** | **ISO 15930 (PDF/X-1a ve PDF/X-4)** | ISO / Ghent Workgroup | Şeffaflıkların, gömülü fontların, taşma paylarının (bleed) ve spot renklerin hatasız matbaa aktarımı. |
| **Dijital Erişilebilirlik** | **WCAG 2.2 AA / AAA & EN 301 549** | W3C / CEN | Metin kontrast oranı (≥ 4.5:1 normal, ≥ 3:1 büyük metin), okunaklı yazı boyutu, klavye odak ve renk körlüğü uyumluluğu. |
| **Ambalaj & Perakende** | **GS1 EAN-13 / QR Digital Link & AB 1169/2011** | GS1 / AB / TOB | Barkod x-boyutu ve sessiz bölge (quiet zone) kuralları, zorunlu besin/alerjen punto sınırları (x-height ≥ 1.2 mm). |
| **Sürdürülebilir Baskı** | **FSC Mix/100% & PEFC & Nordic Swan** | FSC / PEFC | Ambalaj ve yayın tasarımlarında sorumlu orman kaynağı ve düşük VOC içeren bitkisel mürekkep tercihleri. |
| **Tipografi & Font Lisansı** | **ISO/IEC 14496-22 (OpenType) / EULA** | ISO / Microsoft-Adobe | Çok dilli glif setleri, değişken font (variable font) eksenleri ve masaüstü/web/uygulama/gömülü ticari font lisanslama. |
| **Fikri Mülkiyet & Marka** | **6769 sayılı SMK (Marka & Tasarım) / 5846 sayılı FSEK** | TÜRKPATENT / WIPO | Logo tescili, ambalaj endüstriyel tasarımı, stok görsel telif zinciri ve müşteri devir sözleşmeleri. |
| **Profesyonel Yetkinlik** | **Adobe Certified Professional (PS/AI/ID) / GMK** | Adobe / GMK | Endüstri standardı vektör, piksel ve dizgi yazılımlarında doğrulanabilir uygulama yeterliliği ve meslek etiği. |

---

## 2. Sertifikasyon ve Baskı-Dijital Kalite Sınav Hazırlık Planı

1. **Kompozisyon, Izgara ve Tipografi (%25):** İsviçre ızgara sistemleri, modüler ölçekler, satır uzunluğu (45–75 karakter), kerning/tracking dengesi ve OpenType özellikleri.
2. **Baskı Öncesi (Prepress) ve Renk Yönetimi (%25):** CMYK + Pantone (Spot) ayrımı, toplam mürekkep yoğunluğu (TIC ≤ %300 FOGRA51), 300 ppi çözünürlük, zengin siyah (rich black) ile küçük metinlerde %100K overprint kuralı.
3. **Dijital Sistemler ve Erişilebilirlik (%25):** Tasarım token'ları, duyarlı (responsive) tipografi, SVG optimizasyonu, WebP/AVIF görsel bütçesi ve WCAG 2.2 kontrast/alt-metin denetimi.
4. **Hukuk, Marka Tescili ve Üretim Etiği (%25):** Font EULA ihlallerinden kaçınma, stok lisansları, yeşil yıkamayı (greenwashing) önleyen şeffaf ambalaj beyanları ve marka kılavuzu (Brand Guidelines) teslimi.

---

## 3. Çözümlü Stüdyo Vaka Senaryosu: Ulusal Perakende Ambalaj ve Dijital Kampanya Hata Analizi

**Senaryo:** Bir tasarım ajansı, ulusal bir gıda markası için 12 SKU'lu yeni ürün ambalaj serisi ve eşlik eden web kampanyasını teslim etmek üzeredir. Matbaa deneme baskısında ve dijital denetimde dört kritik hata saptanır: (1) İnce beyaz metinlerin arkasındaki zengin siyah zeminde renk kayması (misregistration) ve okunaksızlık, (2) Raftaki barkodların el terminalleri tarafından okunamaması, (3) İçindekiler/alerjen tablosunun yasal punto sınırının altında kalması, (4) Web sitesindeki turuncu CTA düğmelerinin beyaz metinle kontrast oranının 2.4:1 çıkması.

**Adım Adım Çözüm:**
1. **Baskı Öncesi Düzeltme (PDF/X-4 / ISO 12647-2):** Küçük siyah metinler %100 K ve *overprint* olarak ayarlanır; beyaz ince metinlerin arkasındaki zemin dört renkli siyah yerine `C30 M0 Y0 K100` dengeli zengin siyaha çekilir ve 0.1 mm *trapping* tanımlanır. Dosya **FOGRA51 (PSO Coated v3)** çıktı profiliyle **PDF/X-4** olarak dışa aktarılır ve toplam mürekkep %300 altında tutulur.
2. **Barkod ve Ambalaj Mevzuatı (GS1 / TGK):** Kırmızı zemin üzerine basılan barkod kaldırılır; yüksek kontrastlı beyaz kutu içinde `%100 K` olarak, asgari %80 büyütme oranı ve sağ-sol **sessiz bölge (quiet zone)** korunarak yeniden yerleştirilir. Zorunlu bilgiler **AB 1169/2011 / TGK** uyarınca *x-height* ≥ 1.2 mm olacak şekilde düzenlenir ve alerjenler kalın vurgulanır.
3. **Dijital Erişilebilirlik Düzeltmesi (WCAG 2.2 AA):** Turuncu düğme rengi koyulaştırılarak veya metin rengi koyu antrasite (`#1A1A1A`) çekilerek kontrast oranı **≥ 4.5:1** eşiğinin üzerine çıkarılır. Tüm kampanya görsellerine anlamlı `alt` metinleri eklenir.
4. **Lisans ve Marka Tescili:** Kullanılan tüm fontların masaüstü, web ve ambalaj baskı (ticari kullanım) EULA kapsamları dosyalanır; logo ve bıçak izi tasarımı **6769 sayılı SMK** uyarınca tescil başvurusu için mühürlenir.

**Sonuç:** Ambalajlar ilk seri ofset baskısında sıfır fire ile onaylanır; barkod okuma başarısı %100'e, dijital erişilebilirlik puanı **WCAG 2.2 AA** uyumuna ulaşır.

---

## 4. Profesyonel Tasarım ve Marka Portfolyo Kontrol Listesi

- [ ] **Kapsamlı Marka Kılavuzu (Brand Guidelines):** Logo güvenli alanı, CMYK/RGB/HEX/Pantone karşılıkları, tipografi hiyerarşisi ve yasaklı kullanımlar.
- [ ] **Üretime Hazır Prepress Dosyası:** Bıçak izi (dieline), kesim/taşma payı (3 mm), spot vernik/gofre katmanları ve PDF/X-4 çıktısı.
- [ ] **Erişilebilirlik ve Kontrast Raporu:** WCAG 2.2 AA kontrast doğrulama tablosu ve renk körlüğü simülasyon testi.
- [ ] **Lisans ve Telif Paketi:** Font EULA belgeleri, stok görsel faturaları ve müşteri hak devri maddeleri.

---

## 5. Grafik Tasarımı Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Endüstriyel Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Junior Graphic Designer / Prepress Operator | Uygulama adaptasyonları, dizgi, dosya temizleme ve baskı/dijital çıktı hazırlığı. |
| **Kıdemli (L5)** | Senior Brand Designer / Packaging Specialist / Type Designer | Görsel kimlik kurgusu, ISO 12647/GS1 uyumu, matbaa prova onayı ve müşteri yönetimi. |
| **Lider (L6)** | Art Director / Creative Group Head / Design Ops Lead | Çok kanallı kampanya yönetimi, WCAG/marka denetimi, tasarım sistemi ve ekip mentorluğu. |
| **Üst Düzey (L7+)** | Creative Director / Agency Founder / Head of Brand | Küresel marka stratejisi, fikri mülkiyet portfolyosu ve stüdyo iş geliştirme. |

---

## 6. Öz Değerlendirme Soruları

1. **ISO 12647-2** standardında kuşe kâğıt (`FOGRA51`) ile birinci hamur kâğıt (`FOGRA52`) arasındaki tram noktası kazancı ve mürekkep emilimi farkı baskı sonucunu nasıl etkiler?
2. **PDF/X-1a** ile **PDF/X-4** standartları arasındaki temel teknik farklar nelerdir; modern matbaa akışlarında neden PDF/X-4 tercih edilir?
3. Perakende ambalajlarında **GS1** barkod standardı açısından *quiet zone* ve mürekkep kontrastı ihlalleri tedarik zincirinde ne gibi maliyetlere yol açar?
4. **WCAG 2.2 AA** uyumlu bir dijital arayüz tasarımında yalnızca renge dayalı bilgi vermekten kaçınmak ve kontrast oranını hesaplamak neden kritiktir?
5. Bir tasarım ajansı müşteriye logo ve kurumsal kimlik teslim ederken kullandığı ticari yazı tipinin masaüstü dosyasını müşteriye doğrudan gönderebilir mi? **EULA** ve **FSEK** açısından gerekçelendiriniz.

---

## Kaynakça

- ISO. *ISO 12647-2: Graphic Technology — Process Control for the Production of Half-tone Colour Separations, Proof and Production Prints* & *ISO 15930 (PDF/X)*.
- W3C. (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*.
- GS1. *GS1 General Specifications (Barcode Design & Print Quality)*.
- Ghent Workgroup (GWG). *PDF Specification for Commercial Printing & Packaging*.
- Bringhurst, R. (2012). *The Elements of Typographic Style* (4th ed.). Hartley & Marks.
- Müller-Brockmann, J. (1981). *Grid Systems in Graphic Design*. Niggli.
