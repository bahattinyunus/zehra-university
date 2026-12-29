[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Havacılık ve Uzay Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Havacılık ve Uzay Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Uçmak, yerçekimini inkâr etmek değil; fiziğin yasalarını kusursuz bir hassasiyetle yönetmektir.” — **Orville Wright***

Bu modül, **Havacılık ve Uzay Mühendisliği** disiplinini ayakta tutan temel aerodinamik, itki, uçuş mekaniği, yörünge dinamiği ve sistem güvenliği aksiyomlarını tek bir kuramsal omurgada toplar. Bir hava veya uzay aracı, yeryüzündeki çoğu mühendislik sisteminden farklı olarak kütle, enerji, yapısal dayanım ve kararlılık arasında son derece keskin ödünleşimlere (trade-offs) sahiptir. Atmosfer içinde kaldırma ($L$), sürükleme ($D$), itki ($T$) ve ağırlık ($W$) dengesi; atmosfer dışında ise momentum korunumu, özgül itki ($I_{\mathrm{sp}}$) ve kütleçekim potansiyeli belirleyicidir. Kademe 02–04 arasındaki sıkıştırılabilir akış, uçuş kontrol, yapısal dinamik ve astrodinamik dersleri bu aksiyomatik zemin üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

- **Kütle Bütçesi ve Üstel Ceza:** Uzay araçlarında her bir kilogramlık faydalı yük artışı, taşıyıcı roketin kalkış kütlesini logaritmik değil **üstel** olarak büyütür. Hava araçlarında da her gram ek ağırlık daha fazla taşıma, daha büyük sürükleme ve daha yüksek yakıt tüketimi demektir (*snowball effect*).
- **Akış Rejimleri ve Boyutsuz Benzerlik:** Deniz seviyesindeki ses altı akıştan transonik şok dalgalarına ve yeniden girişteki hipersonik plazmaya kadar fizik kökten değişir. Bu nedenle tasarım, mutlak boyutlara değil **Mach sayısı ($M$)** ve **Reynolds sayısı ($Re$)** gibi boyutsuz benzerlik parametrelerine dayanır.
- **Emniyet, Yedeklilik ve V-Model Sertifikasyon:** Kritik aviyonik, uçuş kontrol bilgisayarları ve yapısal yük yolları tek nokta arızasına (single-point failure) kapalı olacak biçimde `10^-9 / uçuş saati` güvenilirlik hedefiyle tasarlanır ve gereksinimden uçuş testine izlenebilir biçimde doğrulanır.

<!-- uaos:gorsel -->
![Rüzgâr tüneli](../../../assets/lessons/wind_tunnel.webp)

> **🔎 Kavram Odağı · Rüzgâr tüneli** — Rüzgâr tüneli, hava, sıvı ve plazma gibi hareketli bir akış içinde bulunan katı cisimlere akışın uyguladığı etkinin ve cisimlerin akış üzerindeki etkisinin incelenmesi, araştırılması ve yorumlanması için tasarlanarak üretilen ve içindeki akışkanla yapay olarak üretilen akışın hızının kontrol edilebildiğitünellere denir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/R%C3%BCzg%C3%A2r_t%C3%BCneli)
>
> *Görsel: NASA on The Commons · No restrictions · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:8-Foot_Transonic_Pressure_Tunnel_(9443013405).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Aerodinamik Kuvvetler ve Parabolik Sürükleme Poları

Düzgün akış içindeki bir hava aracına etkiyen taşıma ($L$) ve sürükleme ($D$) kuvvetleri, dinamik basınç $q_\infty = \frac{1}{2}\rho_\infty V_\infty^2$ ve referans kanat alanı $S$ cinsinden tanımlanır:

$$L = \frac{1}{2}\rho_\infty V_\infty^2 S C_L, \qquad D = \frac{1}{2}\rho_\infty V_\infty^2 S C_D$$

Subsonik rejimde sürükleme katsayısı çoğunlukla parabolik polarla modellenir:

$$C_D = C_{D,0} + \frac{C_L^2}{\pi \, e \, AR}$$

Burada $C_{D,0}$ sıfır-taşıma (parazitik) sürükleme katsayısı, $AR = b^2/S$ kanat açıklık oranı (aspect ratio) ve $e$ Oswald verimlilik faktörüdür. Maksimum aerodinamik verimlilik $(L/D)_{\max}$, parazitik ve indüklenmiş sürüklemenin eşitlendiği noktada ($C_{D,0} = C_L^2 / (\pi e AR)$) oluşur:

