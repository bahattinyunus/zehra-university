[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Coğrafya: Temel Aksiyomlar ve Kuramsal Giriş
### *Coğrafya · Kademe 01 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Coğrafya, yalnızca ülkelerin başkentlerini veya dağların yüksekliklerini listeleyen betimleyici bir bilgi alanı değil; **mekânın, yerin, ölçeğin ve insan–çevre etkileşimlerinin** neden belirli biçimlerde dağıldığını sorgulayan bütüncül bir bilimdir. Eratosthenes'in MÖ 3. yüzyılda güneş ışınlarının açısıyla Dünya'nın çevresini şaşırtıcı bir isabetle hesaplamasından Pîrî Reis ve Kâtip Çelebi'nin haritacılık ve *Cihânnümâ* geleneğine, Alexander von Humboldt'un doğa kuşakları sentezinden günümüzün uydu görüntülerine, Coğrafi Bilgi Sistemleri (CBS) ve iklim modellerine uzanan bu disiplin, doğa bilimleri (fiziki coğrafya: jeomorfoloji, klimatoloji, hidrografya, biyocoğrafya) ile sosyal bilimleri (beşeri coğrafya: nüfus, yerleşme, ekonomik ve siyasal coğrafya) aynı mekânsal çatı altında buluşturur.

Bu modül, **Coğrafya** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki kartografya, jeomorfoloji, kentsel/bölgesel analiz ve CBS dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Coğrafi düşünme üç çekirdek epistemik ilkeye yaslanır. Birincisi **birincil kaynak ve bağlamsallaştırma**dır: bir kentin büyüme hızı, bir vadideki tarım deseni veya bir göç rotası yalnızca soyut istatistiklerle değil, saha gözlemi, topoğrafik harita, iklim verisi ve tarihsel arşiv bağlamıyla birlikte okunur. İkincisi **yöntemsel çoğulculuk**tur: arazi gözlemleri, katılımcı haritalama ve mülakatlar gibi nitel veriler ile CBS katman analizi, uzaktan algılama, mekânsal otokorelasyon ve anket ölçekleri gibi nicel kanıtlar birbirini tamamlayacak biçimde birleştirilir. Üçüncüsü **etik ve refleksivite**dir: her harita (tıpkı bir metin gibi) hangi projeksiyonun, hangi ölçeğin ve hangi renk aralığının seçildiğine göre dünyayı belirli bir biçimde temsil eder; dolayısıyla coğrafyacı haritalamanın ve sınıflandırmanın taşıdığı gizli varsayımları şeffafça sorgular ve yerel toplulukların mekânsal verilerini etik kurallarla korur.

<!-- uaos:gorsel -->
![Yer küresi](../../../assets/lessons/globe.webp)

> **🔎 Kavram Odağı · Yer küresi** — Yer küresi veya dünya küresi; Dünya'nın, başka bir gök cisminin ya da gök küresinin küresel bir modelidir. Küreler haritalara benzer amaçlara hizmet eder; ancak haritaların aksine, yalnızca ölçeğini küçültmek dışında gösterdikleri yüzeyi çarpıtmazlar. Dünya'nın model küresine yer küresi denir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Yer_k%C3%BCresi)
>
> *Görsel: David Keddie · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_Great_Globe,_Guyot_Hall,_Princeton_University.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Coğrafyayı "nerede?" sorusunun ötesine taşıyıp "neden orada ve nasıl değişiyor?" sorusuna bağlayan temel yasalar aşağıda özetlenmiştir.

### Tobler'in Coğrafyanın Birinci Yasası

Waldo Tobler tarafından 1970'te formüle edilen bu ünlü aksiyom, mekânsal analizin ve CBS enterpolasyonunun temelidir: *"Her şey diğer her şeyle ilişkilidir, ancak birbirine yakın şeyler uzak şeylerden daha fazla ilişkilidir."* Sıcaklık, toprak nemi, konut fiyatları veya dil ağız özellikleri mekânda genellikle rastgele değil, kümelenmiş (*pozitif mekânsal otokorelasyon*) biçimde dağılır.

### Harita Ölçeği ve Küreden Düzleme Projeksiyon Çarpılması

