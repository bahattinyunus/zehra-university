[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Finans Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Finans Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Piyasalar belirsizliği asla yok etmez; finans mühendisliği belirsizliği stokastik matematikle fiyatlar, böler, aktarır ve yönetilebilir riske dönüştürür.” — **Finansal Matematik İlkesi***

Bu modül, **Finans Mühendisliği** disiplinini ayakta tutan temel aksiyomları, paranın zaman değeri ve **arbitrajsızlık (no-arbitrage)** ilkesini, risk–getiri ödünleşimini (Markowitz ortalama–varyans portföy kuramı ve CAPM), türev ürün fiyatlaması (**Black–Scholes–Merton** modeli ve risk-nötr değerleme), ayrıca modern risk ölçümü (**VaR / Expected Shortfall**) kavramlarını bütüncül olarak tanıtır. Kademe 02–04 arasındaki stokastik analiz, sabit getirili menkul kıymetler, türev piyasaları, algoritmik işlem ve sayısal Monte Carlo yöntemleri dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Disiplinin Temelleri

Finans mühendisliği; **olasılık teorisi, stokastik kalkülüs, optimizasyon ve hesaplamalı yöntemlerin** finansal varlık fiyatlama ve risk yönetimine sistematik uygulanmasıdır. Üç temel aksiyom tüm kuramın temel taşıdır:

1. **Paranın Zaman Değeri Aksiyomu:** Bugünkü 1 birim nakit, aynı riskteki gelecekteki 1 birim nakitten her zaman daha değerlidir; çünkü yatırım getirisi ve fırsat maliyeti vardır. Sürekli bileşik iskonto faktörü $e^{-rT}$, tüm bugünkü değer hesaplarının çekirdeğidir.
2. **Arbitrajsızlık Aksiyomu (Law of One Price):** Etkin ve sürtünmesiz bir piyasada sıfır ilk yatırımla sıfır risk altında kesin pozitif kâr (**bedava öğle yemeği / arbitraj**) sürdürülemez. Aynı gelecekteki nakit akışını üreten iki portföyün bugünkü fiyatları mutlaka eşit olmalıdır. Türev fiyatlaması *tahminle değil, replikasyon (kopyalama) portföyüyle* yapılır!
3. **Model Riski ve Şişman Kuyruklar (Fat Tails) Farkındalığı Aksiyomu:** Normal dağılım varsayımı sakin piyasalarda kullanışlıdır; ancak gerçek finansal krizlerde aşırı düşüşler Gauss eğrisinin öngördüğünden çok daha sık gerçekleşir (*leptokurtosis* ve volatilite kümelenmesi). Her model sınırlılıklarıyla birlikte stres testinden geçirilmelidir.

<!-- uaos:gorsel -->
![Black-Scholes modeli](../../../assets/lessons/blackscholes_model.webp)

> **🔎 Kavram Odağı · Black-Scholes modeli** — Black-Scholes modeli, finansal matematikte bir opsiyon fiyatlama modelidir. İsmini, bu modeli 1973 yılında yayınlayan Fischer Black ve Myron Scholes'tan almıştır. Bu opsiyon modelinin sonucunda, halen opsiyon fiyatlamada piyasa katılımcılarınca yoğun olarak kullanılmakta olan Black-Scholes formülü elde edilmiştir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Black-Scholes_modeli)
>
> *Görsel: Roberto Croce · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Stockpricesimulation.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Stokastik Dinamikler, Portföy Kuramı ve Türev Fiyatlama Denklemleri

### Geometrik Brown Hareketi (GBM) ve Risk-Nötr Fiyatlama
Bir hisse senedi fiyatının ($S_t$) sürekli zamanda izlediği standart stokastik diferansiyel denklem (SDE):

$$dS_t = \mu S_t\,dt + \sigma S_t\,dW_t$$

Burada $\mu$ beklenen getiri oranı, $\sigma$ volatilite ve $W_t$ standart Brown hareketidir (Wiener süreci). Arbitrajsızlık altında temettü ödemeyen bir dayanak varlık için Avrupa tipi **alım (call) opsiyonu** fiyatı ($C_0$), **Black–Scholes** formülüyle kapalı biçimde bulunur:

$$C_0 = S_0 N(d_1) - K e^{-rT} N(d_2)$$

$$d_1 = \frac{\ln(S_0/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}, \qquad d_2 = d_1 - \sigma\sqrt{T}$$

Dikkat çekici sonuç şudur: **Beklenen getiri ($\mu$) formülde yer almaz!** Fiyatı belirleyen temel belirsizlik parametresi volatilitedir ($\sigma$).

### Alım–Satım Paritesi (Put–Call Parity)
Aynı kullanım fiyatı ($K$) ve vadeye ($T$) sahip Avrupa tipi alım ($C$) ve satım ($P$) opsiyonları arasında modelden bağımsız bir arbitrajsızlık bağıntısı vardır:

$$C_0 - P_0 = S_0 - K e^{-rT}$$

### Portföy Riski, Sharpe Oranı ve Risk Metrikleri Karşılaştırma Tablosu

| Kavram / Metrik | Formül / Tanım | Kullanım Amacı | Başlıca Kısıtı |
| :--- | :--- | :--- | :--- |
| **Portföy Varyansı (2 varlık)** | $\sigma_p^2 = w_1^2\sigma_1^2 + w_2^2\sigma_2^2 + 2w_1w_2\rho\sigma_1\sigma_2$ | Çeşitlendirme etkisini nicelleme | Doğrusal korelasyon ($\rho$) krizde 1'e kayar |
| **CAPM Beklenen Getiri** | $E[R_i] = R_f + \beta_i (E[R_m] - R_f)$ | Sistematik risk fiyatlama | Tek faktörlü varsayım |
| **Sharpe Oranı** | $(R_p - R_f) / \sigma_p$ | Birim toplam risk başına ek getiri | Çarpık dağılımları eksik cezalandırır |
| **Riske Maruz Değer (VaR)** | $\Pr(\text{Kayıp} > \mathrm{VaR}_\alpha) = 1 - \alpha$ | Banka/fon sermaye yeterliliği (Basel) | Eşik *ötesindeki* felaket büyüklüğünü gizler |
| **Koşullu VaR (ES / CVaR)** | $E[\text{Kayıp} \mid \text{Kayıp} > \mathrm{VaR}_\alpha]$ | Kuyruk riskinin beklenen ortalaması | Alt-toplanır (*coherent*) ve daha güvenlidir |

---

## 3. Kavramsal Finans Mühendisliği Modelleme ve Risk Akışı

```mermaid
flowchart LR
    A["Piyasa Verisi & Nakit Akışı Tanımı"] --> B["Stokastik Model & Kalibrasyon (Volatilite)"]
    B --> C["Fiyatlama (Kapalı Form / Monte Carlo / Ağaç)"]
    C --> D["Hedging (Yunan Harfleri: Delta / Gamma / Vega)"]
    D --> E["Risk Ölçümü (VaR / ES) & Stres Testi"]
    E -->|"Geri Test (Backtest) & Model Validasyonu"| A
```

---

## 4. Adım Adım Uygulamalı Örnek: Forward Fiyatı, Put–Call Paritesi ve Portföy Riski

**Senaryo:** Temettü ödemeyen bir hisse senedinin bugünkü fiyatı **$S_0 = 100\text{ TL}$**, sürekli bileşik risksiz faiz oranı **$r = 0,10$ (%10)** ve vade **$T = 1\text{ yıl}$**'dır. Piyasada kullanım fiyatı **$K = 100\text{ TL}$** olan Avrupa tipi call opsiyonunun fiyatı **$C_0 = 14,00\text{ TL}$** ve put opsiyonunun fiyatı **$P_0 = 6,00\text{ TL}$** olarak kote edilmektedir. (Buna ek olarak portföy yöneticisi $\sigma_1 = 0,20$, $\sigma_2 = 0,20$ ve $\rho = -0,50$ korelasyonlu iki varlıktan eşit ağırlıklı ($w_1 = w_2 = 0,5$) bir portföy kurmaktadır.)

1. **Adım 1 — Put–Call Paritesi ile Arbitraj Testi:**
   - İskontolu kullanım fiyatı:
     $$K e^{-rT} = 100 \times e^{-0,10 \times 1} \approx 100 \times 0,90484 = \mathbf{90,48\text{ TL}}$$
   - Paritenin gerektirdiği $C_0 - P_0$ farkı:
     $$S_0 - K e^{-rT} = 100 - 90,48 = \mathbf{9,52\text{ TL}}$$
   - Piyasadaki gözlemlenen fark:
     $$C_0 - P_0 = 14,00 - 6,00 = \mathbf{8,00\text{ TL}}$$
2. **Adım 2 — Arbitraj Stratejisi ve Risksiz Kâr:**
   $8,00 < 9,52$ olduğundan **call görece ucuz, put+hisse ise görece pahalıdır!** Arbitrajcı bugün ($t = 0$):
   - 1 **Call satın alır** (-14,00 TL), 1 **Put satar** (+6,00 TL), 1 **Hisse açığa satar** (+100,00 TL).
   - Net başlangıç nakit girişi: $+100 + 6 - 14 = \mathbf{+92,00\text{ TL}}$.
   - Bu $92,00\text{ TL}$ risksiz %10 faize yatırıldığında $t = 1$ vadesinde $92,00 \times e^{0,10} \approx \mathbf{101,68\text{ TL}}$ olur.
   - Vade sonunda ($S_1$ kaç olursa olsun!) call+put pozisyonu hisseyi tam **$K = 100,00\text{ TL}$**'ye alıp açık pozisyonu kapatır.
   - Kesin, risksiz **arbitraj kârı:** $101,68 - 100,00 = \mathbf{1,68\text{ TL}}$ (işlem maliyeti hariç)!
3. **Adım 3 — Eşit Ağırlıklı Portföyde Çeşitlendirme Etkisi:**
   $$\sigma_p^2 = (0,5)^2(0,20)^2 + (0,5)^2(0,20)^2 + 2(0,5)(0,5)(-0,50)(0,20)(0,20) = 0,01 + 0,01 - 0,01 = 0,01$$
   $$\sigma_p = \sqrt{0,01} = \mathbf{0,10\ (\%10)}$$
   Her iki varlık %20 volatil iken negatif korelasyon ($\rho = -0,50$) sayesinde portföy volatilitesi **yarıya (%10)** inmiştir!

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Black–Scholes formülü gerçek hayattaki her opsiyonu hatasız fiyatlar.”** *Eleştiri:* Model sabit volatilite, sürekli işlem ve sıfır işlem maliyeti varsayar. Gerçek opsiyon piyasalarında gözlemlenen **volatilite gülümsemesi (volatility smile/skew)**, piyasanın kuyruk riski ve sıçramaları fiyatladığını kanıtlar.
- **Yanılgı 2: “%99 VaR = 10 milyon TL demek, en kötü durumda bile en fazla 10 milyon TL kaybedeceğiz demektir.”** *Eleştiri:* Tam tersi! VaR yalnızca **eşiği** söyler; geriye kalan %1'lik felaket senaryosunda kayıp 15 milyon da 100 milyon da olabilir. Bu yüzden modern düzenlemeler (FRTB) VaR'dan **Expected Shortfall (ES)** ölçütüne geçmiştir.
- **Yanılgı 3: “Türev ürünler yalnızca spekülatif kumar araçlarıdır.”** *Eleştiri:* Havayollarının jet yakıtı fiyatını sabitlemesi, ihracatçıların döviz kurunu hedge etmesi veya çiftçilerin hasat fiyatını kilitlemesi reel ekonomiyi şoklardan koruyan temel mühendislik uygulamalarıdır.
- **Yanılgı 4: “Tarihsel korelasyon sabit kalır; çeşitlendirme krizde de aynı ölçüde korur.”** *Eleştiri:* Sistemik likidite krizlerinde birçok riskli varlığın korelasyonu aniden **+1'e doğru sıçrar**; bu nedenle stres testi ve kuyruk hedge'i zorunludur.

---

## 6. Öz Değerlendirme Soruları

1. **Put–call paritesine göre $S_0 = 50\text{ TL}$, $K = 50\text{ TL}$, $r = 0,08$, $T = 1\text{ yıl}$ ve $C_0 = 6,50\text{ TL}$ ise arbitrajsız Avrupa tipi put opsiyonu fiyatı ($P_0$) yaklaşık kaç TL olmalıdır?** *(İpucu: $e^{-0,08} \approx 0,9231$.)*
2. **Black–Scholes opsiyon fiyatlama formülünde dayanak varlığın beklenen getirisi ($\mu$) neden yer almaz?** *(İpucu: Replikasyon portföyü ve risk-nötr değerleme.)*
3. **Volatilitesi eşit (%25) iki hisse senedinden eşit ağırlıklı portföy kurulduğunda korelasyon $\rho = +1$, $\rho = 0$ ve $\rho = -1$ durumlarında portföy volatilitesi ne olur?** *(İpucu: İki varlıklı varyans formülünü uygulayın.)*
4. **VaR ile Expected Shortfall (ES/CVaR) arasındaki matematiksel ve risk yönetimi farkını bir kriz senaryosu üzerinden açıklayın.** *(İpucu: Yüzdelik eşik vs. eşik ötesi koşullu ortalama.)*
5. **“Finansal modellerde normal dağılım (ince kuyruk) varsayımı 2008 gibi sistemik krizlerde neden tehlikeli olur?”** *(İpucu: Şişman kuyruklar ve aşırı olayların olasılığını hafife alma.)*

---

## Kaynakça

- **J. C. Hull** — *Options, Futures, and Other Derivatives*: Türev fiyatlama ve risk yönetiminin evrensel klasiği.
- **S. E. Shreve** — *Stochastic Calculus for Finance I & II*: Risk-nötr değerleme ve Itô kalkülüsü.
- **P. Glasserman** — *Monte Carlo Methods in Financial Engineering*: Sayısal finans ve simülasyon yöntemleri.
- **A. J. McNeil, R. Frey & P. Embrechts** — *Quantitative Risk Management*: VaR, ES ve kuyruk riski.
- **Z. Bodie, A. Kane & A. J. Marcus** — *Investments*: Portföy kuramı, CAPM ve Sharpe oranı.
