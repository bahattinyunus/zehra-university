[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Seracılık: Temel Aksiyomlar ve Kuramsal Giriş
### *Seracılık · Kademe 01 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, **Seracılık** disiplinini ayakta tutan temel aksiyomları, örtüaltı mikroiklim yönetiminin fiziksel yasalarını ve bitki fizyolojisine dayalı üretim ilkelerini tanıtmaktadır. Örtüaltı yetiştiricilik, açık tarladan farklı olarak güneş ışınımı, sıcaklık, bağıl nem, karbondioksit ($CO_2$), sulama suyu ve kök ortamı besin derişiminin insan eliyle belirli tolerans aralıklarına kilitlendiği yarı kontrollü bir biyosistem mühendisliğidir. Kademe 02–04 arasındaki topraksız tarım, iklim otomasyonu, bitki besleme ve entegre zararlı yönetimi dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Seracılığın epistemolojik çekirdeği, **bitkiyi bir biyolojik enerji dönüştürücü olarak okumak** üzerine kuruludur. Bitki fotosentez yoluyla güneş enerjisini, suyu ve atmosferik karbonu biyokütleye ve yenilebilir ürüne çevirir; sera ise bu dönüşümün hızını sınırlayan mevsimsel ve iklimsel darboğazları ortadan kaldırmak için tasarlanmış şeffaf bir termodinamik kabuktur. Bu yaklaşım üç çekirdek ilke ile uygulanır.

İlk ilke **verim, kaynak verimliliği ve ekosistem dengesidir**. Birim alandan yüksek ve nitelikli ürün elde etmek, su ve enerji israfı pahasına yapıldığında sürdürülemez hâle gelir. Kapalı devre hidroponik ve drenaj geri kazanım sistemleri, açık alana kıyasla birim kilogram ürün başına su tüketimini $\%70\text{–}90$ oranında azaltabilir. Ancak her iklimlendirme kararı (ısıtma, gölgeleme, havalandırma) enerji bilançosuyla birlikte değerlendirilmelidir.

İkinci ilke **entegre zararlı ve hassas besin yönetimidir**. Nemli ve ılıman sera ortamı yalnızca kültür bitkisi için değil, fungal patojenler ve zararlı böcekler için de ideal bir yaşam alanıdır. Bu nedenle kültürel önlemler, fiziksel tül/tuzaklar, biyolojik mücadele etmenleri (örneğin faydalı böcekler) ve bitki özsuyu/drenaj analizleriyle yapılan gübreleme; kimyasal girdi kullanımını en aza indirir.

Üçüncü ilke **tarladan sofraya gıda güvenliği ve izlenebilirliktir**. Kalıntısız üretim, hasat sonrası soğuk zincir, hijyen (HACCP / İyi Tarım Uygulamaları) ve parti bazlı dijital kayıtlar; üreticinin hem tüketici sağlığı hem de ihracat pazarları karşısındaki teknik güvencesidir.

<!-- uaos:gorsel -->
![Hidroponik](../../../assets/lessons/hydroponics.webp)

> **🔎 Kavram Odağı · Hidroponik** — Hidroponik, toprak kullanmadan su içinde mineral besin çözümleri kullanarak bitki yetiştirme yöntemidir. Hidrokültürün bir alt kümesidir. Kara bitkileri mineral besin solüsyonunda veya perlit, çakıl, mineral yünü, genişletilmiş kil ve hindistan cevizi kabuğu gibi nötr bir ortamda kendi kökleri ile yetiştirilebilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hidroponik)
>
> *Görsel: NASA · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hydroponic_onions,_NASA_--_17_June_2004.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Modern seracılıkta kararlar sezgiden ziyade bitki besleme, enerji dengesi ve uzaktan algılama/sensör verilerini açıklayan nicel yasalara dayandırılır.

### 2.1. Liebig Minimum Yasası ve Besin Dengesi

