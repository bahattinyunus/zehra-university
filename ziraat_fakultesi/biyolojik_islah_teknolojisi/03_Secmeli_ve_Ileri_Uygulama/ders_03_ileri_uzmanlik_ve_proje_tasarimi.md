[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ✂️ CRISPR Genom Düzenleme, Hızlandırılmış Islah ve İklime Dayanıklı Çeşit Projesi

### *Biyolojik Islah Teknolojisi · Kademe 03 Ders ve Uygulama Modülü*

> *“İklim değişikliği karşısında gıda güvenliği, ıslah döngüsünü on yıllardan birkaç yıla indirebilmemize bağlıdır.”* — **Lee Hickey (uyarlama)**

Klasik bitki ıslahında yeni ve istikrarlı bir çeşidin melezlemeden çiftçinin tarlasına ulaşması genellikle **8 ila 12 yıl** sürer. Oysa küresel ısınma, ani kuraklık dalgaları, yeni toprak tuzluluğu kuşakları ve hızla evrimleşen fungal/viral patojenler bu zaman lüksünü ortadan kaldırmaktadır. Kademe 03, bu darboğazı kırmak için üç dönüştürücü teknolojiyi — **CRISPR-Cas genom düzenleme**, **hızlandırılmış ıslah (*speed breeding*)** ve **İHA/sensör tabanlı yüksek verimli fenotipleme (HTP)** — tek bir entegre ıslah hattında ve ulusal biyogüvenlik hukuku sınırları içinde birleştirir.

---

## 1. İleri Uzmanlaşma Odakları

Modern bir ıslah programında tek başına moleküler biyoloji veya tek başına tarla agronomisi yeterli değildir; biyoinformatik, kontrollü çevre mühendisliği, görüntü işleme ve yasal düzenleme bilgisinin senkronize edilmesi gerekir.

| Uzmanlaşma Alanı | Problem Uzayı | Araç Seti | Beklenen Çıktı |
| :--- | :--- | :--- | :--- |
| **CRISPR-Cas Genom Düzenleme** | Hedef gen nakavtı, baz düzenleme ve hedef dışı etki kontrolü | `CRISPOR`, `CHOPCHOP`, `Benchling` | gRNA tasarım ve doğrulama raporu |
| **Hızlandırılmış Islah** | Kontrollü ortamda kuşak süresini kısaltma | LED iklim odası, 22/2 fotoperiyot | Yılda 4–6 kuşak protokolü |
| **Yüksek Verimli Fenotipleme** | İHA ve multispektral görüntüyle bitki özelliği ölçümü | `NDVI`, `OpenDroneMap`, `PlantCV` | Otomatik fenotip veri hattı |
| **Abiyotik Stres Islahı** | Kuraklık, tuzluluk ve sıcaklık toleransı | Fizyolojik markörler, GWAS | Stres toleranslı hat seçimi |

<!-- uaos:gorsel -->
![Melez](../../../assets/lessons/hybrid_biology.webp)

> **🔎 Kavram Odağı · Melez** — Melez, hibrid olarak da bilinir, iki farklı hayvanın veya bitkinin birleşmesinden ortaya çıkan yeni tür. Farklı türler arasında gerçekleştirilen hibridler dölverimsiz, kısır hayvanlardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Melez_%28biyoloji%29)
>
> *Görsel: w:User:Dario u / User:Dario urruty · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Juancito.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal ve Biyoteknolojik Derinlik

