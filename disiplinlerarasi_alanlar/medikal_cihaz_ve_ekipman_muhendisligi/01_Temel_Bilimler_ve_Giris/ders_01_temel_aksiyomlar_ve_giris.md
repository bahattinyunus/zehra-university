[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Medikal Cihaz ve Ekipman Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Medikal Cihaz ve Ekipman Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Bu modül, **Medikal Cihaz ve Ekipman Mühendisliği** disiplinini ayakta tutan temel aksiyomları, fizyolojik-fiziksel yasaları ve düzenleyici güvenlik ilkelerini tanıtır. Kademe 02–04 arasındaki tüm yaşam destek cihazları (ventilatör, hemodiyaliz), biyomedikal sensörler, elektriksel güvenlik testleri ve ruhsatlandırma (EU MDR / FDA) dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Modern tıbbi cihaz mühendisliği, 19. yüzyılda elektrokardiyografinin (Einthoven) ve X-ışını görüntülemenin doğuşuyla şekillenmiş; 20. yüzyıl ortasında ilk pozitif basınçlı mekanik ventilatörler, kalp pilleri ve diyaliz makineleriyle yaşamı doğrudan sürdürebilen mühendislik sistemlerine evrilmiştir. Günümüzde tıbbi cihazlar; hassas sensörler, gömülü gerçek zamanlı kontrol yazılımları, biyouyumlu malzemeler ve bağlı veri ağlarından oluşan **güvenlik-kritik siber-fiziksel sistemlerdir**.

Bir tüketici elektroniği ürününden farklı olarak bir tıbbi cihazda tek bir yazılım hatası, kalibrasyon kayması, sterilizasyon kusuru veya topraklama kaçağı doğrudan **hasta yaralanmasına veya yaşam kaybına** yol açabilir. Bu nedenle alan; fizyolojik modellemeyi uluslararası standartlarla — özellikle **ISO 13485** (Kalite Yönetim Sistemi), **ISO 14971** (Risk Yönetimi), **IEC 60601-1** (Elektriksel Güvenlik), **IEC 62304** (Tıbbi Yazılım Yaşam Döngüsü) ve **ISO 10993** (Biyouyumluluk) — başından itibaren bütünleştirir.

---

## 1. Epistemik Çekirdek İlkeler

- **Fizyoloji ile Mühendisliğin Arayüzü:** Tasarımı doğrudan hedef organın basınç, akış, elektriksel, termal ve biyokimyasal sınırlarına (ör. akciğer kompliyansı, doku empedansı, pH ve enzim kinetiği) göre şekillendirmek.
- **Tasarım Kontrollü Güvenlik ve Risk Yönetimi:** Tek nokta arızasına dayanıklı (*single-fault safe*) mimari kurmak; tüm tehlikeleri ISO 14971 kapsamında tanımlayıp kabul edilebilir artık riske indirmek.
- **Doğrulama ve Geçerli Kılma (V&V) Ayrımı:** *Verification* (“cihazı doğru ürettik mi?” — teknik spesifikasyon testleri) ile *Validation* (“doğru cihazı ürettik mi?” — klinik kullanılabilirlik ve gerçek kullanım doğrulaması) adımlarını ayrı ayrı kanıtlamak.
- **Biyoetik, İzlenebilirlik ve Siber Güvenlik:** Veri bütünlüğü, lot/seri izlenebilirliği, hasta güvenliği ve ağ bağlantılı cihazlarda yetkisiz müdahale korumasına tam uyum sağlamak.

<!-- uaos:gorsel -->
![Solunum cihazı](../../../assets/lessons/medical_ventilator.webp)

> **🔎 Kavram Odağı · Solunum cihazı** — Solunum cihazı veya ventilatör, tıbbi cihaz türüdür. Bu cihazla gaz karışımı (oksijen ve sıkıştırılmış, kurutulmuş hava) kanı oksijenle doyurmak ve karbondioksiti akciğerlerden çıkarmak için akciğerlere zorla verilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Solunum_cihaz%C4%B1)
>
> *Görsel: BreathDriver · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hamilton_C6.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Solunum Mekaniği Hareket Denklemi (Ventilatör Kontrol Modeli)
Mekanik bir solunum cihazının (ventilatör) akciğerlere uyguladığı toplam basınç ($P_{\text{aw}}$), elastik geri dönüş basıncı ile hava yolu direncini yenen basıncın toplamına eşittir:

