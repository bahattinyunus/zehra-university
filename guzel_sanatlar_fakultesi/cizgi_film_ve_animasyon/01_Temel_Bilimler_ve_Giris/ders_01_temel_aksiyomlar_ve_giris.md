[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Çizgi Film ve Animasyon: Temel Aksiyomlar ve Kuramsal Giriş
### *Çizgi Film ve Animasyon · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Çizgi Film ve Animasyon** disiplinini ayakta tutan görsel algı, zamanlama-aralık (*timing & spacing*), kompozisyon, hikâye çizimi (*storyboard*) ve hareket fiziği aksiyomlarını tanıtır. Kademe 02–04 arasındaki 2B geleneksel/dijital animasyon, 3B karakter animasyonu, *rigging*, sanat yönetimi ve kısa film üretim stüdyoları bu kavramsal zemin üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

- **İşlev, Estetik ve Tektonik Bütünlük:** Animasyonda bir karakterin çizgisi veya mekânın rengi yalnızca “güzel görünmek” için tasarlanmaz; **siluet okunabilirliği**, **eklem/hareket ergonomisi** (*rig* yapılabilirliği), duygusal ton ve anlatı işleviyle bütünleşir.
- **İteratif Eskiz ve Eleştiri Döngüsü:** Hareket ve hikâye pahalı nihai *render* aşamasında düzeltilmez; küçük eskiz (*thumbnail*), **hikâye çizimi (*storyboard*)**, zamanlanmış **animatik** ve kaba hareket testi (*blocking/pencil test*) üzerinden stüdyo jürilerinde olgunlaştırılır.
- **Sürdürülebilirlik ve İnsan Ölçeği:** Göz yorgunluğu, okunabilir kontrast, ışığa duyarlı epilepsi güvenliği (ani yüksek frekanslı flaşlardan kaçınma) ve karakter çeşitliliği/erişilebilirlik üretim hattının ilk adımına yerleştirilir.
- **Canlandırma Yanılsaması:** Animasyon durağan karelerin hareketliymiş gibi algılanmasıdır (*phi* olgusu / algısal süreklilik). Geleneksel sinema **24 kare/saniye (fps)** standardını kullanır; *ones* (24 çizim/sn) hızlı aksiyon için, *twos* (12 çizim/sn) standart diyalog ve vücut hareketi için tercih edilir.

<!-- uaos:gorsel -->
![Hikâye çizimi](../../../assets/lessons/storyboard.webp)

> **🔎 Kavram Odağı · Hikâye çizimi** — Hikâye çizimi, bir grafik çizim türüdür. Bir illüstrasyon, animasyon, hareketli grafik, resimlerden veya görüntülerden oluşur. Karikatür öykü, film, sinema, roman, tiyatro, etkileşimli medyada uygulanır. Bugün bilinen şekliyle hikâye oluşturma süreci, 1930'ların başlarında Walt Disney Animation Studios'ta geliştirildi. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hik%C3%A2ye_%C3%A7izimi)
>
> *Görsel: https://www.flickr.com/photos/tmray02/ · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Storyboard_for_The_Radio_Adventures_of_Dr._Floyd.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Altın Oran, Üçler Kuralı ve Modüler Ölçek
Kadraj kompozisyonu, karakter kafa–vücut oranları ve kullanıcı arayüzü hiyerarşisi uyumlu geometrik bölünmelere yaslanır:

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

*16:9* veya *2.39:1* çerçevelerde odak noktasını tam ortaya değil altın kesit ya da **üçler kuralı** düğüm noktalarına yerleştirmek görsel gerilimi ve bakış akışını (*staging*) güçlendirir.

### Vitruvius Üçlüsünün Animasyon Uyarlaması
Antik tasarımın üç ölçütü hareketli görüntüde birebir karşılık bulur:
- **Sağlamlık (*Firmitas*):** Perspektif doğruluğu, hacim korunumu, anatomik yapı ve sağlam 3B *rig* topolojisi.
- **İşlevsellik (*Utilitas*):** Tek bakışta anlaşılır sahneleme (*staging*), net eylem çizgisi (*line of action*) ve bakış yönlendirmesi.
- **Estetik (*Venustas*):** Renk sıcaklığı/kontrastı (Josef Albers), stilize ritim ve duygusal çekicilik (*appeal*).

### WCAG Kontrast İlkesi ve Siluet Testi
Etkili animasyon kadrajlarında ön plandaki karakter arka plandan hem değer (**value/ton**) hem renk sıcaklığıyla ayrışmalıdır. Arayüz, başlık ve altyazılarda minimum **4.5:1** parlaklık kontrast oranı (büyük metinlerde 3:1) okunabilirliği güvenceye alır. Karakter tasarımının altın sınavı, karakteri bütünüyle siyaha doldurduğunuzda duruşunun ve duygusunun hâlâ okunabilmesidir (**siluet testi**).

