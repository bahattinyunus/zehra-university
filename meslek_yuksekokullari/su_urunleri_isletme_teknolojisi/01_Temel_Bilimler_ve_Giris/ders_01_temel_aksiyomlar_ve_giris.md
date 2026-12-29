[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Su Ürünleri İşletme Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Su Ürünleri İşletme Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Denizlerin ve iç suların bereketi sınırsız değildir; sürdürülebilir yetiştiricilik, su kalitesi bilimi ve soğuk zincir disipliniyle geleceğe taşınır.” — **Su Ürünleri Bilimi İlkesi***

Bu modül, **Su Ürünleri İşletme Teknolojisi** disiplinini ayakta tutan temel aksiyomları, su kalitesi ve çözünmüş oksijen yasalarını, yem dönüşüm verimliliğini (FCR), biyokütle/taşıma kapasitesi ilkelerini ve hasat sonrası soğuk zincir/gıda güvenliği (HACCP) kuramını bütüncül olarak tanıtır. Kademe 02–04 arasındaki kuluçkahane yönetimi, ağ kafes ve RAS (kapalı devre) sistemleri, balık hastalıkları ve su ürünleri işleme derslerinin tamamı bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Disiplinin Kapsamı

Su ürünleri işletmeciliği, sucul organizmaların biyolojik ihtiyaçlarıyla mühendislik, su kimyası, besleme ve gıda teknolojisinin kesiştiği uygulamalı bir üretim disiplinidir. Sektörün temel aksiyomları şunlardır:

1. **“Önce Suyu Yönet, Balığı Değil” Aksiyomu:** Karasal hayvancılıktan farklı olarak balıklar kendi solunum, boşaltım ve beslenme ortamının içinde yaşar. Su sıcaklığı, çözünmüş oksijen (DO), pH, amonyak/nitrit dengesi ve tuzluluk kontrol edilmeden hiçbir genetik potansiyel veya pahalı yem verimli çıktı üretmez.
2. **Taşıma Kapasitesi ve Ekosistem Dengesi Aksiyomu:** Bir havuzun veya kafesin stok yoğunluğu ($\text{kg/m}^3$), su değişim hızı, oksijenlendirme kapasitesi ve metabolik atık yüküyle sınırlıdır. Bu eşiğin aşılması stres, bağışıklık çöküşü, hastalık salgınları ve çevresel ötrofikasyon doğurur.
3. **Hasat Sonrası Soğuk Zincir ve İzlenebilirlik Aksiyomu:** Su ürünleri yüksek su aktivitesi ($a_w > 0,98$), nötr pH ve bol serbest aminoasit içeriği nedeniyle karasal etlerden çok daha hızlı bozulur. 0–2 °C aralığında kesintisiz soğuk zincir, hijyen ve HACCP prensipleri tüketicinin güvenliğini ve ürünün ticari değerini belirler.

<!-- uaos:gorsel -->
![Balık pazarı](../../../assets/lessons/fish_market.webp)

> **🔎 Kavram Odağı · Balık pazarı** — Balık pazarı veya balık hali, balık ve su ürünlerinin satıldığı bir pazar yeridir. Balıkçılar ve balık tüccarları arasında toptan ticarete, bireysel tüketicilere deniz ürünleri satışına veya her ikisine birden hizmet verebilir. Bir tür yaş pazar olan perakende balık pazarları, genellikle sokak yemekleri de satar. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bal%C4%B1k_pazar%C4%B1)
>
> *Görsel: Chris 73 · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tsukiji.FrozenTuna.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Su Kalitesi Yasaları, Yem Dönüşümü ve Biyokimyasal Modeller

### Henry Yasası ve Çözünmüş Oksijen (DO) Dinamiği
Suyun oksijen tutma kapasitesi, atmosferdeki kısmi basınçla doğru orantılı; **su sıcaklığı ve tuzluluk arttıkça ise ters orantılıdır**:

$$C_{\mathrm{O}_2} = k_H(T, S) \cdot P_{\mathrm{O}_2}$$

Soğuksu türleri (örneğin gökkuşağı alabalığı, *Oncorhynchus mykiss*) yüksek oksijen (≥ 7 mg/L) ve düşük sıcaklık (10–16 °C) isterken, ılıksu türleri (çipura, levrek, sazan) farklı termal ve tuzluluk pencerelerine uyumludur.

### Amonyak Toksisitesi ve Nitrifikasyon Döngüsü
Balıklar protein metabolizmasının atığı olarak solungaçlarından toplam amonyak azotu (**TAN**) salgılar. TAN iki formda bulunur: görece zararsız **amonyum ($\mathrm{NH}_4^+$)** ve hücre zarlarını hızla geçerek yüksek toksisite yaratan **iyonlaşmamış serbest amonyak ($\mathrm{NH}_3$)**. pH ve sıcaklık yükseldikçe denge tehlikeli $\mathrm{NH}_3$ yönüne kayar:

