[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Biyoistatistik: Çekirdek Kuram ve Uygulama
### *Biyoistatistik · Kademe 02 Ders ve Uygulama Modülü*

> *“Matematik, doğanın yazıldığı evrensel dildir; kesinlik onun grameridir.” — **Galileo Galilei***

Aksiyomatik ispat, lineer cebir, olasılık, istatistiksel çıkarım, stokastik modelleme ve sayısal hesaplamayı bütünleştirir. Bu modül, **Biyoistatistik** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Biyoistatistik, biyolojik ve klinik verideki doğal değişkenliği matematiksel olasılık kuramıyla modelleyerek belirsizlik altında güvenilir bilimsel çıkarım yapılmasını sağlar. Ronald Fisher'ın deney tasarımı ilkeleri, Jerzy Neyman ve Egon Pearson'ın hipotez testi çerçevesi ile Thomas Bayes'in koşullu olasılık güncelleme yaklaşımı disiplinin üç tarihsel direğini oluşturur. Tıp ve yaşam bilimlerinde tanı testlerinin başarısını yalnızca duyarlılık ve özgüllükle ölçmek, toplum içindeki gerçek hastalık sıklığı (prevalans) ihmal edildiğinde ağır karar hatalarına yol açar.

Kademe 02 çekirdek kuram ve uygulama dersi, soyut olasılık teoremlerini doğrudan klinik karar desteğine çevirir. Öğrenciler, Bayes teoremi aracılığıyla tarama ve tanı ortamlarındaki pozitif öngörü değerini (PPV) hesaplamayı, yanlış pozitif maliyetlerini değerlendirmeyi ve istatistiksel güçle örneklem büyüklüğünü dengelemeyi öğrenir.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Mantık, Kümeler ve İspat Teknikleri | Tümevarım, bağıntılar, sayılabilirlik ve temel cebir | İspat portföyü |
| 3–4 | Analiz ve Lineer Cebir | Limit, süreklilik, vektör uzayları, özdeğer ve SVD | Matris ayrışım uygulaması |
| 5–6 | Olasılık ve Rastgele Değişkenler | Koşullu olasılık, dağılım aileleri, moment üreten fonksiyonlar | Monte Carlo simülasyonu |
| 7–8 | İstatistiksel Çıkarım | MLE, yöntemler, hipotez testleri, güven aralıkları, ANOVA | Hipotez ve etki analizi raporu |
| 9–10 | Regresyon ve Çok Değişkenli Analiz | OLS, GLM, temel bileşenler (PCA) ve düzenlileştirme | Tahminleme ve tanı grafikleri |
| 11–12 | Stokastik Süreçler ve Zaman Serileri | Markov zincirleri, Poisson, ARIMA ve sağkalım analizi | Zaman serisi / risk modeli |
| 13–14 | Optimizasyon ve Sayısal Yöntemler | Dışbükey analiz, Newton-Raphson, gradyan inişi ve hesaplama | Tekrarlanabilir R/Python raporu |

<!-- uaos:gorsel -->
![Kaplan–Meier estimator](../../../assets/lessons/kaplanmeier_estimator.webp)

> **🔎 Kavram Odağı · Kaplan–Meier estimator** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Kaplan%E2%80%93Meier_estimator)
>
> *Görsel: Bpmcneilly · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kaplan-Meier_Plot.svg)*
<!-- /uaos:gorsel -->

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Problem Tanımı & Aksiyom"] --> B["Matematiksel / Olasılıksal Model"]
    B --> C["Teorem / İspat veya Kestirim"]
    C --> D["Sayısal Simülasyon & Veri Testi"]
    D --> E["Duyarlılık & Varsayım Kontrolü"]
    E -->|"Model İyileştirme"| B
```

---

## 3. Çalıştırılabilir Python Laboratuvarı: Merkezi Limit Teoremi ve Güven Aralığı Simülasyonu

```python
import random, math

def simulate_clt(n_samples: int = 2000, sample_size: int = 40) -> tuple[float, float]:
    random.seed(42)
    means = [sum(random.random() for _ in range(sample_size)) / sample_size for _ in range(n_samples)]
    mu = sum(means) / len(means)
    var = sum((m - mu) ** 2 for m in means) / len(means)
    return mu, math.sqrt(var)

if __name__ == "__main__":
    mu, sd = simulate_clt()
    theoretical_sd = math.sqrt((1.0 / 12.0) / 40.0)
    print(f"Simüle ortalama: {mu:.4f} (Kuramsal: 0.5000)")
    print(f"Simüle SS: {sd:.4f} (Kuramsal: {theoretical_sd:.4f})")
