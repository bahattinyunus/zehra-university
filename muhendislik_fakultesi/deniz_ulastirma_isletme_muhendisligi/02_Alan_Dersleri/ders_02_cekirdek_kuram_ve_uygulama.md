[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Deniz Ulaştırma İşletme Mühendisliği: Çekirdek Kuram ve Uygulama
### *Deniz Ulaştırma İşletme Mühendisliği · Kademe 02 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Optimizasyon, istatistiksel kalite, simülasyon, üretim planlama ve tedarik zinciri yönetimini tek sistem çerçevesinde birleştirir. Bu modül, **Deniz Ulaştırma İşletme Mühendisliği** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Deniz ulaştırma işletme mühendisliğinin çekirdek kuramı; gemi operasyonları ve emniyetli seyir (COLREGs, stabilite, yükleme) ile liman-tedarik zinciri mühendisliğini (kuyruk teorisi, envanter optimizasyonu, kapasite planlama) aynı analitik sistemde buluşturur. Bir konteyner veya dökme yük limanında rıhtım doluluk oranı yükseldikçe gemi bekleme süreleri doğrusal değil, kapasite sınırına yaklaştıkça hızla büyüyen bir eğri izler.

Bu doğrusal olmayan davranış Kingman yaklaşımıyla açıklanır: ortalama bekleme süresi hem rıhtım kullanım oranına ($\rho / (1 - \rho)$) hem de gemi geliş ve elleçleme sürelerindeki değişkenliğe ($c_a^2 + c_s^2$) duyarlıdır. Dolayısıyla rıhtım uzatmak kadar gemi varış sapmalarını azaltmak ve vinç performansını kararlı kılmak da demuraj maliyetlerini düşüren çekirdek mühendislik stratejisidir.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Sistem Mühendisliği ve Süreç Analizi | VSM, iş etüdü, ergonomi ve BPMN süreç haritalama | Değer akış haritası |
| 3–4 | Olasılık ve Mühendislik İstatistiği | Dağılımlar, güven aralıkları, ANOVA ve regresyon | İstatistiksel kalite raporu |
| 5–6 | Yöneylem Araştırması I (Deterministik) | LP, Simpleks, duyarlılık analizi, ulaştırma ve atama | PuLP/OR-Tools optimizasyon |
| 7–8 | Yöneylem Araştırması II (Stokastik) | Markov zincirleri, kuyruk teorisi ve envanter modelleri | Stokastik kapasite modeli |
| 9–10 | Üretim Planlama ve Çizelgeleme | Talep tahmini, MRP, çizelgeleme algoritmaları ve ERP | Haftalık üretim çizelgesi |
| 11–12 | Tedarik Zinciri ve Simülasyon | Ağ tasarımı, kamçı etkisi, SimPy kesikli olay simülasyonu | Tedarik ağı stres testi |
| 13–14 | Kalite (Six Sigma) ve Karar Destek | SPC, Cp/Cpk, çok kriterli karar verme (AHP/TOPSIS) | DMAIC iyileştirme dosyası |

<!-- uaos:gorsel -->
![Nautical chart](../../../assets/lessons/nautical_chart.webp)

> **🔎 Kavram Odağı · Nautical chart** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Nautical_chart)
>
> *Görsel: National Oceanic and Atmospheric Administration · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NOAA_chart_25664_1976.png)*
<!-- /uaos:gorsel -->

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Veri Toplama & Süreç Haritası"] --> B["İstatistiksel Teşhis & Tahmin"]
    B --> C["Optimizasyon (MILP) & Simülasyon"]
    C --> D["Pilot İyileştirme (DMAIC)"]
    D --> E["KPI / OEE / SPC İzleme"]
    E -->|"Sürekli İyileştirme"| A
```

---

## 3. Çalıştırılabilir Python Laboratuvarı: EOQ ve Kingman Kuyruk Analizi

```python
import math

def eoq(demand_annual: float, order_cost: float, hold_cost: float) -> float:
    return math.sqrt(2.0 * demand_annual * order_cost / hold_cost)

def kingman_wq(utilization: float, cv_a: float, cv_s: float, service_time: float) -> float:
    return (utilization / (1.0 - utilization)) * ((cv_a**2 + cv_s**2) / 2.0) * service_time

if __name__ == "__main__":
    print(f"Optimal EOQ sipariş miktarı: {eoq(12000, 150, 4.5):.0f} birim")
    for rho in [0.6, 0.8, 0.9, 0.95]:
        print(f"Kullanım ρ={rho:.2f} -> Ortalama bekleme: {kingman_wq(rho, 1.0, 1.0, 10.0):.1f} dk")
