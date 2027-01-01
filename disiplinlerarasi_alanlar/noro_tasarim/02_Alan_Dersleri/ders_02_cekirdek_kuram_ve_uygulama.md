[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Nöro-Tasarım: Çekirdek Kuram ve Uygulama
### *Nöro-Tasarım · Kademe 02 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

İlk ilkeler modellemesi, tekrarlanabilir prototipleme, otomatik değerlendirme (eval) ve güvenlik/yönetişim boyutlarını bütünleştirir. Bu modül, **Nöro-Tasarım** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Nöro-tasarım, bilişsel nörobilim ve bilgi kuramının bulgularını insan-ürün etkileşiminin somut tasarım kararlarına dönüştüren disiplinlerarası bir alandır. Bir arayüzün veya fiziksel mekânın estetik etkisi kadar dikkat dağılımı, karar verme hızı ve çalışma belleği yükü de ölçülebilir bilişsel kaynaklar tüketir. Bu bağlamda Shannon entropisi, görsel ve işitsel uyaranların taşıdığı belirsizliği nicelleştiren temel araçtır.

Çekirdek kuram düzeyinde öğrenci, bilgi yoğunluğu ile tepki süresi arasındaki Hick–Hyman ilişkisini ve çok amaçlı tasarımda Pareto sınırını uygulamalı olarak çözer. Böylece öznel "daha sade görünüyor" yorumları yerini deneysel olarak doğrulanabilen, dikkat ekonomisini ve nöro-ergonomiyi koruyan sayısal tasarım argümanlarına bırakır.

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
![Functional magnetic resonance imaging](../../../assets/lessons/functional_magnetic_resonance_imaging.webp)

> **🔎 Kavram Odağı · Functional magnetic resonance imaging** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Functional_magnetic_resonance_imaging)
>
> *Görsel: OpenStax · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:1206_FMRI.jpg)*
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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Shannon Entropisi ve Hick–Hyman Yasasıyla Menü Tepki Süresi

Bir tıbbi cihaz ekranındaki 4 eylem butonunun kullanım olasılıkları tasarımcı tarafından iki farklı senaryoda test ediliyor. Model parametreleri $a = 200\ \mathrm{ms}$ (taban motor tepki) ve $b = 150\ \mathrm{ms/bit}$ olarak kalibre edilmiştir ($RT = a + bH$).

1. Eşit olasılıklı düzensiz düzen ($p = [0{,}25, 0{,}25, 0{,}25, 0{,}25]$):

$$H_1 = -\sum_{i=1}^{4} p_i \log_2 p_i = -4(0{,}25)(-2) = 2{,}00\ \mathrm{bit}$$

$$RT_1 = 200 + 150 \times 2{,}00 = 500\ \mathrm{ms}$$

2. Kullanıcı iş akışına uyumlu olasılık dağılımı ($p = [0{,}50, 0{,}25, 0{,}125, 0{,}125]$):

$$H_2 = -(0{,}50(-1) + 0{,}25(-2) + 2 \times 0{,}125(-3)) = 0{,}50 + 0{,}50 + 0{,}75 = 1{,}75\ \mathrm{bit}$$

$$RT_2 = 200 + 150 \times 1{,}75 = 462{,}5\ \mathrm{ms}$$

Seçenek sayısı değişmeden bilgi entropisinin $0{,}25\ \mathrm{bit}$ düşmesi karar süresini $37{,}5\ \mathrm{ms}$ kısaltmıştır. Yoğun klinik görevlerde tekrarlı tıklamalarla birleşen bu fark hem bilişsel yorgunluğu hem de kritik hata olasılığını anlamlı biçimde aşağı çeker.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Seçenek Sayısı Tek Belirleyicidir:** Hick yasasının yalnızca $\log_2(n)$ olarak uygulanması, kullanıcı beklentilerini ve sık kullanılan eylemlerin olasılık ağırlığını yok sayar.
2. **Düşük Entropi Her Zaman İyi:** Aşırı sadeleştirme önemli bağlamsal ipuçlarını gizleyerek sonraki adımlarda derinlik ve arama maliyetini artırabilir.
3. **Bilinçdışı Tepki Kesin Karar Demektir:** Kısa EEG/göz izleme tepkileri dikkat çekildiğini gösterir; fakat bu dikkatin olumlu mu yoksa kafa karışıklığı kaynaklı mı olduğunu tek başına kanıtlamaz.

---

## 7. Öz Değerlendirme Soruları

1. Tek bir ana eylem baskın hâle gelip $p = [0{,}85, 0{,}05, 0{,}05, 0{,}05]$ olsaydı entropi ne yönde değişirdi?
   *İpucu: Belirsizlik keskin biçimde düşer ($H < 0{,}9\ \mathrm{bit}$) ve ortalama karar süresi $340\ \mathrm{ms}$ civarına iner.*
2. Bilişsel yük ile görsel zenginlik arasındaki Pareto sınırında bulunmayan bir arayüz tasarımı ne anlama gelir?
   *İpucu: Aynı görsel zenginlikte daha düşük bilişsel yük veya aynı yükte daha yüksek işlevsellik sunan baskın bir alternatif vardır.*
3. Menüleri hiyerarşik iki kademeye bölmek hangi koşulda toplam etkileşim süresini uzatır?
   *İpucu: Kategori etiketleri belirsizse veya kullanıcı sıkça iki farklı dal arasında geçiş yapıyorsa ekstra karar maliyeti doğurur.*

---

## 8. Kanonik Ders Kitapları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **N. Bostrom / B. Christian** — *AI Alignment & Safety Readings*: Risk ve hizalama perspektifleri.
