[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Kağıt Bilimi ve Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Kağıt Bilimi ve Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Kâğıt mühendisliği, tek bir mikroskobik selüloz lifinin hidrojen bağlarını milyonlarca metrekarelik yüksek hızlı endüstriyel bir ağa dönüştürme bilimidir.”*

Bu modül, **Kağıt Bilimi ve Mühendisliği** (ve Selüloz-Kâğıt Teknolojisi) disiplinini ayakta tutan lif kimyası, hamurlaştırma (pulping) kinetiği, ıslak uç (wet-end) koloid kimyası, susuzlaştırma/kurutma enerji dengesi ve kâğıt mekaniği aksiyomlarını sunar. Modern kâğıt ve karton üretimi, saniyede $20\text{–}35\;\text{m}$ hızla hareket eden bir lif süspansiyonunun birkaç saniye içinde yüzde 99,5 sudan yüzde 5 nemli, belirli dayanım, optik parlaklık, gözeneklilik ve basılabilirlik özelliklerine sahip sürekli bir tabakaya dönüştürülmesidir. Kademe 02–04 arasındaki tüm ağartma, geri dönüşüm, kaplama ve biyomalzeme dersleri bu temele oturur.

---

## 1. Epistemik Çekirdek İlkeler

- **Yapı–İşlem–Özellik (Liften Tabakaya) Hiyerarşisi:** Kâğıdın nihai kopma dayanımı, yırtılma direnci ve opaklığı; odunun anatomik lif uzunluğu/duvar kalınlığından, selüloz-hemiselüloz-lignin oranından, dövme (refining) sırasındaki fibrilasyon derecesinden ve kâğıt makinesi üzerindeki lif yöneliminden (MD/CD anizotropisi) birlikte doğar.
- **Kütle, Lif ve Kapalı Su Çevrimi:** Modern bir entegre fabrika her ton ürün için yüzlerce ton su dolaştırır; bu yüzden **beyaz su (white water)** geri kazanımı, kimyasal geri kazanım kazanı (black liquor recovery boiler) ve kurutma silindirlerinin buhar-enerji denkliği prosesin kalbidir.
- **Sürdürülebilir Biyoekonomi ve Döngüsellik:** Lignoselülozik hammadde yenilenebilir bir karbon kaynağıdır. Kimyasal kayıpları, klorlu ağartma yan ürünlerini (AOX) ve taze su tüketimini azaltmak, çağdaş kâğıt mühendisliğinin temel tasarım kısıtıdır.

<!-- uaos:gorsel -->
![Kâğıt hamuru](../../../assets/lessons/pulp_paper.webp)

> **🔎 Kavram Odağı · Kâğıt hamuru** — Kâğıt hamuru, kâğıt yapımında kullanılan ve tahtadan kimyasal ya da mekanik olarak ayrılmış selüloz elyafları, lif bitkilerinin veya atık kâğıt ile hazırlanan bir lignoselülozik elyaflı malzemedir. Kâğıt hamuru dünyada en bol bulunan hammaddelerden biridir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/K%C3%A2%C4%9F%C4%B1t_hamuru)
>
> *Görsel: Jan Homann · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Zellstoff_200_fach_Polfilter.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Kraft Pişirme Kinetiği ve H-Faktörü (Vroom)

Kimyasal hamurlaştırmanın (Kraft süreci) temel amacı, selülozu mümkün olduğunca koruyarak lifleri bir arada tutan **lignini** yüksek sıcaklıkta $\text{NaOH}$ ve $\text{Na}_2\text{S}$ çözeltisiyle çözündürmektir. Lignin giderim hızı sıcaklığa Arrhenius yasasıyla bağlı olduğundan, zaman–sıcaklık pişirme şiddeti tek bir boyutsuz göstergede (**H-faktörü**) birleştirilir:

$$H = \int_0^t \exp\left(43{,}2 - \frac{16.113}{T(\tau)}\right) d\tau$$