### Seçilmiş Disney 12 İlkesi ve Fiziksel/Anlatısal Karşılıkları

| İlke | Özü | İhlal Edildiğinde Görülen Kusur |
| :--- | :--- | :--- |
| **Ezilme ve Uzama (*Squash & Stretch*)** | Esnek hareket sırasında **hacmî sabit tutarak** ağırlık ve enerjiyi göstermek. | Nesnenin sert/taş gibi veya lastik gibi kontrolsüz şişip küçülmesi. |
| **Hazırlık (*Anticipation*)** | Ana hareketten önce ters yönde kısa ipucu hareketi (sıçramadan önce çömelme). | Ani, mekanik ve izleyicinin gözünün kaçırdığı eylem. |
| **Yavaş Gir – Yavaş Çık (*Slow In / Out*)** | Hareket başı ve sonunda kareleri sıklaştırıp ortada seyrekleştirmek (*easing*). | Sabit hızlı, robotik ve ruhsuz doğrusal kayma. |
| **Zamanlama & Aralık (*Timing & Spacing*)** | Eylemin kaç kare sürdüğü (*timing*) ve ara çizimlerin dağılımı (*spacing*). | Ağır kayanın tüy gibi hızlı düşmesi, fiziksel inandırıcılık kaybı. |
| **Yaylar (*Arcs*)** | Doğal eklem ve fırlatılan cisimlerin doğrusal değil eğrisel yörünge izlemesi. | Katı çizgili, kukla benzeri yapay uzuv hareketi. |
| **Takip ve Örtüşen Hareket** | Pelerin, saç veya kuyruğun ana gövdeden sonra durması ve faz farkıyla sallanması. | Karakterle birlikte bütün blok hâlinde donan “heykel” etkisi. |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Araştırma, Bağlam & İlham\n(Senaryo & Referans Çekim)"] --> B["Eskiz & Kavram Geliştirme\n(Karakter & Renk Senaryosu)"]
    B --> C["Storyboard & Animatik\n(Kadraj, Zamanlama, Ses)"]
    C --> D["Stüdyo Kritiği (Jüri)\n(Siluet, Okunabilirlik, Tempo)"]
    D --> E["Kaba Animasyon & Temizleme\n(Blocking → Breakdown → Render)"]
    E -->|"Kurgu, Ses & Portfolyo"| A