$$P_{\text{aw}}(t) = \frac{V(t)}{C_{\text{rs}}} + R_{\text{aw}}\,\dot{V}(t) + \mathrm{PEEP}_{\text{tot}}$$

Burada $V(t)$ tidal hacmi ($\text{L}$), $\dot{V}(t)$ akış hızını ($\text{L/s}$), $C_{\text{rs}}$ solunum sistemi kompliyansını ($\text{L/cmH}_2\text{O}$), $R_{\text{aw}}$ hava yolu direncini ($\text{cmH}_2\text{O}\cdot\text{s/L}$) ve $\mathrm{PEEP}_{\text{tot}}$ ekspirasyon sonu pozitif basıncı ifade eder.

### Elektriksel Güvenlik ve Kaçak Akım Sınırı (CF / BF / B)
Doğrudan kalple temas eden (*CF sınıfı*, ör. intrakardiyak kateter/defibrilatör) cihazlarda **mikroşok** tehlikesi çok düşük akımlarda ($50\text{–}100\ \mu\text{A}$) ventriküler fibrilasyona neden olabileceğinden, IEC 60601-1 uyarınca normal durumda izin verilen hasta kaçak akımı **$10\ \mu\text{A}$** (tek arıza durumunda $50\ \mu\text{A}$) düzeyinde sınırlandırılır.

### Biyokimyasal Sensör ve Doz Arayüzü
Biyomedikal analizörlerde ve ilaç infüzyon pompalarında enzim tabanlı sensör yanıtı Michaelis–Menten kinetiğiyle ($v = V_{\max}[S]/(K_m + [S])$), infüzyon kararlı durum dengesi ise eliminasyon/klirens yasasıyla ($t_{1/2} = 0.693 V_d / CL$) modellenir.

| EU MDR Risk Sınıfı | Risk Düzeyi | Tipik Cihaz Örneği | Uygunluk Değerlendirmesi |
| :--- | :--- | :--- | :--- |
| **Sınıf I** | Düşük | Bandaj, manuel tekerlekli sandalye, stetoskop | Çoğu durumda üretici öz-beyanı (steril/ölçüm hariç) |
| **Sınıf IIa** | Düşük–Orta | Cerrahi eldiven, işitme cihazı, pulse oksimetre | Onaylanmış kuruluş (NB) denetimi + teknik dosya |
| **Sınıf IIb** | Orta–Yüksek | Mekanik ventilatör, infüzyon pompası, diyaliz | Kapsamlı klinik değerlendirme + NB denetimi |
| **Sınıf III** | Yüksek (Yaşamsal) | İmplante kalp pili, yapay kalp kapağı, beyin stenti | Sıkı klinik araştırma + tam kalite/tasarım onayı |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Klinik İhtiyaç & Sınıf Tespiti"] --> B["Fizyolojik Model & Gereksinim"]
    B --> C["Donanım / Yazılım & Risk (ISO 14971)"]
    C --> D["Doğrulama (IEC 60601 / Biyouyumluluk)"]
    D --> E["Klinik Değerlendirme & CE / FDA Onayı"]
    E -->|"PMS & Vijilans"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Ventilatör Tasarım Atölyesi

