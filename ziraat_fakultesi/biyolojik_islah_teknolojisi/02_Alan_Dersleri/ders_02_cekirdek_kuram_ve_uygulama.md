[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Moleküler Markörler, QTL/GWAS ve Genomik Seleksiyon Uygulamaları

### *Biyolojik Islah Teknolojisi · Kademe 02 Ders ve Uygulama Modülü*

> *“Genom, ıslahçıya bir harita verir; ama hangi yolun verime çıktığını tarla denemeleri gösterir.”* — **Modern Islah İlkesi**

Bitki ve hayvan ıslahı son yirmi yılda tarihsel bir paradigma değişimi yaşamıştır. Binlerce yıl yalnızca gözlemlenebilir dış görünüme (**fenotipik seleksiyon**) dayanan ıslah, 1990’larda birkaç büyük etkili geni izleyen **Markör Destekli Seleksiyon (MAS)** aşamasından geçmiş ve günümüzde tüm genomdaki binlerce tek nükleotid polimorfizmini (SNP) eşzamanlı kullanan **Genomik Seleksiyon (GS)** dönemine ulaşmıştır. Bu dönüşümün arkasındaki temel bilimsel içgörü şudur: Verim, kuraklık toleransı veya süt verimi gibi ekonomik açıdan en kritik özelliklerin büyük bölümü **polijenik**tir; yani yüzlerce veya binlerce küçük etkili lokus tarafından kontrol edilir. Bu modül; klasik ıslah desenlerinden moleküler markörlere, **QTL/GWAS** haritalamasından **doğrusal karma model (GBLUP / rrBLUP)** uygulamalarına uzanan çekirdek kuramı ve çalışan bir Python simülasyon laboratuvarını kapsar.

---

## 1. Haftalık Çekirdek Müfredat Planı (14 Hafta)

Müfredat, klasik nicel genetik temellerini atmadan ileri makine öğrenmesi veya genomik modellemeye geçilmemesi üzerine yapılandırılmıştır; çünkü kötü tasarlanmış bir tarla denemesi (*garbage in*) ne kadar yoğun SNP verisiyle birleştirilirse birleştirilsin güvenilir ıslah değeri üretmez.

| Hafta | Alan | İşlenecek Çekirdek Konular | Uygulama Çıktısı |
| :---: | :--- | :--- | :--- |
| **1–2** | Klasik Islah Yöntemleri | Pedigri, bulk, geri melezleme, tek tohum dölü (SSD) | Geri melezleme planı |
| **3–4** | Melez Çeşit Islahı | Heterozis, kendileme hatları, genel/özel kombinasyon yeteneği | Dialel analiz tablosu |
| **5–6** | Deneme Desenleri | RCBD, alfa-lattice, çok lokasyonlu denemeler, ANOVA | R ile varyans analizi |
| **7–8** | Moleküler Markörler | SSR, SNP çipleri, KASP, genotipleme-dizileme (GBS) | Markör polimorfizm raporu |
| **9–10** | QTL Haritalama & GWAS | Bağlantı haritası, LOD skoru, popülasyon yapısı, karma model | GWAS Manhattan grafiği |
| **11–12** | Genomik Seleksiyon | GBLUP, rrBLUP, Bayes-B, tahmin doğruluğu | Python ile GBLUP modeli |
| **13–14** | G×E ve Stabilite | AMMI, GGE biplot, Eberhart-Russell stabilite analizi | Çok lokasyon stabilite raporu |

<!-- uaos:gorsel -->
![Yapay seçilim](../../../assets/lessons/selective_breeding.webp)

> **🔎 Kavram Odağı · Yapay seçilim** — Yapay seçilim, insanların bilinçli ve amaçlı olarak bir organizmanın belli özelliklerini seçmesi ve kontrollü olarak yetiştirmesi sürecini anlatan tanım. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Yapay_se%C3%A7ilim)
>
> *Görsel: Elembis · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mutation_and_selection_diagram_(2).svg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Yapı: Nicel Genetik, GWAS ve Genomik Seleksiyon (GBLUP)

