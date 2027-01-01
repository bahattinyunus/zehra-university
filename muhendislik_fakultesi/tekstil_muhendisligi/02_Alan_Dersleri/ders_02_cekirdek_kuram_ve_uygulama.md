[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Tekstil Mühendisliği: Çekirdek Kuram ve Uygulama
### *Tekstil Mühendisliği · Kademe 02 Ders ve Uygulama Modülü*

> *“Doğada hiçbir şey yoktan var olmaz, var olan da yok olmaz; yalnızca biçim değiştirir.” — **Antoine Lavoisier***

Kütle-enerji denklikleri, taşınım olayları, malzeme karakterizasyonu ve güvenli proses tasarımını laboratuvar uygulamalarıyla birleştirir. Bu modül, **Tekstil Mühendisliği** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Tekstil mühendisliğinde çekirdek kuram, lif polimer kimyasından iplik eğirme ve dokuma/örme mekaniğine, oradan da boya-terbiye kimya mühendisliği süreçlerine uzanan kesintisiz bir zincirden oluşur. Özellikle sürekli boyama ve terbiye hatlarında kimyasal reaksiyon hızı, kütle aktarımı ve enerji tüketimi doğrudan ürün kalitesi (renk haslığı, düzgünlük) ve çevre ayak iziyle ilişkilidir. Bu nedenle tekstil mühendisi yalnızca mekanik çekim ve büküm parametrelerini değil, banyo sıcaklığına bağlı reaksiyon kinetiğini ve reaktör boyutlandırmasını da nicel olarak yönetmek zorundadır.

Arrhenius yasası, sıcaklık artışının boyar madde bağlanma veya ağartma reaksiyon hızını üstel olarak büyüttüğünü gösterir. Bu kuram, sürekli karıştırmalı tank reaktör (CSTR) modeliyle birleştirildiğinde; belirli bir dönüşüm oranına ulaşmak için gereken alıkonma süresi ve tank hacmi doğrudan hesaplanabilir. Böylece enerji maliyeti (yüksek sıcaklık) ile sermaye/su maliyeti (büyük banyo hacmi) arasındaki temel mühendislik ödünleşimi şeffaf hâle gelir.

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
![Eğirme](../../../assets/lessons/spinning_textiles.webp)

> **🔎 Kavram Odağı · Eğirme** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Spinning_%28textiles%29)
>
> *Görsel: George Walker · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Spinning_and_carding_wool_-_The_costume_of_Yorkshire_(1814),_plate_XXIX,_opposite_69_-_BL.jpg)*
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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sürekli Boyama Hattında Arrhenius Kinetiği ve CSTR Banyo Hacmi Hesabı

Bir tekstil terbiye tesisinde birinci mertebeden boya fiksasyon reaksiyonu için aktivasyon enerjisi $E_a = 60\,000\text{ J/mol}$, gaz sabiti $R = 8.314\text{ J/(mol}\cdot\text{K)}$ ve $T_1 = 60^\circ\text{C}$ ($333.15\text{ K}$) sıcaklıktaki hız sabiti $k_1 = 0.08\text{ dk}^{-1}$ olarak belirlenmiştir. Sürekli karıştırmalı tank reaktörden (CSTR) geçen hacimsel debi $F = 120\text{ L/dk}$ ve hedeflenen dönüşüm oranı $X = 0.80$'dir.

1. **$T_2 = 80^\circ\text{C}$ ($353.15\text{ K}$) için yeni hız sabiti (Arrhenius denklemi):**
$$\ln\!\left(\frac{k_2}{k_1}\right) = -\frac{E_a}{R}\left(\frac{1}{T_2} - \frac{1}{T_1}\right) = -\frac{60\,000}{8.314}\left(\frac{1}{353.15} - \frac{1}{333.15}\right) \approx 1.2268$$
$$k_2 = 0.08 \times e^{1.2268} \approx 0.2728\text{ dk}^{-1}$$

2. **Birinci mertebe CSTR tasarım denklemi ($\tau = \frac{X}{k(1-X)}$ ve $V = F\tau$):**
- $60^\circ\text{C}$'de: $\tau_1 = \frac{0.80}{0.08 \times 0.20} = 50.00\text{ dk} \implies V_1 = 120 \times 50.00 = 6000.0\text{ L}$
- $80^\circ\text{C}$'de: $\tau_2 = \frac{0.80}{0.2728 \times 0.20} \approx 14.66\text{ dk} \implies V_2 = 120 \times 14.66 \approx 1759.4\text{ L}$

**Eleştirel Yorum:** Sıcaklığı yalnızca $20^\circ\text{C}$ artırmak hız sabitini 3.41 katına çıkararak gereken banyo hacmini $\%70.7$ küçültmüştür. Ancak aşırı sıcaklık artışında boyar madde hidrolizi ve lif mukavemet kaybı hızlanacağından proses penceresi ısı eşanjörü geri kazanımıyla birlikte optimize edilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Arrhenius Denkleminde Sıcaklığı Celsius (°C) Cinsinden Yerine Yazmak:** Gaz sabiti $R$ mutlak sıcaklık ölçeğinde tanımlandığından $T_1$ ve $T_2$ mutlaka Kelvin ($^\circ\text{C} + 273.15$) birimine çevrilmelidir; aksi hâlde sonuç tamamen anlamsızlaşır.
2. **Yüksek Sıcaklığın Her Zaman Daha Yüksek Verim ve Daha İyi Renk Haslığı Sağladığını Sanmak:** İstenmeyen yan reaksiyonlar (ör. reaktif boyanın suyla hidrolizi) da Arrhenius yasasına uyar; sıcaklık arttıkça boya kaybı ve lif hasarı büyüyebilir.
3. **CSTR Alıkonma Süresi İle PFR (Tapa Akışlı) Süresini Eşit Kabul Etmek:** Birinci mertebeden pozitif reaksiyonda CSTR içinde derişim sürekli düşük olduğundan aynı dönüşüm için PFR'ye göre çok daha büyük hacim gerekir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı 80 °C banyoda dönüşüm hedefi %80 yerine %90 çıkarılırsa CSTR hacmi kaç litreye yükselir?
   *İpucu: $\tau = X / [k_2(1-X)]$ ifadesinde payı 0.90, paydayı $0.2728 \times 0.10$ alarak yeni hacmi hesaplayın.*
2. Hacimsel debi %25 artırılarak 150 L/dk yapılırsa mevcut 1759.4 L tankta dönüşüm oranı düşer mi, yükselir mi?
   *İpucu: Alıkonma süresi $\tau = V/F$ küçüldüğünde $X = k\tau / (1 + k\tau)$ ifadesinin davranışını inceleyin.*
3. Tekstil terbiye tesisinde 80 °C atık banyo suyunun ısısını geri kazanmak enerji ve maliyet dengesini nasıl etkiler?
   *İpucu: Isı değiştiricinin (heat exchanger) taze proses suyunu ön ısıtarak buhar tüketimini azaltma mekanizmasını açıklayın.*

---

## 8. Kanonik Ders Kitapları

- **W. D. Callister & D. G. Rethwisch** — *Materials Science and Engineering*: Malzeme biliminin temel ansiklopedisi.
- **R. B. Bird, W. E. Stewart, E. N. Lightfoot** — *Transport Phenomena*: Taşınım olayları klasiği.
- **H. Scott Fogler** — *Elements of Chemical Reaction Engineering*: Kinetik ve reaktör tasarımı.
- **R. Sinnott & G. Towler** — *Chemical Engineering Design*: Proses ve tesis tasarımı.