Bir kültür bitkisinin gelişme hızını ve nihai verimini, ortamda bol miktarda bulunan diğer elementler değil, **ihtiyaca oranla miktarı en düşük olan sınırlayıcı faktör** belirler. Bu yasa gübrelemenin yalnızca azot ($N$) artırmakla sonuç vermeyeceğini; eksik kalan tek bir mikro elementin (örneğin demir, bor veya kalsiyum) ya da yetersiz ışığın tüm yatırımı darboğaza sokacağını hatırlatır.

### 2.2. Bitki Su İhtiyacı ($ET_c$) ve Buhar Basıncı Açığı (VPD)

Kültür bitkisinin günlük evapotranspirasyon (buharlaşma + terleme) kaynaklı net su gereksinimi, referans evapotranspirasyon ($ET_0$, $\text{mm/gün}$) ile bitki gelişim dönemine bağlı katsayının ($K_c$) çarpımıyla hesaplanır:

$$ET_c = K_c \cdot ET_0$$

Sera içi terleme itici gücünü doğrudan tanımlayan en önemli mikroiklim göstergesi ise doygun buhar basıncı ($e_s$) ile gerçek buhar basıncı ($e_a$) arasındaki fark olan **Buhar Basıncı Açığıdır (VPD)**:

$$\text{VPD} = e_s(T) \cdot \left(1 - \frac{\text{RH}}{100}\right)$$

VPD çok düşükse ($< 0{,}4\;\text{kPa}$) terleme durma noktasına gelir, kalsiyum taşınımı bozulur ve gri küf (*Botrytis*) riski fırlar; çok yüksekse ($> 1{,}6\;\text{kPa}$) bitki stomalarını kapatarak fotosentezi yavaşlatır.

### 2.3. NDVI Bitki Sağlığı İndeksi

Optik sensörler veya insansız hava araçlarıyla ölçülen yakın kızılötesi ($\mathrm{NIR}$) ve kırmızı ($\mathrm{RED}$) bant yansımaları üzerinden yaprak klorofil yoğunluğu ve stres durumu izlenir:

$$\mathrm{NDVI} = \frac{\mathrm{NIR} - \mathrm{RED}}{\mathrm{NIR} + \mathrm{RED}}$$

Sağlıklı ve yoğun yaprak dokusu kırmızı ışığı fotosentez için soğururken yakın kızılötesini güçlü yansıtır; dolayısıyla değer $+0{,}6$ ile $+0{,}9$ bandına yaklaşır.

| Parametre / Yasa | Biçimsel Bağıntı | İdeal Örtüaltı Aralığı | Sapma / Stres Etkisi |
| :--- | :--- | :--- | :--- |
| Liebig Minimum Yasası | Verim = $\min_i(\text{Faktör}_i)$ | Dengeli EC ($2{,}0\text{–}3{,}0\;\text{dS/m}$), pH ($5{,}5\text{–}6{,}2$) | Çiçek burnu çürüklüğü, kloroz |
| Bitki Su İhtiyacı | $ET_c = K_c \cdot ET_0$ | Günlük $\%20\text{–}30$ drenaj oranı (topraksız) | Tuz birikimi veya kök hipoksisi |
| Buhar Basıncı Açığı | $\text{VPD} = e_s(1 - \text{RH}/100)$ | $0{,}8\text{–}1{,}2\;\text{kPa}$ (vejetatif/generatif) | Fungal hastalık veya stoma kapanması |
| NDVI İndeksi | $(\mathrm{NIR}-\mathrm{RED})/(\mathrm{NIR}+\mathrm{RED})$ | $0{,}65\text{–}0{,}90$ (aktif kanopi) | Erken su/azot stresi veya hastalık |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Başarılı bir sera üretim sezonu, dikimden aylar önce yapılan iklim/su analizi ve hijyen hazırlığıyla başlar; sezon boyunca sensör geri bildirimiyle sürekli ayarlanan kapalı bir kontrol döngüsü şeklinde sürdürülür.

