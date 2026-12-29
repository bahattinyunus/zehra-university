[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Gemi Makineleri İşletme Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Gemi Makineleri İşletme Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Denizde güvenilirlik, laboratuvar ortamındaki kusursuzluktan değil; en ağır fırtınada dahi termodinamik ve mekanik dengesini koruyan makineden doğar.”*

Bu modül, **Gemi Makineleri İşletme Mühendisliği** disiplinini ayakta tutan temel termodinamik, akışkanlar mekaniği, sevk (propulsion) ve emniyet aksiyomlarını biçimsel bir çerçevede ortaya koyar. Bir gemi, karadan tamamen yalıtılmış yüzer bir güç santrali, arıtma tesisi ve yaşam alanıdır. Dolayısıyla bu alanda yetişen mühendis, yalnızca ana makine çevrimlerini değil; yardımcı sistemlerin enerji dengesini, şaft hattı aktarım verimlerini, yakıt kimyasını, denizcilik emniyet kurallarını (**SOLAS**, **MARPOL**) ve arıza modlarının erken teşhisini aynı bütünsel kontrol hacmi içinde değerlendirmek zorundadır. Kademe 02–04 arasındaki tüm ileri vardiya yönetimi, otomasyon ve enerji verimliliği dersleri burada kurulan aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Gemi makineleri işletme mühendisliği, klasik makine mühendisliği yasalarını deniz ortamının dinamik ve kısıtlı koşullarına uyarlayan üç çekirdek ilkeye dayanır:

- **Kapalı Ekosistemde Enerji ve Kütle Korunumu:** Ana makine, dizel jeneratörler, kazanlar, soğutma suyu devreleri, tatlı su üreticileri ve sintine-slop sistemleri birbirine bağlı kontrol hacimleridir. Hiçbir yakıt entalpisi "kaybolmaz"; faydalı şaft işi olarak ayrılmayan her megajul, ceket suyu, yağlama yağı, şarj havası soğutucusu, egzoz gazı veya radyasyon yoluyla çevreye ya da atık ısı geri kazanım sistemlerine taşınır.
- **Sürekli Operasyon ve Yedeklilik (Redundancy):** Karadaki bir sanayi tesisinde plansız duruş üretim kaybı yaratırken, açık denizde ana makine veya dümen dairesi kaybı can ve çevre felaketine yol açar. Bu nedenle kritik pompalar, kompresörler, yakıt separatörleri ve enerji üretim hatları `N+1` yedeklilik ve acil durum güç kaynaklarıyla (emergency generator) tasarlanır ve işletilir.
- **Deniz Ortamı ve Emisyon Uyumluluğu:** Yüksek tuzluluk, gemi yalpa/baş-kıç vurma hareketleri (roll & pitch) ve değişen deniz suyu sıcaklığı, korozyon, yağlama bozulması ve ısıl gerilme risklerini büyütür. Buna ek olarak Uluslararası Denizcilik Örgütü (**IMO**) tarafından yürürlüğe konan $\text{NO}_x$, $\text{SO}_x$ ve karbon yoğunluğu (**EEDI**, **EEXI**, **CII**) limitleri, işletme noktalarının hem ekonomik hem ekolojik açıdan optimize edilmesini zorunlu kılar.

<!-- uaos:gorsel -->
![Gemi makineleri](../../../assets/lessons/marine_propulsion.webp)

> **🔎 Kavram Odağı · Gemi makineleri** — Gemi makineleri, bir geminin ilerlemesini sağlayan gücü ve ihtiyaç duyulan elektriği, suyu, buharı üreten; kullanılan, ihtiyaç duyulan ya da atık olan her türlü akışkanın dolaşımını, ısı değişimini, arıtılmasını ve bertarafını sağlayan; yüklerin transferini sağlayan; seyir halinde, limanda veya demirleme esnasında geminin… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Gemi_makineleri)
>
> *Görsel: Nimbus227 · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:RR_Marine_Spey_RRHT_Derby.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. İki ve Dört Zamanlı Dizel Çevrimi ve Termik Verim

Modern ticaret gemilerinin büyük çoğunluğunda yüksek termik verim (yüzde 48–54 bandında) sağlayan düşük devirli iki zamanlı çapraz başlı (crosshead) dizel ana makineler kullanılır. İdealizedir ancak karşılaştırma standardı olarak Seiliger (karma) çevrimi temel alınır. Isıl verim, şaft işinin verilen yakıt enerjisine oranıdır ve uygulamada **özgül yakıt tüketimi** ($\text{SFOC}$, g/kWh) ile ters orantılıdır:

$$\eta_{\text{fren}} = \frac{P_B}{\dot{m}_f \cdot \text{LCV}} = \frac{3600}{\text{SFOC} \cdot \text{LCV}}$$

