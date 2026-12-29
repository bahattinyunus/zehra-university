[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Jeofizik Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Jeofizik Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Yeraltını kazmadan görebilmenin yolu, doğanın dalgalarını ve potansiyel alanlarını sabırla okuyup matematiksel ters çözümle sorgulamaktır.”*

Bu modül, **Jeofizik Mühendisliği** disiplinini ayakta tutan temel fiziksel, sismolojik ve potansiyel alan aksiyomlarını sunar. Jeofizik, yerkürenin iç yapısını, tektonik süreçleri, deprem tehlikesini, yeraltı suyu, maden, jeotermal ve hidrokarbon rezervuarlarını yüzeyden (veya kuyu içinden) yapılan dolaylı fiziksel ölçümlerle aydınlatan bir yerbilimi-mühendislik disiplinidir. İster bir kentsel yerleşimin zemin büyütme ve sıvılaşma riski, ister derin bir fay zonunun kırılma mekaniği araştırılsın; her jeofizik problem bir **ileri problem (forward modeling)** ve bir **ters problem (inversion)** ikilisi olarak formüle edilir.

---

## 1. Epistemik Çekirdek İlkeler

- **Dolaylı Gözlem ve Fiziksel Kontrast:** Jeofizik yöntemler doğrudan "kayaç türünü" değil, yeraltındaki **fiziksel özellik farklılıklarını** ölçer: elastik modül ve yoğunluk (sismik), özdirenç (elektrik/EM), yoğunluk (gravite) ve manyetik duyarlılık (manyetik). Bir hedefin tespit edilebilmesi için çevre ortamla anlamlı bir fiziksel kontrast oluşturması zorunludur.
- **Ters Problemde Tekil Olmama (Non-Uniqueness):** Farklı yeraltı modelleri yüzeyde tamamen aynı gravite, manyetik veya elektrik tepkisini üretebilir. Bu nedenle jeofizik yorumlama asla tek bir ölçüme dayanmaz; jeolojik ön bilgi (kuyu verisi, saha haritası), düzenlileştirme (**regularization**) ve çoklu yöntem entegrasyonu ile daraltılır.
- **Çözünürlük–Derinlik Ödünleşimi:** Dalga tabanlı yöntemlerde yüksek frekanslar sığ derinlikte yüksek çözünürlük sağlar ancak sönümlenme ($Q$-faktörü) nedeniyle derine inemez. Derin yapıları görüntülemek düşük frekans gerektirir; bu da düşey ve yanal çözünürlüğün doğal olarak azalması demektir.

<!-- uaos:gorsel -->
![Sismometre](../../../assets/lessons/seismometer.webp)

> **🔎 Kavram Odağı · Sismometre** — Sismometre; depremler, volkanik patlamalar ve patlamaların neden olduğu yer değiştirmelerine ve sarsıntılara tepki veren bir ölçüm cihazıdır. Genellikle bir zamanlama ve kayıt cihazıyla birlikte kullanılarak sismograf oluşturur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sismometre)
>
> *Görsel: Wikimedia Commons · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kinemetrics_seismograph.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Elastik Dalga Hızları ($V_p$ ve $V_s$)

Homojen, izotrop ve doğrusal elastik bir ortamda boyuna (birincil, P) ve enine (ikincil/kesme, S) dalgaların yayılım hızları, ortamın Lamé sabitleri ($\lambda, \mu$), bulk modülü ($K$) ve yoğunluğuna ($\rho$) bağlıdır:

$$V_p = \sqrt{\frac{\lambda + 2\mu}{\rho}} = \sqrt{\frac{K + \frac{4}{3}\mu}{\rho}}, \qquad V_s = \sqrt{\frac{\mu}{\rho}}$$

Akışkanlarda kesme modülü $\mu = 0$ olduğundan **S dalgaları sıvılarda yayılmaz**; bu fiziksel gerçeklik hem Dünya'nın sıvı dış çekirdeğinin keşfini hem de mühendislik jeofiziğinde yeraltı suyu doygunluğunun ayrımını ($V_p / V_s$ oranının yükselmesi) mümkün kılar. Poisson oranı $\nu$ hız oranı cinsinden şu şekilde ifade edilir:

$$\nu = \frac{V_p^2 - 2 V_s^2}{2\left(V_p^2 - V_s^2\right)}$$

### 2.2. Snell Yasası ve Akustik Empedans Yansıması

İki farklı tabaka arasındaki ara yüzeyde sismik ışının izlediği yol Snell yasasına uyar:

$$\frac{\sin \theta_1}{V_1} = \frac{\sin \theta_2}{V_2} = p \quad (\text{ışın parametresi})$$

$V_2 > V_1$ koşulunda $\theta_2 = 90^\circ$ değerini veren $\theta_c = \arcsin(V_1/V_2)$ **kritik açıdır** ve sismik kırılma yönteminin temelini oluşturur. Normal geliş durumunda yansıma katsayısı ($R$) iki ortamın **akustik empedans ($Z = \rho V$)** kontrastına bağlıdır:

$$R = \frac{Z_2 - Z_1}{Z_2 + Z_1} = \frac{\rho_2 V_2 - \rho_1 V_1}{\rho_2 V_2 + \rho_1 V_1}$$

### 2.3. Archie Yasası ve Gravite Anomalisi

Killi olmayan gözenekli kayaçlarda elektriksel özdirenç ($\rho_t$), gözeneklilik ($\phi$), su doygunluğu ($S_w$) ve gözenek suyu özdirenci ($\rho_w$) ile **Archie ampirik yasasıyla** ilişkilendirilir:

$$\rho_t = a \, \rho_w \, \phi^{-m} \, S_w^{-n}$$

Deprem istatistiğinde ise belirli bir büyüklükten ($M$) büyük deprem sayısının frekans dağılımını **Gutenberg–Richter yasası** tanımlar:

$$\log_{10} N(\ge M) = a - b M$$

### 2.4. Başlıca Jeofizik Yöntemler Karşılaştırma Tablosu

| Yöntem | Ölçülen Fiziksel Büyüklük | İlgili Yeraltı Özelliği | Başlıca Mühendislik Uygulaması |
| :--- | :--- | :--- | :--- |
| **Sismik Kırılma & MASW** | Varış zamanı ($t$–$x$), dispersiyon | $V_p$, $V_s$ hız profili | Anakaya derinliği, $V_{s30}$ zemin sınıfı |
| **Sismik Yansıma** | Yansıyan dalga genlik & zamanı | Akustik empedans ($Z = \rho V$) | Petrol/gaz, aktif fay ve kabuk haritalama |
| **Elektrik Özdirenç (ERT)** | Görünür özdirenç ($\rho_a$) | İletkenlik, gözenek suyu, kil | Yeraltı suyu, heyelan kayma yüzeyi, boşluk |
| **Gravite & Manyetik** | $\Delta g$ (mGal), $\Delta B$ (nT) | Yoğunluk ($\Delta\rho$), mıknatıslanma | Maden arama, tuz domları, arkeojeofizik |

---

## 3. Kavramsal Jeofizik Araştırma ve Ters Çözüm Akışı

```mermaid
flowchart LR
    A["Jeolojik Problem & Fiziksel Hedef"] --> B["Arazi Tasarımı & Veri Toplama"]
    B --> C["Ön İşleme & Gürültü Bastırma (Filtre)"]
    C --> D["İleri Model / Ters Çözüm (Inversion)"]
    D --> E["Kuyu & Jeolojik Doğrulama"]
    E -->|"Model Güncelleme"| D
```

---

## 4. Adım Adım Çözümlü Örnek: İki Tabakalı Sismik Kırılma ve Empedans Analizi

