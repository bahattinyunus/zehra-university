[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Biyoistatistik: Temel Aksiyomlar ve Kuramsal Giriş
### *Biyoistatistik · Kademe 01 Ders ve Uygulama Modülü*

> *“Matematik, doğanın yazıldığı evrensel dildir; kesinlik onun grameridir.” — **Galileo Galilei***

**Biyoistatistik**, biyoloji, tıp, halk sağlığı ve ekolojiden doğan yüksek değişkenlikli ve çoğu zaman eksik/sansürlü verileri biçimsel olasılık kuramı ve matematiksel çıkarım araçlarıyla anlamlandıran disiplindir. Canlı sistemlerde hiçbir iki organizma, hasta veya klinik yanıt birbirinin özdeş kopyası değildir; bu nedenle biyomedikal bilimde gerçek sinyali biyolojik gürültüden ve ölçüm hatasından ayırmak, ancak sağlam bir aksiyomatik zeminle mümkündür. Bu modül, Kademe 02–04 arasındaki doğrusal modeller, sağkalım analizi, klinik araştırma tasarımı ve Bayesçi biyoistatistik derslerinin kurucu ilkelerini sunar.

---

## 1. Epistemik Çekirdek İlkeler

Biyoistatistiğin birinci çekirdek ilkesi **aksiyomatik kesinlik ve Kolmogorov olasılık disiplinidir**. Bir olasılık uzayı $(\Omega, \mathcal{F}, P)$, sıfır dışı ve negatif olmayan olasılık ölçüsü ile sayılabilir toplamsallık aksiyomlarından inşa edilir; her test istatistiği ve güven aralığı, hangi dağılımsal varsayımlar altında geçerli olduğu açıkça belirtilerek türetilir. İkinci ilke **soyutlama ve yapısal genellemedir**: bir ilacın tansiyon düşürücü etkisi, bir genin ekspresyon değişimi veya bir hastalığın insidansı; rastgele değişkenler, olasılık yoğunlukları, vektör uzayları ve olabilirlik (*likelihood*) fonksiyonları olarak modellenir. Üçüncü ilke **belirsizliğin nicel yönetimidir**: biyoistatistik “kesin kanıt” değil, örneklem büyüklüğüne, yanlılık kontrolüne (*bias*) ve etki büyüklüğüne duyarlı güvenilir kestiriciler üretir.

<!-- uaos:gorsel -->
![Normal dağılım](../../../assets/lessons/normal_distribution.webp)

> **🔎 Kavram Odağı · Normal dağılım** — Normal dağılım, aynı zamanda Gauss dağılımı veya Gauss tipi dağılım olarak isimlendirilen, birçok alanda pratik uygulaması olan, çok önemli bir sürekli olasılık dağılım ailesidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Normal_da%C4%9F%C4%B1l%C4%B1m)
>
> *Görsel: Inductiveload · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Normal_Distribution_PDF.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Bayes Güncelleme Kuralı ve Tanısal Çıkarım

Klinik tanı testlerinden genetik risk kestirimine kadar biyoistatistiğin merkezinde, veriden hareketle önsel bilgiyi (*prior*) sonsal bilgiye (*posterior*) güncelleyen **Bayes teoremi** yer alır. Sürekli bir parametre $\theta$ ve gözlenen veri $x$ için sonsal olasılık yoğunluğu:

$$p(\theta \mid x) = \frac{p(x \mid \theta) p(\theta)}{\int p(x \mid \theta') p(\theta')\,d\theta'}$$

Bu ifade, “sonsal $\propto$ olabilirlik $\times$ önsel” ilkesinin kesin integral biçimidir. Paydadaki marjinal olabilirlik terimi, sonsal yoğunluğun toplam alanını 1'e normalize eder. Ayrık tanı testlerinde ise bu kural, testin *duyarlılığı* ve *özgüllüğünün* yanında hastalığın toplumdaki *prevalansının* (önsel olasılık) neden kritik olduğunu açıklar.

### Cauchy–Schwarz Eşitsizliği ve Korelasyon Sınırları

İç çarpım uzaylarında temel üst sınırı veren **Cauchy–Schwarz eşitsizliği**:

$$|\langle u, v \rangle| \le \|u\| \cdot \|v\|$$

Biyoistatistikte bu eşitsizlik, rastgele değişkenlerin kovaryans ve Pearson korelasyon katsayısına doğrudan aktarılır: $u = X - \mu_X$ ve $v = Y - \mu_Y$ seçildiğinde $|\mathrm{Cov}(X, Y)| \le \sigma_X \sigma_Y$ ve dolayısıyla $-1 \le \rho_{XY} \le 1$ olduğu kanıtlanır. Eşitlik yalnızca tam doğrusal ilişki durumunda sağlanır.

### Cramér–Rao Alt Sınırı ve Kestirici Etkinliği

Düzenlilik koşullarını sağlayan bir olasılık modelinde, $\theta$ parametresinin yansız (*unbiased*) herhangi bir $\hat{\theta}$ kestiricisinin ulaşabileceği kuramsal minimum varyans **Cramér–Rao alt sınırı (CRLB)** ile belirlenir:

$$\mathrm{Var}(\hat{\theta}) \ge \frac{1}{I(\theta)}$$

Burada $I(\theta)$, Fisher bilgisi olup $n$ bağımsız özdeş gözlemde $I(\theta) = n \, I_1(\theta)$ olarak büyür. Bir başka deyişle örneklem büyüklüğü $n$ dört katına çıkarıldığında minimum ulaşılabilir varyans dörtte birine, standart hata ise yarısına iner.

### İki Temel Çıkarım Paradigmasının Karşılaştırması

| Boyut | Frekansçı (Klasik) Yaklaşım | Bayesçi Yaklaşım |
| :--- | :--- | :--- |
| **Parametre $\theta$ yorumu** | Bilinmeyen ama sabit bir gerçek sayı | Belirsizliği dağılımla temsil edilen rastgele değişken |
| **Olasılık tanımı** | Uzun vadeli tekrarlı örneklemedeki göreli sıklık | Koşullu bilgi ve rasyonel inanç derecesi |
| **Temel aralık çıktısı** | $\%95$ güven aralığı (*confidence interval*) | $\%95$ inanılırlık aralığı (*credible interval*) |
| **Klinik araştırma gücü** | Düzenleyici kurum (FDA/EMA) onaylarında standart, nesnel hata kontrolü | Nadir hastalıklar, küçük örneklem ve uyarlamalı klinik çalışmalarda önsel bilgi entegrasyonu |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Biyomedikal Soru &\nÇalışma Tasarımı"] --> B["Olasılıksal Model &\nDağılım Varsayımları"]
    B --> C["Kestirim, CRLB &\nHipotez Testi"]
    C --> D["Simülasyon, Güç &\nGerçek Veri Analizi"]
    D --> E["Duyarlılık, Artık &\nKarıştırıcı Kontrolü"]
    E -->|"Model Revizyonu"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Nadir Bir Hastalıkta Bayesçi Tanı Testi (Pozitif Öngörü Değeri)

**Senaryo:** Bir bölgede bir hastalığın prevalansı $P(D) = 0.01$ (yüzde 1) olsun. Geliştirilen hızlı tarama testinin duyarlılığı (*sensitivity*) $P(T^+ \mid D) = 0.95$ ve özgüllüğü (*specificity*) $P(T^- \mid D^c) = 0.90$ (dolayısıyla yanlış pozitif oranı $P(T^+ \mid D^c) = 0.10$) olarak ölçülmüştür. Test sonucu **pozitif** çıkan rastgele bir hastanın gerçekten hasta olma olasılığı (Pozitif Öngörü Değeri — PPV) nedir?

**Adım 1 — Marjinal Pozitif Olasılığının ($P(T^+)$) Hesabı:**
Toplam olasılık yasasına göre:

$$P(T^+) = P(T^+ \mid D) P(D) + P(T^+ \mid D^c) P(D^c)$$

$$P(T^+) = (0.95)(0.01) + (0.10)(0.99) = 0.0095 + 0.0990 = 0.1085$$

**Adım 2 — Bayes Kuralıyla Sonsal Olasılık (PPV):**

$$P(D \mid T^+) = \frac{P(T^+ \mid D) P(D)}{P(T^+)} = \frac{0.0095}{0.1085} \approx 0.0876 \quad (\%8.76)$$

**Adım 3 — Sezgisel Doğrulama (10.000 Kişilik Doğal Frekans Tablosu) ve Klinik Yorum:**
10.000 kişilik bir toplumda:
- 100 kişi gerçekten hastadır → 95 kişi doğru pozitif ($T^+$), 5 kişi yanlış negatif ($T^-$).
- 9.900 kişi sağlıklıdır → 990 kişi yanlış pozitif ($T^+$), 8.910 kişi doğru negatif ($T^-$).
- Toplam pozitif sayısı: $95 + 990 = 1.085$. Gerçekten hasta olanların oranı: $95 / 1.085 \approx \%8.76$.

**Kritik çıkarım:** Yüzde 95 duyarlı ve yüzde 90 özgül bir test dahi, prevalans düşük olduğunda pozitif sonuçların yüzde 91'inden fazlasını *yanlış pozitif* üretir (**temel oran yanılgısı** / *base-rate fallacy*). Bu nedenle genel nüfus taramalarında ilk pozitif test asla kesin tanı sayılmaz; daha yüksek özgüllüklü bir doğrulama testiyle ikinci aşama Bayes güncellemesi yapılır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “$p < 0.05$ olması, sıfır hipotezinin doğru olma olasılığının yüzde 5'ten küçük olduğunu gösterir.”** $p$ değeri $P(H_0 \mid \text{veri})$ değil; $H_0$ *doğru varsayıldığında* gözlenen veya daha uç bir test istatistiğini elde etme olasılığıdır ($P(\text{veri ve daha uç} \mid H_0)$).
- **Yanılgı 2: “İstatistiksel anlamlılık klinik veya biyolojik önem demektir.”** Çok büyük bir örneklemde ($n = 100.000$), klinik olarak anlamsız 0.2 mmHg'lik bir tansiyon farkı bile $p < 0.001$ çıkabilir. Etki büyüklüğü ve güven aralığı her zaman $p$ değerinin yanında raporlanmalıdır.
- **Yanılgı 3: “%95 güven aralığı, gerçek parametrenin bu aralıkta bulunma olasılığının %95 olduğu anlamına gelir.”** Frekansçı yaklaşımda gerçek parametre sabittir; %95 oranı, prosedür bağımsız örneklemlerle defalarca yinelendiğinde kurulan aralıkların uzun vadede yüzde 95'inin gerçek parametreyi kapsayacağı anlamına gelir.
- **Yanılgı 4: “Her biyomedikal değişken normal dağılıma uyar.”** Hastanede kalış süresi, kan konsantrasyonu veya sitokin düzeyleri çoğunlukla sağa çarpıktır; varsayım kontrolü yapmadan parametrik yöntemleri körlemesine uygulamak hatalı sonuç üretir.

---

## 6. Uygulama Görevleri ve Öz Değerlendirme Soruları

### Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Biyoistatistik* için en az 12 temel kavramı (örneklem uzayı, Bayes teoremi, olabilirlik, Fisher bilgisi, CRLB, $p$ değeri, güven aralığı, duyarlılık, özgüllük, PPV, karıştırıcı değişken, normal dağılım) neden-sonuç oklarıyla görselleştirin.
2. **İspat Egzersizi:** Cauchy–Schwarz eşitsizliğini kullanarak $|\rho_{XY}| \le 1$ bağıntısını adım adım türetin ve eşitlik koşulunu yorumlayın.
3. **Sayısal Doğrulama:** Yukarıdaki tanı testi örneğinde hastalığın prevalansını yüzde 1'den yüzde 20'ye çıkardığınızda PPV değerinin nasıl değiştiğini hesaplayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynaklardan seçtiğiniz bir bölümü okuyup 300 kelimelik eleştirel özet hazırlayın.

### Öz Değerlendirme Soruları

1. Düşük prevalanslı bir hastalığın taramasında duyarlılık mı yoksa özgüllük mü yanlış pozitif sayısını azaltmada daha belirleyicidir? *(İpucu: $P(T^+)$ paydasındaki baskın terimi $P(T^+ \mid D^c) P(D^c)$ inceleyin.)*
2. Cramér–Rao alt sınırına göre standart hatayı 3 kat küçültmek için örneklem büyüklüğü kaç katına çıkarılmalıdır? *(İpucu: $I(\theta) = n I_1(\theta)$ ve varyans–standart hata ilişkisini kullanın.)*
3. Bir klinik çalışmada iki grup arasındaki $p = 0.002$ sonucu neden tek başına tedavinin uygulanması için yeterli kanıt değildir? *(İpucu: Etki büyüklüğü, klinik anlamlılık, yan etkiler ve örneklem büyüklüğünü tartışın.)*
4. Yansız (*unbiased*) bir kestirici her zaman en iyi kestirici midir? *(İpucu: Yanlılık–varyans ödünleşimini ve ortalama karesel hatayı [MSE] değerlendirin.)*
5. Gözlemsel bir kohort çalışmasında güçlü korelasyon ($\rho = 0.85$) bulunmasına rağmen neden doğrudan nedensellik iddia edilemez? *(İpucu: Karıştırıcı değişken [*confounder*] ve ters nedensellik olasılıklarını açıklayın.)*

---

## Kaynakça

- Casella, G., & Berger, R. L. (2002). *Statistical Inference* (2nd ed.). Duxbury.
- Rosner, B. (2015). *Fundamentals of Biostatistics* (8th ed.). Cengage Learning.
- Ross, S. M. (2019). *Introduction to Probability Models* (12th ed.). Academic Press.
- Rudin, W. (1976). *Principles of Mathematical Analysis* (3rd ed.). McGraw-Hill.
- Strang, G. (2016). *Introduction to Linear Algebra* (5th ed.). Wellesley-Cambridge Press.
- Wasserman, L. (2004). *All of Statistics: A Concise Course in Statistical Inference*. Springer.