$$\left(\frac{L}{D}\right)_{\max} = \frac{1}{2\sqrt{C_{D,0} \, k}}, \qquad k = \frac{1}{\pi \, e \, AR}$$

### 2.2. Breguet Menzil Denklemi (Atmosfer İçi Seyir)

Sabit hız, sabit hücum açısı ($L/D$ sabit) ve sabit özgül yakıt tüketimi ($c_T$, jet motoru için $\text{s}^{-1}$ cinsinden) altında turbofan/jet bir hava aracının menzili:

$$R = \frac{V_\infty}{c_T} \left(\frac{L}{D}\right) \ln\left(\frac{W_i}{W_f}\right)$$

Burada $W_i$ seyir başlangıç ağırlığı ve $W_f$ seyir bitiş ağırlığıdır. Bu bağıntı, uçuş menzilini artırmanın üç ana mühendislik kolunu açıkça gösterir: daha yüksek aerodinamik verim ($L/D$), daha düşük özgül yakıt tüketimi ($c_T$) ve daha hafif boş yapısal kütle (yüksek yakıt kesri $W_i/W_f$).

### 2.3. Tsiolkovsky Roket Denklemi (Atmosfer Dışı İtki)

Dış kuvvetlerden (sürükleme ve yerçekimi kaybı) arındırılmış ideal uzay manevrasında, momentum korunumunun integrali elde edilecek toplam hız değişimini ($\Delta v$) verir:

$$\Delta v = I_{\mathrm{sp}} \, g_0 \ln\left(\frac{m_0}{m_f}\right) = v_e \ln\left(\frac{m_0}{m_f}\right)$$

Burada $I_{\mathrm{sp}}$ motorun özgül itkisi ($\text{s}$), $g_0 = 9{,}80665\;\text{m/s}^2$, $v_e$ etkin egzoz hızı, $m_0$ ilk (ıslak) kütle ve $m_f$ son (kuru + faydalı yük) kütledir. Kütle oranı ($m_0/m_f$) logaritma içinde olduğundan, yüksek $\Delta v$ görevlerinde (ör. alçak Dünya yörüngesine çıkış $\approx 9{,}3\;\text{km/s}$) **kademeli roket (staging)** zorunludur.

### 2.4. Uçuş Rejimleri ve Tasarım Parametreleri Tablosu

| Uçuş Rejimi | Mach Aralığı | Baskın Fiziksel Olay | Örnek Araç / Sistem |
| :--- | :---: | :--- | :--- |
| **Subsonik (Sıkıştırılamaz)** | $M < 0{,}3$ | Yoğunluk yaklaşık sabit, Bernoulli geçerli | Hafif eğitim uçakları, taktik İHA |
| **Subsonik (Sıkıştırılabilir)** | $0{,}3 \le M < 0{,}8$ | Yoğunluk değişimleri, Prandtl–Glauert düzeltmesi | Bölgesel turboprop / iş jeti |
| **Transonik** | $0{,}8 \le M \le 1{,}2$ | Kanat üstünde yerel şok dalgaları, sürükleme yükselmesi | Ticari yolcu uçakları ($M \approx 0{,}82$) |
| **Süpersonik** | $1{,}2 < M \le 5$ | Eğik şoklar, dalga sürüklemesi, aerodinamik ısınma | Avcı uçakları, süpersonik test araçları |
| **Hipersonik & Yörünge** | $M > 5$ | İnce şok tabakası, gaz ayrışması/plazma, ısı kalkanı | Fırlatıcı üst kademeler, kapsüller |

---

## 3. Kavramsal Havacılık ve Uzay Sistem Geliştirme Akışı

