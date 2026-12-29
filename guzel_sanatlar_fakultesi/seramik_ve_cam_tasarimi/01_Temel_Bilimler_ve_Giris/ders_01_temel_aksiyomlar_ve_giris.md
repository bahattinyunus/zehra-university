[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Seramik ve Cam Tasarımı: Temel Aksiyomlar ve Kuramsal Giriş
### *Seramik ve Cam Tasarımı · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Seramik ve Cam Tasarımı** disiplinini ayakta tutan temel aksiyomları, silikat kimyası ve termal fizik yasalarını, biçimsel ilkeleri ve üretim etiklerini tanıtır. Seramik ve cam; yeryüzünün en yaygın mineralleri olan killer, kuvars ($SiO_2$) ve ergiticileri yüksek sıcaklıkta dönüştürerek hem gündelik kullanım nesneleri hem de özgün heykelsi yapıtlar üreten bir malzeme ve form sanatıdır. Kademe 02–04 arasındaki torna, alçı kalıp, sır kimyası, sıcak cam şekillendirme ve fırın tasarımı dersleri bu kuramsal temel üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Bu disiplinin merkezinde **ateşle dönüşüm ve geri döndürülemezlik** bilinci yer alır. Kâğıt üzerindeki bir çizgi silinebilir, ıslak kil yeniden yoğurulabilir; ancak bir kez yüksek sıcaklıkta pişirilen seramik bünye (*bisküvi / vitrifikasyon*) veya tavlama aralığından çıkarılan cam formu kimyasal bir faz dönüşümü geçirmiştir. Bu nedenle tasarımcı, şekillendirme anında henüz gerçekleşmemiş olan kuruma büzülmesini, pişirim çekmesini ve ısıl gerilmeyi önceden hesaplamak zorundadır.

İkinci çekirdek ilke, **işlev, ergonomi ve malzeme dürüstlüğü** bütünüdür. Bir kupa kulbunun parmak açıklığı, bir çaydanlık emziğinin akış kesiti ve sıcak içecek tutacak bir kabın duvar kalınlığı yalnızca görsel keyfiyetle belirlenemez. Gıdayla temas eden sırlarda ağır metal salınımının (kurşun, kadmiyum) önlenmesi, içilebilir ve yıkanabilir yüzey gözeneksizliği (*vitrifikasyon*) estetik kararın etik ön koşuludur.

Üçüncü ilke, **iteratif deneme, test karosu ve fırın enerjisi sorumluluğudur**. Her yeni kil-sır eşleşmesi, küçük test plakalarında denenmeden büyük bir esere veya seri üretime uygulanmaz. Ayrıca yüksek sıcaklık gerektiren fırınların enerji tüketimi, atık cam/seramik kırıklarının (*chamotte / cullet*) geri kazanımı ve silika tozuna karşı atölye solunum güvenliği çağdaş tasarımın başlangıç ölçütleridir.

<!-- uaos:gorsel -->
![Cam üfleme](../../../assets/lessons/glassblowing.webp)

> **🔎 Kavram Odağı · Cam üfleme** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Glassblowing)
>
> *Görsel: KamauxKamau · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Glass_bubble.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Kuruma ve Pişirim Toplam Büzülme Yasası
Su içeren plastik kil şekillendirildikten sonra iki ayrı aşamada küçülür: suyun buharlaşmasıyla gerçekleşen **kuruma büzülmesi** ve taneciklerin yüksek sıcaklıkta kaynaşmasıyla (*sinterleme*) oluşan **pişirim büzülmesi**. Bitmiş ürünün hedeflenen boyutuna ($L_{\text{son}}$) ulaşması için, yaş şekillendirme veya kalıp boyutunun ($L_{\text{yaş}}$) toplam doğrusal büzülme yüzdesi ($s$) üzerinden ölçeklenmesi gerekir:

$$L_{\text{yaş}} = \frac{L_{\text{son}}}{1 - s}$$

