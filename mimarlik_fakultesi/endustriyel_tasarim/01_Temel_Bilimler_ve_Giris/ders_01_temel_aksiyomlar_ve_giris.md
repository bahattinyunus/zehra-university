[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Endüstriyel Tasarım: Temel Aksiyomlar ve Kuramsal Giriş
### *Endüstriyel Tasarım · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Endüstriyel Tasarım** disiplinini ayakta tutan temel aksiyomları, insan merkezli tasarım (HCD) kuramını, antropometrik oran yasalarını ve seri üretilebilirlik ilkelerini tanıtmaktadır. Bir kahve makinesinin tutma sapından elektrikli bir ambulansın iç donanımına kadar her endüstriyel ürün; kullanıcı ihtiyacı, üretim teknolojisi, malzeme ekonomisi, kültürel anlam ve ekolojik sorumluluğun kesişim noktasında doğar. Kademe 02–04 arasındaki temel tasarım stüdyoları, ergonomi, malzeme-üretim yöntemleri ve ürün geliştirme dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Endüstriyel tasarım, sanatın özgür ifade arayışından **üretim, ergonomi ve kullanıcı kısıtları altında problem çözme** zorunluluğuyla; salt mühendislikten ise **anlam, duygu, algısal ipuçları ve kültürel bağlamı biçime dönüştürme** odağıyla ayrılır. Bu özgün epistemoloji üç çekirdek ilke üzerine inşa edilir.

İlk ilke **işlev, estetik ve tektonik bütünlüktür**. Don Norman’ın kavramsallaştırdığı gibi bir ürünün nasıl kullanılacağını kullanım kılavuzuna ihtiyaç duymadan anlatabilmesi (*affordance* / sağlama ve *signifier* / gösterenler), iyi tasarımın temel göstergesidir. Estetik bir dış kabuk eklemek değil; malzemenin doğasına, birleşim detayına ve kullanıcının el/göz alışkanlığına dürüstçe sadık kalmaktır.

İkinci ilke **iteratif eskiz, prototipleme ve stüdyo kritiği döngüsüdür**. Tasarım problemi "kötü tanımlanmış" (*wicked problem*) bir yapıya sahiptir; tek bir doğru cevabı yoktur. Hızlı kâğıt-karton eskiz modelleri, 3B baskı maketler ve jüri eleştirileri yoluyla varsayımlar erken aşamada ucuza sınanır ve kusurlar seri üretim kalıplarına girmeden elenir.

Üçüncü ilke **sürdürülebilirlik, döngüsel ekonomi ve kapsayıcı insan ölçeğidir**. Ürün yaşam döngüsü yalnızca kullanım anından ibaret değildir; ham madde çıkarımı, enerji yoğunluğu, tamir edilebilirlik, modülerlik ve söküm/geri dönüşüm kolaylığı tasarımın ilk eskizinden itibaren masaya konmalıdır. Ayrıca evrensel tasarım ilkeleri gereği çocuklar, yaşlılar ve farklı bedensel yetilere sahip kullanıcılar norm dışı değil, tasarımın doğal öznesidir.

<!-- uaos:gorsel -->
![Bauhaus](../../../assets/lessons/bauhaus.webp)

> **🔎 Kavram Odağı · Bauhaus** — Bauhaus; 20. yüzyılda mimari, tasarım, sanat alanlarında yeni akımlar yaratmış bir okuldur. Kurulduğu zaman dünyanın en seçkin ve çağdaş mimarlarını, sanatçılarını, bir araya getirerek, yalnızca bir eğitim kurumu yaratmamış, aynı zamanda bir üretim merkezi ve tüm bunların konuşulup tartışıldığı bir yer haline gelmiştir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bauhaus)
>
> *Görsel: Spyrosdrakopoulos · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:6265_Dessau.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

Endüstriyel tasarım kararları hem görsel oran ve algı kuramlarıyla hem de nicel ergonomi ve okunabilirlik standartlarıyla desteklenir.

### 2.1. Altın Oran ve Modüler Oran Sistemleri

Doğada ve klasik tasarımda dengeli görsel hiyerarşi kurmak için sıklıkla kullanılan geometrik oran, altın orandır ($\varphi$):

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1{,}618$$

Endüstriyel ürün ailelerinde ve arayüzlerde bu oran (veya $\sqrt{2} \approx 1{,}414$ gibi ISO 216 kâğıt oranları), boyut, boşluk ve parça hiyerarşisini tekrar edilebilir bir modüler ızgara (grid) sistemine oturtur.

### 2.2. Vitruvius Üçlüsü ve Dieter Rams’ın Dürüstlük İlkesi

Antik mimarlık kuramından miras kalan **Vitruvius Üçlüsü** — *firmitas* (sağlamlık/üretilebilirlik), *utilitas* (işlevsellik/ergonomi) ve *venustas* (estetik/deneyim) — endüstriyel ürünün üç zorunlu ayağını tanımlar. Bunlardan biri eksikse ürün ya kırılır, ya kullanılamaz ya da kullanıcıyla duygusal bağ kuramaz.

### 2.3. Fitts Yasası ve WCAG Kontrast İlkesi

