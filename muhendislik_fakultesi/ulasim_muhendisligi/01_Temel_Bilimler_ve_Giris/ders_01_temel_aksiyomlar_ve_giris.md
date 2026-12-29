[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Ulaşım Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Ulaşım Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Ulaşım mühendisliği, yalnızca daha geniş yollar inşa etme sanatı değil; sınırlı kentsel alan ve zaman içinde insan, yük ve erişilebilirlik akışını güvenli ve adil biçimde yönetme bilimidir.”*

Bu modül, **Ulaşım Mühendisliği** disiplinini ayakta tutan trafik akış teorisi (temel diyagram), dört aşamalı ulaşım talep modellemesi, sinyalize kavşak gecikme ve devre optimizasyonu (Webster), ağ dengesi (**Wardrop ilkeleri** ve **Braess paradoksu**) ile hizmet düzeyi (**LOS**) aksiyomlarını sunar. Bir karayolu, otoyol kavşağı veya toplu taşıma koridoru yalnızca geometrik ve yapısal olarak değil; sürücü davranışı, kapasite darboğazları, kaza riski ve sürdürülebilir hareketlilik (mobility) açısından aynı sistem çerçevesinde çözümlenir.

---

## 1. Epistemik Çekirdek İlkeler

- **Trafik Akışının Fiziksel Sınırı:** Yollar sonsuz kapasiteli borular değildir; yoğunluk ($k$) kritik eşiği ($k_c$) aştığında hız ($v$) ve akım ($q$) aynı anda çöker. Yani **daha fazla araç eklemek daha fazla insan taşımak anlamına gelmez**.
- **Talep Türetilmiş Bir İhtiyaçtır (Derived Demand):** İnsanlar genellikle hareket etmek için değil; iş, eğitim, sağlık ve ticarete *erişmek* için seyahat eder. Arazi kullanımı ve ulaşım yatırımları birbirinden ayrı düşünülemez.
- **Uyarılmış Talep (Induced Demand) ve Sistem Dengesi:** Şehir içinde yeni otoyol şeridi eklemek, seyahat maliyetini geçici olarak düşürdüğünden yeni araç trafiğini çeker ve birkaç yıl içinde tıkanıklık eski seviyesine döner. Gerçek çözüm, modlar arası (raylı sistem, otobüs, yaya, bisiklet) entegre kapasite yönetimidir.

<!-- uaos:gorsel -->
![Köprülü kavşak](../../../assets/lessons/interchange_road.webp)

> **🔎 Kavram Odağı · Köprülü kavşak** — Köprülü kavşak, en az iki farklı seviyeden (alt geçit ve üst geçit), tünellerden oluşan, kesintisiz ve güvenli trafik akışı sağlayan kavşaklardır. İki veya daha fazla karayolu veya otoyol arasında trafiğin hareketine izin vermek için seviye ayrımı kullanır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/K%C3%B6pr%C3%BCl%C3%BC_kav%C5%9Fak)
>
> *Görsel: kallerna · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lakalaivan_eritasoliittym%C3%A4_1.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Trafik Akım Temel Denklemi ve Greenshields Modeli

Kararlı trafik akımında üç temel makroskobik değişken — akım/debi ($q$, araç/saat), yoğunluk ($k$, araç/km) ve uzaysal ortalama hız ($v$, km/saat) — birbirine şu temel denklemle bağlıdır:

$$q = k \cdot v$$

**Greenshields** doğrusal hız–yoğunluk modelinde serbest akış hızı $v_f$ ve sıkışıklık (jam) yoğunluğu $k_j$ olmak üzere:

$$v(k) = v_f\left(1 - \frac{k}{k_j}\right) \implies q(k) = v_f\left(k - \frac{k^2}{k_j}\right)$$

Bu parabolik ilişkinin maksimumu (**şerit kapasitesi**, $q_{\max}$) $k_c = k_j / 2$ ve $v_c = v_f / 2$ noktasında gerçekleşir:

$$q_{\max} = \frac{v_f \cdot k_j}{4}$$

### 2.2. Webster Optimum Kavşak Sinyal Devre Süresi

Sinyalize bir kavşakta toplam kayıp süre $L$ (saniye) ve kritik fazların akım/doygunluk oranları toplamı $Y = \sum_i (q_i / s_i) < 1$ olmak üzere ortalama araç gecikmesini en aza indiren **Webster optimum devre süresi ($C_0$)**:

$$C_0 = \frac{1{,}5 L + 5}{1 - Y}$$

Burada $Y \to 1$ oldukça (doygunluk yaklaştıkça) optimum devre süresi hızla büyür ve kuyruklar kararsız hâle gelir.

### 2.3. Dört Aşamalı Ulaşım Talep Modeli ve Wardrop İlkeleri

Bölgesel ulaşım planlaması dört ardışık aşamada modellenir: **(1) Yolculuk Üretimi**, **(2) Yolculuk Dağıtımı (Çekim Modeli)**, **(3) Türel Seçim (Logit Modeli)** ve **(4) Ağ Ataması**. Ağ atamasında sürücülerin bencilce kendi seyahat süresini minimize ettiği **Wardrop 1. İlkesi (Kullanıcı Dengesi — UE)**, genellikle toplam sistem süresini minimize eden **Wardrop 2. İlkesi (Sistem Optimumu — SO)** ile örtüşmez.

### 2.4. Karayolu Hizmet Düzeyi (HCM LOS) Özet Tablosu

| LOS Sınıfı | Trafik Koşulu | Hız & Manevra Serbestisi | Operasyonel Yorum |
| :---: | :--- | :--- | :--- |
| **A** | Serbest akış | Çok yüksek, sıfır etkileşim | Ekonomik olarak aşırı kapasiteli olabilir |
| **B** | Kararlı akış | Yüksek, hafif araç varlığı | Kırsal otoyollar için tipik hedef |
| **C** | Kararlı akış | Orta-yüksek, manevra dikkat ister | Kentsel ana arterlerde tasarım hedefi |
| **D** | Kararsızlığa yaklaşan | Düşük esneklik, kuyruk başlangıcı | Yoğun saatlerde kabul edilebilir sınır |
| **E** | Kapasitede akış ($q \approx q_{\max}$) | Çok hassas, her frenleme dalga yayar | Küçük bir kaza tüm akışı çökertir |
| **F** | Zorunlu/tıkanık akış | Dur-kalk, düşük hız & yüksek gecikme | Arz < talep; şok dalgası hâkim |

---

## 3. Entegre Ulaşım Planlama ve Tasarım Akışı

