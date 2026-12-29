[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Kontrol ve Otomasyon Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Kontrol ve Otomasyon Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Geri besleme, belirsizliğe karşı düzenin ve güvenilirliğin en yalın mühendislik yasasıdır.” — **Kontrol Teorisi İlkesi***

Bu modül, **Kontrol ve Otomasyon Mühendisliği** bilgi birikimini endüstriyel otomasyon, fonksiyonel güvenlik (SIL), PLC yazılım mimarisi, robotik emniyeti ve OT (Operasyonel Teknoloji) siber güvenliği alanlarındaki küresel standartlara ve sertifikasyonlara dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Modern üretim hatları, enerji santralleri ve otonom makinelerde kontrol sistemlerinin yalnızca kararlı ve hızlı olması yetmez; arıza durumunda güvenli konuma geçebilmesi ve siber saldırılara karşı dayanıklı olması gerekir.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Fonksiyonel Güvenlik (Ana)** | **IEC 61508 (SIL 1–4)** | IEC | Elektrik, elektronik ve programlanabilir elektronik güvenlik ilişkili sistemlerin yaşam döngüsü ve bütünlüğü. |
| **Proses Güvenliği (SIS)** | **IEC 61511** | IEC | Kimya, petrol-gaz ve enerji tesislerinde güvenlik enstrümanlı sistemler (SIS) ve güvenlik katmanı tasarımı. |
| **Makine Emniyeti** | **ISO 13849-1 (PL a–e) / IEC 62061** | ISO / IEC | Makinelerin kontrol sistemlerinde güvenlik ilişkili parçaların performans seviyesi (PL) tasarımı. |
| **PLC Programlama Dilleri** | **IEC 61131-3** | IEC | ST, LD, FBD, SFC ve IL dilleriyle taşınabilir, tip güvenli endüstriyel otomasyon yazılım mimarisi. |
| **OT / ICS Siber Güvenliği** | **IEC 62443 Serisi** | IEC / ISA | Endüstriyel kontrol ağlarında bölge-kanal (zone & conduit) izolasyonu ve güvenlik seviyeleri (SL 1–4). |
| **Endüstriyel Robot Emniyeti** | **ISO 10218-1/2 & ISO/TS 15066** | ISO | Robot hücreleri, acil durdurma kategorileri ve işbirlikçi robot (cobot) kuvvet/basınç limitleri. |
| **SCADA / Kurumsal Entegrasyon** | **ISA-95 / OPC UA (IEC 62541)** | ISA / OPC Foundation | ERP–MES–SCADA dikey entegrasyonu ve güvenli platformlar arası endüstriyel haberleşme. |
| **Alarm Yönetimi** | **ISA-18.2 / IEC 62682** | ISA / IEC | Operatör alarm taşmalarını önleme, rasyonelleştirme ve kritik müdahale süresi optimizasyonu. |
| **Uzmanlık Sertifikaları** | **TÜV FS Engineer / ISA CAP** | TÜV Rheinland / ISA | Fonksiyonel güvenlik mühendisliği ve sertifikalı otomasyon profesyonelliği (CAP) yetkinliği. |
| **EMC / Saha Tesisat** | **IEC 61000-6 / IEC 60204-1** | IEC | Endüstriyel ortam elektromanyetik uyumluluğu ve makine elektrik donanım güvenliği. |

---

## 2. Fonksiyonel Güvenlik (SIL) ve Sertifikasyon Yol Haritası

IEC 61508 ve IEC 61511'de talep anında çalışma modundaki (low-demand mode) güvenlik işlevleri, Ortalama Talep Üzerine Arıza Olasılığı (`PFD_avg`) ve Risk Azaltım Faktörü (`RRF`) ile sınıflandırılır:

| SIL Seviyesi | `PFD_avg` Aralığı | Risk Azaltım Faktörü (`RRF = 1 / PFD_avg`) | Tipik Endüstriyel Uygulama |
| :--- | :---: | :---: | :--- |
| **SIL 1** | 10⁻² ile < 10⁻¹ | 10 – 100 | Düşük sonuçlu proses uyarı ve ikincil kesme |
| **SIL 2** | 10⁻³ ile < 10⁻² | 100 – 1.000 | Standart kimyasal reaktör, fırın ve konveyör güvenliği |
| **SIL 3** | 10⁻⁴ ile < 10⁻³ | 1.000 – 10.000 | Yüksek basınç/sıcaklık acil kapatma (ESD), ağır makine güvenliği |
| **SIL 4** | 10⁻⁵ ile < 10⁻⁴ | 10.000 – 100.000 | Demiryolu sinyalizasyonu ve nükleer/çok yüksek riskli sistemler |

### Örnek Sertifikasyon ve Sınav Hazırlık Planı
1. **Klasik ve Modern Kontrol Teorisi (%30):** PID ayarlama (Ziegler-Nichols, IMC), kararlılık marjları (Bode/Nyquist), durum uzayı, LQR ve MPC temelleri.
2. **Endüstriyel Otomasyon ve Haberleşme (%25):** IEC 61131-3 yapısal programlama (ST/FBD), PROFINET/EtherCAT/Modbus-TCP, OPC UA bilgi modelleri ve hareket kontrolü.
3. **Fonksiyonel Güvenlik ve Emniyet Döngüleri (%25):** IEC 61508/61511, LOPA analizi, 1oo1/1oo2/2oo3 oylama mimarileri, `PFD_avg` ve periyodik kanıt testi (proof test).
4. **OT Güvenliği ve Devreye Alma (%20):** IEC 62443 bölgeleme, FAT/SAT kabul test protokolleri ve alarm yönetimi.

---

## 3. Çözümlü Mühendislik Vakası: `1oo1` ve `1oo2` Güvenlik Döngüsü (SIF) `PFD_avg` Hesabı

**Senaryo:** Bir basınçlı tankta aşırı basınç koruması sağlayan güvenlik enstrümanlı işlev (SIF) için hedef **SIL 2** (`10⁻³ ≤ PFD_avg < 10⁻²`) olarak belirlenmiştir. Alt sistem tehlikeli tespit edilmemiş arıza oranları (`λ_DU`) şöyledir:
- Basınç sensörü (tek): `λ_DU,S = 4,0×10⁻⁷ /saat`
- Güvenlik PLC'si: `λ_DU,L = 2,0×10⁻⁷ /saat`
- Acil kesme vanası (tek): `λ_DU,V = 1,2×10⁻⁶ /saat`
- Yıllık kanıt testi aralığı: `T_I = 8760 saat` (1 yıl).

**Çözüm ve IEC 61508 Değerlendirmesi:**

1. **Tekli Mimari (`1oo1`) İçin `PFD_avg ≈ λ_DU × T_I / 2`:**
   - Sensör: `PFD_S = 4,0×10⁻⁷ × 8760 / 2 = 1,75×10⁻³`
   - Güvenlik PLC: `PFD_L = 2,0×10⁻⁷ × 8760 / 2 = 0,88×10⁻³`
   - Vana: `PFD_V = 1,2×10⁻⁶ × 8760 / 2 = 5,26×10⁻³`
   - **Toplam (`1oo1`):** `PFD_toplam = 1,75 + 0,88 + 5,26 = 7,89×10⁻³` (`RRF ≈ 127`) → Teknik olarak SIL 2 alt sınırında yer alsa da yüksek vana payı nedeniyle **marj çok dardır** (ayrıca donanım arıza toleransı HFT kuralları kontrol edilmelidir).
2. **Çift Vanalı (`1oo2`) Mimaride İyileştirme (`β = %5` ortak neden faktörü):**
   - `PFD_V(1oo2) ≈ (1/3) × ((1 − β) × λ_DU,V × T_I)² + (β × λ_DU,V × T_I) / 2`
   - Bağımsız terim: `(1/3) × (0,95 × 1,2×10⁻⁶ × 8760)² = (1/3) × (0,00999)² = 3,32×10⁻⁵`
   - Ortak neden terimi: `(0,05 × 1,2×10⁻⁶ × 8760) / 2 = 2,63×10⁻⁴`
   - `PFD_V(1oo2) = 0,033×10⁻³ + 0,263×10⁻³ = 0,296×10⁻³`
3. **Yeni Toplam:** `PFD_toplam = 1,75 + 0,88 + 0,296 = 2,93×10⁻³` (`RRF ≈ 341`).
4. **Mühendislik Kararı:** Son eleman vananın `1oo2` yapılması toplam arıza olasılığını **%63 düşürerek** güvenli ve sağlam bir **SIL 2** marjı sağlamıştır. Ek olarak ortak nedenli arıza (`β`) etkisinin baskınlığı, farklı marka/tip vana seçimi ve kısmi strok testi (PST) uygulamasının önemini gösterir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **IEC 61131-3 Modüler Kontrol Projesi:** ST/FBD ile durum makinesi, PID kontrol bloğu, alarm yönetimi ve simülasyon testi.
- [ ] **SIL/PL Hesap ve LOPA Raporu:** Bir proses senaryosu için risk grafiği, `PFD_avg` hesabı ve kanıt test (proof test) planı.
- [ ] **OPC UA & SCADA Prototipi:** Role-based access control (RBAC) yapılandırılmış güvenli telemetri ve IEC 62443 ağ segmentasyon şeması.
- [ ] **FAT / SAT Test Paketi:** Saha kabul test prosedürü, giriş/çıkış (I/O) listesi ve neden–sonuç (Cause & Effect) matrisi.

### Kontrol ve Otomasyon Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Otomasyon / PLC / Enstrümantasyon Müh. | I/O doğrulama, PLC/SCADA devreye alma, PID ayarı ve saha testleri. |
| **Kıdemli (L5)** | Senior Control / Functional Safety Engineer | SIL/PL mimarisi, kontrol algoritması tasarımı ve FAT/SAT liderliği. |
| **Kurmay (L6)** | OT Architecture Lead / Başotomasyon Müh. | IEC 62443 siber güvenlik, ISA-95/MES entegrasyonu ve çok hatlı standartlar. |
| **Başmimar (L7+)** | Principal Automation Architect / Teknik Direktör | Otonom fabrika, dijital ikiz ve kurumsal güvenlik yönetişim stratejisi. |

---

## 5. Öz-Değerlendirme Soruları

1. Bir üretim hattında `1oo2` (emniyet öncelikli) mimari ile `2oo2` (süreklilik/kullanılabilirlik öncelikli) mimari arasındaki güvenlik ve yanlış duruş (spurious trip) ödünleşimini açıklayınız.
2. IEC 61508/61511 kapsamında periyodik kanıt testi (proof test) aralığı iki katına çıkarılırsa `1oo1` ve `1oo2` mimarilerde `PFD_avg` yaklaşık hangi katsayılarla değişir?
3. ISO 10218 ve ISO/TS 15066 uyarınca bir cobot (işbirlikçi robot) uygulamasında risk değerlendirmesi yapılmadan "güvenli hız" beyanı neden kabul edilmez?
4. IEC 62443 standardındaki Bölge (Zone) ve Kanal (Conduit) kavramlarını bir fabrika PLC–SCADA–Kurumsal ERP ağı üzerinde örnekleyiniz.
5. ISA-18.2 alarm yönetim standardına göre "alarm taşması (alarm flood)" nasıl tanımlanır ve hangi tasarım yöntemleriyle azaltılır?

---

## Kaynakça

- **IEC.** *IEC 61508* (Fonksiyonel Güvenlik), *IEC 61511* (Proses Güvenliği), *IEC 61131-3* (PLC Dilleri) ve *IEC 62443* (OT Siber Güvenlik).
- **ISO.** *ISO 13849-1* (Makine Emniyeti PL), *ISO 10218-1/2* ve *ISO/TS 15066* (Robotik Emniyeti).
- **ISA.** *ISA-95 (Kurumsal–Kontrol Entegrasyonu)* ve *ISA-18.2 (Alarm Yönetimi)*.
- **OPC Foundation.** *OPC Unified Architecture (IEC 62541) Specification*.
- **Goble, W. M.** *Control Systems Safety Evaluation and Reliability*. ISA Press.
