[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Deri Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Deri Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Deri, doğanın ürettiği en karmaşık üç boyutlu biyopolimer ağdır; tabaklama ise çürüyen proteini kalıcı bir mühendislik malzemesine dönüştürmektir.” — **J. H. Highberger***

Bu modül, **Deri Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kolajen protein kimyasını, kütle-enerji ve difüzyon yasalarını ve çevreci tabaklama (yeşil kimya) ilkelerini tanıtmaktadır. Ham deri ağırlıklı olarak su, kolajen lifleri, diğer proteinler ve yağlardan oluşur; işlem görmediğinde mikrobiyal bozunmaya ve ısısal büzülmeye açıktır. Kademe 02–04 arasındaki yaş işlemler, tabaklama teknolojisi, boyama-yağlama, finisaj ve arıtma/sürdürülebilirlik dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Deri mühendisliğinin epistemolojisi, **biyolojik heterojenliğe sahip gözenekli bir matrisin (kolajen üçlü sarmalı) kimyasal ve mekanik işlemlerle kararlılaştırılması** problemidir. Çelik veya plastik gibi homojen endüstriyel malzemelerden farklı olarak her ham derinin lif yoğunluğu sırt, karın ve boyun bölgelerinde değişir; bu nedenle süreç tasarımı üç çekirdek epistemik ilkeye dayanır.

İlk ilke **kütle ve enerji denkliğinin su/kimyasal banyo (float) bazında kurulmasıdır**. Geleneksel tabakhaneler ton başına yüksek miktarda su ve kimyasal kullanır. Her dolap (drum) işleminde banyo oranı, pH, sıcaklık ve kimyasal tüketimi kütle denkliğiyle kapatılmadığında hem gereksiz atık yükü doğar hem de partiler arası kalite tutarsızlaşır.

İkinci ilke **yapı–işlem–özellik ilişkisidir**. Kolajen liflerinin çapraz bağlanma yoğunluğu; derinin büzülme sıcaklığını ($T_s$), çekme ve yırtılma dayanımını, su buharı geçirgenliğini ve tutumunu (yumuşaklığını) doğrudan belirler. Krom(III) tuzları, bitkisel tanenler veya aldehit/sentan sistemleri bu moleküler ağı farklı mekanizmalarla stabilize eder.

Üçüncü ilke **proses güvenliği, atık su minimizasyonu ve yeşil kimya disiplinidir**. Tabaklamada özellikle kireçlikte oluşan sülfürlü gazların ($H_2S$) asidik ortamla buluşmaması hayati bir HAZOP güvenlik kuralıdır; ayrıca krom geri kazanımı, enzimatik kıl giderme ve kromsuz (metal-free) tabaklama modern deri mühendisliğinin sürdürülebilirlik eksenini oluşturur.

<!-- uaos:gorsel -->
![Tabaklama](../../../assets/lessons/tanning_leather.webp)

> **🔎 Kavram Odağı · Tabaklama** — Sepileme olarak da bilinen tabaklama (bazı yörelerde dabaklama), deri liflerinin yani deri kolajeninin; bozunmalara, mikroorganizmalara ve parçalanmalara karşı dayanıklılığını arttıran bir işlemdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Tabaklama)
>
> *Görsel: Alexarosatti · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:JBS_Tannery.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

Deri işleme dolaplarındaki ıslatma, kireçlik, pikle, tabaklama ve boyama işlemleri temelde **kütle korunumu, gözenek içi difüzyon ve kimyasal çapraz bağlanma kinetiği** yasalarıyla yönetilir.

### 2.1. Genel Kütle Denkliği ve Kimyasal Banyo (Float) Oranı

Her işlem adımında kontrol hacmi (dolap + deri + banyo) için kütle korunumu geçerlidir:

$$\text{Giriş} - \text{Çıkış} + \text{Üretim} - \text{Tüketim} = \text{Birikim}$$

