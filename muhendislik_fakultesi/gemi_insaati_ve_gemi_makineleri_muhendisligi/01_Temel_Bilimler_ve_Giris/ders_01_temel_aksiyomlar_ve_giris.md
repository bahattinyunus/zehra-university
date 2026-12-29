[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Gemi İnşaatı ve Gemi Makineleri Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Gemi İnşaatı ve Gemi Makineleri Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Bir gemi, okyanusun kaotik dalga yüklerine ve kendi iç makinelerinin kuvvetlerine karşı aynı anda yüzen, dengede duran, ilerleyen ve mürettebatını koruyan hareketli bir mühendislik kentidir.” — **William Froude***

Bu modül, **Gemi İnşaatı ve Gemi Makineleri Mühendisliği** disiplinini ayakta tutan temel aksiyomları, **Arşimet hidrostatik dengesi** ve gemi stabilitesini ($\mathrm{GM}$, $\mathrm{GZ}$ doğrultucu kol), tekne direnci ve boyutsuz benzerlik yasasını (**Froude Sayısı**), yapısal kiriş/boylamasına mukavemeti, ayrıca **gemi sevk (propulsion)** ve enerji verimliliği ilkelerini bütüncül olarak tanıtır. Kademe 02–04 arasındaki gemi geometrisi, hidrodinamik, gemi mukavemeti, dizel/hibrit ana makineler ve tersane üretim dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Tasarım Sarmalı

Gemi mühendisliğinde tüm alt sistemler birbirine sıkı sıkıya bağlıdır; makine ağırlığındaki bir artış deplasmanı, su çekimini (draft), direnci ve yakıt tüketimini zincirleme değiştirir. Bu nedenle tasarım doğrusal değil, **Evans Tasarım Sarmalı (Design Spiral)** şeklinde iteratiftir. Üç temel aksiyom geçerlidir:

1. **Yüzdürülebilirlik ve Stabilite Aksiyomu (Önce Batmama ve Devrilmeme):** Bir gemi yalnızca toplam ağırlığını kaldırmakla kalmamalı ($\Delta = \rho g \nabla$); hasarlı ve hasarsız hâllerde yatma momenti sonrasında kendi kendini doğrultabilmelidir ($\mathrm{GM} > 0$ ve yeterli $\mathrm{GZ}$ eğrisi alanı).
2. **Direnç–Sevk ve Boyutsal Benzerlik Aksiyomu:** Gemi hızı arttıkça sürtünme ve özellikle dalga yapma direnci sert biçimde yükselir. Model havuzu deneylerinden tam ölçekli gemiye geçiş **Froude** (dalga) ve **Reynolds** (sürtünme) sayılarıyla kurulur.
3. **Yapısal Bütünlük, Denizde Can Emniyeti ve Karbonsuzlaşma Aksiyomu:** Gemi gövdesi ekstrem dalga eğilme momentlerine (*hogging* / *sagging*), korozyona ve yorulmaya karşı klas kuralları (IACS, Türk Loydu, DNV, Lloyd's) ve **IMO** düzenlemeleri (SOLAS, MARPOL, EEDI/CII) altında tasarlanır.

<!-- uaos:gorsel -->
![Gemi inşaatı ve deniz mühendisliği](../../../assets/lessons/shipbuilding.webp)

> **🔎 Kavram Odağı · Gemi inşaatı ve deniz mühendisliği** — Gemi inşaatı ve deniz mühendisliği, gemilerin, yatların, denizaltıların ve petrol platformları gibi açık deniz yapılarının tasarım, analiz ve üretim süreçlerini kapsayan bir mühendislik disiplinidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Gemi_in%C5%9Faat%C4%B1_ve_deniz_m%C3%BChendisli%C4%9Fi)
>
> *Görsel: Winslow Homer · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Shipbuilding.png)*
<!-- /uaos:gorsel -->

---

## 2. Hidrostatik Denge, Form Katsayıları ve Hidrodinamik Yasalar

### Deplasman, Blok Katsayısı ($C_B$) ve Enine Stabilite ($\mathrm{GM}$)
Gemi gövdesinin su altı hacmi ($\nabla$), boy ($L$), genişlik ($B$) ve su çekimi ($T$) kullanılarak **Blok Katsayısı ($C_B$)** ile karakterize edilir:

