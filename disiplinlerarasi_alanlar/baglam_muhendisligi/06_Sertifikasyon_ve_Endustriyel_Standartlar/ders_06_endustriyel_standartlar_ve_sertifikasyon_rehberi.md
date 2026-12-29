[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Bağlam Mühendisliği (Context Engineering): Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Bağlam Mühendisliği (Context Engineering) · Kademe 06 Ders ve Uygulama Modülü*

> *“Büyük dil modellerinde doğruluk ve güvenilirlik, model ağırlıklarından çok çalışma zamanında oluşturulan bağlam penceresinin mühendislik disiplinine bağlıdır.”*

Bu modül, **Bağlam Mühendisliği (Context Engineering)** kapsamında geliştirilen RAG (Retrieval-Augmented Generation) hatları, dinamik bellek mimarileri, araç çağırma (tool-use) protokolleri ve çok ajanlı bağlam orkestrasyon sistemlerinin küresel yapay zekâ yönetişim, güvenlik, tekrarlanabilirlik ve değerlendirme standartlarına uyumunu sistematize eder.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **YZ Yönetim Sistemi** | **ISO/IEC 42001:2023** | ISO / IEC | Kurumsal yapay zekâ yaşam döngüsü, veri/bağlam kaynak izlenebilirliği ve risk yönetimi standardı. |
| **YZ Risk Çerçevesi** | **NIST AI RMF 1.0 & GenAI Profile** | NIST | Üretken YZ sistemlerinde bilgi bütünlüğü, halüsinasyon azaltımı ve `Govern/Map/Measure/Manage` süreçleri. |
| **Düzenleyici Uyum** | **AB Yapay Zekâ Yasası (EU AI Act)** | AB | Risk sınıflandırması, eğitim/bağlam verisi şeffaflığı ve insan gözetimi yükümlülükleri. |
| **LLM Güvenliği** | **OWASP Top 10 for LLM Apps (2025)** | OWASP | Prompt enjeksiyonu (`LLM01`), hassas veri ifşası (`LLM02`), aşırı yetki (`LLM06`) ve vektör/RAG zehirlenmesi (`LLM08`). |
| **Araç / Bağlam Protokolü** | **Model Context Protocol (MCP)** | Açık Standart | LLM'lerin dış veri kaynaklarına, araçlara ve kurumsal belgelere standart, izin-denetimli erişimi. |
| **Güvenli Veri Yönetimi** | **ISO/IEC 27001 / 27701** | ISO / IEC | Vektör veritabanlarında erişim kontrolü (RBAC/ABAC), kişisel veri gizliliği ve şifreleme. |
| **Değerlendirme ve İzleme** | **OpenTelemetry GenAI SemConv** | CNCF | Token kullanımı, retrieval gecikmesi, maliyet ve bağlam penceresi doluluğu için standart gözlemlenebilirlik. |
| **Bilgi Güvenliği / YZ Etik** | **ISO/IEC 23894 / IEEE 7000** | ISO / IEEE | Yapay zekâ risk rehberi ve değer odaklı sistem mühendisliği. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Üretim ortamında bir bağlam mühendisliği boru hattı dört nicel doğrulama katmanıyla denetlenir:

1. **Retrieval ve Grounding Kalitesi:** Vektör/hibrit arama katmanında `Recall@k`, `MRR` (Mean Reciprocal Rank) ve `NDCG@k` ölçütleri izlenir; üretilen yanıtlar **Faithfulness** (bağlama sadakat, hedef `≥ 0.90`) ve **Answer Relevance** skorlarıyla sürekli test edilir.
2. **OWASP LLM01 / LLM08 Savunması:** Dış kaynaklardan çekilen belgeler güvenilmeyen veri olarak etiketlenir; sistem talimatları ile kullanıcı/belge içeriği yapısal olarak ayrıştırılır. Vektör indeksleme öncesinde PII maskeleme ve kötü amaçlı talimat (indirect prompt injection) taraması uygulanır.
3. **Bağlam Penceresi Ekonomisi ve "Lost-in-the-Middle" Önlemi:** Bağlam doluluk oranı `p95` gecikme ve dikkat dağılımı (attention dilution) dikkate alınarak bütçelenir; yeniden sıralama (reranking) ile en yüksek ilgili parçalar pencerenin başlangıç ve bitiş bölgelerine konumlandırılır.
4. **Sürümleme ve Denetim İzi (ISO/IEC 42001):** Her üretim yanıtı; kullanılan sistem yönergesi sürümü, embedding modeli hash değeri, çekilen belge parçalarının kimliği (`chunk_id` + kaynak ACL), araç çağrı kayıtları ve token tüketimiyle değişmez biçimde günlüklenir.

---

## 3. Çözümlü Mühendislik Vakası: RAG Bağlam Penceresi Bütçesi ve Recall/Precision Analizi

**Senaryo:** Kurumsal bir hukuk/mevzuat asistanı `32.768` token bağlam penceresine sahip bir LLM kullanmaktadır. Sistem yönergesi ve güvenlik kuralları `1.800` token, araç şemaları `1.200` token, çok turlu konuşma geçmişi `4.000` token ve üretilecek maksimum yanıt rezervi `2.048` token olarak ayrılmıştır. Kalan kapasite `%20` güvenlik payı bırakılarak `512` token ortalama büyüklüğünde ve `64` token örtüşmeli (chunk overlap) doküman parçalarıyla doldurulacaktır. Ayrıca `50` sorguluk değerlendirme kümesinde ilk `k` parçada toplam `200` ilgili kanıt parçadan `176`'sı bulunmuş ve çekilen toplam `400` parçanın `160`'ı gerçekten ilgili çıkmıştır. Maksimum güvenli parça sayısını (`k_max`), `Recall@k`, `Precision@k` ve `F1` değerlerini hesaplayınız.

**Çözüm:**
1. **Net belge bağlam bütçesi:**
   $$B_{\text{ham}} = 32\,768 - (1800 + 1200 + 4000 + 2048) = 23\,720\text{ token}$$
   `%20` güvenlik payı (çok dilli tokenizasyon sapması ve metadata etiketleri için) düşüldüğünde:
   $$B_{\text{net}} = 23\,720 \times 0{,}80 = 18\,976\text{ token}$$
2. **Maksimum güvenli parça sayısı (`k_max`):**
   Her parça yaklaşık `512` token + `~28` token kaynak/metadata etiketi = `540` token tüketiyorsa (yeniden sıralama sonrası örtüşen kısımlar birleştirilmeden üst sınır):
   $$k_{\max} = \left\lfloor \frac{18\,976}{540} \right\rfloor = 35\text{ parça}$$
   *Pratik öneri:* "Lost-in-the-middle" bozulmasını ve TTFT (Time-to-First-Token) maliyetini düşürmek için vektör/BM25 hibrit aramada `top-40` aday çekilip cross-encoder reranker ile en iyi `k = 8`–`12` parça bağlama verilmelidir.
3. **Retrieval başarı metrikleri:**
   $$\text{Recall@k} = \frac{176}{200} = 0{,}88\ (\%88{,}0), \qquad \text{Precision@k} = \frac{160}{400} = 0{,}40\ (\%40{,}0)$$
   $$F_1 = 2 \cdot \frac{0{,}88 \times 0{,}40}{0{,}88 + 0{,}40} = \frac{0{,}704}{1{,}28} = 0{,}550$$
   *Yorum:* Yüksek recall iyi, ancak düşük precision (`%40`) bağlamda gürültü yaratır ve token maliyetini artırır; reranking eşiğinin sıkılaştırılması veya hibrit BM25 ağırlığının ayarlanması gerekir.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Bağlam Mimarisi, Chunking ve RAG (%30):** Hibrit arama, reranking, bellek sıkıştırma ve MCP araç entegrasyonu.
2. **Değerlendirme ve Gözlemlenebilirlik (%25):** Recall/MRR/NDCG, faithfulness, altın test kümesi ve OpenTelemetry.
3. **Güvenlik ve Erişim Denetimi (%25):** OWASP LLM01/LLM08, dolaylı enjeksiyon savunması, ACL-farkında vektör arama.
4. **Yönetişim ve Düzenleyici Uyum (%20):** ISO/IEC 42001, NIST AI RMF, EU AI Act şeffaflık ve veri izlenebilirliği.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **Otomatik Bağlam Değerlendirme Hattı:** Sabit altın soru-kanıt veri setiyle `Recall@k`, `MRR` ve `Faithfulness` CI/CD raporu.
- [ ] **OWASP LLM Güvenlik Test Paketi:** Dolaylı prompt enjeksiyonu ve çapraz-kullanıcı veri sızıntısı (ACL bypass) testleri.
- [ ] **MCP Sunucu ve Şema Spesifikasyonu:** En az yetki ilkesiyle tasarlanmış, giriş doğrulamalı araç arayüzü.
- [ ] **Bağlam İzlenebilirlik Kartı (Context Card):** Chunk boyutu, embedding modeli, yenileme sıklığı ve maliyet profili.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | AI / RAG Uygulama Mühendisi | Chunking deneyleri, vektör indeks yönetimi ve değerlendirme betikleri. |
| **Kıdemli (L5)** | Senior Context / Applied AI Engineer | Hibrit retrieval, reranking, MCP araç güvenliği ve token/gecikme optimizasyonu. |
| **Kurmay (L6)** | Lead AI Platform Architect | Kurumsal bilgi grafiği, ACL-farkında bağlam platformu ve ISO 42001 uyumu. |
| **Başmimar (L7+)** | Principal AI Systems Architect | Çok ajanlı bellek standartları, denetim ve yönetişim mimarisi liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. OWASP Top 10 for LLM Apps içindeki `LLM08 (Vector and Embedding Weaknesses)` riskine karşı çok kiracılı (multi-tenant) bir RAG sisteminde hangi mimari önlemler zorunludur?
2. `Recall@k` değeri yüksek (`%92`) ancak `Precision@k` değeri düşük (`%25`) bir bağlam hattı, LLM yanıt kalitesini ve token maliyetini nasıl etkiler?
3. ISO/IEC 42001 kapsamında bağlam kaynağı (provenance) izlenebilirliği için her yanıtta hangi meta veriler saklanmalıdır?
4. Dolaylı prompt enjeksiyonunun (indirect prompt injection) klasik doğrudan enjeksiyondan farkı nedir ve bağlam izolasyonu nasıl sağlanır?
5. OpenTelemetry GenAI semantik kuralları kullanılarak bir bağlam boru hattında hangi temel gecikme ve maliyet göstergeleri izlenir?

---

## Kaynakça

1. ISO/IEC (2023). *ISO/IEC 42001: Information Technology — Artificial Intelligence — Management System*.
2. NIST (2023 / 2024). *AI Risk Management Framework (AI RMF 1.0)* & *Generative AI Profile (NIST AI 600-1)*.
3. OWASP Foundation (2025). *OWASP Top 10 for Large Language Model Applications*.
4. European Union (2024). *Regulation (EU) 2024/1689 — Artificial Intelligence Act*.
5. CNCF OpenTelemetry. *Semantic Conventions for Generative AI Systems*.
6. Model Context Protocol (MCP). *Open Specification for LLM Context and Tool Integration*.
