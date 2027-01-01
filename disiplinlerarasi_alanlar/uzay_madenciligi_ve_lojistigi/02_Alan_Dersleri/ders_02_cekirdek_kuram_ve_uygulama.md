[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Uzay Madenciliği ve Lojistiği: Çekirdek Kuram ve Uygulama
### *Uzay Madenciliği ve Lojistiği · Kademe 02 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

İlk ilkeler modellemesi, tekrarlanabilir prototipleme, otomatik değerlendirme (eval) ve güvenlik/yönetişim boyutlarını bütünleştirir. Bu modül, **Uzay Madenciliği ve Lojistiği** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Uzay madenciliği ve lojistiği, astrodinamik, robotik kazı, kriyojenik kimya mühendisliği ve uzay hukukunu tek bir kütle-enerji bütçesinde birleştiren genç fakat hızla kurumsallaşan bir alandır. Bu disiplinin temel kısıtı "yerçekimi kuyusu maliyetidir": Dünya yüzeyinden alçak yörüngeye (LEO) taşınan her kilogram yüksek enerji ve maliyet gerektirdiğinden, derin uzay operasyonlarının ekonomik uygulanabilirliği Yerinde Kaynak Kullanımı (ISRU) teknolojilerine dayanır.

Tsiolkovsky roket denklemi gereği gerekli yakıt kütlesi hız değişimi ($\Delta v$) ile üstel olarak artar. Bu nedenle asteroitlerden veya Ay kutuplarındaki su buzundan yakıt (LOX/LH2 veya LOX/LCH4) üretmek, yalnızca kargo teslimatını değil, tüm uzay tedarik zincirinin yörünge mekaniğini ve görev mimarisini kökten yeniden tanımlar.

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
![Lunar resources](../../../assets/lessons/lunar_resources.webp)

> **🔎 Kavram Odağı · Lunar resources** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Lunar_resources)
>
> *Görsel: NASA/JPL · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Moon_Crescent_-_False_Color_Mosaic.jpg)*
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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: NEA Görevinde Tsiolkovsky Denklemi ve ISRU Yakıt Kazanımı Etkisi

LEO'dan Dünya'ya yakın bir asteroide (NEA) gidiş için $\Delta v_{\text{gidiş}} = 4{,}2\text{ km/s}$, dönüş için ise $\Delta v_{\text{dönüş}} = 1{,}6\text{ km/s}$ gerektiği varsayılsın. LOX/$\text{LCH}_4$ motorunun özgül itkisi $I_{sp} = 380\text{ s}$ olduğunda etkin egzoz hızı $v_e = I_{sp} g_0 = 380 \times 9{,}80665 \approx 3726{,}5\text{ m/s}$ olur.

Eğer dönüş yakıtı asteroitteki su buzundan (ISRU) üretilebilirse araç LEO'dan yalnızca $\Delta v = 4{,}2\text{ km/s}$ yakıtla ayrılır:

$$\frac{m_0}{m_f} = \exp\left(\frac{4200}{3726{,}5}\right) = e^{1{,}127} \approx 3{,}087 \implies f_{\text{yakıt}} = 1 - \frac{1}{3{,}087} = 67{,}6\%$$

Buna karşılık tüm yakıt Dünya'dan taşınırsa ($\Delta v_{\text{top}} = 5{,}8\text{ km/s}$):

$$\frac{m_0}{m_f} = \exp\left(\frac{5800}{3726{,}5}\right) = e^{1{,}556} \approx 4{,}742 \implies f_{\text{yakıt}} = 78{,}9\%$$

ISRU yoksa aynı kuru kütle için başlangıç kütlesi $4{,}742 / 3{,}087 = 1{,}536$ kat (%53,6) büyür; ancak ISRU elektroliz tesisi ve enerji kütlesinin de kuru kütle bütçesine eklenerek net fayda (break-even) hesabı yapılmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Uzayda en değerli madenin her görevde altın veya platin olduğunu varsaymak:** Kısa ve orta vadede en yüksek ekonomik getiri su buzundan elde edilen yakıt ve radyasyon kalkanıdır; çünkü Dünya'dan fırlatma maliyetini doğrudan ikame eder.
2. **Asteroide inişi Ay veya Mars inişiyle aynı mekanik süreç sanmak:** Küçük asteroitlerde mikro yerçekimi hâkim olduğundan araç inmez, yüzeye kenetlenir (anchoring) ve kazı tepki kuvveti aracı yörüngeden savurabilir.
3. **İstasyon/depo yörünge konumunu yalnızca en kısa mesafeye göre seçmek:** Astrodinamikte mesafe değil $\Delta v$ belirleyicidir; Lagrange noktaları (ör. EML-1/2) veya yüksek eliptik yörüngeler enerji açısından çok daha verimli olabilir.

---

## 7. Öz Değerlendirme Soruları

1. Özgül itkisi $I_{sp} = 450\text{ s}$ olan LOX/$\text{LH}_2$ motoru kullanılırsa $\Delta v = 4{,}2\text{ km/s}$ için kütle oranı $m_0/m_f$ kaç olur?
   *İpucu: $v_e = 450 \times 9{,}80665 \approx 4413\text{ m/s}$ ile $\exp(4200/4413)$ hesabını yapıp kriyojenik kaynama (boil-off) dezavantajıyla karşılaştırın.*
2. ISRU tesisinin net fayda sağlaması için tesis kütlesi hangi denge şartını karşılamalıdır?
   *İpucu: Dünya'ya göre tasarruf edilen toplam yakıt ve fırlatma kütlesi, madencilik-elektroliz ekipmanının kuru kütlesi ve bakım yükünden büyük olmalıdır.*
3. Uzay kaynakları üzerinde mülkiyet hakkı konusunda 1967 Dış Uzay Anlaşması hangi temel tartışmayı doğurur?
   *İpucu: Anlaşma gök cisimlerinin ulusal sahiplenilmesini yasaklar; ancak çıkarılan kaynakların ticari kullanımını yorumlayan ulusal yasalar ve Artemis Anlaşmaları arasında hukuki gerilim sürmektedir.*

---

## 8. Kanonik Ders Kitapları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **N. Bostrom / B. Christian** — *AI Alignment & Safety Readings*: Risk ve hizalama perspektifleri.
