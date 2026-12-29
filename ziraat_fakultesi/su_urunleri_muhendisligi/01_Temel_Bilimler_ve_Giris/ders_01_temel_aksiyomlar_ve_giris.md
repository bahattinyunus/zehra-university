[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Su Ürünleri Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Su Ürünleri Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Dünya nüfusunun kaliteli hayvansal protein ihtiyacının yarısından fazlası artık doğal avcılıktan değil, **su ürünleri yetiştiriciliğinden (akuakültür)** karşılanmaktadır. Doğal deniz ve tatlı su stoklarının sürdürülebilir taşıma sınırlarına dayanması nedeniyle su ürünleri mühendisliği; hem vahşi stokların bilimsel balıkçılık yönetimiyle korunmasını hem de karada ve denizde düşük çevresel etkili, yüksek refah standartlı yetiştiricilik sistemlerinin tasarımını üstlenir. Su, kara hayvanlarının yaşadığı havadan çok daha yoğun ve oksijen açısından çok daha fakir bir ortam olduğundan, bir su ürünleri mühendisi aslında **canlı organizmalar için su kalitesi, gaz transferi, biyofiltre ve beslenme mühendisliği** yapar. Bu modül, **Su Ürünleri Mühendisliği** disiplinini ayakta tutan temel aksiyomları, su kimyası yasalarını, yem değerlendirme denklemlerini ve sürdürülebilir üretim ilkelerini tanıtır.

---

## 1. Epistemik Çekirdek İlkeler ve Akuakültür Etiği

Su ürünleri üretiminde başarılı bir işletme “balık yetiştirmekten” önce “**su yetiştirmeyi**” öğrenir; su kalitesi bozulduğunda en pahalı yem veya genetik hat dahi stresi ve hastalığı önleyemez.

İlk ilke **verim ve sucul ekosistem dengesi**dir. Doğal stoklardan aşırı avcılık veya kafes altı organik yük birikimi (**ötrofikasyon**) üretim tabanını kendi eliyle tüketmek demektir. Taşıma kapasitesi hesapları, besin maddesi (azot ve fosfor) kütle dengesi ve biyoçeşitlilik izlemi her tesis tasarımının temel kısıtıdır.

İkinci ilke **biyogüvenlik, hayvan refahı ve entegre hastalık yönetimi**dir. Yüksek stok yoğunluğunda bir bakteri veya parazit hızla salgına dönüşür; antibiyotik bağımlılığı yerine karantina, aşıleme, uygun stok yoğunluğu, yüksek oksijen doygunluğu ve biyolojik kontrol (ör. deniz kafeslerinde temizleyici balık kullanımı) esas alınır.

Üçüncü ilke **sudan sofraya soğuk zincir ve gıda güvenliği (HACCP)**dir. Balık ve kabuklular yüksek su aktivitesi ve doymamış yağ asitleri nedeniyle en çabuk bozulan gıdalardır; hasat anından itibaren kesintisiz buz/soğuk zincir (`0–2 °C`), histamin/mikrobiyal kontrol ve izlenebilirlik zorunludur.

<!-- uaos:gorsel -->
![Balık yetiştiriciliği](../../../assets/lessons/fish_farming.webp)

> **🔎 Kavram Odağı · Balık yetiştiriciliği** — Balık yetiştiriciliği, binlerce yıldan beri bilinen, bir tarım koludur. Dünyada en çok sazan ve alabalık yetiştiriciliği yapılmaktadır. Türkiye'de son 10 yılda Balık yetiştiriciliği 2 kat artmıştır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bal%C4%B1k_yeti%C5%9Ftiricili%C4%9Fi)
>
> *Görsel: Jebulon, edited by Bammesk · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Fish_farm_Amarynthos_Euboea_Greece_-_edit1.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Akuakültür Üretim Sistemlerinin Mühendislik Karşılaştırması

| Üretim Sistemi | Su Kullanımı / Değişim | Stok Yoğunluğu ($\text{kg/m}^3$) | Başlıca Enerji ve Ekipman İhtiyacı | Temel Avantaj ve Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Toprak Havuzlar (Ekstansif/Yarı Entansif)** | Düşük–Orta (buharlaşma/sızma telafisi) | $0.5\text{–}3$ | Düşük (yerçekimi, gerekirse çarklı havalandırıcı) | Düşük enerji maliyeti; hava koşullarına ve alg patlamalarına açıklık |
| **Akarsu / Beton Kanallar (Flow-Through)** | Çok yüksek (sürekli temiz su girişi) | $15\text{–}40$ | Düşük–Orta (su seviyesi, oksijen takviyesi) | Alabalık gibi soğuk su türlerine ideal; nehir debisi/kuraklık hassasiyeti |
| **Açık Deniz Ağ Kafesleri** | Doğal akıntıyla sürekli yenilenme | $15\text{–}25$ | Orta (tekne, yemleme mavnası, ağ bakımı) | Yüksek ölçek ekonomisi (levrek/çipura/somon); fırtına ve bentik etki riski |
| **Kapalı Devre Akuakültür (RAS)** | Çok düşük (%90–99 yeniden kullanım) | $40\text{–}100+$ | **Çok yüksek** (pompa, tambur filtre, biyofiltre, $\mathrm{O}_2$, UV) | Tam iklim/biyogüvenlik kontrolü; elektrik kesintisinde **dakikalar içinde** kayıp riski |

---

## 3. Temel Yasalar, Biçimsel Modeller ve Aksiyomlar

### 3.1 Yem Değerlendirme Oranı (FCR)
Akuakültür işletme maliyetinin yaklaşık **`%50–70`’i yemden** kaynaklanır. Verimliliğin altın göstergesi **FCR** (*Feed Conversion Ratio*):

$$\mathrm{FCR} = \frac{\text{Verilen Toplam Yem Kütlesi (kg)}}{\text{Net Canlı Ağırlık Artışı (kg)}}$$

Balıklar soğukkanlı (ektotermik) ve suda yerçekimine karşı yüzme avantajına sahip oldukları için sığır (`~6–8`) veya tavuk (`~1.7–2.0`) üretimine göre çok daha verimli yem çevirimi sunarlar; entansif somon, alabalık ve levrek yetiştiriciliğinde tipik ekonomik FCR **`1.1–1.5`** aralığındadır. Aşırı yemleme yalnızca FCR’yi bozmaz, yenmeyen yem dipte çürüyerek oksijeni tüketir ve amonyağı yükseltir.

### 3.2 Çözünmüş Oksijen (DO), Sıcaklık ve Amonyak Dengesi
Soğuk suda oksijenin çözünürlüğü yüksektir; su ısındıkça Henry Yasası gereği hem çözünürlük düşer hem de balığın metabolik oksijen ihtiyacı artar. Ayrıca balıkların solungaçlarından attığı **Toplam Amonyak Azotu (TAN)** iki formda dengededir:

$$\mathrm{TAN} = \mathrm{NH}_3\text{ (toksik, iyonlaşmamış)} + \mathrm{NH}_4^+\text{ (görece zararsız, iyonlaşmış)}$$

Bu dengeyi **pH ve sıcaklık** belirler: pH yükseldikçe ve su ısındıkça toksik $\mathrm{NH}_3$ oranı üstel olarak artar. Örneğin `pH = 7.0`’da güvenli görünen bir TAN derişimi, alg fotosentezi yüzünden öğleden sonra `pH = 8.5`’e çıktığında ölümcül düzeye ulaşabilir.

### 3.3 Lojistik Stok Büyüme Yasası ve MSY (Doğal Stoklar)
Doğal balıkçılık yönetiminde bir stokun biyokütle değişimi, taşıma kapasitesi ($K$) ve içsel büyüme hızı ($r$) ile **Schaefer modeli**ne göre yazılır:

$$\frac{dB}{dt} = r B \left(1 - \frac{B}{K}\right) - H$$

Uzun vadede sürdürülebilir en yüksek av miktarı olan **Maksimum Sürdürülebilir Ürün ($\mathrm{MSY}$)**, biyokütle $B = K/2$ iken elde edilir ($\mathrm{MSY} = rK/4$); ancak ekosistem belirsizlikleri nedeniyle ihtiyatlı balıkçılık politikası daima bu eşiğinin altında av kotası (*precautionary approach*) uygular.

### 3.4 Liebig Minimum Yasası (Sınırlayıcı Faktör)
Tıpkı tarlada olduğu gibi havuz ve tanklarda da büyümeyi ve sağlığı **en kısıtlı çevresel faktör** (çoğu zaman çözünmüş oksijen, ardından toksik amonyak eşiği veya su sıcaklığı) sınırlar.

---

## 4. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Su Kaynağı & Tür Seçimi"] --> B["Tesis / Kafes / RAS Tasarımı"]
    B --> C["Yemleme, Oksijen, Biyofiltre & Biyogüvenlik"]
    C --> D["Hasat, Hızlı Soğutma & Soğuk Zincir"]
    D --> E["Kalite Kontrol (HACCP) & İzlenebilirlik"]
    E -->|"Sertifikasyon & Çevre İzlemi"| A
```

---

## 5. Adım Adım Çözümlü Mühendislik Problemi: FCR ve Amonyak (TAN) Yükü Hesabı

**Senaryo:** Bir kapalı devre alabalık yetiştiriciliği (`RAS`) tankında **1.000 kg** balık biyokütlesi bulunmaktadır. Balıklara günlük biyokütlenin **`%1.5`’i** kadar, **`%42` ham proteinli** yem verilmektedir. Bu sistemin (a) günlük toplam yem miktarını, (b) beklenen $\mathrm{FCR} = 1.25$ varsayımıyla günlük net biyokütle artışını ve (c) yaklaşık amonyak azotu üretimini (kural olarak her $1\text{ kg}$ yemde protein oranına göre yaklaşık $0.092 \times P_{\text{oran}}$ kg TAN üretilir, burada $P_{\text{oran}} = 0.42$ alındığında yem kg’ı başına ≈ `38.6 g TAN`) hesaplayınız.

**Adım 1 — Günlük Yem Miktarı:**

$$M_{\text{yem}} = 1000\text{ kg} \times 0.015 = 15.0\text{ kg yem/gün}$$

**Adım 2 — Beklenen Günlük Canlı Ağırlık Artışı:**

$$\Delta B = \frac{M_{\text{yem}}}{\mathrm{FCR}} = \frac{15.0}{1.25} = 12.0\text{ kg balık/gün}$$

**Adım 3 — Biyofiltrenin Günlük Amonyak Azotu (TAN) Yükü:**

$$M_{\text{TAN}} = 15.0\text{ kg yem/gün} \times 0.0386\text{ kg TAN/kg yem} \approx \mathbf{0.579\text{ kg TAN/gün}\; (579\text{ g/gün})}$$

**Adım 4 — Mühendislik Tasarım Kararı:** Nitrifikasyon bakterileri (*Nitrosomonas* ve *Nitrobacter*) bu `579 g` amonyağı önce nitrite ($\mathrm{NO}_2^-$, o da toksiktir!) sonra göreli olarak zararsız nitrata ($\mathrm{NO}_3^-$) dönüştürür. Eğer biyofiltrenin tipik dönüşüm kapasitesi **$0.5\text{ g TAN}/(\text{m}^2\cdot\text{gün})$** ise, sistemin ihtiyaç duyduğu minimum **aktif biyofiltre yüzey alanı**:

$$A_{\text{filtre}} = \frac{579}{0.5} = \mathbf{1158\text{ m}^2}$$

Örneğin spesifik yüzey alanı $500\text{ m}^2/\text{m}^3$ olan bir `MBBR` (hareketli yatak biyofiltre) medyası kullanılıyorsa yaklaşık **$2.32\text{ m}^3$** medya (güvenlik payıyla **en az $3.0\text{ m}^3$**) tanka yüklenmelidir. Ayrıca nitrifikasyon alkalinite tükettiği için suyun `pH` dengesi sodyum bikarbonatla tamponlanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Daha Fazla Yem Verirsem Balık Daha Hızlı Büyür” Hatası:** Balığın sindirim ve metabolik sınırının üzerindeki yem su dibine çökerek hem doğrudan para kaybı yaratır hem de oksijeni tüketip amonyak patlaması doğurur.
2. **“Berrak Su = Güvenli Su” İnanışı:** Yüksek düzeyde renksiz ve kokusuz toksik amonyak ($\mathrm{NH}_3$) veya nitrit ($\mathrm{NO}_2^-$) içeren bir tank kristal gibi berrak görünebilir; yalnızca kimyasal test kiti/sensör gerçeği söyler.
3. **“RAS Sistemleri Sıfır Çevresel Etkiye Sahiptir” Yanılgısı:** Su tüketimini %90+ azaltsa da pompalama, havalandırma ve iklimlendirme için yüksek elektrik enerjisi harcar; temiz enerjiyle beslenmediğinde karbon ayak izi deniz kafeslerini aşabilir.
4. **“Doğal Stoklardaki MSY Her Yıl Sabit ve Güvenlidir” Düşüncesi:** İklim anomalileri, su sıcaklığı değişimleri ve genç birey katılımındaki dalgalanmalar taşıma kapasitesi ($K$) ile büyüme hızını ($r$) sürekli kaydırır; MSY’nin hemen altında ihtiyatlı kota belirlenmelidir.

---

## 7. Öz Değerlendirme Soruları

1. Yukarıdaki `RAS` tasarım probleminde yemdeki protein oranı `%42`’den `%48`’e yükseltilseydi biyofiltreye binen günlük TAN yükü nasıl değişirdi?
   *İpucu: $0.092 \times 0.48 \approx 0.0442\text{ kg TAN/kg yem}$ üzerinden yeni toplam yükü hesaplayın.*
2. Açık bir sazan havuzunda yaz aylarında güneş battıktan hemen önceki şafak saatlerinde neden toplu balık ölümleri riski en yüksek düzeye çıkar?
   *İpucu: Gece boyunca duran fotosentez, hem balıkların hem alglerin kesintisiz solunum tüketimini düşünün.*
3. `TAN` derişimi sabitken suyun `pH` değerinin `7.0`’dan `8.5`’e çıkması balık sağlığı açısından neden akut zehirlenmeye dönüşebilir?
   *İpucu: Toksik iyonlaşmamış $\mathrm{NH}_3$ fraksiyonunun pH artışıyla büyümesini açıklayın.*
4. Bir balıkçılık yönetim otoritesi neden teorik $\mathrm{MSY}$ değerinin tam %100’ü yerine genellikle %70–80’ini toplam izin verilebilir av (TAC) olarak belirler?
   *İpucu: Model belirsizliği, iklim şokları ve stok çökme asimetrisini yorumlayın.*
5. Su ürünlerinde *hasat sonrası ilk 2 saat içinde* buz/soğuk zincir kırılırsa gıda güvenliği ve pazar değeri bakımından hangi riskler doğar?
   *İpucu: Mikrobiyal çoğalma, enzimatik bozulma ve skombroid balıklarda histamin oluşumunu belirtin.*

---

## Kaynakça

- Boyd, C. E. & Tucker, C. S. (2012). *Pond Aquaculture Water Quality Management*. Springer.
- FAO (2024). *The State of World Fisheries and Aquaculture (SOFIA)*. Food and Agriculture Organization.
- Jay, J. M., Loessner, M. J. & Golden, D. A. (2005). *Modern Food Microbiology*. Springer.
- Schaefer, M. B. (1954). Some aspects of the dynamics of populations important to the management of the commercial marine fisheries. *IATTC Bulletin*, 1(2), 27–56.
- Timmons, M. B., Guerdat, T. & Vinci, B. J. (2018). *Recirculating Aquaculture* (4. baskı). Ithaca Publishing Company.
