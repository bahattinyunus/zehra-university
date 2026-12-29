[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Cevher Hazırlama Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Cevher Hazırlama Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Yer kabuğundaki değerli mineraller asla saf hâlde beklemez; cevher hazırlama, doğanın karmaşık kayacından mühendislik fiziği ve yüzey kimyasıyla yüksek tenörlü metalik serveti verimle ayırma sanatıdır.” — **A. M. Gaudin***

Bu modül, **Cevher Hazırlama Mühendisliği** disiplinini ayakta tutan temel aksiyomları, serbestleşme (liberation) ve boyut küçültme (kırma-öğütme) enerjisi yasalarını (Bond İş İndeksi), ayırma/zenginleştirme metalürjik kütle denkliği ve randıman hesaplarını, ayrıca gravite, manyetik ve **köpük flotasyonu** prensiplerini bütüncül olarak tanıtır. Kademe 02–04 arasındaki cevher ufalama, eleme/sınıflandırma, flotasyon kimyası, hidrometalurji, susuzlandırma ve atık yönetimi dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Prosesin Doğası

Cevher hazırlama (mineral processing), madenden çıkarılan ham cevheri (*tüvenan / Run-of-Mine — ROM*) kimyasal yapısını bozmadan fiziksel ve fiziko-kimyasal yöntemlerle **konsantre** (değerli mineralce zengin) ve **artık / gang** (ekonomik değeri olmayan) ürünlere ayırır. Üç değişmez aksiyom geçerlidir:

1. **“Ayırmadan Önce Serbestleştir” Aksiyomu:** Değerli mineral taneciği gang mineraline kilitli olduğu sürece hiçbir ayırıcı mükemmel konsantre üretemez. Ancak aşırı öğütme (*overgrinding*) hem gereksiz elektrik tüketir hem de çok ince **şlam** üreterek flotasyon ve susuzlandırma verimini çökertir.
2. **İki Ürünlü Kütle ve Metal Korunumu Aksiyomu:** Hiçbir zenginleştirme ünitesi yoktan metal üretmez veya yok etmez. Besleme ($F$), konsantre ($C$) ve artık ($T$) debileri ile tenörleri ($f, c, t$) aynı anda kapanmak zorundadır.
3. **Tenör–Randıman (Grade–Recovery) Ödünleşimi Aksiyomu:** Çoğu ayırma sürecinde yüksek konsantre tenörü ($c$) ile yüksek metal kazanım randımanı ($R$) ters yönlü hareket eder; optimum çalışma noktası metalürjik değil **ekonomik (izabe/pazarlama dâhil)** gelirle belirlenir.

<!-- uaos:gorsel -->
![Flotasyon](../../../assets/lessons/froth_flotation.webp)

> **🔎 Kavram Odağı · Flotasyon** — Flotasyon veya yüzdürme yöntemi, üretilecek cevherin suya yatkınlığı (hidrofilik) ve suya karşıtlığı (hidrofobik) özelliklerini kullanarak sıvı içerisinde kabarcık oluşturarak suda yüzmesi veya batması ile diğer malzemelerden ayrılmasını sağlayan bir zenginleştirme yöntemidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Flotasyon)
>
> *Görsel: Dhatfield · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flotation_cell.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Boyut Küçültme Yasaları, Metalürjik Denge ve Ayırma Mekanizmaları

### Bond Öğütme Enerjisi Denklemi (Üçüncü Ufalama Yasası)
Madencilikte ve cevher hazırlamada toplam enerji tüketiminin yaklaşık **%50–70'i** kırma-öğütmede harcanır. Bir cevherin $F_{80}$ (µm) boyutundan $P_{80}$ (µm) boyutuna öğütülmesi için gereken özgül elektrik enerjisi ($W$, kWh/ton):

$$W = 10 \cdot W_i \left(\frac{1}{\sqrt{P_{80}}} - \frac{1}{\sqrt{F_{80}}}\right)$$

Burada $W_i$ cevhere özgü **Bond İş İndeksi**dir ($\text{kWh/ton}$ — örneğin kalker ~10–12, sert kuvars/bazalt ~16–20 kWh/ton); $F_{80}$ ve $P_{80}$ sırasıyla besleme ve ürünün %80'inin geçtiği elek açıklıklarıdır (µm).

### İki Ürünlü Kütle Denkliği, Konsantrasyon Oranı ve Randıman
Kararlı bir zenginleştirme devresinde toplam kütle ve değerli metal korunumu:

$$F = C + T \qquad \text{ve} \qquad F \cdot f = C \cdot c + T \cdot t$$

Buradan beslemeye oranla konsantre ağırlık verimi ($C/F$) ve **metal kazanım randımanı ($R$)** doğrudan tenörlerden türetilir:

$$\frac{C}{F} = \frac{f - t}{c - t}, \qquad R\ (\%) = \frac{C \cdot c}{F \cdot f} \times 100 = \frac{c(f - t)}{f(c - t)} \times 100$$

