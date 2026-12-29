[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Maden Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Maden Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Çıkarılamayan şey üretilemez; maden mühendisliği, doğanın derinliklerindeki cevheri emniyet, ekonomi ve çevre sorumluluğuyla uygarlığa kazandırmaktır.” — **Georgius Agricola***

Bu modül, **Maden Mühendisliği** disiplinini ayakta tutan temel aksiyomları, rezerv ekonomisi ve dekapaj (sıyırma) oranını, kaya mekaniği ve patlatma ilkelerini, ayrıca yeraltı/açık ocak iş güvenliği ve çevre rehabilitasyonu çerçevesini tanıtmaktadır. Enerji hammaddelerinden kritik metallere kadar her endüstriyel değer zinciri madencilikle başlar; ancak bu faaliyet geri döndürülemez bir kaynak tüketimi ve yüksek jeoteknik risk içerir. Kademe 02–04 arasındaki açık/yeraltı işletme yöntemleri, kaya mekaniği, delme-patlatma, maden havalandırması ve cevher hazırlama dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Maden mühendisliğinin epistemolojisi, **"belirsiz bir yeraltı kaynağı içinde emniyet, geri kazanım (recovery), seyrelme (dilution) ve birim maliyet arasındaki hassas dengeyi optimize etmek"** esasına dayanır. Normal bir fabrika sabit bir yerde ve bilinen girdilerle çalışır; oysa bir maden sürekli yer değiştiren, geometrisi kazıldıkça yenilenen ve yeraltı gerilmesi sürekli yeniden dağılan dinamik bir şantiyedir. Bu yapı üç çekirdek epistemik ilkeyle yönetilir.

İlk ilke **kaya mekaniği, tahkimat ve koşulsuz iş sağlığı-güvenliği (İSG) kültürüdür**. Yeraltı galerilerinde göçük, su baskını ve metan/kömür tozu patlaması; açık ocaklarda ise şev kayması ve patlatma taşı fırlaması sıfır toleranslı tehlikelerdir. Bu nedenle her üretim adımı korunum yasaları, gerilme analizi ve havalandırma mühendisliğiyle önceden doğrulanmalıdır.

İkinci ilke **teknik-ekonomik fizibilite ve kaynak sürdürülebilirliğidir**. Bir cevher yatağının "kaynak" olarak var olması onu otomatik olarak "ekonomik rezerv" yapmaz. Sınır tenör (cut-off grade), sıyırma oranı (stripping ratio), cevher hazırlama randımanı ve metal fiyatları birlikte değerlendirilmeden işletme sınırı (nihai ocak şevi) çizilemez.

Üçüncü ilke **çevresel sorumluluk ve maden kapatma (rehabilitasyon) vizyonudur**. Asit maden drenajının (AMD) önlenmesi, toz/gürültü/titreşim kontrolü, atık barajlarının güvenliği ve üretim bittiğinde arazinin doğaya yeniden kazandırılması projenin sonradan eklenen bir yükü değil, ilk fizibilite aşamasında bütçelenen bir mühendislik aksiyomudur.

<!-- uaos:gorsel -->
![Açık ocak madenciliği](../../../assets/lessons/open_pit_mining.webp)

> **🔎 Kavram Odağı · Açık ocak madenciliği** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Open-pit_mining)
>
> *Görsel: Geomartin · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Twincreeksblast.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

Maden mühendisliği kararları; kayaçların üç eksenli gerilme altındaki kırılmasını, açık ocak ekonomisini ve yeraltı hava/enerji dengesini yöneten nicel modeller üzerine kurulur.

### 2.1. Sıyırma (Dekapaj) Oranı ve Başabaş Ekonomisi

Açık ocak madenciliğinde $1\;\text{ton}$ cevhere ulaşmak için kaldırılması gereken örtü tabakası (pasa) miktarı **sıyırma oranı ($SR$)** olarak tanımlanır:

$$SR = \frac{V_{\text{pasa}}\;(\text{m}^3) \text{ veya } M_{\text{pasa}}\;(\text{ton})}{M_{\text{cevher}}\;(\text{ton})}$$

Bir açık ocağın yeraltı işletmesine geçmeden önce ekonomik kalabildiği üst limit, **başabaş sıyırma oranı ($BESR$)** ile belirlenir:

$$BESR = \frac{R_{\text{net}} - C_{\text{cevher}}}{C_{\text{pasa}}}$$

Burada $R_{\text{net}}$ ton başına net geri kazanılmış cevher gelirini, $C_{\text{cevher}}$ örtü kaldırma hariç üretim/işleme maliyetini, $C_{\text{pasa}}$ ise birim pasa kazı-taşıma maliyetini ifade eder.

### 2.2. Gerilme Durumu, von Mises / Mohr–Coulomb ve Kinetik Denge