### 2.1 CRISPR-Cas9/Cas12a Düzenleme ve Hedef Dışı (Off-Target) Riski
CRISPR sisteminde yaklaşık 20 nükleotidlik rehber RNA (**gRNA**), genomda bitişiğinde uygun **PAM** dizisi (*SpCas9* için `5'-NGG-3'`) bulunan hedef DNA bölgesine yönelerek çift zincir kırığı (DSB) oluşturur. Hücre bu kırığı çoğunlukla iki yolla onarır:
- **NHEJ (Homolog Olmayan Uç Birleştirme):** Hata eğilimli bir onarım yoludur; küçük ekleme/silmeler (*indel*) oluşturarak okuma çerçevesini kaydırır ve hedef genin işlevini kapatır (**nakavt / knockout** — ör. kuraklıkta stoma kaybını artıran negatif düzenleyici genlerin susturulması).
- **HDR (Homoloji Yönlendirmeli Onarım):** Verilen kalıp DNA yardımıyla hassas nokta değişikliği veya gen ekleme sağlar; ancak bitkilerde etkinliği genellikle NHEJ’den çok daha düşüktür. Bu yüzden tek nükleotid değişikliklerinde **baz düzenleyiciler (*base editors*)** ve **prime editing** giderek öne çıkar.

Tasarımın en kritik aşaması `CRISPOR` ve `Cas-OFFinder` araçlarıyla **hedef dışı (*off-target*)** kesim riskini en aza indirmektir. Çoklu genom kopyalarına (poliploidiye — ör. ekmeklik buğdayın hekzaploid `AABBDD` yapısı) sahip bitkilerde aynı anda üç homeolog kopyanın hedeflenmesi veya yalnızca birinin hedeflenmesi stratejik olarak planlanmalıdır.

### 2.2 Hızlandırılmış Islah (*Speed Breeding*) ve Genetik Kazanç Sıçraması
Watson ve Hickey’nin öncülüğünü yaptığı hızlandırılmış ıslah protokollerinde, uzun gün bitkileri (buğday, arpa, nohut, bezelye) **22 saat ışık / 2 saat karanlık** fotoperiyodu, optimize edilmiş LED spektrumu ve kontrollü sıcaklık/nem altında yetiştirilir; ayrıca tohumların olgunlaşma sonrası erken hasat edilmesi ve kurutulmasıyla kuşak süresi çarpıcı biçimde kısalır. Islahçının genetik kazanç denkleminde ($\Delta G = i \cdot r \cdot \sigma_A / L$) tarlada yılda **1 kuşak** ($L = 1$ yıl) yerine iklim odasında yılda **4–6 kuşak** ($L \approx 0.17\text{–}0.25$ yıl) ilerletmek, homozigotlaştırma aşamasını (ör. $F_2 \to F_6$) **4–5 yıldan yaklaşık 1 yıla** indirir.

### 2.3 Yüksek Verimli Fenotipleme (HTP) ve Biyogüvenlik Ayrımı
Saha denemelerinde yüzlerce parselin yaprak sıcaklığı, yeşil örtü oranı ve stres yanıtı elle ölçülemez. İHA üzerindeki multispektral ve termal kameralar (`NDVI`, `NDRE`, kanopi sıcaklığı farkı $\Delta T = T_{\text{kanopi}} - T_{\text{hava}}$) kuraklık stresini solgunluk başlamadan yakalar.

Yasal ve etik düzlemde ise **transgenik (GDO — yabancı tür geni taşıyan)** düzenleme ile **hedefe yönelik mutasyon (SDN-1 / yabancı DNA içermeyen küçük indel)** arasındaki fark kritik önem taşır. Türkiye’de araştırma ve üretim süreçleri **5977 sayılı Biyogüvenlik Kanunu** ve ilgili yönetmeliklerle sıkı biçimde düzenlenir; her proje laboratuvar kapalı alan onayı, risk değerlendirmesi ve yasal uyumluluk incelemesinden geçmek zorundadır.

### Açık Kaynak Araç Yığını
- **Genomik & Biyoinformatik:** `TASSEL`, `GAPIT`, `rrBLUP / sommer (R)`, `PLINK`, `BWA`, `GATK`
- **Genom Düzenleme:** `CRISPOR`, `CHOPCHOP`, `Cas-OFFinder`
- **Fenotipleme:** `PlantCV`, `ImageJ/Fiji`, `QGIS`

---

## 3. Bitirme Projesi: Kuraklığa Dayanıklı Hat Geliştirme İçin Entegre Islah Hattı

