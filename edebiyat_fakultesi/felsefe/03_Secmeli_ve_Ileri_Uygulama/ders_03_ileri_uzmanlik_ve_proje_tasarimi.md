[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 İleri Felsefe Uzmanlıkları: Yapay Zekâ Etiği, Biçimsel Epistemoloji ve Proje Tasarımı

### *Felsefe · Kademe 03 Ders ve Uygulama Modülü*

> *“Teknoloji ne iyi ne kötüdür; ama tarafsız da değildir.”* — **Melvin Kranzberg (Kranzberg'in Birinci Yasası)**

---

## 🎯 Modül Hedefi

Bu ileri düzey seçmeli ve uygulama modülü, klasik felsefi araçları çağdaş disiplinlerarası sorunlara uyarlar. Öğrenciler; **Yapay Zekâ ve Algoritmik Etik**, **Biçimsel (Bayesçi) Epistemoloji**, **Politik Felsefe ve Dağıtıcı Adalet** veya **Biyoetik** uzmanlık hatlarından birini seçerek orijinal bir kavramsal/normatif bitirme projesi (makale veya politika etik çerçevesi) tasarlar.

<!-- uaos:gorsel -->
![Immanuel Kant](../../../assets/lessons/immanuel_kant.webp)

> **🔎 Kavram Odağı · Immanuel Kant** — Immanuel Kant (22 Nisan 1724 - 12 Şubat 1804), Prusya kökenli Alman filozof. Alman felsefesinin kurucu isimlerinden biri olmuş, Aydınlanma Çağı ve felsefe tarihinin kendisinden sonraki dönemini belirgin olarak etkilemiştir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Immanuel_Kant)
>
> *Görsel: Johann Gottlieb Becker (1720-1782) · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Immanuel_Kant_-_Gemaelde_1.jpg)*
<!-- /uaos:gorsel -->

---

## 🧭 İleri Uzmanlık Hatları ve Karşılaştırmalı Matris

| Uzmanlık Hattı | Çekirdek Problemler | Temel Yöntem / Araçlar | İlgili Disiplinler |
| :--- | :--- | :--- | :--- |
| **Yapay Zekâ Etiği & Hizalama** | Değer hizalama (*alignment*), algoritmik adalet, otonom sistemlerde ahlaki sorumluluk boşluğu (*responsibility gap*). | Kavramsal mühendislik, deontolojik/sonuççu kısıt modellemesi, etik etki değerlendirmesi. | Bilgisayar Bilimleri, Hukuk, Kamu Politikası |
| **Biçimsel Epistemoloji** | İnanç dereceleri (*credences*), Bayesçi güncelleme, epistemik fayda, karar kuramı. | Olasılık aksiyomları, Hollanda Bahsi (*Dutch Book*) argümanları, modal/epistemik mantık. | Matematik, İstatistik, İktisat |
| **Politik Felsefe & Adalet** | Rawlsçı *bilgisizlik peçesi*, yetenek yaklaşımı (Sen/Nussbaum), küresel ve iklim adaleti. | Düşünsel bağdaşım (*reflective equilibrium*), sözleşmeci argümantasyon. | Siyaset Bilimi, İktisat, Hukuk |
| **Biyoetik & Nöroetik** | Genetik müdahale (CRISPR), bilişsel geliştirme, beyin-bilgisayar arayüzleri, yaşam sonu kararları. | İlke temelli analiz (özerklik, zarar vermeme, yararlılık, adalet), vaka etiği (*casuistry*). | Tıp, Biyoloji, Nörobilim |

---

## 🧮 Biçimsel Epistemoloji Uygulaması: Bayesçi İnanç Güncelleme

Biçimsel epistemolojide rasyonel bir failin bir $H$ hipotezine dair inanç derecesi (*credence*), $P(H) \in [0, 1]$, yeni bir $E$ kanıtı elde edildiğinde **Bayes Teoremi** uyarınca güncellenir:

$$P(H \mid E) = \frac{P(E \mid H)\, P(H)}{P(E \mid H)\, P(H) + P(E \mid \neg H)\, P(\neg H)}$$

- **Tutarlılık Koşulu (Dutch Book Teoremi):** İnanç dereceleri Kolmogorov olasılık aksiyomlarını ihlal eden bir fail, kesin zararla sonuçlanacak bir bahis dizisine rasyonel olarak rıza göstermek zorunda kalır.
- **YZ Etiği Bağlantısı:** Algoritmik karar destek sistemlerinde (ör. kredi skorlama veya tıbbi triyaj) *istatistiksel parite* ile *kalibrasyon* ölçütlerinin aynı anda sağlanamaması (Chouldechova–Kleinberg İmkânsızlık Teoremi), normatif adalet kuramlarının biçimsel modellere tercüme edilmesini zorunlu kılar.

---

## 🏗️ Bitirme Projesi (Capstone) Tasarım Planı ve Değerlendirme Rubriği

Öğrenciler, Kademe 03 sonunda **4.500–6.000 kelimelik** özgün bir felsefi araştırma makalesi veya **Uygulamalı Etik Tasarım Dosyası** (ör. bir büyük dil modeli veya otonom araç politikası için normatif yönetişim raporu) sunar.

