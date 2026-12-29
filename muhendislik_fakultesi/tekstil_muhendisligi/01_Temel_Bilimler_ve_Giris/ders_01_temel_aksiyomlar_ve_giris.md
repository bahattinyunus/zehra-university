[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Tekstil Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Tekstil Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Tekstil mühendisliği, tek boyutlu esnek bir polimer lifini çok eksenli geometri, sürtünme ve termal konfor yasalarıyla insan derisinin ikinci katmanına veya yüksek performanslı teknik yapıya dönüştürmektir.”*

Bu modül, **Tekstil Mühendisliği** disiplinini ayakta tutan liften kumaşa hiyerarşik yapı-özellik ilişkisi, doğrusal yoğunluk (iplik numaralandırma) sistemleri, büküm geometrisi ve mukavemet, dokuma/örme/dokusuz yüzey mekaniği ile nem/terbiye taşınım aksiyomlarını sunar. Bir tekstil ürünü yalnızca giyim modası değildir; akustik yalıtım, havacılık kompozit takviyesi, jeotekstil drenaj ağı, tıbbi yara örtüsü ve balistik koruyucu kumaşlar aynı temel lif–iplik–kumaş fiziğine dayanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Hiyerarşik Ölçek Zinciri (Lif → İplik → Kumaş → Terbiye):** Makroskobik kumaşın kopma dayanımı, tuşesi, nefes alabilirliği ve dökümlülüğü; polimerin kristalin/amorf oranından, lif inceliğinden, iplikteki büküm sürtünmesinden, çözgü–atkı bağlantı geometrisinden ve boya/apre işlemlerinden birlikte doğar.
- **Doğrusal Yoğunluk Standardı:** Metal çubuk veya telden farklı olarak lif ve iplikler sıkıştırılabilir ve düzensiz enkesitlidir; bu nedenle incelikleri "çap (mm)" yerine **kütle / uzunluk** (**direkt sistemler:** tex, dtex, denye) veya **uzunluk / kütle** (**indirekt sistemler:** Ne, Nm) oranıyla tanımlanır.
- **Konfor, Dayanım ve Sürdürülebilirlik Dengesi:** Su ve enerji yoğun geleneksel terbiye/boyama süreçlerinde kimyasal tüketim, lif dökülmesi (mikroplastik) ve geri dönüşüm uyumu (mono-materyal tasarım) çağdaş tekstil mühendisliğinin temel optimizasyon kısıtlarıdır.

<!-- uaos:gorsel -->
![Dokuma tezgâhı](../../../assets/lessons/loom.webp)

> **🔎 Kavram Odağı · Dokuma tezgâhı** — Dokuma tezgâhı, dokumacılıkta kullanılan bir alettir. Dokuma tezgâhlarının temel amacı, atkı ve çözgü ipliklerinin dikey açı yapacak şekilde, birbirinin altından üstünden geçirilmesini kolaylaştırmaktır. Tezgâhların şekli ve mekaniği farklı olabilmekle birlikte temel işlevleri aynıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Dokuma_tezg%C3%A2h%C4%B1)
>
> *Görsel: G-Lignum · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Loom_2,_Lesbos_(Skala_Sykamias).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. İplik Numaralandırma ve Dönüşüm Yasaları

Direkt sistemlerde numara büyüdükçe iplik **kalınlaşır**; indirekt sistemlerde numara büyüdükçe iplik **incelir**:

$$\text{tex} = \frac{m\;\text{[g]}}{L\;\text{[km]}}, \qquad \text{denye (den)} = \frac{m\;\text{[g]}}{9\;\text{km}} = 9 \cdot \text{tex}, \qquad \text{dtex} = 10 \cdot \text{tex}$$

$$\text{Nm} = \frac{L\;\text{[m]}}{m\;\text{[g]}} = \frac{1.000}{\text{tex}}, \qquad \text{Ne} \approx \frac{590{,}5}{\text{tex}} = 0{,}5905 \cdot \text{Nm}$$