Ayrıca **Konsantrasyon Oranı ($K$):** $K = F / C = (c - t) / (f - t)$ ve **Zenginleşme Oranı:** $c / f$.

### Başlıca Zenginleştirme Yöntemleri ve Fiziksel Ayırma Özellikleri Tablosu

| Yöntem | Ayırma Özelliği | Etkili Tane Boyutu | Tipik Cevher Örneği |
| :--- | :--- | :--- | :--- |
| **Ağır Ortam / Jig / Sallantılı Masa** | Özgül ağırlık (yoğunluk) farkı | ~0,05 – 50 mm | Kömür, kromit, kalay, altın |
| **Manyetik Ayırma (LIMS/WHIMS)** | Manyetik duyarlılık ($\chi$) | ~0,02 – 10 mm | Manyetit, hematit, ilmenit |
| **Elektrostatik Ayırma** | Elektriksel iletkenlik farkı | ~0,07 – 1 mm | Rutil, zirkon, kuvars-feldispat |
| **Köpük Flotasyonu** | Yüzey hidrofobisitesi (temas açısı $\theta$) | ~10 – 200 µm | Bakır (kalkopirit), kurşun-çinko, fosfat, bor |

### Flotasyon Reaktifleri ve Yüzey Kimyası
İnce öğütülmüş pülpte hidrofobik (su sevmeyen) mineral taneleri hava kabarcıklarına tutunup köpük tabakasına yükselir, hidrofilik gang mineralleri ise hücrede kalır. Üç temel reaktif grubu birlikte çalışır:
- **Toplayıcı (Collector — ör. ksantat):** Hedef mineral yüzeyine seçici olarak tutunup onu hidrofobikleştirir.
- **Köpürtücü (Frother — ör. çam yağı, MIBC):** Hava kabarcıklarının küçük, kararlı ve mineral taşıyabilir kalmasını sağlar.
- **Düzenleyici / Bastırıcı (Depressant / pH ayarlayıcı — ör. kireç, $\mathrm{NaCN}$):** İstenmeyen minerallerin (ör. pirit) yüzmesini önler.

---

## 3. Kavramsal Cevher Hazırlama Tesisi Akım Şeması

```mermaid
flowchart LR
    A["Tüvenan Cevher (ROM)"] --> B["Kırma & Eleme (Çeneli / Konik)"]
    B --> C["Öğütme & Sınıflandırma (Değirmen + Hidrosiklon)"]
    C --> D["Zenginleştirme (Flotasyon / Gravite / Manyetik)"]
    D --> E["Susuzlandırma (Tikner + Filtre) -> Konsantre"]
    D -->|"Artık Su Geri Dönüşümü"| F["Güvenli Atık Barajı / Kuru Depolama"]
```

---

## 4. Adım Adım Uygulamalı Mühendislik Hesabı: Bakır Flotasyon Devresi ve Bond Enerjisi

**Senaryo:** Saatte **$F = 200\text{ ton/saat}$** kapasiteli bir bakır flotasyon tesisi **%1,0 Cu** tenörlü ($f$) cevher işlemektedir. Tesis sonucunda **%25,0 Cu** tenörlü konsantre ($c$) ve **%0,10 Cu** tenörlü artık ($t$) elde edilmiştir. Ayrıca bilyalı değirmende cevher $F_{80} = 2.500\text{ µm}$ boyutundan $P_{80} = 100\text{ µm}$ boyutuna öğütülmekte olup cevherin Bond İş İndeksi $W_i = 15\text{ kWh/ton}$'dur.

1. **Adım 1 — Konsantre ve Artık Tonajı (Kütle Denkliği):**
   $$\frac{C}{F} = \frac{f - t}{c - t} = \frac{1,0 - 0,10}{25,0 - 0,10} = \frac{0,90}{24,90} \approx 0,03614\ (\%3,61)$$
   - Saatlik konsantre üretimi: $C = 200 \times 0,03614 \approx \mathbf{7,23\text{ ton/saat}}$.
   - Saatlik artık miktarı: $T = 200 - 7,23 = \mathbf{192,77\text{ ton/saat}}$.
2. **Adım 2 — Bakır Kazanım Randımanı ($R$):**
   - Beslenen metal bakır: $200 \times 0,010 = 2,00\text{ ton Cu/saat}$.
   - Konsantreye alınan bakır: $7,23 \times 0,250 \approx 1,807\text{ ton Cu/saat}$.
   - Randıman:
     $$R = \frac{1,807}{2,00} \times 100 \approx \mathbf{\%90,4}$$
   *(Formülle doğrulama: $\frac{25,0 \times 0,90}{1,0 \times 24,90} \times 100 = \%90,36$. ✓)*