**Problem:** Düz bir mühendislik sahasında yapılan sismik kırılma deneyinde, doğrudan P dalgasının eğiminden üst tabaka (gevşek alüvyon) hızı $V_1 = 600\;\text{m/s}$, kritik kırılan (baş) dalganın eğiminden ise alt tabaka (kireçtaşı anakaya) hızı $V_2 = 2.400\;\text{m/s}$ olarak belirlenmiştir. Kırılan dalga doğrusunun zaman eksenini kestiği nokta (kesişme zamanı, *intercept time*) $t_i = 0{,}040\;\text{s}$ ve iki tabakanın yoğunlukları $\rho_1 = 1.800\;\text{kg/m}^3$, $\rho_2 = 2.500\;\text{kg/m}^3$ olduğuna göre; (a) kritik açıyı ($\theta_c$), (b) üst tabaka kalınlığını ($h$), (c) kesişme (crossover) mesafesini ($x_{\text{cr}}$) ve (d) düşey P-dalgası yansıma katsayısını ($R$) hesaplayınız.

**Çözüm:**

1. **Adım — Kritik Açı ($\theta_c$):**
   $$\sin \theta_c = \frac{V_1}{V_2} = \frac{600}{2.400} = 0{,}25 \implies \theta_c = \arcsin(0{,}25) \approx 14{,}48^\circ$$

2. **Adım — Üst Tabaka Kalınlığı ($h$):**
   Yatay iki tabakalı ortamda kesişme zamanı denklemi:
   $$t_i = \frac{2 h \sqrt{V_2^2 - V_1^2}}{V_1 V_2} \implies h = \frac{t_i \, V_1 \, V_2}{2\sqrt{V_2^2 - V_1^2}}$$
   Değerler yerine konulur:
   $$\sqrt{V_2^2 - V_1^2} = \sqrt{2.400^2 - 600^2} = \sqrt{5.760.000 - 360.000} = \sqrt{5.400.000} \approx 2.323{,}8\;\text{m/s}$$
   $$h = \frac{0{,}040 \times 600 \times 2.400}{2 \times 2.323{,}8} = \frac{57.600}{4.647{,}6} \approx 12{,}39\;\text{m}$$

3. **Adım — Kesişme Mesafesi ($x_{\text{cr}}$):**
   Doğrudan dalga ile kırılan dalganın aynı anda ulaştığı ofset mesafesi:
   $$x_{\text{cr}} = 2 h \sqrt{\frac{V_2 + V_1}{V_2 - V_1}} = 2(12{,}39) \sqrt{\frac{3.000}{1.800}} = 24{,}78 \times 1{,}291 \approx 32{,}0\;\text{m}$$
   *Arazi Tasarımı Yorumu:* Alt tabakanın hızını güvenilir biçimde görebilmek için jeofon serim uzunluğunun $x_{\text{cr}} = 32\;\text{m}$ değerinin en az $2\text{–}3$ katı (ör. $72\text{–}96\;\text{m}$) seçilmesi gerekir.

4. **Adım — Akustik Empedans ve Yansıma Katsayısı:**
   $$Z_1 = \rho_1 V_1 = 1.800 \times 600 = 1{,}08 \times 10^6\;\text{kg/(m}^2\text{s)}$$
   $$Z_2 = \rho_2 V_2 = 2.500 \times 2.400 = 6{,}00 \times 10^6\;\text{kg/(m}^2\text{s)}$$
   $$R = \frac{6{,}00 - 1{,}08}{6{,}00 + 1{,}08} = \frac{4{,}92}{7{,}08} \approx +0{,}695$$
   Enerji açısından dalganın $R^2 \approx \%48{,}3$'ü ara yüzeyden yukarı yansır; bu oldukça güçlü bir sismik reflektör demektir.

5. **Adım — Birim Kontrolü:**
   $h$: $[\text{s}] \cdot [\text{m/s}]^2 / [\text{m/s}] = \text{m}$. $R$: boyutsuz.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir yeraltı katmanının P-dalgası hızı her zaman S-dalgası hızının tam olarak $\sqrt{3}$ katıdır."*
   **Gerçek:** $V_p/V_s = \sqrt{3} \approx 1{,}732$ yalnızca Poisson oranı $\nu = 0{,}25$ olan ideal katılar için geçerlidir. Suya doygun gevşek kum veya killi zeminlerde bulk modülü arttığından ve kesme modülü düşük kaldığından $V_p/V_s$ oranı $3\text{–}5$ bandına kadar yükselebilir.

