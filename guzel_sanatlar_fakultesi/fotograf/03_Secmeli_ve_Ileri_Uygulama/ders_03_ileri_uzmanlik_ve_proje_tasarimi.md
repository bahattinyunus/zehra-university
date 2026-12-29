[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ✨ Hesaplamalı Fotoğrafçılık, 3D Gaussian Splatting ve Küratöryel Proje

### *Fotoğraf · Kademe 03 Ders ve Uygulama Modülü*

> *“Klasik fotoğraf tek bir anın düzlemdeki iziydi; hesaplamalı fotoğraf ise o anı ışığın dört boyutlu plenoptik alanından yeniden inşa eder.”* — **Marc Levoy**

Kademe 00–02 boyunca optik temel, pozlama üçgeni, karanlık oda/RAW işleme ve görsel anlatı becerilerini kazanan öğrenci, bu ileri modülde fotoğrafçılığı klasik 2B düzlemden **hesaplamalı görüntüleme, renk bilimi ve 3B ışınım alanı (*radiance field*) sentezi** düzeyine taşır. Günümüzde kültürel miras belgeleme, mimari görselleştirme, sinematik sanal prodüksiyon ve çağdaş müze sergileri; tekil bir enstantane görüntüsü yerine çoklu bakış açısından toplanmış kalibre verilerin hem sanatsal küratöryel baskıya hem de etkileşimli 3B uzaysal deneyime dönüştürülmesini talep eder.

---

## 1. İleri Uzmanlaşma Odakları

Aşağıdaki dört ileri uzmanlaşma odağı, fotoğrafik görme disiplinini modern hesaplama ve yayıncılık araçlarıyla birleştirir.

| Uzmanlaşma Alanı | Problem Uzayı | Araç Seti | Beklenen Çıktı |
| :--- | :--- | :--- | :--- |
| **Nöral Sahneler (NeRF & 3DGS)** | Çok açılı fotoğraflardan fotogerçekçi 3B ışınım alanı sentezi ve gerçek zamanlı gezinti | `COLMAP`, `Nerfstudio`, `gsplat` | Etkileşimli 3B sahne gezintisi ve kamera yörünge videosu |
| **Belgesel & Fotokitap Tasarımı** | Uzun soluklu görsel hikâye, sekans kurgusu, kâğıt dokusu ve tipografi | `InDesign / Scribus`, `Darktable` | Baskıya hazır 48 sayfalık fotokitap maketi ve editoryal metin |
| **Bilimsel & Makro Görüntüleme** | Fotogrametri, UV/IR multispektral belgeleme ve odak yığınlama (*focus stacking*) | `Helicon / Enfuse`, `Metashape / Meshroom` | Kültürel miras yüksek çözünürlüklü arşiv paketi |
| **Moda & Ticari Prodüksiyon** | Karmaşık stüdyo ışığı, tethered çekim ve ICC/ColorChecker renk tutarlılığı | `Capture One / Darktable`, `X-Rite ColorChecker` | Ticari kampanya prodüksiyon dosyası ve aydınlatma diyagramı |

<!-- uaos:gorsel -->
![Karanlık oda](../../../assets/lessons/darkroom.webp)

> **🔎 Kavram Odağı · Karanlık oda** — Karanlık oda, fotoğraf filmini işlemek, baskı yapmak ve diğer ilgili işlemleri yapmak için kullanılan odadır. Film ve fotoğraf kağıdı dâhil ışığa duyarlı fotoğraf malzemelerinin işlenmesine olanak sağlamak için tamamen karanlık bir odadır. Karanlık odada büyütücü, kimyasal banyolar ve su musluğu gibi çeşitli ekipmanlar bulunur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Karanl%C4%B1k_oda)
>
> *Görsel: Nightscream · CC BY 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:UCHSPhotoDarkRoom9.10.09ByLuigiNovi1.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Temel: SfM, 3D Gaussian Splatting ve Renk Doğruluğu Metrikleri