```mermaid
flowchart LR
    A["Su/Toprak Analizi & Çeşit Seçimi"] --> B["Fide Dikimi & Sera Hijyeni"]
    B --> C["Fertigasyon (EC/pH) & İklim Kontrolü"]
    C --> D["Biyolojik Mücadele & Kültürel Bakım"]
    D --> E["Hasat, Boylama & Soğuk Zincir"]
    E --> F["İzlenebilirlik & Sezon Sonu Dezenfeksiyon"]
    C -->|"VPD / EC Sapması"| G["Havalandırma / Gübreleme Ayarı"]
```

---

## 4. Adım Adım Çözümlü Örnek: $1\,000\;\text{m}^2$ Domates Serasında Günlük Sulama ve VPD Analizi

**Vaka Tanımı:** Akdeniz iklim kuşağındaki $1\,000\;\text{m}^2$ büyüklüğünde bir cam serada topraksız domates yetiştiriciliği yapılmaktadır. Orta gelişim dönemindeki bitki katsayısı $K_c = 1{,}15$, dış/iç radyasyona bağlı ölçülen referans evapotranspirasyon $ET_0 = 4{,}0\;\text{mm/gün}$ ve hedeflenen drenaj oranı $\%25$'tir. Öğle saatlerinde sera içi sıcaklık $T = 26\,^\circ\text{C}$ ($e_s \approx 3{,}36\;\text{kPa}$) ve bağıl nem $\text{RH} = \%70$ ölçülmüştür.

**Adım 1 — Net Günlük Su Tüketimi ($ET_c$):**
$$ET_c = K_c \cdot ET_0 = 1{,}15 \times 4{,}0 = 4{,}6\;\text{mm/gün}$$
$1\;\text{mm}$ su katmanının $1\;\text{m}^2$ alanda $1\;\text{L}$ suya karşılık geldiğini hatırlayarak $1\,000\;\text{m}^2$ sera için net tüketim:
$$V_{\text{net}} = 4{,}6\;\text{L/m}^2 \times 1\,000\;\text{m}^2 = 4\,600\;\text{L/gün}$$

**Adım 2 — $\%25$ Drenaj Payı ile Brüt Sulama Miktarı:** Kök ortamında tuz birikimini önlemek için verilen suyun $\%75$'i bitki tarafından alınmalı, $\%25$'i drenaj olarak akmalıdır:
$$V_{\text{brüt}} = \frac{V_{\text{net}}}{1 - 0{,}25} = \frac{4\,600}{0{,}75} \approx 6\,133\;\text{L/gün}$$
Serada toplam $2\,500$ bitki varsa bitki başına günlük verilecek besin çözeltisi miktarı $6\,133 / 2\,500 \approx 2{,}45\;\text{L/bitki/gün}$ olarak planlanır ve radyasyon toplamına göre $10\text{–}12$ küçük öğüne bölünür.

**Adım 3 — Buhar Basıncı Açığı (VPD) ve Mikroklima Değerlendirmesi:**
$$\text{VPD} = 3{,}36 \times \left(1 - \frac{70}{100}\right) = 3{,}36 \times 0{,}30 \approx 1{,}01\;\text{kPa}$$

**Yorum:** Hesaplanan $\text{VPD} = 1{,}01\;\text{kPa}$ değeri domatesin aktif terleme ve çiçek tutumu için son derece dengeli optimum pencere ($0{,}8\text{–}1{,}2\;\text{kPa}$) içindedir. Buna karşılık gece saatlerinde sıcaklık $16\,^\circ\text{C}$'ye ($e_s = 1{,}82\;\text{kPa}$) düşerken bağıl nem $\%92$'ye yükselirse $\text{VPD} = 0{,}15\;\text{kPa}$ olur; bu durum yaprak yüzeyinde çiy oluşumunu ve fungal hastalık salgınını tetikler.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Seracılıkta sık yapılan yanılgılardan ilki, "bağıl nemin tek başına bitkideki terleme stresini açıkladığı" düşüncesidir. Oysa $\%70$ bağıl nem, $15\,^\circ\text{C}$'de oldukça nemli ve durgun bir ortam ($\text{VPD} \approx 0{,}51\;\text{kPa}$) anlamına gelirken $35\,^\circ\text{C}$'de son derece kurutucu bir buharlaşma talebi ($\text{VPD} \approx 1{,}69\;\text{kPa}$) doğurur. Bilimsel iklim kontrolü her zaman sıcaklık ve nemi birleştiren VPD üzerinden yapılmalıdır.

