[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Matematik Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Matematik Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğa kitabı matematik diliyle yazılmıştır; üçgenleri, çemberleri ve öteki geometrik şekilleri bilmeden bu kitaptan tek bir sözcük bile anlamaya çalışmak, karanlık bir labirentte boş yere dolaşmaktır.” — **Galileo Galilei***

Matematik mühendisliği, soyut matematiksel yapılar ile fiziksel, finansal ve hesaplamalı gerçeklik arasındaki köprüyü kuran özgün bir mühendislik disiplinidir. Geleneksel saf matematikten farklı olarak yalnızca teoremlerin içsel tutarlılığını ve estetiğini değil, bu teoremlerin gürültülü veri, sonlu bilgisayar hassasiyeti ve kısıtlı kaynaklar altında nasıl kararlı ve ölçeklenebilir çözümlere dönüştürülebileceğini inceler. Bu giriş modülü, Kademe 02'den Kademe 04'e kadar uzanan sayısal analiz, diferansiyel denklemler, optimizasyon, olasılık modellemesi ve makine öğrenmesi derslerinin dayandığı aksiyomatik zemini oluşturur. Öğrenci bu dersi tamamladığında, bir mühendislik problemini nasıl iyi tanımlanmış bir matematiksel modele çevireceğini, modelin iyi konumlanmışlık (well-posedness) koşullarını nasıl sınayacağını ve analitik ile sayısal çözümlerin sınırlarını nasıl yorumlayacağını kavrayacaktır.

---

## 1. Epistemik Çekirdek İlkeler ve Modelleme Mantığı

Matematik mühendisinin zihin dünyası, gerçek dünyadaki karmaşık bir olguyu üç temel epistemik süzgeçten geçirerek işler. Birinci ilke **soyutlama ve aksiyomatik yapılandırmadır**. Bir köprünün titreşimi, bir portföyün risk dağılımı veya bir görüntüdeki kenar tespiti ilk bakışta tamamen farklı alanlara ait gibi görünür; ancak uygun vektör uzayları, operatörler ve kısıt kümeleri tanımlandığında her biri özdeş bir cebirsel veya analitik iskelete indirgenebilir. İyi bir modelleme, gerçekliğin tüm ayrıntılarını körü körüne kopyalamak değil, sorunun özünü belirleyen baskın değişkenleri koruyup ihmal edilebilir terimleri kontrollü biçimde ayıklamak anlamına gelir.

İkinci ilke **iyi konumlanmışlık (Hadamard koşulları) ve kararlılıktır**. Jacques Hadamard'ın ortaya koyduğu klasik ölçüte göre bir matematiksel problemin fiziksel ve hesaplamalı olarak güvenilir biçimde çözülebilmesi için çözümün *var olması*, *tek olması* ve başlangıç verilerine *sürekli bağlı olması* gerekir. Gerçek dünyadaki sensör ölçümleri hiçbir zaman sonsuz kesinlikte değildir; eğer girdideki binde birlik bir ölçüm hatası çıktıda bin katlık bir sapmaya yol açıyorsa, kurulan model ne kadar zarif olursa olsun mühendislik açısından kullanılamaz. Bu nedenle matematik mühendisliğinde koşul sayısı (condition number), düzenlileştirme (regularization) ve hata sınırı analizi en az kapalı biçimli çözüm kadar değerlidir.

Üçüncü ilke **analitik sezgi ile hesaplamalı doğrulamanın birliğidir**. Günümüzde yüksek boyutlu kısmi diferansiyel denklemleri veya büyük ölçekli doğrusal olmayan optimizasyon problemlerini elle çözmek çoğu zaman imkânsızdır. Bununla birlikte, bir algoritmayı kara kutu olarak çalıştırmak da ciddi hatalara kapı aralar. Sayısal çözücünün ürettiği sayının fiziksel korunum yasalarını (enerji, kütle, olasılık toplamı) sağlayıp sağlamadığı, ağ sıklığı artırıldığında çözümün gerçekten yakınsayıp yakınsamadığı ve kesme (truncation) ile yuvarlama (rounding) hatalarının nasıl dengelendiği mutlaka analitik ölçütlerle denetlenmelidir.

<!-- uaos:gorsel -->
![Fourier dönüşümü](../../../assets/lessons/fourier_transform.webp)

> **🔎 Kavram Odağı · Fourier dönüşümü** — Fourier dönüşümü, fizik, mühendislik ve matematikte, bir fonksiyonu, içerdiği frekansların belirtildiği bir biçime dönüştüren bir integral dönüşümüdür. Dönüşümün çıktısı, frekansa bağlı karmaşık değerli bir fonksiyondur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Fourier_d%C3%B6n%C3%BC%C5%9F%C3%BCm%C3%BC)
>
> *Görsel: Em3rgent0rdr · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:CQT-piano-chord.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Formal Modeller ve Karşılaştırma

