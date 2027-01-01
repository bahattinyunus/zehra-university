[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Bağlam Mühendisliği (Context Engineering): İleri Uzmanlık ve Proje Tasarımı
### *Bağlam Mühendisliği (Context Engineering) · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Bağlam Mühendisliği (Context Engineering)** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Bağlam mühendisliği (context engineering), büyük dil modellerinde yalnızca komut cümlesi (prompt) yazma pratiğinin ötesine geçerek modelin çıkarım anında gördüğü tüm bilgi ekosisteminin mimari tasarımını ifade eder. Sistem yönergeleri, araç tanımları, konuşma belleği, getirilen belge parçaları (RAG) ve doğrulama şemaları sınırlı bir token bütçesi ve dikkat kapasitesi üzerinde yarışır.

İleri uzmanlık aşamasında temel tasarım problemi, "daha fazla bağlam eklemek" ile "dikkat dağılması, gecikme ve maliyet" arasındaki ödünleşimi yönetmektir. İyi tasarlanmış bir bağlam hattı, yalnız geri çağırma duyarlılığını (recall) değil, yoğunluğu, bilgi tazeliğini, ortada kaybolma (lost-in-the-middle) riskini ve deterministik bütçe sınırlarını da aynı anda ölçerek doğrular.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Çekirdek Kuram & Algoritma** | Yeni mimariler, verimlilik ve matematiksel sınırlar | Kuramsal/deneysel makale taslağı |
| **Sistem & Uçtan Uca Prototip** | Donanım-yazılım eş-tasarımı ve ölçekleme | Açık kaynak çalışan demo |
| **Ölçüm, Eval & Güvenilirlik** | Otomatik değerlendirme ve sağlamlık kıyaslaması | Açık benchmark paketi |
| **Yönetişim, Politika & Strateji** | Standart, düzenleme ve toplumsal etki analizi | Politika ve risk çerçevesi |

<!-- uaos:gorsel -->
![Attention](../../../assets/lessons/attention_machine_learning.webp)

> **🔎 Kavram Odağı · Attention** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Attention_%28machine_learning%29)
>
> *Görsel: Zhang, Aston and Lipton, Zachary C. and Li, Mu and Smola, Alexander J. · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Attention_mechanism_overview.svg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Bağlam Mühendisliği (Context Engineering)** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen ölçüt ölçülebilir düzeyde karşılanıyor mu? | Kıyaslama, test verisi veya pilot uygulama |
| **Güvenilirlik / Risk** | Kenar durumlar ve olası arıza modları yönetiliyor mu? | Stres testi, FMEA veya duyarlılık analizi |
| **Maliyet / Kaynak** | Zaman, bütçe, enerji veya iş gücü sınırı korunuyor mu? | Bütçe/maliyet tablosu ve alternatif analizi |
| **Etik / Sürdürülebilirlik** | Yasal, çevresel ve toplumsal etki kabul edilebilir mi? | Mevzuat, gizlilik ve yaşam döngüsü kontrolü |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, ölçülebilir başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yaklaşım avantaj/dezavantaj matrisiyle karşılaştırılır ve gerekçeli seçim yapılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan model, analiz, vaka dosyası veya tasarım iterasyonlarla test edilerek revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir dosyalar ve yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 32K Bağlam Penceresi Token Bütçelemesi ve Maliyet-Gecikme Analizi

Bir kurumsal teknik asistan projesinde modelin toplam pencere sınırı $W = 32{,}768$ token olarak belirleniyor. Tasarım ekibi sabit bileşenleri şu şekilde rezerve ediyor: sistem talimatı $1{,}800$ token, araç şemaları $2{,}200$ token, kullanıcı sorusu ve bellek $2{,}768$ token, model çıktı rezervi $4{,}000$ token.

1. Kalan retrieval (RAG) bağlam bütçesi:

$$B_{\text{RAG}} = 32{,}768 - (1{,}800 + 2{,}200 + 2{,}768 + 4{,}000) = 22{,}000\ \text{token}$$

2. Her belge parçası (chunk) ortalama $550$ token (metadata dahil) tutuyorsa üst sınır $k_{\max} = 22{,}000 / 550 = 40$ parçadır.
3. Buna karşın ekip $k = 12$ ($6{,}600$ token) ile $k = 40$ ($22{,}000$ token) yapılandırmalarını karşılaştırıyor: $k = 12$ kullanımında giriş bağlamı toplam $13{,}368$ token iken $k = 40$'ta $28{,}768$ tokendir. İlk token gecikmesi (TTFT) kabaca girdiyle büyürken tekrarlı sorgularda $15{,}400$ tokenlik fark maliyet ve gürültüyü $2{,}15$ katına taşır. Bu nedenle en iyi mühendislik seçimi, yeniden sıralayıcı (reranker) ile ilk $40$ adaydan en yüksek skorlu $k = 10\text{–}12$ parçayı bağlama almaktır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tüm Pencereyi Doldurmak İyidir:** Kullanılabilir bağlamın tamamını doldurmak gürültüyü artırır, maliyeti büyütür ve orta konumdaki kritik kanıtların atlanmasına yol açabilir.
2. **Prompt = Bağlam Mühendisliği:** Komut ifadelerini iyileştirmek tek başına yetmez; belge parçalama, kaynak öncelikleme ve bellek sıkıştırma da mimarinin ayrılmaz parçasıdır.
3. **Chunk Boyutu Sabit Kalmalıdır:** Tablolar, hukuk maddeleri ve kaynak kod farklı anlamsal yoğunluklara sahip olduğundan tek tip parça boyutu bağlam bütünlüğünü bozar.

---

## 6. Öz Değerlendirme Soruları

1. Girdi maliyeti milyon token başına \$3 ise $100{,}000$ günlük sorguda $k=40$ yerine $k=12$ seçmek ne kadar tasarruf sağlar?
   *İpucu: Sorgu başı $15{,}400$ token tasarruf, günde $1{,}54$ milyar token yani yaklaşık \$4{,}620 günlük tasarruf üretir.*
2. Reranker adımı toplam gecikmeye $80\ \mathrm{ms}$ eklemesine rağmen neden uçtan uca süreyi kısaltabilir?
   *İpucu: LLM'e gönderilen gereksiz $15{,}000+$ tokenlik ön işleme (prefill) yükünü kaldırarak daha büyük zaman kazandırır.*
3. Çıktı rezervinin ($4{,}000$ token) bütçeden baştan ayrılmaması üretimde hangi hataya yol açar?
   *İpucu: Bağlam penceresi taşarak cevabın yarıda kesilmesine veya API sınır aşımı (400) hatasına neden olur.*

---

## 7. Önerilen İleri Araç Yığını

- **Hesaplama & ML:** `Python`, `PyTorch`, `JAX`, `Jupyter`, `Git`
- **Eval & Takip:** `Weights & Biases/MLflow`, `pytest`, `Docker`, `DVC`
- **Literatür:** `arXiv`, `Semantic Scholar`, `Zotero`, `LaTeX`
