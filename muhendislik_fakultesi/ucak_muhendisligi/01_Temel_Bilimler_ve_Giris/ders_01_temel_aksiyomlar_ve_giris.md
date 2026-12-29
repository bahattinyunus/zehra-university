[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Uçak Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Uçak Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Uçmak, yerçekimini inkâr etmek değil; fiziğin yasalarını kusursuz bir hassasiyetle yönetmektir.” — **Orville Wright***

Bu modül, **Uçak Mühendisliği** disiplinini (sabit ve döner kanatlı atmosfer içi hava araçları) ayakta tutan temel uçuş mekaniği, kanat/profil aerodinamiği, **V–n uçuş zarfı**, yük faktörü ($n = L/W$), boylamsal statik kararlılık ve sivil sertifikasyon (CS-25 / FAR-25) aksiyomlarını sunar. Genel havacılık ve uzay perspektifinden farklı olarak uçak mühendisliği, yoğun atmosfer içindeki kesintisiz uçuşta en düşük yakıt tüketimi, güvenli stall davranışı, rüzgâr hamlesi (gust) yükleri, motor arızasında güvenli tırmanış ve insan-makine arayüzü mükemmeliyetine odaklanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Dört Kuvvet Dengesi ve Kanat Yüklemesi ($W/S$):** Düz ve sabit hızlı uçuşta $L = W$ ve $T = D$ dengesi sağlanır. **Kanat yüklemesi ($W/S$)**, uçağın kalkış-iniş mesafesini, stall hızını, seyir verimliliğini ve türbülans hassasiyetini tek bir oranla özetler: düşük $W/S$ kısa pist ve çeviklik, yüksek $W/S$ ise yüksek seyir hızı ve daha sakin türbülans tepkisi verir.
- **Kararlılık–Manevra Ödünleşimi:** Statik kararlı bir uçak bozulmadan (türbülans/rüzgâr) sonra kendi kendine denge durumuna döner; ancak aşırı kararlılık manevra yeteneğini köreltir ve trim sürüklemesini artırır. Sivil yolcu uçakları pozitif statik marjla, modern çevik savaş uçakları ise fly-by-wire destekli negatif statik marjla tasarlanır.
- **Zarflar ve Sınır Güvenliği (CS-25 / CS-23):** Bir uçak yalnızca düz seyirde değil, maksimum dalış hızında ($V_D$), sert manevrada (yük faktörü $n_{\max}$) ve aniden gelen dikey rüzgâr hamlesinde yapısal bütünlüğünü ve kontrol edilebilirliğini korumak zorundadır.

<!-- uaos:gorsel -->
![Yolcu uçağı](../../../assets/lessons/airliner.webp)

> **🔎 Kavram Odağı · Yolcu uçağı** — Yolcu uçağı, genel anlamda sadece yolcu taşıma amacına yönelik olarak üretilmiş uçak. Yolcuların yanı sıra yolculara ait bagajların ve kısmen diğer malzemelerin nakliyesinde de kullanılırlar. Yolcu uçağı tabiriyle daha çok havayolları tarafından kullanılan yüksek kapasiteli ve performanslı uçaklar kastedilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Yolcu_u%C3%A7a%C4%9F%C4%B1)
>
> *Görsel: G BNZ · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:United_A320_N405UA_at_BOS_(33787222465).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Stall Hızı ve Yük Faktörü ($n$)

Düz uçuşta taşıma kuvveti ağırlığa eşit olduğundan ($L = W$), uçağın havada kalabildiği en düşük hız olan **stall hızı ($V_s$)** maksimum taşıma katsayısı ($C_{L,\max}$) ile belirlenir:

$$V_s = \sqrt{\frac{2 \, (W/S)}{\rho \, C_{L,\max}}}$$

Dönüş veya yukarı çekiş (pull-up) manevrasında kanadın taşıması gereken yük $n = L/W$ (**yük faktörü**, g cinsinden) ile artar. Yatay ve koordineli bir $\phi$ yatış açılı dönüşte $n = 1/\cos\phi$ olur ve **etkin stall hızı** $\sqrt{n}$ oranında yükselir:

$$V_{s,\text{manevra}} = V_s \sqrt{n} = V_s \sqrt{\frac{1}{\cos\phi}}$$

Bu bağıntı, iniş yaklaşmasında dik dönüş yapan pilotların farkında olmadan neden yüksek hızda dahi stall'a girebildiğini açıklar.

### 2.2. Boylamsal Statik Kararlılık ve Statik Marj

Bir uçağın hücum açısı ($\alpha$) küçük bir bozulmayla arttığında, ağırlık merkezine ($CG$) göre yunuslama momenti katsayısının ($C_m$) **negatif eğimli** olması gerekir (burnu tekrar aşağı bastıracak geri getirici moment):

$$\frac{\partial C_m}{\partial \alpha} < 0 \iff \text{SM} = \frac{x_{NP} - x_{CG}}{\bar{c}} > 0$$

Burada $x_{NP}$ uçağın **nötr noktası**, $x_{CG}$ ağırlık merkezi konumu, $\bar{c}$ ortalama aerodinamik veter (MAC) ve **SM (Statik Marj)** pozitif olduğu sürece doğal kararlılığın boyutsuz ölçüsüdür (sivil uçaklarda tipik olarak `%5–%15`).

### 2.3. Sabit Hızda Gerekli İtki ve Tırmanma Açısı

Küçük tırmanma açılarında ($\gamma$) uçağın tırmanma oranı (ROC) ve açısı, **mevcut itki ile gerekli itki (sürükleme) arasındaki fazlalığa** bağlıdır:

$$\sin\gamma \approx \frac{T - D}{W}, \qquad \text{ROC} = V \sin\gamma = \frac{(T - D) V}{W} = \frac{P_{\text{mevcut}} - P_{\text{gerekli}}}{W}$$

### 2.4. Tipik Hava Aracı Kategorileri ve Tasarım Limitleri Tablosu

| Uçak Kategorisi | Kanat Yüklemesi ($W/S$) | Yük Faktörü Limiti ($n$) | Seyir Mach | Tipik $L/D_{\max}$ |
| :--- | :---: | :---: | :---: | :---: |
| **Hafif Genel Havacılık (CS-23)** | $500\text{–}1.200\;\text{N/m}^2$ | $+3{,}8 / -1{,}52$ | $0{,}15\text{–}0{,}25$ | $10\text{–}14$ |
| **Ticari Yolcu Uçağı (CS-25)** | $5.000\text{–}7.500\;\text{N/m}^2$ | $+2{,}5 / -1{,}0$ | $0{,}78\text{–}0{,}85$ | $16\text{–}20$ |
| **Akrobasi / Savaş Uçağı** | $3.000\text{–}5.500\;\text{N/m}^2$ | $+9{,}0 / -3{,}0$ | $0{,}8\text{–}2{,}0+$ | $8\text{–}12$ |
| **Yüksek Verimli Planör** | $300\text{–}550\;\text{N/m}^2$ | $+5{,}3 / -2{,}65$ | $0{,}10\text{–}0{,}20$ | $35\text{–}60$ |

---

## 3. Uçak Tasarım ve V-N Zarf Doğrulama Akışı