Bu ilişkide sık yapılan hata, $L_{\text{son}} \cdot (1 + s)$ çarpanını kullanmaktır; oysa büzülme oranı başlangıçtaki yaş boyuta göre tanımlandığından doğru ters dönüşüm bölme işlemidir.

### 2.2. Termal Şok ve Gerilim Uyumu (Sır-Bünye İlişkisi)
Hem camda hem de sırlı seramikte en kritik yapısal risk, soğuma sırasındaki farklı genleşme hızlarıdır. Cam ve sırlar doğrusal ısıl genleşme katsayısıyla ($\alpha$) karakterize edilir. Bir sırın genleşme katsayısı bünyeden belirgin biçimde büyükse soğurken sır gerilime düşer ve ince ağ çatlakları (**kılcal çatlama / *crazing***) oluşur. Tersi durumda, sır bünyeden çok küçük genleşmeye sahipse sıkışma gerilimi aşırıya kaçtığında kenarlardan pul pul dökülme (**atlama / *shivering***) görülür. Sıcaklık farkı $\Delta T$ altında yüzeydeki ısıl gerilim yaklaşık olarak:

$$\sigma \approx \frac{E \cdot \alpha \cdot \Delta T}{1 - \nu}$$

ile ifade edilir ($E$: elastisite modülü, $\nu$: Poisson oranı). Camda bu gerilimleri gidermek için şekillendirilen ürün, camsı geçiş sıcaklığı civarında kontrollü hızla soğutulan **tavlama (*annealing*)** fırınına alınır.

### 2.3. Altın Oran, Vitruvius Dengesi ve Yüzey Kontrastı
Kap formlarında ağız çapı, gövde genişliği ve taban daralması arasındaki gerilimli denge genellikle altın oran ve modüler oranlama sistemlerinden beslenir:

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

**Vitruvius üçlüsü** bu alanda doğrudan uygulama bulur: sağlamlık (*firmitas* — duvar kalınlığı homojenliği, iyi tavlama, doğru pişirim derecesi), işlevsellik (*utilitas* — ergonomi, denge, akış kontrolü ve gıda güvenliği) ve estetik (*venustas* — ışık geçirgenliği, sır dokusu ve form akışı). Ürün katalogları ve teknik etiketlerde okunabilirlik için minimum 4.5:1 kontrast oranı (**WCAG ilkesi**) gözetilir.

| Malzeme Sınıfı | Tipik Pişirim / Çalışma Sıcaklığı | Gözeneklilik (Su Emme) | Temel Kimyasal / Yapısal Özellik | Tipik Uygulama |
| :--- | :--- | :--- | :--- | :--- |
| **Kızıl / Toprak Çamur (*Earthenware*)** | 950 – 1150 °C | Yüksek (%5 – %15) | Gözenekli bünye; sızdırmazlık için tam sır gerekir | Geleneksel çömlek, dekoratif fayans |
| **Taş Çamur (*Stoneware*)** | 1200 – 1300 °C | Çok düşük (< %2) | Yüksek mekanik dayanım ve yoğun sinterleşme | Günlük mutfak takımları, mimari kaplama |
| **Porselen** | 1250 – 1400 °C | Sıfıra yakın (< %0.5) | Kaolin ağırlıklı, beyaz ve ince cidarda yarı saydam | İnce sofra takımı, laboratuvar ve izolatör |
| **Soda-Kireç Camı** | 700 – 1150 °C (şekillendirme) | 0 (amorf yapı) | Ekonomik, yüksek işlenebilirlik; orta termal şok direnci | Üfleme cam, şişe, mimari düz cam |
| **Borosilikat Cam** | 800 – 1250 °C (şekillendirme) | 0 (amorf yapı) | Düşük $\alpha$ sayesinde yüksek termal şok direnci | Laboratuvar camı, ateşe dayanıklı kap |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İşlev, Malzeme & Referans Araştırması"] --> B["Form Eskizi & Büzülme Hesabı"]
    B --> C["Torna / Alçı Kalıp / Sıcak Cam Prototipi"]
    C --> D["Stüdyo Kritiği & Ergonomi Kontrolü"]
    D --> E["Bisküvi, Sır Testi & Ana Pişirim / Tavlama"]
    E -->|"Kalite Kontrol & Sergi"| A
