[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Aktüerya Bilimleri: Temel Aksiyomlar ve Kuramsal Giriş
### *Aktüerya Bilimleri · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Aktüerya Bilimleri** disiplinini olasılık teorisi, paranın zaman değeri, yaşam tabloları, risk havuzlama ve ekonometrik veri disiplini ekseninde temellendiren aksiyomları tanıtır. Sigorta şirketleri, emeklilik fonları, sosyal güvenlik kurumları ve reasürans piyasaları, geleceğin belirsiz nakit akışlarını aktüeryal denge ilkesi altında fiyatlandırır ve karşılık ayırır. Kademe 02–04 arasındaki tüm hayat/hayat dışı matematik, rezerv, fiyatlama ve sermaye yeterliliği dersleri bu temele dayanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Olasılık ve Zaman Değerinin Sentezi:** Aktüeryal hesap, yalnızca bir olayın *ne zaman* ve *ne şiddette* gerçekleşeceğini değil, o nakit akışının bugüne hangi faiz eğrisiyle indirgeneceğini de aynı anda modeller.
- **Büyük Sayılar Yasası ve Risk Havuzlama:** Bireysel düzeyde öngörülemeyen hasar veya ölüm zamanlamaları, bağımsız ve homojen büyük bir portföyde beklenen değere yakınsayarak yönetilebilir hâle gelir.
- **Denklik İlkesi ve Bilanço Dayanıklılığı:** Defter kârından ziyade beklenen prim gelirlerinin bugünkü değerinin, beklenen tazminat ve giderlerin bugünkü değerine eşitlenmesi (*actuarial equivalence*) ve uç senaryolarda ödeme gücü (*solvency*) esastır.
- **Nedensel Çıkarım ve Seçim Yanlılığı Farkındalığı:** Ters seçim (*adverse selection*) ve ahlaki tehlike (*moral hazard*) verideki korelasyonları bozduğundan, aktüeryal modeller salt geçmiş ortalamalara körü körüne güvenmez.

<!-- uaos:gorsel -->
![Sigorta](../../../assets/lessons/insurance.webp)

> **🔎 Kavram Odağı · Sigorta** — Sigorta, risklerin gerçekleşmesi sonucu doğabilecek zararları gidermek için kullanılan mali araçtır. Sigorta sözleşmesi, sigorta yapılması için hukuken gerekli sözleşmedir. Sigorta şirketi, sigorta işlerinin yönetilmesi, işletilmesi, satışı ile ilgilenen şirkettir. Sigortacılık, bu işlerle ilgilenen meslektir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sigorta)
>
> *Görsel: Internet Archive Book Images · No restrictions · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Coast_review_(1910)_(14760820941).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Net Bugünkü Değer (NPV) ve İskonto Faktörü
Paranın zaman değeri tüm aktüeryal değerlemelerin çekirdeğidir; $v = (1+r)^{-1}$ yıllık iskonto faktörü olmak üzere:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t} = \sum_{t=0}^{T} v^t \, CF_t$$

Aktüeryada belirlenmiş nakit akışı $CF_t$ yerine çoğu zaman olasılık ağırlıklı beklenen değer $\mathbb{E}[CF_t]$ kullanılır.

### Fisher Denklemi
Uzun vadeli emeklilik ve hayat sigortası yükümlülüklerinde nominal getiri ($i$), reel getiri ($r$) ve beklenen enflasyon ($\pi^e$) ayrıştırılmalıdır:

$$1 + i = (1 + r)(1 + \pi^e)$$

Yüksek enflasyon ortamlarında nominal iskontoyla fiyatlanan fakat hasarları enflasyonla büyüyen branşlarda (ör. sağlık, trafik) bu denge ihmal edilirse ciddi karşılık açıkları doğar.

### Yaşam Fonksiyonu ve Ölüm Kuvveti
Bir bireyin rastgele kalan ömür değişkeni $T_x$ olmak üzere, $x$ yaşındaki bireyin $t$ yıl daha hayatta kalma olasılığı ${}_tp_x = S(x+t)/S(x)$ ile, anlık ölüm şiddeti (*force of mortality*) ise şu şekilde tanımlanır:

$$\mu_{x+t} = -\frac{S'(x+t)}{S(x+t)} \implies {}_tp_x = \exp\!\left(-\int_0^t \mu_{x+s}\,ds\right)$$

### Aktüeryal Denklik ve Bileşik Hasar Modeli
Hayat dışı branşlarda toplam dönem hasarı $S = \sum_{i=1}^{N} X_i$ olup, hasar sıklığı ($N$) ile hasar şiddeti ($X_i$) bağımsız varsayıldığında beklenen toplam hasar $\mathbb{E}[S] = \mathbb{E}[N]\cdot \mathbb{E}[X]$ ve varyans:

$$\mathrm{Var}(S) = \mathbb{E}[N]\,\mathrm{Var}(X) + \mathrm{Var}(N)\,(\mathbb{E}[X])^2$$

| Kavram / İlke | Hayat & Emeklilik Aktüeryası | Hayat Dışı (Non-Life) Aktüeryası |
| :--- | :--- | :--- |
| **Ana Rastgele Değişken** | Kalan ömür $T_x$ ve faiz oranı | Hasar adedi $N$ ve hasar tutarı $X_i$ |
| **Tipik Vade** | Uzun vadeli (10–40+ yıl) | Kısa/orta vadeli (1–5 yıl, uzun kuyruklu hariç) |
| **Temel İstatistik Araç** | Yaşam tabloları, komütasyon, hayatta kalma | Poisson/Negatif Binom, Gamma, Lognormal, GLM |
| **Ödeme Gücü Riski** | Uzun ömür (*longevity*), faiz ve iptal riski | Afet (*catastrophe*), enflasyon ve rezerv sapması |

### Doğrusal Regresyon (OLS) ve Risk Faktörü Ayrıştırma
Aktüeryal fiyatlamada ve deneyim çalışmalarında temel açıklayıcı ilişki doğrusal regresyonla başlar ve dağılım varsayımlarına göre Genelleştirilmiş Doğrusal Modellere (GLM) genişletilir:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Risk Tanımı & Veri Toplama"] --> B["Olasılık & Dağılım Seçimi"]
    B --> C["İskonto Eğrisi & Denklik Fiyatlama"]
    C --> D["Karşılık & Kuyruk Riski Testi"]
    D --> E["Prim, Reasürans & Sermaye Kararı"]
    E -->|"Hasar Deneyimi İzleme"| A
```

---

## 4. Adım Adım Çalışılmış Örnek: 2 Yıllık Vefat Teminatlı Saf Prim Hesabı

Yaşı $x = 40$ olan bir sigortalı için **2 yıl süreli**, ölüm hâlinde dönem sonunda `100.000 TL` ödeyen bir hayat sigortasının net tek primini (*Net Single Premium*) yıllık `%8` teknik faiz ($r = 0.08$) altında hesaplayalım. Örnek yaşam tablosu verileri: $q_{40} = 0.0030$, $q_{41} = 0.0034$.

1. **İskonto Faktörü:**
   $$v = \frac{1}{1.08} \approx 0.92593, \qquad v^2 = \frac{1}{1.08^2} \approx 0.85734$$
2. **Yıllara Göre Ölüm Olasılıkları:**
   - 1. yıl vefat olasılığı: $q_{40} = 0.0030$
   - 1. yılı sağ tamamlayıp 2. yılda vefat olasılığı: $p_{40} \cdot q_{41} = (1 - 0.0030) \times 0.0034 = 0.9970 \times 0.0034 \approx 0.003390$
3. **Beklenen Bugünkü Değer (Denklik İlkesi):**
   $$\mathrm{NSP} = 100\,000 \times \left(v \cdot q_{40} + v^2 \cdot p_{40}q_{41}\right)$$
   $$\mathrm{NSP} = 100\,000 \times (0.92593 \times 0.0030 + 0.85734 \times 0.003390)$$
   $$\mathrm{NSP} = 100\,000 \times (0.002778 + 0.002906) = 568.40\text{ TL}$$
4. **Yorum ve Güvenlik Payı:** `568.40 TL` yalnızca *saf risk primidir*. Ticari brüt primin elde edilmesi için bu tutara yönetim/dağıtım giderleri (*loading*), beklenen kâr marjı ve varyans kaynaklı güvenlik yüklemesi eklenir. İlaveten portföyün yalnızca 100 kişiden oluşması hâlinde standart sapma, 10.000 kişilik portföye göre `10` kat yüksek olacağından güvenlik marjı portföy büyüklüğüne duyarlıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Prim yalnızca beklenen hasara eşit olmalıdır":** Bu durumda şirket uzun dönemde başabaş dahi kalamaz; çünkü hasar dalgalanmalarını karşılayacak sermaye maliyeti, işletme gideri ve uç risk (*tail risk*) yüklemesi karşılanmamış olur.
- **"Büyük Sayılar Yasası tüm riskleri yok eder":** Hayır. Büyük Sayılar Yasası yalnızca *bağımsız ve özdeş dağılımlı* risklerde bireysel sapmayı azaltır. Deprem, salgın veya finansal kriz gibi **sistemik (korelasyonlu) riskler** havuzlamakla sıfırlanamaz; reasürans ve sermaye tamponu gerektirir.
- **"Yaşam tablosundaki $q_x$ sabittir":** Tıp teknolojisi ve yaşam koşulları geliştikçe mortalite zamanla düşer. Statik tablolarla fiyatlanan ömür boyu emeklilik maaşları, şirketi sistematik **uzun ömür riski (*longevity risk*)** ile karşı karşıya bırakır.
- **"Defter üzerindeki teknik kâr gerçek nakit fazlasıdır":** Sigorta faaliyet döngüsü terstir (*inverted production cycle*): prim önce tahsil edilir, hasar yıllar sonra ödenir. Eksik ayrılmış muallak/IBNR karşılıkları şirketi kârlı gösterip gizli iflasa sürükleyebilir.

---

## 6. Öz Değerlendirme Soruları

1. **Bileşik hasar varyansı formülünde hasar sıklığı ($N$) ile şiddeti ($X$) arasında pozitif korelasyon olursa $\mathrm{Var}(S)$ nasıl değişir?** *(İpucu: Örneğin fırtına hasarlarında hem dosya adedi hem dosya başına ortalama maliyet aynı anda yükselir.)*
2. **Fisher denklemine göre nominal faiz `%30`, beklenen enflasyon `%25` ise yaklaşık değil *kesin* reel faiz kaçtır?** *(İpucu: $r = (1+i)/(1+\pi^e) - 1$ eşitliğini kullanın; basit çıkarma hatasına düşmeyin.)*
3. **Neden hayat sigortası şirketleri için enflasyon şoku ile uzun ömür riski farklı yönlerde bilanço baskısı yaratır?** *(İpucu: Sabit nominal vefat tazminatı ile ömür boyu reel maaş yükümlülüklerini kıyaslayın.)*
4. **Bir sigortalı portföyünde *ters seçim* başladığında ortalama prim artışı problemi neden daha da derinleştirebilir?** *(İpucu: Düşük riskli müşterilerin havuzdan çıkmasıyla oluşan ölüm sarmalını (*death spiral*) tartışın.)*
5. **Örnek problemde teknik faiz `%8` yerine `%12` alınsaydı net tek prim artar mıydı, azalır mıydı? Neden?** *(İpucu: Gelecekteki tazminat ödemelerinin iskonto çarpanı $v$'nin faize göre yönünü kontrol edin.)*

---

## Kaynakça

- **N. L. Bowers, H. U. Gerber, J. C. Hickman, D. A. Jones, C. J. Nesbitt** — *Actuarial Mathematics* (SOA): Hayat aktüeryasının klasik referansı.
- **D. C. M. Dickson, M. R. Hardy, H. R. Waters** — *Actuarial Mathematics for Life Contingent Risks* (Cambridge University Press): Modern olasılıksal yaşam matematiği.
- **S. A. Klugman, H. H. Panjer, G. E. Willmot** — *Loss Models: From Data to Decisions* (Wiley): Hasar dağılımları ve güvenilirlik teorisi.
- **J. C. Hull** — *Risk Management and Financial Institutions* (Wiley): Sermaye yeterliliği, piyasa ve kredi riski.
- **J. M. Wooldridge** — *Introductory Econometrics* (Cengage): Uygulamalı regresyon ve nedensel çıkarım.
- **G. N. Mankiw** — *Principles of Economics* (Cengage): Teşvik, belirsizlik ve piyasa dengesi temelleri.
