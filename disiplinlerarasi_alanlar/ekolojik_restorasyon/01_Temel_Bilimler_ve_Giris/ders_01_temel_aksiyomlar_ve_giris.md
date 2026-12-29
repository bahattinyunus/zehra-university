[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Ekolojik Restorasyon: Temel Aksiyomlar ve Kuramsal Giriş
### *Ekolojik Restorasyon · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğa yalnızca en sade ve en derin yasalarla konuşur; deney ise tek hakemdir.” — **Richard Feynman***

Bu modül, **Ekolojik Restorasyon** disiplinini ayakta tutan ekolojik aksiyomları, termodinamik ve madde döngüsü yasalarını, popülasyon/çeşitlilik modellerini ve saha doğrulama ilkelerini tanıtır. Uluslararası Ekolojik Restorasyon Derneği'nin (SER) tanımıyla ekolojik restorasyon; bozulmuş, tahrip edilmiş veya parçalanmış bir ekosistemin iyileşmesine yardımcı olma sürecidir. Bu alan salt ağaç dikmek veya manzara düzenlemek değildir; doğal süksesyon süreçlerini, toprak mikrobiyomunu, hidrolojik rejimleri ve besin ağı ilişkilerini ilk ilkelerden hareketle yeniden canlandırmayı hedefleyen uygulamalı bir yer sistemleri bilimidir. Kademe 02–04 arasındaki tüm toprak rehabilitasyonu, sulak alan onarımı ve izleme dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Ekolojik restorasyonun modern bilimsel temelleri, 1930'larda Aldo Leopold'un Wisconsin Üniversitesi Arboretumunda eski tarım arazilerini yerli uzun otlu çayırlara (tallgrass prairie) dönüştürme girişimiyle atıldı. 1960'lar ve 1970'lerde Eugene Odum'un ekosistem ekolojisi ve enerji akışı kuramı, C. S. Holling'in **ekolojik dayanıklılık (resilience)** kavramı ve Robert MacArthur ile Edward O. Wilson'ın **Ada Biyocoğrafyası Kuramı** disipline nicel çerçeve kazandırdı. 1987'de William Jordan'ın *"restorasyon ekolojisini ekolojik kuramın asit testi"* olarak tanımlamasıyla birlikte onarım projeleri, doğal ekosistemlerin gerçekten nasıl çalıştığını sınayan dev ölçekli saha deneylerine dönüştü. Birleşmiş Milletler'in 2021–2030 dönemini "Ekosistem Restorasyonu On Yılı" ilan etmesiyle alan, iklim değişikliğiyle mücadele ve biyoçeşitlilik koruma politikalarının merkezine yerleşmiştir.

Epistemolojik açıdan ekolojik restorasyon üç çekirdek bilimsel ilkeye yaslanır:

- **Gözlem, Referans Ekosistem ve Yanlışlanabilirlik:** Restorasyon hedeflerini öznel estetik tercihlere değil, bozulmamış bir **referans ekosistemin** (veya tarihsel ve geleceğe uyumlu iklim projeksiyonunun) ölçülebilir göstergelerine dayandırmak ve müdahaleleri kontrol parselleriyle sınamak.
- **Ölçekler Arası Bağlantı (Mikrobiyomdan Peyzaja):** Topraktaki rizosfer etkileşimlerini, su ve karbon akışlarını, bitki-tozlayıcı ağlarını ve havza/peyzaj ölçeğindeki habitat bağlantılılığını birlikte modellemek.
- **Ölçüm Belirsizliği ve Uyarlamalı Yönetim:** Doğal sistemler doğrusal değildir ve gecikmeli yanıt verir; bu nedenle her saha ölçümünü (biyokütle, tür zenginliği, toprak organik karbonu) örnekleme hatası ve güven aralığıyla raporlayıp çok yıllı izleme verisine göre planı güncellemek.

<!-- uaos:gorsel -->
![Yeniden ağaçlandırma](../../../assets/lessons/reforestation.webp)

> **🔎 Kavram Odağı · Yeniden ağaçlandırma** — Yeniden ağaçlandırma (zaman zaman yeniden ağaçlandırma), genellikle ormansızlaşma yoluyla tükenen mevcut ormanların ve ormanlık alanların (ağaçlandırma) doğal veya kasıtlı olarak yeniden stoklanmasıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Yeniden_a%C4%9Fa%C3%A7land%C4%B1rma)
>
> *Görsel: Arnofk · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Reforestation_6_year.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Termodinamik Sınırlar ve Karbon Birikimi Dinamiği

