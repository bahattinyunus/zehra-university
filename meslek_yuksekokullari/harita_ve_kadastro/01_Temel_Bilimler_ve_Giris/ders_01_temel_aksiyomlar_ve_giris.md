[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Harita ve Kadastro: Temel Aksiyomlar ve Kuramsal Giriş
### *Harita ve Kadastro · Kademe 01 Ders ve Uygulama Modülü*

> *“Yeryüzünü doğru ölçemeyen bir toplum, mülkiyetini, altyapısını ve geleceğini sağlam temeller üzerine kuramaz.” — **İslam dünyasının ve modern jeodezinin ölçüm geleneğine ithafen***

Harita ve kadastro, yeryüzündeki doğal ve yapay ayrıntıların üç boyutlu konumlarını bilimsel yöntemlerle belirleyen, bu verileri matematiksel projeksiyonlarla düzleme aktaran ve taşınmaz mülkiyetinin hukuki-teknik güvencesini üreten temel bir mühendislik teknolojisi disiplinidir. Bir yolun eğiminden bir barajın deformasyon izlemesine, bir arsanın tapu sınırından kentsel altyapı bilgi sistemlerine (CBS/GIS) kadar her mekansal karar harita ve kadastro verisine dayanır. Bu modül, ileri GNSS, fotogrametri, dengeleme hesabı ve kadastro mevzuatı derslerinin üzerine kurulacağı geometrik aksiyomları, hata kuramı ilkelerini ve saha ölçüm disiplinini ortaya koyar.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Harita ve kadastro disiplininin epistemik çekirdeği üç temel ilke üzerine oturur: **ölçümde sıfır mutlakiyet ilkesi**, **bütünden özele (referans ağı) çalışma prensibi** ve **hukuki-teknik izlenebilirlik**. Ölçümde sıfır mutlakiyet ilkesi, doğada hiçbir uzunluğun, açının veya yükseklik farkının “mutlak sıfır hatayla” ölçülemeyeceğini kabul eder. Aletin kalibrasyon kusuru, atmosferik kırılma, sıcaklık genleşmesi ve gözlemci sınırlılıkları her ölçüme küçük sapmalar ekler; dolayısıyla profesyonellik hatasız ölçmek değil, hatayı modelleyip sınırlandırmak, fazlalık ölçüler (*redundancy*) alarak dengelemek ve ölçümün belirsizliğini raporlamaktır.

İkinci ilke olan bütünden özele çalışma (*from whole to part*), geniş bir alanda önce yüksek hassasiyetli ana kontrol noktaları (nirengi/GNSS/poligon ağları) kurup ardından yerel detay alımlarını bu ağa bağlamayı emreder. Tersi yapıldığında—yani tek tek parselleri veya bina köşelerini zincirleme ölçerek genişletmeye çalışıldığında—her adımda doğan küçük hatalar kümülatif biçimde birikerek büyük konum kaymalarına ve sınır uyuşmazlıklarına yol açar.

Üçüncü ilke ise kadastro verisinin aynı zamanda **mülkiyet hakkı** üretmesidir. Bir parsel köşesinin birkaç desimetre kaydırılması yalnızca geometrik bir çizim hatası değil, doğrudan bireylerin anayasal mülkiyet hakkına ve kamu güvenine zarar veren hukuki bir sonuçtur. Bu nedenle saha ölçüm krokileri, koordinat listeleri, alet kalibrasyon kayıtları ve sınır tutanakları eksiksiz biçimde arşivlenmeli ve denetlenebilir olmalıdır. Ayrıca yol kenarlarında, şantiyelerde ve yüksek noktalarda çalışırken trafik güvenliği, reflektif yelek ve KKD kullanımı sahada taviz verilemez iş güvenliği standardıdır.

<!-- uaos:gorsel -->
![Teodolit](../../../assets/lessons/theodolite.webp)

> **🔎 Kavram Odağı · Teodolit** — Teodolit, hassas bir ölçüm aletidir. Mesafe ölçme teodoliteleri; sine-teodolit ve foto teodolit olmak üzere iki tip halinde geliştirilmiştir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Teodolit)
>
> *Görsel: en:User:Rolypolyman - Photo taken and uploaded by contributor. · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SovietTheodolite.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Temel Ödevler ve Koordinat Geometrisi