### 2.1 Islahçının Temel Denklemi (Genetik Kazanç)
Her türlü modern teknolojinin — ister CRISPR, ister hızlandırılmış ıslah, ister genomik seleksiyon — ortak başarı ölçütü **birim yılda sağlanan genetik kazançtır ($\Delta G$)**:

$$\Delta G = \frac{i \cdot r \cdot \sigma_A}{L}$$

Burada $i$ seleksiyon şiddeti, $r$ gerçek ıslah değerini tahmin doğruluğu, $\sigma_A$ popülasyondaki eklemeli genetik standart sapma ve $L$ bir **döngü/kuşak süresidir (yıl)**. Genomik seleksiyonun devrimsel gücü, fide/genç dönemde seçim yaparak paydadaki $L$ süresini çarpıcı biçimde kısaltmasında yatar; doğruluk ($r$) fenotipik denemeye göre biraz daha düşük olsa bile $L$ yarıya veya üçte bire indiğinde **yıllık genetik kazanç katlanır**.

### 2.2 Doğrusal Karma Model ve GBLUP
Genomik ıslah değeri tahmini şu doğrusal karma modelle (**Linear Mixed Model**) yapılır:

$$\mathbf{y} = \mathbf{X}\boldsymbol{\beta} + \mathbf{Z}\mathbf{g} + \boldsymbol{\varepsilon}, \qquad \mathbf{g} \sim N(\mathbf{0}, \mathbf{G}\sigma^2_g), \quad \boldsymbol{\varepsilon} \sim N(\mathbf{0}, \mathbf{I}\sigma^2_e)$$

Burada $\mathbf{y}$ fenotip vektörü, $\boldsymbol{\beta}$ çevre/lokasyon/blok gibi sabit etkiler, $\mathbf{g}$ bireylerin rastgele genomik ıslah değerleri ve $\mathbf{G}$, SNP markörlerinden hesaplanan **genomik akrabalık matrisidir** (VanRaden, 2008). Bu matris, soyağacı kayıtlarındaki (*pedigree*) beklenen akrabalık yerine, mayoz sırasında gerçekten paylaşılan kromozom parçalarını (*realized relationship*) yakalar. Fenotipi henüz hiç ölçülmemiş fide aşamasındaki aday bitkilerin ıslah değeri (**GEBV**), yalnızca genotip profillerinden tahmin edilebilir.

### 2.3 GWAS ve Büyük $p$, Küçük $n$ ($p \gg n$) Problemi
Genom boyu ilişkilendirme çalışmalarında (**GWAS**) on binlerce veya milyonlarca SNP markörü ($p$), görece az sayıda bireyde ($n$) tek tek test edilir. Burada iki klasik istatistiksel tuzak vardır:
1. **Çoklu test yanlılığı:** $\alpha = 0.05$ eşiğiyle 50.000 SNP test edilirse şans eseri 2.500 yalancı pozitif sinyal çıkar; bu nedenle Bonferroni ($0.05/p$) veya FDR düzeltmesi zorunludur.
2. **Popülasyon yapısı ve akrabalık:** İklimsel veya tarihsel kökeni farklı iki alt popülasyon aynı denemeye konduğunda, gerçek özellikten bağımsız her markör yalancı korelasyon verir. Bu sorunu önlemek için GWAS karma modeline **Q (temel bileşen/köken matrisi) + K (akrabalık matrisi)** düzeltmesi eklenir.

```mermaid
flowchart LR
    TRN["Eğitim Popülasyonu\n(Genotip + Fenotip)"] --> MOD["GBLUP / Bayes Modeli"]
    CAND["Aday Popülasyon\n(Yalnızca Genotip)"] --> MOD
    MOD --> GEBV["Genomik Islah Değeri\n(GEBV)"]
    GEBV --> SEL["Erken Seleksiyon &\nMelezleme"]
```