Her canlı ekosistem açık bir termodinamik sistemdir: güneş ışınımını kimyasal bağ enerjisine dönüştürerek yerel düzenini (düşük entropiyi) korur ve çevreye ısı yayar. Sürecin yönelimi Gibbs serbest enerjisiyle ($\Delta G = \Delta H - T\Delta S$) özetlenirken, foton enerjisi dalga-frekans yasasıyla ($v = \lambda f,\ E = hf$) fotosentetik aktif radyasyona ($400$–$700\,\mathrm{nm}$) bağlanır. Bozulan bir arazide toprak organik karbonunun ayrışması veya restorasyon sonrası biyokütlenin dengeye yaklaşması çoğunlukla birinci derece üstel kinetikle modellenir:

$$N(t) = N_0 e^{-\lambda t} \quad \text{(ayrışma)}, \qquad C(t) = C_{\max}\!\left(1 - e^{-kt}\right) \quad \text{(yeniden birikim)}$$

Burada $\lambda$ bozunma/ayrışma hız sabiti, $k$ yıllık yenilenme hız sabiti ve $C_{\max}$ ilgili iklim/toprak tipinin taşıyabileceği denge karbon kapasitesidir.

### Popülasyon Büyümesi, Taşıma Kapasitesi ve Tür-Alan Yasası

Bir öncü türün veya yeniden yerleştirilen yerel popülasyonun büyümesi sınırlı kaynaklar altında **lojistik büyüme denklemi** ile tanımlanır:

$$\frac{dN}{dt} = r N \left(1 - \frac{N}{K}\right)$$

Burada $r$ içsel büyüme hızı, $K$ ise habitatın taşıma kapasitesidir. Habitat parçalanması ve alan kaybının tür zenginliği ($S$) üzerindeki etkisi ise Arrhenius'un **tür-alan ilişkisi** ile öngörülür:

$$S = c A^z$$

$A$ habitat alanını, $z$ genellikle $0.15$–$0.35$ arasında değişen peyzaj bağımlı üssü gösterir. Bu yasa, $100\,\mathrm{ha}$'lık tek ve bütünlüklü bir koridorun neden aynı toplam alana sahip birbirinden kopuk on küçük parçadan daha fazla türü desteklediğini matematiksel olarak açıklar.

### Biyoçeşitlilik Ölçütleri (Shannon–Wiener İndeksi)

Bir restorasyon alanının yalnızca "kaç ağaç dikildiğiyle" değil, tür kompozisyonunun zenginliği ve eşitliğiyle (evenness) ölçülmesi gerekir. Bilgi kuramından uyarlanan **Shannon–Wiener Çeşitlilik İndeksi**:

$$H' = -\sum_{i=1}^{S} p_i \ln p_i, \qquad J' = \frac{H'}{\ln S}$$

Burada $p_i$, $i$. türün toplam birey sayısındaki oranını, $S$ toplam tür sayısını ve $J' \in [0, 1]$ Pielou eşitlik indeksini ifade eder. Tek türlü (monokültür) bir plantasyonda $p_1 = 1$ olduğundan $H' = 0$ çıkar; buna karşılık doğal bir karışık orman veya mera yüksek $H'$ ve dengeli $J'$ üretir.

### Restorasyon Yaklaşımlarının Karşılaştırması

| Yaklaşım | Müdahale Yoğunluğu | Ekolojik Zaman Ölçeği | Başlıca Risk | En Uygun Senaryo |
| :--- | :--- | :--- | :--- | :--- |
| **Pasif Restorasyon (Doğal Rejenerasyon)** | Düşük (baskıyı kaldırma) | Orta–uzun (10–40 yıl) | İstilacı türlerin baskınlaşması | Yakında sağlıklı tohum kaynağı varsa |
| **Yardımlı Doğal Rejenerasyon** | Orta (yabani ot, toprak, koruma) | Orta (5–20 yıl) | Yetersiz izleme/bakım | Kısmen bozulmuş ama dirençli alanlar |
| **Aktif Restorasyon (Yeniden Dikim / Re-introduksiyon)** | Yüksek (fide, tohum, mikrobiyom) | Kısa başlangıç, uzun olgunlaşma | Yanlış tür seçimi, yüksek maliyet | Ağır erozyon, maden, şiddetli parçalanma |
| **Alternatif / Yeni Ekosistem Tasarımı** | Çok yüksek (iklim uyumlu türler) | Uzun (sürekli uyum) | Geri dönüşsüz kompozisyon kayması | Geri döndürülemez kentsel/iklim eşiği |

---

## 3. Kavramsal Ekolojik Restorasyon Akışı

```mermaid
flowchart LR
    A["Referans Ekosistem & Teşhis"] --> B["Bozulma Baskısını Kaldırma"]
    B --> C["Abiyotik Onarım (Toprak / Hidroloji)"]
    C --> D["Biyotik Müdahale (Yerli Tür & Mikrobiyom)"]
    D --> E["Çok Yıllı İzleme (Biyoçeşitlilik / Karbon)"]
    E -->|"Uyarlamalı Yönetim"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Bozulmuş Havzada Çeşitlilik ve Karbon Analizi

**Problem:** Madencilik sonrası terk edilmiş $50\,\mathrm{ha}$'lık bir alanda iki farklı yeniden ağaçlandırma senaryosu ($5$. yıl sonu saha envanteri) karşılaştırılmaktadır. Ayrıca yeniden bitkilendirilen alanın $20$ yıl içinde ne kadar biyokütle karbonu biriktireceği tahmin edilecektir ($C_{\max} = 120\,\mathrm{tC/ha}$, $k = 0.08\,\mathrm{yıl^{-1}}$).

- **Senaryo A (Monokültür Plantasyon):** Toplam $1\,000$ ağaçtan $940$'ı tek tip hızlı büyüyen yabancı iğne yapraklı, $40$'ı yerli meşe, $20$'si yerli çalı ($S = 3$).
- **Senaryo B (Yerli Karma Restorasyon):** Toplam $1\,000$ ağaç/çalıdan $300$ meşe, $250$ gürgen, $200$ kızılcık, $150$ kuşburnu, $100$ ıhlamur ($S = 5$).

**Adım 1 — Shannon–Wiener İndeksi ($H'$) ve Eşitlik ($J'$) Hesabı:**
Senaryo A için oranlar: $p = (0.94, 0.04, 0.02)$.
$$H'_A = -(0.94\ln 0.94 + 0.04\ln 0.04 + 0.02\ln 0.02)$$
$$H'_A = -(-0.0582 - 0.1288 - 0.0782) = 0.265, \qquad J'_A = \frac{0.265}{\ln 3} = \frac{0.265}{1.099} \approx 0.24$$

Senaryo B için oranlar: $p = (0.30, 0.25, 0.20, 0.15, 0.10)$.
$$H'_B = -(0.30\ln 0.30 + 0.25\ln 0.25 + 0.20\ln 0.20 + 0.15\ln 0.15 + 0.10\ln 0.10)$$
$$H'_B = -(-0.3612 - 0.3466 - 0.3219 - 0.2846 - 0.2303) = 1.545, \qquad J'_B = \frac{1.545}{\ln 5} = \frac{1.545}{1.609} \approx 0.96$$

Sonuç: Senaryo B'nin çeşitlilik indeksi Senaryo A'nın yaklaşık $5.8$ katıdır; bu da kuraklık, böcek salgını veya mantar hastalığı karşısında çok daha yüksek ekolojik sigorta ve dayanıklılık (resilience) anlamına gelir.

**Adım 2 — $20$ Yıllık Karbon Birikimi Tahmini:**
Hektar başına biriken karbon:
$$C(20) = 120 \cdot \left(1 - e^{-0.08 \times 20}\right) = 120 \cdot \left(1 - e^{-1.6}\right) \approx 120 \times (1 - 0.2019) = 95.77\,\mathrm{tC/ha}$$
Tüm $50\,\mathrm{ha}$'lık saha için toplam karbon stoku $50 \times 95.77 \approx 4\,789\,\mathrm{tC}$ olur. (Karbondioksit eşdeğerine dönüştürmek için moleküler ağırlık oranı $44/12 \approx 3.67$ ile çarpılır: $\approx 17\,575\,\mathrm{tCO_2e}$.) Birim kontrolünde $k$ ($\mathrm{yıl^{-1}}$) ile $t$ ($\mathrm{yıl}$) boyutsuz bir üs oluşturur; $C(t)$ doğrudan $\mathrm{tC/ha}$ verir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Ağaç dikmek her ekosistemde en iyi restorasyon yöntemidir"
Doğal bozkırlar, maki alanları, savanlar ve turbalıklar (peatlands) yüksek biyoçeşitlilik ve dev yeraltı karbon stokları barındırır. Bu alanlara yabancı ağaç dikmek ("afforestation" yanılgısı), yerel endemik türleri yok eder, yeraltı su seviyesini düşürür ve yangın riskini şiddetlendirerek ekolojik restorasyon değil **ekolojik tahribat** yaratabilir.

### Yanılgı 2: "Dikilen fidan sayısı başarının ölçütüdür"
Pek çok kampanya "1 milyon fidan dikildi" manşetiyle sonuçlanır; ancak 3–5 yıl sonraki hayatta kalma oranı (survival rate), doğal gençleşme, toprak organik maddesi ve yerel fauna dönüşü ölçülmezse projenin gerçek etkisi belirsiz kalır. Gerçek başarı, 10–20 yıllık işlevsel ekosistem toparlanmasıyla değerlendirilir.

### Yanılgı 3: "Ekosistemler bozulmayı tersine çevirince otomatik olarak eski haline döner"
Birçok ekosistem **alternatif kararlı durumlar (alternative stable states)** ve **histerezis** sergiler. Ötrofikasyona uğramış bir göl veya tuzlanmış tarım toprağı, kirletici girdi durdurulsa bile iç geri bildirimler nedeniyle eski berrak/verimli haline kendiliğinden dönemeyebilir; eşiği aşmak için aktif abiyotik müdahale gerekir.

### Yanılgı 4: "Geçmiş iklim koşullarındaki tür listesi gelecekte de değişmeden çalışacaktır"
İklim değişikliği nedeniyle sıcaklık ve yağış rejimleri kaymaktadır. Yalnızca yüz yıl öncesinin dar tür listesini kopyalamak, yüzyıl ortasında kuraklık stresi altında çökecek kırılgan habitatlar yaratabilir; bu nedenle restorasyon tasarımında genetik çeşitlilik ve iklim-uyumlu ekotipler dikkate alınmalıdır.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Ekolojik Restorasyon* için referans ekosistem, süksesyon, dayanıklılık, histerezis, alternatif kararlı durum, taşıma kapasitesi ($K$), tür-alan yasası ($S = cA^z$), Shannon indeksi ($H'$), eşitlik ($J'$), toprak karbonu, mikoriza ve uyarlamalı yönetim kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Yukarıdaki örnekteki $S = cA^z$ yasasını ($z = 0.25$ varsayarak) kullanarak bir habitat alanının $\%90$ küçüldüğünde teorik olarak tür sayısının yaklaşık yüzde kaçının kaybedileceğini hesaplayın.
3. **Başlangıç Problemi:** Bir sulak alan restorasyonunda denge toprak karbonu $C_{\max} = 200\,\mathrm{tC/ha}$ ve $k = 0.05\,\mathrm{yıl^{-1}}$ ise karbon stokunun yarısına ($100\,\mathrm{tC/ha}$) ulaşmak kaç yıl sürer? (Adım adım çözün.)
4. **Literatür Özeti:** SER International Principles (Gann et al., 2019) belgesinin temel ilkeler özetini okuyup 300 kelimelik eleştirel değerlendirme yazın.

---

## 7. Öz Değerlendirme Soruları

1. **Ekolojik restorasyonda "yeniden ağaçlandırma" (reforestation) ile doğal bir bozkıra "ağaç dikimi" (afforestation) arasındaki kritik ekolojik fark nedir?**  
   *İpucu:* Ekosistemin tarihsel ve biyoklimatik olarak orman olup olmadığını, albedo ve su döngüsü etkileriyle birlikte açıklayın.
2. **Shannon–Wiener indeksinin ($H'$) yüksek çıkması tek başına bir alanın yerli biyoçeşitlilik açısından sağlıklı olduğunu kanıtlar mı?**  
   *İpucu:* İstilacı/egzotik türlerin çeşitlilik skorunu yapay olarak şişirebileceği gerçeğini düşünün.
3. **Bir gölde histerezis etkisi gözlenmesi restorasyon planlamasını nasıl değiştirir?**  
   *İpucu:* Sadece baskıyı azaltmak yetmeyebilir; iç geri bildirimleri kırmak için aktif müdahale (ör. dip çamuru/besin yönetimi) gerekir.
4. **Tür-alan ilişkisinde ($S = cA^z$) neden tek büyük bir doğa parçası aynı toplam alandaki kopuk küçük parçalardan daha dayanıklıdır?**  
   *İpucu:* Kenar etkisinin azalması, minimum yaşayabilir popülasyon boyutu ve göç/yeniden kolonileşme olasılığı.
5. **Biyokütle karbonunu ($1\,\mathrm{tC}$) karbondioksit eşdeğerine ($\mathrm{tCO_2e}$) çevirirken neden $3.67$ ($44/12$) katsayısı kullanılır?**  
   *İpucu:* Karbonun ($12\,\mathrm{g/mol}$) ve karbondioksitin ($12 + 2\times 16 = 44\,\mathrm{g/mol}$) mol kütleleri oranı.

---

## Kaynakça

- **G. D. Gann et al. (SER)** — *International principles and standards for the practice of ecological restoration* (Restoration Ecology, 2019): Küresel restorasyon standardı ve 8 çekirdek ilke.
- **A. F. Clewell & J. Aronson** — *Ecological Restoration: Principles, Values, and Structure of an Emerging Profession* (2. Baskı, Island Press, 2013).
- **F. S. Chapin III, P. A. Matson & P. M. Vitousek** — *Principles of Terrestrial Ecosystem Ecology* (2. Baskı, Springer): Enerji akışı, karbon ve besin döngüleri.
- **N. A. Campbell & J. B. Reece** — *Campbell Biology*: Modern ekoloji ve popülasyon dinamikleri temelleri.
- **M. Scheffer et al.** — *Catastrophic shifts in ecosystems* (Nature, 2001): Alternatif kararlı durumlar ve ekolojik eşikler.
