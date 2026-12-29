[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Finansal Okuryazarlık ve Yatırım: Temel Aksiyomlar ve Kuramsal Giriş
### *Finansal Okuryazarlık ve Yatırım · Kademe 01 Ders ve Uygulama Modülü*

> *“Bileşik getiri dünyanın sekizinci harikasıdır; onu anlayan kazanır, anlamayan ise bedelini öder.” — **Anonim (yaygın atıf)***

Finansal okuryazarlık ve yatırım bilimi, bireyin sınırlı gelirini ve zamanını enflasyon, belirsizlik ve bilişsel önyargılar karşısında nasıl koruyup büyüteceğini inceleyen uygulamalı iktisat disiplinidir. Yatırım kararları çoğunlukla “tüyo”, kısa vadeli piyasa heyecanı veya karmaşık ürün pazarlamasıyla yönlendirilir; oysa kalıcı servet inşası yalnızca birkaç sağlam matematiksel aksiyomun disiplinli biçimde uygulanmasına dayanır. Bu giriş modülü, Kademe 02–04 arasındaki nakit akışı analizi, varlık değerleme, portföy optimizasyonu ve vergi/risk yönetimi derslerinin kuramsal temelini oluşturur.

---

## 1. Epistemik Çekirdek İlkeler

Sağlam bir kişisel finans ve yatırım mimarisi üç değiştirilemez ilke üzerine kurulur. Birinci ilke **paranın zaman değeri ve reel getiri bilincidir**. Bugünkü 100 TL ile bir yıl sonraki 100 TL aynı satın alma gücüne sahip değildir; çünkü hem fırsat maliyeti (faiz/getiri beklentisi) hem de enflasyon zamanla paranın değerini aşındırır. Yatırımcının gerçek performans ölçütü nominal kazanç değil, enflasyon ve vergi arındırıldıktan sonra elde kalan *reel getiridir*. Yüksek enflasyon ortamında nominal olarak %40 büyüyen bir birikim, yıllık enflasyon %45 ise aslında satın alma gücü kaybetmiştir.

İkinci ilke **risk–getiri değiş tokuşu ve asimetrik kayıp gerçeğidir**. Hiçbir finansal araç yüksek getiriyi sıfır riskle ve sürekli olarak sunamaz; eğer böyle bir vaatle karşılaşılıyorsa ortada ya gizlenmiş bir likidite/kaldıraç riski ya da doğrudan dolandırıcılık vardır. Dahası, yüzdesel kayıp ve kazanç matematiği asimetriktir: bir portföy %50 değer kaybettiğinde yalnızca başlangıç noktasına dönebilmek için %100 kazanç gerekir. Bu nedenle sermayeyi kalıcı kayıptan korumak (risk yönetimi), maksimum getiri kovalamaktan daima önce gelir.

Üçüncü ilke **çeşitlendirme ve davranışsal disiplindir**. Harry Markowitz'in “finanstaki tek bedava öğle yemeği” olarak nitelendirdiği çeşitlendirme, birbiriyle tam korele olmayan varlıkları bir araya getirerek beklenen getiriyi düşürmeden portföy oynaklığını (volatiliteyi) azaltır. Ancak en kusursuz matematiksel portföy bile yatırımcının panik anında dipte satış yapması veya açgözlülükle zirvede alım yapması hâlinde başarısız olur; bu yüzden uzun vadeli başarı zekâdan çok mizaç ve kural tabanlı süreç disiplinidir.

<!-- uaos:gorsel -->
![Bileşik faiz](../../../assets/lessons/compound_interest.webp)

> **🔎 Kavram Odağı · Bileşik faiz** — Bileşik faiz, her devre kazanılan faizin ana paraya ilave edilerek, bu miktara tekrar faiz işletilmesi usulüdür. Faiz hesaplamasında, anapara üzerine hesap dönemi için işletilen faizin anaparaya eklenmediği, böylece her hesap dönemi için aynı kalan anapara üzerinden aynı oranda faiz işletilmesini sağlayan basit faiz yönteminden… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bile%C5%9Fik_faiz)
>
> *Görsel: Wikideas1 · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Compound_interest.webp)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Formal Modeller ve Karşılaştırma

### 2.1. Bileşik Getiri ve 72 Kuralı
Başlangıç sermayesi $P$, dönemlik getiri oranı $r$, yıllık bileşikleme sayısı $m$ ve süre $t$ (yıl) olduğunda gelecekteki değer ($FV$) şöyle hesaplanır:

$$FV = P \left(1 + \frac{r}{m}\right)^{mt}$$