Pratikte kimyasal dozları, tabaklanacak ham veya sama/yarma derinin kütlesine ($M_{\text{deri}}$) göre yüzde olarak verilir:

$$M_{\text{kim}} = M_{\text{deri}} \times \frac{r_{\%}}{100}$$

Örneğin $\%100$ float, $1\,000\;\text{kg}$ deri için $1\,000\;\text{L}$ proses suyu anlamına gelir; float oranını düşürmek su tüketimini ve atık su debisini azaltırken mekanik sürtünme ve kimyasal tüketim oranını artırır.

### 2.2. Fick Birinci Yasası ve Deri Kesitinde Penetrasyon

Tabaklama maddelerinin ve boyaların deri kesitinden (grain ve flesh yüzeylerinden) merkeze doğru ilerlemesi konsantrasyon gradyanıyla sürüklenen moleküler difüzyonla açıklanır:

$$J = -D \frac{dC}{dx}$$

Burada difüzyon süresi kabaca kalınlığın karesiyle ($t \propto L^2 / D$) orantılıdır. Büyük ve kalın sığır derilerinin ince koyun derilerine göre çok daha uzun süre veya daha düşük başlangıç pH'sında işlenmesinin fiziksel sebebi budur: **penetrasyon tamamlanmadan fiksasyon (sabitleme) başlatılırsa**, dış yüzeyler aşırı bağlanır ve kesitin ortası çiğ (tabaklanmamış) kalır.

### 2.3. Arrhenius Hız Yasası ve Büzülme Sıcaklığı ($T_s$)

Tabaklama reaksiyonunun ve hidrolizin sıcaklık bağımlılığı **Arrhenius Yasası** ile ifade edilir:

$$k(T) = A \, e^{-E_a / (RT)}$$

Ham derinin kolajen büzülme sıcaklığı ($T_s$) yalnızca $\approx 60\text{–}65\,^\circ\text{C}$ civarındayken, bitkisel tabaklamada $75\text{–}85\,^\circ\text{C}$, başarılı bir krom(III) tabaklamasında ise $T_s > 100\,^\circ\text{C}$ düzeyine ulaşır.

| İşlem / Yasa | Biçimsel / Kimyasal İlke | Tipik İşletme Koşulu | Kalite / Güvenlik Riski |
| :--- | :--- | :--- | :--- |
| Kütle Denkliği | Giriş − Çıkış + Üretim − Tüketim = Birikim | Float $\%50\text{–}150$ | Yüksek KOİ/tuz ve krom atığı |
| Fick Difüzyonu | $J = -D(dC/dx)$, $t \propto L^2/D$ | Önce penetrasyon, sonra fiksasyon | Çiğ orta katman (kesit hatası) |
| Arrhenius Kinetiği | $k(T) = A e^{-E_a/(RT)}$ | Tabaklama $25\text{–}40\,^\circ\text{C}$ | Termal büzülme ve yüzey büzüşmesi |
| İzoelektrik Nokta (IEP) | Kolajenin net yük = $0$ olduğu pH | Yaklaşık pH $5{,}0\text{–}5{,}5$ | Yanlış yükte boya/krom çökmesi |
| HAZOP Güvenlik | Sülfür ($Na_2S$) + Asit → $H_2S\uparrow$ | Kireçlik–pikle ayrımı ve havalandırma | Ölümcül $H_2S$ gaz zehirlenmesi |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Deri üretim akışı **yaş işlik (beamhouse)**, **tabaklama (tanning)**, **retanaj–boyama–yağlama (wet-end)** ve **finisaj** olmak üzere dört ana aşamadan oluşan ardışık bir proses zinciridir.

