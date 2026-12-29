[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Orman Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Orman Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Ormanı yalnızca kesilen odunla ölçen, suyun, toprağın, karbonun ve gelecek kuşakların hakkını hesaba katmamış demektir.” — **Sürdürülebilir Ormancılık İlkesi***

Bu modül, **Orman Mühendisliği** eğitimini sürdürülebilir orman yönetimi (FSC, PEFC), ulusal ormancılık mevzuatı (6831 sayılı Orman Kanunu), karbon sertifikasyonu (VCS/Verra, Gold Standard), havza/yangın yönetimi ve biyolojik çeşitlilik standartlarına dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Küresel iklim anlaşmaları, AB Ormansızlaşmayı Önleme Tüzüğü (EUDR) ve sorumlu odun tedariki beklentileri, orman mühendisliğinde bağımsız denetime ve coğrafi izlenebilirliğe dayalı sertifikasyonu zorunlu hâle getirmiştir.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Orman Mevzuatı** | **6831 Sayılı Orman Kanunu & 5531 Sayılı Kanun** | OGM / TBMM | Devlet ormanlarının korunması, amenajman planları, silvikültür ve serbest orman mühendisliği yetkisi. |
| **Orman Yönetimi Sertifikası** | **FSC (Forest Stewardship Council — FM & CoC)** | FSC | 10 ilke ve 70 kritere göre ekolojik, sosyal ve ekonomik açıdan sorumlu orman işletmeciliği. |
| **Ulusal/Küresel Eşdeğer Sistem** | **PEFC (Programme for the Endorsement of Forest Certification)** | PEFC | Yerel/ulusal sürdürülebilir orman yönetimi standartlarının küresel karşılıklı tanıma ağı. |
| **AB Ormansızlaşma Tüzüğü** | **EUDR (EU 2023/1115)** | Avrupa Komisyonu | AB pazarına giren odun ve türevlerinde 31 Aralık 2020 sonrası ormansızlaşmama ve poligon jeo-konum şartı. |
| **Orman Karbon Sertifikasyonu** | **VCS (Verra) / Gold Standard / ISO 14064-2** | Verra / GS / ISO | Ağaçlandırma (ARR), geliştirilmiş orman yönetimi (IFM) ve REDD+ projelerinde karbon kredisi doğrulama. |
| **Ekosistem & Yüksek Koruma Değeri** | **HCV (High Conservation Value) Rehberi** | HCV Network | Nadir türler, kritik su havzaları ve yerel halk için hayati orman alanlarının belirlenmesi. |
| **Yangın Risk & Kriz Yönetimi** | **EFFIS Standartları / ISO 22320 / NWCG** | AB / ISO / NWCG | Orman yangını davranış tahmini, meteorolojik yangın indeksi (FWI) ve olay komuta sistemi (ICS). |
| **CBS & Envanter Standartları** | **ISO 19115 / LiDAR Tabanlı Orman Envanteri** | ISO / OGM | Meşcere haritalaması, dikili ağaç serveti, artım ve biyokütle/karbon stok izlemesi. |
| **İş Güvenliği (Orman Hasadı)** | **ILO Ormancılık İş Sağlığı ve Güvenliği Kodu / ISO 45001** | ILO / ISO | Motorlu testere, sürütme/bölmeden çıkarma ve sarp arazide yüksek riskli iş güvenliği. |
| **Odun Dışı Ürün & İzlenebilirlik** | **ISO 22000 / Organik Toplama Sertifikası** | ISO / TOB | Reçine, defne, mantar, kekik ve kestane gibi odun dışı orman ürünlerinin sürdürülebilir hasadı. |

---

## 2. Sürdürülebilir Orman Yönetimi (FSC) ve Karbon Projesi Hazırlık Planı

1. **Orman Amenajmanı, Envanter ve Silvikültür (%30):** Örnekleme alanları, çap–boy eğrileri, göğüs yüzeyi (`G`), artım/eta hesabı, doğal gençleştirme ve bakım müdahaleleri.
2. **Ekoloji, Toprak ve Havza Yönetimi (%25):** Yüksek koruma değerli ormanlar (HCV), erozyon/sel kontrolü, riparian tampon şeritler ve biyolojik çeşitlilik izleme.
3. **Yangın, Zararlılar ve İSG (%25):** Yanıcı madde yönetimi, yangın emniyet şeritleri, entegre böcek mücadelesi (Ips/kabuk böcekleri) ve hasat İSG protokolleri.
4. **Karbon, EUDR ve Sertifikasyon Denetimi (%20):** Biyokütle/karbon stok hesabı, sızıntı (leakage) ve kalıcılık (permanence) değerlendirmesi, CoC izlenebilirlik ve denetim bulgusu (CAR) kapatma.

### Orman Karbon Kredisi Doğrulama Akışı (ISO 14064-2 / VCS)

```mermaid
flowchart LR
    A["Başlangıç Durumu (Baseline) & Sınır Tanımı"] --> B["Allokasyon & Ek İlavelilik (Additionality) Testi"]
    B --> C["Arazi / LiDAR Biyokütle & Karbon Ölçümü"]
    C --> D["Sızıntı & Yangın Risk Tamponu (Buffer Pool)"]
    D --> E["Bağımsız Doğrulama (VVB Audit)"]
    E --> F["Karbon Kredisi (VCU) Tescili"]
```

---

## 3. Çözümlü Mühendislik Vakası: Bir Kızılçam Meşceresinin Karbon Stok ve CO₂ Eşdeğeri Hesabı

**Senaryo:** 500 hektarlık homojen bir Kızılçam (*Pinus brutia*) ağaçlandırma sahasında sürdürülebilir orman yönetimi (FSC) ve gönüllü karbon projesi ön değerlendirmesi yapılacaktır. Örnekleme envanterinden elde edilen ortalama değerler:
- Gövde hacmi (kabuklu ticari odun): `V = 140 m³/ha`
- Temel odun yoğunluğu: `D = 0,52 ton/m³` (kuru ağırlık)
- Biyokütle genişleme faktörü (dal + yaprak): `BEF = 1,35`
- Kök/gövde oranı: `R = 0,24`
- Kuru biyokütlenin karbon oranı: `CF = 0,47`
- `CO₂ / C` moleküler kütle oranı: `44 / 12 = 3,667`

**Çözüm ve Karbon Muhasebesi (IPCC Tier 2 Yaklaşımı):**

1. **Hektar Başına Toprak Üstü Kuru Biyokütle (`AGB`):**
   - `AGB = V × D × BEF = 140 × 0,52 × 1,35 = 98,28 ton kuru madde/ha`
2. **Hektar Başına Toplam Biyokütle (Toprak Üstü + Toprak Altı Kök, `TB`):**
   - `TB = AGB × (1 + R) = 98,28 × 1,24 = 121,87 ton kuru madde/ha`
3. **Hektar Başına Depolanan Karbon (`C`) ve `CO₂` Eşdeğeri:**
   - `C = TB × CF = 121,87 × 0,47 = 57,28 ton C/ha`
   - `CO₂e = 57,28 × (44 / 12) = 210,0 ton CO₂e/ha`
4. **Toplam 500 Hektarlık Saha Stoku:**
   - `Toplam CO₂e = 500 ha × 210,0 ton CO₂e/ha = 105.000 ton CO₂e`
5. **Mühendislik ve Sertifikasyon Kararı:** Bu değer **brüt biyokütle stokunu** gösterir (toprak organik karbonu hariç). VCS/Gold Standard kapsamında satılabilir net kredi hesaplanırken *başlangıç senaryosu (baseline)* düşülmeli, yangın/böcek/hastalık kaynaklı kalıcılık riski için tipik olarak **%15–20 risk tamponu (buffer pool)** ayrılmalı ve saha içi orman envanteri bağımsız VVB denetimiyle doğrulanmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **Amenajman & CBS Meşcere Haritası:** Örnekleme envanteri, artım/eta hesabı ve yaş sınıfı dağılım tablosu.
- [ ] **FSC / PEFC Boşluk Analizi (Gap Analysis):** Örnek bir işletme birimi için uyum kontrol listesi ve düzeltici eylem planı.
- [ ] **Karbon Stok ve Risk Hesap Dosyası:** IPCC kılavuzlu belirsizlik aralıklı (`%95` güven sınırı) biyokütle/CO₂e modeli.
- [ ] **EUDR İzlenebilirlik & Yangın Risk Haritası:** Kesim parsel poligonları (GeoJSON), eğim/bakı/rüzgâr ve erişim yolları katmanı.

### Orman Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Orman İşletme Şefi / Envanter & CBS Müh. | Meşcere ölçümü, bakım/damga, yangın gözetleme ve saha İSG kontrolü. |
| **Kıdemli (L5)** | Kıdemli Amenajman / FSC Denetçisi / Havza Müh. | 10 yıllık amenajman planları, silvikültür reçetesi ve sertifikasyon denetimi. |
| **Kurmay (L6)** | Bölge / Karbon Proje Müdürü / Başdenetçi | EUDR tedarik zinciri, çok yıllık karbon kredisi ve mega havza restorasyonu. |
| **Başmimar (L7+)** | Ulusal Ormancılık Direktörü / İklim Danışmanı | Uluslararası orman-iklim politikası, biyoçeşitlilik ve sürdürülebilir biyoekonomi. |

---

## 5. Öz-Değerlendirme Soruları

1. FSC Orman Yönetimi (FM) sertifikası ile Gözetim Zinciri (CoC) sertifikası tedarik zincirinin hangi aşamalarını güvence altına alır?
2. AB Ormansızlaşmayı Önleme Tüzüğü (EUDR) kapsamında 4 hektardan büyük bir orman/tarım parseli için neden tek bir merkez koordinat yerine kapalı poligon (GeoJSON) zorunludur?
3. Bir orman karbon projesinde "ilavelilik (additionality)" ve "kalıcılık (permanence)" ölçütleri ne anlama gelir; doğal bir orman yangını bu kredileri nasıl etkiler?
4. IPCC biyokütle hesabında yalnızca gövde hacmi ve yoğunluğu kullanmak yerine neden BEF ve kök/gövde oranı (`R`) uygulanır?
5. Yüksek koruma değerli (HCV) bir orman bölgesinde endüstriyel odun üretimi planlanırken hangi koruma/tampon kısıtları uygulanmalıdır?

---

## Kaynakça

- **TBMM / OGM.** *6831 Sayılı Orman Kanunu* ve *5531 Sayılı Orman Mühendisliği, Orman Endüstri Mühendisliği ve Ağaç İşleri Endüstri Mühendisliği Hakkında Kanun*.
- **FSC (Forest Stewardship Council).** *FSC Principles and Criteria for Forest Stewardship (FSC-STD-01-001)*.
- **PEFC.** *PEFC Sustainable Forest Management Standard (ST 1003)*.
- **Avrupa Birliği.** *Regulation (EU) 2023/1115 on Deforestation-free Products (EUDR)*.
- **IPCC.** *2019 Refinement to the 2006 IPCC Guidelines for National Greenhouse Gas Inventories — Volume 4: AFOLU*.
- **ISO.** *ISO 14064-2: Greenhouse gases — Project level quantification, monitoring and reporting*.
