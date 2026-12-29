[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Siber-Fiziksel Sistemler: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Siber-Fiziksel Sistemler · Kademe 06 Ders ve Uygulama Modülü*

> *“Siber-fiziksel sistemlerde tek bir paket gecikmesi veya siber ihlal, ekrandaki bir hataya değil; fiziksel dünyada enerji, kütle ve insan güvenliği kaybına dönüşür.”*

Bu modül, **Siber-Fiziksel Sistemler (CPS)** — endüstriyel otomasyon, otonom araçlar, robotik hücreler, kritik altyapı kontrol döngüleri ve Endüstri 4.0/5.0 fabrikaları — için **fonksiyonel emniyet (Safety)** ve **endüstriyel siber güvenliği (Security)** bütünleşik olarak ele alan küresel standartları ve sertifikasyon süreçlerini kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **OT Siber Güvenliği** | **IEC 62443 Serisi** | IEC / ISA | Endüstriyel otomasyon ve kontrol sistemleri (IACS) için **SL 1–4** güvenlik seviyesi, bölge ve kanal mimarisi. |
| **Fonksiyonel Emniyet (Genel)** | **IEC 61508** | IEC | Elektrik/elektronik/programlanabilir güvenlik sistemlerinde **SIL 1–4** bütünlük seviyesi ve PFH/PFD hesabı. |
| **Otomotiv Emniyeti & Güvenlik** | **ISO 26262 / ISO/SAE 21434** | ISO / SAE | Araç içi CPS'lerde `ASIL A–D` fonksiyonel emniyet ve otomotiv siber güvenlik mühendisliği (`CSMS`). |
| **Endüstriyel Makine & Robotik** | **ISO 13849-1 / ISO 10218** | ISO | Makine kontrol sistemlerinde `PL a–e` performans seviyesi ve işbirlikçi robot (cobot) güvenlik limitleri. |
| **Deterministik Ağ (TSN)** | **IEEE 802.1Qbv / 802.1AS-Rev** | IEEE | Zaman Duyarlı Ağ (*Time-Sensitive Networking*) ile gerçek zamanlı kontrol döngülerinde `< 1 ms` jitter garantisi. |
| **Endüstriyel Birlikte Çalışabilirlik** | **OPC UA (IEC 62541) / Asset Admin Shell** | OPC / IDTA | Güvenli, semantik makineden-makineye haberleşme ve Endüstri 4.0 dijital ikiz veri modeli. |
| **Kurumsal OT Yönetimi** | **NIST SP 800-82 Rev. 3** | NIST | SCADA, DCS ve PLC ortamlarının BT ağlarından yalıtımı, yama yönetimi ve olay müdahalesi. |
| **Mesleki Sertifikasyon** | **ISA/IEC 62443 Cybersecurity / TÜV FSE** | ISA / TÜV | Endüstriyel siber güvenlik uzmanı ve fonksiyonel emniyet mühendisi uluslararası sertifikaları. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Güvenilir bir siber-fiziksel sistem tasarımı **Emniyet × Güvenlik × Zamanlama** üçgeninde doğrulanır:

1. **SIL Bütünlük Seviyeleri (IEC 61508):** Sürekli veya yüksek talep modunda tehlikeli saatlik arıza olasılığı (**PFH**):
   - `SIL 1`: `10⁻⁶ ≤ PFH < 10⁻⁵ / saat`
   - `SIL 2`: `10⁻⁷ ≤ PFH < 10⁻⁶ / saat`
   - `SIL 3`: `10⁻⁸ ≤ PFH < 10⁻⁷ / saat` (tipik kritik robot/kimya/demiryolu eşiği)
   - `SIL 4`: `10⁻⁹ ≤ PFH < 10⁻⁸ / saat`
2. **IEC 62443 Güvenlik Seviyeleri (SL 1–4):** Kasıtlı siber saldırı kapasitesine göre: `SL 1` (tesadüfi ihlal), `SL 2` (düşük kaynaklı basit saldırı), `SL 3` (IACS bilgisine sahip orta kaynaklı saldırı), `SL 4` (ileri düzey devlet destekli saldırı). Ağlar **Purdue Modeli** ve **Zone & Conduit** (Bölge ve Kanal) kurallarıyla ayrıştırılır.
3. **Kapalı Döngü Gerçek Zamanlılık (IEEE 802.1 TSN):** Kontrol kararlılığını korumak için ağ gecikmesi ve titreşimi (jitter) örnekleme periyodunun küçük bir kesrinde (`tipik < %5–10`) deterministik biçimde sınırlandırılır; donanım zaman damgalama (`802.1AS`) kullanılır.
4. **Sertleştirilmiş Güvenli Önyükleme ve OTA:** Sahadaki PLC/edge kontrolcülerinde **TPM 2.0** tabanlı *Secure Boot*, kriptografik olarak imzalı ürün yazılımı (firmware) güncellemeleri ve **SBOM (SPDX/CycloneDX)** zorunludur.

---

## 3. Çözümlü Mühendislik Vakası: `1oo2` Yedekli Kontrolcüyle SIL 3 Doğrulaması ve Zone/Conduit Tasarımı

**Senaryo:** Yüksek basınçlı bir kimyasal reaktörde acil kapatma vanasını süren emniyet kontrol kanalı için tek bir akıllı sensör/PLC kanalının tehlikeli tespit edilemeyen arıza oranı $\lambda_{DU} = 8{,}0 \times 10^{-7}\text{ /saat}$ olarak verilmiştir. Sistem **yüksek talep (sürekli)** modunda çalışmaktadır.
1. Tek kanallı (`1oo1`) mimarinin `IEC 61508` **SIL** seviyesini bulunuz.
2. İki özdeş bağımsız kanalın **`1oo2` (one-out-of-two)** yedekli bağlanması ve ortak nedenli arıza faktörünün $\beta = 0{,}05$ (`%5`) olması durumunda yaklaşık saatlik tehlikeli arıza olasılığını (`PFH`) ve ulaşılan **SIL** seviyesini hesaplayınız (periyodik test aralığı $T_1 = 8760\text{ saat / 1 yıl}$).

**Çözüm:**
1. **Tek kanallı (`1oo1`) durum:**
   $$\text{PFH}_{1oo1} = \lambda_{DU} = 8{,}0 \times 10^{-7}\text{ /saat}$$
   Bu değer `10⁻⁷ ≤ PFH < 10⁻⁶` aralığındadır → **SIL 2** (`SIL 3` için yetersizdir).
2. **`1oo2` yedekli mimari (basitleştirilmiş IEC 61508-6 formülü):**
   $$\text{PFH}_{1oo2} \approx (1 - \beta)^2 \cdot \lambda_{DU}^2 \cdot T_1 + \beta \cdot \lambda_{DU}$$
   - Bağımsız çift arıza terimi:
     $$(0{,}95)^2 \times (8{,}0 \times 10^{-7})^2 \times 8760 = 0{,}9025 \times 6{,}4 \times 10^{-13} \times 8760 \approx 5{,}06 \times 10^{-9}\text{ /saat}$$
   - Ortak nedenli arıza (**CCF**) terimi:
     $$0{,}05 \times 8{,}0 \times 10^{-7} = 4{,}0 \times 10^{-8}\text{ /saat}$$
   $$\text{PFH}_{1oo2} \approx 5{,}06 \times 10^{-9} + 4{,}0 \times 10^{-8} = 4{,}51 \times 10^{-8}\text{ /saat}$$
   *Sonuç:* `4.51 × 10⁻⁸ /saat`, **`10⁻⁸ ≤ PFH < 10⁻⁷`** aralığında olduğundan sistem **SIL 3** seviyesine **yükselmiştir**.
   *Mühendislik uyarısı:* Toplam riskin **`%88,7`'si ortak nedenli arızadan (`β·λ_DU`)** gelmektedir; donanım çeşitliliği, fiziksel ayrıştırma ve **IEC 62443 SL 3** siber yalıtım (aynı ağ üzerinden iki kanalın birden bozulmasını engelleme) uygulanmazsa `SIL 3` kağıt üzerinde kalır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **IEC 62443 ve OT Siber Güvenliği (%30):** Bölge/kanal modeli, Purdue katmanları, DMZ, SL 1–4 ve olay müdahalesi.
2. **IEC 61508 / ISO 26262 Fonksiyonel Emniyet (%30):** HARA, FMEDA, SIL/ASIL, `1oo2/2oo3`, CCF (`β`) ve PFH/PFD.
3. **Gerçek Zamanlı Ağlar ve Protokoller (%20):** IEEE 802.1 TSN, OPC UA PubSub, EtherCAT/PROFINET ve zaman senkronizasyonu.
4. **Siber-Fiziksel Entegrasyon ve Güvenli Yaşam Döngüsü (%20):** Secure Boot, SBOM, donanım-döngüde (HIL) test ve tehdit modelleme.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **IEC 62443 Zone & Conduit Şeması:** BT/DMZ/OT segmentasyonu, güvenlik duvarı kuralları ve tek yönlü ağ geçidi (*data diode*).
- [ ] **SIL / ASIL Hesap Dosyası:** `1oo1`, `1oo2` ve `2oo3` mimarileri için `PFH`, `SFF` ve `β` duyarlılık analizi.
- [ ] **HIL / TSN Gecikme Test Raporu:** Yük altında kapalı döngü uçtan uca gecikme ve `jitter` histogramı.
- [ ] **Güvenli Yazılım & SBOM Listesi:** CycloneDX çıktısı, CVE değerlendirmesi ve imzalı OTA güncelleme akışı.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | OT Güvenlik / Otomasyon Mühendisi | PLC/SCADA envanteri, ağ segmentasyonu ve OPC UA entegrasyonu. |
| **Kıdemli (L5)** | Senior CPS Security / Safety Engineer | IEC 62443 risk değerlendirmesi, IEC 61508 SIL doğrulaması ve HIL testi. |
| **Kurmay (L6)** | Lead Industrial Cyber-Safety Architect | Tesis geneli güvenlik-emniyet birleşik mimarisi ve ISO 21434/TSN liderliği. |
| **Başmimar (L7+)** | Principal CPS Architect / CISO-OT | Otonom fabrika ve kritik altyapı siber dayanıklılık stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. **Fonksiyonel Emniyet (Safety)** ile **Siber Güvenlik (Security)** arasındaki ilişkiyi *"siber güvenlik olmadan emniyet sağlanamaz"* ilkesi üzerinden açıklayınız.
2. Yukarıdaki `1oo2` örneğinde **ortak nedenli arıza faktörü (`β`)** neden yedeklilikle elde edilen kazancın en büyük darboğazı hâline gelir?
3. **Purdue Modeli** içinde Kurumsal BT (Seviye 4–5) ile Saha OT Kontrol ağı (Seviye 1–2) arasında doğrudan RDP/SMB bağlantısına neden kesinlikle izin verilmez?
4. **IEEE 802.1Qbv** (Time-Aware Shaper) standart Ethernet'e kıyasla deterministik gerçek zamanlı kontrol mesajlarını nasıl korur?
5. Bir acil durdurma hattında **2oo3 (two-out-of-three)** oylama mimarisi, `1oo2` mimarisine kıyasla **emniyet** ve **üretim sürekliliği (sahte açma önleme)** açısından ne avantaj sağlar?

---

## Kaynakça

1. IEC (2018–2024). *IEC 62443 Series: Security for Industrial Automation and Control Systems*.
2. IEC (2010). *IEC 61508 Series: Functional Safety of Electrical/Electronic/Programmable Electronic Safety-Related Systems*.
3. ISO / SAE (2018 / 2021). *ISO 26262 (Road Vehicles — Functional Safety)* & *ISO/SAE 21434 (Cybersecurity Engineering)*.
4. NIST (2023). *NIST SP 800-82 Rev. 3: Guide to Operational Technology (OT) Security*.
5. IEEE. *IEEE 802.1Qbv / 802.1AS-Rev: Time-Sensitive Networking (TSN) Standards*.
6. IEC (2020). *IEC 62541: OPC Unified Architecture (OPC UA)*.