**Problem:** Yoğun bakımda kullanılan bir mekanik ventilatör, hacim kontrollü kipte bir hastaya $V_T = 0.50\ \text{L}$ ($500\ \text{mL}$) tidal hacmi sabit $\dot{V} = 0.60\ \text{L/s}$ ($36\ \text{L/dk}$) kare akış dalgasıyla vermektedir. Hastanın akciğer kompliyansı $C_{\text{rs}} = 0.040\ \text{L/cmH}_2\text{O}$ (düşük kompliyans — sert akciğer), hava yolu direnci $R_{\text{aw}} = 10\ \text{cmH}_2\text{O}\cdot\text{s/L}$ ve uygulanan pozitif ekspirasyon sonu basıncı $\mathrm{PEEP} = 8\ \text{cmH}_2\text{O}$'dur. (a) İnspirasyon sonundaki tepe hava yolu basıncını ($P_{\text{peak}}$) ve plato basıncını ($P_{\text{plat}}$, akış sıfırlandığında) hesaplayınız. (b) Barotravma güvenliği açısından ($P_{\text{plat}} \le 30\ \text{cmH}_2\text{O}$) sonucu değerlendiriniz.

**Adım 1 — Elastik Basınç ve Plato Basıncı ($P_{\text{plat}}$):**
İnspirasyon sonunda akış kısa süreliğine durdurulduğunda ($\dot{V} = 0$) direnç terimi sıfırlanır ve alveolar basınç doğrudan ölçülür:

$$\Delta P_{\text{elastik}} = \frac{V_T}{C_{\text{rs}}} = \frac{0.50}{0.040} = 12.5\ \text{cmH}_2\text{O}$$

$$P_{\text{plat}} = \Delta P_{\text{elastik}} + \mathrm{PEEP} = 12.5 + 8.0 = 20.5\ \text{cmH}_2\text{O}$$

*(Not: $P_{\text{plat}} = 20.5 \le 30\ \text{cmH}_2\text{O}$ ve itici basınç $\Delta P = 12.5 \le 15\ \text{cmH}_2\text{O}$ olduğundan akciğer koruyucu sınırlar içindedir.)*

**Adım 2 — Direnç Basıncı ve Tepe Basıncı ($P_{\text{peak}}$):**

$$\Delta P_{\text{direnç}} = R_{\text{aw}} \cdot \dot{V} = 10 \times 0.60 = 6.0\ \text{cmH}_2\text{O}$$

$$P_{\text{peak}} = P_{\text{plat}} + \Delta P_{\text{direnç}} = 20.5 + 6.0 = 26.5\ \text{cmH}_2\text{O}$$

**Adım 3 — Arıza Modu ve Tasarım Yorumu:**
$P_{\text{peak}} - P_{\text{plat}} = 6.0\ \text{cmH}_2\text{O}$ farkı doğrudan hava yolu direncini yansıtır. Endotrakeal tüpte tıkanma veya bronkospazm oluşursa $R_{\text{aw}}$ artar ve **$P_{\text{peak}}$ sıçrar ama $P_{\text{plat}}$ sabit kalır**; buna karşılık pnömotoraks veya akciğer ödemi gibi kompliyans düşüşünde **her iki basınç birlikte yükselir**. Ventilatör alarm yazılımı bu iki ölçütü sürekli ayırmalı ve mekanik aşırı basınç tahliye valfi (yedek donanım güvenliği) yazılımdan bağımsız çalışmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Klinik Doğruluk İyi İse Güvenlik Sorunu Yoktur” Yanılgısı:** Bir cihaz normal koşullarda kusursuz ölçüm yapsa bile, hatalı kullanıcı arayüzü (ör. birim karışıklığı, alarm yorgunluğu) veya tek bir elektrik kesintisi ölümcül olabilir. Kullanılabilirlik mühendisliği (IEC 62366) zorunludur.
2. **Standart Uygunluğunu Son Aşamada Test Etmek:** IEC 60601 yalıtım mesafeleri (*creepage/clearance*), elektromanyetik uyumluluk (EMC) ve ISO 10993 malzeme seçimi prototip bittikten sonra eklenecek kontroller değil; şematik ve mekanik tasarımın ilk haftasında belirlenmesi gereken mimari kısıtlardır.
3. **Tepe Basınç = Alveol Basıncı Yanılgısı:** Mekanik ventilasyonda barotravmayı belirleyen asıl büyüklük $P_{\text{peak}}$ değil, statik akışsız durumda ölçülen $P_{\text{plat}}$ ve itici basınçtır ($\Delta P$).
4. **Klinik Çalışmada Yazılım Güncellemesini Sıradan Sanmak:** Tıbbi cihaz yazılımında (SaMD dahil) yapılan herhangi bir değişiklik, etki analizi, regresyon testi ve gerekirse düzenleyici yeniden bildirim gerektirir.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki ventilatör vakasında hastanın hava yolu direnci sekresyon nedeniyle $10$ yerine $25\ \text{cmH}_2\text{O}\cdot\text{s/L}$'ye yükselirse $P_{\text{peak}}$ ve $P_{\text{plat}}$ nasıl değişir?
   *İpucu: Akışsız durumda direnç teriminin sıfırlandığını hatırlayarak iki değeri ayrı ayrı hesaplayınız.*