Fiziksel düğmelerden dokunmatik ekranlı endüstriyel kontrol panellerine kadar bir hedefe ulaşma süresi ($MT$), hedefe olan mesafe ($D$) ve hedefin genişliği ($W$) ile ilişkilidir (**Fitts Yasası**):

$$MT = a + b \log_2\!\left(\frac{2D}{W}\right)$$

Acil durdurma butonlarının büyük ve yakın konumlandırılmasının matematiksel nedeni budur. Ayrıca ürün üzerindeki uyarı yazıları, etiketler ve dijital arayüzlerde metin okunabilirliği için **WCAG 2.1 Kontrast İlkesi** uyarınca normal metinde minimum $4{,}5:1$ parlaklık kontrast oranı ($CR = (L_1 + 0{,}05)/(L_2 + 0{,}05)$) sağlanmalıdır.

| Yasa / İlke | Biçimsel / Kavramsal İfade | Tipik Tasarım Karşılığı | İhlal Edildiğinde Sonuç |
| :--- | :--- | :--- | :--- |
| Altın Oran ($\varphi$) | $(1+\sqrt{5})/2 \approx 1{,}618$ | Gövde–ekran–tuş oranları | Orantısız, gergin görsel algı |
| Vitruvius Üçlüsü | *Firmitas* + *Utilitas* + *Venustas* | Dayanım + ergonomi + estetik | Kırılma veya kullanıcı reddi |
| Antropometrik Persentil | $5.\text{–}95.$ persentil aralığı | Tutma sapı, oturma yüksekliği | Kullanıcıyı dışlayan ölçü hatası |
| Fitts Yasası | $MT = a + b\log_2(2D/W)$ | Kontrol paneli ve buton boyutu | Yavaş ve hatalı operatör tepkisi |
| WCAG Kontrast | $(L_1+0{,}05)/(L_2+0{,}05) \ge 4{,}5$ | Uyarı etiketi ve ekran tipografisi | Düşük ışıkta okuma hatası |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Endüstriyel tasarım süreci doğrusal değil, **Çift Elmas (Double Diamond)** mantığında keşfet–tanımla–geliştir–teslim et şeklinde genişleyen ve daralan yinelemeli bir araştırma–prototip döngüsüdür.

```mermaid
flowchart LR
    A["Kullanıcı Araştırması & Bağlam Analizi"] --> B["Tasarım Özeti & Problem Tanımı"]
    B --> C["Eskiz, Biçim Arayışı & Senaryolar"]
    C --> D["Ölçekli Maket / 3B Prototip"]
    D --> E["Stüdyo Kritiği & Ergonomi Testi"]
    E --> F["Malzeme, Üretim (DFM) & Uygulama"]
    E -->|"Kullanıcı / Üretim Sorunu"| C
```

---

## 4. Adım Adım Çözümlü Örnek: El Tipi Tıbbi/Endüstriyel Ölçüm Cihazında Oran, Ergonomi ve Kontrast Analizi

**Vaka Tanımı:** Saha teknisyenleri tarafından tek elle kullanılan taşınabilir bir ultrasonik kalınlık ölçüm cihazı tasarlanmaktadır. Cihazın gövde genişliği $W_g = 80\;\text{mm}$ olarak seçilmiştir. (a) Altın oran ($\varphi = 1{,}618$) kullanılarak gövde yüksekliği/uzunluğu ($H_g$) belirlenmek istenmektedir. (b) Kontrol panelinde parlaklık değeri (bağıl lüminans) $L_1 = 0{,}85$ olan açık gri zemin üzerine $L_2 = 0{,}18$ olan koyu gri uyarı yazısı kullanılması düşünülmektedir; bu kontrast WCAG standardını karşılar mı? (c) $5.$ persentil kadın el genişliği $71\;\text{mm}$, $95.$ persentil erkek el genişliği $98\;\text{mm}$ ise tutma sapı kavrama çapı için nasıl bir strateji izlenmelidir?

**Adım 1 — Altın Oran ile Gövde Boyutlandırması:**
$$H_g = W_g \times \varphi = 80 \times 1{,}618 \approx 129{,}4\;\text{mm}$$
Üretim ve paketleme kolaylığı açısından ölçü $130\;\text{mm}$ ($80 \times 130\;\text{mm}$, oran $1{,}625$) olarak yuvarlanır. Bu boyut aynı zamanda tipik bir avuç içine tek elle sığacak doğal bir kavrama zarfı sunar.

**Adım 2 — WCAG Kontrast Oranı Doğrulaması:**
$$CR = \frac{L_1 + 0{,}05}{L_2 + 0{,}05} = \frac{0{,}85 + 0{,}05}{0{,}18 + 0{,}05} = \frac{0{,}90}{0{,}23} \approx 3{,}91 : 1$$
Hesaplanan $3{,}91:1$ oranı normal metin için zorunlu eşik olan **$4{,}5:1$'in altında kalmaktadır**. Dış saha güneş ışığı veya loş bakım ortamında etiket zor okunacaktır. Yazı rengi daha koyu bir tona ($L_2 = 0{,}05$) çekilirse:
$$CR_{\text{yeni}} = \frac{0{,}85 + 0{,}05}{0{,}05 + 0{,}05} = \frac{0{,}90}{0{,}10} = 9{,}0 : 1$$
Bu değer yalnızca AA ($4{,}5:1$) değil, AAA ($7{,}0:1$) seviyesini de fazlasıyla aşar.