---

## 3. Laboratuvar: Python ile Ridge Regresyon Tabanlı Genomik Tahmin (rrBLUP)

Aşağıdaki betik sentetik SNP verisinde markör etkilerini **ridge regresyon** ($L_2$ cezalı en küçük kareler — matematiksel olarak GBLUP ile eşdeğerdir) ile tahmin eder ve eğitim aşamasında hiç görülmemiş test popülasyonundaki tahmin doğruluğunu ($r(\text{GEBV}, \mathbf{g}_{\text{gerçek}})$) ölçer:

```python
import numpy as np

rng = np.random.default_rng(2026)
n_birey, n_snp = 300, 1000
X = rng.integers(0, 3, size=(n_birey, n_snp)).astype(float)   # 0/1/2 genotip kodlaması
X -= X.mean(axis=0)
gercek_etki = np.zeros(n_snp)
gercek_etki[rng.choice(n_snp, 40, replace=False)] = rng.normal(0, 0.5, 40)  # 40 QTL
g = X @ gercek_etki
y = g + rng.normal(0, g.std() * 1.0, n_birey)                  # h² ≈ 0.5

egitim, test = slice(0, 240), slice(240, None)
lam = n_snp * 1.0                                              # σ²e/σ²β oranı
A = X[egitim].T @ X[egitim] + lam * np.eye(n_snp)
beta = np.linalg.solve(A, X[egitim].T @ (y[egitim] - y[egitim].mean()))
gebv = X[test] @ beta
dogruluk = np.corrcoef(gebv, g[test])[0, 1]
print(f"Genomik tahmin doğruluğu r(GEBV, gerçek G) = {dogruluk:.3f}")
```

**Kodun İncelenmesi ve Adım Adım Yorumlanması:**
- **Satır 4–6 (`X`):** Her SNP lokusunda bireyin taşıdığı alternatif allel sayısı `0` (aa), `1` (Aa), `2` (AA) olarak kodlanır ve sütun ortalamaları çıkarılarak merkezlenir. Burada $n_{\text{birey}} = 300 < n_{\text{snp}} = 1000$ olduğu için klasik en küçük kareler matrisi $\mathbf{X}^\top \mathbf{X}$ tekildir (tersi alınamaz!).
- **Satır 7–10 (`g` ve `y`):** Gerçek genetik mimari 40 nedensel QTL’e atanır; gözlemlenen fenotip `y`, genetik değer `g` üzerine aynı standart sapmada çevresel gürültü eklenerek üretilir (dar anlamlı kalıtım derecesi $h^2 \approx 0.5$).
- **Satır 13–15 (`lam` ve `np.linalg.solve`):** $\lambda \mathbf{I}$ cezası eklemek matrisi pozitif tanımlı ve tersinir kılar; bu parametre istatistiksel olarak $\sigma^2_e / \sigma^2_\beta$ oranına karşılık gelir ve tüm markörlerin küçük-eşit varyanstan geldiği (*infinitesimal*) varsayımını uygular.
- **Uygulamalı Laboratuvar Görevi:** `n_birey` değerini 150 ve 600 olarak değiştirip, ardından kalıtım derecesini `h² ≈ 0.2` (yüksek çevresel gürültü) ve `h² ≈ 0.8` yaparak tahmin doğruluğunun ($r$) nasıl sıçradığını veya çöktüğünü gözlemleyiniz.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Genomik Seleksiyon Tarla Denemelerini Gereksiz Kılar” Yanılgısı:** Eğitim popülasyonu yıllar içinde güncellenmezse rekombinasyon yüzünden markör–QTL bağlantı dengesizliği (LD) bozulur ve tahmin doğruluğu hızla düşer. Yüksek kaliteli fenotip hâlâ sistemin yakıtıdır.
2. **“Eğitim Kümesi Üzerindeki $R^2$ Doğruluğu Gösterir” Hatası:** $p \gg n$ rejiminde model eğitim verisini aşırı öğrenebilir (*overfitting*); gerçek başarı yalnızca **çapraz doğrulama** veya bağımsız gelecek kuşak test kümesiyle ölçülür.
3. **“Kalıtım Derecesi ($h^2$) Sabit Bir Biyolojik Katsayıdır” Yanılgısı:** $h^2$, yalnızca o popülasyon ve **o çevre koşulları** için geçerli bir varyans oranıdır; homojen serada $0.8$ çıkan bir özellik, heterojen kurak tarlada $0.2$’ye düşebilir.
4. **“Tek Bir Büyük Etkili QTL Verimi Çözmeye Yeter” İnanışı:** Hastalık direnci gibi oligogenik özelliklerde MAS harikadır; ancak tane verimi veya kuraklık toleransı yüzlerce küçük etkili lokusun orkestrasyonuna bağlı olduğu için GBLUP / Bayes yöntemleri çok daha üstündür.

