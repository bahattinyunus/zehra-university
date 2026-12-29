[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Görsel İletişim Tasarımı: Temel Aksiyomlar ve Kuramsal Giriş
### *Görsel İletişim Tasarımı · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Görsel İletişim Tasarımı** disiplinini ayakta tutan temel aksiyomları, algısal yasaları, tipografik ve geometrik düzen ilkelerini kuramsal ve uygulamalı bir bütünlük içinde inceler. Kademe 02–04 arasındaki tüm tipografi, bilgi tasarımı, arayüz (UI/UX), hareketli grafik ve marka kimliği stüdyoları bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Disiplinin Doğası ve Epistemik Çekirdek İlkeler

Görsel iletişim tasarımı, estetik beğenilerin keyfî biçimde bir araya getirilmesi ya da yalnızca “güzel görünen” yüzeyler üretmekten ibaret değildir. Disiplinin özü, karmaşık bir düşünceyi, veriyi, kültürel anlatıyı veya eylem çağrısını belirli bir hedef kitle için algılanabilir, anlaşılabilir ve hatırlanabilir biçimsel sistemlere dönüştürmektir. Bir metro haritası, bir acil durum tahliye işareti, bir dijital sağlık uygulaması arayüzü veya bir müze sergi kataloğu; hepsi aynı temel soruyla başlar: *İzleyicinin gözü ve zihni hangi bilgiyi, hangi sırayla ve en düşük bilişsel yükle kavramalıdır?*

Bu soruya verilen her profesyonel yanıt üç epistemik çekirdek ilkeye yaslanır. İlki **işlev, estetik ve tektonik bütünlüktür**. Bir afişin renk paleti ya da bir web arayüzünün ızgara yapısı, yalnızca dekoratif bir tercih olarak değil; ergonomi, üretim tekniği (baskı, ekran, çevresel mekân), kültürel bağlam ve mesajın duygusal tonuyla birlikte kararlaştırılır. İkinci ilke **iteratif eskiz ve eleştiri döngüsüdür**. Tasarım problemleri tek seferde çözülen kapalı matematik problemleri değildir; hızlı kâğıt eskizler, düşük çözünürlüklü taslaklar (wireframe), prototipler ve stüdyo kritikleri (jüri değerlendirmeleri) üzerinden kademeli olarak olgunlaşır. Üçüncü ilke ise **sürdürülebilirlik ve insan ölçeğidir**. Görme engelliler veya renk körü kullanıcılar için erişilebilirlik, okuma mesafesi, ekran parlaklığı, kâğıt/enerji tüketimi ve kapsayıcı görsel dil, tasarımın sonunda eklenen bir yama değil, başlangıcına yerleştirilen yapısal bir kısıttır.

<!-- uaos:gorsel -->
![İnfografik](../../../assets/lessons/infographic.webp)

> **🔎 Kavram Odağı · İnfografik** — Bilgilendirme grafikleri ya da infografikler; bilgi, veri ve bilgi birikimlerini görsel olarak sergileyen grafiklerdir. Bu grafikler çok karışık konuları işaretler, haritalar ve teknik yazarlık ile çok kolay ve açıklayıcı bir şekilde sergiler. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C4%B0nfografik)
>
> *Görsel: Sameboat · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Washington_Metro_diagram_sb.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Algısal Modeller ve Biçimsel Aksiyomlar

### 2.1 Altın Oran ve Modüler Tipografik Ölçek
Tarihsel olarak doğa biçimlerinde, klasik mimaride ve kitap tasarımında sıkça başvurulan altın oran ($\varphi$), bir bütünün büyük parçaya oranının büyük parçanın küçük parçaya oranına eşit olduğu geometrik bağıntıyı ifade eder:

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

