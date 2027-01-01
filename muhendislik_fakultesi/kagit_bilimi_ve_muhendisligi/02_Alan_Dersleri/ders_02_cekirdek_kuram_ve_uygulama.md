[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Kağıt Bilimi ve Mühendisliği: Çekirdek Kuram ve Uygulama
### *Kağıt Bilimi ve Mühendisliği · Kademe 02 Ders ve Uygulama Modülü*

> *“Doğada hiçbir şey yoktan var olmaz, var olan da yok olmaz; yalnızca biçim değiştirir.” — **Antoine Lavoisier***

Kütle-enerji denklikleri, taşınım olayları, malzeme karakterizasyonu ve güvenli proses tasarımını laboratuvar uygulamalarıyla birleştirir. Bu modül, **Kağıt Bilimi ve Mühendisliği** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Kağıt bilimi ve mühendisliği, lif morfolojisi, kimyasal delignifikasyon kinetiği ve sürekli süreç mühendisliğini tek bir üretim zincirinde birleştirir. Odun yongalarından selüloz liflerinin ayrılması (Kraft pişirme), süspansiyonun kafa kutusunda uniform dağıtılması ve kurutma silindirlerinde su uzaklaştırılması; ısı, kütle transferi ve kimyasal reaksiyon hızı denklemleriyle yönetilen karmaşık birim işlemlerdir.

Çekirdek kuram düzeyinde öğrenci, Arrhenius kinetiğini ve sürekli karıştırmalı reaktör (CSTR) kütle dengelerini kağıt hamuru üretiminin sıcaklık–süre–dönüşüm kararlarına uygular. Bu analitik yaklaşım, pişirme sıcaklığındaki küçük bir artışın enerji tüketimini ve selüloz bozunmasını (verim kaybını) nasıl eşzamanlı etkilediğini nicel olarak ortaya koyar.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Genel ve Fiziksel Kimya Temelleri | Stokiyometri, termokimya, faz dengesi ve kimyasal bağ | Kütle-enerji denklik föyü |
| 3–4 | Taşınım Olayları | Momentum, ısı ve kütle transferinin birleşik analizi | Isı/kütle transfer deneyi |
| 5–6 | Termodinamik ve Faz Dengeleri | Buhar-sıvı dengesi, aktivite katsayıları, çözeltiler | Faz diyagramı yorumlama |
| 7–8 | Malzeme Bilimi ve Karakterizasyon | Kristal yapılar, XRD/SEM/FTIR, mekanik testler | Mikroyapı analiz raporu |
| 9–10 | Reaktör ve Proses Tasarımı | Kesikli, CSTR, PFR reaktörler; damıtma ve membran | Reaktör boyutlandırma hesabı |
| 11–12 | Otomasyon, Reoloji ve Ölçek Büyütme | PID proses kontrolü, akışkan davranışları, pilot tesis | Proses akış şeması (PFD) |
| 13–14 | Proses Güvenliği ve Sürdürülebilirlik | HAZOP, yeşil çözücüler, atık geri kazanımı ve maliyet | Ekonomik/güvenli tesis projesi |

<!-- uaos:gorsel -->
![Papermaking](../../../assets/lessons/papermaking.webp)

> **🔎 Kavram Odağı · Papermaking** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Papermaking)
>
> *Görsel: Matti&Keti · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Paper_museum_20250309_144543.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Hammadde & Karakterizasyon"] --> B["Tepkime / Mikroyapı Modeli"]
    B --> C["Ayırma & Proses Akış Şeması"]
    C --> D["Pilot Ölçek & Kalite Testi"]
    D --> E["HAZOP Güvenlik & Çevre"]
    E -->|"Süreç Optimizasyonu"| B
```

---

## 3. Çalıştırılabilir Python Laboratuvarı: Arrhenius Kinetiği ve CSTR Hacim Hesabı

```python
import math

def arrhenius_k(a_pre: float, ea_j_mol: float, temp_k: float, r: float = 8.31446) -> float:
    return a_pre * math.exp(-ea_j_mol / (r * temp_k))

def cstr_volume_first_order(flow_m3_s: float, k_1_s: float, conversion: float) -> float:
    return (flow_m3_s * conversion) / (k_1_s * (1.0 - conversion))

if __name__ == "__main__":
    k = arrhenius_k(1e7, 55000.0, 350.0)
    vol = cstr_volume_first_order(flow_m3_s=0.05, k_1_s=k, conversion=0.85)
    print(f"T=350 K hız sabiti k: {k:.4f} 1/s | %85 dönüşüm için CSTR hacmi: {vol:.2f} m³")