Öğrenci; bir ürün (ör. buğday, nohut, domates) için kuraklık toleransını hedefleyen, genomik seleksiyon ve hızlandırılmış ıslahı birleştiren bir program tasarlar:

```mermaid
flowchart LR
    GERM["Yerel Germplazm &\nGen Bankası Hatları"] --> PHENO["Kurak / Sulu Deneme\nFenotipleme (İHA + Saha)"]
    GERM --> GENO["SNP Genotipleme\n(GBS / Çip)"]
    PHENO & GENO --> GS["GWAS + Genomik Seleksiyon"]
    GS --> SB["Hızlandırılmış Islah\n(Kuşak İlerletme)"]
    SB --> MLT["Çok Lokasyonlu Verim &\nStabilite Denemesi"]
```

### Adım Adım Çözümlü Proje Vakası: Kuraklığa Dayanıklı Nohut Islah Döngüsü
**Senaryo:** İç Anadolu’nun yarı kurak koşullarına uygun, yüksek verimli ve çiçeklenme dönemi kuraklık stresine dayanıklı bir nohut hattı hedeflenmektedir. Mevcut klasik ıslah programı **9 yıl** sürmektedir.

**Adım 1 — Eğitim Popülasyonu ve Çift Rejimli Fenotipleme:** Yerel arazi çeşitleri ve gen bankasından seçilen 250 nohut hattı **sulu (kontrol)** ve **terminal kuraklık** koşullarında `alfa-lattice` deneme desenine ekilir. İHA ile haftalık `NDVI` ve termal kanopi sıcaklığı ölçülerek kuraklık duyarlılık indeksi (`DSI`) hesaplanır.

**Adım 2 — GWAS, GS ve Hedef Gen Önceliklendirmesi:** `GAPIT` ve `rrBLUP` ile hem polijenik genomik ıslah değerleri (`GEBV`) hem de büyük etkili stres aday lokusları saptanır. Paralel bir Ar-Ge kolunda, kuraklık altında aşırı su kaybına yol açan bir negatif düzenleyici gen için `CRISPOR` üzerinde en yüksek özgüllük skorlu (en az *off-target*) iki gRNA tasarlanır.

**Adım 3 — Hızlandırılmış Kuşak İlerletme:** En yüksek `GEBV` puanlı ebeveynler melezlenir. Klasik yöntemde $F_2 \to F_6$ saflaştırma 4 yıl sürerken, 22/2 LED fotoperiyotlu hızlandırılmış ıslah odasında yılda 5 kuşak alınarak yaklaşık **10–12 ayda** tamamlanır.

**Adım 4 — Çok Lokasyonlu Tarla Doğrulaması ve Biyogüvenlik:** Saflaştırılan ileri hatlar en az **3 lokasyon × 2 yıl** boyunca gerçek tarla koşullarında `AMMI / GGE biplot` stabilite analizine tabi tutulur. Ayrıca CRISPR düzenlemeli hatların herhangi bir dış tanıtım/deneme öncesi **5977 sayılı Biyogüvenlik Kanunu** kapsamındaki izin ve risk analiz süreçleri raporlanır. Böylece toplam ıslah süresi **9 yıldan yaklaşık 4.5–5 yıla** iner.