### 2.2. Büküm Katsayısı ve Optimum Mukavemet

Kesikli (stapel) liflerden oluşan bir ipliği bir arada tutan mekanik kuvvet lifler arası **sürtünmedir** ve bu sürtünme **büküm ($T$, tur/m)** ile üretilir. Farklı kalınlıktaki ipliklerde geometrik büküm açısını eşitlemek için metrik büküm katsayısı ($\alpha_m$) kullanılır:

$$\alpha_m = \frac{T}{\sqrt{\text{Nm}}} \qquad \left(\text{tex sisteminde: } \alpha_{\text{tex}} = T \cdot \sqrt{\text{tex}}\right)$$

Büküm sıfırdan artarken lifler arası sürtünme büyüdüğü için iplik dayanımı hızla yükselir; ancak optimum büküm açısı aşıldığında liflerin eksenle yaptığı eğim ($\cos^2\theta$) yüzünden eksenel dayanım bileşeni düşmeye başlar (**eğim etkisi — obliquity effect**).

### 2.3. Özgül Mukavemet (Tenacity) ve Kumaş Gramajı (GSM)

İplik veya lifin doğrusal yoğunluğundan bağımsız mekanik dayanımı **tenasite** ($\text{cN/tex}$) ile ölçülür:

$$\text{Tenacity} = \frac{F_{\text{kopma}}\;\text{[cN]}}{\text{Doğrusal Yoğunluk}\;\text{[tex]}}$$

Dokuma kumaşın birim alan kütlesi (**gramaj**, $\text{g/m}^2$ / GSM), çözgü ve atkı sıklıkları ($n_1, n_2$ tel/cm), iplik numaraları ($\text{tex}_1, \text{tex}_2$) ve kıvrım oranları ($c_1, c_2$, kesir olarak) cinsinden yaklaşık olarak:

$$\text{GSM} \approx \frac{n_1 \cdot \text{tex}_1 \cdot (1 + c_1) + n_2 \cdot \text{tex}_2 \cdot (1 + c_2)}{10}$$

### 2.4. Temel Lif ve Kumaş Yapıları Karşılaştırma Tablosu

| Kategori / Yapı | Tipik Özellikler | Nem Geri Kazanımı (%) | Başlıca Kullanım |
| :--- | :--- | :---: | :--- |
| **Pamuk (Doğal Selüloz)** | Hidrofil, konforlu, yaşken dayanımı artar | ~%8,5 | Günlük giyim, denim, havlu |
| **Polyester (PET)** | Yüksek dayanım, kırışmaz, hidrofob | ~%0,4 | Spor giyim, teknik tekstil, karışım |
| **Aramid (Kevlar/Nomex)** | Çok yüksek modül/alev direnci | %3–5 | Balistik yelek, itfaiyeci, havacılık |
| **Dokuma (Woven)** | Düşük esneme, yüksek boyutsal kararlılık | Yapıya bağlı | Gömlek, ceket, yelken, jeotekstil |
| **Örme (Knitted)** | Yüksek elastikiyet, nefes alabilir, dökümlü | Yapıya bağlı | Tişört, iç giyim, medikal bandaj |

---

## 3. Tekstil Üretim ve Kalite Kontrol Akışı

```mermaid
flowchart LR
    A["Lif Seçimi & Harmanlama"] --> B["İplik Eğirme (Ring / Open-End / Filament)"]
    B --> C["Kumaş Oluşumu (Dokuma / Örme / Nonwoven)"]
    C --> D["Ön Terbiye, Boyama & Baskı (Fick Difüzyonu)"]
    D --> E["Bitim İşlemleri (Apre: Su İtici / Yanmazlık)"]
    E --> F["Fiziksel & Haslık Testleri (Kopma, Martindale)"]
```

---

## 4. Adım Adım Çözümlü Örnek: İplik Numarası, Büküm ve Kumaş Gramajı Hesabı