Çoklu fotoğraftan 3B sahne yeniden inşası iki ana aşamadan oluşur. İlk aşama **Hareketten Yapı (Structure-from-Motion — SfM)** sürecidir: `COLMAP` gibi araçlar ardışık çekimlerdeki SIFT/SuperPoint özniteliklerini eşleştirir, epipolar geometriyle her fotoğrafın iç parametrelerini (odak uzaklığı, mercek bozulması) ve dış pozunu ($R, t$ dönüşüm matrisi) çözer ve seyrek bir 3B nokta bulutu üretir.

İkinci aşamada **3D Gaussian Splatting (3DGS)**, sahneyi ağır bir nöral ağ (*MLP*) içinde örtük olarak saklamak yerine milyonlarca yarı saydam, yönelimli 3B Gauss elipsoidiyle açıkça temsil eder. Her Gauss bileşeni konum ($\mu$), kovaryans/ölçek matrisi ($\Sigma$), opaklık ($\alpha$) ve bakış açısına bağlı renk katsayıları (*spherical harmonics*) taşır. Farklılaştırılabilir *rasterization* sayesinde NeRF'e kıyasla çok daha hızlı eğitilir ve gerçek zamanlı (60+ FPS) etkileşimli görselleştirme sunar.

### Kalite ve Doğruluk Ölçütleri

Rekonstrüksiyon ve baskı kalitesi iki nesnel metrikle doğrulanır. **Tepe Sinyal-Gürültü Oranı (PSNR)**, ayrılmış doğrulama (*test/holdout*) görünümlerindeki ortalama karesel piksel hatası ($\mathrm{MSE}$) üzerinden desibel cinsinden yeniden inşa sadakatini ölçer (8-bit görüntüde $\mathrm{MAX}_I = 255$):

$$\mathrm{PSNR} = 10 \cdot \log_{10}\left(\frac{\mathrm{MAX}_I^2}{\mathrm{MSE}}\right)$$

Renk yönetiminde ise CIELAB uzayında referans yama ($L_1^*, a_1^*, b_1^*$) ile ölçülen baskı/ekran yaması ($L_2^*, a_2^*, b_2^*$) arasındaki algısal renk farkı $\Delta E^*_{ab}$ ile ifade edilir (ileri projelerde algısal açıdan daha düzgün olan $\Delta E_{00}$ tercih edilir):

$$\Delta E^*_{ab} = \sqrt{(L_2^* - L_1^*)^2 + (a_2^* - a_1^*)^2 + (b_2^* - b_1^*)^2}$$

Genel kabul gereği $\Delta E < 2.0$ değeri, insan gözünün yan yana doğrudan bakmadıkça ayırt etmekte zorlandığı yüksek renk sadakati eşiğidir.

---

## 3. Açık Kaynak ve Profesyonel Araç Yığını

- **RAW İşleme & Renk Yönetimi:** `Darktable`, `RawTherapee`, `DisplayCAL` (ICC profilleme ve monitör kalibrasyonu)
- **3B Fotogrametri & NeRF/3DGS:** `COLMAP`, `Meshroom (AliceVision)`, `Nerfstudio`, `gsplat`
- **Görüntü İşleme & Otomasyon:** `OpenCV`, `ImageMagick`, `ExifTool` (IPTC/XMP arşiv metaverisi ve hak yönetimi)

---

## 4. Bitirme Projesi: Çoklu Görüntüden Işık Alanı / 3B Kültür Varlığı Rekonstrüksiyonu ve Sergi Kurgusu

Öğrenci, seçtiği bir mimari mekân veya heykelsi obje üzerinde hem klasik sanatsal belgelemeyi hem de 3B hesaplamalı yeniden inşayı birleştirir:

```mermaid
flowchart LR
    CAP["60+ Kalibre RAW Çekim\n(ColorChecker + Sabit Işık)"] --> SF["COLMAP SfM\nKamera Poz Kestirimi"]
    SF --> GS["3D Gaussian Splatting /\nFotogrametri Mesh"]
    CAP --> CUR["Seçilmiş 15 Fine Art\nKüratöryel Baskı Serisi"]
    GS & CUR --> EXH["Hibrit Fiziksel +\nSayısal Sergi Sunumu"]
```

