[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🧬 Kantitatif Genetik, Islahçı Denklemi ve Seleksiyonun Temel Aksiyomları

### *Biyolojik Islah Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Varyasyon olmadan seleksiyon, seleksiyon olmadan ilerleme olmaz.”* — **Charles Darwin & Ronald A. Fisher (uyarlama)**

---

## 🎯 Modülün Amacı

Kademe 01; bitki ve biyolojik ıslahın matematiksel omurgasını oluşturan kantitatif genetik modellerini, varyans ayrıştırmasını, Hardy–Weinberg dengesini ve bir kuşaktaki ya da yıldaki genetik kazancı öngören **ıslahçı denklemini** (*Breeder's Equation*) kurar. Günümüzde artan nüfus, iklim stresi (kuraklık, tuzluluk, yüksek gece sıcaklığı) ve yeni patojen ırkları karşısında yüksek verimli, besleyici ve dayanıklı çeşitlerin geliştirilmesi yalnızca tarlada gözleme değil; genomik tahmin, yüksek verimli fenotipleme ve hızlandırılmış ıslah (*speed breeding*) ile desteklenmiş nicel kurama dayanır.

<!-- uaos:gorsel -->
![Gregor Mendel](../../../assets/lessons/gregor_mendel.webp)

> **🔎 Kavram Odağı · Gregor Mendel** — Gregor Johann Mendel OSA 20 Temmuz 1822 – 6 Ocak 1884) Avusturyalı-Çek, biyolog, meteorolog, matematikçi, Agustinyen rahibi ve Brno, Moravya Margravlığı'nda (Brünn) St. Thomas Manastırı'nın başrahibiydi. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Gregor_Mendel)
>
> *Görsel: Unknown authorUnknown author · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gregor_Mendel_2.jpg)*
<!-- /uaos:gorsel -->

---

## 1. Epistemik Çekirdek İlkeler

- **Fenotip Tek Başına Genotipi Temsil Etmez:** Gözlemlenen özellik ($P$), genotip ($G$), çevre ($E$) ve genotip×çevre etkileşiminin ($G \times E$) ortak sonucudur. Güvenilir seleksiyon ancak tekrarlı, randomize çoklu çevre denemeleriyle çevresel gürültüyü genotipik sinyalden ayırarak yapılabilir.
- **Kalıtsal İlerleme Eklemeli Varyansa Dayanır:** Karmaşık nicel özellikler (verim, boy, yağ oranı, protein) çok sayıda gen (*QTL/poligen*) tarafından kontrol edilir; kuşaktan kuşağa kararlı olarak aktarılabilen asıl bileşen **eklemeli genetik varyanstır** ($\sigma^2_A$).
- **Genetik Çeşitlilik ve Biyoetik Koruma:** Dar genetik tabana aşırı seleksiyon kısa vadede verim artırsa da uzun vadede hastalık salgınlarına karşı kırılganlık yaratır. Germplazm bankaları, yerel popülasyonlar ve biyogüvenlik/etik mevzuat (*UPOV*, ulusal tohumculuk kanunu) vazgeçilmezdir.

---

## ⚖️ Islah Biliminin Temel Aksiyomları

### 1. Fenotipik Varyansın Ayrıştırılması ve Kalıtım Derecesi
Bir özelliğin toplam fenotipik varyansı genetik, çevresel ve etkileşim bileşenlerine ayrılır:

$$\sigma^2_P = \sigma^2_G + \sigma^2_E + \sigma^2_{G \times E} = \sigma^2_A + \sigma^2_D + \sigma^2_I + \sigma^2_E + \sigma^2_{G \times E}$$

Burada $\sigma^2_A$ **eklemeli**, $\sigma^2_D$ **dominans**, $\sigma^2_I$ **epistatik** varyanstır. Bu ayrıştırmadan iki temel kalıtım ölçütü tanımlanır:
- **Geniş Anlamda Kalıtım Derecesi ($H^2$):** $H^2 = \sigma^2_G / \sigma^2_P$ (klonal/vejetatif çoğaltmada toplam genetik aktarılabilirlik).
- **Dar Anlamda Kalıtım Derecesi ($h^2$):** $h^2 = \sigma^2_A / \sigma^2_P$ (tohumla eşeyli üremede seleksiyonla sonraki kuşağa kalıcı aktarılabilen oran).

### 2. Islahçı Denklemi (Breeder's Equation)
Yıllık genetik kazanç; seleksiyon yoğunluğu $i$, seleksiyon doğruluğu $r$, eklemeli genetik standart sapma $\sigma_A$ ve kuşak süresi $L$ (yıl) ile belirlenir:

$$\Delta G = \frac{i \cdot r \cdot \sigma_A}{L}$$

