[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Bağlam Mühendisliği (Context Engineering): Çekirdek Kuram ve Uygulama
### *Bağlam Mühendisliği (Context Engineering) · Kademe 02 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

İlk ilkeler modellemesi, tekrarlanabilir prototipleme, otomatik değerlendirme (eval) ve güvenlik/yönetişim boyutlarını bütünleştirir. Bu modül, **Bağlam Mühendisliği (Context Engineering)** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Bağlam mühendisliği (context engineering), büyük dil modellerinin (LLM) yalnızca tekil bir istem (prompt) cümlesiyle değil; sistem talimatları, araç şemaları, geri çağrılan belgeler (RAG), bellek özetleri ve çıktı doğrulama kısıtlarından oluşan dinamik bir bilgi penceresiyle yönetilmesi disiplinidir. İstem mühendisliği yerel ifade biçimine odaklanırken, bağlam mühendisliği modelin sınırlı dikkat bütçesini ve uzun bağlamdaki performans düşüşlerini sistem düzeyinde optimize eder.

Çekirdek kuramsal problem, "maksimum bağlam doluluğu" ile "maksimum sinyal-gürültü oranı" arasındaki gerilimdir. İlgisiz belgeler pencereye eklendikçe hem gecikme ve token maliyeti artar hem de "ortada kaybolma" (lost-in-the-middle) olgusu nedeniyle modelin kritik kanıta odaklanma olasılığı düşer. Bu nedenle token bütçeleme, yeniden sıralama (reranking) ve önek önbellekleme (prefix caching) temel mimari yetkinliklerdir.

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
![Knowledge graph](../../../assets/lessons/knowledge_graph.webp)

> **🔎 Kavram Odağı · Knowledge graph** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Knowledge_graph)
>
> *Görsel: Jayarathina · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Conceptual_Diagram_-_Example.svg)*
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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 32K Bağlam Penceresinde Token Bütçeleme ve Önek Önbellekleme Maliyet Analizi

Toplam bağlam kapasitesi $W = 32\,768$ token olan bir kurumsal RAG sisteminde sabit sistem istemi ve araç şemaları $4200$ token, konuşma geçmişi $6800$ token ve yanıt için ayrılan rezervasyon $4096$ token olsun. Geri çağrılacak belgelere kalan net bütçe:

$$B_{\text{RAG}} = 32\,768 - (4200 + 6800 + 4096) = 17\,672\text{ token}$$

Her parça (chunk) ortalama $450$ içerik tokenı ve $50$ kaynak/meta-veri tokenı ($500$ token) taşıdığında sığabilecek üst sınır $k_{\max} = \lfloor 17\,672 / 500 \rfloor = 35$ parçadır. Girdi fiyatı $0{,}003\text{ USD/1000 token}$ iken günde $1000$ sorgu tam dolu ($28\,672$ girdi tokenı) gönderildiğinde günlük maliyet:

$$C_0 = 1000 \times 28{,}672 \times 0{,}003 = 86{,}02\text{ USD/gün}$$

Sabit $4200$ tokenın $\%80$'i ($3360$ token) önek önbellekleme ile $\%90$ indirimle sunulduğunda günlük tasarruf $1000 \times 3{,}36 \times 0{,}003 \times 0{,}90 = 9{,}07\text{ USD}$ olur; üstelik gereksiz parçaları reranker ile $35$'ten $8$'e indirmek hem maliyeti hem halüsinasyon riskini çarpıcı biçimde düşürür.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha büyük bağlam penceresi olduğunda tüm belgeleri doğrudan modele vermenin en iyisi olduğunu sanmak:** Gereksiz bağlam hem gecikmeyi/maliyeti artırır hem de dikkat dağılması yaratarak ilgili bilginin bulunma oranını (recall) düşürebilir.
2. **Vektör benzerliğini anlamsal doğruluk ve güncellik kanıtı olarak kabul etmek:** Yüksek kosinüs benzerliği eski, çelişkili veya yetkisiz bir belgeyi öne çıkarabilir; hibrit arama (BM25 + yoğun vektör) ve meta-veri filtresi şarttır.
3. **Sistem talimatını her kullanıcı turunun dinamik zaman damgasıyla değiştirmek:** Önekteki en ufak değişiklik önek önbelleğini (KV prefix cache) geçersiz kılar; dinamik alanlar her zaman istemin sonuna yerleştirilmelidir.

---

## 7. Öz Değerlendirme Soruları

1. Reranker sonrası belge sayısı $35$ yerine $8$ parça ($4000$ token) olarak sınırlandırılırsa günlük girdi maliyeti kaça iner?
   *İpucu: Yeni girdi toplamı $4200 + 6800 + 4000 = 15\,000$ token olur; $1000 \times 15 \times 0{,}003 = 45{,}00\text{ USD/gün}$ seviyesine (%47,7 azalım) düşer.*
2. Dolaylı istem enjeksiyonu (indirect prompt injection) saldırısı RAG sisteminde hangi riski doğurur?
   *İpucu: Geri çağrılan güvenilmeyen belge içine gizlenen komutlar modelin araç çağrılarını saptırabilir veya gizli bağlamı sızdırabilir; kaynak ayrıştırma ve yetki kontrolü gerekir.*
3. Uzun sohbet geçmişinde 'kayan pencere' (sliding window) yerine 'yapılandırılmış özet bellek' ne avantaj sağlar?
   *İpucu: Eski turlardaki kararları, kısıtları ve kullanıcı tercihlerini kaybetmeden token bütçesini sabit ve öngörülebilir tutar.*

---

## 8. Kanonik Ders Kitapları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **N. Bostrom / B. Christian** — *AI Alignment & Safety Readings*: Risk ve hizalama perspektifleri.