```

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Analiz ve Lineer Cebir (%30)** | — | Limit, matris ayrışımı, türev ve yakınsama. |
| **Olasılık ve Stokastik (%25)** | — | Dağılımlar, koşullu beklenti ve limit teoremleri. |
| **İstatistiksel Çıkarım (%25)** | — | MLE, hipotez testleri ve regresyon tanısı. |
| **Modelleme ve Uygulama (%20)** | — | Simülasyon, risk/aktüerya ve optimizasyon. |

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tanı Testinde Prevalansın Bayesyen Pozitif Öngörü Değerine (PPV) Etkisi

Duyarlılığı $Se = P(T^+ \mid D) = 0{,}90$ ve özgüllüğü $Sp = P(T^- \mid D^c) = 0{,}95$ (yanlış pozitif oranı $P(T^+ \mid D^c) = 0{,}05$) olan bir biyobelirteç testi iki farklı ortamda kullanılmaktadır.

1. **Genel toplum taraması ($P(D) = 0{,}02$):**
$$P(T^+) = (0{,}90)(0{,}02) + (0{,}05)(0{,}98) = 0{,}018 + 0{,}049 = 0{,}067$$
$$PPV_1 = \frac{0{,}018}{0{,}067} \approx 0{,}2687 \quad (\%26{,}87)$$
Test pozitif çıktığında bile kişinin gerçekten hasta olma olasılığı yalnızca yaklaşık $\%27$'dir.
2. **Yüksek riskli klinik ortam ($P(D) = 0{,}20$):**
$$P(T^+) = (0{,}90)(0{,}20) + (0{,}05)(0{,}80) = 0{,}180 + 0{,}040 = 0{,}220$$
$$PPV_2 = \frac{0{,}180}{0{,}220} \approx 0{,}8182 \quad (\%81{,}82)$$
3. **Klinik yorum:** Testin teknik özellikleri değişmediği halde prevalans on kat artınca PPV $\%26{,}87$'den $\%81{,}82$'ye sıçramıştır. Bu nedenle düşük prevalanslı taramalarda pozitif sonuçlar mutlaka daha özgül bir doğrulama testiyle desteklenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **%90 Duyarlılık Pozitif Sonucun %90 Doğru Olduğunu Gösterir:** Duyarlılık $P(T^+ \mid D)$ iken klinisyenin ihtiyaç duyduğu değer $P(D \mid T^+)$ yani PPV'dir; ikisi prevalans nedeniyle çok farklı olabilir.
2. **Özgüllük Yükseldikçe Prevalans Etkisi Tamamen Kaybolur:** Prevalans çok düşükse (ör. 1/10.000) %99 özgüllük bile çok sayıda yanlış pozitif üretir ve PPV'yi aşağı çeker.
3. **$p$-Değeri Sıfır Hipotezinin Doğru Olma Olasılığıdır:** $p$-değeri $H_0$ doğru iken gözlenen veya daha uç bir verinin gelme olasılığıdır; hipotezin olasılığı değildir.

---

## 7. Öz Değerlendirme Soruları

1. Genel toplum taramasında (prevalans %2) aynı testin negatif öngörü değeri (NPV) yaklaşık kaçtır?
   *İpucu: $P(D^c \mid T^-) = \frac{0{,}95 \times 0{,}98}{1 - 0{,}067}$ oranını hesaplayarak nadir hastalıkta tarama gücünü yorumlayın.*
2. Yanlış pozitif oranını %5'ten %1'e indirmek için özgüllük %99 yapılırsa, %2 prevalanslı taramada PPV kaça yükselir?
   *İpucu: Paydayı $0{,}018 + 0{,}01 \times 0{,}98$ olarak güncelleyip ilk PPV ile karşılaştırın.*
3. Neden aynı test asemptomatik genel taramada yetersiz görünürken belirti gösteren acil servis hastalarında yüksek güven sağlar?
   *İpucu: Belirti ve risk faktörlerinin ön olasılığı (prevalansı) nasıl yükselttiğini Bayes güncellemesiyle açıklayın.*

---

## 8. Kanonik Ders Kitapları

- **G. Strang** — *Introduction to Linear Algebra*: Doğrusal cebirin sezgisel ve uygulamalı kanonu.
- **W. Rudin** — *Principles of Mathematical Analysis*: Kesin analiz ve ispat disiplini.
- **G. Casella & R. L. Berger** — *Statistical Inference*: Matematiksel istatistik temel eseri.
- **S. Ross** — *Introduction to Probability Models*: Olasılık ve stokastik süreçler.
