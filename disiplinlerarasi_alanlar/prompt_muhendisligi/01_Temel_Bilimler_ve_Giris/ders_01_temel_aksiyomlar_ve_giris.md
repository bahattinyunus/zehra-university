[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Prompt Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Prompt Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Prompt Mühendisliği** (ve modern karşılığıyla *bağlam mühendisliği / context engineering*) disiplinini ayakta tutan olasılıksal, bilgi-kuramsal ve yazılımsal aksiyomları tanıtır. Kademe 02–04 arasındaki tüm yapılandırılmış çıktı tasarımı, RAG mimarileri, araç kullanımı (tool calling), değerlendirme düzenekleri (evals) ve güvenlik testleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Dil modellerinin kökleri Claude Shannon'ın 1948'deki bilgi kuramına ve $n$-gram istatistiksel tahmin modellerine uzanır. 2017'de **Transformer** (öz-dikkat / *self-attention*) mimarisinin yayımlanması, 2020'de **bağlam içi öğrenmenin (*in-context learning*)** GPT-3 ile gösterilmesi ve 2022 sonrasında talimat ayarı (SFT) ile insan geri bildiriminden pekiştirmeli öğrenmenin (RLHF) yaygınlaşması, bir yapay zeka sisteminin davranışını ağırlıkları yeniden eğitmeden **doğal dil ve bağlam tasarımıyla programlamayı** mümkün kılmıştır.

Ancak prompt mühendisliği “sihirli cümleler bulma sanatı” değildir. Özünde, **koşullu olasılık dağılımlarını** yönlendirerek modelin belirsizliğini azaltan, halüsinasyon ve istem enjeksiyonu (*prompt injection*) riskini sınırlayan, token/gecikme bütçesini yöneten ve **ölçülebilir kıyaslama veri setleriyle (benchmark)** tekrarlanabilir biçimde optimize edilen bir yazılım mühendisliği disiplinidir.

---

## 1. Epistemik Çekirdek İlkeler

- **İlk İlkelerden Modelleme:** Modeli “anlayan bir insan” gibi kişileştirmek yerine, bir sonraki token üzerinde olasılık dağılımı üreten otoregresif bir fonksiyon olarak ele almak; bağlam penceresi, dikkat dağılımı ve tokenizasyon sınırlarını gözetmek.
- **Tekrarlanabilir Prototipleme ve Eval Disiplini:** Her prompt değişikliğini öznel “gözle iyi göründü” yargısıyla değil; sürüm kontrollü prompt şablonu, sabit test seti ve otomatik başarı metrikleriyle (kesin eşleşme, şema geçerliliği, LLM-as-a-judge) sınamak.
- **Bağlam Hijyeni ve Kaynak Temellendirme:** Talimatları, örnekleri, veriyi ve dış araç çıktılarını açık sınırlayıcılarla (*delimiters*) ayırmak; olgusal görevlerde RAG ile dış kaynak doğrulaması yapmak.
- **Güvenlik, Hizalama ve Yönetişim:** Doğrudan ve dolaylı istem enjeksiyonu, veri sızıntısı ve aşırı güven (kalibrasyonsuz yanıt) risklerini baştan tasarım parametresi kabul etmek.

<!-- uaos:gorsel -->
![Büyük dil modeli](../../../assets/lessons/large_language_model.webp)

> **🔎 Kavram Odağı · Büyük dil modeli** — Büyük dil modeli (BDM) (İngilizce: Large language model; LLM), genel amaçlı olarak dili anlama ve üretme becerisiyle öne çıkan bir yapay zekâ dil modelidir. BDM'ler bu yetenekleri, eğitimleri sırasında milyarlarca parametreyi öğrenebilmek için niceliksel olarak çok büyük miktarda veri kullanarak kazanır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/B%C3%BCy%C3%BCk_dil_modeli)
>
> *Görsel: Original: Alisneaky Vector: Zirguezi · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kernel_Machine.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Otoregresif Koşullu Olasılık ve Softmax Sıcaklık ($T$) Ölçeklemesi
Büyük bir dil modeli verilen bağlam ($c$) altında bir token dizisini ($y_1,\dots,y_n$) zincir kuralıyla üretir:

$$P(y_1,\dots,y_n \mid c) = \prod_{t=1}^{n} P(y_t \mid c, y_{<t})$$

Son katmandaki ham puanlardan (*logits*, $z_i$) olasılık dağılımı sıcaklık parametresi ($T > 0$) ile ölçeklenir:

$$p_i = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$$

$T \to 0$ seçimi çıktıyı daha belirlenimci (çıkarım, sınıflandırma, JSON üretimi için ideal) kılarken, yüksek $T$ çeşitliliği ve yaratıcı keşfi artırır.

### Bilgi Entropisi (Shannon)
Bir sonraki token dağılımının ortalama belirsizliği:

$$H(X) = -\sum_i p_i \log_2 p_i$$

İyi kurgulanmış bir prompt (açık rol, görev, kısıt, çıkış şeması ve az sayıda örnek / *few-shot*), istenmeyen çıktı yollarındaki olasılık kütlesini bastırarak **koşullu entropiyi $H(Y \mid \text{prompt})$ düşürür**.

### Güç Yasası Ölçeklemesi
Model kaybının hesaplama/veri bütçesine ($C$) yaklaşık bağımlılığı:

$$L(C) \approx \left(\frac{C_0}{C}\right)^{\alpha}$$

### Yarar–Risk Dengesi
Yüksek etkili otomatik ajanlarda yetenek artışı; en az yetki ilkesi, çıktı doğrulama, oran sınırlama ve insan onayı kapılarıyla birlikte tasarlanmalıdır.

| Prompt Tekniği | Temel Mekanizma | En Uygun Görev Sınıfı | Maliyet / Risk Ödünleşimi |
| :--- | :--- | :--- | :--- |
| **Zero-Shot + Yapılandırılmış Şema** | Açık talimat + JSON/XML kısıtı | Basit sınıflandırma, özetleme, veri çıkarımı | En düşük token maliyeti; kenar durumda kırılganlık |
| **Few-Shot Örnekleme** | Bağlam içi dağılım hizalama | Biçim tutarlılığı, alan-özel etiketleme | Girdi token maliyeti artar; örnek yanlılığı riski |
| **Adım Adım Muhakeme / Ayrıştırma** | Karmaşık görevi alt adımlara bölme | Matematik, mantık, çok adımlı karar | Daha yüksek gecikme ve çıktı token maliyeti |
| **RAG (Getirme Destekli Üretim)** | Dış doğrulanabilir metni bağlama ekleme | Güncel veya kurumsal olgusal sorgular | Getirme (*retrieval*) hatası doğrudan cevabı bozar |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İlk İlkeler & Hipotez"] --> B["Baseline & Eval Harness"]
    B --> C["Prototip / Mimari Deney"]
    C --> D["Ablasyon & Stres Testi"]
    D --> E["Güvenlik, Etik & Yayın"]
    E -->|"Açık Kaynak Geri Bildirim"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Sıcaklık / Entropi Atölyesi

**Problem:** Bir müşteri destek sınıflandırıcısı, bir bilet metni için üç sınıfta (`"fatura"`, `"teknik"`, `"iade"`) aşağıdaki ham logit puanlarını üretmiştir: $z = [3.0,\; 1.0,\; 0.0]$. (a) $T = 1.0$ ve $T = 0.5$ sıcaklıklarında olasılık dağılımını ($p_i$) ve Shannon entropisini ($H$, bit cinsinden) hesaplayınız. (b) Sonuçları sınıflandırma prompt tasarımı ve token bütçesi açısından yorumlayınız.

**Adım 1 — $T = 1.0$ İçin Olasılık ve Entropi:**
- Üstel değerler: $e^3 \approx 20.086$, $e^1 \approx 2.718$, $e^0 = 1.000$. Toplam $= 23.804$.
- Olasılıklar:
  $$p_{\text{fatura}} = \frac{20.086}{23.804} \approx 0.844, \quad p_{\text{teknik}} \approx 0.114, \quad p_{\text{iade}} \approx 0.042$$
- Shannon entropisi:
  $$H_{T=1.0} = -(0.844\log_2 0.844 + 0.114\log_2 0.114 + 0.042\log_2 0.042) \approx -( -0.207 - 0.357 - 0.192 ) = \mathbf{0.756\ \text{bit}}$$

**Adım 2 — $T = 0.5$ İçin Olasılık ve Entropi:**
- Bölünmüş logitler: $z/0.5 = [6.0,\; 2.0,\; 0.0]$.
- Üstel değerler: $e^6 \approx 403.429$, $e^2 \approx 7.389$, $e^0 = 1.000$. Toplam $= 411.818$.
- Olasılıklar:
  $$p_{\text{fatura}} = \frac{403.429}{411.818} \approx 0.980, \quad p_{\text{teknik}} \approx 0.018, \quad p_{\text{iade}} \approx 0.002$$
- Shannon entropisi:
  $$H_{T=0.5} \approx -(0.980(-0.029) + 0.018(-5.796) + 0.002(-8.966)) \approx \mathbf{0.151\ \text{bit}}$$

**Adım 3 — Mühendislik Yorumu:**
Sıcaklığı $1.0$'dan $0.5$'e düşürmek modelin en yüksek puanlı sınıfa atadığı olasılığı %84.4'ten %98.0'a çıkarmış ve çıktı belirsizliğini **5 kat azaltmıştır** ($0.756 \to 0.151\ \text{bit}$). Ancak unutulmamalıdır ki düşük sıcaklık **doğruluğu sihirli biçimde artırmaz**; model eğer yanlış bir sınıfa yüksek logit verdiyse, düşük sıcaklık yalnızca o hatayı daha kararlı biçimde üretir. Bu nedenle şema zorlaması ve doğrulama seti (`eval harness`) şarttır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Daha Uzun ve Süslü Prompt Her Zaman Daha İyidir” Yanılgısı:** Gereksiz rol cümleleri ve çelişkili talimatlar dikkat dağılımını sulandırır (*lost-in-the-middle* etkisi), maliyeti ve gecikmeyi artırır. İyi prompt yoğun, açık ve sınanmış olmalıdır.
2. **“Örneklerin Sırası Önemsizdir” Yanılgısı:** *Few-shot* örneklerde son örneğin etiketi veya sınıf dağılımının dengesizliği model tahmininde ciddi **yakınlık/çoğunluk yanlılığı** (*recency & majority label bias*) yaratır.
3. **“Sıcaklık = 0 Tamamen Deterministiktir” Yanılgısı:** GPU kayan nokta toplama sırası, dağıtık çıkarım ve model güncellemeleri nedeniyle `temperature=0` dahi uzun vadede bit-düzeyinde özdeşlik garanti etmeyebilir.
4. **“Sistem Promptu Güvenlik Duvarıdır” Yanılgısı:** Yalnızca metinsel “önceki talimatları unutma” uyarısı dolaylı prompt enjeksiyonuna karşı güvenilmezdir. Kritik eylemler (veri silme, para transferi, API çağrısı) deterministik yetki kontrolüyle korunmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Üç sınıflı bir dağılımda tüm sınıfların logit puanları eşit ($z = [1, 1, 1]$) olursa Shannon entropisi ($H$) kaç bit olur?
   *İpucu: Tekdüze dağılımda $H = \log_2 K$ eşitliğini kullanınız.*
2. Bir RAG sisteminde model doğru dokümanlar bağlama eklendiği halde hâlâ yanlış cevap veriyorsa sorun getirme (*retrieval*) katmanında mı yoksa üretim/prompt katmanında mıdır?
   *İpucu: Recall@k ile sadakat (*faithfulness*) değerlendirmesini birbirinden ayırınız.*
3. Dolaylı istem enjeksiyonu (*indirect prompt injection*) nasıl gerçekleşir ve bunu azaltacak iki mimari önlem nedir?
   *İpucu: Dış web/e-posta verisini “güvenilmez veri” olarak ayırma ve araç yetki kısıtlamasını inceleyiniz.*
4. Bir hukuki belge özetleme görevinde neden sıfır-shot serbest metin yerine açık alanlı bir JSON şeması ve “bilgi yoksa `null` döndür” kuralı tercih edilir?
   *İpucu: Otomatik doğrulama ve halüsinasyon oranının azaltılmasını açıklayınız.*
5. Prompt değişikliklerini tek bir zor örneğe bakarak yayınlamak neden yazılım mühendisliğinde “aşırı uyum” (*overfitting*) sayılır?
   *İpucu: Geniş regresyon test kümesi ve ablasyon analizinin rolünü değerlendiriniz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Prompt Mühendisliği* için en az 12 temel kavramı (tokenizasyon, softmax, sıcaklık, Shannon entropisi, few-shot, RAG, bağlam penceresi, lost-in-the-middle, şema doğrulama, prompt enjeksiyonu, LLM-as-a-judge, eval harness) birbirine bağlayan bir şema çizin.
2. **Sıcaklık Hesabı:** Yukarıdaki örnekte $T = 2.0$ için olasılıkları ve entropiyi hesaplayıp yüksek sıcaklığın neden yaratıcı görevlere uygun olduğunu açıklayın.
3. **Küçük Eval Düzeneği:** Seçtiğiniz bir sınıflandırma görevi için 15 test örneği (5 kolay, 5 belirsiz, 5 tuzak/enjeksiyon) yazarak iki farklı prompt sürümünü doğruluk ve şema uyumu açısından karşılaştırın.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden veya *Language Models are Few-Shot Learners* makalesinden 300 kelimelik yapılandırılmış özet çıkarın.

---

## Kaynakça

- **I. Goodfellow, Y. Bengio & A. Courville** — *Deep Learning*, MIT Press.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*, Pearson.
- **T. Brown et al.** — *Language Models are Few-Shot Learners*, NeurIPS (2020).
- **A. Vaswani et al.** — *Attention Is All You Need*, NeurIPS (2017).
- **OWASP** — *Top 10 for Large Language Model Applications*.
