[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Makine Resim ve Konstrüksiyon: Temel Aksiyomlar ve Kuramsal Giriş
### *Makine Resim ve Konstrüksiyon · Kademe 01 Ders ve Uygulama Modülü*

> *“Teknik resim, mühendisliğin evrensel dilidir; tek bir çizginin eksikliği atölyede binlerce liralık hataya, tek bir toleransın doğruluğu kusursuz bir makineye dönüşür.” — **Gaspard Monge’un tasarı geometri mirasına ithafen***

Makine resim ve konstrüksiyon, üç boyutlu mekanik fikirlerin iki boyutlu standart teknik çizimlere ve parametrik 3B CAD modellerine eksiksiz, tek anlamlı ve üretilebilir biçimde dönüştürülmesini sağlayan mühendislik disiplinidir. Bir tasarımcı İstanbul'da çizdiği bir dişli milini dünyanın öbür ucundaki bir CNC tezgâhında hatasız ürettirebiliyorsa, bu başarı çizgi kalınlıklarından izdüşüm kurallarına, boyut toleranslarından geometrik toleranslara (GD&T) kadar uluslararası ISO standartlarına harfiyen uyulmasından kaynaklanır. Bu modül, Kademe 02–04 arasındaki CAD modelleme, makine elemanları, kalıp tasarımı ve imalat resimleri derslerinin yaslandığı biçimsel temeli kurar.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Makine resim ve konstrüksiyon üç ana ilke üzerine inşa edilir: **tek anlamlılık (sıfır yorum)**, **üretilebilirlik ve montaj odaklı tasarım (DFMA)**, ve **ölçülebilir tolerans bilinci**. Tek anlamlılık ilkesi, bir teknik resmin onu okuyan her farklı usta, kalite kontrolcü veya mühendis tarafından bire bir aynı geometri ve kalite gereksinimiyle anlaşılması gerektiğini belirtir. Gereksiz veya tekrarlı ölçülendirme (*over-dimensioning*) belirsizlik doğurur; eksik ölçülendirme ise atölyeyi tahmine zorlar.

İkinci ilke olan üretilebilirlik ve montaj odaklı tasarım (*Design for Manufacturing and Assembly*), kâğıt üzerinde ya da ekranda mükemmel görünen ama kesici takımın giremediği, döküm kalıbından çıkamayan veya montaj anahtarının sığmadığı parçalardan kaçınmayı öğretir. Konstrüktör, çizdiği her radyusun, pahın, faturalı milin ve cıvata deliğinin tornada, frezede, taşlamada ya da enjeksiyon kalıbında nasıl üretileceğini bilmek zorundadır.

Üçüncü ilke tolerans bilincidir. Doğada hiçbir üretim yöntemi bir mili “tam $20.000000\text{ mm}$” üretemez. Bir ölçüyü gereğinden dar toleransla tanımlamak imalat maliyetini katlar; gereğinden geniş bırakmak ise parçanın yerine geçmemesine veya titreşim/aşınma arızasına yol açar. Dolayısıyla doğru tolerans seçimi, işlev ile maliyet arasındaki en hassas mühendislik kararıdır.

<!-- uaos:gorsel -->
![Engineering drawing](../../../assets/lessons/engineering_drawing.webp)

> **🔎 Kavram Odağı · Engineering drawing** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Engineering_drawing)
>
> *Görsel: Sven Gleich · CC BY-SA 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DIN_69893_hsk_63a_drawing.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Dik İzdüşüm ve Görünüş Kuralları (ISO-E vs. ISO-A)

Üç boyutlu bir nesneyi iki boyutlu kağıtta tanımlamak için birbirine dik üç temel düzleme (alın, profil, yatay) izdüşüm alınır. Türkiye ve Avrupa standardı **Birinci Açı İzdüşüm (ISO-E)** kullanır: parça gözlemci ile izdüşüm düzlemi arasındadır; bu nedenle sağdan görünüş sol tarafa, üstten görünüş alt tarafa çizilir. ABD ve Japonya'da yaygın olan **Üçüncü Açı İzdüşüm (ISO-A)** ise bunun tersidir; antette bu sembol mutlaka belirtilmelidir.

### Boyut Toleransları ve Geçme Türleri (ISO 286)

Bir anma ölçüsü ($D$) etrafında izin verilen üst sınır ($D_{\max}$) ve alt sınır ($D_{\min}$) değerlerinin farkına **tolerans ($T$)** denir:

$$T = D_{\max} - D_{\min} = ES - EI$$