$$\mathrm{NH}_4^+ + \mathrm{OH}^- \rightleftharpoons \mathrm{NH}_3 + \mathrm{H}_2\mathrm{O}$$

Kapalı devre (RAS) sistemlerde biyofiltre bakterileri bu zehirli amonyağı önce **nitrite ($\mathrm{NO}_2^-$)**, ardından görece güvenli **nitrata ($\mathrm{NO}_3^-$)** okside eder (*Nitrosomonas* → *Nitrobacter/Nitrospira*).

### Yem Dönüşüm Oranı (FCR) ve Spesifik Büyüme Oranı (SGR)
İşletme kârlılığını ve çevresel azot/fosfor yükünü en net özetleyen iki performans metriği şunlardır:

$$\mathrm{FCR} = \frac{\text{Tüketilen Toplam Yem (kg)}}{\text{Kazanılan Canlı Ağırlık Artışı (kg)}}$$

$$\mathrm{SGR\ (\%/gün)} = \frac{\ln(W_t) - \ln(W_0)}{t} \times 100$$

Balıklar soğukkanlı (poikiloterm) olduklarından ve suda yerçekimine karşı çok daha az enerji harcadıklarından, iyi yönetilen bir işletmede FCR değeri **1,1–1,5** aralığında gerçekleşir; bu oran sığır veya küçükbaş besisine kıyasla olağanüstü yüksek yem etkinliği anlamına gelir.

### Başlıca Yetiştiricilik Türleri ve Kritik Su Kalitesi Parametreleri Tablosu

| Tür | Su Tipi | İdeal Sıcaklık (°C) | Minimum DO (mg/L) | İdeal pH | Tipik FCR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Gökkuşağı Alabalığı** | Tatlı su (soğuk) | 10–16 | ≥ 7,0 | 6,5–8,0 | 1,0–1,25 |
| **Levrek (*Dicentrarchus labrax*)** | Deniz / acı su | 18–24 | ≥ 5,5 | 7,5–8,3 | 1,4–1,7 |
| **Çipura (*Sparus aurata*)** | Deniz suyu | 18–26 | ≥ 5,0 | 7,5–8,3 | 1,5–1,8 |
| **Sazan (*Cyprinus carpio*)** | Tatlı su (ılık) | 20–28 | ≥ 4,0 | 6,5–8,5 | 1,5–2,0 |

---

## 3. Kavramsal Üretim ve Soğuk Zincir Akışı

```mermaid
flowchart LR
    A["Anaç & Kuluçkahane (Yavru Üretimi)"] --> B["Su Kalitesi & Stok Yoğunluğu Planı"]
    B --> C["Büyütme (Havuz / Kafes / RAS) & Yemleme"]
    C --> D["Biyogüvenlik, Hastalık İzlemi & Örnekleme"]
    D --> E["Hasat, Buzlama (0–2 °C) & İşleme (HACCP)"]
    E -->|"İzlenebilirlik & Soğuk Zincir"| F["Pazar / Tüketici"]
```

---

## 4. Adım Adım Uygulamalı Örnek Hesap: Alabalık İşletmesinde FCR, SGR ve Yem Maliyeti

**Senaryo:** Bir beton yarış kanalında (raceway) $V = 200\text{ m}^3$ suda 5.000 adet gökkuşağı alabalığı yetiştirilmektedir. Dönem başında ortalama balık ağırlığı $W_0 = 50\text{ g}$, $t = 90\text{ gün}$ sonunda ortalama ağırlık $W_t = 250\text{ g}$ ölçülmüştür. Ölüm oranı %4 olarak kaydedilmiş ve dönem boyunca toplam **1.150 kg** ekstrüde yem tüketilmiştir. Yem fiyatı 48 TL/kg'dır.

1. **Adım 1 — Başlangıç ve Bitiş Biyokütlesi:**
   - Başlangıç biyokütlesi: $B_0 = 5000 \times 0,050\text{ kg} = 250\text{ kg}$.
   - Dönem sonu canlı balık sayısı: $5000 \times (1 - 0,04) = 4800\text{ adet}$.
   - Dönem sonu biyokütlesi: $B_t = 4800 \times 0,250\text{ kg} = 1200\text{ kg}$.
   - Net stok yoğunluğu (hasat anında): $1200\text{ kg} / 200\text{ m}^3 = 6\text{ kg/m}^3$ (raceway için oldukça güvenli aralık).