Matematik mühendisliğinin dört ana omurgası lineer cebir, analiz ve dönüşümler, optimizasyon ile olasılıksal modellemedir. Bu dört alan ayrı ayrı öğrenildiğinde kopuk formül yığınları gibi algılanabilir; oysa pratik mühendislik problemleri genellikle bunların kesişiminde yer alır.

### 2.1. Lineer Sistemler ve Koşul Sayısı
Doğrusal bir sistem $A\mathbf{x} = \mathbf{b}$ biçiminde ifade edildiğinde, tersinirlik ($\det(A) \neq 0$) yalnızca kuramsal bir varlık ölçütüdür. Sayısal duyarlılığı belirleyen temel büyüklük, $A$ matrisinin $p$-normuna bağlı **koşul sayısıdır**:

$$\kappa(A) = \|A\| \cdot \|A^{-1}\|$$

Veri vektörü $\mathbf{b}$ üzerinde $\|\delta \mathbf{b}\| / \|\mathbf{b}\|$ büyüklüğünde bir bağıl ölçüm hatası bulunduğunda, çözümdeki göreli sapma $\|\delta \mathbf{x}\| / \|\mathbf{x}\| \le \kappa(A) \cdot \|\delta \mathbf{b}\| / \|\mathbf{b}\|$ eşitsizliğiyle sınırlanır. Kısacası $\kappa(A) \approx 10^6$ olan kötü koşullu bir sistemde, çift duyarlıklı (yaklaşık 16 ondalık basamak) hesaplama yapıldığında dahi altı basamaklık doğruluk anında kaybedilir.

### 2.2. Sürekli Fourier Dönüşümü ve Spektral Temsil
Zaman veya uzay bölgesinde çözülmesi güç olan evrişim ve diferansiyel operatörler, Fourier dönüşümü aracılığıyla frekans bölgesinde basit cebirsel çarpımlara indirgenir:

$$\hat{f}(\omega) = \int_{-\infty}^{\infty} f(t) e^{-i\omega t}\,dt$$

Bu dönüşüm yalnızca sinyal işleme ve ses mühendisliğinde değil, ısı denkleminin analitik çözümünde, görüntü sıkıştırmada ve kısmi diferansiyel denklemlerin spektral yöntemlerle çözümünde de merkezi rol oynar. Ayrık dünyada Hızlı Fourier Dönüşümü (FFT), karmaşıklığı $O(N^2)$ düzeyinden $O(N \log N)$ düzeyine düşürerek gerçek zamanlı spektral analizi mümkün kılmıştır.

### 2.3. Kısıtlı Dışbükey Optimizasyon
Kaynak tahsisi, makine öğrenmesi eğitimi ve kontrol tasarımında amaç fonksiyonunun kısıt kümesi üzerinde en küçüklenmesi kanonik olarak şu biçimde yazılır:

$$\min_{\mathbf{x} \in \mathbb{R}^n} f(\mathbf{x}) \quad \text{kısıtlar: } g_i(\mathbf{x}) \le 0,\; h_j(\mathbf{x}) = 0$$

Eğer $f$ ve tüm $g_i$ fonksiyonları dışbükey (konveks), $h_j$ fonksiyonları ise afin ise, herhangi bir yerel minimum aynı zamanda küresel minimumdur. Bu yapısal özellik, Karush–Kuhn–Tucker (KKT) koşullarını hem gerekli hem de yeterli kılar ve devasa boyutlu mühendislik problemlerinde güvenilir polinom zamanlı çözücülerin geliştirilmesine olanak tanır.

### 2.4. Temel Modelleme Paradigmalarının Karşılaştırılması

| Modelleme Paradigması | Tipik Denklem Yapısı | Temel Varsayım | Güçlü Yönü | Başlıca Kısıt / Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Deterministik Diferansiyel** | $\dot{\mathbf{x}} = \mathbf{f}(\mathbf{x}, t)$ | Sistem gürültüsü ihmal edilebilir, parametreler biliniyor | Fiziksel yorumlanabilirlik ve nedensel açıklama | Başlangıç koşulu hassasiyeti (kaos) ve model eksikliği |
| **Spektral / Dönüşüm** | $\hat{f}(\omega) = \mathcal{F}\{f(t)\}$ | Doğrusallık ve çoğunlukla zamanla değişmezlik | Periyodik yapıları ve gürültüyü hızla ayırma | Doğrusal olmayan ve keskin süreksizlik içeren sinyaller |
| **Dışbükey Optimizasyon** | $\min f(\mathbf{x}),\; \mathbf{x} \in \mathcal{C}$ | Amaç ve kısıt uzayının dışbükeyliği | Küresel optimum garantisi ve duyarlılık (dualite) | Gerçek dünya kısıtlarının çoğu kez dışbükey olmaması |
| **Stokastik / Olasılıksal** | $P(Y \mid X;\theta)$ | Gözlemler belirli bir olasılık dağılımından üretilir | Belirsizliği doğrudan güven aralığıyla nicelleştirme | Dağılım varsayımının hatalı seçilmesi (model sapması) |