### Değerlendirme Rubriği
1. **Renk & Ton Doğruluğu:** Baskı serisinde ColorChecker referansında ortalama $\Delta E < 2.0$ ve gölge/açık ton detayı.
2. **3B Rekonstrüksiyon Kalitesi:** `PSNR >= 28 dB` ve temiz kamera yörüngesi (sıfır yüzen gürültü artefaktı / *floater*).
3. **Kavramsal Bütünlük:** Küratöryel sergi metni ile görsel sekans arasında güçlü kavramsal tutarlılık ve izleyici yönlendirmesi.

---

## 5. Adım Adım Çözümlü Vaka Analizi: Tarihî Çeşme Rekonstrüksiyonunda Veri Seti ve Kalite Doğrulaması

**Bağlam:** Bir fotoğraf öğrencisi, 18. yüzyıldan kalma oymalı bir taş çeşmeyi hem 15 parçalık *fine art* siyah-beyaz/renkli baskı serisi hem de web tabanlı 3DGS modeli olarak belgelemek istemektedir. İlk denemede güneşli öğle saatinde 40 otomatik modlu JPEG çekim yapıldığında gölgeler sertleşmiş, pozlama zıplamış ve `PSNR` yalnızca **21.8 dB** çıkmıştır.

**Adım 1 — Çekim Protokolünün Düzeltilmesi (Optik & Işık Kontrolü):**
Öğrenci çekimi bulutlu bir sabah saatinde (yumuşak, yayılmış ışık) tekrarlar. Kamera **Manuel (M)** moda kilitlenir: sabit diyafram `f/8` (yüksek alan derinliği), sabit ISO `100`, sabit beyaz dengesi ve `ColorChecker` referans karesi. Yüzde 70–80 örtüşmeyle (*overlap*) 3 yükseklik halkasında toplam **96 adet RAW** görüntü toplanır; hareketli yayalar ve parlak ayna yansımaları maskelenir.

**Adım 2 — PSNR ve Renk Farkı Hesabı:**
`COLMAP` tüm 96 kamerayı başarıyla hizaladıktan sonra her 8. kare eğitim dışı (*holdout*) doğrulama setine ayrılır ve 3DGS eğitimi sonunda ortalama karesel hata $\mathrm{MSE} = 65.0$ olarak ölçülür:

$$\mathrm{PSNR} = 10 \cdot \log_{10}\left(\frac{255^2}{65.0}\right) = 10 \cdot \log_{10}\left(\frac{65025}{65.0}\right) = 10 \cdot \log_{10}(1000.38) \approx 30.0\ \mathrm{dB}$$

Ayrıca ICC profilli fine art baskıda nötr gri-kırmızı-mavi örnekler üzerinde ölçülen renk sapması:
- Örnek yama farkları: $\Delta L^* = 1.1$, $\Delta a^* = -0.8$, $\Delta b^* = 0.9$
- $$\Delta E^*_{ab} = \sqrt{1.1^2 + (-0.8)^2 + 0.9^2} = \sqrt{1.21 + 0.64 + 0.81} = \sqrt{2.66} \approx 1.63 < 2.0$$