3. **Adım 3 — Öğütme Özgül Enerjisi ve Değirmen Gücü (Bond Denklemi):**
   $$W = 10 \times 15 \left(\frac{1}{\sqrt{100}} - \frac{1}{\sqrt{2500}}\right) = 150 \left(\frac{1}{10} - \frac{1}{50}\right) = 150 \times 0,08 = \mathbf{12,0\text{ kWh/ton}}$$
   - 200 ton/saat için gerekli net öğütme gücü:
     $$P = 200\text{ ton/saat} \times 12,0\text{ kWh/ton} = \mathbf{2.400\text{ kW}\ (2,4\text{ MW})}$$
   *Mühendislik Notu:* Hidrosiklonla **kapalı devre** çalışarak aşırı öğütmeyi önlemek, hem 2,4 MW'lık elektrik faturasını korur hem de şlam kaybını engelleyerek %90,4'lük randımanı sürdürür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Cevheri ne kadar ince öğütürsek o kadar yüksek randıman alırız.”** *Eleştiri:* İnce tanelerde enerji maliyeti $\propto 1/\sqrt{P_{80}}$ ile patlar ve 10 µm altındaki şlam taneler kabarcıklarla çarpışamadığı gibi reaktifleri sünger gibi tüketerek flotasyon seçiciliğini yıkar.
- **Yanılgı 2: “Tenörün yüksek çıkması her zaman tesisin çok verimli çalıştığını kanıtlar.”** *Eleştiri:* Temizleme aşamasını aşırı sertleştirerek %30 Cu tenörlü konsantre üretilebilir; ancak bakırın yarısı artığa kaçıp randıman %50'ye düşerse işletme ağır zarar eder. Tenör ve randıman **her zaman birlikte** raporlanır.
- **Yanılgı 3: “Flotasyon yalnızca minerallerin özgül ağırlığıyla (hafif olanın yüzmesiyle) çalışır.”** *Eleştiri:* Ağır metal sülfürler (ör. galen — PbS, yoğunluğu 7,5 g/cm³!) bile hidrofobik yapıldıklarında hava kabarcıklarıyla kolayca yüzdürülür; flotasyon yoğunluk değil **yüzey kimyası** yöntemidir.
- **Yanılgı 4: “Su ve kimyasallar ucuzdur; atık barajı sadece mevzuat formalitesidir.”** *Eleştiri:* Modern tesislerde proses suyunun **%80–90'ı** tikner ve filtrelerden geri kazanılır; güvenli atık yönetimi (Global Industry Standard on Tailings Management) çevre ve insan hayatı için mutlak önceliktir.

---

## 6. Öz Değerlendirme Soruları

1. **Bond yasasına göre $W_i = 14\text{ kWh/ton}$ olan bir cevheri $F_{80} = 1.600\text{ µm}$'den $P_{80} = 64\text{ µm}$'ye öğütmek için ton başına kaç kWh enerji gerekir?** *(İpucu: $\sqrt{64}=8$, $\sqrt{1600}=40$.)*
2. **Besleme tenörü %2,0, konsantre tenörü %40,0 ve artık tenörü %0,20 olan bir tesiste 100 ton/saat beslemede konsantre miktarı ($C$) ve randıman ($R$) kaçtır?** *(İpucu: İki ürünlü kütle denkliğini kullanın.)*
3. **Köpük flotasyonunda toplayıcı, köpürtücü ve bastırıcı reaktiflerin her birinin mineral-kabarcık sistemi üzerindeki görevini kısaca açıklayın.** *(İpucu: Hidrofobisite, kabarcık kararlılığı ve seçicilik.)*
4. **Öğütme devrelerinde açık devre yerine hidrosiklonlu kapalı devre kullanmanın hem enerji hem de flotasyon verimi açısından iki temel avantajını yazın.** *(İpucu: Boyut dağılımının daralması ve aşırı öğütme/şlam önleme.)*
5. **Tenör–randıman (Grade–Recovery) eğrisi üzerinde işletme noktasını belirlerken neden sadece metalürjik test verisi değil, izabe ve taşıma maliyetleri de hesaba katılmalıdır?** *(İpucu: Net İzabe Getirisi — Net Smelter Return, NSR.)*

---

## Kaynakça

- **B. A. Wills & J. A. Finch** — *Wills’ Mineral Processing Technology*: Cevher hazırlamanın evrensel başyapıtı.
- **E. G. Kelly & D. J. Spottiswood** — *Introduction to Mineral Processing*: Ayırma mekanizmaları, akım şemaları ve kütle denkliği.
- **A. M. Gaudin / M. C. Fuerstenau** — *Flotation*: Yüzey kimyası, reaktifler ve flotasyon kinetiği klasiği.
- **S. K. Kawatra / R. O. Burt** — *Advances in Comminution* ve *Gravity Concentration Technology*.
- **ICMM / UNEP / PRI** — *Global Industry Standard on Tailings Management (GISTM)*: Güvenli atık ve su yönetimi standardı.