Yer küresi yüzeyini düz kâğıda veya ekrana aktarırken **alan, açı, mesafe ve yön** özelliklerinin dördünü birden aynı anda korumak matematiksel olarak imkânsızdır (*Gauss'un Theorema Egregium* sonucu). Dolayısıyla her harita projeksiyonu amaca göre bilinçli bir ödünleşim içerir. Harita ölçeği ise haritadaki uzunluğun ($d$) gerçek yeryüzü uzunluğuna ($D$) oranıdır:

$$\text{Ölçek} = \frac{d}{D} = \frac{1}{M}, \qquad \text{Gerçek Alan } (A) = a \cdot M^2$$

Dikkat edilmesi gereken kritik nokta, alan dönüşümünde ölçek paydasının ($M$) **karesinin** alınmasıdır!

### Ölçüm Güvenilirliği (Cronbach $\alpha$), Üçgenleme ve Dönemsel Bağlam

Beşeri ve algısal coğrafya araştırmalarında (örneğin afet riski algısı veya kentsel aidiyet anketleri) ölçek iç tutarlılığı Cronbach $\alpha$ ile sınanır:

$$\alpha = \frac{k}{k-1}\left(1 - \frac{\sum_{i=1}^k \sigma_i^2}{\sigma_T^2}\right)$$

Buna ek olarak bir mekânsal hipotez uydu verisi, saha gözlemi ve arşiv kayıtlarıyla **üçgenleme**den geçirilmeli; geçmiş dönem yerleşim kararları bugünün otoyol/enerji teknolojisiyle anakronik biçimde yargılanmamalıdır (**dönemsel bağlam ilkesi**).

### Başlıca Harita Projeksiyonlarının Karşılaştırması

| Projeksiyon Tipi | Korunan Özellik | Çarpılan Özellik | İdeal Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Mercator (Silindirik)** | Açı ve yön (Konformal) | Kutuplara doğru devasa alan büyümesi | Deniz/hava navigasyonu, web harita altlıkları |
| **Equal Earth / Peters / Albers** | Gerçek yüzey alanı (Eşdeğer alan) | Kıtaların kenar açıları/biçimi | Nüfus yoğunluğu, orman/iklim istatistik haritaları |
| **Lambert Konik Konformal** | Açı ve yerel şekil | Yüksek enlemlerden uzaklaştıkça alan | Orta enlem ülkeleri (ör. Türkiye, ABD) geniş alan haritaları |
| **Azimutal Eşuzaklıklı** | Merkezden olan yön ve mesafe | Çevreye doğru alan ve şekil | Kutup bölgeleri, havacılık rota ve sinyal menzili |

### Coğrafi Analiz ve CBS Karar Akışı

```mermaid
flowchart LR
    A["Mekânsal Soru ve Ölçek Seçimi"] --> B["Saha Gözlemi, Uydu ve Arşiv Verisi"]
    B --> C["Projeksiyon Eşitleme ve CBS Katmanları"]
    C --> D["Mekânsal İstatistik ve Cronbach Güvenilirliği"]
    D --> E["Üçgenleme ve Bağlamsal Yorum"]
    E --> F["Haritalama, Planlama ve Risk İletişimi"]
    F -->|"Yeni Mekânsal Hipotezler"| A
```

---

## 3. Adım Adım Çözümlü Uygulama: Harita Ölçeği, Alan Hesabı ve Coğrafi Yorum

Bir taşkın riski çalışmasında **$1:50\,000$** ölçekli bir topoğrafik harita kullanılmaktadır. Harita üzerinde planimetre/CBS ile ölçülen bir tarım ovasının alanı $a = 12\text{ cm}^2$, iki köy arasındaki düz kuş uçuşu uzunluk ise $d = 6.4\text{ cm}$ olarak bulunmuştur. (a) Köyler arasındaki gerçek mesafeyi (km), (b) ovanın gerçek alanını ($\text{km}^2$ ve hektar) ve (c) bu alanın $1:25\,000$ ölçekli bir haritada kaç $\text{cm}^2$ kaplayacağını hesaplayalım.

**Adım 1 — Gerçek mesafeyi hesaplayalım.**
Ölçek paydası $M = 50\,000$ olduğundan $1\text{ cm}$ harita uzunluğu gerçekte $50\,000\text{ cm} = 500\text{ m} = 0.5\text{ km}$'dir:
$$D = d \cdot M = 6.4 \times 0.5\text{ km} = \mathbf{3.2\text{ km}}$$

**Adım 2 — Gerçek alanı ($M^2$ kuralıyla) bulalım.**
Haritada $1\text{ cm}^2$'lik kare gerçekte $0.5\text{ km} \times 0.5\text{ km} = 0.25\text{ km}^2$ alan kaplar:
$$A = a \cdot (0.25\text{ km}^2/\text{cm}^2) = 12 \times 0.25 = \mathbf{3.0\text{ km}^2}$$
$1\text{ km}^2 = 100\text{ hektar}$ olduğundan ova gerçekte **$300\text{ hektar}$** büyüklüğündedir. *(Doğrulama: $12\text{ cm}^2 \times (50\,000)^2 = 3 \times 10^{10}\text{ cm}^2 = 3 \times 10^6\text{ m}^2 = 3.0\text{ km}^2$.)*

**Adım 3 — $1:25\,000$ ölçekli haritadaki alanı bulalım.**
Ölçek iki kat "büyütüldüğünde" ($1/25\,000 > 1/50\,000$) harita üzerindeki doğrusal uzunluklar 2 kat, alanlar ise **$2^2 = 4$ kat** büyür:
$$a_{25\text{k}} = 12 \times 4 = \mathbf{48\text{ cm}^2}$$
Bu basit denetim, afet planlamasında neden ölçek büyüdükçe (payda küçüldükçe) parsel ve dere yatağı detaylarının görünür hâle geldiğini de somut olarak açıklar.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Coğrafyada en yaygın görsel yanılgı, **"Mercator projeksiyonlu dünya haritasında Grönland'ın Afrika kadar büyük olduğu"** algısıdır. Gerçekte Afrika'nın yüzölçümü (yaklaşık $30.3\text{ milyon km}^2$), Grönland'ın (yaklaşık $2.16\text{ milyon km}^2$) **yaklaşık 14 katıdır**; Mercator kutup bölgelerindeki alanları aşırı şişirdiği için tematik ve istatistiksel dünya haritalarında eşdeğer alan projeksiyonları kullanılmalıdır.

İkinci kritik yanılgı, **çevresel determinizm**dir: iklim veya yer şekillerinin insan toplumlarının kültürünü ve gelişmişliğini tek başına belirlediğini iddia etmek bilimsel açıdan reddedilmiştir; doğa belirli sınırlar ve imkânlar sunar, ancak toplumlar teknoloji, kurumlar ve kültürel tercihleriyle bu koşullara farklı yanıtlar üretirler (*olasılıksalcılık / possibilism*). Üçüncü hata ise **"$1:100\,000$ ölçek, $1:25\,000$ ölçekten daha büyüktür"** sanısıdır; ölçek bir kesirdir ve $1/25\,000$ kesri $1/100\,000$ kesrinden dört kat büyüktür, yani daha ayrıntılıdır.

---

## 5. Öz Değerlendirme Soruları

1. Düz bir harita üzerinde Dünya'nın hem şekillerini hem alanlarını hem de mesafelerini eksiksiz korumanın neden matematiksel olarak mümkün olmadığını açıklayın. (*İpucu: Küresel yüzey ile düzlem arasındaki eğrilik farkını belirtin.*)
2. $1:100\,000$ ölçekli bir haritada $8\text{ cm}^2$ olarak ölçülen bir gölün gerçek alanı kaç $\text{km}^2$'dir? (*İpucu: $1\text{ cm} = 1\text{ km}$ olduğundan $1\text{ cm}^2 = 1\text{ km}^2$ eder.*)
3. Tobler'in Coğrafyanın Birinci Yasası, meteoroloji istasyonları arasındaki eksik sıcaklık verilerini tahmin etmekte (CBS enterpolasyonu) nasıl kullanılır? (*İpucu: Yakın istasyonlara daha yüksek ağırlık verilmesini açıklayın.*)
4. "Çevresel determinizm" yaklaşımı neden bilimsel açıdan yetersiz kabul edilir; aynı iklim kuşağında farklı yerleşme biçimlerinin ortaya çıkmasını nasıl açıklarsınız? (*İpucu: Teknoloji, tarih ve kültürel kurumların aracılık rolünü tartışın.*)
5. Bir kırsal afet riski çalışmasında CBS sel haritasını yerel halkla yapılan mülakat ve arşiv taşkın kayıtlarıyla birleştirmenin (üçgenleme) avantajı nedir? (*İpucu: Model varsayımları ile yaşanmış yerel hafıza arasındaki boşluğu kapatmayı düşünün.*)

---

## Kaynakça

- **Knox, P. L., & Marston, S. A.** (2015). *Human Geography: Places and Regions in Global Context* (7th ed.). Pearson. (Beşeri coğrafya ve mekânsal kuram temeli.)
- **Strahler, A.** (2013). *Introducing Physical Geography* (6th ed.). Wiley. (Fiziki coğrafya, klimatoloji ve yer şekilleri.)
- **Snyder, J. P.** (1987). *Map Projections — A Working Manual* (U.S. Geological Survey Professional Paper 1395). (Harita projeksiyonlarının matematiksel standardı.)
- **Tobler, W. R.** (1970). A Computer Movie Simulating Urban Growth in the Detroit Region. *Economic Geography*, 46, 234–240. (Coğrafyanın Birinci Yasası'nın kurucu kaynağı.)
- **İbn-i Haldun** (1377/2019). *Mukaddime* (Çev. S. Uludağ). Dergâh Yayınları. (İklim, yerleşim ve toplum ilişkilerinin klasik analizi.)
- **Creswell, J. W., & Creswell, J. D.** (2018). *Research Design* (5th ed.). SAGE. (Karma araştırma yöntemleri ve ölçüm güvenilirliği.)