---

## 5. Öz Değerlendirme Soruları

1. Islahçının genetik kazanç denkleminde ($\Delta G = i \cdot r \cdot \sigma_A / L$), genomik seleksiyonun doğruluk ($r$) fenotipten biraz düşük olsa bile yıllık kazancı nasıl artırdığını açıklayınız.
   *İpucu: Kuşak süresinin ($L$) kısalmasının paydaya etkisini sayısal bir örnekle gösterin.*
2. Yukarıdaki Python kodunda `lam = 0` yapılırsa doğrusal denklem sistemi `np.linalg.solve` neden başarısız olur veya aşırı anlamsız tahmin üretir?
   *İpucu: $n_{\text{egitim}} = 240 < n_{\text{snp}} = 1000$ durumunda $\mathbf{X}^\top \mathbf{X}$ matrisinin rankı ve tekilliğini açıklayın.*
3. GWAS analizinde **Q + K (popülasyon yapısı + akrabalık)** düzeltmesi yapılmadığında ortaya çıkan temel istatistiksel hata türü nedir?
   *İpucu: İlişkisiz markörlerde yalancı pozitif pik oluşumu (confounding) üzerinden yorumlayın.*
4. Bir özellik *400 küçük etkili lokus* yerine *2 çok büyük etkili lokus* tarafından kontrol ediliyorsa **rrBLUP** ile **Bayes-B** modellerinden hangisinin daha yüksek tahmin doğruluğu vermesi beklenir ve neden?
   *İpucu: Tüm markörlere eşit varyans büzüşmesi uygulayan ridge varsayımını seçici varyans dağılımıyla kıyaslayın.*
5. Bir eğitim popülasyonundaki yüksek kaliteli çok lokasyonlu fenotip verisinin **G×E (genotip × çevre)** etkileşimi açısından önemini açıklayınız.
   *İpucu: Bir çevrede birinci gelen hattın kurak başka bir lokasyonda sıralama değiştirebileceğini (rank reversal) vurgulayın.*

---

## Kaynakça

- Bernardo, R. (2020). *Essentials of Plant Breeding* (3. baskı). Stemma Press.
- Lynch, M. & Walsh, B. (1998). *Genetics and Analysis of Quantitative Traits*. Sinauer Associates.
- Meuwissen, T. H. E., Hayes, B. J. & Goddard, M. E. (2001). Prediction of total genetic value using genome-wide dense marker maps. *Genetics*, 157(4), 1819–1829.
- VanRaden, P. M. (2008). Efficient methods to compute genomic predictions. *Journal of Dairy Science*, 91(11), 4414–4423.
- Yu, J. et al. (2006). A unified mixed-model method for association mapping that accounts for multiple levels of relatedness. *Nature Genetics*, 38(2), 203–208.
