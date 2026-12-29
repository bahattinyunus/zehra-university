[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔭 Geometrik Optik, Radyometri ve Görüntüleme Fiziği Aksiyomları

### *Fotoğraf · Kademe 01 Ders ve Uygulama Modülü*

> *“Işık olmadan madde dilsizdir; optik yasalar ise ışığın sensör ve zihinle konuşma biçimidir.”* — **İbn-i Heysem (uyarlama)**

---

## 🎯 Modülün Amacı

Kademe 01; mercek oluşumunun geometrik optik denklemlerini, pozlama değeri (*EV*) ve sensör foton gürültüsü istatistiğini, alan derinliği ve kırınım (*diffraction*) sınırlarını, insan görme sisteminin renk algısı modellerini (**CIE XYZ / sRGB / Adobe RGB**) ve fotografik anlam kuramını aynı bilimsel çatı altında kurar.

<!-- uaos:gorsel -->
![Fotoğraf makinesi](../../../assets/lessons/camera.webp)

> **🔎 Kavram Odağı · Fotoğraf makinesi** — Fotoğraf makinesi ışık ile resim çizmeye yarayan cihazdır. Tek veya temel amacı hareketsiz görüntülerin (fotoğrafların) kaydedilmesidir. Temel düzeyde, fotoğraf makineleri kapalı kutulardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Foto%C4%9Fraf_makinesi)
>
> *Görsel: Kameraprojekt Graz 2015 · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LEI0440_Leica_IIIf_chrom_-_Sn._580566_1951-52-M39_Blitzsynchron_front_view-6531_hf-.jpg)*
<!-- /uaos:gorsel -->

---

## ⚖️ Fotoğraf Biliminin Temel Aksiyomları

### 1. İnce Mercek, Alan Derinliği ve Hiperfokal Mesafe
Odak uzaklığı $f$ olan bir mercekte cisim mesafesi $s_o$ ile görüntü mesafesi $s_i$ ilişkisi ve kabul edilebilir karışıklık dairesi (*Circle of Confusion*, $c$) için hiperfokal mesafe $H$:

$$\frac{1}{f} = \frac{1}{s_o} + \frac{1}{s_i}, \qquad H = \frac{f^2}{N c} + f$$

Kamerayı tam $H$ mesafesine netlediğinizde, $H/2$ ile sonsuz ($\infty$) arasındaki tüm sahne kabul edilebilir netlikte kalır. Bu mesafe, diyafram sayısı ($N$) kısıldıkça kısalır; odak uzaklığı büyüdükçe ise **karesel** olarak ($f^2$) uzar.

### 2. Kırınım Sınırı (*Airy Disk*) ve Sensör Örneklemesi
Diyafram kısıldıkça (büyük $N$) ışık dalgaları diyafram bıçaklarının kenarlarından bükülür; noktasal bir ışık kaynağının sensörde oluşturduğu **Airy diski** çapı:

$$d_{\text{Airy}} = 2.44 \, \lambda \, N$$

Tam kare (*Full-Frame*) bir sensörde ($c \approx 0.030\text{ mm}$) veya yüksek megapikselli gövdelerde $f/16$ ötesi genellikle kırınım nedeniyle mikro-kontrast ve keskinlik kaybına yol açar. Dolayısıyla fotoğrafçılıkta en iyi keskinlik çoğu zaman **mercek aberasyonlarının azaldığı** ama **kırınımın henüz baskın olmadığı** orta diyaframlarda ($f/5.6$–$f/11$) yakalanır.

### 3. Pozlama Değeri (*EV*) ve Foton İstatistiği
Pozlama üçgeni (diyafram $N$, örtücü süresi $t$, sensör kazancı ISO) radyometrik olarak tek bir logaritmik ölçekte özetlenir:

$$EV_{100} = \log_2\left(\frac{N^2}{t}\right) \qquad (\text{ISO } 100)$$

Bir pikselde yakalanan ortalama foton sayısı $\mu$ ise **Poisson foton gürültüsü** (*shot noise*) $\sigma_{\text{shot}} = \sqrt{\mu}$ kadardır; bu nedenle Sinyal–Gürültü Oranı $\text{SNR} \approx \frac{\mu}{\sqrt{\mu}} = \sqrt{\mu}$ olarak büyür. Düşük ışıklı gölgeleri aydınlatmak yerine sensörün lineer yapısında parlak tonları patlatmadan mümkün olduğunca fazla foton toplamak (**ETTR** — *Expose to the Right*) en yüksek dinamik aralığı ve en düşük gürültüyü verir.