**Problem:** Bir dokuma gömleklik kumaş üretiminde çözgü ve atkı olarak **Ne 30/1** pamuk ipliği kullanılacaktır. Kumaş sıklıkları çözgüde $n_1 = 30\;\text{tel/cm}$, atkıda $n_2 = 24\;\text{tel/cm}$ ve dokuma sonrası kıvrım oranları çözgüde $c_1 = \%8$ ($0{,}08$), atkıda $c_2 = \%10$ ($0{,}10$) olarak ölçülmüştür. İpliğin ring eğirme büküm katsayısı $\alpha_m = 120$ ve tek ipliğin kopma kuvveti $F_{\text{kopma}} = 315\;\text{cN}$ olduğuna göre; (a) ipliğin **tex** ve **Nm** numarasını, (b) metre başına büküm sayısını ($T$, tur/m), (c) ipliğin **özgül mukavemetini** ($\text{cN/tex}$) ve (d) kumaşın teorik **gramajını (GSM)** hesaplayınız.

**Çözüm:**

1. **Adım — İplik Numara Dönüşümü:**
   $$\text{tex} = \frac{590{,}5}{\text{Ne}} = \frac{590{,}5}{30} \approx \mathbf{19{,}68\;\text{tex}}$$
   $$\text{Nm} = \frac{1.000}{\text{tex}} = \frac{1.000}{19{,}68} \approx \mathbf{50{,}8\;\text{Nm}}$$

2. **Adım — Metre Başına Büküm Sayısı ($T$):**
   $$T = \alpha_m \sqrt{\text{Nm}} = 120 \times \sqrt{50{,}8} = 120 \times 7{,}127 \approx \mathbf{855\;\text{tur/m}}$$
   *(Yüksek büküm ipliğin sürtünme dayanımını yükseltir ama aşırı büküm sert tuşe ve şerit dönüklüğü/spirallik oluşturur.)*

3. **Adım — Özgül Mukavemet (Tenacity):**
   $$\text{Tenacity} = \frac{F_{\text{kopma}}}{\text{tex}} = \frac{315\;\text{cN}}{19{,}68\;\text{tex}} \approx \mathbf{16{,}0\;\text{cN/tex}}$$
   *(Kaliteli penye ring pamuk ipliği tipik olarak $14\text{–}18\;\text{cN/tex}$ bandında yer alır; sonuç tipik üretimle uyumludur.)*

4. **Adım — Kumaş Gramajı (GSM):**
   $$\text{GSM} = \frac{30 \times 19{,}68 \times 1{,}08 + 24 \times 19{,}68 \times 1{,}10}{10}$$
   - Çözgü katkısı: $30 \times 19{,}68 \times 1{,}08 = 637{,}63$
   - Atkı katkısı: $24 \times 19{,}68 \times 1{,}10 = 519{,}55$
   $$\text{GSM} = \frac{637{,}63 + 519{,}55}{10} = \frac{1.157{,}18}{10} \approx \mathbf{115{,}7\;\text{g/m}^2}$$
   Birim kontrolü: $1\;\text{m} = 100\;\text{cm}$ olduğundan $n_1\text{ [tel/cm]} \times 100\text{ [cm/m]} \times \text{tex}\text{ [g/1000 m]} = (n_1 \cdot \text{tex})/10\text{ [g/m}^2]$. Boyutsal tutarlılık tamdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir ipliğin numarası 40 ise 20 numaralı iplikten her zaman daha kalındır."*
   **Gerçek:** Bu yalnızca **direkt sistemlerde** (tex, denye) doğrudur! Pamuk ve yünde yaygın kullanılan **indirekt sistemlerde** (Ne, Nm) sayı büyüdükçe iplik *incelir*; yani `Ne 40`, `Ne 20`'nin tam yarısı kadar kütleye sahiptir (çok daha incedir).

