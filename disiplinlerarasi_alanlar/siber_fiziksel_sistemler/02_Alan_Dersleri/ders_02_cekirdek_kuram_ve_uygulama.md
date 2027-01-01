[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Siber-Fiziksel Sistemler: Çekirdek Kuram ve Uygulama
### *Siber-Fiziksel Sistemler · Kademe 02 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

İlk ilkeler modellemesi, tekrarlanabilir prototipleme, otomatik değerlendirme (eval) ve güvenlik/yönetişim boyutlarını bütünleştirir. Bu modül, **Siber-Fiziksel Sistemler** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Siber-fiziksel sistemlerin çekirdek kuramı, sürekli zamanlı fiziksel dünya (diferansiyel denklemler, termodinamik, hareket yasaları) ile ayrık zamanlı hesaplama dünyasını (örnekleme, gerçek zamanlı işletim sistemleri, ağ protokolleri) ortak matematiksel dilde birleştirir. Güvenilir tasarım, kontrol kuramı ile bilgisayar mühendisliğinin eş zamanlı modellenmesini zorunlu kılar.

Bu kademede sensör füzyonu, durum geri besleme denetimi, olay-tetikli çizelgeleme ve donanım sınırları altında doğrulanabilir gerçek zamanlı çalışma becerisi kazandırılır.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Alan Ontolojisi ve İlk İlkeler | Temel fizik/matematik sınırları ve literatür haritası | Kavram ve sınır analizi |
| 3–4 | Çekirdek Kuram ve Modelleme | Temsil uzayları, olasılıksal çıkarım veya mimari | Matematiksel model özeti |
| 5–6 | Veri, Simülasyon ve Araç Zinciri | Deney ortamı kurulumu, kıyaslama (benchmark) seçimi | Tekrarlanabilir başlangıç (baseline) |
| 7–8 | İleri Uygulama ve Prototip | Sistem inşası, entegrasyon ve darboğaz profilleme | Çalışan çekirdek prototip |
| 9–10 | Değerlendirme, Ablasyon ve Sağlamlık | Hata analizi, kenar durumlar ve adversarial test | Eval ve ablasyon raporu |
| 11–12 | Güvenlik, Etik ve Mevzuat | Risk modellemesi, yönetişim ve kötüye kullanım önleme | Güvenlik/etik kartı |
| 13–14 | Sentez ve Açık Araştırma Önerisi | Gelecek yönelimler, teknik rapor ve açık kaynak yayın | Ön baskı (preprint) taslağı |

<!-- uaos:gorsel -->
![Fourth Industrial Revolution](../../../assets/lessons/industry_4_0.webp)

> **🔎 Kavram Odağı · Fourth Industrial Revolution** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Fourth_Industrial_Revolution)
>
> *Görsel: ChristophRoser. Please credit "Christoph Roser at AllAboutLean.com". · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Industry_4.0.png)*
<!-- /uaos:gorsel -->

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["İlk İlkeler & Hipotez"] --> B["Baseline & Eval Harness"]
    B --> C["Prototip / Mimari Deney"]
    C --> D["Ablasyon & Stres Testi"]
    D --> E["Güvenlik, Etik & Yayın"]
    E -->|"Açık Kaynak Geri Bildirim"| A
```

---

## 3. Çalıştırılabilir Python Laboratuvarı: Shannon Entropisi ve Pareto Sınırı

```python
import math

def shannon_entropy(probs: list[float]) -> float:
    return -sum(p * math.log2(p) for p in probs if p > 0)

def pareto_front(points: list[tuple[str, float, float]]) -> list[str]:
    # (name, cost_min, score_max)
    front = []
    for name, c, s in points:
        dominated = any((c2 <= c and s2 >= s) and (c2 < c or s2 > s) for _, c2, s2 in points)
        if not dominated:
            front.append(name)
    return front

