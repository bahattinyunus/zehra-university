[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Optik Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Optik Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Optik Mühendisliği** disiplinini ayakta tutan geometrik ve dalga optiği aksiyomlarını, kırılma ve yansıma yasalarını, kırınım sınırlı çözünürlük kuramını ve gerçek mercek tasarımındaki fiziksel ödünleşimleri tanıtır. Işık; yarıiletken litografisinden fiber optik omurgalara, teleskoplardan tıbbi endoskoplara ve otonom araç LiDAR sensörlerine kadar modern teknolojinin temel bilgi ve enerji taşıyıcısıdır. Kademe 02–04 arasındaki tüm lens tasarımı, interferometri, fotonik devreler ve lazer mühendisliği dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Optik biliminin sistematik temelleri XI. yüzyılda İbnü'l-Heysem'in *Kitâbü'l-Menâzır* adlı eserinde görmeyi deneysel ve geometrik bir modele oturtmasıyla atıldı. XVII. yüzyılda Willebrord Snellius kırılma yasasını nicelleştirdi; Pierre de Fermat ise ışığın iki nokta arasındaki en kısa *optik yolu* (en kısa zamanı) izlediğini ifade eden **Fermat İlkesi** ile geometrik optiği tek bir varyasyonel aksiyoma indirgedi. XIX. yüzyılda Thomas Young'ın çift yarık deneyi, Augustin-Jean Fresnel'in kırınım ve yansıma denklemleri ile James Clerk Maxwell'in elektromanyetik dalga kuramı ışığın dalga doğasını kanıtladı; Ernst Abbe ise mikroskop çözünürlüğünün mutlak kırınım sınırını keşfetti. XX. yüzyılda lazerin icadı ve optik fiberlerin geliştirilmesiyle optik, klasik mercek zanaatından modern **fotonik ve optik sistem mühendisliğine** dönüştü.

Epistemolojik açıdan optik mühendisliğinde hangi yaklaşımın seçileceği her zaman **dalga boyu ($\lambda$) ile sistem boyutu ($D$) oranına** bağlıdır. Alan üç çekirdek ilkeye yaslanır:

- **İlk İlkelerden Ölçek ve Model Seçimi:** Sistem boyutları dalga boyundan çok büyükse ($\lambda \ll D$) geometrik/ışın optiğiyle (ABCD matrisleri), açıklık veya yapı boyutları $\lambda$'ya yaklaştığında dalga/kırınım optiğiyle, düşük foton sayılarında ise kuantum optiğiyle modelleme yapmak.
- **Tekrarlanabilir Kalibrasyon ve Sapınç (Aberasyon) Kontrolü:** İdeal ince mercek denklemlerinin yalnızca eksene yakın (paraksiyel) ışınlarda geçerli olduğunu bilip gerçek prototipleri interferometre, MTF (Modülasyon Transfer Fonksiyonu) ve lazer profilometresiyle doğrulamak.
- **Lazer Güvenliği, Göz Sağlığı ve Sistem Yönetişimi:** Enerji yoğunluğu yüksek optik kaynakları (IEC 60825 lazer sınıflandırması), termal merceklenme etkilerini ve görüntüleme sistemlerinin güvenilirliğini tasarım aşamasında denetim altına almak.

<!-- uaos:gorsel -->
![Mercek](../../../assets/lessons/lens.webp)

> **🔎 Kavram Odağı · Mercek** — Mercek ya da lens ışığın yönünü değiştiren (kıran), ışık ışınlarını birbirine yaklaştıran ya da uzaklaştıran optik alet. Basit mercek tek bir optik elemanın kullanıldığı, bileşik mercek ise iki optik elemanın bir arada olduğu mercek tipidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Mercek)
>
> *Görsel: Daderot · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Double-lens_burning_apparatus,_Ehrenfried_Walther_von_Tschirnhaus,_Kieslingswalde_(today_Slawonice,_Poland),_c._1690_-_Mathematisch-Physikalischer_Salon,_Dresden_-_DSC08133.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Snell Yasası, Tam İç Yansıma ve Fresnel Kayıpları

Kırılma indisi $n = c/v$ olan iki saydam ortam arasındaki arayüzde gelen ve kırılan ışınların açıları **Snell Yasası** ile bağlanır:

$$n_1 \sin\theta_1 = n_2 \sin\theta_2$$

Işık yoğun ortamdan az yoğun ortama ($n_1 > n_2$) geçerken $\sin\theta_c = n_2 / n_1$ kritik açısının üstünde **tam iç yansıma (TIR)** gerçekleşir; optik fiberlerde ve prizmalarda ışığın kayıpsız yönlendirilmesinin temeli budur. Dik gelişte ($\theta_1 \approx 0$) iki dielektrik ortam arasındaki güç yansıma kaybı **Fresnel denklemiyle** hesaplanır:

$$R = \left(\frac{n_1 - n_2}{n_1 + n_2}\right)^2$$

Kaplamasız bir cam merceğin ($n = 1.52$) her hava-cam yüzeyinde ışığın yaklaşık $\%4.3$'ü yansıyarak kaybolur; çok elemanlı bir objektifte bu kayıpları $\%0.5$'in altına çekmek için **yansıma önleyici (AR) ince film kaplamalar** zorunludur.

### İnce Mercek, Mercek Yapıcı Denklemi ve Paraksiyel Yaklaşım

Yukarıdaki tarihi yakıcı düzenekteki gibi küresel mercekler, eksene yakın ışınlar için **ince mercek denklemi** ve **mercek yapıcı formülüyle** modellenir:

$$\frac{1}{f} = \frac{1}{s_o} + \frac{1}{s_i}, \qquad \frac{1}{f} = (n - 1)\left(\frac{1}{R_1} - \frac{1}{R_2}\right)$$

Burada $f$ odak uzaklığı, $s_o$ cisim mesafesi, $s_i$ görüntü mesafesi ve $R_1, R_2$ yüzey eğrilik yarıçaplarıdır. Enine büyütme $M = -s_i / s_o$ olur; negatif işaret görüntünün ters olduğunu bildirir. Bir mercek sisteminin ışık toplama gücü **sayısal açıklık** ($\mathrm{NA} = n \sin\theta$) veya **f-sayısı** ($f/\# = f / D$) ile ölçülür.

### Kırınım Sınırı (Rayleigh Kriteri) ve Bilgi Taşıma

Tüm aberasyonlar (küresel, kromatik, koma, astigmatizma) mükemmel şekilde düzeltilse dahi, ışığın dalga doğası gereği $D$ çaplı dairesel bir açıklıktan geçen noktasal ışık kaynağı bir Airy diski oluşturur. İki noktasal cismin birbirinden ayırt edilebilmesi için gereken minimum açısal ayrım **Rayleigh Kriteri** ile verilir:

$$\theta_{\min} = 1.22\,\frac{\lambda}{D}$$

Bu denklem, daha yüksek çözünürlüklü teleskopların neden daha büyük aynalara ($D$) ve yarıiletken litografi cihazlarının neden giderek daha kısa dalga boylarına (UV $\to$ DUV $\to$ $13.5\,\mathrm{nm}$ EUV) ihtiyaç duyduğunu tek başına açıklar.

### Optik Modelleme Rejimlerinin Karşılaştırması

| Modelleme Rejimi | Geçerlilik Koşulu | Temel Denklem / Araç | Tipik Uygulama Alanı | Gözden Kaçırdığı Olgu |
| :--- | :--- | :--- | :--- | :--- |
| **Geometrik (Işın) Optiği** | $\lambda \ll D$ | Snell, Fermat, ABCD matrisi | Kamera lensi, dürbün, ayna | Kırınım, girişim, polarizasyon |
| **Fiziksel (Dalga) Optiği** | Yapı boyutu $\sim \lambda$ | Huygens–Fresnel, Fourier optiği | Teleskop limiti, lazer demeti, AR kaplama | Tek foton / sıkıştırılmış ışık gürültüsü |
| **Elektromanyetik (Maxwell)** | Yapı $< \lambda$ (nano) | FDTD, RCWA | Metayüzey, fotonik kristal, kırınım ızgarası | Yüksek hesaplama maliyeti |
| **Kuantum Optiği** | Çok düşük foton sayısı | Yaratma/yok etme operatörleri | QKD, tek foton dedektör, kuantum sensör | Makroskopik karmaşık lens tasarımı |

---

## 3. Kavramsal Optik Sistem Tasarım Akışı

```mermaid
flowchart LR
    A["Spektral, FOV & Çözünürlük Hedefi"] --> B["Birinci Mertebe (Paraksiyel / ABCD)"]
    B --> C["Aberasyon Analizi & Işın İzleme"]
    C --> D["AR Kaplama & Kırınım (MTF) Kontrolü"]
    D --> E["Tolerans Analizi & Prototip Testi"]
    E -->|"İnterferometri Kalibrasyonu"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Görüntüleme Lensi, Fresnel Kaybı ve Rayleigh Çözünürlüğü

**Problem:** Bir endüstriyel kalite kontrol kamerası için odak uzaklığı $f = 50\,\mathrm{mm}$ ve açıklık çapı $D = 25\,\mathrm{mm}$ ($f/2$) olan tekil kaplamasız cam mercek ($n = 1.52$) değerlendirilmektedir. İncelenen devre kartı mercekten $s_o = 550\,\mathrm{mm}$ uzaklıktadır ve yeşil aydınlatma dalga boyu $\lambda = 550\,\mathrm{nm}$'dir.
1. Görüntünün keskin oluşacağı sensör mesafesini ($s_i$) ve büyütmeyi ($M$) bulun.
2. İki yüzeyli (hava–cam–hava) kaplamasız mercekten geçen ışığın yaklaşık geçirgenliğini (Fresnel kayıpları sonrası) hesaplayın.
3. Bu açıklığın $550\,\mathrm{mm}$ mesafede kuramsal olarak ayırt edebileceği en küçük fiziksel çizgi aralığını ($\Delta x_{\min}$) bulun.

**Adım 1 — Sensör Mesafesi ve Büyütme:**
İnce mercek denkleminden:
$$\frac{1}{s_i} = \frac{1}{f} - \frac{1}{s_o} = \frac{1}{50} - \frac{1}{550} = \frac{11 - 1}{550} = \frac{10}{550} = \frac{1}{55} \implies s_i = 55\,\mathrm{mm}$$
Enine büyütme:
$$M = -\frac{s_i}{s_o} = -\frac{55}{550} = -0.10$$
Görüntü ters ve cismin onda biri boyutundadır ($10\,\mathrm{mm}$'lik bir bileşen sensörde $1\,\mathrm{mm}$ yer kaplar).

**Adım 2 — Fresnel Yansıma Kaybı (Kaplamasız Cam):**
Tek bir hava–cam arayüzünde ($n_1 = 1.00, n_2 = 1.52$) dik geliş yansıması:
$$R = \left(\frac{1.00 - 1.52}{1.00 + 1.52}\right)^2 = \left(\frac{-0.52}{2.52}\right)^2 \approx (-0.2063)^2 \approx 0.0426 \ (\%4.26)$$
İki arayüz (giriş ve çıkış) üzerinden toplam geçirgenlik yaklaşık:
$$T_{\mathrm{toplam}} \approx (1 - R)^2 = (0.9574)^2 \approx 0.9166 \ (\%91.7)$$
(Sekiz elemanlı, yani $16$ yüzeyli bir kamera objektifinde AR kaplama olmasaydı geçirgenlik $(0.9574)^{16} \approx \%49.8$'e çöker ve yansıyan ışık ciddi hayalet görüntü/parlama yaratırdı!)

**Adım 3 — Rayleigh Kırınım Sınırı:**
$\lambda = 550 \times 10^{-9}\,\mathrm{m}$ ve $D = 25 \times 10^{-3}\,\mathrm{m}$ değerleriyle minimum açısal çözünürlük:
$$\theta_{\min} = 1.22 \times \frac{550 \times 10^{-9}}{25 \times 10^{-3}} = 1.22 \times 2.2 \times 10^{-5} = 2.684 \times 10^{-5}\,\mathrm{rad}$$
$s_o = 0.55\,\mathrm{m}$ mesafede ayırt edilebilir en küçük fiziksel detay:
$$\Delta x_{\min} \approx s_o \cdot \theta_{\min} = 0.55 \times 2.684 \times 10^{-5} \approx 1.48 \times 10^{-5}\,\mathrm{m} = 14.8\,\mu\mathrm{m}$$
(Not: Gerçek tekil küresel mercekte küresel ve kromatik aberasyonlar bu kuramsal sınıra ulaşmayı engeller; akromatik ikili/çoklu elemanlı tasarım gerekir.)

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Sensör megapikselini artırmak her zaman daha net görüntü verir"
Optik sistemin çözünürlüğünü **merceğin kırınım sınırı ve aberasyonları** belirler. Airy diski çapı piksel boyutundan çok büyükse megapikseli iki katına çıkarmak yeni bilgi eklemez; yalnızca aynı bulanık lekeyi daha fazla piksele yayar ("boş büyütme").

### Yanılgı 2: "Tek bir kalın veya büyük mercek tüm ışınları tek noktada toplar"
Küresel yüzeyli tek bir mercekte kenardan gelen ışınlar eksene yakın ışınlardan daha yakına odaklanır (**küresel sapınç**); ayrıca camın kırılma indisi dalga boyuna bağlı olduğundan ($n(\lambda)$) mavi ve kırmızı ışık farklı noktalara odaklanır (**kromatik sapınç**). Bu nedenle yüksek kaliteli görüntüleme sistemleri farklı cam türlerini (crown ve flint) birleştiren bileşik merceklerden oluşur.

### Yanılgı 3: "Işığı tam odaklamak yalnızca açıklığı büyütmekle ilgilidir"
Açıklığı ($D$) büyütmek ışık toplama gücünü artırıp kırınım sınırını iyileştirir, fakat aynı zamanda yüksek mertebe aberasyonları ve alan derinliği daralmasını şiddetlendirir. Gerçek optik mühendisliği, bu iki karşıt etki arasında en uygun **f-sayısı** noktasını bulma sanatıdır.

### Yanılgı 4: "Yansıma önleyici kaplama her açı ve her dalga boyunda %0 yansıma verir"
Çeyrek dalga ($\lambda / 4$) kalınlıklı tek katmanlı bir AR kaplama yalnızca hedeflenen tek bir dalga boyu ve dik gelişte yıkıcı girişimle yansımayı sıfıra yaklaştırır; geniş spektrum (görünür bölge) ve eğik açılar için çok katmanlı ince film yığınları tasarlanmalıdır.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Optik Mühendisliği* için Fermat ilkesi, Snell yasası, tam iç yansıma, Fresnel kaybı, ince mercek denklemi, sayısal açıklık ($\mathrm{NA}$), f-sayısı, Rayleigh kriteri, Airy diski, küresel/kromatik sapınç, AR kaplama ve MTF kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Yukarıdaki örnekte 8 elemanlı (16 yüzeyli) kaplamasız bir objektifin %50 ışık kaybına uğradığını doğrulayın; her yüzeyin yansımasını %0.5'e indiren AR kaplama eklendiğinde toplam geçirgenliğin kaça çıkacağını hesaplayın.
3. **Başlangıç Problemi:** Kırılma indisi $n_1 = 1.48$ olan bir optik fiber çekirdeği ile $n_2 = 1.46$ olan kılıf arasındaki kritik açıyı ($\theta_c$) ve bu fiberin havadaki yaklaşık sayısal açıklığını ($\mathrm{NA} = \sqrt{n_1^2 - n_2^2}$) adım adım bulun.
4. **Literatür Özeti:** Eugene Hecht'in *Optics* kitabının geometrik optik veya kırınım bölümünden bir alt başlığı okuyup 300 kelimelik eleştirel özet hazırlayın.

---

## 7. Öz Değerlendirme Soruları

1. **Kırılma indisi $n_1 = 1.50$ olan camdan havaya ($n_2 = 1.00$) geçen bir ışık ışını için tam iç yansımanın başladığı kritik açı yaklaşık kaç derecedir?**  
   *İpucu:* $\sin\theta_c = 1.00/1.50 \approx 0.667 \implies \theta_c \approx 41.8^\circ$.
2. **Bir teleskopun ayna çapı $D$ iki katına çıkarıldığında Rayleigh açısal çözünürlük sınırı ve ışık toplama gücü nasıl değişir?**  
   *İpucu:* $\theta_{\min}$ yarıya düşer (2 kat keskinlik); alan $D^2$ ile büyüdüğü için ışık toplama gücü 4 katına çıkar.
3. **Kromatik sapınç (renk sapması) hangi temel malzeme özelliğinden kaynaklanır?**  
   *İpucu:* Dispersiyon — camın kırılma indisinin dalga boyuna bağlı olarak değişmesi ($n(\lambda)$).
4. **Aynı cisim ve açıklık koşullarında dalga boyunu yeşilden ($550\,\mathrm{nm}$) mora ($405\,\mathrm{nm}$) düşürmek kırınım sınırlı çözünürlüğü nasıl etkiler?**  
   *İpucu:* $\theta_{\min} = 1.22\lambda/D$ olduğundan daha kısa dalga boyu daha küçük (daha keskin) ayrıntıları çözebilir.
5. **Optik sistemlerde neden "küçük f-sayısı her zaman daha net fotoğraf çeker" genellemesi yanlıştır?**  
   *İpucu:* Çok küçük f-sayısında (geniş açıklıkta) alan derinliği daralır ve küresel/koma aberasyonları büyür.

---

## Kaynakça

- **E. Hecht** — *Optics* (5. Baskı, Pearson, 2017): Geometrik optik, dalga ve kırınımın temel ders kitabı.
- **M. Born & E. Wolf** — *Principles of Optics* (7. Baskı, Cambridge University Press): Elektromanyetik ışık kuramının ansiklopedik başyapıtı.
- **B. E. A. Saleh & M. C. Teich** — *Fundamentals of Photonics* (3. Baskı, Wiley): Modern fotonik, fiber optik ve kuantum optiği kanonu.
- **W. J. Smith** — *Modern Optical Engineering* (4. Baskı, McGraw-Hill): Uygulamalı mercek tasarımı ve aberasyon mühendisliği.
- **J. W. Goodman** — *Introduction to Fourier Optics* (4. Baskı, W. H. Freeman): Kırınım, MTF ve optik görüntüleme sistem analizi.