Burada $T(\tau)$ Kelvin cinsinden pişirme sıcaklığı ve zaman $t$ saat cinsindendir ($T = 100^\circ\text{C} = 373{,}15\;\text{K}$ referansında bağıl hız yaklaşık $1{,}0$ alınır). Kalan lignin miktarı ise **Kappa sayısı** ($\kappa \approx \text{\% Lignin} / 0{,}15$) ile ölçülür.

### 2.2. Kuru Madde Dengesi ve Kurutma Buharlaştırma Yükü

Islak uçtan pres bölümüne ve kurutuculara ilerleyen kâğıt ağının kuru madde oranı (kesir, $c = m_{\text{kuru}} / m_{\text{toplam}}$) arttıkça uzaklaştırılması gereken su miktarı hiperbolik biçimde azalır. Sabit kuru kâğıt kütlesi ($m_{\text{kuru}}$) için $c_1$ kuruluktan $c_2$ kuruluğa çıkarken uzaklaştırılacak su kütlesi:

$$m_w = m_{\text{kuru}} \left(\frac{1}{c_1} - \frac{1}{c_2}\right)$$

Bu bağıntı, pres bölümünde kuruluğu sadece yüzde 2 artırmanın (ör. %40'tan %42'ye) ısıl enerji yoğun kurutma bölümündeki buhar tüketiminde neden dramatik bir tasarruf yarattığını matematiksel olarak açıklar.

### 2.3. Page Kopma Dayanımı Denklemi

Kâğıdın gerilme-kopma indeksi ($T$, $\text{N}\cdot\text{m/g}$), tekil lif dayanımı ($Z$, sıfır-açıklık kopma dayanımı) ile lifler arası hidrojen bağ kuvvetinin ($B$) harmonik birleşimine benzer bir ilişkiyle ifade edilir (**Page Denklemi**):

$$\frac{1}{T} = \frac{9}{8 Z} + \frac{12 \, A \, \rho \, g}{b \, P \, L \, \text{RBA}}$$

Burada $A$ lif enkesit alanı, $\rho$ lif duvar yoğunluğu, $b$ birim temas alanındaki bağ kesme dayanımı, $P$ lif çevresi, $L$ lif uzunluğu ve $\text{RBA}$ bağıl bağlı alandır (relative bonded area). Dolayısıyla zayıf bir kâğıt iki farklı nedenden kopabilir: liflerin kendisi zayıfsa (düşük $Z$) veya bağlanma/dövme yetersizse (düşük $\text{RBA}$).

### 2.4. Temel Hamur ve Kâğıt Kalite Göstergeleri Tablosu

| Gösterge / Parametre | Birim / Ölçek | Fiziksel Anlamı | Tipik Kullanım / Değer |
| :--- | :---: | :--- | :--- |
| **Gramaj (Basis Weight)** | $\text{g/m}^2$ (gsm) | Birim alan kâğıt kütlesi | Ofis: $70\text{–}90$; Karton: $200\text{–}450$ |
| **Kappa Sayısı** | Boyutsuz | Kalıntı lignin içeriği göstergesi ($\text{\% Lig} \approx 0{,}15\,\kappa$) | Ağartmalık Kraft: $15\text{–}30$ |
| **Serbestlik (CSF / °SR)** | mL CSF / °SR | Hamurun su verme (drenaj) hızı ve dövme derecesi | Uzun lif hamuru: $350\text{–}550\;\text{mL CSF}$ |
| **MD / CD Oranı** | Boyutsuz | Makine yönü (MD) ile enine yön (CD) dayanım oranı | Tipik: $1{,}8\text{–}3{,}0$ |
| **Siyah Likör Kuruluk** | % katı | Geri kazanım kazanına giren konsantre likör derişimi | %65–80 (evaporatör çıkışı) |

---

## 3. Entegre Kâğıt Üretim ve Geri Kazanım Akışı