if __name__ == "__main__":
    print(f"Dengeli dağılım entropisi: {shannon_entropy([0.25, 0.25, 0.25, 0.25]):.2f} bit")
    candidates = [("A", 1.0, 0.72), ("B", 2.0, 0.85), ("C", 2.5, 0.80), ("D", 4.0, 0.91)]
    print("Pareto optimal adaylar:", pareto_front(candidates))
```

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Kuramsal Temeller (%30)** | — | Matematiksel/fiziksel sınırlar ve bilgi kuramı. |
| **Prototip ve Deney Tasarımı (%25)** | — | Baseline, veri kalitesi ve ablasyon. |
| **Değerlendirme ve Sağlamlık (%25)** | — | Metrikler, kenar durumlar ve hata analizi. |
| **Güvenlik, Etik ve Yönetişim (%20)** | — | Risk, lisans, şeffaflık ve politika. |

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Ayrık Zamanlı PID Kontrol Döngüsünde Örnekleme Periyodu ve Nyquist Kontrolü

**Problem:** Bir elektrikli araç batarya soğutma vanasını süren sistemin kapalı çevrim bant genişliği $f_b = 2\ \text{Hz}$'dir. Mikrodenetleyici ADC okuması ve kontrol hesabını $f_s = 20\ \text{Hz}$ ($T_s = 50\ \text{ms}$) ile yürütmektedir. Örneklemenin pratik kontrol kuralına ($f_s \ge 10\,f_b$) uyup uymadığını ve $T_s$'nin yarım periyotluk gecikme olarak yarattığı faz kaybını hesaplayınız.

**Adım 1 — Örnekleme Oranı:** $f_s / f_b = 20 / 2 = 10$ olduğundan asgari kural sağlanır.

**Adım 2 — Sıfır Dereceli Tutucu (ZOH) Faz Kaybı:**
$$\tau_{\text{ZOH}} \approx \frac{T_s}{2} = 0.025\ \text{s}$$
Crossover frekansında ($\omega_c = 2\pi \times 2 \approx 12.57\ \text{rad/s}$):
$$\Delta \phi = \omega_c \tau_{\text{ZOH}} \times \frac{180^\circ}{\pi} \approx 12.57 \times 0.025 \times 57.3 \approx 18.0^\circ$$

**Yorum:** $18^\circ$ faz kaybı marjı daraltır; hız/kararlılık payı artırmak için örnekleme frekansı $40\text{–}50\ \text{Hz}$ bandına yükseltilebilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Nyquist $2f_b$'nin Kontrol İçin Yeterli Olduğu Sanısı:** Sinyal yeniden oluşturmada $2f_b$ teorik sınırdır; kapalı çevrim kontrolde faz marjı için en az $10\text{–}20 f_b$ gerekir.
2. **Sürekli PID Katsayılarını Doğrudan Kopyalama:** İntegral ve türev terimleri örnekleme adımı $T_s$ ile ölçeklenmezse sistem hızla kararsızlaşır.
3. **Anti-Aliasing Filtresini Atlamak:** Yüksek frekanslı motor gürültüsü düşük frekansa katlanarak kontrolcüyü yanıltır.

---

## 7. Öz Değerlendirme Soruları

1. Örnekleme frekansı $20\ \text{Hz}$'den $40\ \text{Hz}$'e çıkarılırsa ZOH kaynaklı faz kaybı kaç dereceye iner?
   *İpucu: Periyodun yarıya inmesiyle doğrusal değişimi hesaplayınız.*
2. Gerçek zamanlı görev çizelgelemesinde Rate-Monotonic (RM) algoritması göreve önceliği neye göre atar?
   *İpucu: Periyodu kısa olan göreve yüksek öncelik kuralını açıklayınız.*
3. PID türev teriminin doğrudan ham sensör sinyaline uygulanması hangi gürültü sorununu büyütür?
   *İpucu: Yüksek frekanslı ölçüm gürültüsünün eğim olarak yükseltilmesini düşününüz.*

---

## 8. Kanonik Ders Kitapları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **N. Bostrom / B. Christian** — *AI Alignment & Safety Readings*: Risk ve hizalama perspektifleri.
