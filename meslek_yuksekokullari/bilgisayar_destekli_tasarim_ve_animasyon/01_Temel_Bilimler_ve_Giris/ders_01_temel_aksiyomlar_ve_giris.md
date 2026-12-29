[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Bilgisayar Destekli Tasarım ve Animasyon: Temel Aksiyomlar ve Kuramsal Giriş
### *Bilgisayar Destekli Tasarım ve Animasyon · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Bilgisayar Destekli Tasarım ve Animasyon** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir. Üç boyutlu (3B) modelleme, teknik görselleştirme, rigleme ve animasyon; yalnızca görsel sezgiye değil, doğrusal cebir, koordinat dönüşümleri, ışık taşınım fiziği, topoloji disiplini ve üretim standartlarına dayanan sistematik bir mühendislik ve sanat kesişimidir. İster bir makine parçasının CAD modeli ister bir oyun veya film sahnesinin karakter animasyonu üretilsin, her proje geometrik doğruluk, dosya hijyeni ve donanım/zaman bütçesi sınırları içinde çözülmelidir.

---

## 1. Epistemik Çekirdek İlkeler

Bilgisayar destekli tasarım ve animasyon stüdyolarında profesyonel kalite üç temel ilkeyle güvence altına alınır:

- **Güvenli Atölye, Ergonomi ve İSG Kültürü:** Uzun süreli iş istasyonu kullanımında ergonomi, ekran kalibrasyonu ve elektrik güvenliğini gözetmek; fiziksel prototipleme (3B yazıcı, CNC veya lazer kesim) adımlarında ise kilitleme-etiketleme (LOTO), havalandırma ve KKD kullanımını eksiksiz uygulamak.
- **Ölçüm, Arıza Teşhisi ve Teknik Doğrulama:** Dijital sahnede bozuk normaller, açık kenarlar (non-manifold geometri), aşırı poligon yoğunluğu veya render çökmelerini tıpkı bir atölye ustasının multimetre ve kumpasla arıza araması gibi sistematik kök neden analiziyle teşhis etmek.
- **Standartlara Uygun Üretim:** TS/EN/ISO teknik resim, ölçek ve tolerans kurallarına; animasyon tarafında ise adlandırma konvansiyonları, birim sistemi (metre/santimetre), kare hızı (fps) ve katman (layer/collection) hiyerarşisine sıkı sıkıya bağlı kalmak.

<!-- uaos:gorsel -->
![Üç boyutlu modelleme](../../../assets/lessons/3d_modeling.webp)

> **🔎 Kavram Odağı · Üç boyutlu modelleme** — Üç boyutlu modelleme, bir nesnenin herhangi bir yüzeyinin özel bir yazılım aracılığıyla üç boyutlu matematiksel temsili oluşturma sürecidir. Sürecin sonunda el edilen ürün üç boyutlu model, bu işi yapan kişi ise üç boyut sanatçısı olarak adlandırılmaktadır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C3%9C%C3%A7_boyutlu_modelleme)
>
> *Görsel: Drummyfish · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hand-painted_house_3D_model_stages.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Dijital sahnede oluşturulan her geometrik yapı ve hareket, matematiksel ve fiziksel aksiyomlara göre davranır.

### Homojen Koordinatlar ve Uzaysal Dönüşümler
Bir 3B nesnenin sahnedeki yeri, yönelimi ve ölçeği öteleme ($T$), döndürme ($R$) ve ölçekleme ($S$) matrislerinin bileşimiyle temsil edilir. Dönüşümlerin sırası değişmeli değildir; bu nedenle standart yerel dönüşüm zinciri şu biçimde yazılır:

$$\mathbf{v}' = T \cdot R \cdot S \cdot \mathbf{v}$$

Burada $\mathbf{v} = [x, y, z, 1]^T$ nesnenin yerel uzaydaki köşe noktasıdır. Ölçeklemenin uygulanma sırası ve sıfırlanmamış (unapplied) ölçek değerleri, özellikle karakter rigleme ve fizik simülasyonlarında bozulmalara yol açar.

### Fiziksel Işık ve Yüzey Davranışı (Lambert ve PBR İlkesi)
Modern render motorları enerji korunumu ilkesine dayanır: Bir yüzey, üzerine düşen ışıktan fazlasını yansıtamaz. Difüz (mat) bir yüzeyden yansıyan ışık şiddeti yüzey normali ($\hat{\mathbf{n}}$) ile ışık yönü vektörü ($\hat{\mathbf{l}}$) arasındaki açının kosinüsüyle orantılıdır:

$$I_d = k_d \, I_L \max(0,\, \hat{\mathbf{n}} \cdot \hat{\mathbf{l}})$$

