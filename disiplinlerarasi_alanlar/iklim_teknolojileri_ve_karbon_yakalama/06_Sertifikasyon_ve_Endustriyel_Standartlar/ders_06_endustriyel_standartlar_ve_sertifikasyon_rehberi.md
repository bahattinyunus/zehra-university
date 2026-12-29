[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 İklim Teknolojileri ve Karbon Yakalama: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *İklim Teknolojileri ve Karbon Yakalama · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir ton karbonun yakalandığını iddia etmek mühendislik değildir; onu bağımsız ölçüm, raporlama ve doğrulama (MRV) ile kalıcı olarak kanıtlamak mühendisliktir.”*

Bu modül, **İklim Teknolojileri ve Karbon Yakalama (CCUS / CDR)** alanında geliştirilen doğrudan hava yakalama (DAC), baca gazı karbon tutumu, biyokömür (biochar), mineralizasyon ve jeolojik depolama projelerinin küresel sera gazı envanteri, MRV (Monitoring, Reporting, Verification) doğrulaması ve gönüllü/zorunlu karbon piyasası standartlarıyla uyumunu kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Kurumsal & Proje GHG** | **ISO 14064-1 / -2 / -3** | ISO | Sera gazı envanteri (`-1`), azaltım/yakalama projeleri (`-2`) ve üçüncü taraf doğrulama (`-3`). |
| **Küresel Envanter Standardı** | **GHG Protocol (Scope 1, 2, 3)** | WRI / WBCSD | Doğrudan, enerji kaynaklı ve değer zinciri emisyon muhasebesinin temel çerçevesi. |
| **Gönüllü Karbon Kredisi** | **Verra VCS / Gold Standard / Puro.earth** | Verra / GS / Puro | Mühendislik karbon giderimi (CORC) ve emisyon azaltım kredilerinin tescili ve denetimi. |
| **Kalıcı CO₂ Depolama** | **ISO 27914 / ISO 27916** | ISO | Jeolojik formasyonlarda CO₂ depolama sahası karakterizasyonu, izleme ve sızıntı güvencesi. |
| **CO₂ Yakalama ve Boru Hattı** | **ISO 27913 / ISO 27919** | ISO | Karbon yakalama tesisleri performans testleri ve yüksek basınçlı/süperkritik CO₂ taşımacılığı. |
| **Sınırda Karbon & Düzenleme** | **AB CBAM (SKDM) / AB CRCF** | AB | Sınırda karbon düzenleme mekanizması raporlaması ve AB karbon giderimi sertifikasyon çerçevesi. |
| **Sürdürülebilirlik Raporlama** | **IFRS S2 / TCFD / SBTi** | ISSB / SBTi | İklim bağlantılı finansal risk açıklamaları ve bilime dayalı net-sıfır hedefleri. |
| **Yaşam Döngüsü Analizi** | **ISO 14040 / 14044 (LCA)** | ISO | Yakalama tesisinin enerji, malzeme ve yaşam döngüsü net karbon negatiflik değerlendirmesi. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Yüksek bütünlüklü (*high-integrity*) bir karbon yakalama ve giderim (CDR) kredisi beş temel kritere göre sertifikalandırılır:

1. **İlavelik (Additionality):** Projenin karbon kredisi geliri veya yasal zorunluluk olmaksızın gerçekleşemeyeceğinin finansal ve düzenleyici kanıtı.
2. **Net Negatiflik (Net Removal Formula):** Brüt yakalanan CO₂ miktarından; yakalama enerjisi, sorbent üretimi, sıkıştırma, taşıma ve enjeksiyon kaynaklı tüm yaşam döngüsü emisyonları çıkarılır (**`CO₂_net = CO₂_yakalanan - CO₂_enerji - CO₂_taşıma - CO₂_sızıntı`**).
3. **Kalıcılık (Permanence & Reversal Buffer):** Jeolojik depolama ve mineralizasyon projeleri `≥ 1000 yıl` kalıcılık sunarken, biyolojik depolamada geri salım riskine karşı kredi havuzuna tampon payı (**buffer pool**, tipik `%10–25`) ayrılır.
4. **Sızıntı İzleme ve Doğrulama (MMV — *Measurement, Monitoring, Verification*):** ISO 27914 uyarınca sismik görüntüleme, kuyu başı basınç sensörleri ve toprak/yeraltı suyu gaz örneklemesiyle yeraltı sızıntı oranı `< %0.01/yıl` seviyesinde tutulur.

---

## 3. Çözümlü Mühendislik Vakası: Doğrudan Hava Yakalama (DAC) Net Karbon Verimi ve Enerji Analizi

**Senaryo:** Yılda brüt $10\,000\text{ tCO}_2$ yakalayan modüler bir Doğrudan Hava Yakalama (DAC) tesisi ton CO₂ başına $1{,}80\text{ MWh}$ ısı ve $0{,}45\text{ MWh}$ elektrik tüketmektedir. Tesis ısısını karbon yoğunluğu $0{,}04\text{ tCO}_2/\text{MWh}$ olan jeotermal-destekli sistemden, elektriğini ise karbon yoğunluğu $0{,}42\text{ tCO}_2/\text{MWh}$ olan ulusal şebekeden sağlamaktadır. Sorbent yenileme, sıkıştırma, boru hattı taşımacılığı ve enjeksiyondan gelen sabit yaşam döngüsü emisyonu $0{,}09\text{ tCO}_2/\text{tCO}_2$ olarak belirlenmiştir. Net doğrulanmış karbon giderimini (**CORC**) ve temiz yenilenebilir elektriğe (`0.02 tCO₂/MWh`) geçişin etkisini hesaplayınız.

**Çözüm:**
1. **Şebeke elektriği senaryosunda ton başına yaşam döngüsü emisyonu:**
   - Isı kaynaklı: $1{,}80 \times 0{,}04 = 0{,}072\text{ tCO}_2/\text{tCO}_2$
   - Elektrik kaynaklı: $0{,}45 \times 0{,}42 = 0{,}189\text{ tCO}_2/\text{tCO}_2$
   - Malzeme/taşıma/enjeksiyon: $0{,}090\text{ tCO}_2/\text{tCO}_2$
   $$e_{\text{toplam}} = 0{,}072 + 0{,}189 + 0{,}090 = 0{,}351\text{ tCO}_2/\text{tCO}_2$$
   **Net yakalama verimliliği:** $1 - 0{,}351 = 0{,}649$ (**%64,9**).
   **Yıllık net sertifikalanabilir giderim:** $10\,000 \times 0{,}649 = 6\,490\text{ tCO}_2\text{/yıl}$.
2. **Yenilenebilir elektrik senaryosu (`0.02 tCO₂/MWh`):**
   - Elektrik kaynaklı: $0{,}45 \times 0{,}02 = 0{,}009\text{ tCO}_2/\text{tCO}_2$
   - Toplam emisyon: $0{,}072 + 0{,}009 + 0{,}090 = 0{,}171\text{ tCO}_2/\text{tCO}_2$
   **Net yakalama verimliliği:** **%82,9** (`8.290 tCO₂/yıl`).
   *Stratejik sonuç:* Sadece elektrik kaynağının karbonsuzlaştırılması, aynı sermaye yatırımıyla sertifikalanabilir yıllık karbon kredisini **`+1.800 tCO₂`** (**%27,7**) artırmaktadır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları (ISO 14064 Baş Doğrulayıcı / CDR Uzmanlığı):**
1. **GHG Muhasebesi ve LCA (%30):** ISO 14064-1/-2, GHG Protocol Scope 1–3 ve ISO 14040/14044.
2. **Yakalama ve Depolama Teknolojileri (%25):** DAC, amin yıkama, mineralizasyon, ISO 27913/27914 ve enerji dengesi.
3. **MRV ve Doğrulama İlkeleri (%25):** ISO 14064-3, belirsizlik analizi, baz senaryo ve sızıntı izleme.
4. **Karbon Piyasaları ve Düzenleme (%20):** Verra VCS, Puro.earth, AB CBAM, AB CRCF ve SBTi.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **ISO 14064-2 Proje Tasarım Dokümanı (PDD):** Sistem sınırı, ilavelik kanıtı ve baz senaryo hesabı.
- [ ] **Net Karbon Negatiflik LCA Modeli:** Enerji yoğunluğuna göre duyarlılık analizi ve başa baş karbon yoğunluğu.
- [ ] **MMV İzleme ve Kalibrasyon Planı:** Kuyu başı sensör yerleşimi, sismik izleme sıklığı ve sızıntı eşikleri.
- [ ] **CBAM / IFRS S2 Uyumlu Yönetici Özeti:** Ton başına seviyelendirilmiş maliyet (LCOC) ve kredi doğrulama takvimi.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Karbon Analisti / LCA Uzmanı | GHG envanteri, emisyon faktörü derleme ve ISO 14064 veri kontrolü. |
| **Kıdemli (L5)** | Senior CCUS / MRV Engineer | Tesis enerji-kütle dengesi, PDD yazımı ve akredite doğrulama yönetimi. |
| **Kurmay (L6)** | Lead Carbon Certification Architect | Metodoloji geliştirme, ISO 27914 depolama onayı ve CBAM stratejisi. |
| **Başmimar (L7+)** | Chief Climate / CDR Officer | Gigaton ölçekli CDR portföyü, karbon finansmanı ve politika liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. ISO 14064-1, 14064-2 ve 14064-3 standartlarının birbirini nasıl tamamladığını bir karbon yakalama tesisi üzerinden açıklayınız.
2. Yüksek enerji yoğunluğuna sahip bir DAC tesisi, fosil ağırlıklı şebekeye bağlandığında neden net karbon pozitif hâle gelebilir?
3. **Çift sayım (double counting)** riski gönüllü karbon piyasalarında nasıl oluşur ve `Corresponding Adjustment` (Karşılıklı Düzeltme) bunu nasıl engeller?
4. Jeolojik CO₂ depolamada `ISO 27914` kapsamında sahanın kapanışı sonrasında (post-closure) neden uzun dönemli izleme yükümlülüğü sürer?
5. AB CBAM (SKDM) raporlaması ile gönüllü karbon kredisi mahsuplaştırması arasındaki hukuki farkı belirtiniz.

---

## Kaynakça

1. ISO (2018–2019). *ISO 14064-1 / -2 / -3: Greenhouse Gases — Inventories, Projects and Validation/Verification*.
2. ISO (2017–2020). *ISO 27914: Geological Storage of CO₂* & *ISO 27913: Pipeline Transportation Systems*.
3. WRI / WBCSD. *The Greenhouse Gas Protocol: Corporate Accounting and Reporting Standard*.
4. European Union (2023 / 2024). *CBAM Regulation (EU) 2023/956* & *Carbon Removals Certification Framework (CRCF)*.
5. Puro.earth & Verra. *Puro Standard General Rules (CORCs)* & *VCS Standard v4.x*.
6. ISO (2006). *ISO 14040 / 14044: Environmental Management — Life Cycle Assessment*.