```

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Kütle-Enerji ve Termodinamik (%30)** | — | Denklikler, faz dengeleri ve tepkime verimi. |
| **Taşınım ve Reaktör Tasarımı (%25)** | — | Isı/kütle transferi, CSTR/PFR ve ayırma. |
| **Malzeme ve Karakterizasyon (%25)** | — | Mikroyapı, mekanik/kimyasal test yöntemleri. |
| **Güvenlik, Kalite ve Standartlar (%20)** | — | HAZOP, REACH/GHS ve ISO/ASTM protokolleri. |

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kraft Pişirmede Arrhenius Kinetiği ve Sıcaklık Duyarlılığı Hesabı

Bir Kraft selüloz tesisinde delignifikasyon tepkimesinin görünür aktivasyon enerjisi $E_a = 134\ \mathrm{kJ/mol}$ olarak belirlenmiştir ($R = 8{,}314\ \mathrm{J/(mol\cdot K)}$). Süreç mühendisi pişirme sıcaklığını $T_1 = 160^\circ\mathrm{C}$ ($433{,}15\ \mathrm{K}$) değerinden $T_2 = 170^\circ\mathrm{C}$ ($443{,}15\ \mathrm{K}$) değerine çıkardığında tepkime hız sabitindeki ($k_2/k_1$) artışı hesaplıyor.

1. Arrhenius oran bağıntısı:

$$\ln\left(\frac{k_2}{k_1}\right) = \frac{E_a}{R}\left(\frac{1}{T_1} - \frac{1}{T_2}\right) = \frac{134{,}000}{8{,}314}\left(\frac{1}{433{,}15} - \frac{1}{443{,}15}\right)$$

2. Sayısal adım: $1/433{,}15 - 1/443{,}15 = 10 / (433{,}15 \times 443{,}15) = 5{,}210 \times 10^{-5}\ \mathrm{K^{-1}}$.

$$\ln\left(\frac{k_2}{k_1}\right) = 16{,}117{,}4 \times 5{,}210 \times 10^{-5} = 0{,}8397 \implies \frac{k_2}{k_1} = e^{0{,}8397} \approx 2{,}32$$

Sıcaklıktaki yalnızca $10^\circ\mathrm{C}$'lik artış delignifikasyon hızını $2{,}32$ katına çıkarır (H-faktörü birikimini iki kattan fazla hızlandırır). Bununla birlikte aşırı sıcaklık selüloz zincirlerini kısaltıp kopma mukavemetini düşüreceğinden, hedef kappa sayısı sıcaklık–süre dengesiyle hassas biçimde kontrol edilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Celsius Derece Kullanmak:** Arrhenius denkleminde $T$ mutlaka Kelvin ($\mathrm{K}$) cinsinden yazılmalıdır; Celsius kullanımı tamamen hatalı hız oranları üretir.
2. **Daha Hızlı Pişirme = Daha Kaliteli Lif:** Yüksek sıcaklıkta delignifikasyon hızlanırken karbonhidrat parçalanması da artarak verim ve lif dayanımını düşürebilir.
3. **Hamur Kesafeti Sabittir:** Elek ve pres bölümlerinde su çekilirken lif konsantrasyonu (%0{,}5'ten %45'e) iki büyüklük mertebesi değişir; kütle dengesi kuru lif üzerinden kurulmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı dönüşüm düzeyini (hedef H-faktörünü) korumak için sıcaklık $160^\circ\mathrm{C}$'den $170^\circ\mathrm{C}$'ye çıkarsa pişirme süresi yaklaşık nasıl değişir?
   *İpucu: Hız $2{,}32$ katına çıktığından gereken etkin pişirme süresi yaklaşık $1/2{,}32 \approx \%43$'üne iner.*
2. $\%1{,}0$ kesafetli $100\ \mathrm{m^3/sa}$ hamur akışı saniyede veya saatte kaç ton kuru lif taşır (yoğunluk $\approx 1000\ \mathrm{kg/m^3}$)?
   *İpucu: Saatlik toplam kütle $100\ \mathrm{t}$, kuru lif akışı $100 \times 0{,}01 = 1{,}0\ \mathrm{t/sa}$'dir.*
3. CSTR modelinde ortalama alıkonma süresi ($\tau = V/Q$) artırıldığında birinci mertebe dönüşüm nasıl davranır?
   *İpucu: $X = k\tau / (1 + k\tau)$ bağıntısına göre dönüşüm artar ancak bire asimptotik yaklaşarak büyük hacim maliyeti doğurur.*

---

## 8. Kanonik Ders Kitapları

- **W. D. Callister & D. G. Rethwisch** — *Materials Science and Engineering*: Malzeme biliminin temel ansiklopedisi.
- **R. B. Bird, W. E. Stewart, E. N. Lightfoot** — *Transport Phenomena*: Taşınım olayları klasiği.
- **H. Scott Fogler** — *Elements of Chemical Reaction Engineering*: Kinetik ve reaktör tasarımı.
- **R. Sinnott & G. Towler** — *Chemical Engineering Design*: Proses ve tesis tasarımı.
