[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Ekonometri: Temel Aksiyomlar ve Kuramsal Giriş
### *Ekonometri · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Ekonometri** disiplinini iktisat kuramı, matematiksel istatistik ve gözlemsel verinin disiplinli birleşimi olarak temellendiren aksiyomları tanıtır. Doğrudan kontrollü deneyin çoğu zaman imkânsız olduğu sosyal bilimlerde ekonometri, "değişkenlerin birlikte hareket etmesi" ile "birinin diğerine neden olması" arasındaki uçurumu kapatmaya çalışır. Kademe 02–04 arasındaki tüm panel veri, zaman serisi, araç değişken ve mikroekonometri dersleri bu zemin üzerinde yükselir.

---

## 1. Epistemik Çekirdek İlkeler

- **Nedensel Çıkarım Disiplini:** Yüksek $R^2$ veya güçlü korelasyon tek başına politika önerisi üretmez. Ekonometrik tasarımın asıl sorusu **tanımlama (*identification*)** stratejisidir: koşullu ortalama ile gerçek nedensel etki hangi varsayımlar altında özdeştir?
- **Veri Üretim Süreci (DGP) ve Teşvikler:** Gözlemlenen veriyi üreten ekonomik aktörler, seçimleriyle veri kümesine içsellik (*endogeneity*) taşır. Model kurmadan önce aktörlerin teşvik ve kısıtları anlaşılmalıdır.
- **Tahmin ve Belirsizlik Dürüstlüğü:** Nokta tahmini tek başına eksiktir; standart hata, güven aralığı, varsayım ihlali tanı testleri ve duyarlılık analizleri sonucun ayrılmaz parçasıdır.
- **Ekonomik ve İstatistiksel Anlamlılık Ayrımı:** Çok büyük örneklemlerde iktisaden önemsiz etkiler bile "istatistiksel olarak anlamlı" ($p < 0.05$) çıkabilir. Etkilerin büyüklüğü ve fırsat maliyeti (örneğin NPV veya reel getiri) mutlaka yorumlanmalıdır.

<!-- uaos:gorsel -->
![Regresyon analizi](../../../assets/lessons/regression_analysis.webp)

> **🔎 Kavram Odağı · Regresyon analizi** — Regresyon analizi, iki ya da daha çok nicel değişken arasındaki ilişkiyi ölçmek için kullanılan analiz metodudur. Eğer tek bir değişken kullanılarak analiz yapılıyorsa buna tek değişkenli regresyon, birden çok değişken kullanılıyorsa çok değişkenli regresyon analizi olarak isimlendirilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Regresyon_analizi)
>
> *Görsel: Amatulic at English Wikipedia (same as Anachronist on Wikimedia) · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Normdist_regression.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Doğrusal Regresyon (OLS) ve Gauss-Markov Koşulları
Temel kesit veri ekonometrik modeli hata terimi $\varepsilon_i$ üzerinden tanımlanır:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

Sıradan En Küçük Kareler (OLS) tahmincisi hata kareleri toplamını ($\sum \hat{\varepsilon}_i^2$) en küçükler. **Gauss-Markov Teoremi**'ne göre parametrelerde doğrusallık, rastgele örnekleme, tam çoklu doğrusal bağlantının olmaması, **sıfır koşullu ortalama** ($\mathbb{E}[\varepsilon \mid X] = 0$) ve **sabit varyans (*homoskedasticity*)** ($\mathrm{Var}(\varepsilon \mid X) = \sigma^2$) altında OLS, *En İyi Doğrusal Sapmasız Tahminci* (**BLUE**) olur.

### Dışlanan Değişken Sapması (Omitted Variable Bias — OVB)
Gerçek model $y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + u$ iken $x_2$ modelden dışlanırsa tahmin edilen $\tilde{\beta}_1$ sapmalı olur:

$$\mathbb{E}[\tilde{\beta}_1] = \beta_1 + \beta_2 \cdot \frac{\mathrm{Cov}(x_1, x_2)}{\mathrm{Var}(x_1)}$$