```

---

## 4. Çözümlü Uygulama Atölyesi: 24 fps Zıplayan Top Zamanlaması ve Hacim Koruma

**Senaryo:** Klasik bir lastik topun 1 saniye (24 kare) içinde yukarıdan serbest düşüp yere çarpması ve tekrar yükselmesi **24 fps** (`ones`) üzerinde planlanacaktır.

**Adım 1 — Yer Çekimi İvmesi ve Kare Aralıkları (*Spacing*):**
Düşüş süresi `0.5 s = 12 kare` olarak alınır. Serbest düşüşte ($y \propto t^2$) kareler tepede **sık**, yere yaklaştıkça **seyrek** yerleştirilir:
- **Kare 1–3 (Tepe / *Slow-out*):** Toplam düşüşün yalnızca ilk `~%6`'sı (havada asılı kalma hissi).
- **Kare 4–8 (Orta Hızlanma):** Konum aralığı karesel olarak büyür.
- **Kare 9–11 (Yüksek Hız / *Stretch*):** Top hız yönünde uzar; en geniş boşluk zeminden hemen öncedir.
- **Kare 12 (Temas / *Squash*):** Zeminle çarpışma karesi; maksimum yatay genişleme.

**Adım 2 — Hacim Koruma Hesabı (*Squash & Stretch*):**
Topun durağan hâli $100\ \text{px} \times 100\ \text{px}$ boyutunda kabul edilirse (alan/oran koruma sabiti $\approx 10\,000$):
- **Uzatma (Kare 11):** Dikey boyut **%125** ($h = 125\ \text{px}$) yapılırsa yatay genişlik:
  $$w = \frac{10\,000}{125} = 80\ \text{px} \quad (\text{oran: } 0.80 \times 1.25 = 1.00)$$
- **Ezilme (Kare 12):** Yükseklik **%75** ($h = 75\ \text{px}$) ise yatay genişlik:
  $$w = \frac{10\,000}{75} \approx 133\ \text{px}$$
*(İki eksende eşit ölçek büyütmeden kaçınmak, nesneye inandırıcı esneklik ve kütle kazandırır.)*

**Adım 3 — `Ones` vs. `Twos` Kararı:** Düşüşün en hızlı çarpışma anında (Kare 10–13) **ones** (her kare yeni çizim) kullanılarak akıcılık korunur; ikinci daha sakin sıçramada veya tepedeki beklemede **twos** (12 çizim/sn) tercih edilerek üretim maliyeti yarıya düşürülebilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Daha yüksek kare hızı (60 fps) her zaman daha iyi ve sinematik animasyon üretir.”** — *Eleştiri:* Çizgi film ve stilize animasyonda `24 fps` (hatta aksiyon vurgularında `twos`/`threes` karma kullanımı) izleyicinin gözüne karakteristik ritim ve çarpma hissi (*snappiness*) verir; yapay kare ara doldurma (*AI frame interpolation*) çoğu zaman sanatçının bilinçli *timing* kararlarını bozar.
2. **“İyi bir animatör fizik kurallarını ve referans videoları kullanmaz; her şeyi tamamen hayalden çizer.”** — *Eleştiri:* Abartı (*exaggeration*) ancak gerçek ağırlık merkezinin, dengenin ve momentumun **önce bilinmesiyle** ikna edici olur. En iyi stüdyolar her çekim öncesi canlı referans kaydı alır.
3. **“Her nesneye güçlü *squash & stretch* eklemek hareketi otomatik olarak iyileştirir.”** — *Eleştiri:* Bowling topu veya metal bir zırha lastik top gibi ezilme uygulamak malzeme dürüstlüğünü ve ağırlık hissini yok eder.
4. **“Storyboard yalnızca metni süsleyen güzel illüstrasyonlardır.”** — *Eleştiri:* Hikâye çizimi bir **yönetmenlik ve montaj aracıdır**; hızlı kaba çubuk adamlarla bile aks, bakış çizgisi (*180° kuralı*), kamera hareketi ve duygu geçişi eksiksiz çözülmelidir.

---

## 6. Öz Değerlendirme Soruları ve Kademe 01 Görevleri

1. **Soru:** **Timing** (zamanlama) ile **Spacing** (aralık) kavramları arasındaki farkı aynı 12 karelik bir el sallama veya zıplama hareketi üzerinden açıklayın.
   *İpucu:* Toplam kare sayısı (süre) ile ara çizimlerin tepe/dip noktalarındaki sıklık dağılımını ayırt edin.
2. **Soru:** Bir karakterin durağan hâlini $100 \times 100$ kabul ederek `1.40` oranında dikey uzama (*stretch*) uyguladığınızda, hacim korumak için yatay genişlik kaç olmalıdır?
   *İpucu:* $100^2 / 140 \approx 71.4$ (2B alan/3B hacim farkını kısaca tartışın: 3B'de $w = d = 1/\sqrt{1.40} \approx 0.845$).
3. **Soru:** *Storyboard* hazırlarken **180 derece kuralının** ihlal edilmesi izleyicinin mekân algısında hangi sorunu yaratır?
   *İpucu:* Konuşan iki karakterin bakış ve yönelimlerinin aniden yer değiştirmesi (*jump/flip*) riskini açıklayın.
4. **Soru:** Bir animasyon sahnesinde arka planla karakterin renkleri birbirine çok yakınsa **değer (value)** ve **WCAG kontrast** mantığıyla hangi düzeltmeyi yaparsınız?
   *İpucu:* Sahneyi siyah-beyaza çevirip kontrol etmeyi (*grayscale check*) ve ton/ışık ayrımı oluşturmayı anlatın.
5. **Soru:** Altın oran ($\varphi \approx 1.618$) veya üçler kuralını kullanmanın tam merkezli (simetrik) kadraja göre anlatısal avantajı ve istisnası nedir?
   *İpucu:* Dinamik bakış akışı ile bilinçli güç/düzen/yalnızlık anlatan simetri istisnalarını karşılaştırın.

**Kademe 01 Uygulama Görevi:** *Çizgi Film ve Animasyon* için en az 12 kavramlık (storyboard, animatik, fps, timing, spacing, squash & stretch, siluet, arc, WCAG, altın oran, staging, anticipation vb.) kavram haritası hazırlayın ve aşağıdaki kaynaklardan birinin ilk bölümünü 300 kelimeyle özetleyin.

---

## Kaynakça

- **Norman, D.** *The Design of Everyday Things.* Basic Books.
- **Albers, J.** *Interaction of Color.* Yale University Press.
- **Gombrich, E. H.** *The Story of Art.* Phaidon.
- **Ching, F. D. K.** *Architecture: Form, Space, and Order.* Wiley.
- **Williams, R.** *The Animator's Survival Kit.* Faber & Faber.
- **Thomas, F. & Johnston, O.** *The Illusion of Life: Disney Animation.* Hyperion.