Zaman içinde birikimin yaklaşık kaç yılda iki katına çıkacağını zihinden kestirmek için **72 Kuralı** kullanılır: $t_{2\times} \approx \frac{72}{r_{\%}}$. Örneğin yıllık %8 reel getiri üreten bir yatırım yaklaşık 9 yılda iki katına çıkar; %12 reel getiri üreten bir araçta bu süre yaklaşık 6 yıla iner.

### 2.2. Fisher Denklemi (Nominal ve Reel Getiri)
Nominal getiri oranı $i$ ve enflasyon oranı $\pi$ bilindiğinde, gerçek satın alma gücü değişimini veren reel getiri oranı $r$:

$$1 + r = \frac{1 + i}{1 + \pi} \quad \implies \quad r = \frac{i - \pi}{1 + \pi}$$

Yüksek enflasyon dönemlerinde yaygın yapılan $r \approx i - \pi$ yaklaşımı ciddi sapma üretir; bu nedenle kesin Fisher formülünün kullanılması zorunludur.

### 2.3. Temel Varlık Sınıflarının Karşılaştırılması

| Varlık Sınıfı | Temel Gelir Mekanizması | Enflasyona Direnç | Tipik Oynaklık / Likidite | Yatırım Ufku |
| :--- | :--- | :--- | :--- | :--- |
| **Nakit / Kısa Vadeli Para Piyasası** | Faiz getirisi | Düşük–Orta (reel kayıp riski) | Çok Düşük / Çok Yüksek | 0–1 yıl (acil durum fonu) |
| **Devlet / Kurumsal Tahvil** | Sabit veya değişken kupon | Orta (sabit kupon enflasyona duyarlı) | Düşük–Orta / Yüksek | 1–5+ yıl |
| **Hisse Senedi / Geniş Endeks Fonu** | Şirket kâr büyümesi ve temettü | Yüksek (uzun vadede fiyatlama gücü) | Yüksek / Yüksek | 5–10+ yıl |
| **Gayrimenkul / REİT** | Kira akışı ve değer artışı | Yüksek | Orta / Düşük (fiziksel mülk) | 5–15+ yıl |
| **Altın / Değerli Madenler** | Nakit akışı üretmez; kıtlık/rezerv | Orta–Yüksek (kriz sigortası) | Orta–Yüksek / Yüksek | Portföy koruma (%5–15) |

---

## 3. Kişisel Finansal Karar ve Portföy Yönetim Döngüsü

Yatırım kararı, rastgele bir ürün satın alarak değil; finansal temel sağlamlaştırıldıktan sonra sistematik bir piramit sırasıyla inşa edilir:

```mermaid
flowchart LR
    A["Nakit Akışı &\nBütçe Teşhisi"] --> B["Yüksek Faizli\nBorç Tasfiyesi"]
    B --> C["Acil Durum Fonu\n(3–6 Aylık Gider)"]
    C --> D["Risk Profili &\nVarlık Dağılımı"]
    D --> E["Düşük Maliyetli\nDüzenli Yatırım (DCA)"]
    E -->|"Yıllık Yeniden\nDengeleme"| D
```

---

## 4. Adım Adım Çözümlü Örnek: Enflasyon, Bileşik Etki ve Geç Başlama Maliyeti