Düzlem topoğrafyada bir $A(Y_A, X_A)$ noktasından belirli bir semt açısı ($t_{AB}$) ve yatay uzunluk ($S_{AB}$) ile $B$ noktasının koordinatlarını bulma işlemine **1. Temel Ödev** denir (Türkiye jeodezi standardında $Y$ sağa/doğu, $X$ yukarı/kuzey eksenidir):

$$Y_B = Y_A + S_{AB} \sin(t_{AB}), \qquad X_B = X_A + S_{AB} \cos(t_{AB})$$

Tersine, koordinatları bilinen iki nokta arasındaki yatay mesafe ve semt açısını bulma işlemine **2. Temel Ödev** adı verilir:

$$S_{AB} = \sqrt{(Y_B - Y_A)^2 + (X_B - X_A)^2}, \qquad \tan(t_{AB}) = \frac{Y_B - Y_A}{X_B - X_A}$$

Dört kadranın işaret kontrolü yapılmadan yalnızca $\arctan$ çıktısını almak en sık yapılan işaret hatasıdır; $\Delta Y$ ve $\Delta X$'in işaretleri açının hangi bölgede bulunduğunu kesinleştirir. Ayrıca Türkiye haritacılık pratiğinde açıların çoğunlukla **grad** ($400^g = 360^\circ$, $100^g = 90^\circ$) biriminde ifade edildiği unutulmamalıdır.

### Ölçü Hataları ve Ortalama Hata (Standart Sapma)

Aynı büyüklüğün $n$ kez bağımsız ölçülmesiyle elde edilen değerlerin ($l_i$) aritmetik ortalaması ($\bar{l}$) en olası değerdir. Rastgele hataların büyüklüğü ise tekil ölçünün karesel ortalama hatası ($m_0$) ile nicelenir:

$$m_0 = \pm \sqrt{\frac{\sum_{i=1}^{n} v_i^2}{n - 1}}, \qquad v_i = \bar{l} - l_i$$

Kaba hatalar (*blunders*, örneğin yanlış rakam okuma) dengelemeyle giderilemez; ölçümden ayıklanmalıdır. Sistematik hatalar (örneğin şerit metrenin sıcaklık genleşmesi veya prizma sabiti hatası) ise matematiksel düzeltme uygulanarak ortadan kaldırılır.

### Harita Ölçeği ve Alan İlişkisi

Bir haritada uzunluk ölçeği $1/M$ ise ($M$ ölçek paydası), haritadaki alan ($A_h$) ile arazideki gerçek alan ($A_g$) arasındaki ilişki ölçek paydasının karesiyle kurulur:

$$A_g = A_h \cdot M^2$$

### Başlıca Yükseklik ve Ölçüm Sistemleri

| Sistem / Yöntem | Temel Büyüklük | Tipik Doğruluk | Başlıca Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Geometrik Nivelman** | Yükseklik farkı ($\Delta H$) | $\text{mm}$ / alt-$\text{mm}$ | İnşaat kot aktarımı, çökme izleme |
| **Total Station (Takeometri)** | Yatay/düşey açı + eğik mesafe | $\text{mm} - \text{cm}$ | Detay alımı, aplikasyon, poligon |
| **GNSS (RTK / Statik)** | Uydu bazlı küresel koordinat | $\text{cm}$ (RTK) / $\text{mm}$ (Statik) | Jeodezik ağ, kadastro güncelleme |
| **İHA Fotogrametrisi / LiDAR** | Yoğun nokta bulutu / ortofoto | $\text{cm} - \text{dm}$ | Geniş alan haritalama, hacim hesabı |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Bir arazi ölçüm projesi; ön inceleme ve kontrol noktası araştırmasından başlayıp, kalibre edilmiş aletle veri toplama, ofis kontrolü/dengeleme ve yasal/teknik pafta üretimine uzanan kapalı bir kalite zinciridir.