Makine ekipmanlarında ve sünek tahkimat çeliklerinde akma kontrolü **von Mises** eşdeğer gerilmesi ($\sigma_{\text{vm}} = \sqrt{[(\sigma_1-\sigma_2)^2+(\sigma_2-\sigma_3)^2+(\sigma_3-\sigma_1)^2]/2}$) ve **Newton–Euler** hareket denklemleriyle ($\sum \mathbf{F} = m\mathbf{a}$) yapılır. Kırılgan kayaçlarda ise kesme dayanımı $\tau = c + \sigma_n \tan\phi$ (**Mohr–Coulomb**) veya Hoek–Brown yenilme ölçütleriyle tanımlanır.

### 2.3. Yeraltı Havalandırması (Atkinson Sürtünme Yasası)

Yeraltı galerilerinde yeterli taze hava debisini ($Q$, $\text{m}^3/\text{s}$) sağlamak için gereken sürtünme basınç kaybı ($\Delta P$, $\text{Pa}$), debinin **karesiyle** orantılıdır:

$$\Delta P = R \cdot Q^2 = \left(\frac{k \cdot L \cdot P_{\text{çev}}}{A^3}\right) Q^2$$

Buradan vantilatör güç ihtiyacının ($P_{\text{fan}} = \Delta P \cdot Q = R \cdot Q^3$) debinin **küpüyle** arttığı sonucu çıkar; bu yüzden galeri kesitini ($A$) dar tutmak enerji maliyetini katlayarak büyütür.

| Yasa / Parametre | Matematiksel İfade | Madencilik Uygulaması | Güvenlik / Ekonomi Etkisi |
| :--- | :--- | :--- | :--- |
| Başabaş Sıyırma Oranı | $BESR = (R_{\text{net}} - C_c) / C_p$ | Açık ocak / yeraltı sınırı | Aşılırsa ocak zarar eder |
| Atkinson Yasası | $\Delta P = R Q^2$, $P_{\text{fan}} = R Q^3$ | Yeraltı havalandırma tasarımı | Kesit küçülmesinde aşırı enerji kaybı |
| Mohr–Coulomb / Hoek–Brown | $\tau = c + \sigma_n \tan\phi$ | Şev ve galeri tahkimatı | Kaya düşmesi ve göçük riski |
| von Mises Kriteri | Sünek eşdeğer gerilme | Çelik bağ, halat, yükleyici | Yorulma ve plastik göçme |
| Seyrelme ve Kazanım | Pasa karışma oranı & tenör | Delme-patlatma & seçici kazı | Cevher hazırlama maliyeti artışı |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Bir maden projesinin yaşam döngüsü; jeolojik arama ve kaynak modellemesinden fizibiliteye, kazı–patlatma–yükleme–nakliye üretim döngüsüne, cevher hazırlamaya ve nihai doğaya yeniden kazandırmaya kadar uzanır.