```

Bu akışta her aşama bir sonraki için geri dönüşsüz eşikler taşır. Bu nedenle gövde kalınlığı dengesizliklerinin ve hava kabarcıklarının kuruma öncesinde giderilmesi, fırında patlama veya eğilme kayıplarını önleyen en ekonomik müdahaledir.

---

## 4. Adım Adım Çözümlü Örnek ve Vaka Analizi

**Problem:** Bir seramik tasarımcısı, pişmiş hâli tam $D_{\text{son}} = 24.0\text{ cm}$ çapında ve $H_{\text{son}} = 10.0\text{ cm}$ yüksekliğinde olacak bir *stoneware* salata kâsesi için alçı kalıp üretecektir. Kullanılan kilin teknik föyünde kuruma büzülmesi %6.0 ve 1240 °C pişirim büzülmesi %7.5 olarak bildirilmiş; toplam doğrusal büzülme laboratuvar testinde $s = 0.13$ (%13) ölçülmüştür. Aynı atölyede ikinci bir görev olarak, soda-kireç camdan ($\alpha = 9.0 \times 10^{-6}\text{ K}^{-1}$) ve borosilikat camdan ($\alpha = 3.3 \times 10^{-6}\text{ K}^{-1}$) üretilmiş iki aynı kalınlıktaki kabın $\Delta T = 80\text{ K}$ ani soğumada karşılaşacağı göreli termal gerilim oranı karşılaştırılacaktır ($E$ ve $\nu$ aynı mertebede varsayılarak).

**Çözüm:**

1. **Yaş model / kalıp boyutlarının hesaplanması:** Doğru ters büzülme formülü $L_{\text{yaş}} = L_{\text{son}} / (1 - s)$ uygulanır:
   - Kalıp çapı: $D_{\text{yaş}} = \frac{24.0}{1 - 0.13} = \frac{24.0}{0.87} \approx 27.59\text{ cm}$.
   - Kalıp yüksekliği: $H_{\text{yaş}} = \frac{10.0}{1 - 0.13} = \frac{10.0}{0.87} \approx 11.49\text{ cm}$.

2. **Yaklaşık yöntemle farkın gösterilmesi:** Eğer öğrenci yanlışlıkla $24.0 \times 1.13 = 27.12\text{ cm}$ alsaydı, %13 çektiğinde son çap $27.12 \times 0.87 = 23.59\text{ cm}$ çıkacak ve yaklaşık 4 mm'lik sistematik bir eksik boyut hatası (özellikle kapaklı formlarda uyumsuzluk!) oluşacaktı.

3. **Camların termal şok karşılaştırması:** Aynı $E$, $\nu$ ve $\Delta T = 80\text{ K}$ altında gerilim doğrudan $\alpha$ ile orantılıdır:
   $$\frac{\sigma_{\text{soda-kireç}}}{\sigma_{\text{borosilikat}}} = \frac{9.0 \times 10^{-6}}{3.3 \times 10^{-6}} \approx 2.73$$
   Bu sonuç, soda-kireç camın aynı ani sıcaklık değişiminde yaklaşık 2.7 kat daha yüksek iç çekme gerilimine maruz kaldığını ve kaynar su döküldüğünde çatlama riskinin borosilikat cama göre çok daha yüksek olduğunu nicel olarak açıklar.

4. **Birim doğrulaması:** Büzülme oranı $s$ boyutsuz olduğu için $L_{\text{yaş}}$ doğrudan cm olarak elde edilmiş; termal genleşme oranında ise $\text{K}^{-1}$ birimleri sadeleşerek boyutsuz gerilim katsayısı vermiştir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Seramik eğitiminde en sık karşılaşılan yanılgı, **fırın patlamalarının yalnızca hava kabarcığından kaynaklandığına inanmaktır**. Gerçekte en büyük patlama nedeni, çamurun içinde kalan **bağlı ve serbest nemin** 100 °C üzerinde hızla buharlaşarak hacim genişlemesi yaratmasıdır. Kalın duvarlı parçalar yeterince kurutulup düşük sıcaklıkta (*ön ısıtma / candling*) beklenmezse, kabarcık içermese dahi buhar basıncıyla parçalanır.

İkinci yanılgı, **camın oda sıcaklığında "çok yavaş akan bir sıvı" olduğu efsanesidir**. Orta Çağ katedral pencerelerinin alt kısımlarının kalın olması, yerçekimiyle akmadan değil, o dönemin elle üfleme ve döndürme (*crown glass*) yöntemlerinin kalın tarafı aşağı yerleştirme pratiğinden kaynaklanır. Cam, yapısal olarak kristal düzeni olmayan katı bir **amorf** malzemedir.

Üçüncü eleştirel nokta, **pişmiş sıcaklık derecesinin tek başına yeterli ölçüt sayılmasıdır**. Oysa seramik ve camda belirleyici olan yalnızca tepe sıcaklık değil, **ısı işi (*heat work*)** yani sıcaklık ile zamanın birleşik etkisidir. Hızlı çıkılan 1220 °C ile yavaş çıkılıp tepe noktada bekletilen 1220 °C farklı vitrifikasyon ve sır akışkanlığı üretir; bu yüzden atölyelerde pirometrelerin yanında **Seger / Orton konileri** de kullanılır.

---

## 6. Öz Değerlendirme Soruları

1. **Doğrusal büzülme %15 olan bir kil ile 20 cm çapında kapak ve oturduğu gövde tasarlarken neden $L_{\text{son}} \cdot (1+s)$ yerine $L_{\text{son}} / (1-s)$ formülü kullanılmalıdır?** *(İpucu: Küçülmenin yaş boy üzerinden yüzde olarak gerçekleştiğini sayısal kontrolle gösterin.)*
2. **Sır yüzeyinde oluşan kılcal çatlama (*crazing*) ile atlama (*shivering*) kusurlarını ısıl genleşme katsayıları ($\alpha_{\text{sır}}$ ve $\alpha_{\text{bünye}}$) açısından karşılaştırın.** *(İpucu: Soğuma sırasında sırın çekme mi yoksa basma gerilimine mi girdiğini açıklayın.)*
3. **Sıcak cam üfleme sonrası tavlama (*annealing*) fırını aşaması atlansaydı parçada ne tür bir kusur oluşurdu?** *(İpucu: İç ve dış yüzeylerin farklı soğuma hızlarının yarattığı kalıcı iç gerilimi irdeleyin.)*
4. **Isı işi (*heat work*) kavramı neden yalnızca maksimum termokupl okumasından daha güvenilirdir?** *(İpucu: Zaman-sıcaklık eğrisinin altındaki toplam etkiyi ve pirometrik konilerin rolünü açıklayın.)*
5. **Gıdayla temas eden bir seramik kâsede kullanılan sırın gıda güvenliği ve sürdürülebilirlik açısından hangi iki temel testi geçmesi beklenir?** *(İpucu: Ağır metal sızıntı direnci ve su emme/vitrifikasyon bütünlüğünü tartışın.)*

---

## Kaynakça

- **D. Rhodes** — *Clay and Glazes for the Potter*: Kil ve sır kimyasının kanonik ders kitabı.
- **W. D. Kingery, H. K. Bowen & D. R. Uhlmann** — *Introduction to Ceramics*: Seramik malzeme bilimi ve mikro-yapı klasiği.
- **S. Peterson & J. Peterson** — *The Craft and Art of Clay*: Atölye teknikleri, biçim ve fırın yönetimi.
- **H. Newman** — *An Illustrated Dictionary of Glass*: Cam teknikleri, tarihçe ve terminoloji rehberi.
- **D. Norman** — *The Design of Everyday Things*: İnsan merkezli tasarım ve ergonomi.
- **F. D. K. Ching** — *Architecture: Form, Space, and Order*: Biçim, mekân ve düzen ilkeleri.