2. **Adım 2 — Net Biyokütle Artışı ve FCR Hesabı:**
   - Net ağırlık kazancı: $\Delta B = 1200 - 250 = 950\text{ kg}$.
   - Yem Dönüşüm Oranı:
     $$\mathrm{FCR} = \frac{1150\text{ kg}}{950\text{ kg}} \approx 1,21$$
   Bu değer alabalık yetiştiriciliğinde **yüksek operasyonel verimlilik** gösterir. (Not: Ölüm kaynaklı biyokütle kaybı ekonomik FCR'yi yükselttiği için ölümlerin düşülmesi gerçekçi maliyeti verir.)
3. **Adım 3 — Spesifik Büyüme Oranı (SGR):**
   $$\mathrm{SGR} = \frac{\ln(250) - \ln(50)}{90} \times 100 = \frac{5,521 - 3,912}{90} \times 100 \approx 1,79\text{ \%/gün}$$
4. **Adım 4 — Kg Balık Başına Yem Maliyeti:**
   $$\text{Yem Maliyeti} = \mathrm{FCR} \times \text{Yem Fiyatı} = 1,21 \times 48\text{ TL/kg} \approx 58,08\text{ TL/kg canlı ağırlık kazancı}$$
   Su ürünleri işletmelerinde yem, toplam üretim maliyetinin **%55–70'ini** oluşturduğundan FCR'deki sadece 0,1'lik bir iyileşme binlerce kilogramlık yıllık üretimde büyük kârlılık farkı ve daha az azot/fosfor kirliliği yaratır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Balıklar daha hızlı büyüsün diye ne kadar çok yem atılırsa o kadar iyidir.”** *Eleştiri:* Yenmeyen yem hızla dibe çöker, bakteriyel parçalanma sırasında çözünmüş oksijeni tüketir, amonyak/hidrojen sülfür üretir ve FCR'yi patlatır. Aşırı yemleme hem ekonomik kayıp hem de su kalitesi çöküşüdür.
- **Yanılgı 2: “Toplam amonyak (TAN) tek başına toksisite ölçüsüdür.”** *Eleştiri:* 1 mg/L TAN, düşük pH ve soğuk suda zararsızken pH 8,5 ve 28 °C sıcak suda hızla ölümcül serbest amonyağa ($\mathrm{NH}_3$) dönüşür. Ölçüm mutlaka sıcaklık ve pH ile birlikte yorumlanmalıdır.
- **Yanılgı 3: “Buzdolabı (+4 °C) taze balık için yeterince soğuktur.”** *Eleştiri:* Deniz bakterileri (ör. *Shewanella*, *Photobacterium*) +4 °C'de hızla çoğalır. Taze balıkların raf ömrünü korumak için eriyen buz içinde **0–1 °C** sıcaklık aralığı ve drenajlı saklama şarttır.
- **Yanılgı 4: “Ekonomik FCR ile biyolojik FCR aynıdır.”** *Eleştiri:* Ölümler ve kaçışlar hesaba katılmadan yalnızca bireysel büyüme üzerinden hesaplanan biyolojik FCR olduğundan iyi görünebilir; işletmenin gerçek nakit verimliliğini ölümlerin dâhil edildiği ekonomik FCR belirler.

---

## 6. Öz Değerlendirme Soruları

1. **Yaz aylarında su sıcaklığı yükseldiğinde Henry yasasına göre alabalık havuzlarında neden oksijen krizi riski artar?** *(İpucu: Sıcaklıkla oksijen çözünürlüğü düşerken balığın metabolik hızı ve oksijen ihtiyacı artar.)*
2. **Aynı TAN değerine sahip iki havuzdan pH = 7,0 olan mı yoksa pH = 8,4 olan mı balıklar için daha tehlikelidir? Neden?** *(İpucu: İyonlaşmamış serbest amonyak $\mathrm{NH}_3$ dengesi.)*
3. **10.000 kg yem tüketerek 7.500 kg net canlı ağırlık kazanan bir işletmenin FCR değeri nedir ve bu değer yem maliyeti açısından ne ifade eder?** *(İpucu: $\mathrm{FCR} = \text{Yem} / \text{Kazanç}$.)*
4. **Hasat sonrası balık işlemede rigor mortis (ölüm sertliği) sürecinin uzatılması kaliteyi neden olumlu etkiler?** *(İpucu: Sıcaklık kontrolü, stres azaltma ve bakteriyel bozulma başlangıcı.)*
5. **Biyofiltre olgunlaşmadan yeni kurulan bir RAS (kapalı devre) tankına tam kapasite balık stoku konulmasının yaratacağı kimyasal zincir reaksiyonu açıklayın.** *(İpucu: Nitrifikasyon bakterileri ve amonyak/nitrit birikimi.)*

---

## Kaynakça

- **C. E. Boyd & C. S. Tucker** — *Pond Aquaculture Water Quality Management*: Su kalitesi kimyası ve oksijen yönetimi kanonu.
- **J. S. Lucas, P. C. Southgate & C. S. Tucker** — *Aquaculture: Farming Aquatic Animals and Plants*: Yetiştiricilik sistemleri ve tür biyolojisi.
- **M. B. Timmons & J. M. Ebeling** — *Recirculating Aquaculture*: RAS mühendisliği ve biyofiltre tasarımı.
- **FAO** — *The State of World Fisheries and Aquaculture (SOFIA)*: Küresel sürdürülebilirlik ve üretim standartları.
- **H. H. Huss** — *Assessment and Management of Seafood Safety and Quality*: Su ürünleri işleme, soğuk zincir ve HACCP rehberi.