```mermaid
flowchart LR
    A["Görev Profili & Gereksinimler"] --> B["Aerodinamik & Kütle Bütçesi"]
    B --> C["Yapı, İtki & Aviyonik Entegrasyonu"]
    C --> D["6-DoF Simülasyon & CFD / FEA"]
    D --> E["Rüzgâr Tüneli, Statik & Uçuş Testi"]
    E -->|"Sertifikasyon & İterasyon"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Yörünge İtki ve Breguet Performans Hesabı

**Problem (İki Parçalı):**
1. **Bölüm A (Uzay İtki — Tsiolkovsky):** Kuru kütlesi (faydalı yük dahil) $m_f = 1.200\;\text{kg}$ olan bir yörünge transfer aracının $\Delta v = 2.400\;\text{m/s}$ manevra yapması istenmektedir. İki farklı itki seçeneğini karşılaştırınız: (i) katı yakıtlı motor ($I_{\mathrm{sp}} = 290\;\text{s}$), (ii) kriyojenik $\text{LOX/LH}_2$ motor ($I_{\mathrm{sp}} = 450\;\text{s}$). Her iki durum için gerekli yakıt kütlesini ($m_p$) hesaplayınız.
2. **Bölüm B (Hava Aracı — Sürükleme Poları):** $C_{D,0} = 0{,}020$, kanat açıklık oranı $AR = 9$ ve Oswald faktörü $e = 0{,}82$ olan bir uçağın maksimum $(L/D)_{\max}$ oranını ve bu noktadaki $C_L^*$ değerini belirleyiniz.

**Çözüm:**

1. **Bölüm A — Kütle Oranı ve Yakıt Hesabı:**
   Tsiolkovsky denklemi tersine çevrilirse:
   $$m_0 = m_f \exp\left(\frac{\Delta v}{I_{\mathrm{sp}} g_0}\right), \qquad m_p = m_0 - m_f$$
   - **(i) Katı Yakıtlı Motor ($I_{\mathrm{sp}} = 290\;\text{s}$):**
     $$I_{\mathrm{sp}} g_0 = 290 \times 9{,}80665 = 2.843{,}9\;\text{m/s}$$
     $$m_0 = 1.200 \cdot \exp\left(\frac{2.400}{2.843{,}9}\right) = 1.200 \cdot e^{0{,}8439} = 1.200 \times 2{,}3254 \approx 2.790{,}5\;\text{kg}$$
     $$m_{p,\text{katı}} = 2.790{,}5 - 1.200 = 1.590{,}5\;\text{kg}$$
   - **(ii) Kriyojenik Motor ($I_{\mathrm{sp}} = 450\;\text{s}$):**
     $$I_{\mathrm{sp}} g_0 = 450 \times 9{,}80665 = 4.413{,}0\;\text{m/s}$$
     $$m_0 = 1.200 \cdot \exp\left(\frac{2.400}{4.413{,}0}\right) = 1.200 \cdot e^{0{,}5438} = 1.200 \times 1{,}7226 \approx 2.067{,}1\;\text{kg}$$
     $$m_{p,\text{LOX/LH2}} = 2.067{,}1 - 1.200 = 867{,}1\;\text{kg}$$
   *Mühendislik Yorumu:* Özgül itkinin yüzde 55 artırılması, gerekli yakıt kütlesini yaklaşık **yüzde 45,5** azaltmış ($723{,}4\;\text{kg}$ tasarruf) ve toplam kalkış kütlesini ciddi ölçüde hafifletmiştir. Ancak $\text{LH}_2$'nin çok düşük yoğunluğu ve kriyojenik tank kütlesi sistem düzeyinde ayrıca değerlendirilmelidir.

2. **Bölüm B — Maksimum $L/D$ Analizi:**
   İndüklenmiş sürükleme katsayısı $k$:
   $$k = \frac{1}{\pi \, e \, AR} = \frac{1}{\pi \times 0{,}82 \times 9} = \frac{1}{23{,}185} \approx 0{,}04313$$
   Optimum taşıma katsayısı:
   $$C_L^* = \sqrt{\frac{C_{D,0}}{k}} = \sqrt{\frac{0{,}020}{0{,}04313}} \approx 0{,}681$$
   Maksimum taşıma/sürükleme oranı:
   $$\left(\frac{L}{D}\right)_{\max} = \frac{1}{2\sqrt{0{,}020 \times 0{,}04313}} = \frac{1}{2 \times 0{,}02937} \approx 17{,}0$$
   Birim kontrolü: $\Delta v / (I_{\mathrm{sp}} g_0) = [\text{m/s}] / ([\text{s}] \cdot [\text{m/s}^2]) = \text{boyutsuz}$. $C_L$, $C_D$ ve $L/D$ tümüyle boyutsuzdur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Uzayda yerçekimi yoktur; bu yüzden astronotlar ağırlıksız yüzer."*
   **Gerçek:** Uluslararası Uzay İstasyonu irtifasında ($\approx 400\;\text{km}$) Dünya'nın yerçekimi ivmesi yüzeydekinin yaklaşık **yüzde 89'udur**. Ağırlıksızlık hissi, yerçekiminin sıfır olmasından değil, aracın Dünya etrafında sürekli **serbest düşme (yörünge)** hâlinde bulunmasından doğar.

2. **Yanılgı:** *"Bernoulli denklemi ($p + \frac{1}{2}\rho V^2 = \text{sabit}$) tek başına taşıma kuvvetini ve kanat stall'unu açıklar."*
   **Gerçek:** Bernoulli yalnızca sürtünmesiz ve sıkıştırılamaz akım çizgisi boyunca basınç-hız ilişkisini verir; taşımanın kökeni **sirkülasyon (Kutta–Joukowski teoremi)** ve aşağı saptırılan hava kütlesinin momentum değişimidir. Stall ise sınır tabakasının viskozite ve ters basınç gradyanı nedeniyle yüzeyden ayrılması olayıdır.

3. **Yanılgı:** *"Breguet denkleminde hızı ne kadar artırırsak menzil her zaman doğrusal olarak artar."*
   **Gerçek:** Hız arttıkça $L/D$ düşer ve transonik sınır aşıldığında dalga sürüklemesi nedeniyle $C_D$ aniden sıçrar. En yüksek menzil, jet uçaklarında genellikle maksimum $V \cdot (L/D)$ (daha kesin olarak $C_L^{1/2}/C_D$) değerini veren optimum seyir hızında elde edilir.

4. **Yanılgı:** *"Tsiolkovsky denkleminde iki kat daha ağır bir roket her zaman iki kat daha uzak yörüngeye çıkar."*
   **Gerçek:** Önemli olan mutlak yakıt miktarı değil, başlangıç ve son kütle arasındaki **oran ($m_0/m_f$)** ile motorun $I_{\mathrm{sp}}$ değeridir. Yapısal ölü kütlesi (tank + gövde) ağır olan bir roket çok yakıt taşısa bile düşük $\Delta v$ üretir.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** $10\;\text{km}$ irtifada hava yoğunluğu deniz seviyesindekinin yaklaşık üçte birine düşmesine rağmen ticari yolcu uçakları neden bu yüksek irtifada seyreder?
   *İpucu:* Aynı gerçek hava hızında ($V$) veya aynı dinamik basınçta sürükleme ve motor özgül yakıt tüketimi etkilerini birlikte değerlendirin.

2. **Soru:** Bir uçağın kanat açıklık oranı ($AR$) artırıldığında hangi aerodinamik katsayı iyileşir ve yapısal olarak hangi bedel ödenir?
   *İpucu:* İndüklenmiş sürükleme ($1/(\pi e AR)$) ile kanat kökü eğilme momenti ve ağırlık ilişkisini kurun.

3. **Soru:** Kademeli roket tasarımında (staging) boşalan birinci kademe tanklarını fırlatıp atmanın Tsiolkovsky denklemine doğrudan etkisi nedir?
   *İpucu:* Sonraki kademenin $m_0/m_f$ oranındaki paydanın ($m_f$) nasıl küçüldüğünü açıklayın.

4. **Soru:** Bir rüzgâr tüneli deneyinde ölçekli modelin yalnızca şeklini küçültüp aynı hava hızını kullanmak neden gerçek uçuş $Re$ sayısını yakalamaz?
   *İpucu:* $Re = \rho V L / \mu$ ifadesinde karakteristik uzunluk ($L$) azaldığında hangi parametrenin (yoğunluk/basınç veya kriyojenik düşük viskozite) telafi edilmesi gerektiğini tartışın.

5. **Soru:** Ses hızına ($M = 1$) yaklaşan bir yolcu uçağında geriye ok açılı (swept-back) kanat kullanılmasının temel aerodinamik gerekçesi nedir?
   *İpucu:* Kanat hücum kenarına dik hız bileşeninin ($V_\infty \cos\Lambda$) kritik Mach sayısını nasıl ötelediğini açıklayın.

---

## Kaynakça

- **John D. Anderson Jr.** — *Introduction to Flight* & *Fundamentals of Aerodynamics*, McGraw-Hill.
- **Howard D. Curtis** — *Orbital Mechanics for Engineering Students*, Butterworth-Heinemann.
- **George P. Sutton & Oscar Biblarz** — *Rocket Propulsion Elements*, Wiley.
- **Daniel P. Raymer** — *Aircraft Design: A Conceptual Approach*, AIAA.
- **Robert C. Nelson** — *Flight Stability and Automatic Control*, McGraw-Hill.