```mermaid
flowchart LR
    A["Görev Profili (Menzil / Yolcu / Pist)"] --> B["Ön Boyutlandırma (W/S, T/W, AR)"]
    B --> C["Aerodinamik Polar & Kararlılık (SM > 0)"]
    C --> D["V-n Zarfı, Limit & Nihai Yükler (1.5x)"]
    D --> E["Yapısal FEA, Flutter & Sertifikasyon Testi"]
    E -->|"Ağırlık / Sürükleme Güncellemesi"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Stall Hızı, Dönüş Yükü ve Tırmanma Performansı

**Problem:** Kalkış ağırlığı $W = 700.000\;\text{N}$ ($\approx 71{,}36\;\text{ton}$), kanat alanı $S = 125\;\text{m}^2$ olan çift motorlu bir yolcu uçağının temiz konfigürasyonda (flaplar kapalı) $C_{L,\max,\text{temiz}} = 1{,}45$, iniş flapları açıkken ise $C_{L,\max,\text{iniş}} = 2{,}80$ değerindedir. Deniz seviyesinde ($\rho = 1{,}225\;\text{kg/m}^3$): (a) kanat yüklemesini ($W/S$), (b) temiz ve iniş konfigürasyonlarındaki stall hızlarını ($\text{m/s}$ ve $\text{knot}$), (c) temiz konfigürasyonda $\phi = 60^\circ$ yatış açılı koordineli dönüşte yük faktörünü ve yeni stall hızını, (d) iki motorlu kalkışta toplam itki $T = 220.000\;\text{N}$ ve sürükleme $D = 80.000\;\text{N}$ iken tırmanma açısını ($\gamma$) hesaplayınız ($1\;\text{knot} = 0{,}5144\;\text{m/s}$).

**Çözüm:**

1. **Adım — Kanat Yüklemesi ($W/S$):**
   $$\frac{W}{S} = \frac{700.000\;\text{N}}{125\;\text{m}^2} = \mathbf{5.600\;\text{N/m}^2}$$

2. **Adım — Stall Hızları ($V_s$):**
   - **Temiz konfigürasyon ($C_{L,\max} = 1{,}45$):**
     $$V_{s,\text{temiz}} = \sqrt{\frac{2 \times 5.600}{1{,}225 \times 1{,}45}} = \sqrt{\frac{11.200}{1{,}7763}} = \sqrt{6.305{,}4} \approx \mathbf{79{,}4\;\text{m/s}\;(154{,}4\;\text{knot})}$$
   - **İniş konfigürasyonu ($C_{L,\max} = 2{,}80$):**
     $$V_{s,\text{iniş}} = \sqrt{\frac{2 \times 5.600}{1{,}225 \times 2{,}80}} = \sqrt{\frac{11.200}{3{,}430}} = \sqrt{3.265{,}3} \approx \mathbf{57{,}1\;\text{m/s}\;(111{,}1\;\text{knot})}$$
   *Mühendislik Yorumu:* Yüksek taşıma elemanları (slat/flap), stall hızını yaklaşık **43 knot (yüzde 28)** düşürerek güvenli iniş hızını ve gerekli pist uzunluğunu dramatik biçimde azaltır.

3. **Adım — $\phi = 60^\circ$ Yatışlı Dönüşte Yük Faktörü ve Stall Hızı:**
   $$n = \frac{1}{\cos(60^\circ)} = \frac{1}{0{,}5} = \mathbf{2{,}0\,g}$$
   $$V_{s,60^\circ} = V_{s,\text{temiz}} \sqrt{n} = 79{,}4 \times \sqrt{2} \approx \mathbf{112{,}3\;\text{m/s}\;(218{,}3\;\text{knot})}$$
   *Emniyet Yorumu:* $60^\circ$ yatışta uçağın kanadı kendi ağırlığının iki katını taşır ve stall hızı yüzde 41,4 artar; sivil yolcu uçaklarında konfor ve emniyet için yatış açısı genellikle $25^\circ\text{–}30^\circ$ ile sınırlanır.

4. **Adım — Tırmanma Açısı ($\gamma$):**
   $$\sin\gamma = \frac{T - D}{W} = \frac{220.000 - 80.000}{700.000} = \frac{140.000}{700.000} = 0{,}20 \implies \gamma = \arcsin(0{,}20) \approx \mathbf{11{,}5^\circ}$$
   *(Tek motor arızası senaryosunda CS-25, kalan tek motorla en az %2,4 net tırmanma gradyanı şartı arar; çift motorlu uçakların motor boyutlandırması çoğu zaman seyir değil bu acil durum kuralıyla belirlenir!)*

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir uçak belirli bir hızın altına indiğinde stall'a girer; hızın yüksek olması stall'ı tamamen imkânsız kılar."*
   **Gerçek:** Stall doğrudan hıza değil, **kritik hücum açısının ($\alpha_{\text{krit}}$)** aşılmasına bağlıdır. Yüksek yük faktörlü ($n > 1$) bir manevrada veya ani dikey rüzgâr hamlesinde uçak normal seyir hızının çok üstündeyken bile (**hızlandırılmış stall / accelerated stall**) akış ayrılması yaşayabilir.

2. **Yanılgı:** *"Ağırlık merkezi ($CG$) uçağın ne kadar önündeyse uçak her zaman o kadar güvenli ve verimlidir."*
   **Gerçek:** $CG$ çok öne kayarsa yüksek kararlılık oluşur; ancak yatay kuyruğun uçağı dengede tutmak için üretmesi gereken **aşağı yönlü taşıma** büyür. Bu da kanadın daha fazla taşıma üretmesine, artan trim sürüklemesine, daha yüksek stall hızına ve inişte burun kaldıramama (flare yetersizliği) riskine yol açar.

3. **Yanılgı:** *"Yüksek en-boy oranlı ($AR$) çok ince uzun kanatlar her uçak türü için idealdir."*
   **Gerçek:** İnce uzun kanat indüklenmiş sürüklemeyi düşürerek sivil seyirde ve planörlerde harikadır; fakat kanat kökü eğilme momenti ve ağırlık artar, **aeroelastik çırpınma (flutter)** riski büyür ve düşük yalpa (roll) hızı nedeniyle savaş uçaklarında elverişsizdir.

4. **Yanılgı:** *"Sivil uçakların yapısal tasarımında nihai yük (ultimate load) yalnızca maksimum uçuş yüküne ($n_{\max} = 2{,}5\,g$) göre hesaplanır."*
   **Gerçek:** Havacılık sertifikasyonu (CS-25), limit yükün ($2{,}5\,g$) üzerine **1,5 güvenlik katsayısı** ekler; yani kanat yapısı **3,75 g** nihai yükte en az 3 saniye boyunca kırılmadan ayakta kalmak zorundadır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir uçağın kalkışında Flap + Slat açılması $C_{L,\max}$'ı büyütürken $C_{D,0}$ ve tırmanma oranını nasıl etkiler?
   *İpucu:* Kısa pistte kalkış avantajı ile artan sürüklemenin $T - D$ farkını azaltması arasındaki ödünleşimi açıklayın.

2. **Soru:** Çift motorlu bir yolcu uçağının dikey kuyruğunun (dikey stabilizer) ve dümeninin büyüklüğü genellikle hangi acil durum senaryosuna göre boyutlandırılır?
   *İpucu:* Kalkışta kritik motor arızası (**OEI — One Engine Inoperative**) sırasında oluşan asimetrik sapma momentini düşünün.

3. **Soru:** Deniz seviyesindeki **indike hava hızı (IAS)** ile $35.000\;\text{ft}$ irtifadaki **gerçek hava hızı (TAS)** arasındaki farkın temel fiziksel nedeni nedir?
   *İpucu:* Pitot tüpünün dinamik basıncı ($q = \frac{1}{2}\rho V^2$) ölçtüğünü ve yüksek irtifada $\rho$'nun azaldığını hatırlayın.

4. **Soru:** Bir uçağın nötr noktası ($x_{NP}$) ile ağırlık merkezi ($x_{CG}$) üst üste gelirse ($\text{SM} = 0$) boylamsal davranış nasıl olur?
   *İpucu:* Nötr kararlılıkta bozulan hücum açısının ne geri döndüğünü ne de ıraksadığını açıklayın.

5. **Soru:** Ticari bir uçağın maksimum yapısal hızının ($V_{NE}$) yüksek irtifada **Mach limiti ($M_{MO}$)** ile sınırlandırılmasının nedeni nedir?
   *İpucu:* Ses hızının sıcaklıkla azalması ve transonik şok kaynaklı kontrol yüzeyi kilitlemesi/drag divergence riskini tartışın.

---

## Kaynakça

- **Daniel P. Raymer** — *Aircraft Design: A Conceptual Approach*, AIAA.
- **John D. Anderson Jr.** — *Aircraft Performance and Design*, McGraw-Hill.
- **Robert C. Nelson** — *Flight Stability and Automatic Control*, McGraw-Hill.
- **T. H. G. Megson** — *Aircraft Structures for Engineering Students*, Butterworth-Heinemann.
- **EASA** — *Certification Specifications for Large Aeroplanes (CS-25)*.