### 4. Sensör Formatları Karşılaştırma Tablosu

| Format | Sensör Boyutu (yakl.) | Kırpma Çarpanı | Tipik $c$ Değeri (mm) | Alan Derinliği & Gürültü Etkisi |
| :--- | :--- | :---: | :---: | :--- |
| **Orta Format** | 43.8 × 32.9 mm | `0.79×` | `0.038` | En geniş foton toplama alanı, sığ alan derinliği, yüksek dinamik aralık. |
| **Tam Kare (Full-Frame)** | 36.0 × 24.0 mm | `1.0×` | `0.030` | Referans endüstri standardı; denge ve geniş lens ekosistemi. |
| **APS-C** | 23.5 × 15.6 mm | `1.5×` | `0.020` | Aynı eşdeğer görüş açısında ~1.2 durak daha geniş alan derinliği. |
| **Micro 4/3** | 17.3 × 13.0 mm | `2.0×` | `0.015` | Kompakt gövde; kırınım sınırı daha açık diyaframlarda ($f/8$–$f/11$) başlar. |

### 5. Sayısal Işık Yakalama ve Renk Dönüşüm Zinciri

```mermaid
flowchart LR
    L["Sahne Işınımı\nL(x, y, λ)"] --> LENS["Mercek Optiği\n(MTF & Aberasyonlar)"]
    LENS --> CFA["Bayer Renk Filtresi\n(RGGB Mozaik)"]
    CFA --> ADC["Fotodiyot & ADC\n(Foton Shot + Okuma Gürültüsü)"]
    ADC --> ISP["Demosaicing & Beyaz Dengesi\n(Lineer RAW -> CIE XYZ)"]
    ISP --> OUT["Ton Eğrisi & Gamut\n(sRGB / Adobe RGB / Baskı)"]
```

*Görüntüleme Estetiği Bağlantısı:* Optik ve radyometri *nasıl kaydedildiğini* açıklar; Roland Barthes'ın **Studium** (kültürel/bilgisel okuma) ve **Punctum** (izleyiciyi derinden etkileyen beklenmedik ayrıntı) kavramları ise görüntünün *neden anlam kazandığını* çözümler.

---

## 🔬 Çözümlü Optik Uygulama: Hiperfokal Mesafe, Kırınım Dengesi ve EV Eşdeğerliği

**Problem:** Tam kare (*Full-Frame*, $c = 0.030\text{ mm}$) bir gövdede $f = 35\text{ mm}$ geniş açı lens ile gün doğumu manzara çekimi yapılacaktır.

1. **$f/8$ diyaframda hiperfokal mesafeyi hesaplayınız:**
   $$H = \frac{35^2}{8 \times 0.030} + 35 = \frac{1225}{0.24} + 35 \approx 5104 + 35 = 5139\text{ mm} \approx 5.14\text{ m}$$
2. **Net Alan Başlangıcı:** Lens $5.14\text{ m}$ mesafeye netlendiğinde $H / 2 \approx 2.57\text{ metreden}$ sonsuza ($\infty$) kadar tüm ön plan ve ufuk kabul edilebilir netlikte çıkar.
3. **Kırınım Kontrolü ($\lambda = 550\text{ nm}$ yeşil ışık):**
   $$d_{\text{Airy}} = 2.44 \times 0.55\,\mu\text{m} \times 8 \approx 10.7\,\mu\text{m}$$
   $4.3\,\mu\text{m}$ piksel aralığına sahip modern bir sensörde $f/8$ henüz kırınım eşiği sınırındayken $f/22$ değerinde $d_{\text{Airy}} \approx 29.5\,\mu\text{m}$ olur ve görüntü belirgin biçimde yumuşar. *(Ön plan 1 metredeyse $f/22$ kullanmak yerine iki farklı netleme karesiyle **focus stacking** yapmak daha keskin sonuç üretir.)*
4. **Pozlama Değeri ($EV$) Eşdeğerlik Kontrolü:** Sahne ISO 100'de `f/8` ve `1/125 s` gerektiriyorsa:
   $$EV_{100} = \log_2\left(\frac{8^2}{1/125}\right) = \log_2(64 \times 125) = \log_2(8000) \approx 13.0\ \text{EV}$$
   Aynı sahneyi hareket dondurmak için **`1/500 s`** (+2 durak hızlı) ile çekmek isterseniz, diyaframı 2 durak açarak **`f/4`** seçmelisiniz ($\frac{4^2}{1/500} = 16 \times 500 = 8000 \rightarrow 13.0\ \text{EV}$).