Burada delik için büyük harfler ($ES$, $EI$), mil için küçük harfler ($es$, $ei$) kullanılır. Aynı anma ölçüsüne sahip bir delik ile mil birleştirildiğinde üç farklı **geçme** ortaya çıkar:
- **Boşluklu Geçme:** Deliğin en küçük ölçüsü milin en büyük ölçüsünden büyüktür ($D_{\min} \ge d_{\max}$). Örnek: kayar yataklar.
- **Sıkı Geçme:** Milin en küçük ölçüsü deliğin en büyük ölçüsünden büyüktür ($d_{\min} > D_{\max}$). Örnek: presle çakılan burçlar.
- **Ara (Geçişli) Geçme:** Tolerans aralıkları kısmen örtüşür; gerçek ölçüye göre küçük boşluk veya küçük sıkılık doğar. Örnek: merkezleme pimleri.

### Yüzey Pürüzlülüğü ($R_a$) ve Temel Çizgi Standartları

İmalat yönteminin bıraktığı mikroskobik izler ortalama pürüzlülük ($R_a$, $\mu\text{m}$) ile tanımlanır. Kaba tornalamada $R_a \approx 6.3 - 12.5\ \mu\text{m}$ iken taşlama ve honlamada $R_a \approx 0.2 - 0.8\ \mu\text{m}$ düzeyine inilir.

| Çizgi Tipi (ISO 128) | Kalınlık | Teknik Resimdeki Anlamı |
| :--- | :--- | :--- |
| **Sürekli Kalın** | $0.5 / 0.7\text{ mm}$ | Görünen kenarlar, çevre çizgileri |
| **Sürekli İnce** | $0.25 / 0.35\text{ mm}$ | Ölçü çizgisi, tarama, kılavuz ve bağlama çizgileri |
| **Kesik İnce** | $0.25 / 0.35\text{ mm}$ | Görünmeyen (arka plandaki) kenarlar |
| **Noktalı Kesik İnce** | $0.25 / 0.35\text{ mm}$ | Eksen, simetri ve bölüm dairesi çizgileri |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Bir makine parçasının tasarım ofisinden talaşlı imalat ve kalite kontrol masasına uzanan yaşam döngüsü, **tasarım intent'inin** her aşamada bozulmadan aktarılmasına dayanır. Ölçme aletleriyle (kumpas, mikrometre, komparatör, CMM) doğrulanamayacak hiçbir tolerans resme konmamalıdır.

```mermaid
flowchart LR
    A["Tasarım Girdisi, Yük ve Fonksiyon Analizi"] --> B["3B Parametrik CAD Modelleme ve Montaj Kontrolü"]
    B --> C["ISO-E Görünüşler, Kesitler ve Ölçülendirme"]
    C --> D["Tolerans (ISO 286 / GD&T) ve Yüzey Pürüzlülüğü"]
    D --> E["Üretim Resmi Onayı, İmalat ve Kalite Kontrol (CMM/Kumpas)"]
    E -->|"Revizyon / İyileştirme"| B
```

Özellikle **kesit alma** tekniği, karmaşık iç boşluklara sahip valf gövdeleri veya dişli kutularında görünmeyen kesik çizgi karmaşasını ortadan kaldırarak imalatçının resmi saniyeler içinde okumasını sağlar.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: Bir Rulman Yatağında $\varnothing 50\ \text{H7/g6}$ Geçme Analizi

Bir elektrik motoru gövdesi ile mil arasındaki rulman burcu bağlantısı için teknik resimde $\varnothing 50\ \text{H7/g6}$ geçme belirtilmiştir. ISO 286 standart tablosundan alınan sapmalar şu şekildedir:
- Delik ($\varnothing 50\ \text{H7}$): $ES = +0.025\text{ mm}$, $EI = 0.000\text{ mm}$
- Mil ($\varnothing 50\ \text{g6}$): $es = -0.009\text{ mm}$, $ei = -0.025\text{ mm}$

**Adım 1 — Delik ve Mil Sınır Ölçülerinin Hesaplanması:**
- Delik: $D_{\max} = 50.025\text{ mm}$, $D_{\min} = 50.000\text{ mm}$ (Tolerans $T_D = 0.025\text{ mm}$)
- Mil: $d_{\max} = 49.991\text{ mm}$, $d_{\min} = 49.975\text{ mm}$ (Tolerans $T_d = 0.016\text{ mm}$)

**Adım 2 — En Büyük ve En Küçük Boşluk Hesabı:**
$$S_{\max} = D_{\max} - d_{\min} = 50.025 - 49.975 = +0.050\text{ mm}$$
$$S_{\min} = D_{\min} - d_{\max} = 50.000 - 49.991 = +0.009\text{ mm}$$

**Adım 3 — Geçme Türünün ve İşlevin Doğrulanması:**
Her iki değer de pozitif ($S_{\min} > 0$) olduğundan bu bir **boşluklu geçmedir**. En az $9\ \mu\text{m}$, en fazla $50\ \mu\text{m}$ boşluk yağlama filmine ve kolay montaj-demontaja olanak tanır; dolayısıyla hassas kayma/dönme gerektiren kılavuz burçlar ve rulman uygulamaları için uygundur.