Aynı ilişki kuşak başına fenotipik seçimde $R = h^2 \cdot S = h^2 \cdot i \cdot \sigma_P$ biçimini alır. **Genomik seleksiyon (GS)** doğruluğu ($r$) yükseltirken, **hızlandırılmış ıslah (*speed breeding*)** ve çift haploid (*DH*) yöntemleri kuşak süresini ($L$) yarıdan fazla kısaltarak yıllık genetik kazancı katlar.

### 3. Hardy–Weinberg Dengesi
Rastgele çiftleşen, büyük, mutasyon/göç/seleksiyon olmayan bir popülasyonda alel frekansları $p$ ve $q$ ($p + q = 1$) için genotip frekansları kuşaklar boyu sabit kalır:

$$p^2 + 2pq + q^2 = 1$$

### 4. Modern Islah Yöntemlerinin Karşılaştırması

| Yöntem | Temel Veri Kaynağı | Kuşak Süresi ($L$) | Düşük $h^2$ Özellikte Etkinlik | Tipik Maliyet / Altyapı |
| :--- | :--- | :---: | :---: | :--- |
| **Klasik Fenotipik Seleksiyon** | Tarla/sera gözlemi ve ölçümü | Uzun | Düşük | Düşük |
| **Markör Destekli Seleksiyon (MAS)** | Büyük etkili tekil QTL/gen markörleri | Orta | Orta (yalnız majör genlerde) | Orta |
| **Genomik Seleksiyon (GS)** | Tüm genom SNP panelleri + eğitim popülasyonu | Kısa-orta | **Yüksek** (poligenik özelliklerde) | Yüksek |
| **Hızlandırılmış Islah (*Speed Breeding*)** | Kontrollü fotoperiyot/sıcaklık kabinleri | **Çok kısa** (yılda 4–6 kuşak) | Yöntemle birlikte yüksek | Yüksek enerji/yatırım |

```mermaid
flowchart LR
    VAR["Genetik Varyasyon\n(Germplazm, Melezleme, Mutasyon)"] --> EVAL["Fenotipleme &\nGenotipleme (SNP)"]
    EVAL --> SEL["Seleksiyon\n(i, r, h²)"]
    SEL --> REC["Rekombinasyon\n(Yeni Melezler)"]
    REC --> VAR
    SEL --> REL["Çoklu Çevre Testi\n& Çeşit Tescili"]
```

---

## 🔬 Çözümlü Uygulama: Buğday Veriminde Seleksiyona Yanıt ve Kuşak Süresi Etkisi

**Problem:** Bir ekmeklik buğday popülasyonunda dekar verim ortalaması **$450\,\mathrm{kg/da}$**, fenotipik standart sapma $\sigma_P = 40\,\mathrm{kg/da}$ ve dar anlamda kalıtım derecesi $h^2 = 0{,}35$'tir. En iyi **%10'luk** bitkiler seçilmiştir (normal dağılımda seleksiyon yoğunluğu $i = 1{,}755$). Ayrıca klasik ıslah döngüsü $L_1 = 6\,\text{yıl}$, genomik seleksiyon + hızlandırılmış ıslah döngüsü ise $L_2 = 2{,}5\,\text{yıl}$ (aynı zamanda doğruluk $r_1 = \sqrt{h^2} \approx 0{,}592$'den $r_2 = 0{,}70$'e çıkmıştır) olarak karşılaştırılacaktır.

**Adım 1 — Eklemeli Genetik Standart Sapma:**
$$\sigma^2_A = h^2 \cdot \sigma^2_P = 0{,}35 \times 40^2 = 0{,}35 \times 1600 = 560 \implies \sigma_A = \sqrt{560} \approx 23{,}66\,\mathrm{kg/da}$$

**Adım 2 — Kuşak Başına Seleksiyon Farklılığı ve Yanıt (Klasik Yöntem):**
- $S = i \cdot \sigma_P = 1{,}755 \times 40 = \mathbf{70{,}2\,\mathrm{kg/da}}$
- $R = h^2 \cdot S = 0{,}35 \times 70{,}2 \approx \mathbf{24{,}6\,\mathrm{kg/da}}$
- Beklenen Yeni Ortalama: $450 + 24{,}6 = \mathbf{474{,}6\,\mathrm{kg/da}}$ (bir kuşakta ~%5,5 artış).

**Adım 3 — Yıllık Genetik Kazanç Karşılaştırması ($\Delta G = \frac{i \cdot r \cdot \sigma_A}{L}$):**
- **Klasik:** $\Delta G_1 = \frac{1{,}755 \times 0{,}592 \times 23{,}66}{6} \approx \mathbf{4{,}10\,\mathrm{kg/da/y\i l}}$
- **GS + Speed Breeding:** $\Delta G_2 = \frac{1{,}755 \times 0{,}70 \times 23{,}66}{2{,}5} \approx \mathbf{11{,}63\,\mathrm{kg/da/y\i l}}$