Burada $P_B$ fren gücü ($\text{kW}$), $\dot{m}_f$ yakıt kütlesel debisi ($\text{kg/s}$), $\text{LCV}$ yakıtın alt ısıl değeri ($\text{MJ/kg}$) ve $\text{SFOC}$ gram bölü kilovat-saat ($\text{g/kWh}$) cinsindendir. $\text{LCV} \approx 42{,}7\;\text{MJ/kg}$ için $\text{SFOC} = 170\;\text{g/kWh}$ olan bir ana makinenin net fren verimi yaklaşık $\eta_{\text{fren}} \approx 0{,}496$ olarak elde edilir.

### 2.2. Sevk Güç Zinciri ve Pervane Yasası (Propeller Law)

Geminin sakin suda $V$ hızıyla ilerlemesi için gerekli efektif güç $P_E = R_T \cdot V$ şeklindedir ($R_T$: toplam gövde direnci). Enerji, ana makine çıkışından pervaneye kadar bir dizi verim kademesinden geçer:

$$P_B = \frac{P_E}{\eta_H \cdot \eta_O \cdot \eta_R \cdot \eta_S \cdot \eta_G}$$

Burada $\eta_H$ tekne-pervane etkileşim verimi, $\eta_O$ açık su pervane verimi, $\eta_R$ bağıl dönme verimi, $\eta_S$ şaft yatağı aktarım verimi ve (varsa) $\eta_G$ dişli kutusu verimidir. Bu bileşimin tamamı toplam sevk verimini ($\text{PC} = \eta_H \eta_O \eta_R$) tanımlar.

Sabit hatveli bir pervanede (FPP) gemi direncinin yaklaşık $R_T \propto V^2$ ve hızın devir sayısıyla $V \propto n$ orantılı olduğu orta hız bölgesinde **küp yasası (propeller law)** geçerlidir:

$$P \propto n^3 \propto V^3, \qquad Q \propto n^2$$

Burada $Q$ şaft torkunu ifade eder. Bu kübik bağıntı, gemi hızında yüzde 10'luk bir azaltmanın (slow steaming) anlık sevk gücünü yaklaşık yüzde 27, günlük yakıt tüketimini ise seyahat süresi uzamasını hesaba katınca dahi yaklaşık yüzde 19 oranında düşürmesini sağlar.

### 2.3. Admirallik Katsayısı ve Gemi Direnç Ölçeklemesi

Ön boyutlandırma ve performans izlemede **Admirallik katsayısı** ($C_A$ veya $A_C$) geminin deplasman ($\Delta$, ton), hız ($V$, knot) ve güç ($P_B$, kW) ilişkisini tek bir indeks altında toplar:

$$A_C = \frac{\Delta^{2/3} V^3}{P_B}$$

Kirlenme (biofouling), ağır hava durumu veya pervane kavitasyonu bu katsayıyı düşürür; bu nedenle başmühendis seyir jurnali verilerinden $A_C$ eğilimini izleyerek kuru havuzlama zamanlamasını objektif biçimde belirler.

### 2.4. Gemi Güç Zinciri ve Temel Büyüklükler Tablosu

| Büyüklük / Tanım | Sembol | Birim | Fiziksel Anlamı | Tipik Değer / Aralık |
| :--- | :---: | :---: | :--- | :---: |
| **Efektif Güç** | $P_E$ | kW | Gövdeyi $V$ hızında çekmek için gereken net güç ($R_T V$) | Gövde formuna bağlı |
| **İletilen Güç (Delivered)** | $P_D$ | kW | Pervane göbeğine fiilen ulaşan hidrodinamik güç | $P_E / (\eta_H \eta_O \eta_R)$ |
| **Şaft Gücü** | $P_S$ | kW | Şaft torkölçeriyle ölçülen mekanik güç | $0{,}97\text{–}0{,}99\,P_B$ |
| **Fren Gücü** | $P_B$ | kW | Ana makine volan çıkışındaki sürekli güç | $2.000\text{–}80.000\;\text{kW}$ |
| **İndike Güç** | $P_I$ | kW | Silindir içi $P\text{–}V$ diyagramından hesaplanan brüt güç | $P_B / \eta_m$ ($\eta_m \approx 0{,}88\text{–}0{,}93$) |
| **Özgül Yakıt Tüketimi** | $\text{SFOC}$ | g/kWh | Üretilen 1 kWh fren işi başına harcanan yakıt | $160\text{–}195\;\text{g/kWh}$ |

---