Yüzey normalleri ters döndüğünde iç-dış ayrımı kaybolur ve ışık hesabı karanlık lekeler veya şeffaf yüzeyler üretir.

### 5-Adım Teknik ve Sahne Arıza Teşhisi
İster bir 3B yazıcı besleme hatası ister bozulmuş bir animasyon dosyası olsun, disiplinler arası teşhis sırası değişmez: **Güvenliği ve yedeği sağla → Belirtiyi gözle → Ölç/denetle (geometri, birim, voltaj veya shader) → Onar → Yükte/renderda test et.** Ayrıca fiziksel üretim veya mekanik rig doğrulamasında donanım sınırları için $P = V \cdot I$ güç dengesi ve hidrolik/pnömatik aktüatör modellemesinde Pascal bağıntısı ($F_1/A_1 = F_2/A_2$) mühendislik tutarlılığı sağlar.

| Kavram | CAD (Mühendislik Tasarımı) | DCC / Poligon Modelleme (Animasyon) |
| :--- | :--- | :--- |
| **Geometrik Temsil** | B-Rep ve NURBS (tam matematiksel eğri/yüzey) | Poligon ağı (vertex, edge, face / quad-tri) |
| **Öncelik** | Milimetrik tolerans, üretilebilirlik, montaj uyumu | Temiz topoloji, deformasyon akışı, görsel siluet |
| **Birim ve Ölçek** | Kesin mm/m ve ISO tolerans sınıfları | Metre/santimetre uyumu ve doku yoğunluğu (texel) |
| **Doğrulama Aracı** | Çarpışma analizi, FEA, teknik resim ölçülendirme | UV gerilme haritası, wireframe akışı, render testi |
| **Tipik Çıktı** | STEP, IGES, DWG, DXF, teknik imalat dosyası | FBX, glTF/GLB, USD, Alembic, EXR görüntü dizisi |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Brief, Referans & İş Emri"] --> B["Bloklama, Ölçek & Topoloji"]
    B --> C["UV Açılımı, Doku & PBR Materyal"]
    C --> D["Rigleme, Hareket & Işıklandırma"]
    D --> E["Render, Kalite Testi & Dosya Kayıt"]
    E -->|"Revizyon & 5S Arşiv"| A
