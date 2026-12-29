[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Nükleer Enerji Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Nükleer Enerji Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğadaki hiçbir şeyden korkulmaz; yalnızca anlaşılması gerekir.” — **Marie Curie***

Bu modül, **Nükleer Enerji Mühendisliği** disiplinini ayakta tutan çekirdek fiziği, radyoaktif bozunma, nötron fiziği ve kritiklik, ısıl-hidrolik enerji dönüşümü ve radyasyon güvenliği aksiyomlarını sunar. Kimyasal bir yanma tepkimesi atom başına yalnızca birkaç elektronvolt ($\text{eV}$) enerji açığa çıkarırken, bir $^{235}\text{U}$ çekirdeğinin fisyonu yaklaşık **$200\;\text{MeV}$** — yani yaklaşık elli milyon kat daha fazla — enerji üretir. Bu olağanüstü enerji yoğunluğu, reaktör kalbinde kendi kendini sürdüren zincirleme tepkimeyi **kararlılık, ısı çekimi ve çok katmanlı güvenlik bariyerleri (derinliğine savunma)** altında yönetmeyi mutlak zorunluluk kılar.

---

## 1. Epistemik Çekirdek İlkeler

- **Kütle–Enerji Eşdeğerliği ve Bağlanma Enerjisi:** Nükleer enerjinin kaynağı atomların elektron kabukları değil, nükleonları bir arada tutan güçlü çekirdek kuvvetidir. Fisyon (ağır çekirdeğin bölünmesi) ve füzyon (hafif çekirdeklerin birleşmesi), ürünlerin bağlanma enerjisi reaktanlardan büyük olduğunda ortaya çıkan kütle açığını ($\Delta m$) enerjiye çevirir.
- **Nötron Dengesi ve Kritiklik Kontrolü:** Bir nükleer reaktörde güç düzeyi, nötron üretim hızının soğurulma ve kaçak hızına oranı olan **etkin çoğaltma faktörü ($k_{\text{eff}}$)** ile belirlenir. Sabit güçte işletme tam olarak $k_{\text{eff}} = 1{,}00000$ dengesi gerektirir; reaktör kontrolünü pratikte mümkün kılan şey ise fisyon sonrası saniyeler içinde gecikmeli yayılan **gecikmiş nötronlardır (delayed neutrons, $\beta \approx 0{,}0065$)**.
- **Derinliğine Savunma (Defense-in-Depth) ve ALARA:** Hiçbir tekil güvenlik bariyerine güvenilmez; yakıt matrisi, zirkonyum zarf (cladding), reaktör basınç kabı ve betonarme koruma binası (containment) art arda dizilir. Radyasyon maruziyeti ise **"mümkün olan en düşük düzeyde" (ALARA)** tutulur.

<!-- uaos:gorsel -->
![Nükleer enerji santrali](../../../assets/lessons/nuclear_power_plant.webp)

> **🔎 Kavram Odağı · Nükleer enerji santrali** — Nükleer enerji santrali, ayrıca nükleer santral veya atom santrali olarak da bilinir, ısı kaynağı olarak bir nükleer reaktörün kullanıldığı bir tür termik santraldir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/N%C3%BCkleer_enerji_santrali)
>
> *Görsel: Pilat.Oueb · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Centrale-nucl%C3%A9aire-de-saint-alban-1.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Kütle–Enerji Eşdeğerliği ve Radyoaktif Bozunma

Kütle açığından ($\Delta m$) doğan enerji Einstein bağıntısıyla hesaplanır ($1\;\text{u} \approx 931{,}494\;\text{MeV}/c^2$):

$$E = \Delta m \, c^2$$

Kararsız çekirdeklerin sayısı ($N$) ve aktivitesi ($A = \lambda N$, Becquerel cinsinden) birinci derece üstel yasaya uyar:

$$N(t) = N_0 e^{-\lambda t}, \qquad T_{1/2} = \frac{\ln 2}{\lambda}$$

### 2.2. Makroskobik Tesir Kesiti ve Nötron Zayıflaması

Nötronların veya gama fotonlarının maddeyle etkileşim olasılığı **mikroskobik tesir kesiti ($\sigma$, barn = $10^{-24}\;\text{cm}^2$)** ile tanımlanır. Birim hacimdeki atom sayısı $N$ ($\text{çekirdek/cm}^3$) ile çarpıldığında **makroskobik tesir kesiti ($\Sigma$)** ve ortalama serbest yol ($\bar{\ell}$) elde edilir:

$$\Sigma = N \sigma \quad [\text{cm}^{-1}], \qquad \bar{\ell} = \frac{1}{\Sigma}, \qquad I(x) = I_0 e^{-\Sigma x}$$

Reaktör termal gücü ($P_{\text{th}}$), ortalama fisyon makroskobik tesir kesiti $\Sigma_f$, ortalama nötron akısı $\phi$, kalp hacmi $V$ ve fisyon başına salınan enerji $E_f \approx 200\;\text{MeV}$ üzerinden:

$$P_{\text{th}} = E_f \, \Sigma_f \, \phi \, V$$

### 2.3. Altı Faktör Formülü ve Reaktivite

Sonlu bir termal reaktörde etkin çoğaltma faktörü ($k_{\text{eff}}$), sonsuz ortam faktörü ($k_\infty$) ile hızlı ve termal kaçmama olasılıklarının ($P_{\text{FNL}}, P_{\text{TNL}}$) çarpımıdır:

$$k_{\text{eff}} = \underbrace{\eta \, f \, p \, \varepsilon}_{k_\infty} \, P_{\text{FNL}} \, P_{\text{TNL}}, \qquad \rho = \frac{k_{\text{eff}} - 1}{k_{\text{eff}}}$$

Burada $\eta$ yakıtta soğurulan termal nötron başına üretilen hızlı nötron sayısı, $f$ termal kullanım faktörü, $p$ rezonans kaçma olasılığı, $\varepsilon$ hızlı fisyon faktörü ve $\rho$ **reaktivitedir**.

### 2.4. Başlıca Güç Reaktörü Tipleri Karşılaştırma Tablosu

| Reaktör Tipi | Soğutucu / Moderatör | Yakıt Zenginliği | Tipik Isıl Verim | Öne Çıkan Özellik |
| :--- | :--- | :---: | :---: | :--- |
| **PWR (Basınçlı Su)** | Hafif su ($\approx 155\;\text{bar}$) | %3–5 $^{235}\text{U}$ | ~%33–35 | Çift çevrim, buhar üreteci ayrı |
| **BWR (Kaynar Su)** | Hafif su ($\approx 70\;\text{bar}$) | %2–4 $^{235}\text{U}$ | ~%33–34 | Tek çevrim, kalp içinde kaynama |
| **PHWR / CANDU** | Ağır su ($\text{D}_2\text{O}$) | Doğal uranyum (%0,71) | ~%30–32 | Çalışırken yakıt değişimi (online) |
| **VHTR / HTGR** | Helyum / Grafit | %8–20 TRISO | ~%45–50 | Yüksek sıcaklık proses ısısı |
| **SMR (Küçük Modüler)** | Su / Sıvı metal / Erimiş tuz | %5–19,75 HALEU | %33–45 | Fabrikada üretim, pasif güvenlik |

---

## 3. Nükleer Santral Enerji Dönüşüm ve Güvenlik Akışı

```mermaid
flowchart LR
    A["Fisyon Reaksiyonu (U-235, k_eff = 1)"] --> B["Birincil Soğutucu Döngüsü (Isı Çekimi)"]
    B --> C["Buhar Üreteci (PWR Isı Değiştirici)"]
    C --> D["Buhar Türbini & Elektrik Jeneratörü"]
    D --> E["Yoğuşturucu (Kondenser) & Soğutma Suyu"]
    E --> C
```

---

## 4. Adım Adım Çözümlü Örnek: Fisyon Yakıt Tüketimi ve Enerji Yoğunluğu

**Problem:** Bir PWR nükleer güç ünitesi $P_e = 1.000\;\text{MW}_e$ net elektrik gücü üretmekte ve santralin net termik verimi $\eta_{\text{th}} = \%33{,}3$ değerindedir. Her bir $^{235}\text{U}$ fisyonunda geri kazanılabilir enerji $E_f = 200\;\text{MeV}$ olarak kabul edildiğine göre; (a) reaktörün termal gücünü ($\text{MW}_{\text{th}}$), (b) saniyedeki fisyon sayısını ve (c) santral 1 tam yıl ($365\;\text{gün}$, kapasite faktörü $\%92$) çalıştığında tüketilen (fisyona uğrayan) $^{235}\text{U}$ kütlesini hesaplayıp aynı enerji için gereken taş kömürü miktarıyla ($\text{LCV} \approx 29\;\text{MJ/kg}$) karşılaştırınız.

