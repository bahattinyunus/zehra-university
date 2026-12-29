[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Aktüerya Bilimleri: İleri Uzmanlık ve Proje Tasarımı
### *Aktüerya Bilimleri · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, temel olasılık, yaşam matematiği ve çekirdek risk kuramını (**Kademe 00–02**) tamamlayan öğrencinin **Aktüerya Bilimleri** alanında gerçek düzenleyici ve piyasa kısıtları (**IFRS 17**, **Solvency II**, yerel SEDDK mevzuatı) altında uçtan uca bir fiyatlama, karşılık ayırma (rezerv), reasürans veya sermaye yeterliliği projesi tasarlamasını hedefler.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hayat Dışı Fiyatlama & GLM** | Kasko/sağlık hasar sıklığı ve şiddeti, tarife optimizasyonu | Poisson-Gamma GLM tarife motoru ve kârlılık raporu |
| **Rezerv & IFRS 17 Raporlama** | IBNR/muallak karşılıklar, gelişim üçgenleri, CSM | Chain-Ladder + Bornhuetter-Ferguson ve risk ayarlaması dosyası |
| **Reasürans & Afet Modelleme** | Kotpar (*quota-share*) vs Hasar Fazlası (*XoL*), uç risk | Monte Carlo tabanlı reasürans optimizasyon analizi |
| **Sermaye Yeterliliği & ALM** | Solvency II SCR/MCR, durasyon eşleme, stres testi | `99.5%` VaR / TVaR odaklı ekonomik sermaye raporu |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey aktüerya projelerinde salt tahmin hatasını küçültmek yeterli değildir; istatistiksel isabet ile ticari rekabetçilik, şeffaflık ve düzenleyici uyum dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Öngörü Gücü / Doğruluk** | Model örneklem dışı (*out-of-sample*) veride kalibre mi? | Gini katsayısı, Lorenz eğrisi, sapma (*deviance*) ve çapraz doğrulama |
| **Güvenilirlik / Kuyruk Riski** | Nadir afet ve yüksek enflasyon senaryoları yönetiliyor mu? | Stres testi, `99.5%` VaR / TVaR ve Bootstrapping |
| **Maliyet / Reasürans Verimi** | Sermaye maliyeti ve reasürans primi optimum mu? | Net beklenen kâr / ekonomik sermaye (RoRAC) kıyası |
| **Düzenleme & Etik** | Model ayrımcı değişken içeriyor mu ve denetlenebilir mi? | IFRS 17/Solvency II izlenebilirliği ve şeffaf özellik denetimi |

### Temel İleri Aktüeryal Formüller
Sermaye yeterliliğinde belirli güven düzeyinde ($\alpha = 0.995$) **Riske Maruz Değer (VaR)** ve kuyruk ortalaması **TVaR (Expected Shortfall)**:

$$\mathrm{VaR}_\alpha(L) = \inf \{ l \in \mathbb{R} : F_L(l) \ge \alpha \}, \qquad \mathrm{TVaR}_\alpha(L) = \mathbb{E}[L \mid L > \mathrm{VaR}_\alpha(L)]$$

Rezerv analizinde **Bornhuetter-Ferguson (BF)** nihai hasar tahmini, erken gelişim yıllarındaki aşırı oynaklığı önsel (*a priori*) beklenen hasarla dengeler:

$$\hat{U}_{i}^{\mathrm{BF}} = C_{i,j} + \mathrm{ELR}_i \cdot E_i \cdot \left(1 - \frac{1}{\mathrm{CDF}_j}\right)$$

Burada $C_{i,j}$ kümülatif ödenen/raporlanan hasar, $E_i$ kazanılmış prim, $\mathrm{ELR}_i$ beklenen hasar oranı ve $\mathrm{CDF}_j$ gelişim faktörüdür.

---

## 3. Uygulamalı Proje Mimarisi ve Geliştirme Aşamaları

```mermaid
flowchart LR
    A["Veri Kalitesi & Üçgen Hazırlık"] --> B["GLM / Gelişim Modeli Seçimi"]
    B --> C["Kuyruk Simülasyonu & Reasürans"]
    C --> D["Geriye Dönük Test & Stres Testi"]
    D --> E["Yönetim & Düzenleyici Sunumu"]
    E -->|"Güncel Hasar Beslemesi"| A
```

1. **Kapsam ve Veri Denetimi (Hafta 1–2):** Portföy tanımı, eksik/aykırı değer temizliği, enflasyon düzeltmesi ve açıkta kalan maruziyet (*exposure*) doğrulaması tamamlanır.
2. **Alternatif Model Karşılaştırması (Hafta 3–5):** En az iki yaklaşım (ör. klasik *Chain-Ladder* ile *Bornhuetter-Ferguson*, ya da *GLM* ile *Gradient Boosting*) yorumlanabilirlik ve örneklem dışı performans üzerinden kıyaslanır.
3. **Simülasyon, Reasürans ve Duyarlılık (Hafta 6–11):** Monte Carlo simülasyonuyla toplam hasar dağılımı üretilir; farklı saklama payları (*retention*) ve faiz/enflasyon şokları altında sermaye ihtiyacı test edilir.
4. **Final Rapor ve Aktüeryal Savunma (Hafta 12–14):** Yeniden üretilebilir kod/tablo dosyaları, yönetici özeti ve varsayım kırılganlıklarını açıklayan aktüeryal görüş raporu jüriye sunulur.

---

## 4. Adım Adım Çalışılmış Vaka: Bornhuetter-Ferguson ve Chain-Ladder Karşılaştırması

Bir trafik mali sorumluluk portföyünde son hasar yılı ($i$) için kazanılmış prim $E_i = 20\,000\,000\text{ TL}$, bugüne kadar raporlanan kümülatif hasar $C_{i,1} = 2\,500\,000\text{ TL}$, seçilmiş nihai gelişim faktörü $\mathrm{CDF}_1 = 4.0$ (yani hasarın yalnızca `%25`'i ilk yılda raporlanmış) ve piyasa/tarihsel önsel beklenen hasar oranı $\mathrm{ELR}_i = 0.72$ olsun.

1. **Klasik Chain-Ladder Tahmini:**
   $$\hat{U}_i^{\mathrm{CL}} = C_{i,1} \cdot \mathrm{CDF}_1 = 2\,500\,000 \times 4.0 = 10\,000\,000\text{ TL}$$
   Bu yaklaşım ilk yılda şans eseri düşük raporlanan tek bir yıla aşırı duyarlıdır.
2. **Önsel Beklenen Nihai Hasar:**
   $$\mathrm{ELR}_i \cdot E_i = 0.72 \times 20\,000\,000 = 14\,400\,000\text{ TL}$$
3. **Henüz Raporlanmamış Kısım Oranı:**
   $$1 - \frac{1}{\mathrm{CDF}_1} = 1 - \frac{1}{4.0} = 0.75$$
4. **Bornhuetter-Ferguson Tahmini ve IBNR Rezervi:**
   $$\hat{U}_i^{\mathrm{BF}} = 2\,500\,000 + 14\,400\,000 \times 0.75 = 2\,500\,000 + 10\,800\,000 = 13\,300\,000\text{ TL}$$
   Gereken IBNR rezervi `10.800.000 TL` olarak hesaplanır (Chain-Ladder ise yalnızca `7.500.000 TL` IBNR önermişti).
5. **Yönetsel Karar:** Uzun kuyruklu branşta ilk yıl verisine tek başına güvenmek şirketi `3.300.000 TL` karşılık açığına sokabilirdi. BF tahmini, hasar yılı olgunlaştıkça kademeli biçimde Chain-Ladder'a yakınsayarak rezerv istikrarını korur.

---

## 5. Önerilen İleri Araç Yığını

- **Aktüeryal & İstatistiksel Modelleme:** `R (ChainLadder, ACTUAR, glmnet)`, `Python (statsmodels, scipy, numpy)`, `SQL`
- **Raporlama & Finansal Modelleme:** `Excel/LibreOffice`, `Quarto`, `Power BI`
- **Dokümantasyon & Sürüm Kontrolü:** `LaTeX`, `Git`, `Zotero`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"VaR her zaman tutarlı (coherent) bir risk ölçütüdür":** Hayır. VaR alt-toplanırlık (*subadditivity*) aksiyomunu genel dağılımlarda sağlamaz; iki portföyün birleşiminin VaR'ı, ayrı ayrı VaR toplamından büyük çıkabilir. Bu yüzden modern aktüeryada **TVaR / Expected Shortfall** tamamlayıcı veya ana ölçüt olarak tercih edilir.
- **"Kara kutu makine öğrenmesi modelleri her zaman GLM'nin yerini almalıdır":** Sigortacılıkta fiyatlama düzenleyiciler tarafından şeffaflık ve ayrımcılık denetimine tabidir. Yüksek performanslı fakat açıklanamayan bir model onaylanmayabilir; çoğu uygulamada GLM gövde ile kalibre hibrit yaklaşımlar daha güvenilirdir.
- **"Chain-Ladder enflasyon değişimlerine duyarsızdır":** Yanlıştır. Üçgendeki takvim yılı (*diagonal*) boyunca ani hasar enflasyonu hızlanırsa tarihsel gelişim faktörleri geleceği sistematik olarak eksik tahmin eder.
- **"Reasürans her zaman beklenen kârı artırır":** Reasürör de risk primi ve gider payı alır; dolayısıyla reasüransın temel işlevi beklenen kârı büyütmek değil, uç hasar oynaklığını ve sermaye ihtiyacını azaltarak riske göre düzeltilmiş getiriyi (RoRAC) iyileştirmektir.

---

## 7. Öz Değerlendirme Soruları

1. **Verilen örnekte ilk yıl kümülatif hasarı $C_{i,1}$ beklenmedik şekilde `5.000.000 TL` çıksaydı Chain-Ladder ve BF tahminlerinden hangisi daha sert sıçrardı? Neden?** *(İpucu: Çarpan etkisinin $C_{i,1}$ üzerinde mi yoksa kalan önsel rezervde mi çalıştığına bakın.)*
2. **Kotpar (*quota-share*) ile Hasar Fazlası (*excess-of-loss*) reasüransı arasında bir afet senaryosu açısından temel fark nedir?** *(İpucu: Oransal paylaşım ile tavan/saklama eşiği korumasını kıyaslayın.)*
3. **Kasko fiyatlamasında hasar sıklığı için Poisson, hasar şiddeti için Gamma GLM seçilmesinin dağılımsal gerekçeleri nelerdir?** *(İpucu: Sayma verisi, sağa çarpıklık ve varyans-ortalama ilişkilerini ele alın.)*
4. **Solvency II kapsamında `%99.5` 1 yıllık VaR eşiği pratikte ne anlama gelir?** *(İpucu: "200 yılda 1" yıkım olayı yorumunu ve limitasyonlarını tartışın.)*
5. **Bir aktüerya bitirme projesinde "yeniden üretilebilirlik" (*reproducibility*) neden akademik olduğu kadar denetim açısından da zorunludur?** *(İpucu: Dış aktüer/denetçi kontrolü, rastgele tohum (*seed*) ve sürümleme mantığını düşünün.)*

---

## Kaynakça

- **M. V. Wüthrich & M. Merz** — *Stochastic Claims Reserving Methods in Insurance* (Wiley): Stokastik rezerv ve Chain-Ladder teorisi.
- **E. Ohlsson & B. Johansson** — *Non-Life Insurance Pricing with Generalized Linear Models* (Springer): GLM tabanlı hayat dışı tarife modelleme.
- **P. Parodi** — *Pricing in General Insurance* (CRC Press): Uçtan uca fiyatlama ve deneyim analizi.
- **A. J. McNeil, R. Frey, P. Embrechts** — *Quantitative Risk Management* (Princeton University Press): Kuyruk riski, VaR/TVaR ve kopulalar.
- **IASB** — *IFRS 17 Insurance Contracts*: Modern sigorta sözleşmeleri raporlama standardı.
