[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Sivil Savunma ve İtfaiyecilik: Temel Aksiyomlar ve Kuramsal Giriş
### *Sivil Savunma ve İtfaiyecilik · Kademe 01 Ders ve Uygulama Modülü*

> *“Yangın küçükken söndürülmeli, afet henüz kapıdayken önlem alınmalıdır; kahramanlık plansız risk almak değil, disiplinli bilimle can kurtarmaktır.” — **Sivil Savunma İlkesi***

Bu modül, **Sivil Savunma ve İtfaiyecilik** disiplinini ayakta tutan temel aksiyomları, yanma kimyası ve yangın üçgeni/dörtgeni yasalarını, hidrolik akış ilkelerini, arama-kurtarma güvenliğini ve olay yeri komuta sistemini kuramsal ve uygulamalı boyutlarıyla tanıtır. Kademe 02–04 arasındaki tüm ileri söndürme teknikleri, tehlikeli madde (HAZMAT) müdahalesi, trafik kazası ve enkaz kurtarma dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Görev Hiyerarşisi

Sivil savunma ve itfaiyecilik, doğa ve insan kaynaklı afetlerde can kaybını, yaralanmayı, çevresel tahribatı ve maddi zararı en aza indirmeyi amaçlayan uygulamalı bir güvenlik bilimidir. Alandaki her saha kararında değişmez **öncelik sırası (LIP — Life, Incident Stabilization, Property)** geçerlidir:

1. **Can Güvenliği (Önce Kurtarıcı, Sonra Kazazede):** Risk altındaki bir kurtarıcı yeni bir kazazededir. Kişisel Koruyucu Donanım (KKD) ve Temiz Hava Solunum Cihazı (THSC/SCBA) olmadan dumanlı veya toksik ortama giriş kesinlikle yasaktır.
2. **Olayın Kontrol Altına Alınması (Stabilizasyon):** Yangının yayılımını durdurmak, gaz/elektrik hatlarını izole etmek, tehlikeli madde sızıntısını sınırlamak ve yapısal çökme riskini kontrol etmek.
3. **Mal ve Çevre Korunması:** İnsan hayatı ve olay stabilizasyonu sağlandıktan sonra kültür varlıkları, altyapı ve özel mülkün söndürme suyu veya mekanik hasardan korunması (salvage).

<!-- uaos:gorsel -->
![İtfaiye aracı](../../../assets/lessons/fire_engine.webp)

> **🔎 Kavram Odağı · İtfaiye aracı** — İtfaiye aracı, itfaiye aracı olarak işlev gören bir acil durum taşıtı ve kamyon türüdür. Bir itfaiyenin birincil amaçları arasında itfaiyecilerin taşınmasının yanı sıra, itfaiye ve teknik kurtarma operasyonları için ekipman taşıma yer alır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C4%B0tfaiye_arac%C4%B1)
>
> *Görsel: William Murphy · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dublin_Fire_Brigade_Pump_Ladder_D32.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Yanma Bilimi, Söndürme Prensipleri ve Hidrolik Yasalar

### Yanma Dörtgeni (Fire Tetrahedron) ve Söndürme Stratejileri
Yanma, ekzotermik bir oksidasyon zincir reaksiyonudur. Klasik **yangın üçgeni** (yakıt, oksijen/oksitleyici, ısı) modern yangın biliminde **dördüncü bileşen** olan *kesintisiz kimyasal zincir reaksiyonu* eklenerek **yangın dörtgeni** biçiminde ifade edilir. Bu dört bileşenden herhangi birini ortadan kaldırmak yangını sonlandırır:

- **Soğutma (Isıyı alma):** Su uygulayarak ortam sıcaklığını yakıtın tutuşma sıcaklığının altına düşürmek.
- **Boğma (Oksijeni kesme):** Köpük, $\mathrm{CO}_2$, yangın battaniyesi veya buharla oksijen oranını kritik sınırın (genellikle %15–16 altı) altına indirmek.
- **Yakıtı Uzaklaştırma (Aç bırakma):** Vana kapatmak, yanıcı malzemeyi tahliye etmek veya yangın emniyet şeridi açmak.
- **Kimyasal Zincir Kırma:** Kuru kimyevi tozlar (ör. monoamonyum fosfat) veya temiz gaz söndürücülerle serbest radikalleri bağlamak.

### Avrupa / Türkiye Yangın Sınıfları ve Uygun Söndürücü Matrisi

| Yangın Sınıfı | Yakıt Türü | Örnekler | Tercih Edilen Söndürücü | Kesinlikle Kaçınılması Gereken |
| :--- | :--- | :--- | :--- | :--- |
| **A Sınıfı** | Katı maddeler (kor oluşturan) | Odun, kâğıt, tekstil, kömür | Su, köpük, ABC kuru toz | Sadece yüzeyel rüzgârlama |
| **B Sınıfı** | Yanıcı sıvılar ve ergiyebilen katılar | Benzin, mazot, boya, tiner | Köpük, $\mathrm{CO}_2$, BC/ABC toz | **Düz tazyikli su** (sıvıyı yayar) |
| **C Sınıfı** | Yanıcı gazlar | LPG, doğal gaz, propan, metan | Gazı kesmek + BC/ABC toz | Kaynağı kapatmadan tamamen söndürme |
| **D Sınıfı** | Yanıcı metaller | Magnezyum, titanyum, sodyum | Özel D sınıfı kuru toz (kum/tuz) | **Su ve köpük** (patlayıcı $\mathrm{H}_2$ çıkışı) |
| **F Sınıfı** | Pişirme yağları | Kızartma yağları (yüksek sıcaklık) | Özel ıslak kimyasal söndürücü | **Su** (boilover/buhar patlaması) |