2. **Yanılgı:** *"Doğal pamuk lifi her türlü spor ve aktif performans giyiminde sentetik polyesterden daha konforludur."*
   **Gerçek:** Pamuk suyu yüksek oranda emer ve **içinde tutar**; yoğun terleme sonrası ıslandığında ağırlaşır, soğutucu etki (post-exercise chill) yaratır ve cilde yapışır. Nem yönetimi (wicking) odaklı aktif spor kıyafetlerinde hidrofob ama kılcal kanallı polyester/poliamid yapılar daha üstün termal konfor sağlar.

3. **Yanılgı:** *"İpliğe ne kadar çok büküm verilirse kopma dayanımı o kadar yükselir."*
   **Gerçek:** Büküm lifleri bağlayarak sürtünmeyi artırsa da kritik büküm faktörü geçildiğinde lifler eksenden fazla sapar, ön gerilmeye girer ve ipliğin kopma mukavemeti düşer; ayrıca kumaşta sertlik ve bükülme/çekme (skewing) problemi doğar.

4. **Yanılgı:** *"Yüksek kaliteli pamuklu kumaşın yıkamada çekmesi yalnızca 'kötü boyama' kaynaklıdır."*
   **Gerçek:** Çekmenin ana fiziksel nedeni, dokuma/örme sırasında gerilim altında sabitlenen ipliklerin suda şişip gevşemesi (**gevşeme çekmesi — relaxation shrinkage**) ve kıvrımların eski denge hâline dönmesidir. Bunu kontrol etmek için **sanforizasyon** (mekanik ön çekme) uygulanır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** İplik numaralandırmada `150 denye` polyester filament ipliğin **tex** ve **dtex** karşılıkları kaçtır?
   *İpucu:* $\text{tex} = \text{den}/9$ ve $\text{dtex} = 10 \cdot \text{tex}$ bağıntılarını kullanınız.

2. **Soru:** İki katlı (`Ne 40/2`) bir bükümlü ipliğin bileşke numarası tek katlı hangi Ne numarasına eşdeğerdir?
   *İpucu:* İndirekt sistemde iki özdeş iplik birleştiğinde uzunluk/kütle oranının yarıya indiğini hatırlayın.

3. **Soru:** Dokuma kumaşlarda bezayağı (plain weave), dimi (twill) ve saten (satin) örgüleri arasında en yüksek bağlantı noktasına ve en düşük yırtılma dayanımına sahip olan hangisidir? Neden?
   *İpucu:* İpliklerin yırtılma anında kayıp gruplanabilme (group tearing) serbestliğini karşılaştırın.

4. **Soru:** Boyama sırasında yüksek sıcaklık ve düşük tuz/pH dengesi sağlanmazsa dispers veya reaktif boya molekülleri lif içine neden homojen nüfuz edemez?
   *İpucu:* Amorf bölgelerdeki polimer zincir hareketliliği (cam geçiş sıcaklığı $T_g$) ve Fick difüzyon katsayısı ilişkisini kurun.

5. **Soru:** Geri dönüştürülmüş tekstil ürünlerinde neden "pamuk/polyester karışımı (%50/%50)" kumaşların geri dönüşümü saf pamuk veya saf polyestere göre çok daha zordur?
   *İpucu:* Mekanik elyaf ayrımının imkânsızlığı ve selülozik/sentetik kimyasal çözücü uyumsuzluğunu açıklayın.

---

## Kaynakça

- **W. E. Morton & J. W. S. Hearle** — *Physical Properties of Textile Fibres*, Woodhead Publishing.
- **S. Adanur** — *Handbook of Weaving*, CRC Press.
- **C. A. Lawrence** — *Fundamentals of Spun Yarn Technology*, CRC Press.
- **R. McDonald** — *Colour Physics for Industry*, Society of Dyers and Colourists.
- **A. R. Horrocks & S. C. Anand** — *Handbook of Technical Textiles*, Woodhead Publishing.