Görsel iletişimde bu oran tek başına mutlak bir güzellik garantisi değildir; ancak **modüler ölçek** kurmanın verimli bir başlangıç noktasıdır. Örneğin gövde metin boyutu $16\text{ px}$ seçildiğinde, *Majör Üçlü* ($1.250$), *Mükemmel Dörtlü* ($1.333$) veya altın oran ($1.618$) çarpanı kullanılarak başlık, alt başlık ve küçük etiket boyutları tutarlı bir ritim içinde türetilir. Bir tasarım sisteminde rastgele seçilmiş `17 px`, `19 px`, `23 px` gibi değerler yerine matematiksel bir ölçek dizisi kullanmak, okuyucunun görsel hiyerarşiyi bilinçdışı biçimde hemen ayırt etmesini sağlar.

### 2.2 Gestalt Algı Yasaları
İnsan beyni, görsel alandaki noktaları ve çizgileri tekil parçalar hâlinde değil, anlamlı bütünler olarak örgütler. Gestalt psikolojisinin görsel tasarımda en sık kullanılan ilkeleri şunlardır: **yakınlık** (birbirine yakın öğeler tek grup algılanır), **benzerlik** (aynı renk, boyut veya şekli paylaşan öğeler ilişkili kabul edilir), **süreklilik** (göz kesintisiz çizgi ve hizaları takip eder), **kapanış** (eksik bırakılmış tanıdık konturlar zihinde tamamlanır) ve **şekil-zemin ilişkisi** (odak öğesi arka plandan net biçimde ayrışır). İyi bir bilgi grafiği ya da arayüz, kutucuk ve çizgi kalabalığına başvurmadan bu yasaları kullanarak temiz bir okuma sırası kurar.

### 2.3 WCAG Kontrast İlkesi ve Göreli Parlaklık
Dijital ürünlerde ve kamusal yönlendirme tasarımlarında okunabilirlik öznel bir kanaate bırakılamaz. W3C'nin Web İçeriği Erişilebilirlik Kılavuzu (WCAG), ön plan ve arka plan renkleri arasındaki göreli parlaklık oranını şu formülle tanımlar:

$$CR = \frac{L_1 + 0.05}{L_2 + 0.05}$$

Burada $L_1$ daha açık rengin, $L_2$ ise daha koyu rengin normalize edilmiş göreli parlaklığıdır ($0 \le L \le 1$). Normal boyutlu gövde metinleri için **AA düzeyinde en az 4.5:1**, büyük başlıklar (18 pt veya kalın 14 pt üzeri) için **en az 3.0:1**, yüksek erişilebilirlik (AAA) hedefinde ise normal metinler için **7.0:1** kontrast oranı aranır.

### 2.4 Vitruvius Üçlüsü'nün Görsel İletişime Uyarlanması
Klasik mimariden ödünç alınan sağlamlık (*firmitas*), işlevsellik (*utilitas*) ve estetik (*venustas*) üçlüsü görsel iletişimde doğrudan karşılık bulur: teknik ve yapısal dayanıklılık (doğru dosya formatı, baskı çözünürlüğü, duyarlı ızgara), iletişimsel işlev (mesajın hızla ve doğru anlaşılması) ve duygusal-estetik etki (özgün görsel dil ve kültürel zarafet).

| İlke / Yasa | Kuramsal Odak | Pratik Tasarım Kararı | Sık Hata / İhlal Belirtisi |
| :--- | :--- | :--- | :--- |
| **Modüler Ölçek & Hiyerarşi** | Matematiksel boyut ritmi | Başlık, alt başlık ve gövde metin arasında net oran kurmak | Tüm metinlerin aynı ağırlık ve yakın boyutta olması |
| **Gestalt Yakınlık & Hizalama** | Görsel gruplama ve akış | Başlığı kendi paragrafına, önceki bloktan daha yakın tutmak | Aşırı kutu ve kalın çerçeve ile ekranı parçalamak |
| **WCAG Kontrast Oranı** | Algısal okunabilirlik ve eşitlik | Normal metinde $\ge 4.5:1$, grafik öğelerde $\ge 3.0:1$ sağlamak | Açık gri metni beyaz zemin üzerinde “minimal” sanmak |
| **Bilgi-Mürekkep Oranı (Tufte)** | Gereksiz görsel gürültüyü eleme | Her pikselin doğrudan bilgi veya yönlendirme taşımasını sağlamak | 3B süslemeler, ağır gölgeler ve dekoratif ızgara çizgileri |

