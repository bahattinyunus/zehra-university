[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Un ve Unlu Mamuller Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Un ve Unlu Mamuller Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Ekmek, su, un, maya ve tuzun basit bir karışımı gibi görünür; oysa gerçekte protein kimyası, enzim biyolojisi ve termodinamik ısı transferinin başyapıtıdır.” — **Tahıl Teknolojisi İlkesi***

Bu modül, **Un ve Unlu Mamuller Teknolojisi** disiplinini ayakta tutan temel aksiyomları, buğday ununun kimyasal bileşimini ve glüten ağını, fırıncılık yüzdesi (Baker's Percentage) matematiğini, reolojik kalite parametrelerini (Farinograf, Alveograf, Düşme Sayısı) ve pişirme/bayatlama kimyasını bütüncül olarak tanıtır. Kademe 02–04 arasındaki değirmencilik, hamur işleme, fermentasyon teknolojisi, pastacılık, makarna ve gıda güvenliği dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Disiplinin Kapsamı

Un ve unlu mamuller teknolojisi, tarımsal bir hammadde olan tahıl tanesinin standartlaştırılmış, güvenli, besleyici ve yüksek duyusal kaliteli ürünlere dönüştürülmesini konu alır. Üç temel aksiyom geçerlidir:

1. **Glüten Ağı ve Viscoelastik Denge Aksiyomu:** Buğday ununu diğer tahıllardan ayıran özellik, su ve mekanik yoğurma altında **gliadin** (uzayabilirlik/viskozite) ve **glütenin** (elastikiyet/direnç) proteinlerinin disülfit bağlarıyla ($\text{-S-S-}$) üç boyutlu viskoelastik **glüten ağı** oluşturmasıdır. Bu ağ, maya fermentasyonunda üretilen $\mathrm{CO}_2$ gazını tutarak ekmeğin kabarmasını sağlar.
2. **Fırıncılık Yüzdesi (Un = %100) Aksiyomu:** Reçetelerin ölçeklenebilir, kıyaslanabilir ve hatasız yönetilmesi için tüm bileşenler toplam ağırlığa göre değil, **toplam un ağırlığı %100 kabul edilerek** oranlanır.
3. **Su, Sıcaklık ve Zaman (Fermentasyon Üçgeni) Aksiyomu:** Enzimatik aktivite (alfa- ve beta-amilaz), maya metabolizması ve glüten gelişimi sıcaklık ve süreye üstel bağlıdır. Hedef hamur sıcaklığı kontrol edilmeden seri üretimde kalite tutarlılığı sağlanamaz.

<!-- uaos:gorsel -->
![Un](../../../assets/lessons/flour.webp)

> **🔎 Kavram Odağı · Un** — Un, tahılların öğütülmesiyle elde edilen ince toza verilen addır. Başta ekmek ve hamur işleri olmak üzere pek çok gıdanın temel bileşenidir. Genellikle buğdaydan elde edilen toza sadece un denir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Un)
>
> *Görsel: Tiia Monto · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Soy_powder.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Tahıl Kimyası, Fırıncılık Yüzdesi ve Reolojik Standartlar

### Türk Gıda Kodeksi Un Tipleri (Kül İçeriği Bazında)
Buğday tanesinin endosperm kısmı düşük kül (%0,4–0,5), kepek ve rüşeym kısmı ise yüksek kül (mineral) içerir. Un tipi numarası arttıkça ekstraksiyon oranı ve kepek payı artar:
- **Tip 550 (Baklavalık/Pastalık/Özel Amaçlı):** Kül ≤ %0,55 (kuru madde esasında); ince yapı ve düşük renk.
- **Tip 650 (Ekmeklik Un):** Kül ≤ %0,65; dengeli glüten ve iyi hacim.
- **Tip 850 / Tam Buğday:** Yüksek lif, vitamin ve mineral; daha yüksek su kaldırma ama daha hassas glüten ağı.

### Fırıncılık Yüzdesi ve Hedef Hamur Sıcaklığı Denklemleri
$$\text{Bileşen Fırıncılık Yüzdesi (\%)} = \frac{\text{Bileşen Ağırlığı}}{\text{Toplam Un Ağırlığı}} \times 100$$

Mekanik yoğurmada sürtünme ısısını dengeleyip istenen hamur sıcaklığına (**DDT — Desired Dough Temperature**, ekmekte tipik olarak 24–26 °C) ulaşmak için gerekli **su sıcaklığı** şu pratik denklemle hesaplanır:

$$T_{\text{su}} = (3 \times \mathrm{DDT}) - (T_{\text{un}} + T_{\text{ortam}} + T_{\text{sürtünme}})$$

*(Not: Ön hamur/ekşi maya kullanılıyorsa çarpan 3 yerine 4 olur ve ön hamur sıcaklığı çıkarılır.)*

### Başlıca Un Kalite Testleri ve Uygulama Aralıkları Tablosu

| Analiz / Test | Ölçtüğü Özellik | Tipik Ekmeklik Değer | Operasyonel Anlamı |
| :--- | :--- | :--- | :--- |
| **Protein (%)** | Toplam azotlu madde (glüten potansiyeli) | %11,5–13,5 | Düşükse hacim düşer; aşırı yüksekse sert ekmek |
| **Yaş Glüten (%)** | Yıkanabilir elastik protein kütlesi | %26–32 | Gaz tutma ve yoğurma toleransı |
| **Düşme Sayısı (Falling Number)** | $\alpha$-amilaz enzim aktivitesi | 250–350 sn | < 200 sn: yapışkan hamur; > 400 sn: kuru, az renkli kabuk |
| **Farinograf Su Kaldırma (%)** | 500 BU kıvamına ulaşmak için gereken su | %58–65 | Ekmek randımanını doğrudan belirler |
| **Alveograf ($P/L$ ve $W$)** | Direnç/uzayabilirlik oranı ve hamur enerjisi | $P/L$: 0,5–0,8; $W$: 220–300 | Uzun fermantasyon ve endüstriyel hat dayanımı |

### Pişirme ve Bayatlama Kimyası
Fırında hamur ısındıkça önce **nişasta jelatinizasyonu** (~60–65 °C) ve **protein koagülasyonu** (~70–80 °C) gerçekleşerek süngerimsi ekmek içi yapısı sabitlenir. Kabuk yüzeyinde ~140 °C üzerinde **Maillard reaksiyonu** (indirgen şeker + aminoasit) ve karamelizasyon altın-kahverengi renk ile karakteristik ekmek aromasını oluşturur. Soğuma ve depolama sırasında ise **bayatlama** (esas olarak nem kaybı değil, jelatinize olmuş amilopektinin kristalleşerek **retrogradasyonu**) meydana gelir.

---

## 3. Kavramsal Değirmencilik ve Fırın Üretim Akışı

```mermaid
flowchart LR
    A["Buğday Kabul, Temizleme & Tavlama"] --> B["Öğütme & Un Kalite Kontrol (Kül / FN)"]
    B --> C["Tartım (Baker's %) & Yoğurma (Glüten)"]
    C --> D["Bulk Fermentasyon, Bölme & Şekillendirme"]
    D --> E["Son Fermantasyon & Buharlı Pişirme"]
    E -->|"Soğutma, Ambalaj & HACCP"| F["Raf Ömrü & Duyusal Kontrol"]
```

---

## 4. Adım Adım Uygulamalı Hesaplama: Ekmek Reçetesinin Ölçeklenmesi ve Su Sıcaklığı

**Senaryo:** Bir fırın, aşağıdaki fırıncılık yüzdesine sahip standart beyaz ekmek reçetesinden toplam **90 kg hamur** üretecektir:
- Un: **%100** | Su: **%64** | Tuz: **%2,0** | Yaş Maya: **%2,5** | Şeker/Malt: **%1,5**

Ayrıca un sıcaklığı $T_{\text{un}} = 22\text{ °C}$, ortam sıcaklığı $T_{\text{ortam}} = 25\text{ °C}$, spiral mikserin sürtünme ısısı faktörü $T_{\text{sürtünme}} = 8\text{ °C}$ ve hedef hamur sıcaklığı $\mathrm{DDT} = 25\text{ °C}$ olarak belirlenmiştir.

1. **Adım 1 — Toplam Fırıncılık Yüzdesi:**
   $$100 + 64 + 2,0 + 2,5 + 1,5 = \mathbf{\%170}$$
2. **Adım 2 — Gerekli Un Ağırlığı ve Bileşenlerin Hesabı:**
   - Un ağırlığı: $\frac{90\text{ kg}}{1,70} \approx \mathbf{52,94\text{ kg}}$.
   - Su: $52,94 \times 0,64 = \mathbf{33,88\text{ kg}}$ (yaklaşık litre).
   - Tuz: $52,94 \times 0,020 = \mathbf{1,06\text{ kg}}$.
   - Yaş Maya: $52,94 \times 0,025 = \mathbf{1,32\text{ kg}}$.
   - Şeker/Malt: $52,94 \times 0,015 = \mathbf{0,79\text{ kg}}$.
   - *Toplam Kontrolü:* $52,94 + 33,88 + 1,06 + 1,32 + 0,79 = \mathbf{89,99\text{ kg} \approx 90,0\text{ kg}}$. ✓
3. **Adım 3 — Hedef Su Sıcaklığı Hesabı:**
   $$T_{\text{su}} = (3 \times 25) - (22 + 25 + 8) = 75 - 55 = \mathbf{20\text{ °C}}$$
   Yaz aylarında ortam 32 °C ve un 26 °C olsaydı $T_{\text{su}} = 75 - (26 + 32 + 8) = 9\text{ °C}$ soğuk su (hatta buz-su karışımı) gerekecekti!
4. **Adım 4 — Pişirme Kaybı ve Ekmek Randımanı:** Pişirme sırasında ortalama %13 ağırlık kaybı varsayılırsa 90 kg hamurdan $90 \times 0,87 = 78,3\text{ kg}$ pişmiş ekmek (yaklaşık 260–310 adet 250–300 g ekmek) elde edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Ekmek bayatlaması yalnızca su kaybedip kurumasından kaynaklanır.”** *Eleştiri:* Ağzı tamamen kapalı bir poşette nem kaybetmeyen ekmek bile sertleşir; çünkü temel kimyasal olay **nişasta (amilopektin) retrogradasyonudur**. Hatta +4 °C buzdolabı sıcaklığı retrogradasyonu **en hızlı** tetikleyen bölgedir!
- **Yanılgı 2: “En düşük kül oranlı un (ör. Tip 550) her zaman en kaliteli ekmeklik undur.”** *Eleştiri:* Tip numarası sadece kepek/mineral miktarını gösterir, protein kalitesini veya glüten gücünü değil. Kek/bisküvi için zayıf proteinli Tip 550 istenirken ekmek için güçlü glütenli Tip 650/850 uygundur.
- **Yanılgı 3: “Tuz yalnızca lezzet verir; çıkarılırsa hamur etkilenmez.”** *Eleştiri:* Tuz, glüten ağını güçlendirip sıkılaştırır, maya hızını dengeler ve kabuk rengini destekler. Tuzsuz hamur yapışkan, kontrolsüz hızla kabaran ve çabuk çöken bir yapı verir.
- **Yanılgı 4: “Düşme sayısı (Falling Number) ne kadar düşükse un o kadar iyidir.”** *Eleştiri:* 150 sn altındaki düşük düşme sayısı, buğdayın tarlada çimlendiğini ve aşırı $\alpha$-amilaz içerdiğini gösterir; hamur pişerken şekere parçalanıp içi yapışkan, basık ekmek üretir.

---

## 6. Öz Değerlendirme Soruları

1. **Glüten ağını oluşturan iki temel protein grubunun (gliadin ve glütenin) hamurun fiziksel davranışındaki rollerini karşılaştırın.** *(İpucu: Uzayabilirlik/viskozite vs. elastikiyet/direnç.)*
2. **Toplam fırıncılık yüzdesi %165 olan bir reçeteden 33 kg hamur üretmek için kaç kg un kullanmalısınız?** *(İpucu: $33 / 1,65$.)*
3. **$\mathrm{DDT} = 24\text{ °C}$, un sıcaklığı $23\text{ °C}$, ortam sıcaklığı $28\text{ °C}$ ve sürtünme ısısı $9\text{ °C}$ ise kullanılacak su sıcaklığı kaç °C olmalıdır?** *(İpucu: $(3 \times \mathrm{DDT}) - (T_{\text{un}} + T_{\text{ortam}} + T_{\text{sürtünme}})$.)*
4. **Taze ekmeği neden buzdolabında (+4 °C) saklamak oda sıcaklığı veya derin dondurucuya (-18 °C) göre daha hızlı bayatlamaya yol açar?** *(İpucu: Amilopektin retrogradasyonunun maksimum hız sıcaklığı.)*
5. **Alveograf testinde $P/L$ oranı çok yüksek (ör. 1,5) ve çok düşük (ör. 0,3) unların ekmek ve börek/yufka üretiminde yaratacağı davranış farklarını açıklayın.** *(İpucu: Sert/kısa hamur vs. aşırı gevşek/yayılmaya eğilimli hamur.)*

---

## Kaynakça

- **J. A. Delcour & R. C. Hoseney** — *Principles of Cereal Science and Technology*: Tahıl kimyası ve reoloji kanonu.
- **S. P. Cauvain** — *Technology of Breadmaking*: Endüstriyel ekmekçilik ve fermentasyon kontrolü.
- **R. M. Suas** — *Advanced Bread and Pastry*: Fırıncılık yüzdesi ve DDT hesaplamaları.
- **E. J. Pyler & L. A. Gorton** — *Baking Science & Technology*: Un, enzim, pişirme ve bayatlama bilimi.
- **Türk Gıda Kodeksi** — *Buğday Unu Tebliği* ve *Ekmek ve Ekmek Çeşitleri Tebliği*.