2. Doğrudan kalp kasına temas eden bir cihazda neden deri üzerinden temas eden cihazlara göre çok daha düşük kaçak akım sınırı ($10\ \mu\text{A}$) uygulanır?
   *İpucu: Derinin yüksek elektriksel direncinin bypass edilmesini ve mikroşok eşiğini açıklayınız.*
3. Tıbbi cihaz geliştirme sürecinde *Verification* (doğrulama) ve *Validation* (geçerli kılma) arasındaki farkı bir infüzyon pompası örneğiyle açıklayınız.
   *İpucu: Akış hızı doğruluğu testi ile hemşirenin karanlık odada hatasız doz girebilmesi testini karşılaştırınız.*
4. EU MDR sınıflandırmasında Sınıf IIa ile Sınıf IIb bir cihaz arasındaki temel fark nedir ve bir yazılım (SaMD) neden Sınıf IIb veya III'e yükselebilir?
   *İpucu: Hatalı bir kararın hastaya verebileceği potansiyel zararın şiddeti ve geri döndürülemezliğini inceleyiniz.*
5. Ventilatör tasarımında yazılımsal yüksek basınç alarmına ek olarak neden mekanik bir basınç tahliye valfi bulundurulur?
   *İpucu: Yazılım kilitlenmesi veya sensör arızasına karşı bağımsız donanım emniyeti (*single-fault safe*) ilkesini kullanınız.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Medikal Cihaz ve Ekipman Mühendisliği* için en az 12 temel kavramı (ISO 13485, ISO 14971, IEC 60601-1, IEC 62304, EU MDR, V&V, mikroşok, kompliyans, $P_{\text{plat}}$, $P_{\text{peak}}$, SaMD, PMS) birbirine bağlayan bir sistem şeması çizin.
2. **Sayısal Ventilatör Analizi:** $C_{\text{rs}} = 0.025\ \text{L/cmH}_2\text{O}$ olan daha ağır bir hastada $P_{\text{plat}} \le 30\ \text{cmH}_2\text{O}$ ve $\mathrm{PEEP} = 10\ \text{cmH}_2\text{O}$ iken verilebilecek en yüksek güvenli tidal hacmi ($V_T$) bulun.
3. **Tehlike Tanımlama Tablosu:** Bir kan şekeri ölçüm cihazı veya infüzyon pompası için ISO 14971 formatında 5 olası tehlike, zarar ve risk kontrol önlemi yazın.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinin ilgili bölümünü okuyup 300 kelimelik yapılandırılmış özet çıkarın.

---

## Kaynakça

- **J. G. Webster & A. J. Nimunkar** — *Medical Instrumentation: Application and Design*, Wiley.
- **P. H. King, R. C. Fries & A. T. Johnson** — *Design of Biomedical Devices and Systems*, CRC Press.
- **ISO 13485 / ISO 14971 / IEC 60601-1 / IEC 62304** — Uluslararası Tıbbi Cihaz Kalite ve Güvenlik Standartları.
- **D. L. Nelson & M. M. Cox** — *Lehninger Principles of Biochemistry*, W. H. Freeman.
- **B. Alberts et al.** — *Molecular Biology of the Cell*, W. W. Norton & Company.
- **Avrupa Birliği** — *Regulation (EU) 2017/745 (Medical Device Regulation — MDR)*.