**Çözüm:**

1. **Adım — Termik Güç ($P_{\text{th}}$):**
   $$P_{\text{th}} = \frac{P_e}{\eta_{\text{th}}} = \frac{1.000}{0{,}3333} \approx 3.000\;\text{MW}_{\text{th}} = 3{,}0 \times 10^9\;\text{J/s}$$

2. **Adım — Fisyon Başına Enerji (Joule):**
   $1\;\text{eV} = 1{,}602 \times 10^{-19}\;\text{J}$ olduğundan:
   $$E_f = 200 \times 10^6\;\text{eV} \times 1{,}602 \times 10^{-19}\;\text{J/eV} = 3{,}204 \times 10^{-11}\;\text{J/fisyon}$$

3. **Adım — Saniyedeki Fisyon Sayısı ($\dot{N}_f$):**
   $$\dot{N}_f = \frac{P_{\text{th}}}{E_f} = \frac{3{,}0 \times 10^9}{3{,}204 \times 10^{-11}} \approx 9{,}363 \times 10^{19}\;\text{fisyon/s}$$

4. **Adım — Yıllık Fisyona Uğrayan $^{235}\text{U}$ Kütlesi:**
   Etkin çalışma süresi:
   $$t = 365 \times 24 \times 3.600 \times 0{,}92 = 2{,}901 \times 10^7\;\text{s}$$
   Toplam fisyon sayısı: $N_{\text{tot}} = \dot{N}_f \cdot t = 9{,}363 \times 10^{19} \times 2{,}901 \times 10^7 \approx 2{,}716 \times 10^{27}\;\text{fisyon}$.
   Avogadro sayısı $N_A = 6{,}022 \times 10^{23}\;\text{atom/mol}$ ve molar kütle $M = 0{,}235\;\text{kg/mol}$ kullanılarak:
   $$m_{235} = \frac{N_{\text{tot}}}{N_A} \cdot M = \frac{2{,}716 \times 10^{27}}{6{,}022 \times 10^{23}} \times 0{,}235 \approx 1.060\;\text{kg}\;(\approx 1{,}06\;\text{ton})$$
   *(Not: Pratikte yakıt içinde $^{235}\text{U}$'nun bir kısmı nötron yakalayıp fisyona uğramadan $^{236}\text{U}$ olur ve $^{239}\text{Pu}$ da fisyona katılır; bu nedenle kalp yaklaşık 20–25 ton düşük zenginleştirilmiş $\text{UO}_2$ yüküyle çalışır.)*

5. **Adım — Eşdeğer Taş Kömürü Karşılaştırması:**
   Yıllık üretilen toplam termal enerji: $E_{\text{yıl}} = 3{,}0 \times 10^9 \times 2{,}901 \times 10^7 \approx 8{,}704 \times 10^{16}\;\text{J} = 8{,}704 \times 10^{10}\;\text{MJ}$.
   $$m_{\text{kömür}} = \frac{8{,}704 \times 10^{10}\;\text{MJ}}{29\;\text{MJ/kg}} \approx 3{,}00 \times 10^9\;\text{kg} = \mathbf{3{,}0\;\text{milyon ton kömür}}$$
   Yaklaşık **1,06 ton** fisyona uğrayan $^{235}\text{U}$, tam **3 milyon ton** taş kömürünün termal enerjisine eşdeğerdir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir nükleer güç santrali kritik bir arızada nükleer bomba gibi patlayabilir."*
   **Gerçek:** Güç reaktörleri yüzde 3–5 düzeyinde düşük zenginleştirilmiş uranyum (LEU) kullanır; oysa nükleer silah için yüzde 90'ın üzerinde yüksek zenginlik ve milisaniyelik süper-kritik birleştirme mekanizması gerekir. Fiziksel olarak güç santralinde nükleer patlama mümkün değildir; gerçek risk **kalp erimesi (ısıl yetersizlik)** ve radyoaktif sızıntı/hidrojen patlamasıdır.

2. **Yanılgı:** *"Acil kapatma (SCRAM) butonuna basılıp $k_{\text{eff}} < 1$ yapıldığında reaktörde ısı üretimi anında sıfıra düşer."*
   **Gerçek:** Zincirleme fisyon tepkimesi saniyeler içinde durur; ancak kalpte biriken fisyon ürünlerinin radyoaktif bozunmasından doğan **artık (decay) ısı** kapatma anında nominal gücün yaklaşık yüzde 6–7'si ($\approx 200\;\text{MW}_{\text{th}}$) kadardır ve günler/haftalar boyunca aktif veya pasif soğutma gerektirir.

3. **Yanılgı:** *"Radyasyonun tüm etkileri yalnızca akut yüksek dozda ortaya çıkar veya tam tersi en ufak doz bile kesin ölüme yol açar."*
   **Gerçek:** İyonlaştırıcı radyasyon etkileri **deterministik** (eşik doz üstü doku hasarı) ve **stokastik** (olasılıksal kanser riski) olarak ayrılır. Günlük doğal arka plan radyasyonu ($\approx 2\text{–}3\;\text{mSv/yıl}$) mevcuttur; mühendislik güvenliği zaman, mesafe ($1/r^2$) ve zırhlama ($e^{-\mu x}$) ilkeleriyle ALARA sınırlarını uygular.

4. **Yanılgı:** *"Reaktörde moderatörün görevi nötronları soğurarak reaksiyonu yavaşlatmaktır."*
   **Gerçek:** Moderatör (su, ağır su, grafit) hızlı nötronları **soğurmak için değil**, elastik çarpışmalarla enerjilerini $\sim 2\;\text{MeV}$'den termal enerjiye ($\sim 0{,}025\;\text{eV}$) **düşürerek** $^{235}\text{U}$ fisyon tesir kesitini yüzlerce kat büyütmek için kullanılır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir hafif su reaktöründe (PWR) soğutucu su sıcaklığı arttığında su yoğunluğu azaldığı için moderasyon düşer; bu durum reaktivite ($\rho$) üzerinde nasıl bir **doğal güvenlik geri bildirimi** yaratır?
   *İpucu:* Negatif sıcaklık/boşluk katsayısının güç artışını kendi kendine frenlemesini açıklayın.

2. **Soru:** Gecikmiş nötron kesri ($\beta \approx 0{,}0065$) olmasaydı bir reaktörün kontrol çubuklarıyla insan veya mekanik sistem tarafından yönetilmesi neden imkânsız olurdu?
   *İpucu:* Anlık (prompt) nötron ömrü ($\sim 10^{-4}\;\text{s}$) ile gecikmiş nötron ortalama süresini ($\sim 12\;\text{s}$) karşılaştırın.

3. **Soru:** Gama radyasyonu zırhlama malzemesi olarak neden plastik yerine kurşun veya yüksek yoğunluklu beton tercih edilirken, nötron zırhlamasında su veya borlu polietilen kullanılır?
   *İpucu:* Yüksek atom numaralı ($Z$) çekirdeklerin fotoelektrik/Compton etkisi ile hafif hidrojen çekirdeklerinin elastik enerji aktarımını karşılaştırın.

4. **Soru:** Bir radyoizotopun yarı ömrü $T_{1/2} = 30\;\text{yıl}$ ise aktivitesinin başlangıç değerinin yüzde 12,5'ine düşmesi için kaç yıl geçmelidir?
   *İpucu:* $(1/2)^n = 0{,}125$ eşitliğinde yarı ömür sayısını ($n$) bulun.

5. **Soru:** Nükleer atık yönetiminde "geçici depolama", "yeniden işleme (reprocessing)" ve "derin jeolojik depolama" arasındaki temel mühendislik fark nedir?
   *İpucu:* Kısa ömürlü ısı üreten fisyon ürünleri ile uzun ömürlü aktinitlerin yönetimini ayırın.

---

## Kaynakça

- **John R. Lamarsh & Anthony J. Baratta** — *Introduction to Nuclear Engineering*, Pearson.
- **James J. Duderstadt & Louis J. Hamilton** — *Nuclear Reactor Analysis*, Wiley.
- **Neil E. Todreas & Mujid S. Kazimi** — *Nuclear Systems I: Thermal Hydraulic Fundamentals*, CRC Press.
- **Kenneth S. Krane** — *Introductory Nuclear Physics*, Wiley.
- **IAEA** — *Fundamental Safety Principles (SF-1)* ve *Nuclear Safety Standards*.