```mermaid
flowchart LR
    A["Arama, Sondaj & Kaynak Modeli"] --> B["Fizibilite, BESR & Ocak Tasarımı"]
    B --> C["Delme, Patlatma & Kaya Tahkimatı"]
    C --> D["Yükleme, Nakliye & Havalandırma"]
    D --> E["Cevher Hazırlama & Metalurjik Kazanım"]
    E --> F["Atık Yönetimi & Maden Kapatma"]
    C -->|"Titreşim / Şev Deformasyonu"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Açık Ocak Başabaş Sıyırma Oranı ve Yeraltı Fan Gücü Analizi

**Vaka Tanımı:** (a) Bir açık ocak bakır madeninde cevherdeki net geri kazanılabilir metal geliri $R_{\text{net}} = 85\;\text{\$/ton cevher}$'dir. Pasa sıyırma dışındaki cevher kazı, nakliye, kırma-öğütme ve flotasyon maliyeti toplamı $C_{\text{cevher}} = 49\;\text{\$/ton cevher}$, pasa kazı ve döküm maliyeti ise $C_{\text{pasa}} = 4{,}50\;\text{\$/ton pasa}$ olarak hesaplanmıştır. Başabaş sıyırma oranını ($BESR$) bulunuz. Eğer ocağın mevcut bir bölümünde gerçek sıyırma oranı $SR = 6{,}0\;\text{ton pasa/ton cevher}$ ise ton cevher başına kâr/zarar nedir? (b) Bir yeraltı kömür ocağının ana galerisinde hava debisi $Q_1 = 20\;\text{m}^3/\text{s}$ iken basınç düşüşü $\Delta P_1 = 600\;\text{Pa}$ ölçülmüştür. Metan seyreltme amacıyla debi $Q_2 = 30\;\text{m}^3/\text{s}$ düzeyine çıkarılırsa yeni basınç düşüşü ve teorik hava gücü (fan verimi $\%100$ kabul) ne olur?

**Adım 1 — Başabaş Sıyırma Oranı ($BESR$) ve Kâr Hesabı:**
$$BESR = \frac{85 - 49}{4{,}50} = \frac{36}{4{,}50} = 8{,}0\;\text{ton pasa / ton cevher}$$
Mevcut bölümde $SR = 6{,}0 < 8{,}0$ olduğu için üretim kârlıdır. Ton cevher başına net marj:
$$\text{Kâr} = 85 - 49 - (6{,}0 \times 4{,}50) = 36 - 27 = 9{,}0\;\text{\$/ton cevher}$$
Örtü kalınlığı artıp $SR = 9{,}0$'a ulaşırsa marj $-4{,}50\;\text{\$/ton}$ olur ve yeraltı yöntemine geçiş veya ocağın durdurulması gerekir.

**Adım 2 — Atkinson Yasası ile Yeni Basınç Düşüşü ve Güç:**
Mevcut galeri direnci $R = \Delta P_1 / Q_1^2 = 600 / 20^2 = 1{,}50\;\text{N}\cdot\text{s}^2/\text{m}^8$.
- $Q_1 = 20\;\text{m}^3/\text{s}$ iken güç: $P_1 = 600 \times 20 = 12\,000\;\text{W} = 12{,}0\;\text{kW}$.
- $Q_2 = 30\;\text{m}^3/\text{s}$ iken:
  $$\Delta P_2 = R \cdot Q_2^2 = 1{,}50 \times 30^2 = 1\,350\;\text{Pa}$$
  $$P_2 = \Delta P_2 \cdot Q_2 = 1\,350 \times 30 = 40\,500\;\text{W} = 40{,}5\;\text{kW}$$

**Yorum:** Hava debisini yalnızca $\%50$ artırmak ($20 \to 30\;\text{m}^3/\text{s}$), fan güç tüketimini **$3{,}375$ katına** ($1{,}5^3$) çıkarmıştır! Bu nedenle paralel galeri açmak veya kesiti genişletmek çoğu zaman daha büyük fan almaktan çok daha ekonomiktir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Yaygın bir yanılgı, **"maden kaynağındaki toplam metal miktarının tamamının satılabilir ürün olarak kazanılabileceği"** sanısıdır. Gerçekte madencilik kayıpları (bırakılan topuklar/direkler), cevher seyrelmesi (pasa karışması) ve cevher hazırlama/metalurji randımanı ($\%70\text{–}90$) çarpıldığında yatağın yalnızca belirli bir oranı ekonomiye dönüşür.

İkinci yanılgı, **"patlatmada ne kadar çok patlayıcı (özgül şarj) kullanılırsa o kadar iyi ve ucuz sonuç alınacağı"** düşüncesidir. Aşırı patlayıcı kullanımı çevre kayaçlarda hasar, şev duraysızlığı, yüksek yer titreşimi, uçuşan taş riski ve kırma-öğütmede istenmeyen aşırı ince toz (şlam) doğurur. Üçüncü yanılgı ise **"yeraltında havayı iki katına çıkarmak için iki kat elektrik enerjisi yeteceği"** sezgisidir; Atkinson kübik güç yasası nedeniyle iki kat debi **$2^3 = 8$ kat** fan gücü gerektirir.

---

## 6. Öz Değerlendirme Soruları

1. Açık ocak bakır madeninde metal fiyatı düştüğünde veya akaryakıt maliyeti arttığında $BESR$ (başabaş sıyırma oranı) nasıl değişir?  
   *İpucu:* $BESR = (R_{\text{net}} - C_c)/C_p$ formülündeki pay ve payda etkisini yorumlayın.
2. Atkinson yasasına göre bir yeraltı galerisinin kesit alanı ($A$) iki katına çıkarılırsa sabit debi ($Q$) için basınç kaybı ($\Delta P$) kabaca nasıl değişir?  
   *İpucu:* $\Delta P \propto A^{-3}$ ilişkisini (çevre değişimini ayrıca not ederek) inceleyin.
3. "Kaynak" (resource) ile "rezerv" (reserve) kavramları arasındaki temel fark nedir?  
   *İpucu:* Ekonomik, teknik, hukuki ve çevresel uygulanabilirlik doğrulamasını belirtin.
4. Sülfürlü cevherlerin (ör. pirit, $\text{FeS}_2$) su ve oksijenle teması hangi kritik çevresel problemi oluşturur?  
   *İpucu:* Asit maden drenajı (AMD) ve ağır metal çözünmesini açıklayın.
5. Delme-patlatma tasarımında aşırı titreşim ve kaya fırlamasını önlemek için hangi iki temel parametre optimize edilir?  
   *İpucu:* Gecikmeli kapsül zamanlaması (milisaniye) ve yük/dilim (burden) mesafesini tartışın.

---

## Kaynakça

1. Hartman, H. L., & Mutmansky, J. M. (2002). *Introductory Mining Engineering* (2nd ed.). Wiley.
2. Brady, B. H. G., & Brown, E. T. (2004). *Rock Mechanics for Underground Mining* (3rd ed.). Springer.
3. Hustrulid, W., Kuchta, M., & Martin, R. (2013). *Open Pit Mine Planning and Design* (3rd ed.). CRC Press.
4. McPherson, M. J. (1993). *Subsurface Ventilation and Environmental Engineering*. Chapman & Hall.
5. Wills, B. A., & Finch, J. A. (2015). *Wills' Mineral Processing Technology* (8th ed.). Butterworth-Heinemann.