$$\Delta = \rho_{\text{deniz}} \cdot \nabla = \rho_{\text{deniz}} \cdot (L \cdot B \cdot T \cdot C_B)$$

Burada $\rho_{\text{deniz}} \approx 1,025\text{ ton/m}^3$. Dökme yük/tanker gemileri ($C_B \approx 0,80\text{–}0,85$) yüksek taşıma kapasitesi için dolgun; konteyner/savaş gemileri ($C_B \approx 0,55\text{–}0,68$) yüksek hız ve düşük dalga direnci için narin formda tasarlanır.

Küçük yalpa açılarında ($\theta \lesssim 10^\circ$) geminin başlangıç enine dengesi **Metasantrik Yükseklik ($\mathrm{GM}$)** ve **Doğrultucu Kol ($\mathrm{GZ}$)** ile ölçülür:

$$\mathrm{GM} = \mathrm{KB} + \mathrm{BM} - \mathrm{KG}, \qquad \mathrm{BM} = \frac{I_T}{\nabla}, \qquad \mathrm{GZ} \approx \mathrm{GM} \sin\theta$$

Burada $K$ omurga (keel), $B$ sephiye (kaldırma kuvveti) merkezi, $G$ ağırlık merkezi, $M$ metasantr ve $I_T$ su hattı alanının boylamasına eksene göre enine atalet momentidir. Dikdörtgen (barge) prizmatik bir su hattı için $I_T = \frac{L B^3}{12}$ olur. *(Aşırı büyük $\mathrm{GM}$ “sert gemi” — konforsuz hızlı yalpa; çok küçük/negatif $\mathrm{GM}$ ise “yumuşak/kararsız gemi” ve alabora riski demektir.)*

### Froude Sayısı ($Fn$) ve Sevk Gücü Zinciri
Dalga yapma direncinin temel boyutsuz sayısı **Froude Sayısı**dır:

$$Fn = \frac{V}{\sqrt{g \cdot L}}$$

Burada $V$ gemi hızı ($\text{m/s}$; $1\text{ knot} = 0,5144\text{ m/s}$), $g = 9,81\text{ m/s}^2$, $L$ su hattı boyudur ($\text{m}$). Toplam efektif çekme gücü $P_E = R_T \cdot V$ iken, pervane ve şaft kayıpları (**toplam sevk verimi, $\eta_D \approx 0,60\text{–}0,72$**) üzerinden gerekli **fren gücü ($P_B$)** bulunur:

$$P_B = \frac{P_E}{\eta_D \cdot \eta_s} = \frac{R_T \cdot V}{\eta_{\text{toplam}}}$$

### Başlıca Gemi Tipleri ve Hidrostatik/Hidrodinamik Parametreler Tablosu

| Gemi Tipi | Tipik Blok Katsayısı ($C_B$) | Tipik Froude Sayısı ($Fn$) | Tipik Servis Hızı (knot) | Ana Tasarım Önceliği |
| :--- | :--- | :--- | :--- | :--- |
| **VLCC Tanker / Dökme Yük** | 0,80 – 0,85 | 0,14 – 0,17 | 13 – 15 | Maksimum yük kapasitesi / ton-mil verimi |
| **Genel Kargo / Kimyasal** | 0,72 – 0,78 | 0,18 – 0,22 | 12 – 15 | Esnek yükleme & liman uyumu |
| **Konteyner Gemisi** | 0,58 – 0,68 | 0,22 – 0,27 | 18 – 24 | Yüksek hız, düşük direnç, güverte stabilitesi |
| **Ro-Ro / Yolcu (Feribot)** | 0,55 – 0,65 | 0,25 – 0,32 | 18 – 26 | Yolcu konforu, hasarlı stabilite (SOLAS) |

---

## 3. Kavramsal Gemi Tasarım Sarmalı ve İnşa Akışı