---

## 3. Matematiksel Modelleme ve Doğrulama Döngüsü

Bir matematik mühendisi problemi rastgele bir formülle çözmeye başlamaz; gerçeklikten modele, modelden sayısal çözüme ve yeniden gerçekliğe uzanan disiplinli bir doğrulama döngüsü izler:

```mermaid
flowchart LR
    A["Fiziksel veya\nEkonomik Olgu"] --> B["Değişken, Birim ve\nKısıt Soyutlaması"]
    B --> C["Formal Model\n(Cebir / ODE / Opt.)"]
    C --> D["İyi Konumlanmışlık\nve Koşul Analizi"]
    D --> E["Analitik / Sayısal\nÇözücü Seçimi"]
    E --> F["Duyarlılık, Artık Hata\nve Birim Doğrulaması"]
    F -->|"Model Sapması > Eşik"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Kötü Koşullu Sistem ve Tikhonov Düzenlileştirmesi

Bir sensör kalibrasyon deneyinde iki bilinmeyenli $x_1, x_2$ parametrelerini kestirmek için aşağıdaki doğrusal sistem elde edilmiş olsun:

$$\begin{bmatrix} 1 & 1 \\ 1 & 1.01 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 2 \\ 2.01 \end{bmatrix}$$

**Adım 1 — Gerçek (Gürültüsüz) Çözüm:**
İkinci denklemden birinci denklem çıkarıldığında $0.01 x_2 = 0.01 \implies x_2 = 1$ bulunur. Birinci denklemde yerine konduğunda $x_1 = 1$ elde edilir. Gerçek parametre vektörü $\mathbf{x}^* = [1,\; 1]^\top$ şeklindedir.

**Adım 2 — Ölçüm Gürültüsünün Etkisi:**
İkinci sensör okumasında yalnızca $\%0.5$'lik ($\delta b_2 = +0.01$) çok küçük bir ölçüm gürültüsü oluştuğunu ve sağ tarafın $\tilde{\mathbf{b}} = [2,\; 2.02]^\top$ olarak kaydedildiğini varsayalım. Sistem yeniden çözüldüğünde:
$0.01 \tilde{x}_2 = 0.02 \implies \tilde{x}_2 = 2$ ve $\tilde{x}_1 = 2 - 2 = 0$ bulunur.
Girdideki bağıl değişim $\|\delta \mathbf{b}\|_\infty / \|\mathbf{b}\|_\infty = 0.01 / 2.01 \approx \%0.50$ iken, çıktıdaki bağıl sapma $\|\delta \mathbf{x}\|_\infty / \|\mathbf{x}^*\|_\infty = 1 / 1 = \%100$ olmuştur!

**Adım 3 — Koşul Sayısının Hesabı:**
Matrisin determinantı $\det(A) = 1.01 - 1 = 0.01$'dir. Sonsuz norm üzerinden $\|A\|_\infty = 2.01$ ve

$$A^{-1} = \frac{1}{0.01} \begin{bmatrix} 1.01 & -1 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 101 & -100 \\ -100 & 100 \end{bmatrix}$$

olduğundan $\|A^{-1}\|_\infty = 201$ elde edilir. Dolayısıyla koşul sayısı $\kappa_\infty(A) = 2.01 \times 201 \approx 404.01$'dir. Teorik üst sınır $\kappa_\infty(A) \cdot (\%0.50) \approx \%201$ olup gözlenen $\%100$'lük dev sapmayı doğrudan açıklar.

**Adım 4 — Çözüm Stratejisi:**
Mühendislik açısından çözüm, algoritmayı daha hızlı bir bilgisayarda çalıştırmak değildir; problemin kendisini yeniden yapılandırmaktır. Sensör geometrisini değiştirerek sütunları birbirine daha dik (ortogonal) kılmak veya küçük bir $\lambda > 0$ ceza parametresiyle **Tikhonov (Ridge) düzenlileştirmesi** ($\min_{\mathbf{x}} \|A\mathbf{x} - \tilde{\mathbf{b}}\|_2^2 + \lambda \|\mathbf{x}\|_2^2$) uygulamak, varyansı dramatik biçimde düşürür ve kararlı bir kestirim üretir. Örneğin $\lambda = 0.01$ seçildiğinde çözüm yüksek varyanslı $[0,\; 2]^\top$ ucundan anlamlı bölgeye çekilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Determinant sıfıra yakınsa matris tekildir; sıfırdan uzaksa güvenlidir.”** Yanılgı! Determinant ölçekten etkilenir. Örneğin $0.1 \cdot I_{100}$ birim matrisinin küçültülmüş hâli tamamen kusursuz koşullu ($\kappa(A) = 1$) olduğu hâlde determinantı $10^{-100}$'dür. Tekilliğe yakınlığın gerçek ölçütü determinant değil, en büyük ve en küçük tekil değerin oranı ($\sigma_{\max} / \sigma_{\min}$) yani koşul sayısıdır.
2. **“Doğrusal olmayan her problem çözülemez, doğrusal her problem gerçeğe uygundur.”** İkinci bir yanılgıdır. Doğrusal modeller yerel küçük sapmalar etrafında mükemmel bir ilk yaklaşımdır; ancak rezonans, doyma veya şok dalgası gibi olgularda kritik bilgiyi yitirir. Buna karşılık dışbükey doğrusal olmayan modeller yüksek güvenle ve küresel optimum garantisiyle çözülebilir.
3. **“Sayısal yazılım hata vermediyse sonuç doğrudur.”** IEEE-754 kayan nokta aritmetiği sessiz biçimde yuvarlama hatası biriktirir. Çıktı mutlaka boyut/birim analizi, artık normu ($\|A\mathbf{x} - \mathbf{b}\| / \|\mathbf{b}\|$) ve basitleştirilmiş sınır durumlarla (analytical sanity check) çapraz doğrulanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Bir mühendislik modelinin Hadamard anlamında iyi konumlanmış olması için gereken üç koşulu tanımlayın ve bir ısı denkleminin *zamanı geriye doğru* çalıştırılmasının bu koşullardan hangisini bozduğunu açıklayın. *(İpucu: Küçük yüksek frekanslı gürültülerin $e^{+\omega^2 t}$ biçiminde büyümesini düşünün.)*
2. Koşul sayısı $\kappa_2(A) = 10^8$ olan bir lineer sistemde, girdi verisinde $10^{-6}$ düzeyinde bağıl ölçüm hatası varsa çözümde kaç anlamlı basamağa güvenebilirsiniz? *(İpucu: $\|\delta \mathbf{x}\|/\|\mathbf{x}\| \le \kappa \cdot \epsilon$ bağıntısını kullanın.)*
3. Ayrık Fourier Dönüşümü (DFT) yerine FFT kullanmanın $N = 2^{20}$ örnekli bir sinyalde işlem sayısına yaklaşık etkisini mertebe (Big-O) olarak karşılaştırın. *(İpucu: $N^2$ ile $N \log_2 N$ oranına bakın.)*
4. Bir optimizasyon probleminde amaç fonksiyonu dışbükey iken eşitlik kısıtları doğrusal olmayan (ör. $x_1^2 + x_2^2 = 1$) seçilirse küresel minimum garantisi neden kaybolur? *(İpucu: Uygun kümenin dışbükeylik tanımını hatırlayın.)*
5. Yukarıdaki Tikhonov düzenlileştirmesi örneğinde $\lambda$ parametresi aşırı büyütülürse çözümün sapma (bias) ve varyans (variance) davranışında ne değişir? *(İpucu: $\lambda \to \infty$ limitini değerlendirin.)*

---

## Kaynakça

- **G. Strang** — *Introduction to Linear Algebra* (Wellesley-Cambridge Press): Vektör uzayları, tekil değer ayrışımı ve uygulamalı lineer cebir temeli.
- **L. N. Trefethen & D. Bau III** — *Numerical Linear Algebra* (SIAM): Koşul sayısı, kararlılık ve matris ayrıştırmalarının kanonik metni.
- **S. Boyd & L. Vandenberghe** — *Convex Optimization* (Cambridge University Press): Dışbükey analiz, dualite ve KKT koşulları.
- **R. N. Bracewell** — *The Fourier Transform and Its Applications* (McGraw-Hill): Frekans bölgesi analizi ve mühendislik uygulamaları.
- **S. H. Strogatz** — *Nonlinear Dynamics and Chaos* (CRC Press): Diferansiyel sistemlerde denge, kararlılık ve çatallanma sezgisi.