```

Üretim hattının her aşaması bir sonrakinin girdisidir. Hatalı topolojiyle UV açmaya çalışmak veya ölçeği dondurulmamış (non-uniform scale) bir modele kemik sistemi (armature) bağlamak, sürecin ilerleyen aşamalarında saatler süren yeniden çalışma gerektirir.

---

## 4. Adım Adım Çözümlü Uygulama Senaryosu

**Senaryo:** Bir mimari ve ürün görselleştirme ekibi, 24 fps hızında **10 saniyelik** bir tanıtım animasyonu hazırlayacaktır. Her karenin mevcut iş istasyonunda ortalama **45 saniye** render süresi gerektirdiği ölçülmüştür. Proje teslimine yalnızca **2,5 saat** kalmıştır. Ayrıca sahnedeki bir lamba direğinin yüksekliği sahne ölçeğine göre $S = (1, 1, 2)$ olarak ölçeklenmiş ancak uygulanmamıştır (unapplied scale).

**Adım 1 — Kare Sayısı ve Render Süresi Bütçesi:**
Toplam kare sayısı:
$$N = 24\ \text{kare/s} \times 10\ \text{s} = 240\ \text{kare}$$
Tek iş istasyonunda toplam render süresi:
$$T_{\text{toplam}} = 240 \times 45\ \text{s} = 10.800\ \text{s} = 180\ \text{dk} = 3\ \text{saat}$$
Kalan süre 2,5 saat (9.000 s) olduğuna göre mevcut ayarlarla tek bilgisayarda teslim mümkün değildir.

**Adım 2 — Optimizasyon veya Paralelleştirme Hesabı:**
Teslimden 15 dakika önce kontrol/birleştirme payı bırakılırsa kullanılabilir süre $135\ \text{dk} = 8.100\ \text{s}$ olur. Hedeflenen maksimum kare başı render süresi:
$$t_{\text{hedef}} = \frac{8.100}{240} = 33{,}75\ \text{s/kare}$$
Örnekleme (sampling) değerini denoise destekli olarak %25 düşürmek veya 2 iş istasyonuna (render farm mantığı) bölmek ($180 / 2 = 90\ \text{dk}$) teslim riskini ortadan kaldırır.

**Adım 3 — Ölçek ve Normallerin Düzeltilmesi:**
Lamba direğinin $S=(1,1,2)$ ölçeği uygulanmadığında üzerine eklenen pah (bevel) ve UV dokusu dikey eksende 2 kat esner. `Apply Scale` komutuyla yerel ölçek $(1,1,1)$ değerine çekilir, çift köşe noktaları birleştirilir (`Merge by Distance`), normaller dışa çevrilir ve animasyon yeniden test edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Poligon sayısı ne kadar yüksekse model o kadar kalitelidir."** Yanlıştır. Gereksiz poligon yoğunluğu belleği tüketir, UV açılımını zorlaştırır ve deformasyonu bozar. Ustalık, en düşük ve düzenli dörtgen (quad) topolojiyle doğru silueti yakalamaktır.
- **"Her sorun post-prodüksiyonda veya render motorunda düzeltilir."** Yanlıştır. Ters normaller, çakışan yüzeyler (z-fighting) veya hatalı animasyon eğrileri kompozisyon aşamasında güvenilir biçimde gizlenemez; kök nedende çözülmelidir.
- **"CAD modeli doğrudan oyun veya animasyon motoruna atılabilir."** Çoğu zaman yanlıştır. CAD yüzeyleri üçgenlendiğinde düzensiz, uzun-ince üçgenler ve çok yüksek poligon sayısı oluşur; bu nedenle yeniden topoloji (retopology) ve normal map aktarma (baking) adımı gerekir.
- **"Kare hızı (fps) arttıkça animasyon otomatik olarak daha gerçekçi olur."** Yanlıştır. İnandırıcılığı belirleyen temel etkenler kare sayısı değil; zamanlama (timing), aralama (spacing), ağırlık merkezi, hazırlık hareketi (anticipation) ve yay çizgileri (arcs) gibi klasik animasyon ilkeleridir.

---

## 6. Öz Değerlendirme Soruları

1. **Topoloji ve Deformasyon:** Bir karakterin dirsek veya diz ekleminde neden üçgenler yerine düzenli kenar döngüleri (edge loops) kullanılır? *(İpucu: Bükülme sırasında hacim korunumu ve gölgeleme sürekliliğini düşünün.)*
2. **Dönüşüm Sırası:** Bir nesneyi önce öteleyip sonra döndürmek ile önce döndürüp sonra ötelemek neden farklı sonuç verir? *(İpucu: Matris çarpımının değişmeli olmaması ve pivot noktasını değerlendirin.)*
3. **UV ve Texel Yoğunluğu:** Aynı sahnede yan yana duran iki duvardan birinin dokusu bulanık, diğerinin keskin görünüyorsa ilk kontrol edeceğiniz metrik nedir? *(İpucu: UV adası alanı ile gerçek dünya yüzey alanı oranını karşılaştırın.)*
4. **Render Bütçesi:** 30 fps'lik 15 saniyelik bir sekans kare başına 20 saniye sürüyorsa toplam render süresini dakika ve saat cinsinden nasıl hesaplarsınız? *(İpucu: Toplam kare sayısını saniyeye dönüştürün.)*
5. **Birim Tutarlılığı:** Fizik tabanlı bir renderda oda boyutunu yanlışlıkla 40 cm yerine 40 m kurmak ışık düşümünü (inverse-square law) nasıl bozar? *(İpucu: Mesafenin karesiyle azalan ışık şiddetini düşünün.)*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Bilgisayar Destekli Tasarım ve Animasyon* için en az 12 temel kavramı (vertex, edge, face, quad, non-manifold, normal, UV, PBR, keyframe, rigging, NURBS, fps) neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Lambert yansıma modelinin pürüzlü ve yarı saydam (subsurface scattering) yüzeylerde neden tek başına yetersiz kaldığını açıklayın.
3. **Başlangıç Problemi:** Kendi belirlediğiniz bir tanıtım filmi senaryosu için fps, süre, çözünürlük ve kare başı render süresi verilerini kullanarak teslim bütçesi çıkarın.
4. **Literatür Özeti:** Aşağıdaki kaynakların temel modelleme, animasyon veya teknik resim bölümlerinden birini okuyarak 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **F. Thomas & O. Johnston** — *The Illusion of Life: Disney Animation*: 12 temel animasyon ilkesinin kurucu kaynağı.
- **R. Williams** — *The Animator's Survival Kit*: Zamanlama, ağırlık ve hareket mekaniği rehberi.
- **T. Akenine-Möller, E. Haines & N. Hoffman** — *Real-Time Rendering*: Koordinat dönüşümleri, PBR ve ışıklandırma temelleri.
- **TSE / MEB Modülleri** — *Teknik Resim ve Bilgisayar Destekli Çizim*: Standart ölçek, projeksiyon ve tolerans esasları.
- **M. Groover** — *Automation, Production Systems, and Computer-Integrated Manufacturing*: CAD/CAM bütünleşmesi ve üretim süreçleri.
