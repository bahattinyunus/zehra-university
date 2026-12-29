[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Karbon Nötr Bilimi ve Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Karbon Nötr Bilimi ve Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Karbon nötrlük bir beyan değil; azaltım öncelikli, doğrulanmış Kapsam 1-2-3 envanterine dayanan ve kalıcı dengeleme ile ispatlanan teknik bir bilançodur.”*

Bu modül, **Karbon Nötr Bilimi ve Teknolojisi** kapsamında endüstriyel tesislerin, kampüslerin, ürünlerin ve tedarik zincirlerinin net-sıfır (*Net Zero*) dönüşümünde kullanılan küresel muhasebe, enerji verimliliği, ürün karbon ayak izi (PCF), çevre ürün beyanı (EPD) ve bağımsız doğrulama standartlarını sistematize eder.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Karbon Nötrlük Standardı** | **ISO 14068-1:2023 (PAS 2060 halefi)** | ISO | Azaltım-öncelikli hiyerarşiyle kuruluş/ürün karbon nötrlüğü iddia ve doğrulama standardı. |
| **Kurumsal GHG Envanteri** | **ISO 14064-1 / GHG Protocol** | ISO / WRI-WBCSD | Kapsam 1 (doğrudan), Kapsam 2 (enerji) ve Kapsam 3 (değer zinciri) emisyon envanteri. |
| **Ürün Karbon Ayak İzi (PCF)** | **ISO 14067 / EN 15804 (EPD)** | ISO / CEN | Beşikten kapıya (*cradle-to-gate*) veya beşikten mezara ürün emisyon yoğunluğu ve EPD beyanı. |
| **Net-Sıfır Hedef Doğrulama** | **SBTi Corporate Net-Zero Std** | SBTi | 1,5°C uyumlu yakın dönem azaltım ve kalan `≤ %5–10` artık emisyonun kalıcı giderimle dengelenmesi. |
| **Enerji Yönetim Sistemi** | **ISO 50001:2018** | ISO | Sürekli enerji performans iyileştirmesi (EnPI), ölçüm planı ve elektrifikasyon optimizasyonu. |
| **Yeşil Bina & Kampüs** | **LEED Zero Carbon / BREEAM / ÇED** | USGBC / BRE | Sıfır karbonlu bina işletimi, gömülü karbon (embodied carbon) ve yenilenebilir enerji entegrasyonu. |
| **Sürdürülebilir Finans & Raporlama** | **AB CSRD (ESRS E1) / IFRS S2** | AB / ISSB | İklim geçiş planları, çift önemlilik (*double materiality*) ve denetlenebilir sürdürülebilirlik raporu. |
| **Doğrulama & Akreditasyon** | **ISO 14064-3 / ISO 14065** | ISO | Sera gazı beyanlarını denetleyen bağımsız doğrulama kuruluşlarının akreditasyon şartları. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

**ISO 14068-1** ve **SBTi** çerçeveleri "yeşil aklama" (*greenwashing*) riskini önlemek için sıkı bir teknik hiyerarşi zorunlu kılar:

1. **Azaltım Hiyerarşisi:** Karbon nötr iddiasından önce **birincil olarak emisyon azaltımı** (verimlilik, atık ısı geri kazanımı, yenilenebilir elektrik, düşük karbonlu hammadde) ve **ikincil olarak CO₂ giderimi/iyileştirme** uygulanır. Sadece kredi satın alarak yapılan beyanlar ISO 14068-1 uyumlu kabul edilmez.
2. **Kapsam 2 Çift Raporlama (Location vs. Market-Based):** Elektrik kaynaklı emisyonlar hem ulusal şebeke ortalamasına (*location-based*) hem de **I-REC / GO** yenilenebilir enerji sertifikası ve PPA sözleşmelerine (*market-based*) göre ayrı ayrı raporlanır.
3. **Artık Emisyon Sınırı (SBTi Net-Zero):** Uzun vadeli net-sıfır hedefte değer zinciri emisyonlarının en az **%90'ı mutlak olarak azaltılmalı**; yalnızca teknik olarak giderilemeyen kalan **≤ %10** kısım kalıcı karbon giderimi (CDR) ile nötrleştirilmelidir.
4. **Sınıf A Veriyle Belirsizlik Kontrolü:** Faaliyet verileri faturalanmış/kalibreli sayaçlardan alınır; birleşik envanter belirsizliği ISO 14064-1 uyarınca tipik olarak `±%5` (makul güvence) bandında raporlanır.

---

## 3. Çözümlü Mühendislik Vakası: Bir Sanayi Tesisinin Kapsam 1–2–3 Karbon Nötrlük Planı

**Senaryo:** Bir üretim tesisi yılda `120.000 m³` doğal gaz (emisyon faktörü: `1.93 kgCO₂e/m³`), `4.500 MWh` elektrik (şebeke faktörü: `0.42 tCO₂e/MWh`) tüketmekte ve hammadde/lojistik (Kapsam 3) kaynaklı `1.200 tCO₂e` emisyon üretmektedir. Tesis yönetimi **ISO 50001** ısı geri kazanımıyla doğal gazı `%20` azaltmayı, elektriğinin `%80`'ini sertifikalı güneş enerjisi PPA'sı (`0.00 tCO₂e/MWh` market-based) ile karşılamayı ve kalan emisyonu **ISO 14068-1** uyumlu olarak dengelemeyi planlamaktadır. Baz yıl ve hedef yıl emisyon bilançosunu hesaplayınız.

**Çözüm:**
1. **Baz yıl emisyonları (`tCO₂e/yıl`):**
   - Kapsam 1 (Doğal gaz): $120\,000 \times 1{,}93 / 1000 = 231{,}6\text{ tCO}_2\text{e}$
   - Kapsam 2 (Elektrik, şebeke): $4\,500 \times 0{,}42 = 1\,890{,}0\text{ tCO}_2\text{e}$
   - Kapsam 3 (Tedarik/Lojistik): $1\,200{,}0\text{ tCO}_2\text{e}$
   $$\text{Toplam}_{\text{baz}} = 231{,}6 + 1\,890{,}0 + 1\,200{,}0 = 3\,321{,}6\text{ tCO}_2\text{e/yıl}$$
2. **Azaltım sonrası hedef yıl (Market-Based):**
   - Kapsam 1 (`%20` verimlilik azaltımı): $231{,}6 \times 0{,}80 = 185{,}3\text{ tCO}_2\text{e}$
   - Kapsam 2 (`%20` şebeke payı): $4\,500 \times 0{,}20 \times 0{,}42 = 378{,}0\text{ tCO}_2\text{e}$
   - Kapsam 3 (değişmemiş): $1\,200{,}0\text{ tCO}_2\text{e}$
   $$\text{Toplam}_{\text{hedef}} = 185{,}3 + 378{,}0 + 1\,200{,}0 = 1\,763{,}3\text{ tCO}_2\text{e/yıl}$$
3. **Azaltım oranı ve kalan dengeleme ihtiyacı:**
   $$\text{Azaltım} = \frac{3\,321{,}6 - 1\,763{,}3}{3\,321{,}6} \times 100 = \%46{,}9\quad (1\,558{,}3\text{ tCO}_2\text{e azaltım})$$
   *Değerlendirme:* Kısa dönemde `%46,9` mutlak azaltım **SBTi 1,5°C** yörüngesiyle (tipik `%42` 2030 hedefi) uyumludur. `ISO 14068-1` kapsamında karbon nötr beyanı için kalan `1.763,3 tCO₂e` doğrulanmış ve kalıcı karbon kredileriyle dengelenmeli; uzun vadeli net-sıfır hedefi içinse Kapsam 3 tedarikçi dönüşümü (`~1.200 tCO₂e`) önceliklendirilmelidir.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Karbon Muhasebesi ve Scope 1–2–3 (%30):** ISO 14064-1, GHG Protocol, location/market-based ve emisyon faktörleri.
2. **Enerji Verimliliği ve Karbonsuzlaştırma (%25):** ISO 50001, ısı pompası/elektrifikasyon, PPA ve I-REC.
3. **Ürün Ayak İzi ve EPD/LCA (%25):** ISO 14067, EN 15804, sistem sınırları ve gömülü karbon.
4. **Net-Sıfır Yönetişimi ve Raporlama (%20):** ISO 14068-1, SBTi, CSRD/ESRS E1 ve IFRS S2.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **Kapsam 1–2–3 Envanter Dosyası:** Faaliyet verisi, emisyon faktörü kaynakları ve belirsizlik hesabı.
- [ ] **ISO 14068-1 Karbon Nötr Yönetim Planı:** Azaltım öncelikli MACC (marjinal azaltım maliyeti) eğrisi ve takvim.
- [ ] **ISO 14067 Ürün Karbon Ayak İzi (PCF) Modeli:** `kgCO₂e/birim ürün` dağılımı ve sıcak nokta (*hotspot*) analizi.
- [ ] **I-REC / PPA ve Dengeleme Doğrulama Dosyası:** Sertifika seri numaraları ve çift sayım kontrol beyanı.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Sürdürülebilirlik / Enerji Analisti | GHG veri toplama, sayaç analizi ve ISO 14064 rapor desteği. |
| **Kıdemli (L5)** | Senior Decarbonization / EPD Engineer | ISO 14067/EN 15804 EPD hazırlığı, ISO 50001 projeleri ve azaltım modelleme. |
| **Kurmay (L6)** | Lead Net-Zero & ESG Architect | SBTi hedef belirleme, CSRD/ESRS E1 uyumu ve tedarik zinciri dönüşümü. |
| **Başmimar (L7+)** | Chief Sustainability Officer (CSO) | Kurumsal net-sıfır sermaye tahsisi, iklim riski ve yeşil finans stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. **ISO 14068-1** standardının önceki PAS 2060 yaklaşımına kıyasla emisyon azaltımı ve dengeleme (offset) önceliklendirmesinde getirdiği temel sıkılaşma nedir?
2. Bir şirketin elektriğini I-REC sertifikasıyla `%100` yenilenebilir göstermesi *location-based* Kapsam 2 emisyonunu neden sıfırlamaz?
3. `SBTi Corporate Net-Zero` standardına göre "karbon nötr" ile "net-sıfır (net zero)" kavramları arasındaki nicel fark nedir?
4. **ISO 14067** ürün karbon ayak izinde *beşikten kapıya (cradle-to-gate)* ile *beşikten mezara (cradle-to-grave)* sınırları arasındaki farkı bir yapı malzemesi örneğiyle açıklayınız.
5. AB **CSRD / ESRS E1** kapsamında bir sanayi kuruluşu için *çift önemlilik (double materiality)* ilkesi neyi gerektirir?

---

## Kaynakça

1. ISO (2023). *ISO 14068-1: Climate Change Management — Transition to Net Zero — Part 1: Carbon Neutrality*.
2. ISO (2018). *ISO 14064-1: Greenhouse Gases* & *ISO 14067: Carbon Footprint of Products*.
3. ISO (2018). *ISO 50001: Energy Management Systems — Requirements with Guidance for Use*.
4. Science Based Targets initiative (SBTi) (2024). *Corporate Net-Zero Standard v1.2*.
5. CEN (2019). *EN 15804+A2: Sustainability of Construction Works — Environmental Product Declarations*.
6. EFRAG / ISSB. *ESRS E1 (Climate Change)* & *IFRS S2 (Climate-related Disclosures)*.