```mermaid
flowchart LR
    A["Odun Yonga / Atık Kâğıt"] --> B["Kraft Pişirme / Deinking (H-Faktörü)"]
    B --> C["Yıkama, Eleme & Ağartma"]
    C --> D["Dövme (Refining) & Islak Uç Kimyası"]
    D --> E["Formasyon (Elek) -> Pres -> Kurutma"]
    E --> F["Kalender / Sarım & Kalite Testi"]
    B -.->|"Siyah Likör"| G["Kimyasal & Enerji Geri Kazanım"]
    G -.->|"Beyaz Likör & Buhar"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Pres Kuruluğu ve Kurutma Buhar Tasarrufu

**Problem:** Saatte $10\;\text{ton}$ **fırın kurusu (oven-dry)** eşdeğerinde kâğıt üreten bir kâğıt makinesinde, bitmiş kâğıdın kuruluk oranı $c_2 = 0{,}94$ (yüzde 6 nem) düzeyindedir. Pres bölümü revizyonu öncesinde kurutma silindirlerine giren tabakanın kuruluğu $c_{1a} = 0{,}40$ iken, yüksek verimli **ayakkabılı pres (shoe press)** yatırımı sonrasında $c_{1b} = 0{,}45$ düzeyine yükseltilmiştir. (a) Her iki durumda kurutma bölümünde buharlaştırılması gereken su debisini ($\text{ton/saat}$), (b) saatlik su buharlaştırma azalmasını ve (c) buharlaştırma için ortalama özgül enerji $e = 3{,}0\;\text{MJ/kg su}$ alındığında saatlik termal enerji tasarrufunu ($\text{MW}$) hesaplayınız.

**Çözüm:**

1. **Adım — Revizyon Öncesi Buharlaştırılan Su ($c_{1a} = 0{,}40$):**
   $$m_{w,a} = m_{\text{kuru}} \left(\frac{1}{c_{1a}} - \frac{1}{c_2}\right) = 10 \left(\frac{1}{0{,}40} - \frac{1}{0{,}94}\right)$$
   $$m_{w,a} = 10 \times (2{,}5000 - 1{,}0638) = 14{,}362\;\text{ton su / saat}$$

2. **Adım — Revizyon Sonrası Buharlaştırılan Su ($c_{1b} = 0{,}45$):**
   $$m_{w,b} = 10 \left(\frac{1}{0{,}45} - \frac{1}{0{,}94}\right) = 10 \times (2{,}2222 - 1{,}0638) = 11{,}584\;\text{ton su / saat}$$

3. **Adım — Su Yükü ve Yüzde Tasarruf:**
   $$\Delta m_w = 14{,}362 - 11{,}584 = 2{,}778\;\text{ton su / saat}\;(2.778\;\text{kg/saat})$$
   $$\text{Azalma Oranı} = \frac{2{,}778}{14{,}362} \times 100 \approx \%19{,}3$$
   *Pratik Kural Doğrulaması:* Kâğıt endüstrisindeki "pres kuruluğunda her yüzde 1'lik artış kurutma buharını yaklaşık yüzde 4 azaltır" kuralı ($5 \times \%4 \approx \%20$) burada nicel olarak doğrulanmıştır!

4. **Adım — Saatlik Termal Enerji (Güç) Tasarrufu:**
   $$\dot{m}_{w,\text{tasarruf}} = \frac{2.778\;\text{kg}}{3.600\;\text{s}} = 0{,}7717\;\text{kg/s}$$
   $$\Delta \dot{Q} = \dot{m}_{w,\text{tasarruf}} \cdot e = 0{,}7717\;\text{kg/s} \times 3{,}0\;\text{MJ/kg} \approx 2{,}315\;\text{MW}_{\text{th}}$$
   Bu azalma, yıllık $8.000$ çalışma saatinde yaklaşık $18{,}52\;\text{GWh}_{\text{th}}$ buhar tasarrufu (ve eşdeğer doğal gaz/biyokütle maliyeti ile karbon salımı düşüşü) sağlar.

5. **Adım — Birim Kontrolü:**
   $[\text{kg/s}] \times [\text{MJ/kg}] = \text{MJ/s} = \text{MW}$.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Kâğıdın geri dönüşüm sayısı teorik olarak sınırsızdır."*
   **Gerçek:** Her kurutma ve yeniden hamurlaştırma çevriminde selüloz liflerinde geri dönüşümsüz gözenek kapanması (**hornification**) yaşanır, lifler kısalır ve hidrojen bağı kurma yeteneğini kaybeder. Pratikte lifler yaklaşık **5–7 çevrim** sonra mekanik katkı için taze (bakir) lifle harmanlanmayı gerektirir.

2. **Yanılgı:** *"Hamur ne kadar uzun süre dövülürse (refining) kâğıdın tüm mekanik özellikleri o kadar artar."*
   **Gerçek:** Dövme işlemi liflerin dış fibrilasyonunu artırıp bağlanma alanını ($\text{RBA}$) büyüttüğü için kopma (tensile) ve patlama (burst) dayanımını yükseltir; ancak lifleri kısalttığı ve drenajı zorlaştırdığı için **yırtılma (tear) dayanımı**, kalınlık (bulk) ve opaklık bir eşikten sonra düşer.

3. **Yanılgı:** *"Kâğıttaki suyu mekanik pres yerine buharlı kurutma silindirlerinde almak daha verimlidir."*
   **Gerçek:** Suyun buharlaştırılmasının gizli ısısı çok yüksektir ($\approx 2{,}26\;\text{MJ/kg}$). Mekanik presleme veya vakumlu elek ile alınan birim su, ısıl kurutmayla alınana göre yaklaşık **5–10 kat daha az enerji** tüketir.

4. **Yanılgı:** *"Kraft pişirmede Kappa sayısını sıfıra indirmek için pişirme süresini uzatmak en kaliteli beyaz hamuru üretir."*
   **Gerçek:** Kappa 25–30'un altına pişirerek inmeye çalışmak selüloz zincirlerini hızla parçalayarak verim ve dayanım kaybı yaratır. Bu nedenle delignifikasyonun son aşaması oksijen delignifikasyonu ve seçici **ECF/TCF ağartma** kademelerinde yapılır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Yumuşak odun (iğne yapraklı) ve sert odun (yapraklı) liflerinin uzunluk farkı hangi kâğıt türlerinde (ambalaj mukavemeti vs. pürüzsüz baskı yüzeyi) tercih edilmelerini belirler?
   *İpucu:* Page denklemindeki lif uzunluğu ($L$) terimini ve yüzey formasyon düzgünlüğünü karşılaştırın.

2. **Soru:** Kâğıt makinesinde yaş ağın makine yönündeki (MD) dayanımının enine yönden (CD) yüksek olmasının iki temel nedeni nedir?
   *İpucu:* Kutu (headbox) jet-tel hız farkının oluşturduğu lif yönelimi ve kurutma sırasındaki boyuna çekme gerilimini açıklayın.

3. **Soru:** Kraft sürecinde "siyah likör" neden doğrudan atık olarak bertaraf edilmeyip geri kazanım kazanında yakılır?
   *İpucu:* Hem çözünmüş ligninden buhar/elektrik üretimini hem de $\text{Na}_2\text{S}$ / $\text{NaOH}$ pişirme kimyasallarının döngüsel geri kazanımını değerlendirin.

4. **Soru:** H-faktörünü sabit tutarak pişirme sıcaklığını artırırsak gereken pişirme süresi nasıl değişir?
   *İpucu:* Arrhenius teriminin sıcaklıkla üstel büyüdüğünü ve integralin sabit kaldığını dikkate alın.

5. **Soru:** Kâğıt üretiminde kalsiyum karbonat ($\text{CaCO}_3$) veya kaolin gibi dolgu maddelerinin (fillers) artırılması optik ve mekanik özellikleri nasıl ters yönde etkiler?
   *İpucu:* Opaklık/maliyet avantajı ile lifler arası hidrojen bağının engellenmesi arasındaki ödünleşimi tartışın.

---

## Kaynakça

- **Gary A. Smook** — *Handbook for Pulp & Paper Technologists*, TAPPI Press.
- **Christopher J. Biermann** — *Handbook of Pulping and Papermaking*, Academic Press.
- **Hannu Paulapuro / Raimo Alén** — *Papermaking Science and Technology* serisi, Finnish Paper Engineers' Association.
- **D. H. Page** — *A Theory for the Tensile Strength of Paper*, Tappi Journal (1969).
- **Herbert Holik** — *Handbook of Paper and Board*, Wiley-VCH.