---

## 3. Kavramsal Tasarım ve Stüdyo Üretim Akışı

Bir tasarım probleminin araştırmadan portfolyo çıktısına uzanan döngüsü, doğrusal olmayan ama disiplinli bir geri bildirim mimarisi izler.

```mermaid
flowchart LR
    A["Araştırma, Bağlam ve Kullanıcı"] --> B["Kavramsal Eskiz ve Bilgi Mimarisi"]
    B --> C["Prototip, Tipografi ve Renk Sistemi"]
    C --> D["Stüdyo Kritiği ve Erişilebilirlik Testi"]
    D --> E["Baskı / Dijital Üretim ve Detay"]
    E -->|"Kullanıcı Geri Bildirimi ve Jüri"| A
```

Bu akışta her aşama bir öncekinin varsayımlarını sınar. Özellikle eskiz aşamasını atlayarak doğrudan yazılıma oturmak, tasarımcıyı erken biçimsel kalıplara ve yazılım şablonlarının sınırlarına hapseder.

---

## 4. Adım Adım Çözümlü Uygulama: Erişilebilir Tipografik Ölçek ve Kontrast Hesabı

**Problem:** Bir kent içi ulaşım mobil uygulaması için tasarım sistemi kurulacaktır. Gövde metin boyutu $16\text{ px}$ olarak belirlenmiştir. *Mükemmel Dörtlü* ($r = 1.333$) modüler ölçeği kullanarak H3, H2 ve H1 başlık boyutlarını türetiniz; ardından koyu lacivert zemin ($L_2 = 0.025$) üzerinde kullanılacak iki metin renginden hangisinin normal metin için WCAG AA koşulunu sağladığını doğrulayınız: Renk A (orta gri, $L_A = 0.24$) ve Renk B (kırık beyaz, $L_B = 0.85$).

**Adım 1 — Modüler Tipografik Ölçeğin Hesaplanması:**
- Gövde (Body): $16\text{ px}$
- Alt başlık (H3): $16 \times 1.333 = 21.33\text{ px} \approx 21\text{ px}$
- Bölüm başlığı (H2): $16 \times (1.333)^2 = 28.43\text{ px} \approx 28\text{ px}$
- Ana başlık (H1): $16 \times (1.333)^3 = 37.90\text{ px} \approx 38\text{ px}$

Elde edilen `16 / 21 / 28 / 38 px` dizisi, özellikle küçük mobil ekranlarda altın oran ($1.618$) kadar agresif sıçrama yapmadan net bir görsel hiyerarşi üretir.

**Adım 2 — Renk Kontrast Oranlarının (CR) Hesaplanması:**
- **Renk A (orta gri) ile koyu lacivert zemin:**
  $$CR_A = \frac{0.24 + 0.05}{0.025 + 0.05} = \frac{0.29}{0.075} \approx 3.87 : 1$$
  Bu değer büyük başlıklar ($\ge 3.0:1$) için yeterlidir; ancak normal boyutlu gövde metinleri ve durak adları için gereken **$4.5:1$ eşiğinin altındadır**.
- **Renk B (kırık beyaz) ile koyu lacivert zemin:**
  $$CR_B = \frac{0.85 + 0.05}{0.025 + 0.05} = \frac{0.90}{0.075} = 12.0 : 1$$
  Bu değer hem WCAG AA ($4.5:1$) hem de AAA ($7.0:1$) eşiklerini rahatlıkla aşar; gece kullanımı veya düşük parlaklıklı ekranlarda okunabilirliği korur.

