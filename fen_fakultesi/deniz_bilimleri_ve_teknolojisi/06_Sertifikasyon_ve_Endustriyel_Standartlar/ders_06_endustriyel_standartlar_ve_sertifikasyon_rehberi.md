[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Deniz Bilimleri ve Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Deniz Bilimleri ve Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Okyanusları haritalandırmak, korumak ve anlamak; gezegenin iklim dengesine ve insanlığın geleceğine tutulan en berrak aynadır.” — **Oşinografi ve Deniz Teknolojisi İlkesi***

Bu modül, **Deniz Bilimleri ve Teknolojisi** (Oşinografi, Hidrografi, Deniz Biyolojisi ve Deniz Teknolojileri) yetkinliklerini uluslararası hidrografi standartlarına (**IHO S-44**, **S-57/S-100**), deniz çevresi ve kirlilik sözleşmelerine (**MARPOL**, **UNCLOS**, **AB MSFD**), açık veri protokollerine (**NOAA**, **FAIR/CF Conventions**) ve bilimsel dalış/açık deniz İSG sertifikasyonlarına dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Deniz araştırmaları, açık deniz rüzgâr/petrol-gaz sahaları, denizaltı kabloları ve su ürünleri ekosistemleri; yüksek hassasiyetli konumlandırma, batimetrik doğruluk ve uluslararası deniz hukuku normlarına tabidir.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Hidrografik Ölçüm Doğruluğu** | **IHO S-44 (Edition 6.1)** | IHO | Çok ışınlı iskandil (MBES) ve tek ışınlı batimetrik ölçüm sınıfları (Exclusive, Special, Order 1a/1b, 2). |
| **Elektronik Seyir & Veri Formatı** | **IHO S-57 / S-100 (ENC / Bathymetry)** | IHO | Elektronik seyir haritaları (ENC) ve yeni nesil evrensel hidrografik veri değişim çerçevesi. |
| **Oşinografik Veri & Kalite** | **NOAA / World Ocean Database / CF-NetCDF** | NOAA / Unidata | Sıcaklık, tuzluluk, akıntı (ADCP) ve CTD profillerinde QC bayrakları ve iklim/model uyumlu veri formatı. |
| **Hidrografi Yetkinlik Sertifikası** | **FIG/IHO/ICA Category A & B** | IBSC | Uluslararası tanınırlıklı kıdemli hidrografi mühendisi (Cat A) ve saha uzmanı (Cat B) akreditasyonu. |
| **Deniz Kirliliği & Çevre Sözleşmesi** | **MARPOL 73/78 (Ek I–VI) / Ballast Water (BWM)** | IMO | Gemilerden kaynaklanan petrol, kimyasal, plastik, `SOx`/`NOx` ve balast suyu kirliliğinin önlenmesi. |
| **Deniz Stratejisi & ÇED** | **AB MSFD (2008/56/EC) / 2872 Sayılı Kanun** | AB / ÇŞİDB | İyi çevresel durum (GES) göstergeleri, deniz çayırları (*Posidonia*) ve deniz deşarjı izleme standartları. |
| **Biyoçeşitlilik & Açık Veri** | **FAIR / Darwin Core / OBIS** | TDWG / UNESCO-IOC | Denizel tür kayıtlarının küresel açık erişimli ve tekrarlanabilir biyoçeşitlilik veri paylaşımı. |
| **Açık Deniz / Araştırma Dalışı** | **ISO 24801 / AAUS / IMCA (Offshore Survey)** | ISO / AAUS / IMCA | Bilimsel/ticari dalış güvenliği ve açık deniz araştırma gemisi operasyon yeterlilikleri. |
| **Laboratuvar & Örnekleme** | **ISO/IEC 17025 / ISO 5667-9** | ISO / TÜRKAK | Deniz suyu numune alma, besin tuzları (N, P, Si), klorofil-a ve ağır metal analiz doğrulaması. |
| **Denizde Can Güvenliği** | **STCW (Temel Emniyet) / SOLAS** | IMO | Araştırma ve survey gemilerinde görev yapacak bilim insanları için zorunlu denizde güvenlik sertifikası. |

---

## 2. IHO S-44 (Edition 6.1) Batimetrik Doğruluk Sınıfları ve Hazırlık Planı

IHO S-44'te toplam yatay belirsizlik (`THU`) ve toplam düşey belirsizlik (`TVU`) %95 güven düzeyinde derinliğe (`d`) bağlı olarak tanımlanır: `TVU_max(d) = √(a² + (b × d)²)`.

| IHO Sınıfı | Maks. `THU` (%95) | `a` (m) | `b` | Tipik Kullanım Alanı |
| :--- | :---: | :---: | :---: | :--- |
| **Exclusive Order** | 1 m | 0,15 | 0,0075 | Kritik sığ limanlar ve minimum omurga altı açıklık (UKC) alanları |
| **Special Order** | 2 m | 0,25 | 0,0075 | Liman yaklaşımları, boğazlar ve hassas denizaltı yapıları |
| **Order 1a / 1b** | 5 m + %5 `d` | 0,50 | 0,013 | 100 m'den sığ kıyı suları ve ticari seyir rotaları |
| **Order 2** | 20 m + %10 `d` | 1,00 | 0,023 | 100 m'den derin açık deniz ve genel bilimsel haritalama |

### Örnek Sertifikasyon ve Sınav Hazırlık Planı
1. **Fiziksel ve Kimyasal Oşinografi (%30):** CTD ölçümleri, ses hızı profili (SVP), termoklin/haloklin, dalga-akıntı dinamiği (ADCP) ve deniz suyu kimyası (pH, çözünmüş oksijen, alkalinite).
2. **Hidrografi ve Deniz Jeofiziği (%25):** MBES/SSS/SBP akustik sistemleri, yalpa/kafa/dalış (roll-pitch-heave) ve gelgit düzeltmeleri, IHO S-44 `TVU/THU` hata bütçesi.
3. **Deniz Biyolojisi, Ekosistem ve Koruma (%25):** Bentik/pelajik örnekleme, IUCN/OBIS biyoçeşitlilik metrikleri, AB MSFD göstergeleri ve balıkçılık/su ürünleri sürdürülebilirliği.
4. **Deniz Hukuku, Veri Standartları ve Güvenlik (%20):** UNCLOS, MARPOL, CF-NetCDF/FAIR veri paketleme, STCW ve bilimsel dalış güvenliği.

---

## 3. Çözümlü Mühendislik Vakası: IHO S-44 Çok Işınlı Batimetri `TVU` Hesabı

**Senaryo:** Bir liman yaklaşım kanalında `d = 20,0 m` derinlikte çok ışınlı iskandil (MBES) ile batimetrik haritalama yapılmaktadır. Ölçüm sisteminin %95 güven düzeyindeki bileşen belirsizlikleri (hata bütçesi) birleştirildiğinde toplam sistem düşey belirsizliği `TVU_ölçülen = 0,24 m` olarak hesaplanmıştır. Bu kanalın **IHO S-44 Special Order** ve **Order 1a** sınıflarını karşılayıp karşılamadığı kontrol edilecektir.

**Çözüm ve IHO S-44 Doğrulaması:**

1. **Special Order Maksimum İzin Verilen `TVU` (`a = 0,25 m`, `b = 0,0075`):**
   - `TVU_max(Special) = √(0,25² + (0,0075 × 20,0)²) = √(0,0625 + 0,0225) = √0,0850 = 0,292 m`
2. **Exclusive Order Kontrolü (`a = 0,15 m`, `b = 0,0075`):**
   - `TVU_max(Exclusive) = √(0,15² + (0,0075 × 20,0)²) = √(0,0225 + 0,0225) = √0,0450 = 0,212 m`
3. **Karşılaştırma ve Karar:**
   - **Exclusive Order:** `0,240 m > 0,212 m` → **SAĞLAMIYOR**
   - **Special Order:** `0,240 m ≤ 0,292 m` → **SAĞLIYOR** (yaklaşık %17,8 güvenlik marjıyla)
   - **Order 1a:** Çok daha geniş toleransa sahip olduğundan (`√(0,50² + (0,013×20)²) = 0,564 m`) rahatlıkla **SAĞLIYOR**.
4. **Mühendislik Notu:** Ölçüm, **Special Order** şartını sağlar. Ancak ses hızı profilinin (SVP) zamansal/mekânsal değişimi özellikle dış ışınlarda (outer beams) `TVU` değerini hızla büyüteceğinden, saha çalışması sırasında her 4 saatte bir veya termoklin geçişlerinde SVP yenilenmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **IHO S-44 Uyumlu Batimetri Raporu:** MBES temizlenmiş yüzey (CUBE/GRID), `THU/TVU` hata bütçesi tablosu ve SVP kayıtları.
- [ ] **CF-NetCDF / Python Oşinografi Defteri:** CTD veya ADCP zaman serisi QC temizliği, TS diyagramı ve tekrarlanabilir görselleştirme.
- [ ] **Deniz Çevresi İzleme & ÇED Özeti:** Çözünmüş oksijen, besin tuzu, klorofil-a ve MARPOL/MSFD göstergeleriyle durum değerlendirmesi.
- [ ] **Açık Deniz / Dalış Operasyon Planı:** Risk değerlendirmesi, acil durum tahliyesi ve STCW/ISO 24801 uyumluluk listesi.

### Deniz Bilimleri ve Teknolojisi Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Hidrografi / Oşinografi / Deniz Araştırma Uzmanı | Saha CTD/MBES ölçümü, numune alma, QC işleme ve laboratuvar analizi. |
| **Kıdemli (L5)** | Senior Hydrographer / Marine Scientist | IHO S-44 proje onayı, deniz ÇED raporları, veri modelleme ve bilimsel yayın. |
| **Lider (L6)** | Offshore Survey Party Chief / Merkez Lideri | Araştırma seferi liderliği, açık deniz rüzgâr/kablo projeleri ve fon yönetimi. |
| **Üst Düzey (L7+)** | Baş Araştırmacı / Ulusal Program Direktörü | İklim-okyanus gözlem ağları, mavi ekonomi stratejisi ve uluslararası politika. |

---

## 5. Öz-Değerlendirme Soruları

1. IHO S-44 (Edition 6.1) kapsamında çok ışınlı iskandilde (MBES) yalnızca derinlik ölçüm cihazının hassasiyeti değil, neden ses hızı profili (SVP) ve GNSS/hareket sensörü hataları da `TVU` bütçesine dahil edilir?
2. IHO S-57 formatından S-100 evrensel veri modeline geçişin otonom gemiler ve yüksek çözünürlüklü batimetrik haritalar açısından önemi nedir?
3. Oşinografik veri paylaşımında FAIR ilkeleri ve CF-NetCDF standartları bilimsel tekrarlanabilirliği nasıl artırır?
4. IMO Balast Suyu Yönetimi Sözleşmesi (BWM) denizlerde hangi ekolojik tehdidi engellemeyi amaçlar?
5. Bir kıyı deşarjı izleme çalışmasında `d = 20 m` derinlikte termoklin varlığının çözünmüş oksijen ve atık su dağılımına etkisi nasıldır?

---

## Kaynakça

- **IHO (International Hydrographic Organization).** *S-44: IHO Standards for Hydrographic Surveys (Edition 6.1)* ve *S-100 Universal Hydrographic Data Model*.
- **IMO.** *MARPOL 73/78 Consolidated Edition* ve *International Convention for the Control and Management of Ships' Ballast Water and Sediments*.
- **NOAA / Unidata.** *World Ocean Database Standards* ve *CF (Climate and Forecast) Metadata Conventions*.
- **Avrupa Birliği.** *Marine Strategy Framework Directive (2008/56/EC)*.
- **ISO.** *ISO 5667-9: Guidance on sampling from marine waters*.
- **Talley, L. D. ve ark.** *Descriptive Physical Oceanography*. Academic Press.