2. **Yanılgı:** *"Klasik sismik kırılma yöntemi yeraltında düşük hızlı tabaka (hidden low-velocity layer) varsa da onu doğru tespit eder."*
   **Gerçek:** Snell yasası gereği $V_2 < V_1$ durumunda kritik kırılma oluşmaz (ışın normale yaklaşır). Dolayısıyla klasik kırılma yöntemi daha sert bir kabuk altındaki yumuşak tabakayı göremez ve anakaya derinliğini olduğundan fazla tahmin eder; bu problemi aşmak için **MASW / yüzey dalgası analizi** veya kuyu içi yöntemler gerekir.

3. **Yanılgı:** *"Bir bölgedeki yüksek elektrik özdirenç düşüklüğü (iletkenlik anomalisi) kesinlikle yeraltı suyu demektir."*
   **Gerçek:** Kil mineralleri, tuzlu su, grafit veya metalik sülfürler de oldukça düşük özdirenç üretir. Jeofizik veri yalnızca jeolojik bağlam ve tercihen IP (indüklenmiş polarizasyon) veya sondaj verisiyle birlikte yorumlandığında anlam kazanır.

4. **Yanılgı:** *"Deprem büyüklüğü 6'dan 7'ye çıktığında açığa çıkan enerji sadece yüzde 17 veya 10 kat artar."*
   **Gerçek:** Moment büyüklük ölçeği logaritmiktir; $\Delta M = 1$ artışta sismik dalga genliği 10 kat büyürken, açığa çıkan sismik **enerji yaklaşık $10^{1{,}5} \approx 31{,}6$ kat** artar.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Sismik dalgalarda S dalgalarının sıvılarda yayılamaması, mühendislik sahasında yeraltı suyu tablasını belirlerken $V_p$ ve $V_s$ profillerinin nasıl karşılaştırılmasını sağlar?
   *İpucu:* Su tablasının altında $V_p$'nin keskin artışını ($\approx 1.500\;\text{m/s}$) ve $V_s$'nin neredeyse değişmemesini yorumlayın.

2. **Soru:** Akustik empedans kontrastı sıfıra yakın ($Z_1 \approx Z_2$) olan ancak yoğunluğu ve hızı farklı iki kayaç tabakası sismik yansıma kesitinde belirgin görünür mü?
   *İpucu:* Yansıma katsayısı $R = (Z_2 - Z_1)/(Z_2 + Z_1)$ ifadesini inceleyin.

3. **Soru:** Bir Gutenberg–Richter ilişkisinde $b$-değerinin yerel olarak 1,0 yerine 1,4 çıkması küçük ve büyük depremlerin göreli oranı hakkında ne söyler?
   *İpucu:* $\log_{10} N = a - bM$ denklemindeki eğimin dikleşmesini yorumlayın.

4. **Soru:** Gravite ölçümlerinde arazi verisinin doğrudan yeraltı kütle dağılımına yorumlanmadan önce serbest hava (free-air) ve Bouguer düzeltmelerinden geçirilmesinin nedeni nedir?
   *İpucu:* İstasyon yüksekliği ve istasyon ile referans düzlemi arasındaki kayaç kütlesinin çekim etkisini düşünün.

5. **Soru:** Çok elektrotlu elektrik özdirenç tomografisinde (ERT) araştırma derinliğini artırmak için elektrotlar arası mesafeyi büyüttüğümüzde yanal/düşey çözünürlük neden azalır?
   *İpucu:* Akım çizgilerinin hacimsel yayılımı ve ortalama alma etkisini açıklayın.

---

## Kaynakça

- **William Lowrie & Andreas Fichtner** — *Fundamentals of Geophysics*, Cambridge University Press.
- **Philip Kearey, Michael Brooks & Ian Hill** — *An Introduction to Geophysical Exploration*, Wiley-Blackwell.
- **John M. Reynolds** — *An Introduction to Applied and Environmental Geophysics*, Wiley-Blackwell.
- **Özdoğan Yılmaz** — *Seismic Data Analysis: Processing, Inversion, and Interpretation of Seismic Data*, SEG.
- **W. M. Telford, L. P. Geldart & R. E. Sheriff** — *Applied Geophysics*, Cambridge University Press.