## 3. Kavramsal Enerji Akışı ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Yakıt Kimyasal Enerjisi (%100)"] --> B["Ana Makine Silindir Yanma"]
    B -->|"~%49 Şaft İşi"| C["Şaft Hattı & Dişli"]
    C --> D["Pervane & İtki (P_E)"]
    B -->|"~%25 Egzoz Gazı"| E["Turboşarj & WHR Ekonomizer"]
    B -->|"~%26 Soğutma / Yağ / Radyasyon"| F["Ceket Suyu & Şarj Havası Soğutma"]
    E --> G["Yardımcı Buhar / Türbo-Jeneratör"]
    F --> H["Tatlı Su Üreticisi (Evaporatör)"]
```

Bu diyagram, çağdaş bir ticaret gemisinde enerjinin yalnızca şaftta değil, egzoz ekonomizeri ve ceket suyu evaporatörü üzerinden yardımcı ısı ve tatlı su üretiminde nasıl kaskad biçimde değerlendirildiğini gösterir.

---

## 4. Adım Adım Çözümlü Örnek: Slow Steaming ve Yakıt Bütçesi Analizi

**Problem:** Deplasmanı $\Delta = 45.000\;\text{ton}$ olan bir dökme yük gemisi, tasarım hızında $V_1 = 14\;\text{knot}$ ile seyrederken ana makine $P_{B1} = 9.000\;\text{kW}$ güç üretmekte ve $\text{SFOC}_1 = 172\;\text{g/kWh}$ özgül yakıt tüketmektedir. Gemi $L = 3.360\;\text{deniz mili (NM)}$ mesafelik bir rotayı **slow steaming** stratejisiyle $V_2 = 12\;\text{knot}$ hızında kat ederse; (a) yeni fren gücünü, (b) devir oranı değişimini, (c) her iki hızdaki toplam rota yakıt tüketimini ve (d) yüzde tasarrufu hesaplayınız ($\text{SFOC}_2 = 169\;\text{g/kWh}$ alınız, yardımcı jeneratör tüketimini sabit kabul ederek ayrı tutunuz).

**Çözüm:**

1. **Adım — Yeni Fren Gücü (Küp Yasası):**
   Sabit deplasman ve sakin su varsayımıyla:
   $$P_{B2} = P_{B1} \left(\frac{V_2}{V_1}\right)^3 = 9.000 \times \left(\frac{12}{14}\right)^3 = 9.000 \times 0{,}6297 \approx 5.668\;\text{kW}$$

2. **Adım — Pervane Devir Oranı:**
   Hız ile devir yaklaşık doğrusal olduğundan $n_2 / n_1 \approx V_2 / V_1 = 12/14 \approx 0{,}857$. Eğer tam yükte devir $n_1 = 105\;\text{rpm}$ ise yeni seyir devri $n_2 \approx 90\;\text{rpm}$ olur. Bu değer ana makinenin kritik rezonans devir aralığının (barred speed range) dışında kalıp kalmadığı açısından mutlaka burulma titreşimi tablosundan kontrol edilmelidir.

3. **Adım — Seyir Süreleri:**
   $$t_1 = \frac{3.360}{14} = 240\;\text{saat} \;(10\;\text{gün}), \qquad t_2 = \frac{3.360}{12} = 280\;\text{saat} \;(11{,}67\;\text{gün})$$

4. **Adım — Toplam Ana Makine Yakıt Tüketimi:**
   - $14\;\text{knot}$ için: $m_{f1} = P_{B1} \cdot \text{SFOC}_1 \cdot t_1 \cdot 10^{-6} = 9.000 \times 172 \times 240 \times 10^{-6} = 371{,}52\;\text{ton}$
   - $12\;\text{knot}$ için: $m_{f2} = P_{B2} \cdot \text{SFOC}_2 \cdot t_2 \cdot 10^{-6} = 5.668 \times 169 \times 280 \times 10^{-6} = 268{,}21\;\text{ton}$

5. **Adım — Tasarruf ve Mühendislik Yorumu:**
   $$\text{Tasarruf} = \frac{371{,}52 - 268{,}21}{371{,}52} \times 100 \approx \%27{,}8$$
   Seyir süresi $40\;\text{saat}$ uzamasına rağmen toplam ana makine yakıtında $103{,}3\;\text{ton}$ tasarruf sağlanmıştır. Ancak pratik uygulamada bu 40 ek saat boyunca çalışan dizel jeneratörlerin yakıtı, kargo teslim gecikme maliyeti ve düşük yükte egzoz ekonomizerinin yeterli buhar üretemeyip yardımcı kazanın devreye girmesi ayrıca hesaba katılmalıdır.

6. **Adım — Birim Doğrulaması:**
   $[\text{kW}] \times [\text{g/kWh}] \times [\text{h}] \times [10^{-6}\;\text{ton/g}] = \text{ton}$. Boyutsal tutarlılık tamdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Pervane küp yasası ($P \propto V^3$) her gemi hızında ve her deniz durumunda kesinlikle geçerlidir."*
   **Gerçek:** Küp yasası, dalga yapıcı direncin baskın olmadığı orta hız aralığı (düşük–orta Froude sayısı $Fr < 0{,}25$) ve sabit gövde durumu için yaklaşık bir bağıntıdır. Yüksek hızlı konteyner gemilerinde dalga direnci üstel artarak üssü $3{,}5\text{–}4{,}5$ bandına taşıyabilir; ayrıca ağır baş deniz veya gövde kirlenmesi durumunda aynı hız için gereken güç ciddi biçimde sapar.

2. **Yanılgı:** *"Düşük yükte (slow steaming) ana makineyi sürekli çalıştırmak hiçbir mekanik yan etki yaratmaz."*
   **Gerçek:** Çok düşük yükte (MCR'nin yüzde 25–30 altı) süpürme havası basıncı düşer, turboşarj verimi azalır, yanma odası ve egzoz sisteminde kurum birikimi ile düşük sıcaklık sülfürik asit korozyonu (cold corrosion) hızlanır. Bu nedenle sürekli düşük yük operasyonu için turboşarj cut-out, düşük yük enjeksiyon haritası veya silindir yağı BN ayarı uygulanır.

3. **Yanılgı:** *"Fren gücü ($P_B$) ve şaft gücü ($P_S$) aynı büyüklüktür."*
   **Gerçek:** İkisi arasında ara yataklar, baskı yatağı (thrust bearing), kıç kovan (stern tube) ve varsa redüksiyon dişlisinin sürtünme kayıpları bulunur. Dişlisiz doğrudan tahrikte fark yüzde 1–2 iken dişli kutulu sistemlerde yüzde 3–5 düzeyine ulaşabilir.

4. **Yanılgı:** *"Yüksek $\text{SFOC}$ düşüşü tek başına en iyi çevresel performansı garanti eder."*
   **Gerçek:** $\text{CO}_2$ emisyonu tüketilen yakıt miktarı ve karbon faktörü ($C_F$) ile orantılıdır; ancak yanma sıcaklığının artırılması termik verimi yükseltirken Zeldovich mekanizması üzerinden $\text{NO}_x$ oluşumunu artırır. Bu ödünleşim, **MARPOL Ek VI** uyumluluğunda temel mühendislik ikilemidir.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** İki zamanlı çapraz başlı bir ana makinede ceket suyu ve şarj havası ısısını doğrudan denize atmak yerine hangi yardımcı süreçlerde geri kazanabiliriz?
   *İpucu:* Alçak sıcaklık ve yüksek sıcaklık ısı kademelerini tatlı su evaporatörü ve yakıt ısıtma hatlarıyla eşleştirin.

2. **Soru:** Aynı gemide hızın 16 knot'tan 14 knot'a düşürülmesi anlık gücü yaklaşık yüzde kaç azaltır?
   *İpucu:* $(14/16)^3$ oranını hesaplayıp 1'den çıkarın.

3. **Soru:** Admirallik katsayısı $A_C$ üç aylık periyotta benzer hava koşullarında yüzde 12 düştüyse başmühendis olarak ilk hangi üç teşhisi kontrol edersiniz?
   *İpucu:* Tekne/pervane kirlenmesi, draft-trim sapması ve makine indikatör diyagramındaki yanma verimini düşünün.

4. **Soru:** Bir yakıtın alt ısıl değeri ($\text{LCV}$) ile üst ısıl değeri ($\text{HCV}$) arasındaki fark neden motor verim hesaplarında $\text{LCV}$ kullanımını gerektirir?
   *İpucu:* Egzoz gazındaki su buharının yoğuşup yoğuşmadığını değerlendirin.

5. **Soru:** Kritik devir aralığının (barred speed range) sürekli seyir devri olarak seçilmemesi neden zorunludur?
   *İpucu:* Şaft hattı burulma titreşimi (torsional vibration) ve yorulma kırılması ilişkisini kurun.

---

## Kaynakça

- **Douglas A. Taylor** — *Introduction to Marine Engineering*, Butterworth-Heinemann.
- **John Carlton** — *Marine Propellers and Propulsion*, Butterworth-Heinemann.
- **Anthony F. Molland, Stephen R. Turnock, Dominic A. Hudson** — *Ship Resistance and Propulsion*, Cambridge University Press.
- **MAN Energy Solutions** — *Basic Principles of Ship Propulsion* & *Two-Stroke Project Guides*.
- **IMO** — *MARPOL Annex VI (Regulations for the Prevention of Air Pollution from Ships)* ve *SOLAS Chapter II-1*.
- **Yunus A. Çengel & Michael A. Boles** — *Thermodynamics: An Engineering Approach*, McGraw-Hill.