### Temel Yangın Hidroliği ve Basınç Yasaları
Söndürme suyunun pompa üzerinden nozula (lansa) güvenle taşınmasında **Süreklilik Denklemi**, **Pascal İlkesi** ve **Pompa Basınç Denklemi** kullanılır:

$$Q = A \cdot v \quad \text{ve} \quad \frac{F_1}{A_1} = \frac{F_2}{A_2}$$

Burada $Q$ debi ($\text{m}^3/\text{s}$ veya $\text{L/dk}$), $A$ hortum kesit alanı ($\text{m}^2$), $v$ akış hızıdır ($\text{m/s}$). Bir hortum hattında gerekli pompa çıkış basıncı ($P_p$):

$$P_p = P_{\text{noz}} + P_s \pm P_{\text{kot}}$$

denklemiyle hesaplanır. Burada $P_{\text{noz}}$ nozul işletme basıncı, $P_s$ hortum sürtünme kaybı, $P_{\text{kot}}$ ise kot (yükseklik) farkına bağlı hidrostatik basınçtır ($\Delta P = \rho g h$, her 10 m yükseklik farkı yaklaşık **1 bar** basınç değişimi doğurur).

### Kapalı Alan Yangın Gelişimi ve Kritik Tehlikeler
Kapalı bir hacimde yangın; *başlangıç (ignition)*, *büyüme (growth)*, *tam gelişme (fully developed)* ve *sönme/gerileme (decay)* evrelerinden geçer. İtfaiyeci için en ölümcül iki fenomen şunlardır:
- **Flashover (Parlama):** Tavanda biriken sıcak gaz tabakasının radyasyon ısısıyla odadaki tüm yanıcı yüzeylerin saniyeler içinde eşzamanlı tutuşmasıdır (tavan gazları ≈ 550–650 °C).
- **Backdraft (Duman Patlaması):** Oksijeni tükenmiş, sıcak ve yanıcı gazlarla dolu kapalı hacme aniden hava (kapı/cam açılması) girdiğinde gerçekleşen şiddetli patlayıcı tutuşmadır.

---

## 3. Kavramsal Müdahale ve Olay Yeri Komuta Akışı

```mermaid
flowchart LR
    A["İhbar & Sevk (112)"] --> B["Olay Yeri Değerlendirme (360° Keşif)"]
    B --> C["İSG, Enerji İzolasyonu & Bölgeleme"]
    C --> D["Olay Komuta & Görev Dağılımı"]
    D --> E["Söndürme / Arama-Kurtarma & Tahliye"]
    E -->|"Soğutma, Rapor & Bakım"| A
```