```mermaid
flowchart LR
    A["Ön Araştırma, İSG ve Mevcut Ağ Kontrolü"] --> B["Alet Kalibrasyonu, Düzeç ve Prizma Sabiti"]
    B --> C["Poligon / GNSS Ölçümü ve Kaba Hata Kontrolü"]
    C --> D["Detay Alımı veya Saha Aplikasyonu"]
    D --> E["Dengeleme, CAD/CBS Aktarımı ve Pafta Kontrolü"]
    E -->|"Tolerans Dışı Kapanma"| C
```

Saha ile ofis arasındaki en önemli bağ **ölçü krokisi** ve doğru nokta kodlamasıdır. Kodsuz veya krokisiz toplanan binlerce nokta ofis ortamında bağlamını yitirir ve yeniden araziye çıkılmasına yol açar.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: 2. Temel Ödev, Yatay Mesafe İndirgemesi ve Ölçekli Alan Hesabı

Bir imar parselinin iki köşe noktasının ITRF96 / TM koordinatları $A(Y_A = 412.150.00\text{ m},\ X_A = 4.420.300.00\text{ m})$ ve $B(Y_B = 412.230.00\text{ m},\ X_B = 4.420.360.00\text{ m})$ olarak verilmiştir. Ayrıca sahada eğik mesafe $S_e = 100.50\text{ m}$ ve düşey açı (zenit açısı) $z = 93.64^g$ okunmuştur. Aynı bölgede $1/1000$ ölçekli bir paftada $4.5\text{ cm}^2$ yer kaplayan bir komşu parselin gerçek alanı da merak edilmektedir.

**Adım 1 — Koordinat Farkları ve Yatay Mesafe ($S_{AB}$):**
$$\Delta Y = 412.230.00 - 412.150.00 = +80.00\text{ m}$$
$$\Delta X = 4.420.360.00 - 4.420.300.00 = +60.00\text{ m}$$
$$S_{AB} = \sqrt{80.00^2 + 60.00^2} = \sqrt{6400 + 3600} = 100.00\text{ m}$$

**Adım 2 — Semt Açısının ($t_{AB}$) Bulunması:**
Her iki fark da pozitif ($\Delta Y > 0$, $\Delta X > 0$) olduğundan açı 1. bölgededir:
$$t_{AB} = \arctan\left(\frac{80.00}{60.00}\right) = \arctan(1.3333) \approx 53.13^\circ \approx 59.03^g$$

**Adım 3 — Eğik Mesafenin Yataya İndirgenmesi (Saha Doğrulaması):**
$z = 93.64^g$ açısını dereceye çevirirsek $z \approx 93.64 \times 0.9 = 84.276^\circ$.
$$S_{\text{yatay}} = S_e \cdot \sin(z) = 100.50 \times \sin(84.276^\circ) \approx 100.50 \times 0.9950 \approx 100.00\text{ m}$$
Koordinatlardan hesaplanan $100.00\text{ m}$ ile sahadan indirgenen değer bire bir tutarlıdır.