Bu eşitlik, ekonometrinin en pratik tanı pusulasıdır: dışlanan değişken hem $y$'yi etkiliyorsa ($\beta_2 \neq 0$) hem de $x_1$ ile ilişkiliyse ($\mathrm{Cov} \neq 0$) nedensel yorum çöker.

### Paranın Zaman Değeri ve Reel/Nominal Ekonometri
Zaman serisi ve finansal ekonometride seriler **NPV** indirgeme mantığı ve **Fisher denklemi** ışığında reel hâle getirilmeden modellendiğinde sahte ilişki (*spurious correlation*) riski doğar:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}, \qquad 1 + i = (1 + r)(1 + \pi^e)$$

### Temel Tanımlama Stratejileri Karşılaştırması

| Yöntem | Ana Varsayım | Ne Zaman Tercih Edilir? |
| :--- | :--- | :--- |
| **Çoklu OLS** | Seçim gözlemlenebilir değişkenlerdedir ($\mathbb{E}[\varepsilon \mid X]=0$) | İyi kontrol değişkenlerine sahip kesit verilerde |
| **Araç Değişken (IV / 2SLS)** | Geçerli araç: ilgililik ($\mathrm{Cov}(Z,X)\neq 0$) ve dışlama ($\mathrm{Cov}(Z,u)=0$) | İçsellik, ölçüm hatası veya eşzamanlılık varsa |
| **Farkların Farkı (DiD)** | Paralel eğilimler (*parallel trends*) varsayımı | Politika/şok öncesi-sonrası panel veride |
| **Sabit Etkiler (FE)** | Gözlenmeyen heterojenlik zamanla sabittir | Birey/ülke/firma bazlı boylamsal verilerde |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Ekonomik / Nedensel Soru"] --> B["DGP & Tanımlama Stratejisi"]
    B --> C["OLS / IV / DiD Tahmini"]
    C --> D["Tanı Testleri: Dirençli SE & Varsayım"]
    D --> E["Ekonomik Etki & Politika Yorumu"]
    E -->|"Dış Geçerlilik Testi"| A