**Adım 3 — Antropometrik Karar ("Ortalama" Kullanıcının Reddi):** Eğer tasarım tek bir "$50.$ persentil ortalama ele" göre yapılırsa çok küçük ve çok büyük elli kullanıcılar ağrı ve kayma riski yaşar. Bunun yerine silindirik kavrama çapı genellikle $30\text{–}40\;\text{mm}$ aralığında ergonomik elastomer kaplamayla tasarlanır; ayrıca bilek askısı yuvası ve parmak oyuğu $5.$ persentil küçük elin güvenli kavrama gücünü (parmak uçlarının birbirine aşırı değmemesi veya boşlukta kalmaması) sağlayacak şekilde maketlerle test edilir.

**Yorum:** Sayısal oranlar tasarımın başlangıç çerçevesini verir; nihai doğrulama ise mutlaka gerçek ölçekli (1:1) köpük/3B baskı maketlerle eldivenli ve çıplak el kullanıcı testinde yapılır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Endüstriyel tasarımda en sık rastlanan yanılgı, tasarımı **"üretimi bitmiş bir ürünün dışını güzelleştirme (styling)"** olarak algılamaktır. Oysa endüstriyel tasarımcı sürecin en başında kullanıcı problemi tanımlanırken masaya oturmazsa, iç mekanizma ve devre kartları çoktan kilitlenmiş olur ve ortaya ergonomisi bozuk, tamir edilemez, pahalı kabuklar çıkar.

İkinci yanılgı, **"ortalama insan ölçüsü"** diye bir kullanıcının var olduğu sanrısıdır. Boyu ortalama, kol açıklığı kısa, eli geniş bir kişi istatistiksel olarak neredeyse hiç yoktur; bütün ölçüleri $50.$ persentile göre boyutlandırmak toplumun önemli bir bölümünü dışlar. Bu nedenle tasarımda "erişim için küçük ($5.$), boşluk/geçiş için büyük ($95.$)" kuralı esastır. Üçüncü yanılgı ise sürdürülebilirliği yalnızca "geri dönüştürülmüş plastik kullanmak"la sınırlamaktır; asıl ekolojik kazanç ürünün ömrünü uzatmak, vidalı/modüler birleşimle tamiri mümkün kılmak ve parça/malzeme çeşitliliğini azaltmaktır.

---

## 6. Öz Değerlendirme Soruları

1. Don Norman’ın *affordance* (sağlama) ve *signifier* (gösteren) kavramlarını bir kapı kolu veya elektrikli su ısıtıcısı üzerinden örneklendiriniz.  
   *İpucu:* Nesnenin fiziksel imkânı ile kullanıcıya "çek/it/bas" mesajı veren görsel ipucunu ayırın.
2. Acil durdurma butonlarının küçük bir menü simgesi yerine geniş ve kırmızı mantar başlıklı tasarlanmasını Fitts Yasası ile açıklayınız.  
   *İpucu:* $MT = a + b\log_2(2D/W)$ bağıntısında hedef genişliği $W$ ile tepki süresini ilişkilendirin.
3. Bir ürün tasarımında "ortalama ($50.$ persentil) kullanıcıya göre ölçülendirme" neden hatalıdır?  
   *İpucu:* Erişim ve boşluk gereksinimlerinde $5.$ ve $95.$ persentil ayrımını kullanın.
4. Parlaklık değeri $L_1 = 0{,}90$ olan bir arka planda $CR \ge 4{,}5$ sağlamak için koyu metnin $L_2$ değeri en fazla kaç olabilir?  
   *İpucu:* $(0{,}90 + 0{,}05)/(L_2 + 0{,}05) \ge 4{,}5$ eşitsizliğini çözün.
5. Bir ürünün yaşam döngüsü sonunda söküm ve geri dönüşümünü zorlaştıran iki yaygın montaj hatası nedir?  
   *İpucu:* Ultrasonik kaynak/yapıştırıcı kullanımı ve farklı plastiklerin ayrıştırılamaz biçimde birleştirilmesini tartışın.

---

## Kaynakça

1. Norman, D. (2013). *The Design of Everyday Things* (Revised & Expanded ed.). Basic Books.
2. Ulrich, K. T., Eppinger, S. D., & Yang, M. C. (2020). *Product Design and Development* (7th ed.). McGraw-Hill.
3. Albers, J. (2013). *Interaction of Color* (50th Anniversary ed.). Yale University Press.
4. Pheasant, S., & Haslegrave, C. M. (2006). *Bodyspace: Anthropometry, Ergonomics and the Design of Work* (3rd ed.). CRC Press.
5. Dieter Rams / Vitsœ. *Ten Principles for Good Design*; ve W3C *WCAG 2.1 Contrast Guidelines*.