**Adım 4 — Harita Ölçeğinden Gerçek Alan Hesabı:**
$1/1000$ ölçekte $M = 1000$ ve $1\text{ cm}^2 = 10^{-4}\text{ m}^2$'dir:
$$A_g = (4.5 \times 10^{-4}\text{ m}^2) \times (1000)^2 = 4.5 \times 10^{-4} \times 10^6 = 450\text{ m}^2$$

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Jeodezik ve Teknik Gerçek | Saha Sonucu |
| :--- | :--- | :--- |
| *“GNSS cihazı ekranda $1\text{ cm}$ hassasiyet gösteriyorsa gerçek doğruluk kesinlikle $1\text{ cm}$'dir.”* | Ekranda görünen değer genellikle içsel uydu geometrisi tahminidir; ağaç örtüsü, çok yollu yansıma (*multipath*) ve datum dönüşüm hataları gerçek hatayı büyütür. | Bina köşesinin komşu parsele taşması. |
| *“Eğik mesafeyi doğrudan çizime aktarmak küçük eğimlerde fark yaratmaz.”* | $\%10$ eğimde bile $100\text{ m}$'de yaklaşık $0.5\text{ m}$ hata oluşur; kadastroda kabul edilemez. | Yanlış parsel alanı ve aplikasyon uyuşmazlığı. |
| *“Derece ve grad aynı şeydir, hesap makinesinde fark etmez.”* | $90^\circ = 100^g$ olduğundan yanlış birim ayarı büyük yön ve trigonometrik hata üretir. | Tamamen ters yönde aplikasyon ve poligon kapanmaması. |
| *“Ölçülen yükseklikle elipsoidal yükseklik aynı referanstadır.”* | GNSS elipsoidal yükseklik ($h$) verir; suyun akış yönünü belirleyen ortometrik yükseklik ($H$) jeoit ondülasyonu ($N$) düzeltmesi gerektirir ($H = h - N$). | Kanalizasyon veya drenaj hattında ters eğim. |

Eleştirel bir değerlendirmeyle, modern teknolojinin getirdiği tek tuşla ölçüm kolaylığı kontrol alışkanlığını köreltmemelidir. Her RTK ölçümü bilinen bir kontrol noktasında (*check point*) sınanmalı, her aplikasyon sonrasında kritik cephe uzunlukları bağımsız olarak ölçülmelidir.

---

## 6. Öz Değerlendirme Soruları

1. Harita ve kadastroda neden “detaydan ağa” değil “bütünden özele (ağdan detaya)” çalışma ilkesi zorunludur?  
   *İpucu:* Hataların kümülatif birikimini ve üst derece ağların dengeleyici rolünü tartışın.
2. $\Delta Y = -40\text{ m}$ ve $\Delta X = -40\text{ m}$ olan iki nokta arasındaki semt açısı kaç derece ve kaç graddır?  
   *İpucu:* Her iki bileşenin negatif olması 3. bölgeye karşılık gelir ($200^g$ veya $180^\circ$ ekleyerek hesaplayın).
3. Sistematik hata ile rastgele hata ve kaba hata arasındaki temel fark nedir? Her birine birer saha örneği verin.  
   *İpucu:* Prizma sabiti hatası, atmosferik titreşim ve yanlış hedefe ölçüm örneklerini sınıflandırın.
4. $1/5000$ ölçekli bir haritada $2\text{ cm}^2$ alan kaplayan bir parselin gerçek alanı kaç $\text{m}^2$ ve kaç dönümdür ($1\text{ dönüm} = 1000\text{ m}^2$)?  
   *İpucu:* $A_g = A_h \cdot M^2$ formülünü uygulayın ve birim dönüşümünü kontrol edin.
5. GNSS ile ölçülen elipsoidal yükseklik ($h$) doğrudan su/kanalizasyon projesinde kullanılırsa hangi fiziksel sorun ortaya çıkabilir?  
   *İpucu:* Jeoit yüzeyinin çekül doğrultusu ve yerçekimiyle ilişkisini hatırlayın.

---

## Kaynakça

- **Ghilani, C. D. & Wolf, P. R.** — *Elementary Surveying: An Introduction to Geomatics*: Temel ödevler, nivelman, poligon ve hata kuramı.
- **Erdoğan, Ş. & Yanalak, M.** — *Ölçme Bilgisi*: Türkiye jeodezik koordinat sistemi, grad birimi ve saha uygulamaları.
- **Tapu ve Kadastro Genel Müdürlüğü (TKGM)** — *Büyük Ölçekli Harita ve Harita Bilgileri Üretim Yönetmeliği (BÖHHBÜY)*: Resmi doğruluk ve kapanma limitleri.
- **Hofmann-Wellenhof, B., Lichtenegger, H. & Wasle, E.** — *GNSS — Global Navigation Satellite Systems*: Uydu konumlama ve hata kaynakları.
- **Mikhail, E. M. & Gracie, G.** — *Analysis and Adjustment of Survey Measurements*: En küçük kareler dengelemesi ve varyans analizi.