İki farklı üniversite mezununun **reel** (enflasyondan arındırılmış, bugünkü satın alma gücüyle) yıllık %7 getiri sağlayan küresel çeşitlendirilmiş bir portföye yatırım yaptığını varsayalım:
- **Yatırımcı A:** 25 yaşından 35 yaşına kadar (yalnızca **10 yıl**) her ay 200 USD (yıllık 2.400 USD) biriktirir, sonra ek para yatırmadan 65 yaşına kadar (30 yıl daha) bekler. Toplam yatırdığı anapara: $24{,}000\text{ USD}$.
- **Yatırımcı B:** 35 yaşında başlar ve 65 yaşına kadar (**30 yıl boyunca**) her ay 200 USD (yıllık 2.400 USD) yatırır. Toplam yatırdığı anapara: $72{,}000\text{ USD}$ (A'nın tam üç katı!).

**Adım 1 — Fisher Kontrolü:**
Nominal yıllık %10.21 getiri ve %3.0 enflasyon ortamında reel getiri: $r = \frac{0.1021 - 0.03}{1.03} = 0.0700$ (tam %7.0 reel).

**Adım 2 — Yatırımcı A'nın 35 ve 65 Yaş Değeri (yıl sonu düzenli katkı formülüyle):**
$$FV_{35}^{(A)} = 2{,}400 \cdot \frac{(1.07)^{10} - 1}{0.07} = 2{,}400 \times 13.8164 \approx 33{,}159\text{ USD}$$
35 yaşından 65 yaşına kadar 30 yıl daha bileşik büyüdüğünde:
$$FV_{65}^{(A)} = 33{,}159 \times (1.07)^{30} = 33{,}159 \times 7.6123 \approx 252{,}416\text{ USD}$$

**Adım 3 — Yatırımcı B'nin 65 Yaş Değeri:**
$$FV_{65}^{(B)} = 2{,}400 \cdot \frac{(1.07)^{30} - 1}{0.07} = 2{,}400 \times 94.4608 \approx 226{,}706\text{ USD}$$

**Adım 4 — Stratejik Çıkarım:**
Yatırımcı B, A'dan tam **48.000 USD daha fazla anapara** yatırdığı ve üç kat daha uzun süre tasarruf ettiği hâlde, 65 yaşında A'nın gerisinde kalmaktadır! Bu çarpıcı sonuç, bileşik getiride asıl kaldıraç değişkeninin miktar değil **üstel üs yani zaman ($t$)** olduğunu kanıtlar. Erken yaşta küçük ama düzenli başlamak ve masraf/komisyon oranlarını düşük tutmak, ilerideki devasa çabalardan üstündür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Kredi kartı borcumu asgari ödeyerek yatırım yapmak kârlıdır.”** Yanlıştır. Tüketici/kredi kartı borcu faizleri çoğu zaman piyasanın risksiz reel getirisinin çok üzerindedir. Yüksek faizli borcu kapatmak, garantili ve vergisiz bir getiriye eşdeğerdir.
2. **“Fiyatı düşen her hisse ucuzdur, yükselen her hisse pahalıdır.”** Fiyat tek başına hiçbir şey anlatmaz; önemli olan fiyata karşılık şirketin ürettiği nakit akışı, büyüme kalitesi, borçluluk oranı ve değerleme çarpanlarıdır.
3. **“Acil durum fonunu da yüksek oynaklıklı varlıklarda tutmalıyım.”** Acil durumlar (işsizlik, sağlık, beklenmedik onarım) genellikle ekonomik krizlerle ve piyasa düşüşleriyle aynı anda gelir. Bu fon likit ve sermaye korumalı araçlarda tutulmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Yıllık nominal faiz %42 ve yıllık enflasyon %50 olduğunda Fisher denklemine göre gerçek (reel) getiri oranı nedir? Neden basit çıkarma ($-\%8$) ile sonuç farklıdır? *(İpucu: $(1 + i)/(1 + \pi) - 1$ formülünü uygulayın.)*
2. Bir yatırım aracı %40 değer kaybettiğinde başlangıç sermayesine geri dönebilmek için yüzde kaç getiri gerekir? *(İpucu: $0.60 \times (1 + x) = 1.00$.)*
3. 72 Kuralı'nı kullanarak yıllık %6 ve %9 reel getiri arasında 36 yıllık sürede oluşan katlanma farkını hesaplayın. *(İpucu: Her iki oranda paranın kaç kez ikiye katlandığını karşılaştırın.)*
4. Kişisel portföyde yüksek yönetim ücretine (yıllık %2) sahip aktif bir fon ile düşük maliyetli (yıllık %0.1) bir endeks fonu arasındaki fark 30 yılda neden yalnızca %1.9'luk küçük bir fark olarak kalmaz? *(İpucu: Bileşik kayıp etkisini düşünün.)*
5. Yukarıdaki Yatırımcı A ve B örneğinde, neden “zamanı yakalamaya çalışmak” (*market timing*) yerine düzenli periyodik alım (*DCA*) çoğu bireysel yatırımcı için daha dayanıklı bir stratejidir? *(İpucu: Davranışsal önyargılar ve ortalama maliyet etkisi.)*

---

## Kaynakça

- **B. Graham** — *Akıllı Yatırımcı (The Intelligent Investor)*: Güvenlik marjı, piyasa dalgalanmaları ve yatırımcı–spekülatör ayrımı.
- **B. G. Malkiel** — *A Random Walk Down Wall Street* (Norton): Piyasa etkinliği, çeşitlendirme ve düşük maliyetli endeksleme.
- **M. Housel** — *Paranın Psikolojisi (The Psychology of Money)*: Davranışsal disiplin ve servet koruma ilkeleri.
- **W. J. Bernstein** — *The Four Pillars of Investing* (McGraw-Hill): Kuram, tarih, psikoloji ve yatırım endüstrisi.
- **R. A. Brealey, S. C. Myers & F. Allen** — *Principles of Corporate Finance* (McGraw-Hill): Paranın zaman değeri ve risk-getiri modelleri.