```mermaid
flowchart LR
    A["Görev Tanımı (Yük / Hız / Menzil)"] --> B["Ön Form, Deplasman & Hidrostatik"]
    B --> C["Direnç, Froude & Pervane/Makine Seçimi"]
    C --> D["Hasarsız/Hasarlı Stabilite & Kiriş Mukavemeti"]
    D --> E["Klas Onayı, Blok İmalat & Deniz Tecrübesi"]
    E -->|"İterasyon (Tasarım Sarmalı) & EEDI/CII"| B
```

---

## 4. Adım Adım Uygulamalı Mühendislik Problemi: Prizmatik Duba Stabilitesi ve Sevk Gücü

**Senaryo:** İç limanda ekipman taşıyacak dikdörtgen kesitli (barge tipi, $C_B = 1,0$) çelik bir dubanın su hattı boyu **$L = 40\text{ m}$**, genişliği **$B = 12\text{ m}$**, yüklü su çekimi **$T = 2,0\text{ m}$** ve yüklenmiş ağırlık merkezi yüksekliği **$\mathrm{KG} = 3,5\text{ m}$** olarak belirlenmiştir. Deniz suyu yoğunluğu $\rho = 1,025\text{ ton/m}^3$'tür. Ayrıca dubanın $V = 4\text{ m/s}$ ($\approx 7,8\text{ knot}$) hızda toplam direnci $R_T = 45\text{ kN}$ ve toplam sevk/şaft verimi $\eta_{\text{toplam}} = 0,60$ olarak ölçülmüştür.

1. **Adım 1 — Hacim ve Deplasman Hesabı:**
   - Su altı hacmi: $\nabla = 40 \times 12 \times 2,0 = \mathbf{960\text{ m}^3}$.
   - Toplam deplasman: $\Delta = 1,025 \times 960 = \mathbf{984\text{ ton}}$.
2. **Adım 2 — Enine Metasantrik Yükseklik ($\mathrm{GM}$) ve Stabilite Doğrulaması:**
   - Dikdörtgen prizma için sephiye merkezi yüksekliği: $\mathrm{KB} = \frac{T}{2} = \frac{2,0}{2} = \mathbf{1,00\text{ m}}$.
   - Su hattı enine atalet momenti:
     $$I_T = \frac{L B^3}{12} = \frac{40 \times 12^3}{12} = \frac{40 \times 1728}{12} = \mathbf{5.760\text{ m}^4}$$
   - Metasantrik yarıçap:
     $$\mathrm{BM} = \frac{I_T}{\nabla} = \frac{5.760}{960} = \mathbf{6,00\text{ m}}$$
   - Enine metasantrik yükseklik:
     $$\mathrm{GM} = \mathrm{KB} + \mathrm{BM} - \mathrm{KG} = 1,00 + 6,00 - 3,50 = \mathbf{+3,50\text{ m}} > 0$$
   *Yorum:* Geniş $B$ sayesinde $\mathrm{BM}$ çok büyüktür; duba başlangıç stabilitesi açısından **çok kararlıdır (sert)**! (Güverte üstünde sıvı taşıyorsa *serbest yüzey etkisi — free surface effect* ayrıca düşülmelidir.)
3. **Adım 3 — Froude Sayısı ve Gerekli Ana Makine Gücü:**
   - Froude sayısı:
     $$Fn = \frac{4,0}{\sqrt{9,81 \times 40}} = \frac{4,0}{\sqrt{392,4}} \approx \mathbf{0,202}$$
   - Efektif güç: $P_E = R_T \cdot V = 45\text{ kN} \times 4\text{ m/s} = \mathbf{180\text{ kW}}$.
   - Gerekli makine fren gücü:
     $$P_B = \frac{180}{0,60} = \mathbf{300\text{ kW}}\ (\approx 402\text{ hp})$$
   Sea margin (deniz/rüzgâr payı, tipik %15–20) eklendiğinde en az **360 kW** sürekli güçlü bir ana makine seçimi uygundur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Bir geminin $\mathrm{GM}$ değeri ne kadar büyük olursa gemi o kadar güvenli ve iyidir.”** *Eleştiri:* Çok yüksek $\mathrm{GM}$ aşırı sert ve ani yalpa (*stiff ship*) üretir; güvertedeki yük bağları kopabilir ve mürettebat konforu/güvenliği çöker. Stabilite mutlaka *yeterli ama dengeli* olmalıdır.