```

---

## 4. Adım Adım Çalışılmış Örnek: OLS Hesabı ve Dışlanan Değişken Analizi

Küçük bir örneklemde $n = 4$ gözlem için haftalık reklam harcaması ($x$, bin TL) ve satış ($y$, bin TL) değerleri sırasıyla $(1, 5), (2, 8), (3, 9), (4, 14)$ olsun.

1. **Ortalamalar:** $\bar{x} = (1+2+3+4)/4 = 2.5$ ve $\bar{y} = (5+8+9+14)/4 = 9.0$.
2. **Sapmalar ve Çarpımlar:**
   - $(x_i - \bar{x})$: $-1.5,\; -0.5,\; +0.5,\; +1.5 \implies \sum(x_i-\bar{x})^2 = 2.25+0.25+0.25+2.25 = 5.0$
   - $(y_i - \bar{y})$: $-4,\; -1,\; 0,\; +5$
   - $\sum(x_i-\bar{x})(y_i-\bar{y}) = (-1.5)(-4) + (-0.5)(-1) + (0.5)(0) + (1.5)(5) = 6 + 0.5 + 0 + 7.5 = 14.0$
3. **OLS Eğim ve Sabit Tahmini:**
   $$\hat{\beta}_1 = \frac{14.0}{5.0} = 2.8, \qquad \hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x} = 9.0 - 2.8(2.5) = 2.0$$
   Model: $\hat{y}_i = 2.0 + 2.8 x_i$.
4. **Uyum İyiliği ($R^2$):** Toplam kareler $\mathrm{SST} = 16 + 1 + 0 + 25 = 42.0$. Tahmin değerleri $\hat{y} = (4.8, 7.6, 10.4, 13.2)$, artıklar $\hat{\varepsilon} = (0.2, 0.4, -1.4, 0.8)$, $\mathrm{SSR} = 0.04+0.16+1.96+0.64 = 2.80$. Dolayısıyla:
   $$R^2 = 1 - \frac{\mathrm{SSR}}{\mathrm{SST}} = 1 - \frac{2.80}{42.0} \approx 0.933$$
5. **Eleştirel OVB Yorumu:** `2.8` katsayısı yüksek bir uyum gösterse de, firmalar reklamı tam da *bayram veya sezon dönemlerinde* ($x_2$) artırıyorsa ($\beta_2 > 0$ ve $\mathrm{Cov}(x_1, x_2) > 0$), $\hat{\beta}_1 = 2.8$ yukarı yönlü sapmalıdır. Dolayısıyla nedensel yorum için sezonluk kontrol değişkenleri modele eklenmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Yüksek $R^2$ iyi bir nedensel model demektir":** Yanılgıdır. Zaman serilerinde ortak bir trende sahip ilgisiz iki değişken `0.98` düzeyinde $R^2$ üretebilir (*spurious regression*). Öte yandan kesit mikro verilerde iyi tanımlanmış bir politika etkisinin $R^2$ değeri `0.08` olabilir.
- **"Değişen varyans (*heteroskedasticity*) katsayı tahminlerini sapmalı yapar":** Hayır. $\mathbb{E}[\varepsilon \mid X] = 0$ korunduğu sürece katsayılar sapmasız kalır; ancak klasik standart hatalar, $t$ ve $F$ testleri geçersizleşir. Çözüm genellikle *dirençli (White/HC)* standart hatalar kullanmaktır.
- **"İstatistiksel olarak anlamsız ($p > 0.05$) sonuç 'etki yoktur' demektir":** Düşük istatistiksel güç veya küçük örneklem nedeniyle gerçek bir etki gözden kaçmış olabilir. Güven aralığının genişliği her zaman incelenmelidir.
- **"Veri kümesine her olası kontrol değişkenini eklemek güvenlidir":** Hayır. Müdahale değişkeninden *sonra* etkilenen bir **kötü kontrol (*bad control*)** veya çarpıştırıcı (*collider*) değişkeni modele sokmak, yeni bir seçim sapması yaratır.

---

## 6. Öz Değerlendirme Soruları

1. **OLS'de artıkların toplamı $\sum \hat{\varepsilon}_i$ sabit terimli modelde neden her zaman sıfıra eşittir?** *(İpucu: $\hat{\beta}_0$'a göre birinci derece optimizasyon koşulunu yazın.)*
2. **Dışlanan bir değişken $y$ ile pozitif ($\beta_2 > 0$), ancak $x_1$ ile negatif ilişkiliyse $\tilde{\beta}_1$ ne yönde sapar?** *(İpucu: OVB formülündeki çarpımın işaretini kontrol edin.)*
3. **Ekonometride araç değişken (*instrumental variable*) olarak önerilen bir değişkenin "dışlama kısıtı" neden doğrudan veriyle kesin olarak test edilemez?** *(İpucu: Gözlenemeyen popülasyon hata terimi $u$ ile kovaryans meselesini düşünün.)*
4. **Durağan olmayan iki enflasyon/para arzı serisinin düzey değerleriyle OLS kurmanın temel tehlikesi nedir?** *(İpucu: Sahte regresyon, birim kök ve eşbütünleşme kavramlarına değinin.)*
5. **Örnek problemdeki reklam verisine `x_1` için dolar bazında yeni bir birim dönüşümü (1000 TL yerine 1 TL) uygulanırsa $\hat{\beta}_1$ ve $R^2$ nasıl değişir?** *(İpucu: Birim değişiminin eğim ölçeğine etkisini ve $R^2$'nin birimsiz yapısını karşılaştırın.)*

---

## Kaynakça

- **J. M. Wooldridge** — *Introductory Econometrics: A Modern Approach* (Cengage): Uygulamalı ekonometrinin temel kanonu.
- **J. D. Angrist & J.-S. Pischke** — *Mostly Harmless Econometrics* (Princeton University Press): Nedensel çıkarım, IV ve DiD rehberi.
- **W. H. Greene** — *Econometric Analysis* (Pearson): Matris gösterimli ileri ekonometrik teori.
- **B. H. Hansen** — *Econometrics* (Princeton University Press): Modern asimptotik kuram ve dirençli çıkarım.
- **G. N. Mankiw** — *Principles of Economics* (Cengage): İktisadi model ve teşvik temelleri.
