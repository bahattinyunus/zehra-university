[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Jeoloji Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Jeoloji Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygarlık jeolojik rızaya dayanarak var olur; bu rıza haber verilmeksizin değişebilir.” — **Will Durant***

Bu modül, **Jeoloji Mühendisliği** disiplinini ayakta tutan temel aksiyomları, stratigrafik ve tektonik okuma ilkelerini, hidrojeoloji ve zemin mekaniğinin fiziksel yasalarını ve saha etüdünün belirsizlik yönetimi kültürünü tanıtmaktadır. Barajlardan tünellere, yüksek yapılardan yeraltı suyu yönetimine ve doğal afet (deprem, heyelan, sıvılaşma) risk analizine kadar her mühendislik projesi yerkürenin heterojen, kırıklı ve zamanla değişen doğası üzerine oturur. Kademe 02–04 arasındaki yapısal jeoloji, mühendislik jeolojisi, hidrojeoloji, mineraloji-petrografi ve sondaj/karot değerlendirme dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Jeoloji mühendisliğinin epistemolojisi, **"gözle görülmeyen yeraltı yapısını sınırlı yüzey mostraları ve noktasal sondaj verilerinden bilimsel çıkarımlarla inşa etmek"** problemidir. Bir makine mühendisi çalıştığı çeliği fabrikada standartlaştırır; oysa jeoloji mühendisi doğanın milyonlarca yılda oluşturduğu kıvrımlı, faylı, ayrışmış ve su doygun bir ortamı olduğu hâliyle tanımak zorundadır. Bu gerçeklik üç çekirdek epistemik ilkeyi doğurur.

İlk ilke **jeolojik zaman, üniformiteryenizm ve yapısal süreksizlik okuryazarlığıdır**. *"Bugün geçmişin anahtarıdır"* ilkesi (James Hutton & Charles Lyell), günümüzdeki aşınma, çökelme ve tektonik süreçleri izleyerek geçmişteki kayaç oluşumlarını çözümlemeyi sağlar. Bir kayaç kütlesinin mühendislik davranışını çoğu zaman sağlam kayaç bloğunun dayanımından çok içindeki çatlak, tabaka düzlemi, foliasyon ve fay zonları belirler.

İkinci ilke **saha doğruluğu, karot kalitesi (RQD) ve veri belirsizliğinin sayısallaştırılmasıdır**. Haritalama, sondaj loglaması, jeofizik kesitler ve laboratuvar deneyleri birbirini tamamlayan kanıt katmanlarıdır. Eksik veya temsil gücü zayıf bir zemin etüdü üzerine kurulan en gelişmiş yapısal çözümleme bile ("çöp girerse çöp çıkar") yanlış temel ve ağır hasar riski üretir.

Üçüncü ilke **doğal afet direnci ve sürdürülebilir yeraltı kaynağı yönetimidir**. Deprem sıvılaşması, şev duraysızlığı, karstik çökme ve yeraltı suyu kirliliği yalnızca doğal olaylar değil, yanlış arazi kullanım kararlarıyla birleştiğinde mühendislik felaketine dönüşen tehlikelerdir.

<!-- uaos:gorsel -->
![Çekirdek numunesi](../../../assets/lessons/core_sample.webp)

> **🔎 Kavram Odağı · Çekirdek numunesi** — Çekirdek numunesi, belirli makinelerin yardımıyla yer kabuğunun delinmesi ile alınan bir numunedir. Jeolojik araştırmalarda kullanılmaktadır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C3%87ekirdek_numunesi)
>
> *Görsel: Blastcube · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Diamond_Core.jpeg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

Jeoloji mühendisliği, klasik stratigrafi aksiyomlarını (Süperpozisyon, Orijinal Yataylık, Yanal Devamlılık ve Kesişen İlişkiler Yasası) zemin/kaya mekaniği ve yeraltı suyu akış yasalarıyla birleştirir.

### 2.1. Terzaghi Efektif Gerilme İlkesi

