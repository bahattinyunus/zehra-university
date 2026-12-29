[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Gıda Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Gıda Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Gıda mühendisliği, biyolojinin değişkenliğini termodinamik, taşınım olayları ve kinetiğin kesin yasalarıyla güvenli ve besleyici ürünlere dönüştürme sanatıdır.”*

Bu modül, **Gıda Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kütle-enerji denkliklerini, ısıl işlem kinetiğini, su aktivitesi prensiplerini ve gıda güvenliği çerçevesini tanıtır. Endüstriyel gıda üretimi, ev tipi pişirme işlemlerinin büyütülmüş hâli değildir; heterojen ve biyolojik olarak aktif bir matrisi, hem patojen mikroorganizmaları güvenle yok edecek hem de vitamin, doku, aroma ve renk kayıplarını en aza indirecek dar bir proses penceresinde tutma mühendisliğidir. Kademe 02–04 arasındaki tüm temel işlemler (unit operations), kurutma, soğutma, fermantasyon ve ambalajlama dersleri bu aksiyomatik zemin üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

Gıda mühendisliğinde her tasarım kararı üç birbirini sınırlayan ilkeye bağlıdır:

- **Korunum ve Proses Kapatma:** Pastörizatör, evaporatör, kurutucu veya karıştırıcı her ekipman bir kontrol hacmidir. Toplam kütle, kuru madde (solids balance), su ve enerji denklikleri sıfır hata toleransına yakın kapatılır.
- **Biyolojik–Kimyasal Çift Kinetik (İkili Yarış):** Isıl işlemlerde mikrobiyal inaktivasyon hızı genellikle besin ve kalite bileşenlerinin bozunma hızından daha büyük bir sıcaklık duyarlılığına (daha küçük $z$-değeri) sahiptir. Bu nedenle **yüksek sıcaklıkta kısa süre (HTST)** veya **UHT** stratejileri hem mikrobiyal güvenliği hem besin değerini aynı anda yükseltir.
- **Önleyici Güvenlik Tasarımı (HACCP ve Hijyenik Tasarım):** Kalite ve güvenlik son üründe numune alarak "yakalanmaz"; proses hattında ölü bölge (dead leg) bırakmayan **CIP (yerinde temizlik)** uyumlu ekipman geometrisi ve kritik kontrol noktalarının sürekli izlenmesiyle güvence altına alınır.

<!-- uaos:gorsel -->
![Pastörizasyon](../../../assets/lessons/pasteurization.webp)

> **🔎 Kavram Odağı · Pastörizasyon** — Pastörizasyon, gıda sanayide, besin maddelerini hastalık yapıcı mikroorganizmalardan arındırmak amacıyla uygulanan ısıtma yöntemi. İlk kez 1860'larda Fransız bilim insanı Louis Pasteur tarafından geliştirilen ve onun adıyla anılan bu yöntem, mikroorganizmaların ısı yardımıyla tahrip edilmesi esasına dayanır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Past%C3%B6rizasyon)
>
> *Görsel: Chicago Department of Health artist · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Give_The_Bottle-Fed_Baby_a_Chance_For_It%27s_Life_poster.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Kütle, Kuru Madde ve Isıl Enerji Denkliği

Kararlı durum (steady-state) altında çalışan bir gıda işleme ünitesinde giriş-çıkış kütle akışları ve gizli/duyulur ısı aktarımı aşağıdaki denklemlerle kurulur:

$$\sum \dot{m}_{\text{giriş}} = \sum \dot{m}_{\text{çıkış}}, \qquad \sum \dot{m}_{\text{giriş}} x_{s,\text{giriş}} = \sum \dot{m}_{\text{çıkış}} x_{s,\text{çıkış}}$$

$$\dot{Q} = \dot{m} \, c_p \, (T_{\text{çıkış}} - T_{\text{giriş}}) = U A \, \Delta T_{\text{lm}}$$

Burada $x_s$ kuru madde kütle kesri, $c_p$ gıdanın sıcaklığa ve nem içeriğine bağlı özgül ısısı, $U$ toplam ısı transfer katsayısı, $A$ ısı değiştirici alanı ve $\Delta T_{\text{lm}}$ logaritmik ortalama sıcaklık farkıdır.

### 2.2. Mikrobiyal İnaktivasyon Kinetiği: $D$, $z$ ve $F$ Değerleri

Sabit sıcaklıkta mikroorganizma sayısındaki ($N$) azalma çoğu pratik durumda birinci derece kinetiğe uyar:

$$\frac{dN}{dt} = -k N \implies \log_{10}\left(\frac{N_0}{N}\right) = \frac{t}{D_T}$$

Burada **$D_T$ değeri** (ondalık azalma süresi), sabit $T$ sıcaklığında canlı popülasyonu yüzde 90 (1 log çevrimi) azaltmak için gereken süredir ($D_T = 2{,}303 / k$). Sıcaklık değiştikçe $D$-değerinin logaritmik değişimini **$z$-değeri** tanımlar: $D$ değerini 10 kat küçültmek için gereken sıcaklık artışıdır:

$$\log_{10}\left(\frac{D_T}{D_{\text{ref}}}\right) = \frac{T_{\text{ref}} - T}{z}$$

Değişken sıcaklık geçmişi $T(t)$ boyunca toplam ısıl letalite (sterilizasyon eşdeğer süresi) $F$-değeri ile bütünleştirilir:

$$F_{\text{ref}} = \int_0^t 10^{\frac{T(\tau) - T_{\text{ref}}}{z}} \, d\tau$$

Ticari sterilizasyonda düşük asitli ($\text{pH} > 4{,}6$) konserve gıdalar için referans organizma *Clostridium botulinum* sporlarıdır ($T_{\text{ref}} = 121{,}1^\circ\text{C}$, $z = 10^\circ\text{C}$) ve en az **12D** indirgeme ilkesi ($F_0 \ge 3\;\text{dk}$, pratikte emniyet payıyla $F_0 \approx 4\text{–}8\;\text{dk}$) uygulanır.

### 2.3. Arrhenius Yasası ve Su Aktivitesi ($a_w$)

Kimyasal bozunma tepkimelerinin (Maillard esmerleşmesi, lipit oksidasyonu, vitamin kaybı) hız sabiti sıcaklığa Arrhenius denklemiyle bağlıdır:

$$k(T) = k_0 \exp\left(-\frac{E_a}{RT}\right)$$

Buna ek olarak bir gıdanın mikrobiyal bozulma eğilimini toplam su yüzdesi değil, **su aktivitesi** ($a_w$) belirler; $a_w$, aynı sıcaklıktaki gıdanın su buharı basıncının ($p_w$) saf suyun buhar basıncına ($p_w^\circ$) oranıdır:

$$a_w = \frac{p_w}{p_w^\circ} = \frac{\text{ERH}}{100}$$

### 2.4. Gıda Güvenliği ve Proses Kriterleri Tablosu

| Parametre / Mekanizma | Kritik Eşik veya Tipik Değer | Mühendislik Kontrol Aracı |
| :--- | :---: | :--- |
| **Çoğu Patojen Bakteri Büyümesi** | $a_w > 0{,}85$, $\text{pH} > 4{,}6$ | Kurutma, tuzlama/şekerleme, asitlendirme |
| **Küf ve Maya Büyümesi** | $a_w > 0{,}60\text{–}0{,}70$ | Düşük nem depolama, sorbat/MAP ambalaj |
| **HTST Süt Pastörizasyonu** | $72^\circ\text{C}$'de $15\;\text{s}$ | Plakalı ısı değiştirici + akış yönlendirme vanası |
| **UHT Süt Sterilizasyonu** | $135\text{–}142^\circ\text{C}$'de $2\text{–}4\;\text{s}$ | Borulu veya direkt buhar enjeksiyonlu sistem |
| **12D Botulinum Güvenliği ($F_0$)** | $T_{\text{ref}} = 121{,}1^\circ\text{C}$'de $\ge 3\;\text{dk}$ | Otoklav (retort) soğuk nokta termokupl doğrulaması |

---

## 3. Kavramsal Gıda Proses Akışı

```mermaid
flowchart LR
    A["Hammadde Kabul & Analiz (pH, a_w, Brix)"] --> B["Ön Hazırlık & Standardizasyon"]
    B --> C["Isıl / Isıl Olmayan İşlem (HTST / UHT / Kurutma)"]
    C --> D["Soğutma & Aseptik Dolum"]
    D --> E["Ambalajlama & Raf Ömrü İzleme"]
    E -->|"HACCP / CCP Geri Bildirimi"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Plakalı Isı Değiştirici ve Konserve Letalite Hesabı

**Problem (İki Parçalı):**
1. **Bölüm A (Isıl İşlem Kinetiği):** Bir sebze püresi konservesinde hedef mikroorganizma *Clostridium botulinum* sporları için $D_{121{,}1} = 0{,}21\;\text{dk}$ ve $z = 10^\circ\text{C}$ olarak bilinmektedir. Başlangıç spor yükü kap başına $N_0 = 10^2\;\text{spor}$ olduğuna göre, 12D güvenlik hedefi için gereken teorik $F_0$ süresini ve $T = 131{,}1^\circ\text{C}$ sıcaklıkta aynı letaliteyi sağlayacak tutma süresini hesaplayınız.
2. **Bölüm B (Enerji Denkliği):** Saatte $\dot{m} = 3.600\;\text{kg/h}$ süt ($c_p = 3{,}93\;\text{kJ/(kg}\cdot\text{K)}$) bir HTST pastörizatörünün rejenerasyon çıkışından $T_1 = 60^\circ\text{C}$ ile ısıtma bölümüne girmekte ve $T_2 = 72^\circ\text{C}$'ye ısıtılmaktadır. Isıtma bölümündeki ısı transfer hızını ($\text{kW}$) ve rejenerasyon veriminin yüzde 85 olmasının enerji tasarrufuna katkısını (ham süt girişi $T_0 = 4^\circ\text{C}$) belirleyiniz.

**Çözüm:**

1. **Bölüm A — 12D ve Yüksek Sıcaklık Eşdeğeri:**
   12D indirgeme için gerekli $F_0$ süresi:
   $$F_0 = 12 \times D_{121{,}1} = 12 \times 0{,}21 = 2{,}52\;\text{dk}$$
   (Endüstriyel uygulamada ısı dağılım belirsizliği nedeniyle genellikle en az $F_0 = 3{,}0\;\text{dk}$ ve üstü seçilir.)
   Son spor olasılığı: $N = N_0 \cdot 10^{-12} = 10^2 \cdot 10^{-12} = 10^{-10}\;\text{spor/kutu}$, yani on milyar kutuda bir bozulma riski demektir.
   $T = 131{,}1^\circ\text{C}$ için $D_{131{,}1}$ değeri:
   $$\log_{10}\left(\frac{D_{131{,}1}}{0{,}21}\right) = \frac{121{,}1 - 131{,}1}{10} = -1 \implies D_{131{,}1} = 0{,}021\;\text{dk}\;(1{,}26\;\text{s})$$
   Dolayısıyla 12D indirgeme için gereken eşdeğer tutma süresi:
   $$t = 12 \times 0{,}021 = 0{,}252\;\text{dk} \approx 15{,}1\;\text{saniye}$$

2. **Bölüm B — Kütle Debisi ve Isıl Güç:**
   Kütlesel debi SI birimine çevrilir:
   $$\dot{m} = \frac{3.600\;\text{kg}}{3.600\;\text{s}} = 1{,}0\;\text{kg/s}$$
   Isıtma bölümünde sıcak su/buhardan sağlanması gereken ek termal güç:
   $$\dot{Q}_{\text{ısıtma}} = \dot{m}\, c_p\, (T_2 - T_1) = 1{,}0 \times 3{,}93 \times (72 - 60) = 47{,}16\;\text{kW}$$
   Eğer rejenerasyon bölümü olmasaydı $4^\circ\text{C}$'den $72^\circ\text{C}$'ye doğrudan ısıtma gerekirdi:
   $$\dot{Q}_{\text{toplam}} = 1{,}0 \times 3{,}93 \times (72 - 4) = 267{,}24\;\text{kW}$$
   Rejenerasyon bölümü sayesinde kazanılan enerji:
   $$\dot{Q}_{\text{rejen}} = 267{,}24 - 47{,}16 = 220{,}08\;\text{kW}$$
   Tasarruf oranı: $220{,}08 / 267{,}24 \approx \%82{,}4$ (ısı kaybı ihmal edildiğinde $56/68 = 0{,}824$). Birim kontrolü: $[\text{kg/s}] \times [\text{kJ/(kg}\cdot\text{K)}] \times [\text{K}] = \text{kJ/s} = \text{kW}$.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir gıdanın nem içeriği yüzde 15'in altındaysa mutlaka mikrobiyal olarak güvenlidir."*
   **Gerçek:** Güvenliği toplam nem yüzdesi değil, serbest suyun termodinamik erişilebilirliğini ölçen **su aktivitesi ($a_w$)** belirler. Yağ oranı yüksek veya şeker/tuz içeriği farklı iki gıda aynı yüzde 15 nem oranında bambaşka $a_w$ değerlerine sahip olabilir.

2. **Yanılgı:** *"Pastörizasyon tüm mikroorganizmaları ve sporları yok ederek ürüne oda sıcaklığında sınırsız raf ömrü verir."*
   **Gerçek:** Pastörizasyon yalnızca vejetatif patojenleri ve bozulma etmenlerinin büyük kısmını azaltır; ısıya dirençli sporlar canlı kalabilir. Bu yüzden pastörize ürünler mutlaka soğuk zincirde saklanmalıdır. Oda sıcaklığında stabilite için **ticari sterilizasyon (UHT / konserve)** gerekir.

3. **Yanılgı:** *"Isıl işlem sırasında ürünün ortalama sıcaklığı hedef değere ulaştığında tüm parti güvenlidir."*
   **Gerçek:** Tasarım her zaman akıştaki **en hızlı geçen akışkan parçacığına** (laminer akışta boru merkezindeki maksimum hız $v_{\max} = 2 v_{\text{ort}}$) ve katı/yarı-katı ürünlerde **en yavaş ısınan geometrik soğuk noktaya** göre yapılır.

4. **Yanılgı:** *"Besin kaybını önlemek için sıcaklığı düşürüp süreyi uzatmak daha iyidir."*
   **Gerçek:** Vitaminlerin ve aroma bileşenlerinin $z$-değeri ($20\text{–}35^\circ\text{C}$) bakterilerin $z$-değerinden ($5\text{–}10^\circ\text{C}$) çok daha yüksektir. Sıcaklığı düşürüp süreyi uzatmak mikroorganizmaları öldürmek için gereken süreyi hızla uzatırken vitaminleri daha fazla parçalar; bu yüzden HTST/UHT her zaman daha üstündür.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Domates salçası ($\text{pH} \approx 4{,}1$) gibi yüksek asitli gıdalarda neden *Clostridium botulinum* için 12D ($121{,}1^\circ\text{C}$) sterilizasyonu yerine $90\text{–}100^\circ\text{C}$ bandında pastörizasyon yeterli görülür?
   *İpucu:* $\text{pH} < 4{,}6$ sınırında spor çimlenmesinin ve toksin üretiminin durduğunu dikkate alın.

2. **Soru:** Bir borulu ısı değiştiricide süt akışı laminer ($Re < 2100$) yerine türbülanslı seçilmezse tutma borusu (holding tube) boyu hesabında nasıl bir hata riski doğar?
   *İpucu:* Ortalama hız yerine eksenel maksimum hız ($2\bar{v}$) ve yetersiz kalma süresi ilişkisini kurun.

3. **Soru:** Dondurarak kurutma (liyofilizasyon) yönteminde suyun sıvı fazdan geçmeden uzaklaştırılması gıda yapısını ve aromasını sıcak hava kurutmaya göre nasıl korur?
   *İpucu:* Süblimleşme faz geçişi ve hücresel büzülme/uçucu kaybı farkını açıklayın.

4. **Soru:** Bir evaporatörde şeker çözeltisinin kuru madde oranı yüzde 12'den yüzde 60'a çıkarılmak istenmektedir; $1.000\;\text{kg/h}$ giriş için buharlaştırılacak su miktarını bulunuz.
   *İpucu:* Kuru madde kütle denkliğini ($1.000 \times 0{,}12 = \dot{m}_{\text{kons}} \times 0{,}60$) yazarak başlayın.

5. **Soru:** Arrhenius denklemi gıda raf ömrü testlerinde "hızlandırılmış raf ömrü (ASLT)" deneyleri için nasıl kullanılır ve hangi durumda geçerliliğini yitirir?
   *İpucu:* Sıcaklık yükseltildiğinde cam geçişi, yağ erimesi veya yeni bir bozulma mekanizmasının devreye girmesini düşünün.

---

## Kaynakça

- **R. Paul Singh & Dennis R. Heldman** — *Introduction to Food Engineering*, Academic Press.
- **Romeo T. Toledo, Rakesh K. Singh & Fanbin Kong** — *Fundamentals of Food Process Engineering*, Springer.
- **Gustavo V. Barbosa-Cánovas ve ark.** — *Water Activity in Foods: Fundamentals and Applications*, Wiley-Blackwell.
- **Peter Fellows** — *Food Processing Technology: Principles and Practice*, Woodhead Publishing.
- **R. B. Bird, W. E. Stewart & E. N. Lightfoot** — *Transport Phenomena*, Wiley.