**Adım 3 — Tasarım Kararı ve Birim Doğrulama:** Gövde metinleri, bilet saatleri ve uyarı etiketlerinde Renk B kullanılır; Renk A yalnızca pasif/dekoratif ayırıcılarda veya büyük başlıklarda sınırlı biçimde yer alır. Ayrıca satır yüksekliği gövde metin için yaklaşık $1.5 \times 16 = 24\text{ px}$ olarak ayarlanır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Yeni başlayan tasarımcılar arasında en yaygın yanılgı, **“altın oran kullanırsam tasarımım otomatik olarak kusursuz olur”** inancıdır. Oysa altın oran yararlı bir oransal araçtır, ancak içeriğin önem hiyerarşisini, kültürel anlamını veya okuma yönünü kendiliğinden çözmez. Bir metro haritasında geometrik oranlardan önce topolojik netlik ve aktarma noktalarının belirginliği gelir; zorlama bir spiral yerleştirmek iletişimi bozabilir.

İkinci kritik yanılgı, **minimalizmi boşluk ve düşük kontrastla özdeşleştirmektir**. Gerçek minimalizm, gereksiz gürültüyü atarken kalan temel bilgiyi en yüksek netlikle sunmaktır. İnce gri yazıları geniş beyaz alanlara gizlemek estetik değil, görme keskinliği düşük veya yaşlı kullanıcıları dışlayan bir erişilebilirlik başarısızlığıdır.

Üçüncü yanılgı ise **negatif alanı (boşluğu) “kullanılmamış israf alan”** olarak görmektir. Özellikle broşür, afiş ve kurumsal sunumlarda tüm köşeleri bilgiyle doldurma baskısı yaygındır. Oysa negatif alan, gözün dinlenmesini sağlayan, Gestalt yakınlık yasası aracılığıyla blokları birbirinden ayıran ve okuyucunun dikkatini ana mesaja yönlendiren aktif bir tasarım öğesidir.

---

## 6. Öz Değerlendirme Soruları

1. Görsel iletişim tasarımını salt dekoratif sanat üretiminden ayıran temel ölçütleri işlev, ergonomi ve anlam ekseninde tartışınız. *(İpucu: Hedef kitle, bilişsel yük ve ölçülebilir etki.)*
2. Gestalt ilkelerinden *yakınlık*, *benzerlik* ve *şekil-zemin* yasalarının bir haber portalının ana sayfasında nasıl çalıştığını somut bir örnekle açıklayınız. *(İpucu: Kart gruplama, kategori rengi, başlık ayrışması.)*
3. Bir arka planın göreli parlaklığı $L_2 = 0.05$ iken normal boyutlu metin için WCAG AA düzeyini sağlayacak minimum açık metin parlaklığı $L_1$ kaç olmalıdır? *(İpucu: $(L_1+0.05)/0.10 \ge 4.5$.)*
4. Modüler bir tipografik ölçek seçerken mobil uygulama ile sergi afişi arasında neden farklı büyüme oranları ($r$) tercih edilir? *(İpucu: İzleme mesafesi ve ekran alanı kısıtı.)*
5. Edward Tufte'nin “bilgi-mürekkep oranı” kavramını kullanarak karmaşık bir sütun grafiğinden çıkarabileceğiniz üç gereksiz öğeyi listeleyiniz. *(İpucu: 3B perspektif, yoğun ızgara çizgileri, tekrarlı kenarlıklar.)*

---

## Kaynakça

- **D. Norman**, *The Design of Everyday Things*, Basic Books.
- **J. Albers**, *Interaction of Color*, Yale University Press.
- **E. H. Gombrich**, *The Story of Art*, Phaidon Press.
- **F. D. K. Ching**, *Architecture: Form, Space, and Order*, Wiley.
- **J. Müller-Brockmann**, *Grid Systems in Graphic Design*, Niggli Verlag.
- **E. R. Tufte**, *The Visual Display of Quantitative Information*, Graphics Press.
- **R. Bringhurst**, *The Elements of Typographic Style*, Hartley & Marks.
- **W3C**, *Web Content Accessibility Guidelines (WCAG) 2.2*, W3C Recommendation.