```

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Yöneylem ve Optimizasyon (%30)** | — | LP/MILP modelleme, duyarlılık ve yorumlama. |
| **İstatistik ve Kalite (%25)** | — | Hipotez testi, SPC, Cp/Cpk ve DMAIC. |
| **Üretim ve Tedarik Zinciri (%25)** | — | Tahmin, envanter, MRP ve çizelgeleme. |
| **Simülasyon ve Ergonomi (%20)** | — | Kuyruk analizi, DES ve iş tasarımı. |

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Liman Rıhtımında Kingman Yaklaşımı ile Gemi Bekleme Süresi Sıçraması

Tek rıhtımlı bir liman terminalinde ortalama elleçleme süresi $\tau = 24\text{ saat}$ ($\mu = 1{,}0\text{ gemi/gün}$), varış değişim katsayısı $c_a = 0{,}9$ ve hizmet süresi değişim katsayısı $c_s = 0{,}7$ olarak ölçülmüştür. Gemi varış hızı $\lambda = 0{,}8\text{ gemi/gün}$ ($\rho = 0{,}80$) olduğunda Kingman G/G/1 ortalama kuyruk bekleme süresi:

$$W_q \approx \left(\frac{\rho}{1 - \rho}\right)\left(\frac{c_a^2 + c_s^2}{2}\right)\tau = \left(\frac{0{,}80}{0{,}20}\right)\left(\frac{0{,}81 + 0{,}49}{2}\right)(24) = 4{,}0 \times 0{,}65 \times 24 = 62{,}4\text{ saat}$$

Trafik yalnızca $\%12{,}5$ artarak $\lambda = 0{,}9\text{ gemi/gün}$ ($\rho = 0{,}90$) seviyesine çıktığında ise:

$$W_q \approx \left(\frac{0{,}90}{0{,}10}\right)(0{,}65)(24) = 9{,}0 \times 0{,}65 \times 24 = 140{,}4\text{ saat}$$

Rıhtım kullanımındaki $10$ puanlık artış bekleme süresini $2{,}25$ katına fırlatmaktadır. Bu sonuç, yüksek dolulukta çalışmanın neden devasa demuraj cezalarına yol açtığını ve varış koordinasyonunun ($c_a$ düşürme) değerini gösterir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Rıhtım kullanım oranını $\%100$'e yaklaştırmayı en verimli liman işletmesi sanmak:** Değişkenlik bulunan herhangi bir kuyruk sisteminde $\rho \to 1$ iken bekleme süresi ve demuraj maliyeti sonsuza doğru patlar.
2. **Ortalama geliş ve ortalama hizmet hızları sabitken kuyruk oluşmayacağını düşünmek:** $\lambda < \mu$ olsa bile geliş aralarındaki kümelenme ($c_a$) ve hava/vinç kaynaklı hizmet sapmaları ($c_s$) ciddi kuyruklar doğurur.
3. **Yedek parça EOQ hesabında gemi bekleme/sefer iptali maliyetini sıradan depo eksiği gibi görmek:** Açık denizde veya limanda kritik yedek parça yokluğu günlük on binlerce dolarlık kira ve sözleşme cezası doğurabilir.

---

## 7. Öz Değerlendirme Soruları

1. $\rho = 0{,}80$ düzeyinde tam zamanında varış uygulamasıyla $c_a = 0{,}9$'dan $0{,}4$'e düşürülürse bekleme süresi ne kadar azalır?
   *İpucu: Yeni değişkenlik çarpanı $(0{,}16 + 0{,}49)/2 = 0{,}325$ olup tam yarıya iner; $W_q = 31{,}2\text{ saat}$ seviyesine düşer.*
2. Aynı terminale ikinci bir özdeş rıhtım eklenmesi neden yalnızca kapasiteyi ikiye katlamakla kalmaz, kuyruk süresini çok daha fazla düşürür?
   *İpucu: Tek bir ortak kuyruktan beslenen paralel rıhtımlar boşta kalma ve kuyruk birikme olasılığını üstel biçimde azaltır (pooling effect).*
3. EOQ formülünde limandaki elde tutma maliyeti artarken sipariş maliyeti sabit kalırsa optimal sipariş büyüklüğü nasıl değişir?
   *İpucu: $Q^* = \sqrt{2DS/H}$ uyarınca payda büyüdüğünden sipariş miktarı azalır ve daha sık ikmal tercih edilir.*

---

## 8. Kanonik Ders Kitapları

- **W. L. Winston** — *Operations Research: Applications and Algorithms*: Yöneylem araştırması kanonu.
- **Wallace J. Hopp & Mark L. Spearman** — *Factory Physics*: Üretim ve akış fiziğinin temel yasaları.
- **Douglas C. Montgomery** — *Introduction to Statistical Quality Control*: SPC ve deney tasarımı.
- **Sunil Chopra** — *Supply Chain Management*: Strateji, planlama ve tedarik ağı tasarımı.