**Adım 4 — Ölçüm Aleti Seçimi:**
Bu tolerans aralığı ($0.016\text{ mm}$) standart $0.02\text{ mm}$ hassasiyetli verniyer kumpasla **güvenle ölçülemez**; kalite kontrolde mutlaka $0.001\text{ mm}$ (mikrometre veya iç çap komparatörü) hassasiyetli ve kalibre edilmiş ölçüm aleti kullanılmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Mühendislik Gerçeği | Atölyedeki Sonuç |
| :--- | :--- | :--- |
| *“Güvenli olmak için her ölçüye $\pm 0.01\text{ mm}$ tolerans yazalım.”* | Dar tolerans taşlama, özel fikstür ve yüksek hurda oranı gerektirir; maliyeti katlar. | Gereksiz yere pahalı, teslimi geciken parça. |
| *“Ölçü resimde eksikse usta CETVEL ile PDF üzerinden ölçebilir.”* | Kağıt baskı ve PDF ölçeği nem ve yazıcı ayarıyla kayar; teknik resimden asla cetvelle ölçü alınmaz. | Tamamen hatalı üretim ve hurda. |
| *“Zincirleme ölçülendirme her zaman en kolay yoldur.”* | Zincirleme ölçülendirmede toleranslar ardışık toplanır (*stack-up*) ve uç noktada büyük sapma oluşur. | Kritik referans yüzeyler için **paralel (datum) ölçülendirme** gerekir. |
| *“Boyut toleransı tamamsa silindiriklik veya paralellik otomatik sağlanır.”* | Bir mil her çap noktasında tolerans içinde olsa bile muz gibi eğri olabilir. | Form ve konum hataları **GD&T** ile ayrıca kontrol edilmelidir. |

Eleştirel bir bakış açısıyla, modern 3B CAD yazılımları kusursuz görünen modeller üretse de teknik resim kültürü olmayan bir tasarımcı üretimde çalışamayan “görsel sanatçı” olarak kalır. Her parça mutlaka atölye gözüyle—kesici takım yolu, bağlama yüzeyi ve ölçüm referansı düşünülerek—denetlenmelidir.

---

## 6. Öz Değerlendirme Soruları

1. ISO-E (Birinci Açı) ve ISO-A (Üçüncü Açı) izdüşüm sistemlerinde bir parçanın sol yan görünüşü ön görünüşün hangi tarafına çizilir?  
   *İpucu:* Nesne ile gözlemci arasındaki izdüşüm düzlemi sırasını karşılaştırın.
2. Normal delik sisteminde ($\text{H}$ harfi) neden deliğin alt sapması ($EI$) daima sıfırdır?  
   *İpucu:* Standart rayba ve matkap takımlarının maliyetini ve mil işlemenin kolaylığını düşünün.
3. $\varnothing 40\ \text{H7}$ delik ($+0.025 / 0$) ile $\varnothing 40\ \text{p6}$ mil ($+0.042 / +0.026$) birleştirildiğinde oluşan geçme türünü ve en küçük/en büyük sıkılık değerlerini hesaplayın.  
   *İpucu:* $d_{\min}$ ile $D_{\max}$ ve $d_{\max}$ ile $D_{\min}$ farklarını inceleyin.
4. Teknik resimde zincirleme ölçülendirme ile datum (referans) tabanlı paralel ölçülendirme arasındaki tolerans birikimi farkını açıklayın.  
   *İpucu:* Üç ardışık $\pm 0.2\text{ mm}$ toleransın toplam uç sapmasını hesaplayın.
5. Yüzey pürüzlülüğü $R_a = 0.4\ \mu\text{m}$ istenen bir mil yüzeyi neden yalnızca kaba torna ile üretilemez ve bu değer maliyetle nasıl ilişkilidir?  
   *İpucu:* Taşlama/honlama gereksinimini ve tezgâh süresini düşünün.

---

## Kaynakça

- **Giesecke, F. E. et al.** — *Technical Drawing with Engineering Graphics*: İzdüşüm, kesit ve ölçülendirme kanonu.
- **Bağcı, M. & Bağcı, C.** — *Teknik Resim ve Makine Resmi*: TS/ISO standartlarına göre çizim ve tolerans uygulamaları.
- **ISO 128 & ISO 286** — *Teknik Resim Çizgi Standartları ve Sınır/Geçme Sistemi*: Uluslararası tolerans tabloları.
- **ISO 1101** — *Geometrik Ürün Özellikleri (GPS / GD&T)*: Form, yön, konum ve salgı toleransları.
- **Shigley, J. E. / Budynas, R. G.** — *Mechanical Engineering Design*: Konstrüksiyon ve tolerans yığılması ilkeleri.