[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Havacılık ve Uzay Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Havacılık ve Uzay Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Uçmak, yerçekimini inkâr etmek değil; fiziğin yasalarını kusursuz bir hassasiyetle yönetmektir.” — **Orville Wright***

Bu modül, **Havacılık ve Uzay Mühendisliği** akademik birikimini atmosferik uçuş araçlarından yörünge platformlarına kadar uzanan küresel uçuşa elverişlilik, görev güvencesi, kalite yönetimi ve sistem emniyeti standartlarına dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Havacılık ve uzay projelerinde tek bir tasarım hatası geri döndürülemez kayıplara yol açabileceği için her gereksinim, izlenebilir doğrulama kanıtlarıyla (verification artifacts) bağımsız otoritelerin onayına sunulur.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Kalite Yönetim Sistemi** | **AS9100D / EN 9100** | IAQG / CEN | Havacılık, uzay ve savunma tedarik zincirinde risk tabanlı kalite, konfigürasyon ve sahte parça önleme. |
| **Sistem Emniyeti & Geliştirme** | **SAE ARP4754B / ARP4761A** | SAE International | Araç düzeyi gereksinim yönetimi, FHA, PSSA, SSA, FTA ve CCA emniyet değerlendirme süreçleri. |
| **Hava Aracı Yazılım Güvencesi** | **RTCA DO-178C / EUROCAE ED-12C** | RTCA / EUROCAE | DAL A–E tasarım güvence seviyelerine göre uçuş kritik yazılım geliştirme ve yapısal kapsama (MC/DC). |
| **Elektronik Donanım Güvencesi** | **RTCA DO-254 / EUROCAE ED-80** | RTCA / EUROCAE | ASIC, FPGA ve karmaşık aviyonik donanımların sertifikasyonu ve izlenebilir doğrulaması. |
| **Uzay Mühendisliği Standartları** | **ECSS Serisi (ECSS-E / ECSS-M / ECSS-Q)** | ESA / ECSS | Avrupa uzay görevlerinde sistem mühendisliği, ürün güvencesi, malzeme ve yazılım standartları. |
| **Uzay Görev Güvenilirliği** | **NASA-STD-8739 / NPR 7123.1** | NASA | Uzay sistem mühendisliği yaşam döngüsü (SRR, PDR, CDR, TRR, FRR) ve iş gücü sertifikasyonları. |
| **Tasarım & Üretim Organizasyonu** | **EASA Part 21 (DOA/POA) / SHGM SHT-21** | EASA / SHGM | Tip sertifikası (TC), ek tip sertifikası (STC) ve tasarım/üretim organizasyon onayı. |
| **Çevresel & EMI Dayanım** | **RTCA DO-160G / MIL-STD-810H / MIL-STD-461G** | RTCA / DoD | Sıcaklık, titreşim, şok, yıldırım, HIRF ve elektromanyetik uyumluluk yeterlilik testleri. |
| **İHA Operasyon & Hava Sahası** | **SHGM SHT-İHA / EASA U-Space / SORA** | SHGM / EASA | Spesifik kategori İHA risk analizi (GRC/ARC), SAIL seviyesi ve otonom uçuş onayları. |
| **Sistem Mühendisliği Sertifikası** | **INCOSE ASEP / CSEP** | INCOSE | Gereksinim, arayüz, doğrulama ve geçerleme (V&V) yetkinliğinin uluslararası belgelendirmesi. |

---

## 2. Tasarım Güvence Seviyeleri (DAL) ve V-Model Sertifikasyon Planı

ARP4761A kapsamında yürütülen İşlevsel Tehlike Değerlendirmesi (FHA), her bir işlevin başarısızlığının uçuş emniyetine etkisini sınıflandırarak DO-178C / DO-254 yazılım-donanım güvence seviyesini (DAL) belirler:

| Arıza Durumu Sınıfı | Olasılık Hedefi (Uçuş Saati Başına) | Gerekli DAL | Doğrulama Derinliği |
| :--- | :---: | :---: | :--- |
| **Felaket (Catastrophic)** | < 1×10⁻⁹ | **DAL A** | İfade, karar ve MC/DC kapsama + bağımsız inceleme |
| **Tehlikeli (Hazardous)** | < 1×10⁻⁷ | **DAL B** | İfade ve karar (Decision) kapsama + bağımsız doğrulama |
| **Büyük (Major)** | < 1×10⁻⁵ | **DAL C** | İfade (Statement) kapsama + gereksinim tabanlı test |
| **Küçük (Minor)** | < 1×10⁻³ | **DAL D** | Üst düzey gereksinim testleri ve temel yapılandırma kontrolü |
| **Etkisiz (No Safety Effect)** | Belirli kısıt yok | **DAL E** | Kurumsal kalite prosedürleri dışında sertifikasyon zorunluluğu yok |

### Örnek Sertifikasyon ve Sınav Hazırlık Ağırlıkları
1. **Aerodinamik, Uçuş Mekaniği ve Performans (%25):** Stabilite türevleri, uçuş zarfı, menzil (Breguet) ve yörünge mekaniği (Δv bütçeleri).
2. **Yapısal Bütünlük, Malzeme ve İtki (%25):** Kompozit yorulma, hasar toleransı, emniyet katsayısı (1,5) ve türbin/roket çevrim analizi.
3. **Aviyonik, GNC ve Veri Yolları (%25):** ARINC 429, MIL-STD-1553B, SpaceWire, yedekli sensör füzyonu ve kontrol kararlılığı.
4. **Sistem Emniyeti ve Otorite Süreçleri (%25):** ARP4754B/4761A, DO-178C/254, ECSS faz kapıları ve uçuş test emniyeti.

---

## 3. Çözümlü Mühendislik Vakası: İki Yedekli Uçuş Kontrol Bilgisayarı İçin FTA Hesabı

**Senaryo:** Bir insansız hava aracının otonom uçuş kontrol işlevi "Tehlikeli (Hazardous)" sınıfında tanımlanmış olup sistem düzeyi maksimum arıza olasılığı hedefi uçuş saati başına `P_hedef ≤ 1,0×10⁻⁷` olarak belirlenmiştir. İki bağımsız uçuş kontrol kanalı (A ve B) paralel mimaride çalışmaktadır; her bir kanalın tekil arıza oranı `λ_A = λ_B = 2,0×10⁻⁴ /saat` ve ortalama görev süresi `t = 1 saat`tir.

**Çözüm ve Emniyet Değerlendirmesi:**

1. **Tekil Kanal Arıza Olasılığı (1 saatlik görevde):**
   - `P_A = P_B = 1 − e^(−λ·t) ≈ λ·t = 2,0×10⁻⁴`
2. **Bağımsız Çift Kanal Arıza Olasılığı (VE Kapısı — AND Gate):**
   - `P_çift = P_A × P_B = (2,0×10⁻⁴)² = 4,0×10⁻⁸ /uçuş saati`
3. **Ortak Nedenli Arıza (Common Cause Failure — β Faktörü) Kontrolü:**
   - Gerçek sistemlerde aynı yazılım hatası veya güç hattı kesintisi her iki kanalı birden düşürebilir. Eğer ortak neden oranı `β = %1` (`0,01`) alınırsa:
   - `P_CCF = β × λ_A × t = 0,01 × 2,0×10⁻⁴ = 2,0×10⁻⁶ /uçuş saati`
   - `P_toplam = P_çift + P_CCF = 4,0×10⁻⁸ + 2,0×10⁻⁶ = 2,04×10⁻⁶ /uçuş saati`
4. **Mühendislik Kararı:** Bağımsız modelde hedef (`1,0×10⁻⁷`) sağlanıyormuş gibi görünse de `%1`'lik ortak nedenli arıza olasılığı `2,04×10⁻⁶` ile **hedefin 20 kat üzerine** çıkmaktadır. ARP4761A uyarınca bu mimari **tek başına onaylanamaz**; farklı işlemci/derleyici ile çeşitlilik (dissimilarity), bağımsız yedek güç dağıtımı ve izole veri yolları eklenerek ortak nedenli arıza (CCA) riski düşürülmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **PDR / CDR Tasarım Paketi:** Kütle, güç, bağ bütçesi (link budget), Δv ve aerodinamik/termal marj tabloları.
- [ ] **6-DoF Simülasyon ve Kontrol Modeli:** Sensör gürültüsü, bozucu rüzgâr/tork etkisi ve Monte Carlo kararlılık sonuçları.
- [ ] **Emniyet Değerlendirme Dosyası:** Örnek FHA/PSSA tablosu, FTA diyagramı ve gereksinim–test izlenebilirlik matrisi.
- [ ] **Uçuş veya Çevresel Test Planı:** ECSS/DO-160G referanslı kabul test prosedürü (ATP) ve risk matrisi.

### Havacılık ve Uzay Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Aerodinamik / GNC / Yapısal / Uçuş Test Müh. | Alt sistem analizi, test verisi işleme, ECSS/DO dokümantasyon desteği. |
| **Kıdemli (L5)** | Senior Systems / Certification Engineer | PDR/CDR teknik liderliği, DAL doğrulama paketi ve tedarikçi denetimi. |
| **Kurmay (L6)** | Chief Systems Architect / CVE (Compliance Verification Engineer) | Araç düzeyi kütle/güç/emniyet bütçeleri ve otorite imza yetkisi. |
| **Başmimar (L7+)** | Program Technical Fellow / Başmühendis | Yeni nesil uçak, uydu takımyıldızı veya fırlatıcı platform mimarisi. |

---

## 5. Öz-Değerlendirme Soruları

1. SAE ARP4754B ile RTCA DO-178C arasındaki sorumluluk sınırı nedir? Hangi belge "hangi tasarım güvence seviyesinin (DAL)" kullanılacağını belirler?
2. DAL A seviyesinde zorunlu olan MC/DC (Modified Condition/Decision Coverage) test kapsaması, basit karar (Decision) kapsamasından hangi hatayı yakalama gücüyle ayrılır?
3. Bir uydu projesinde ECSS-E (Mühendislik) ile ECSS-Q (Ürün Güvencesi) standartları arasındaki ilişkiyi radyasyon dayanımı ve malzeme seçimi üzerinden açıklayınız.
4. Çözümlü örnekte görüldüğü üzere, neden yalnızca üçüncü bir özdeş kanal (Triple Modular Redundancy) eklemek ortak nedenli yazılım hatasını tek başına çözmez?
5. Sivil bir İHA projesinde SHGM SHT-İHA veya EASA SORA değerlendirmesinde yer risk sınıfı (GRC) ile hava risk sınıfı (ARC) nasıl azaltılır?

---

## Kaynakça

- **SAE International.** *ARP4754B: Guidelines for Development of Civil Aircraft and Systems* ve *ARP4761A: Guidelines for Conducting the Safety Assessment Process*.
- **RTCA / EUROCAE.** *DO-178C / ED-12C* (Yazılım), *DO-254 / ED-80* (Donanım) ve *DO-160G* (Çevresel Koşullar).
- **IAQG.** *AS9100D: Quality Management Systems — Requirements for Aviation, Space and Defense Organizations*.
- **ECSS (European Cooperation for Space Standardization).** *ECSS-E-ST-10C (System Engineering)* ve *ECSS-Q-ST-30C (Dependability)*.
- **EASA.** *Easy Access Rules for Initial Airworthiness (Part 21)* ve *SORA (Specific Operations Risk Assessment)*.
- **SHGM.** *SHT-21* ve *SHT-İHA Talimatları*.