```mermaid
flowchart LR
    A["Arazi Kullanımı & Seyahat Anketi (O-D)"] --> B["4 Aşamalı Talep Modeli"]
    B --> C["Türel Pay & Ağ Ataması (UE / SO)"]
    C --> D["Kapasite, Kavşak (Webster) & LOS Analizi"]
    D --> E["Güvenlik (Vizyon Sıfır) & Emisyon Değerlendirmesi"]
    E -->|"Sinyal / Toplu Taşıma Optimizasyonu"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Greenshields Kapasite ve Webster Kavşak Hesabı

**Problem (İki Parçalı):**
1. **Bölüm A (Otoyol Akım Analizi):** Bir kentsel ekspres yol şeridinde trafik akımının Greenshields modeline uyduğu gözlemlenmiştir. Serbest akış hızı $v_f = 100\;\text{km/h}$ ve tam sıkışıklık yoğunluğu $k_j = 120\;\text{araç/km}$'dir. (i) Şerit teorik kapasitesini ($q_{\max}$), (ii) kritik hız ve yoğunluğu ($v_c, k_c$), (iii) bir kaza sonrası yoğunluğun $k = 90\;\text{araç/km}$'ye çıkması durumunda oluşacak hızı ve debiyi hesaplayınız.
2. **Bölüm B (Sinyalize Kavşak):** İki fazlı bir kavşakta kuzey-güney yönü kritik akımı $q_1 = 630\;\text{araç/h}$ ($s_1 = 1.800\;\text{araç/h}$), doğu-batı yönü kritik akımı $q_2 = 540\;\text{araç/h}$ ($s_2 = 1.800\;\text{araç/h}$) ve faz başına toplam kayıp süre $l = 4\;\text{s}$ ($L = 8\;\text{s}$) ise **Webster optimum devre süresini ($C_0$)** ve her fazın etkin yeşil süresini ($g_1, g_2$) bulunuz.

**Çözüm:**

1. **Bölüm A (i–ii) — Maksimum Kapasite ve Kritik Değerler:**
   $$k_c = \frac{k_j}{2} = \frac{120}{2} = \mathbf{60\;\text{araç/km}}, \qquad v_c = \frac{v_f}{2} = \frac{100}{2} = \mathbf{50\;\text{km/h}}$$
   $$q_{\max} = \frac{v_f \cdot k_j}{4} = \frac{100 \times 120}{4} = \mathbf{3.000\;\text{araç/h}}$$

2. **Bölüm A (iii) — Tıkanık Bölge ($k = 90\;\text{araç/km}$):**
   $$v(90) = 100\left(1 - \frac{90}{120}\right) = 100 \times 0{,}25 = \mathbf{25\;\text{km/h}}$$
   $$q(90) = 90 \times 25 = \mathbf{2.250\;\text{araç/h}}$$
   *Kritik Yorum:* Yoğunluk kritik değerin (60) üzerine çıktığında yolda daha fazla araç olmasına rağmen saatte geçen araç sayısı $3.000$'den **$2.250$'ye düşmüştür** (kapasite kaybı: `%25`). Aynı $q = 2.250\;\text{araç/h}$ debisi serbest akış tarafında $k = 30\;\text{araç/km}$ ve $v = 75\;\text{km/h}$ ile de taşınabilir!

3. **Bölüm B — Webster Devre ve Yeşil Süreler:**
   Akım oranları:
   $$y_1 = \frac{630}{1.800} = 0{,}35, \qquad y_2 = \frac{540}{1.800} = 0{,}30, \qquad Y = y_1 + y_2 = 0{,}65$$
   Optimum devre süresi:
   $$C_0 = \frac{1{,}5 \times 8 + 5}{1 - 0{,}65} = \frac{17}{0{,}35} \approx \mathbf{48{,}6\;\text{s}} \;\;(\text{pratikte } 50\;\text{s yuvarlanır})$$
   Toplam etkin yeşil süre ($C_0 = 50\;\text{s}$ için):
   $$G_{\text{eff}} = C_0 - L = 50 - 8 = 42\;\text{s}$$
   Orantılı dağıtım:
   $$g_1 = 42 \times \frac{0{,}35}{0{,}65} \approx \mathbf{22{,}6\;\text{s}}, \qquad g_2 = 42 \times \frac{0{,}30}{0{,}65} \approx \mathbf{19{,}4\;\text{s}}$$
   Kontrol: $22{,}6 + 19{,}4 + 8 = 50\;\text{s}$.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Tıkanıklığı bitirmenin en kesin yolu her darboğaza yeni bir karayolu şeridi veya köprülü kavşak eklemektir."*
   **Gerçek:** **Uyarılmış talep** ve **Braess paradoksu** nedeniyle kapasite artışı kısa vadede rahatlama sağlasa da orta vadede özel araç kullanımını özendirerek daha geniş bir tıkanıklığa veya hatta ortalama seyahat süresinin *artmasına* yol açabilir.

2. **Yanılgı:** *"Trafik ışıklarında devre süresini sürekli uzatmak (ör. 180–240 saniye) kavşak kapasitesini ve konforu her zaman artırır."*
   **Gerçek:** Çok uzun devreler yeşil geçişte kayıp oranı ($L/C$) düşürse de kırmızıda bekleyen sürücülerin ve yayaların **ortalama gecikme süresini ve kuyruk boyunu** dramatik biçimde artırır; taşan kuyruklar bir önceki kavşağı da kilitleyerek (**spillback**) ağı felç eder.

3. **Yanılgı:** *"Hız limitini 50 km/h'den 70 km/h'ye yükseltmek şehir içi bir caddede taşınan araç sayısını kesinlikle artırır."*
   **Gerçek:** Şehir içinde kapasiteyi belirleyen asıl unsur seyir hızı değil, **kavşak sıklığı ve güvenlik mesafesi** (headway) değeridir. Ayrıca yüksek hız çarpışma enerjisini $v^2$ oranında büyütüp yaya ölüm olasılığını katlayarak artırır.

4. **Yanılgı:** *"Otobüs veya metro şeridinden bir araba şeridini ayırmak toplam yolcu kapasitesini düşürür."*
   **Gerçek:** Standart bir otomobil şeridi saatte yaklaşık **1.500–2.000 kişi** taşırken, ayrılmış bir otobüs (BRT) şeridi **8.000–15.000 kişi/saat**, ağır metro hattı ise tek yönde **30.000–60.000 kişi/saat** taşır. Doğru metrik araç sayısı değil **kişi/saat** kapasitesidir.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir yol kesitinde $q = k \cdot v$ temel ilişkisinde sabit $q = 1.800\;\text{araç/h}$ akımının neden hem yüksek hız–düşük yoğunluk hem de düşük hız–yüksek yoğunluk olmak üzere iki farklı duruma karşılık geldiğini açıklayınız.
   *İpucu:* Parabolik $q\text{–}k$ eğrisinde $k_c$ tepe noktasının sol ve sağ kollarını karşılaştırın.

2. **Soru:** Şehir içi kavşaklarda "iki faz yerine dört/beş ayrı korumalı dönüş fazı" eklemek Webster denklemindeki toplam kayıp süreyi ($L$) ve $C_0$'ı nasıl etkiler?
   *İpucu:* Her yeni fazın ek sarı + tüm-kırmızı kayıp süresi getirdiğini dikkate alın.

3. **Soru:** **Braess paradoksu** nedir ve Wardrop Kullanıcı Dengesi (UE) ile Sistem Optimumu (SO) arasındaki fark bu paradoksu nasıl açıklar?
   *İpucu:* Her sürücünün bencilce kendi en kısa yolunu seçmesinin diğerlerinin yolunu yavaşlatan dışsallık (externality) yaratmasını açıklayın.

4. **Soru:** Bir köprülü kavşakta (ör. yonca tipi) şerit katılma–ayrılma (weaving) bölgesi neden kapasiteyi düşüren en kritik güvenlik noktasıdır?
   *İpucu:* Çok kısa mesafede giren ve çıkan araçların çapraz şerit değiştirmesini değerlendirin.

5. **Soru:** Vizyon Sıfır (Vision Zero) trafik güvenliği felsefesi klasik "sürücü hatası" yaklaşımından hangi temel varsayımla ayrılır?
   *İpucu:* İnsan hatasını kaçınılmaz kabul edip yol geometrisi ve hız limitini **ölümcül enerji eşiğinin altında** tutma ilkesini açıklayın.

---

## Kaynakça

- **Fred L. Mannering & Scott S. Washburn** — *Principles of Highway Engineering and Traffic Analysis*, Wiley.
- **Roger P. Roess, Elena S. Prassas & William R. McShane** — *Traffic Engineering*, Pearson.
- **Juan de Dios Ortúzar & Luis G. Willumsen** — *Modelling Transport*, Wiley.
- **TRB** — *Highway Capacity Manual (HCM)*.
- **Vukan R. Vuchic** — *Urban Transit: Operations, Planning, and Economics*, Wiley.