İkinci yanılgı, topraksız tarımda drenaj suyunun "israf" olduğunu sanarak sulamayı drenaj sıfırlanacak kadar kısmaktır. Sıfır drenaj uygulandığında bitkinin almadığı sodyum, klorür ve fazla sülfat iyonları kokopit veya kaya yünü bloğunda hızla birikir, kök bölgesi EC değeri kritik eşiğin üstüne çıkar ve ozmotik stres verimi düşürür. Üçüncü yanılgı ise "daha fazla gübre vermenin daha fazla ürün getireceği" yaklaşımıdır; Liebig yasası ve tuzluluk sınırı nedeniyle aşırı gübreleme hem yeraltı suyunu kirletir hem de bitkide kök yanıklığı ve meyvede kalite kaybına yol açar.

---

## 6. Öz Değerlendirme Soruları

1. Bir serada drenaj suyunun EC değeri verilen besin çözeltisinin EC değerinden sürekli $1{,}5\;\text{dS/m}$ daha yüksek ölçülüyorsa kök ortamında ne olmaktadır ve ilk hangi ayar değiştirilmelidir?  
   *İpucu:* Bitkinin sudan daha fazla mı yoksa besinden daha fazla mı çekim yaptığını ve drenaj oranını düşünün.
2. Kış aylarında ısı kaybını önlemek için havalandırmayı tamamen kapalı tutmak neden sabah saatlerinde fungal hastalıkları artırır?  
   *İpucu:* VPD değerinin ve yaprak çiy noktası sıcaklığının değişimini açıklayın.
3. Liebig Minimum Yasası’na göre toprakta potasyum ve fosfor fazlayken yalnızca kalsiyum taşınımı aksarsa domates meyvesinde hangi fizyolojik bozukluk görülür?  
   *İpucu:* Terleme ile meyveye taşınan hareketsiz elementi ve çiçek burnu bölgesini hatırlayın.
4. $ET_c = K_c \cdot ET_0$ denkleminde fide döneminden meyve olgunlaşma dönemine geçerken $K_c$ katsayısının nasıl değişmesi beklenir?  
   *İpucu:* Yaprak alan indeksinin (LAI) ve ışık kesişiminin zamanla artışını yorumlayın.
5. NDVI değerinin bir sera parselinde iki hafta içinde $0{,}82$'den $0{,}51$'e düşmesi hangi olası nedenlerle açıklanabilir?  
   *İpucu:* Klorofil kaybı, kök hastalığı, sulama arızası veya azot noksanlığını birlikte değerlendirin.

---

## Kaynakça

1. Taiz, L., Zeiger, E., Møller, I. M., & Murphy, A. (2015). *Plant Physiology and Development* (6th ed.). Sinauer Associates.
2. Weil, R. R., & Brady, N. C. (2017). *The Nature and Properties of Soils* (15th ed.). Pearson.
3. Resh, H. M. (2013). *Hydroponic Food Production* (7th ed.). CRC Press.
4. Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998). *Crop Evapotranspiration — Guidelines for Computing Crop Water Requirements* (FAO Irrigation and Drainage Paper 56).
5. T.C. Tarım ve Orman Bakanlığı. *İyi Tarım Uygulamaları (İTU) ve Örtüaltı Kayıt Sistemi Rehberi*.