Suya doygun bir zeminin kayma dayanımı ve sıkışma davranışı toplam gerilmeden ($\sigma$) değil, **efektif gerilmeden** ($\sigma'$) sorumlu olup boşluk suyu basıncı ($u$) arttıkça tane teması zayıflar:

$$\sigma' = \sigma - u$$

Deprem sırasında suya doygun gevşek kumlarda boşluk suyu basıncı $u$ toplam gerilmeye ($\sigma$) yaklaştığında $\sigma' \to 0$ olur ve zemin taşıma gücünü aniden yitirerek **sıvılaşma (liquefaction)** davranışı gösterir.

### 2.2. Darcy Yeraltı Suyu Akış Yasası

Gözenekli ortamda (kum, çakıl, çatlaklı kayaç) laminer yeraltı suyu akış debisi ($Q$), hidrolik iletkenlik ($K$, $\text{m/s}$), kesit alanı ($A$) ve hidrolik eğimin ($i = \Delta h / L$) çarpımına eşittir:

$$Q = K \cdot i \cdot A = -K A \frac{dh}{dl}$$

Yüzey drenajı ve taşkın kanalları değerlendirilirken ise açık kanal **Manning** bağıntısı ($V = \frac{1}{n} R_h^{2/3} S_0^{1/2}$) tamamlayıcı araç olarak kullanılır.

### 2.3. Kayaç Kalite Göstergesi (RQD — Rock Quality Designation)

Karot sondajlarında alınan sağlam ve boyu $10\;\text{cm}$ ($100\;\text{mm}$) veya daha uzun kayaç parçalarının toplam boyunun, toplam ilerleme (run) boyuna oranı kayaç kütlesinin kırıklılık düzeyini ölçer:

$$\text{RQD}\;(\%) = \frac{\sum L_{\text{parça} \ge 10\text{ cm}}}{L_{\text{toplam ilerleme}}} \times 100$$

| Yasa / Gösterge | Biçimsel Bağıntı | Tipik Mühendislik Aralığı | Risk / Yorum |
| :--- | :--- | :--- | :--- |
| Terzaghi Efektif Gerilme | $\sigma' = \sigma - u$ | $\sigma' > 0$ (taşıyıcı zemin) | $u \to \sigma$ iken sıvılaşma/heyelan |
| Darcy Yasası | $Q = K \cdot i \cdot A$ | Kum $K \approx 10^{-4}\text{–}10^{-2}\;\text{m/s}$ | Kil $K < 10^{-8}\;\text{m/s}$ (geçirimsiz) |
| RQD Karot Kalitesi | $(\sum L_{\ge 10\text{cm}} / L_{\text{top}}) \times 100$ | $>\%75$ İyi; $<\%25$ Çok zayıf | Tünel tahkimat sınıfını belirler |
| Süperpozisyon İlkesi | Alt katman = daha yaşlı | Bozulmamış tortul istif | Ters fay/devrik kıvrımda tersine döner |
| Mohr–Coulomb Kriteri | $\tau_f = c' + \sigma' \tan\phi'$ | Kayma dayanımı zarfı | Şev ve temel göçme hesabı |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Bir mühendislik jeolojisi etüdü; literatür ve uydu/hava fotoğrafı ön incelemesinden saha haritalamasına, sondaj/jeofizik çalışmalara ve nihai geoteknik tasarım parametrelerinin üretilmesine kadar ilerler.

```mermaid
flowchart LR
    A["Literatür, Uzaktan Algılama & Saha Haritalama"] --> B["Jeofizik Etüt & Karotlu Sondaj Planı"]
    B --> C["Karot Loglama (RQD) & Örnek Alma"]
    C --> D["Laboratuvar Deneyleri (c', phi', K)"]
    D --> E["3B Yeraltı Modeli & Afet Risk Analizi"]
    E --> F["Zemin / Tünel / Akifer Raporu & İzleme"]
    D -->|"Beklenmedik Fay / Karst"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Karot RQD Analizi, Efektif Gerilme ve Akifer Debi Hesabı

**Vaka Tanımı:** Bir baraj aks yerinde yapılan NX çaplı karot sondajında $L_{\text{top}} = 1{,}50\;\text{m}$ ($150\;\text{cm}$) uzunluğundaki bir ilerlemede sağlam olarak ölçülen karot parçalarının boyları şöyledir: $28\;\text{cm}$, $14\;\text{cm}$, $7\;\text{cm}$, $22\;\text{cm}$, $9\;\text{cm}$, $31\;\text{cm}$, $6\;\text{cm}$ ve $18\;\text{cm}$ (kalan $15\;\text{cm}$ kırıklı/kayıptır). (a) RQD değerini hesaplayıp kayaç kalitesini sınıflandırınız. (b) Aynı sahadaki bir kum katmanında $z = 10\;\text{m}$ derinlikte yeraltı suyu seviyesi $z_w = 2\;\text{m}$ derinliktedir. Zeminin doğal birim hacim ağırlığı $\gamma = 19\;\text{kN/m}^3$, doygun birim hacim ağırlığı $\gamma_{\text{sat}} = 20\;\text{kN/m}^3$ ve suyun $\gamma_w = 9{,}81\;\text{kN/m}^3$ ise $10\;\text{m}$'deki efektif düşey gerilme ($\sigma'_v$) nedir? (c) $A = 400\;\text{m}^2$ kesitli, $K = 2 \times 10^{-4}\;\text{m/s}$ iletkenlikli kum akiferinde $200\;\text{m}$ mesafede $\Delta h = 4\;\text{m}$ yük kaybı varsa Darcy debisi kaç $\text{L/s}$'dir?

**Adım 1 — RQD Hesabı:** Yalnızca $10\;\text{cm}$ ve üzerindeki parçalar toplanır ($7$, $9$ ve $6\;\text{cm}$ dışlanır):
$$\sum L_{\ge 10\text{cm}} = 28 + 14 + 22 + 31 + 18 = 113\;\text{cm}$$
$$\text{RQD} = \frac{113}{150} \times 100 \approx \%75{,}3 \implies \text{"İyi" kayaç kalitesi (}\%75\text{–}90\text{)}$$

**Adım 2 — $10\;\text{m}$ Derinlikte Toplam, Boşluk Suyu ve Efektif Gerilme:**
- Toplam gerilme: $2\;\text{m}$ doygun üstü + $8\;\text{m}$ doygun katman:
  $$\sigma_v = (2 \times 19) + (8 \times 20) = 38 + 160 = 198\;\text{kPa}$$
- Boşluk suyu basıncı ($8\;\text{m}$ su sütunu):
  $$u = 8 \times 9{,}81 = 78{,}48\;\text{kPa}$$
- Efektif gerilme (Terzaghi):
  $$\sigma'_v = 198 - 78{,}48 = 119{,}52\;\text{kPa}$$

**Adım 3 — Darcy Yeraltı Suyu Debisi:** Hidrolik eğim $i = \Delta h / L = 4 / 200 = 0{,}02$:
$$Q = K \cdot i \cdot A = (2 \times 10^{-4}) \times 0{,}02 \times 400 = 1{,}6 \times 10^{-3}\;\text{m}^3/\text{s} = 1{,}6\;\text{L/s}$$

**Yorum:** RQD değeri iyi kayaç sınıfının hemen sınırındadır; ancak karot eklemlerindeki kil dolgu durumu veya eklem yönelimi de mutlaka RMR/Q-sistemi sınıflamasında birlikte kontrol edilmelidir. Benzer biçimde su seviyesi yüzeye yükselirse ($\sigma'_v$ düşer) zemin taşıma kapasitesi belirgin biçimde zayıflayacaktır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Jeoloji mühendisliğinde sık rastlanan bir yanılgı, **"yüksek RQD değerinin kaya kütlesinin kesinlikle sağlam ve kazıya uygun olduğunu"** sanmaktır. Oysa RQD, eklem aralarındaki kil dolgularını, pürüzlülüğü, su basıncını ve eklemin şev/tünel eksenine göre tehlikeli yönelimini görmez. Dikey olarak çok iyi karot veren ($\%90$ RQD) bir kireçtaşı, eğimli kaygan bir tabaka düzlemi boyunca dev bir heyelana neden olabilir.

İkinci yanılgı, **"kayaç veya zemin içindeki tüm suyun statik yük olarak yalnızca ağırlık eklediğini"** düşünmektir. Oysa Terzaghi ilkesine göre artan boşluk suyu basıncı efektif gerilmeyi düşürerek kayma direncini kemirir; çoğu heyelan depremden değil, şiddetli yağış sonrası düşen efektif gerilmeden doğar. Üçüncü yanılgı ise "depremin yalnızca aktif fay hattının tam üstündeki binaları yıkacağı" sanısıdır; yumuşak ve suya doygun alüvyon havzalar (basen büyütmesi ve sıvılaşma), faya onlarca kilometre uzakta bile ağır yıkım yaratabilir.

---

## 6. Öz Değerlendirme Soruları

1. Şiddetli yağış sonrasında bir yamaçta yeraltı suyu seviyesi yükseldiğinde Terzaghi ve Mohr–Coulomb bağıntılarına göre şev güvenlik sayısı nasıl değişir?  
   *İpucu:* $u$ artışı → $\sigma'$ düşüşü → $\tau_f$ azalması zincirini kurun.
2. Süperpozisyon yasasının geçerli olmadığı bir yapısal jeoloji örneği veriniz.  
   *İpucu:* Bindirme/ters fay veya devrik kıvrımları açıklayın.
3. Sondaj karotunda $1{,}0\;\text{m}$ ilerlemede her biri $8\;\text{cm}$ uzunluğunda $12$ adet sağlam silindirik parça alınmışsa RQD değeri yüzde kaçtır?  
   *İpucu:* $10\;\text{cm}$ eşik kuralını kesin uygulayın.
4. Darcy yasası geniş karstik kireçtaşı mağaralarındaki hızlı türbülanslı yeraltı suyu akışında neden geçerliliğini yitirir?  
   *İpucu:* Laminer ve düşük Reynolds sayılı gözenekli ortam varsayımını hatırlayın.
5. Aynı derinlikte iki farklı binadan biri sağlam ana kaya üzerinde, diğeri suya doygun gevşek kum üzerinde bulunuyorsa depremde neden farklı hasar riski taşırlar?  
   *İpucu:* Zemin büyütmesi ve sıvılaşma kavramlarını karşılaştırın.

---

## Kaynakça

1. Das, B. M., & Sobhan, K. (2018). *Principles of Geotechnical Engineering* (9th ed.). Cengage Learning.
2. Waltham, T. (2009). *Foundations of Engineering Geology* (3rd ed.). CRC Press.
3. Fetter, C. W. (2014). *Applied Hydrogeology* (4th ed.). Pearson.
4. Deere, D. U., & Deere, D. W. (1988). *The Rock Quality Designation (RQD) Index in Practice*. ASTM STP 984.
5. Marshak, S. (2018). *Essentials of Geology* (6th ed.). W. W. Norton & Company.