---

## ⚠️ Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“ISO ayarını yükseltmek sensörün ışığa olan fiziksel duyarlılığını artırır ve daha çok foton yakalar.”** — *Eleştiri:* Çoğu modern sensörde kuantum verimliliği sabittir; ISO artışı esasen yakalanan sınırlı foton sinyalini **analog/dijital olarak yükseltmektir**. Gürültünün asıl nedeni yüksek ISO değil, **yetersiz ışık (düşük foton sayısı)** ve kötü SNR'dir.
2. **“Maksimum keskinlik için manzara fotoğraflarında her zaman en kısık diyafram ($f/22$–$f/32$) kullanılmalıdır.”** — *Eleştiri:* En kısık diyafram alan derinliğini büyütür ama **Airy diski kırınımı** nedeniyle tüm karedeki çözünürlüğü düşürür; yüksek piksel yoğunluklu sensörlerde bu kayıp çok daha erken başlar.
3. **“Yüksek çözünürlüklü JPEG ile RAW dosya aynı düzenleme esnekliğini sunar.”** — *Eleştiri:* JPEG tipik olarak **8-bit** (256 ton/kanal), sıkıştırılmış ve beyaz dengesi kalıcı olarak pişirilmiş bir çıktıdır; RAW ise **12–14-bit** (4.096–16.384 ton/kanal) lineer sensör verisini korur ve parlak/gölge kurtarma ile renk yönetiminde üstündür.
4. **“Daha fazla megapiksel her zaman daha iyi görüntü kalitesi ve daha az gürültü demektir.”** — *Eleştiri:* Aynı sensör boyutuna daha çok piksel sığdırmak lens kalitesi ve kırınım eşiğini zorlar; düşük ışık gürültüsü ise tekil piksel boyutundan çok **toplam sensör alanına ve toplam ışık miktarına** bağlıdır.

---

## 📝 Öz Değerlendirme Soruları

1. **Soru:** Tam kare ($c = 0.030\text{ mm}$) gövdede $f = 50\text{ mm}$ lens ve `f/8` diyafram kullanıldığında hiperfokal mesafe yaklaşık kaç metredir?
   *İpucu:* $H = \frac{50^2}{8 \times 0.030} + 50 = \frac{2500}{0.24} + 50 \approx 10.47\text{ m}$.
2. **Soru:** Aynı sahnede `f/11` değerinden `f/22`'ye geçildiğinde Airy diski çapı nasıl değişir ve bunun nedeni nedir?
   *İpucu:* $d_{\text{Airy}} = 2.44\lambda N$ doğrusal bağıntısı gereği iki katına çıkar.
3. **Soru:** `f/5.6`, `1/250 s` (ISO 100) ile tam olarak aynı pozlama miktarını veren ve 1 durak daha geniş alan derinliği sağlayan eşdeğer diyafram–örtücü çifti nedir?
   *İpucu:* `f/8` (+1 durak kısık) ve `1/125 s` (+1 durak uzun pozlama).
4. **Soru:** Bayer renk filtresi (*RGGB*) neden yeşil piksellere kırmızı ve mavinin iki katı alan ayırır?
   *İpucu:* İnsan gözünün yeşil (~550 nm) parlaklık duyarlılığının yüksek oluşu ve keskinlik algısının luminans kanalına dayanması.
5. **Soru:** Roland Barthes'ın *Studium* ve *Punctum* kavramlarını bir belgesel veya sokak fotoğrafı örneği üzerinden ayırt edin.
   *İpucu:* Tarihsel/kültürel genel okuma alanı ile izleyiciyi kişisel olarak yakalayan tekil görsel kırılmayı karşılaştırın.

---

## Kaynakça

- **Ray, Sidney F.** *Applied Photographic Optics* (3rd ed.). Focal Press.
- **Gonzalez, Rafael C. & Woods, Richard E.** *Digital Image Processing.* Pearson.
- **Barthes, Roland.** *Camera Lucida (Karanlık Oda).* Altıkırkbeş / Hill and Wang.
- **Adams, Ansel.** *The Negative & The Camera.* Little, Brown and Company.
- **Allen, E. & Triantaphillidou, S.** *The Manual of Photography.* Focal Press.
- **İbn-i Heysem.** *Kitâbü'l-Menâzır (Optik Kitabı).*