### Proje Yapısı
1. **Problem Tanımı ve Tez (Abstract & Thesis):** Net, savunulabilir ve falsifiye edilebilir felsefi iddia.
2. **Literatür Haritası:** Güncel tartışmadaki en az 3 rakip pozisyonun iyi niyet ilkesiyle (*principle of charity*) sunumu.
3. **Özgün Argüman İnşası:** Biçimsel veya analitik olarak yapılandırılmış öncül-sonuç zinciri.
4. **En Güçlü İtirazlar ve Yanıtlar:** Kendi tezine yöneltilebilecek en az 2 güçlü karşı-argümanın ("steel-man") dürüstçe çürütülmesi veya kapsam daraltması.

### Değerlendirme Rubriği

| Değerlendirme Ölçütü | Ağırlık | Üstün Başarı (90–100) Göstergesi |
| :--- | :---: | :--- |
| **Tez Netliği ve Özgünlük** | %25 | Kavramsal boşluğu kesin saptar; özgün ayrım veya sentez sunar. |
| **Argüman Geçerliliği ve Tutarlılık** | %30 | Gizli öncüller açık edilir; mantıksal sıçrama veya safsata bulunmaz. |
| **Karşı-Argüman ve Diyalektik Derinlik** | %25 | Rakip kuramlar en güçlü biçimleriyle ele alınır ve ikna edici yanıtlar verilir. |
| **Literatür Hakimiyeti ve Yazım Kalitesi** | %20 | Birincil metinlere ve güncel hakemli makalelere hatasız atıf; berrak akademik üslup. |

---

## 🧩 Çözümlü Uygulamalı Vaka: Bayesçi Güncelleme ve Algoritmik Adalet İkilemi

**Senaryo (Tıbbi Triyaj & Biçimsel Epistemoloji):** Bir hastanede kullanılan yapay zekâ tabanlı erken tanı testi nadir bir hastalığı ($H$) tespit etmektedir:
- Hastalığın toplumda görülme sıklığı (*prior*): $P(H) = 0{,}01$ (`%1`), sağlıklı olma: $P(\neg H) = 0{,}99$.
- Testin duyarlılığı (*sensitivity*): $P(E \mid H) = 0{,}95$.
- Yanlış pozitif oranı (*false positive*): $P(E \mid \neg H) = 0{,}05$.

**Soru:** Pozitif test sonucu ($E$) gelen bir hastanın **gerçekten hasta olma** inanç derecesi (*posterior credence*) $P(H \mid E)$ nedir?

**Çözüm (Bayes Teoremi):**
$$P(E) = P(E \mid H)P(H) + P(E \mid \neg H)P(\neg H) = (0{,}95)(0{,}01) + (0{,}05)(0{,}99) = 0{,}0095 + 0{,}0495 = 0{,}0590$$
$$P(H \mid E) = \frac{0{,}0095}{0{,}0590} \approx \mathbf{0{,}1610\; (\%16{,}1)}$$

**Felsefi ve Normatif Çıkarım:**
- Pozitif test alan bir kişinin gerçekten hasta olma olasılığı yalnızca **`%16,1`**'dir (baz oran ihmali / *base-rate fallacy*).
- Bu sonuç, **biyoetikte özerklik ve zarar vermeme** ilkeleri açısından hastaya otomatik ve geri dönüşsüz müdahale yapılmaması, mutlaka doğrulayıcı ikinci test ve insan hekim gözetimi (*human-in-the-loop*) gerektiğini kanıtlar.
- Ayrıca iki farklı demografik grupta baz oranlar farklıysa, aynı risk skorunun hem **kalibrasyonu** hem **yanlış pozitif oranı eşitliğini** aynı anda sağlaması matematiksel olarak imkânsızdır (Chouldechova–Kleinberg); dolayısıyla hangi adalet ölçütünün seçileceği salt mühendislik değil, **normatif bir felsefi karardır**.

---

## ❓ Öz Değerlendirme Soruları

1. **Hollanda Bahsi (*Dutch Book*) teoremi, inanç derecelerinin neden Kolmogorov olasılık aksiyomlarına uyması gerektiğini rasyonellik açısından nasıl savunur?**
2. **Chouldechova–Kleinberg İmkânsızlık Teoremi ışığında, bir kredi skorlama algoritmasının 'matematiksel olarak tamamen tarafsız' olabileceği iddiasını eleştiriniz.**
3. **Rawls'un *bilgisizlik peçesi* (*veil of ignorance*) düşünce deneyini üretken yapay zekâ telif ve veri paylaşım politikalarına nasıl uyarlarsınız?**
4. **Otonom sistemlerde Matthias'ın tanımladığı *sorumluluk boşluğu* (*responsibility gap*) problemini deontolojik ve sonuççu etik açısından karşılaştırınız.**
5. **Bitirme projenizde kendi tezinize yönelik bir itirazı *steel-man* tekniğiyle güçlendirmenin argümanın akademik dayanıklılığına katkısı nedir?**

---

## Kaynakça

- Rawls, J. (1971). *A Theory of Justice*. Harvard University Press.
- Sen, A. (2009). *The Idea of Justice*. Harvard University Press.
- Beauchamp, T. L., & Childress, J. F. (2019). *Principles of Biomedical Ethics* (8th ed.). Oxford University Press.
- Chouldechova, A. (2017). Fair prediction with disparate impact: A study of bias in recidivism prediction instruments. *Big Data*, 5(2), 153–163.
- Titelbaum, M. G. (2022). *Fundamentals of Bayesian Epistemology*. Oxford University Press.
- Floridi, L., & Cowls, J. (2019). A unified framework of five principles for AI in society. *Harvard Data Science Review*, 1(1).
