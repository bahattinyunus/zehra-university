[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Prompt Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Prompt Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Üretim ortamında bir prompt serbest metin değil; sürüm kontrollü, şema doğrulamalı, regresyon testinden geçmiş ve kırmızı takım (red-team) denetiminden çıkmış bir yazılım arayüzüdür.”*

Bu modül, **Prompt Mühendisliği** alanında kurumsal LLM uygulamaları için tasarlanan sistem yönergelerinin, yapılandırılmış çıktı (JSON Schema) sözleşmelerinin, otomatik değerlendirme (eval) setlerinin ve adversarial güvenlik testlerinin uluslararası yapay zekâ kalite, güvenlik ve yönetişim standartlarına uyumunu sistematize eder.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **LLM Güvenlik Tehditleri** | **OWASP Top 10 for LLM Apps (2025)** | OWASP | Prompt Injection (`LLM01`), Güvensiz Çıktı İşleme (`LLM05`), Sistem Prompt İfşası (`LLM07`) ve aşırı yetki azaltımı. |
| **YZ Yönetim Sistemi** | **ISO/IEC 42001:2023** | ISO / IEC | Kurumsal LLM yönerge sürümleme, onay süreci, insan gözetimi ve değişiklik yönetimi. |
| **Üretken YZ Risk Profili** | **NIST AI RMF & AI 600-1 (GenAI)** | NIST | Halüsinasyon, toksisite, yanlılık ve prompt manipülasyonu için ölçüm ve yönetişim çerçevesi. |
| **Çıktı Şema Standardı** | **JSON Schema Draft 2020-12** | JSON Schema | Deterministik API entegrasyonu için katı tipli (*structured output*) yanıt sözleşmesi ve doğrulama. |
| **AB Düzenleyici Uyum** | **AB Yapay Zekâ Yasası (EU AI Act)** | AB | Yüksek riskli sistemlerde şeffaflık bildirimi, teknik dokümantasyon ve insan-onayı (*human-in-the-loop*). |
| **Güvenli Yazılım Süreci** | **NIST SSDF / OWASP ASVS** | NIST / OWASP | Prompt şablonlarını kod olarak (*Prompt-as-Code*) test etme, enjeksiyon kaçışı ve CI/CD kapıları. |
| **Kırmızı Takım & Değerlendirme** | **ISO/IEC TR 24028 / 29119-11** | ISO / IEC | YZ tabanlı sistemlerde sağlamlık, adversarial test ve otomatik değerlendirme (eval) metodolojisi. |
| **Lisans & Model Dokümantasyonu** | **Model Cards / System Cards** | Araştırma Std | Yönergenin hangi model sürümü, sıcaklık (`temperature`) ve dil kapsamında doğrulandığının beyanı. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Üretime alınan her prompt paketi dört zorunlu yazılım mühendisliği kapısından geçirilir:

1. **Prompt-as-Code ve Sürümleme:** Sistem yönergeleri, örnekler (*few-shot*) ve parametreler (`temperature`, `top_p`, `max_tokens`, model kimliği) Git üzerinde anlamsal sürümle (`v1.4.2`) saklanır; üretim ortamında "gizli/izlenemeyen düzenleme" yapılmaz.
2. **Yapısal Çıktı ve Katı Ayrıştırma (`LLM05`):** Kullanıcı arayüzüne veya veritabanına beslenen LLM çıktıları `JSON Schema` ile doğrulanır; doğrudan `eval()`, SQL veya HTML içine ham yerleştirme yasaktır.
3. **Otomatik Eval ve Regresyon Kapısı:** Her prompt değişikliği en az `100–500` örneklik tabakalı altın test kümesinde (*golden dataset*) çalıştırılır; **görev başarısı**, **JSON geçerlilik oranı** (hedef `≥ %99.5`), **halüsinasyon/sadakat** ve **token maliyeti** önceki sürümle kıyaslanır.
4. **Adversarial Kırmızı Takım (Red-Teaming — `LLM01 / LLM07`):** Rol değiştirme (*jailbreak*), sistem yönergesi sızdırma, kodlama tabanlı atlatma (Base64/çok dilli) ve dolaylı enjeksiyon saldırılarına karşı **Saldırı Başarı Oranı (ASR)** ölçülür (kritik sistemlerde hedef **`ASR ≤ %1–2`**).

---

## 3. Çözümlü Mühendislik Vakası: Prompt Regresyon Değerlendirmesi ve Maliyet/ASR Analizi

**Senaryo:** Bir müşteri destek triyaj asistanının yeni sistem prompt sürümü (`v2.1`), `n = 200` örnekli altın test kümesinde ve `m = 100` adversarial saldırı testinde mevcut üretim sürümü (`v2.0`) ile karşılaştırılmıştır:
- `v2.0`: Doğru sınıf = `170/200`, geçerli JSON = `194/200`, başarılı saldırı = `7/100`, ortalama girdi+çıktı token = `950 token/istek`.
- `v2.1`: Doğru sınıf = `184/200`, geçerli JSON = `199/200`, başarılı saldırı = `2/100`, ortalama girdi+çıktı token = `1150 token/istek`.
Aylık `500.000` istek hacminde karma token maliyetinin `1000` token başına `$0.004` olduğu varsayılırsa; `v2.1` sürümünün kalite, güvenlik (`ASR`), maliyet etkisini hesaplayıp üretime geçiş kararı veriniz.

**Çözüm:**
1. **Görev doğruluğu ve JSON uyumu:**
   - `v2.0`: Doğruluk = `170/200 = %85.0`, JSON uyumu = `%97.0`
   - `v2.1`: Doğruluk = `184/200 = %92.0` (`+7.0 puan` artış), JSON uyumu = `%99.5` (`≥ %99.5` hedefi **sağlandı**)
2. **Adversarial Saldırı Başarı Oranı (ASR):**
   - `v2.0`: `ASR = 7/100 = %7.0` (riskli)
   - `v2.1`: `ASR = 2/100 = %2.0` (`%71.4` göreli risk azalımı; eşik içinde)
3. **Aylık token maliyeti farkı:**
   - `v2.0`: $500\,000 \times \frac{950}{1000} \times 0{,}004 = \$1\,900\text{/ay}$
   - `v2.1`: $500\,000 \times \frac{1150}{1000} \times 0{,}004 = \$2\,300\text{/ay}$ (`+$400/ay`, `%21.1` artış)
4. **Üretime geçiş kararı:** `v2.1` sürümü `+$400/ay` ek maliyet karşılığında `+%7` sınıflandırma doğruluğu, `%99.5` şema uyumu ve `%5` puan ASR düşüşü sağlar. Hatalı triyaj başına destek maliyeti `$1` dahi olsa aylık `35.000` önlenen hata yüksek pozitif ROI üretir → **ONAYLANIR** (kademeli canary dağıtımıyla `%10 → %50 → %100`).

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Yapısal Prompt Tasarımı ve Şemalar (%25):** Sistem/kullanıcı rol ayrımı, few-shot, CoT ve JSON Schema Draft 2020-12.
2. **Değerlendirme ve Regresyon Testi (%30):** Altın veri kümesi, LLM-as-Judge kalibrasyonu, Cohen's Kappa ve istatistiksel anlamlılık.
3. **Güvenlik ve Red-Teaming (%25):** OWASP LLM01/05/07, ASR ölçümü, girdi/çıktı filtreleme ve yetki ayrımı.
4. **Yönetişim, Maliyet ve Sürümleme (%20):** ISO/IEC 42001, NIST AI 600-1, prompt önbellekleme (caching) ve model göçü.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **Sürümlü Prompt Deposu (Prompt-as-Code):** YAML/JSON şablonları, sabit parametreler ve otomatik `pytest`/CI eval hattı.
- [ ] **JSON Schema Sözleşmesi ve Doğrulama Raporu:** En az `%99.5` geçerli çıktı ve hata/yeniden deneme (retry) mantığı.
- [ ] **Red-Team Güvenlik Kartı:** Jailbreak, sızıntı ve enjeksiyon test kümesi ile ölçülen `ASR` değerleri.
- [ ] **Model Geçiş (Migration) Kıyas Raporu:** İki farklı LLM sürümünde doğruluk, gecikme (`p95`) ve maliyet tablosu.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Prompt / AI Kalite Mühendisi | Şablon tasarımı, JSON şema testi ve altın veri kümesi etiketleme. |
| **Kıdemli (L5)** | Senior LLM Evaluation Engineer | Otomatik CI/CD eval hatları, LLM-as-Judge kalibrasyonu ve token optimizasyonu. |
| **Kurmay (L6)** | Lead AI Safety & Red-Team Architect | OWASP LLM savunma mimarisi, adversarial test çerçevesi ve ISO 42001 uyumu. |
| **Başmimar (L7+)** | Principal Applied AI Architect | Kurumsal çok modelli orkestrasyon, güvenlik politikası ve yönetişim liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. **"Sistem prompt'u kesinlikle gizlidir, bu nedenle içine API anahtarı veya iş kuralı sırrı konabilir"** varsayımı OWASP `LLM07` açısından neden tehlikelidir?
2. Deterministik `JSON Schema` doğrulaması kullanmak, yalnızca prompt içine *"lütfen sadece JSON yaz"* demekle kıyaslandığında üretim güvenilirliğini nasıl değiştirir?
3. **LLM-as-Judge** yöntemiyle otomatik değerlendirme yapılırken insan hakemlerle uyum (`Cohen's Kappa`) neden mutlaka kalibre edilmelidir?
4. `prompt v2.0` ile `v2.1` arasındaki `%7` doğruluk farkının şans eseri olup olmadığını hangi istatistiksel testle (ör. *McNemar testi*) sınarsınız?
5. Bir model sağlayıcısı temel model sürümünü güncellediğinde (`model drift`) CI/CD değerlendirme kapısının hangi metrikleri otomatik durdurma (*rollback*) kriteri yapmalıdır?

---

## Kaynakça

1. OWASP Foundation (2025). *OWASP Top 10 for Large Language Model Applications*.
2. NIST (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)*.
3. ISO/IEC (2023). *ISO/IEC 42001: Artificial Intelligence Management System* & *ISO/IEC TR 29119-11: Testing of AI-based Systems*.
4. JSON Schema Organization. *JSON Schema Draft 2020-12 Specification*.
5. European Union (2024). *Regulation (EU) 2024/1689 — Artificial Intelligence Act*.
6. OpenAI / Anthropic / Google. *Structured Outputs & Prompt Engineering Production Evaluation Guides*.