### Değerlendirme Rubriği
1. **Deneme Tasarımı:** En az 3 lokasyon/2 yıl ve uygun istatistiksel desen.
2. **Genomik Analiz:** Popülasyon yapısı düzeltmeli GWAS ve çapraz doğrulamalı genomik tahmin doğruluğu raporu.
3. **Biyogüvenlik Uyumu:** CRISPR içeriyorsa ulusal mevzuata (5977 sayılı Biyogüvenlik Kanunu) uygunluk değerlendirmesi.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“CRISPR Tek Başına İklim Dayanıklılığını Çözer” Yanılgısı:** Kuraklık ve tuzluluk toleransı çoğu üründe yüzlerce genin koordineli çalışmasına ve kök mimarisine bağlıdır; tek gen nakavtı çoğu zaman verim kaybı veya başka bir strese duyarlılık (*pleiotropi / trade-off*) yaratır.
2. **“Hızlandırılmış Islah Odasında Birinci Olan Hat Tarlada Da Birincidir” Hatası:** Kontrollü LED odası rüzgâr, mikoriza, toprak patojenleri, gece donu ve rekabet ortamını tam taklit edemez; son aşamada **çok lokasyonlu tarla denemeleri** mutlak şarttır.
3. **“Genom Düzenleme ve Klasik GDO Her Ülkede Aynı Yasal Rejimdedir” İnanışı:** Mevzuatlar ülkeden ülkeye ve SDN-1 / SDN-2 / SDN-3 sınıflarına göre hızla değişmektedir; proje tasarımında yürürlükteki ulusal kanun (Türkiye’de 5977 sayılı Kanun) ve ihracat pazarı regülasyonları baştan kontrol edilmelidir.
4. **“Yüksek Verimli Fenotiplemede Ne Kadar Çok Sensör O Kadar İyi Veri” Varsayımı:** Radyometrik kalibrasyon, bulut gölgesi düzeltmesi ve yer kontrol noktaları (*GCP*) olmadan toplanan İHA görüntüleri istatistiksel gürültü üretir.

---

## 5. Öz Değerlendirme Soruları

1. CRISPR-Cas9 tasarımında `SpCas9` enziminin `PAM` dizisi nedir ve `CRISPOR` analizinde hedef dışı (*off-target*) kesim riski neden kritik bir güvenlik ölçütüdür?
   *İpucu: `5'-NGG-3'` gereksinimi ve genomdaki benzer dizilerde istenmeyen mutasyon riskini açıklayın.*
2. Ekmeklik buğday gibi hekzaploid (`AABBDD`) bir bitkide tek bir genin nakavtının diploid bir bitkiye kıyasla neden daha zor olduğunu yorumlayınız.
   *İpucu: Homeolog gen kopyalarının birbirinin işlevini telafi edebilmesi (genetic redundancy) olgusunu düşünün.*
3. Hızlandırılmış ıslah (*speed breeding*) ile genomik seleksiyon birlikte kullanıldığında, ıslahçının genetik kazanç denklemindeki ($\Delta G$) hangi iki parametre aynı anda iyileşir?
   *İpucu: Döngü süresi $L$’nin kısalması ve erken seleksiyon doğruluğu $r$’nin korunması üzerinden açıklayın.*
4. Bir bitirme projesinde neden tek lokasyon / tek yıl verisiyle “iklime dayanıklı çeşit geliştirildi” iddiasında bulunulamaz?
   *İpucu: `G × E` (genotip × çevre) etkileşimi ve yıl-iklim dalgalanmalarını belirtin.*
5. Türkiye’de CRISPR içeren bir bitki ıslahı çalışmasında **5977 sayılı Biyogüvenlik Kanunu** açısından proje planına hangi zorunlu uyum adımları eklenmelidir?
   *İpucu: Kapalı alan/risk değerlendirmesi, yasal statü teyidi ve yetkili kurul/bakanlık onay süreçlerini özetleyin.*

---

## Kaynakça

- Bernardo, R. (2020). *Essentials of Plant Breeding* (3. baskı). Stemma Press.
- Concordet, J. P. & Haeussler, M. (2018). CRISPOR: intuitive guide selection for CRISPR/Cas9 genome editing experiments and screens. *Nucleic Acids Research*, 46(W1), W242–W245.
- Hickey, L. T. et al. (2019). Breeding crops to feed 10 billion. *Nature Biotechnology*, 37(7), 744–754.
- T.C. Resmî Gazete (2010). *5977 Sayılı Biyogüvenlik Kanunu*.
- Watson, A. et al. (2018). Speed breeding is a powerful tool to accelerate crop research and breeding. *Nature Plants*, 4(1), 23–29.