Olay yeri yönetiminde **Sıcak Bölge** (aktif tehlike; yalnızca tam KKD ve THSC'li ekip), **Ilık Bölge** (dekontaminasyon ve destek hattı) ve **Soğuk Bölge** (komuta merkezi, ambulans ve halk güvenliği) ayrımı zorunludur.

---

## 4. Adım Adım Uygulamalı Hesaplama: Çok Katlı Binada Pompa Basıncı ve Hava Yönetimi

**Senaryo:** 5 katlı bir apartmanın 4. katında (yaklaşık $h = 15\text{ m}$ yükseklikte) A sınıfı bir konut yangını vardır. İtfaiye ekibi 400 L/dk debiyle çalışan sis lansını ($P_{\text{noz}} = 6\text{ bar}$) üç boy 20 metrelik (toplam 60 m) 52 mm (C tipi) hortumla beslemektedir. Bu debide hortum sürtünme kaybı her 100 metrede 4 bar olarak verilmiştir. Ayrıca bir itfaiyecinin 6 litre hacimli, 300 bar doluluklu THSC tüpüyle (solunum hızı 40 L/dk varsayılarak) güvenli çalışma süresi hesaplanacaktır.

1. **Adım 1 — Kot Farkı Basıncı:**
   $$P_{\text{kot}} = \frac{\rho g h}{10^5} \approx \frac{1000 \times 9,81 \times 15}{10^5} \approx 1,47\text{ bar}$$
   Su yukarı pompalandığı için bu değer pompa basıncına *eklenir*.
2. **Adım 2 — Hortum Sürtünme Kaybı:**
   $$P_s = 4\text{ bar} \times \frac{60\text{ m}}{100\text{ m}} = 2,40\text{ bar}$$
3. **Adım 3 — Gerekli Pompa Çıkış Basıncı:**
   $$P_p = 6,00 + 2,40 + 1,47 = 9,87\text{ bar} \approx 10\text{ bar}$$
   Operatör pompayı yaklaşık 10 bar'a ayarladığında 4. kattaki itfaiyeci elindeki lansı nominal 6 bar ve 400 L/dk performansla kullanır.
4. **Adım 4 — THSC (SCBA) Teorik ve Güvenli Süre Hesabı:**
   Tüpteki toplam serbest hava hacmi: $V_{\text{toplam}} = 6\text{ L} \times 300\text{ bar} = 1800\text{ L}$.
   40 L/dk orta-ağır efor tüketiminde teorik toplam süre: $1800 / 40 = 45\text{ dk}$.
   Düşük basınç ikaz düdüğü (≈55 bar) güvenlik payı çıkarıldığında ($300 - 55 = 245\text{ bar}$ → $6 \times 245 = 1470\text{ L}$):
   $$t_{\text{güvenli}} = \frac{1470\text{ L}}{40\text{ L/dk}} \approx 36,75\text{ dk}$$
   *Kritik Saha Notu:* Yüksek stres ve ağır enkaz/ısı yükü altında solunum hızı 60–80 L/dk'ya çıkar; bu durumda ekip mutlaka **düdük çalmadan önce** geri dönüşü başlatır ve en az iki kişilik **badi (ikili ekip)** düzeninde çalışır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Elektrik yangınına hemen köpük sıkılabilir.”** *Eleştiri:* Enerji kesilmemiş elektrik tesisatlarında su ve su bazlı köpükler yüksek iletkenlik nedeniyle ölümcül elektrik çarpmasına yol açar. Öncelikle ana şalter/enerji izole edilmeli; enerji kesilemiyorsa $\mathrm{CO}_2$ veya uygun kuru kimyevi toz kullanılmalıdır.
- **Yanılgı 2: “Koyu sarımsı-gri ve kesikli nefes alır gibi çıkan duman zararsızdır.”** *Eleştiri:* Kapı aralıklarından içeri doğru çekilip dışarı püsküren (“nefes alan”) sıcak ve yoğun duman, klasik **backdraft** habercisidir. Kapı kontrolsüz açılırsa ölümcül patlama meydana gelir.
- **Yanılgı 3: “Yangında en büyük ölüm nedeni alev yanıklarıdır.”** *Eleştiri:* İstatistiksel olarak kapalı alan yangınlarındaki ölümlerin büyük çoğunluğu alev temasından değil, karbonmonoksit (CO), hidrojen siyanür (HCN) ve oksijen yetersizliğine bağlı **zehirli duman inhalasyonundan** kaynaklanır.
- **Yanılgı 4: “Hortum çapı büyüdükçe su basıncı da kendiliğinden artar.”** *Eleştiri:* Aynı debi için geniş çaplı hortumda akış hızı düşer; bu da sürtünme kaybını ($P_s$) dramatik şekilde azaltır, ancak hidrostatik basınç yalnızca su sütununun yüksekliğine ($h$) bağlıdır.

---

## 6. Öz Değerlendirme Soruları

1. **Yangın üçgeni ile yangın dörtgeni arasındaki kavramsal farkı bir söndürme örneği üzerinden açıklayın.** *(İpucu: Kuru kimyevi toz ve kimyasal zincir reaksiyonu.)*
2. **Bir mutfakta kızgın yağ (F sınıfı) yangınına su dökülmesi neden patlayıcı bir yayılıma yol açar?** *(İpucu: Suyun yoğunluğu yağdan büyüktür ve 100 °C'de hızla buharlaşıp genleşir.)*
3. **20 m yükseklikteki bir terasa su basılırken sürtünme kaybı 3 bar ve nozul basıncı 5 bar ise pompa çıkış basıncı kaç bar olmalıdır?** *(İpucu: Her 10 m kot ≈ 1 bar ek basınç.)*
4. **Flashover ve backdraft olaylarını oksijen durumu ve sıcaklık dinamikleri açısından karşılaştırın.** *(İpucu: Yakıt kontrollü vs. havalandırma kontrollü yangın.)*
5. **Badi (eşli çalışma) sisteminin ve sıcak-ılık-soğuk bölgeleme ilkesinin LIP hiyerarşisindeki yerini değerlendirin.** *(İpucu: Önce kurtarıcı güvenliği ve olay stabilizasyonu.)*

---

## Kaynakça

- **IFSTA** — *Essentials of Fire Fighting*: Uluslararası itfaiyecilik eğitim ve taktik temel başvuru kitabı.
- **NFPA** — *NFPA 1001 & Fire Protection Handbook*: Yangın güvenliği, hidrolik ve profesyonel standartlar.
- **D. Drysdale** — *An Introduction to Fire Dynamics*: Yanma fiziği, flashover ve backdraft biliminin klasik eseri.
- **T.C. AFAD** — *Afet ve Acil Durum Yönetimi Terminolojisi ve Temel Sivil Savunma Rehberi*: Ulusal afet ve müdahale mevzuatı.
- **TS EN 2 / Binaların Yangından Korunması Hakkında Yönetmelik**: Yangın sınıfları ve yapısal yangın güvenliği kuralları.