```mermaid
flowchart LR
    A["Ham Deri & Islatma"] --> B["Kireçlik / Kıl Giderme & Kireç Giderme"]
    B --> C["Sama & Pikle (pH 2.8-3.0)"]
    C --> D["Tabaklama (Krom III / Bitkisel) & Bazifikasyon"]
    D --> E["Retanaj, Boyama, Yağlama & Kurutma"]
    E --> F["Finisaj, Fiziksel Test & Arıtma/Geri Kazanım"]
    D -->|"Ts < 100 °C / Zayıf Penetrasyon"| C
```

---

## 4. Adım Adım Çözümlü Örnek: Krom(III) Tabaklama Dolabında Kütle Denkliği ve Atık Su Yükü Analizi

**Vaka Tanımı:** Bir tabakhanede sama ve yarma sonrası tartılan $M_{\text{deri}} = 2\,500\;\text{kg}$ pikle sığır derisi $\%80$ float oranıyla krom(III) tabaklamasına alınacaktır. Kullanılan ticari bazik krom sülfat tozunun $\text{Cr}_2\text{O}_3$ içeriği $\%25$'tir ve deri ağırlığının $\%7{,}0$'ı kadar dozlanmaktadır. İşlem sonunda bazifikasyon (pH $3{,}8\text{–}4{,}0$) tamamlandığında derideki $\text{Cr}_2\text{O}_3$ bağlanma (exhaustion/fiksasyon) veriminin $\%72$ olduğu analizle belirlenmiştir. (a) Kullanılan su ve toplam $\text{Cr}_2\text{O}_3$ kütlesini bulunuz. (b) Deriye bağlanan ve atık banyoda kalan $\text{Cr}_2\text{O}_3$ kütleleri ile atık banyodaki derişimi ($\text{mg/L}$) hesaplayınız. (c) Geri kazanım ünitesiyle atık $\text{Cr}_2\text{O}_3$'ün $\%90$'ı tutulursa çevreye giden yük kaça iner?

**Adım 1 — Banyo Hacmi ve Giriş $\text{Cr}_2\text{O}_3$ Kütlesi:**
$$V_{\text{banyo}} = 2\,500 \times 0{,}80 = 2\,000\;\text{L}$$
$$M_{\text{toz}} = 2\,500 \times 0{,}07 = 175\;\text{kg ticari krom sülfat}$$
$$M_{\text{Cr}_2\text{O}_3,\text{giriş}} = 175 \times 0{,}25 = 43{,}75\;\text{kg}$$

**Adım 2 — Kütle Denkliği ile Bağlanan ve Atık Banyoda Kalan $\text{Cr}_2\text{O}_3$:**
$$M_{\text{bağlanan}} = 43{,}75 \times 0{,}72 = 31{,}50\;\text{kg}$$
$$M_{\text{atık}} = 43{,}75 - 31{,}50 = 12{,}25\;\text{kg}$$
Atık banyo hacminin yaklaşık $2\,000\;\text{L}$ olduğu kabul edilirse banyodaki derişim:
$$C_{\text{atık}} = \frac{12{,}25 \times 10^6\;\text{mg}}{2\,000\;\text{L}} = 6\,125\;\text{mg/L}\;\text{Cr}_2\text{O}_3$$

**Adım 3 — Krom Geri Kazanımı Sonrası Çevresel Yük:** $\%90$ geri kazanım uygulandığında:
$$M_{\text{çevre}} = 12{,}25 \times (1 - 0{,}90) = 1{,}225\;\text{kg}\;\text{Cr}_2\text{O}_3$$