**Yorum:** Kalıtım derecesi düşük özelliklerde (ör. kuraklık toleransı, $h^2 \approx 0{,}15$) fenotipik seçim yavaş ve pahalıdır. Doğruluğu artırıp kuşak süresini kısaltmak yıllık genetik kazancı bu örnekte **2,84 kat** büyütür.

---

## Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Kalıtım derecesi ($h^2$) bir özelliğin değişmez biyolojik sabiti midir?”**  
   *Eleştirel Analiz:* Hayır! $h^2$ belirli bir **popülasyona ve belirli bir çevreye** özgü bir orandır. Çevre homojenleştirilirse $\sigma^2_E$ küçülür ve $h^2$ yükselir; genetik çeşitlilik tükenirse $\sigma^2_A$ sıfıra yaklaşır ve $h^2$ düşer.
2. **“Seleksiyon yoğunluğunu ($i$) sürekli artırmak (ör. %0,1 seçmek) her zaman en iyi stratejidir.”**  
   *Eleştirel Analiz:* Aşırı dar seleksiyon etkin popülasyon büyüklüğünü ($N_e$) hızla küçültüp **akrabalı yetiştirme depresyonuna** ve yararlı nadir alellerin kaybına yol açar; uzun vadeli genetik kazanç durur.
3. **“Heterozis (melez azmanlığı) sadece tek bir süper genin sonucudur.”**  
   *Eleştirel Analiz:* Heterozis genellikle çok sayıda lokustaki dominans, aşırı dominans ve epistatik etkileşimlerin ortak ürünüdür; F2 kuşağında açılım nedeniyle bu kazancın büyük bölümü kaybolur.

---

## Öz Değerlendirme Soruları

1. **Dar anlamda ($h^2$) ile geniş anlamda ($H^2$) kalıtım derecesi arasındaki farkı, tohumla üreyen buğday ile klonal üreyen patates üzerinden açıklayın.**  
   *İpucu: Dominans ve epistatik bileşenlerin mayozla parçalanıp parçalanmamasını tartışın.*
2. **Bir popülasyonda çekinik hastalık aleli genotipinin sıklığı $q^2 = 0{,}04$ ise Hardy–Weinberg dengesine göre taşıyıcı bireylerin ($2pq$) oranı kaçtır?**  
   *İpucu: Önce $q = \sqrt{0{,}04} = 0{,}2$, sonra $p = 0{,}8$ bulun ve $2pq$'yu hesaplayın.*
3. **Islahçı denkleminde ($\Delta G = i \cdot r \cdot \sigma_A / L$) en hızlı ve sürdürülebilir iyileştirme kaldıracı neden çoğu zaman kuşak süresini ($L$) kısaltmaktır?**  
   *İpucu: Paydadaki küçülmenin genetik çeşitliliği ($N_e$) tüketmeden kazancı büyütmesini karşılaştırın.*
4. **Genotip×Çevre ($G \times E$) etkileşimi çok yüksek olduğunda ıslahçı tek lokasyonlu denemeyle neden hatalı çeşit seçer?**  
   *İpucu: Sıralama değişimi (*crossover interaction*) ve geniş/dar adaptasyon kavramlarını açıklayın.*
5. **Kalıtım derecesi $h^2 = 0{,}20$, $\sigma_P = 50$ ve $i = 1{,}40$ olan bir mısır popülasyonunda bir kuşaktaki beklenen seleksiyona yanıtı ($R$) bulun.**  
   *İpucu: $S = i \cdot \sigma_P$ ve $R = h^2 \cdot S$ adımlarını doğrulayın.*

---

## Kaynakça

- Falconer, D. S., & Mackay, T. F. C. (1996). *Introduction to Quantitative Genetics* (4th ed.). Longman.
- Bernardo, R. (2020). *Breeding for Quantitative Traits in Plants* (3rd ed.). Stemma Press.
- Stoskopf, N. C., Tomes, D. T., & Christie, B. R. (2019). *Plant Breeding: Theory and Practice*. CRC Press.
- Watson, A., et al. (2018). Speed breeding is a powerful tool to accelerate crop research and breeding. *Nature Plants*, 4, 23–29.
- Meuwissen, T. H. E., Hayes, B. J., & Goddard, M. E. (2001). Prediction of total genetic value using genome-wide dense marker maps. *Genetics*, 157(4), 1819–1829.
- Hallauer, A. R., Carena, M. J., & Miranda Filho, J. B. (2010). *Quantitative Genetics in Maize Breeding*. Springer.
