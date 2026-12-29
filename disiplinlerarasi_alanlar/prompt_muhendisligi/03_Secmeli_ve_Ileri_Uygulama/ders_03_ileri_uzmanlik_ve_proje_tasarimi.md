[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Prompt Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Prompt Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Prompt Mühendisliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya üretim kısıtları (deterministik şema uyumu, gecikme, token maliyeti, düşmanca girdi güvenliği) altında uçtan uca proje tasarlamasını sağlar. İleri düzeyde prompt mühendisliği artık "sihirli kelimeler" arama sanatı değil; **sürüm kontrollü, otomatik değerlendirme (eval) destekli, sistematik optimizasyona ve kırmızı takım stres testlerine tabi tutulan** bir yazılım ve yapay zeka sistem mühendisliği pratiğidir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Büyük dil modeli (LLM) ekosisteminin tek atımlık sohbet pencerelerinden **programlanabilir akıl yürütme ve ajan iş akışlarına** evrilmesiyle birlikte Kademe 03 öğrencisi aşağıdaki dört uzmanlaşma hattından birini seçerek başyapıt projesini tasarlar:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı | Temel Doğrulama Standardı |
| :--- | :--- | :--- | :--- |
| **Akıl Yürütme & Algoritmik Prompting** | Zincirleme düşünme (CoT), ağaç araması (ToT), kendi kendini doğrulama ve ayrıştırma | Kuramsal/deneysel karşılaştırma raporu | `pass@k`, token-doğruluk Pareto eğrisi |
| **Yapısal Sistem & Araç Orkestrasyonu** | JSON/şema garantili çıkarma, fonksiyon çağırma (`ReAct`), çok adımlı ajan boru hattı | Açık kaynak çalışan üretim prototipi | Şema geçerlilik oranı ($\ge \%99.5$), p95 gecikme |
| **Otomatik Eval & Regresyon Altyapısı** | Prompt duyarlılık testi, otomatik optimizasyon (`DSPy`), CI/CD eval kapıları | Tekrarlanabilir benchmark ve eval paketi | Varyans ($\sigma$), insan-hakem uyumu (Cohen's $\kappa$) |
| **Güvenlik, Red-Teaming & Yönetişim** | Prompt injection, jailbreak, veri sızıntısı ve halüsinasyon bastırma politikaları | Güvenlik kılavuzu ve saldırı test kümesi | Saldırı başarı oranı (ASR), yanlış ret oranı (FPR) |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Prompt Mühendisliği** projelerinde yalnızca bir örnek kümesindeki tepe doğruluğu (accuracy) kovalamak üretimde kırılganlığa yol açar. Bunun yerine dört mühendislik kısıtı eş zamanlı dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi | Tipik Kırılma Modu |
| :--- | :--- | :--- | :--- |
| **Performans / Etki** | Görev başarımı sabit kıyaslama setinde ölçülebilir düzeyde artıyor mu? | Ayrılmış test kümesi (hold-out), eşleştirilmiş fark testi | Örnekleri test verisine aşırı uydurmak (overfitting) |
| **Güvenilirlik / Risk** | Biçimsel şema bozulmaları, kenar girdiler ve prompt injection saldırıları yönetiliyor mu? | Fuzzing, stres testi, FMEA ve duyarlılık analizi | Tek bir kelime değişikliğinde başarının çökmesi |
| **Maliyet / Kaynak** | Girdi/çıktı token bütçesi, çoklu çağrı gecikmesi ve API faturası sürdürülebilir mi? | İstek başına maliyet (`$/1k req`), $p_{50}/p_{95}$ gecikme profili | Az kazanç için 5x uzun CoT ve yüksek fatura |
| **Etik / Sürdürülebilirlik** | Yanlılık, kaynak uydurma (halüsinasyon), kişisel veri sızıntısı engelleniyor mu? | Atıf denetimi, PII maskeleme, mevzuat uyumu | Güvenilmeyen yanıta körü körüne otomasyon |

### Biçimsel Ölçütler: `pass@k`, Duyarlılık Varyansı ve Birim Maliyet

Rastgelelik (temperature $> 0$) içeren bir prompt sisteminde tek bir çalıştırma güvenilir değildir. Bir sorunun $n$ bağımsız denemeden en az birinde çözülme olasılığı tarafsız **`pass@k`** kestiricisiyle ölçülür (burada $c$, $n$ örnek içindeki doğru yanıt sayısıdır):

$$\mathrm{pass@}k = \mathbb{E}\!\left[1 - \frac{\binom{n - c}{k}}{\binom{n}{k}}\right]$$

Üretim güvenilirliği açısından ise ayrıca $m$ farklı eş anlamlı istem yeniden yazımı (paraphrase) altındaki doğruluk standart sapması (**duyarlılık varyansı**, $\sigma_{\mathrm{prompt}}$) ve **başarılı görev başına beklenen maliyet** ($\mathrm{Cost}_{\mathrm{eff}} = \mathrm{Cost}_{\mathrm{call}} / P_{\mathrm{success}}$) raporlanmalıdır. Eğer bir prompt %92 doğrulukla $\$0.01$ harcıyor, daha süslü bir prompt %93 doğrulukla $\$0.05$ harcıyorsa, üretim açısından marjinal kazanç çoğu zaman maliyeti haklı çıkarmaz.

---

## 3. Sürüm Kontrollü Prompt Geliştirme ve CI/CD Akışı

```mermaid
flowchart LR
    A["Problem Tanımı & Altın Eval Seti"] --> B["Baz Prompt (Zero-Shot Baseline)"]
    B --> C["İterasyon (Few-Shot / CoT / Şema)"]
    C --> D["Otomatik Regresyon & Paraphrase Testi"]
    D --> E["Red-Team (Injection & Kenar Girdi)"]
    E --> F["Sürümlü Üretim & Telemetri"]
    F -->|"Hata Kümelerini Ekle"| A
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Altın Eval Belgesi (Hafta 1–2):** Problem tanımı, yapılandırılmış çıktı şeması (`JSON Schema`/`Pydantic`), en az $150$–$300$ örneklik etiketli doğrulama kümesi (kolay/orta/zor/düşmanca kırılımlı) ve ölçülebilir kabul eşikleri belirlenir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az üç mimari aday (örneğin *Zero-Shot + Şema*, *Dinamik Few-Shot*, *Self-Verify / İki Aşamalı Üretim*) aynı model ve bütçe çerçevesinde avantaj/dezavantaj matrisiyle karşılaştırılır.
3. **Prototip, Optimizasyon ve Doğrulama (Hafta 6–11):** İstem şablonları kod gibi `Git` altında sürümlenir; isteğe bağlı olarak `DSPy` benzeri programatik optimizasyon çalıştırılır. Model sürümü güncellendiğinde kırılmayı yakalamak için otomatik `pytest` regresyon kapıları kurulur.
4. **Final Teslim ve Savunma (Hafta 12–14):** Deney sonuç tablosu, maliyet-doğruluk Pareto grafiği, hata taksonomisi, kırmızı takım raporu ve yeniden üretilebilir eval deposu jüriye sunulur.

---

## 5. Vaka Analizi: Klinik/Hukuki Belgeden Yapılandırılmış Veri Çıkarma Hattı

**Senaryo:** Bir sağlık teknolojileri ekibi, serbest metin epikriz özetlerinden yapılandırılmış `JSON` alanları (tanı kodu, ilaç dozu, alerji, takip tarihi) çıkaran bir sistemi üretime alacaktır. $400$ sentetik/anonimleştirilmiş belge ($200$ geliştirme, $200$ kör test) üzerinde üç prompt stratejisi karşılaştırılmaktadır (girdi fiyatı $\$2/\mathrm{M}$ token, çıktı fiyatı $\$8/\mathrm{M}$ token):

| Strateji | Ort. Girdi / Çıktı (Token) | Şema Geçerliliği | Tam Alan Doğruluğu | İstek Başına Maliyet | Başarılı Görev Maliyeti |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A: Zero-Shot** | $1\,000$ / $150$ | $\%91.0$ | $\%76.0$ | $\$0.0032$ | $\$0.0042$ |
| **B: Few-Shot (3 örnek) + Şema** | $1\,900$ / $180$ | $\%99.5$ | $\%88.0$ | $\$0.0052$ | $\$0.0059$ |
| **C: Few-Shot + 2. Adım Self-Verify** | $3\,100$ / $450$ | $\%99.5$ | $\%91.5$ | $\$0.0098$ | $\$0.0107$ |

**Adım 1 — Birim Maliyet Doğrulaması (Strateji B için):**
$$\text{Girdi} = \frac{1\,900}{10^6} \times 2 = \$0.0038, \qquad \text{Çıktı} = \frac{180}{10^6} \times 8 = \$0.00144$$
Toplam istek başına maliyet $\approx \$0.00524$. Başarılı belge başına etkin maliyet ise $\$0.00524 / 0.88 \approx \$0.00595$.

**Adım 2 — Mühendislik Kararı (Hibritleştirme):**
Strateji C tüm belgelere uygulandığında aylık $100\,000$ belgede maliyet $\$524$'ten $\$980$'e fırlamaktadır. Bunun yerine **kademeli yönlendirme (confidence routing)** uygulanır: tüm belgeler önce Strateji B ile işlenir; yalnızca eksik alan, belirsiz doz birimi veya çelişkili tarih tespit edilen tahmini $\%15$ zor belge Strateji C doğrulamasına gönderilir. Beklenen ortalama maliyet:
$$0.85(\$0.0052) + 0.15(\$0.0098 + \$0.0052) \approx \$0.00442 + \$0.00225 = \$0.00667$$
Bu hibrit tasarım, toplam maliyeti Strateji C'ye göre yaklaşık **$\%32$ düşürürken** doğruluk kazancının büyük bölümünü korur ve kritik alerji/doz hatalarını aşağı çeker.

**Adım 3 — Regresyon Testi:** Model sağlayıcı sessiz bir ağırlık güncellemesi yaptığında başarımın düşmesini yakalamak için aynı $200$ kör belge haftalık otomatik `CI` koşusuna bağlanır; herhangi bir kritik alanda doğruluk $\%2$'den fazla düşerse dağıtım durdurulur.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Aynı prompt tüm LLM modellerinde ve sürümlerinde aynı şekilde çalışır"
Prompt davranışı modele özgüdür. Çok uzun ve süslü bir Chain-of-Thought istemi küçük/orta modellerde faydalı olurken, dahili akıl yürütme (reasoning) eğitimi almış yeni nesil modellerde aşırı düşünmeye ve performans kaybına yol açabilir. Model geçişlerinde mutlaka prompt yeniden ayarlanmalı ve regresyon testinden geçirilmelidir.

### Yanılgı 2: "2–3 sohbet denemesinde iyi sonuç verdiyse prompt üretime hazırdır"
"Vibe check" (sezgisel gözle kontrol) yöntemi $\%5$–$10$'luk kritik kenar hatalarını, nadiren görülen biçim bozulmalarını ve güvenlik açıklarını yakalayamaz. Üretim mühendisliği, temsili bir altın eval kümesi olmadan hiçbir prompt değişikliğine izin vermez.

### Yanılgı 3: "Sürekli 'lütfen dikkatli ol, hata yapma' yazmak güvenilirliği çözer"
Belirsiz uyarı cümleleri yerine somut **negatif örnekler**, açık alan tanımları, belirsizlik durumunda `"bilinmiyor"` döndürme izni (abstention) ve deterministik son-işlem (kod tabanlı doğrulama) her zaman çok daha etkilidir.

---

## 7. Önerilen İleri Araç Yığını

- **Hesaplama & Programatik Prompting:** `Python`, `PyTorch`, `JAX`, `DSPy`, `Pydantic`, `Jupyter`, `Git`
- **Eval & İzlenebilirlik:** `Weights & Biases/MLflow`, `pytest`, `Docker`, `DVC`, `OpenTelemetry`
- **Literatür:** `arXiv`, `Semantic Scholar`, `Zotero`, `LaTeX`

---

## 8. Öz Değerlendirme Soruları

1. **Tek bir çalıştırma yerine `pass@k` metriği raporlamak ne tür LLM görevlerinde zorunludur ve üretimde `pass@1` ile farkı neden önemlidir?**  
   *İpucu:* Otomatik birim testi olan kod üretiminde `pass@k` üst potansiyeli gösterir; ancak tek şanslı müşteri destek sisteminde `pass@1` ve düşük varyans esastır.
2. **Bir prompt değişikliğinin gerçekten iyileşme sağladığını doğrularken neden aynı örnekleri hem optimizasyon hem final testte kullanmamalıyız?**  
   *İpucu:* İstem metni test verisine aşırı uyum (overfitting) sağlayıp gerçek dünya verisinde başarısız olur.
3. **Kademeli yönlendirme (routing) stratejisi yüksek doğruluklu ama pahalı bir Self-Verify promptunun maliyetini nasıl kontrol eder?**  
   *İpucu:* Kolay/güvenli örnekleri ucuz tek aşamalı promptta tutup yalnızca belirsiz/riskli alt kümeyi pahalı ikinci aşamaya göndererek.
4. **Yapılandırılmış JSON çıktılarda yalnızca "JSON döndür" demek yerine neden `JSON Schema` kısıtlı kod çözme (constrained decoding) ve `Pydantic` doğrulaması kullanılır?**  
   *İpucu:* Sözdizimsel geçerlilik garanti edilir; eksik/yanlış tipli alanlar anında yakalanıp güvenli yeniden denemeye alınır.
5. **Prompt mühendisliğinde "abstention" (bilmiyorum deme izni) neden halüsinasyon oranını düşürür?**  
   *İpucu:* Eksik bilgi karşısında zorunlu yanıt üretmeye şartlanmış model uydurma yapar; açık bir çıkış kapısı riskli tahminleri engeller.

---

## Kaynakça

- **J. Wei et al.** — *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models* (NeurIPS 2022).
- **S. Yao et al.** — *ReAct: Synergizing Reasoning and Acting in Language Models* (ICLR 2023) & *Tree of Thoughts* (NeurIPS 2023).
- **O. Khattab et al.** — *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines* (ICLR 2024).
- **S. Schulhoff et al.** — *The Prompt Report: A Systematic Survey of Prompting Techniques* (arXiv, 2024): Kapsamlı taksonomi ve değerlendirme çerçevesi.
- **K. Greshake et al.** — *Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection* (AISec 2023).