**Yorum:** Geri kazanım ve yüksek tüketimli (high-exhaustion) tabaklama sayesinde her $2{,}5\;\text{ton}$ deride yaklaşık $11\;\text{kg}$ değerli $\text{Cr}_2\text{O}_3$ ham maddesi prosese geri kazandırılır ve deşarj yükü onda birine indirilir. Aynı zamanda difüzyon ve pH kontrolü iyi yönetilirse krom alım verimi $\%72$'den $\%85\text{–}90$'a çıkarılabilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Deri mühendisliğindeki en yaygın kamuoyu ve öğrenci yanılgısı, **"krom tabaklamada kullanılan üç değerlikli kromun ($\text{Cr}^{3+}$) zehirli ağır metal $\text{Cr}^{6+}$ ile aynı olduğu"** düşüncesidir. Endüstride kontrollü kullanılan bazik krom(III) sülfat düşük toksisitelidir; ancak yüksek pH, güçlü oksidanlar, UV veya uygunsuz yağ/depolama koşulları altında zararlı **altı değerlikli kroma ($\text{Cr}^{6+}$)** dönüşüm riski doğabilir. Bu nedenle antioksidan kullanımı ve ISO 17075 test doğrulaması zorunludur.

İkinci yanılgı, **"bitkisel (vejetal) tabaklamanın her durumda çevreci ve sorunsuz olduğu"** genellemesidir. Bitkisel tabaklama metal içermez; ancak yüksek miktarda tanen, daha uzun işlem süresi, yüksek su tüketimi ve arıtılması zor yüksek KOİ/renk yükü üretir. Doğru çevreci değerlendirme tek bir kimyasala bakarak değil **Yaşam Döngüsü Analizi (LCA)** ile yapılır. Üçüncü yanılgı ise "deri kalınlığı iki katına çıktığında difüzyon süresinin de iki katına çıkacağı" sanısıdır; Fick difüzyon ölçeği nedeniyle süre yaklaşık $L^2$ ile (dört kat!) büyür.

---

## 6. Öz Değerlendirme Soruları

1. Bir deri kesitinin dış yüzeyleri mavi-yeşil krom tutmuşken tam ortasının beyaz/ham kalması penetrasyon ve fiksasyon dengesi açısından hangi hatayı gösterir?  
   *İpucu:* Başlangıç pH'sının veya bazifikasyon zamanlamasının Fick difüzyonuna etkisini açıklayın.
2. Kireçlikten çıkan sülfürlü ($Na_2S$) atık suyun yanlışlıkla asidik pikle banyosuyla aynı kanalda karışması neden acil HAZOP riski yaratır?  
   *İpucu:* Oluşan gazın kimyasal formülünü ($H_2S$) ve toksisite tehlikesini belirtin.
3. Kolajenin izoelektrik noktasının ($\text{IEP} \approx 5{,}0\text{–}5{,}5$) altında ve üstünde net elektriksel yükü nasıldır; bu bilgi anyonik boyalar için neden önemlidir?  
   *İpucu:* $\text{pH} < \text{IEP}$ ortamında pozitif yüklenen liflerin negatif yüklü boya anyonlarını çekmesini yorumlayın.
4. Float oranını $\%120$'den $\%60$'a düşürmenin su tüketimi, enerji ve mekanik etki bakımından avantaj ve riski nedir?  
   *İpucu:* Isıtma enerjisi ve atık su hacmi düşüşüyle aşırı sürtünme/ısı artışını karşılaştırın.
5. Krom tabaklanmış bir deride kaynatma testiyle $T_s > 100\,^\circ\text{C}$ ölçülmesi kolajen yapısında neyi doğrular?  
   *İpucu:* Çapraz bağlanma yoğunluğunu ve hidrotermal kararlılığı açıklayın.

---

## Kaynakça

1. Covington, A. D., & Wise, W. R. (2019). *Tanning Chemistry: The Science of Leather* (2nd ed.). Royal Society of Chemistry.
2. Heidemann, E. (1993). *Fundamentals of Leather Manufacturing*. Eduard Roether KG.
3. Bird, R. B., Stewart, W. E., & Lightfoot, E. N. (2007). *Transport Phenomena* (2nd ed.). Wiley.
4. Callister, W. D., & Rethwisch, D. G. (2018). *Materials Science and Engineering* (10th ed.). Wiley.
5. ISO 3376, ISO 3380 & ISO 17075. *Leather — Physical, Shrinkage Temperature and Chromium(VI) Test Methods*.