**Adım 3 — Küratöryel Sunum Kararı:**
Model `PSNR = 30.0 dB` ($\ge 28\ \mathrm{dB}$) ve baskı renk sapması $\Delta E^*_{ab} = 1.63$ ($< 2.0$) ile teknik eşikleri geçer. Sergi alanında 15 baskı, taş yüzeyin makro dokusundan mekânın kentsel çevresine açılan bir sekansla dizilir; QR kodla ulaşılan 3DGS sahnesi, izleyicinin fiziksel baskıda göremediği arka cephe ve kabartma derinliğini özgürce keşfetmesini sağlar.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “3DGS için ne kadar çok bulanık veya otomatik pozlu fotoğraf yüklersem o kadar iyi sonuç alırım.”** Hareket bulanıklığı (*motion blur*), değişen otomatik beyaz dengesi ve yetersiz örtüşme `COLMAP` poz kestirimini bozar ve sahneyi hayalet artefaktlarla doldurur. Az ama keskin, sabit pozlu ve iyi örtüşen kareler her zaman üstündür.
- **Yanılgı 2: “Parlak, cam ve ayna yüzeyler 3B fotogrametride kolayca modellenir.”** Yansıtıcı ve şeffaf yüzeyler farklı açılardan sabit bir geometrik öznitelik taşımadığı için klasik SfM ve 3DGS'te derinlik boşluklarına ve yüzen gürültüye (*floaters*) yol açar; polarize filtre, matlaştırma veya maskeleme gerekir.
- **Yanılgı 3: “Ekranda parlak ve canlı görünen fotoğraf baskıda da aynı çıkar.”** Ekran *emissive* (ışık yayan RGB) iken kâğıt *reflective* (ışık yansıtan CMYK/pigment) ortamdır. Monitör kalibrasyonu ve *soft proofing* (ICC profil önizlemesi) yapılmadan baskı almak neredeyse her zaman koyu ve kayık renkler üretir.
- **Yanılgı 4: “Yüksek PSNR tek başına büyük bir sanatsal proje demektir.”** Teknik metrikler bir eserin *görüntüleme sadakatini* doğrular; küratöryel anlamı, toplumsal tanıklığı ve görsel sekansın duygusal gücünü ölçemez.

---

## 7. Öz Değerlendirme Soruları

1. Çok açılı bir 3B rekonstrüksiyonda kameranın **Otomatik Pozlama** ve **Otomatik Beyaz Dengesi** modlarının açık bırakılması neden `PSNR` değerini düşürür? *(İpucu: Bakış açıları arasındaki ışık ve renk tutarsızlığının öznitelik eşleştirme ve Gauss renk uyumuna etkisini açıklayın.)*
2. Doğrulama görüntülerinde $\mathrm{MSE} = 160$ ölçüldüğünde `PSNR` değerini hesaplayın ve `28 dB` rubrik eşiğini geçip geçmediğini belirtin. *(İpucu: $255^2 / 160$ oranının onluk logaritmasını 10 ile çarpın.)*
3. *Fine art* bir baskıda monitördeki RGB görüntünün neden kâğıtta daha koyu ve düşük kontrastlı göründüğünü açıklayın. *(İpucu: Işık yayan ekran ile yansıyan pigment gamutu ve beyaz nokta parlaklığını karşılaştırın.)*
4. Klasik fotogrametri mesh çıktısı ile 3D Gaussian Splatting (3DGS) çıktısını *geometrik ölçüm/CAD uyumu* ve *görsel gerçekçilik/yarı saydamlık* eksenlerinde kıyaslayın. *(İpucu: Mühendislik ölçümü için yüzey ağı, hızlı görsel gezinti için Gauss temsili.)*
5. Tarihî bir yapıyı dijital olarak belgelerken `ExifTool` ile IPTC/XMP arşiv metaverisine hangi bilgilerin işlenmesi etik ve bilimsel sürdürülebilirlik açısından zorunludur? *(İpucu: Çekim tarihi, konum, renk profili, sanatçı/telif hakkı ve açık/arşiv lisans bilgileri.)*

---

## Kaynakça

- Hartley, R., & Zisserman, A. (2004). *Multiple View Geometry in Computer Vision* (2nd ed.). Cambridge University Press.
- Kerbl, B., Kopanas, G., Leimkühler, T., & Drettakis, G. (2023). 3D Gaussian Splatting for Real-Time Radiance Field Rendering. *ACM Transactions on Graphics (SIGGRAPH)*, 42(4).
- Levoy, M., & Hanrahan, P. (1996). Light field rendering. *Proceedings of SIGGRAPH '96*, 31–42.
- Schönberger, J. L., & Frahm, J.-M. (2016). Structure-from-Motion Revisited. *IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, 4104–4113.
- Sharma, G., Wu, W., & Dalal, E. N. (2005). The CIEDE2000 color-difference formula. *Color Research & Application*, 30(1), 21–30.
- Sontag, S. (1977). *On Photography*. Farrar, Straus and Giroux.