- **Yanılgı 2: “Kısmen dolu yakıt veya balast tankı sadece ağırlık oluşturur; stabiliteyi etkilemez.”** *Eleştiri:* **Serbest yüzey etkisi (FSE)** geminin yalpa anında sıvının alçak tarafa akmasıyla ağırlık merkezini sanal olarak yukarı taşır ve $\mathrm{GM}$'yi ciddi biçimde düşürür! Geniş tankların boylamasına bölmeyle (*centerline bulkhead*) ayrılması bu etkiyi $1/n^2$ oranında küçültür.
- **Yanılgı 3: “Çelik suyun yoğunluğundan yaklaşık 8 kat ağır olduğu için gemiler sadece motor gücüyle su üstünde kalır.”** *Eleştiri:* Ortalama yoğunluk (*toplam kütle / su altı kapalı hacim*) belirleyicidir; içi hava dolu çelik gövde, aynı hacimdeki su kütlesinden hafif olduğu için durgun hâlde dahi Arşimet ilkesiyle yüzer.
- **Yanılgı 4: “Model havuzu deneyinde gemi ile model aynı hızda çekilmelidir.”** *Eleştiri:* Dalga direnci benzerliği için aynı **hızda** değil, aynı **Froude sayısında** ($V_m / \sqrt{L_m} = V_s / \sqrt{L_s}$) çekim yapılır.

---

## 6. Öz Değerlendirme Soruları

1. **Boyu 100 m, genişliği 16 m, su çekimi 5 m ve blok katsayısı $C_B = 0,75$ olan bir geminin deniz suyundaki ($\rho = 1,025\text{ ton/m}^3$) deplasmanı kaç tondur?** *(İpucu: $\Delta = \rho \cdot L \cdot B \cdot T \cdot C_B$.)*
2. **Genişlik ($B$) değerinin 12 m'den 14 m'ye çıkması dikdörtgen prizmatik bir dubada enine atalet momentini ($I_T = LB^3/12$) ve $\mathrm{GM}$ değerini nasıl etkiler?** *(İpucu: $B^3$ bağımlılığı nedeniyle büyük artış!)*
3. **100 m boyundaki bir geminin tam ölçekli hızı 20 knot ise, 1/25 ölçekli ($L_m = 4\text{ m}$) model havuzu deneyinde aynı Froude sayısı için model hızı kaç knot olmalıdır?** *(İpucu: $V_m = V_s \sqrt{L_m / L_s}$.)*
4. **Kısmen dolu geniş bir tankta boylamasına perde eklemenin “serbest yüzey etkisini” (FSE) neden dramatik biçimde azalttığını açıklayın.** *(İpucu: Sıvı yüzeyinin enine atalet momenti $b^3$ ile orantılıdır.)*
5. **Bir gemi tasarımında IMO EEDI ve CII düzenlemeleri mühendisin gövde formu, hız ve ana makine seçimini nasıl yönlendirmektedir?** *(İpucu: Ton-mil başına $\mathrm{CO}_2$ emisyonunu azaltmak — yavaş seyir, daha verimli pervane ve alternatif yakıtlar.)*

---

## Kaynakça

- **E. C. Tupper / K. J. Rawson & E. C. Tupper** — *Basic Ship Theory*: Hidrostatik, stabilite, direnç ve mukavemetin klasik iki ciltlik eseri.
- **E. V. Lewis (Ed.) / J. R. Paulling (SNAME)** — *Principles of Naval Architecture (PNA)*: Gemi inşaatı mühendisliğinin evrensel başyapıtı.
- **J. Carlton** — *Marine Propellers and Propulsion*: Pervane hidrodinamiği, kavitasyon ve sevk verimi.
- **H. Schneekluth & V. Bertram** — *Ship Design for Efficiency and Economy*: Evans tasarım sarmalı ve form optimizasyonu.
- **IMO / IACS** — *SOLAS*, *MARPOL Annex VI (EEDI/CII)* ve *International Code on Intact Stability (IS Code 2008)*.
