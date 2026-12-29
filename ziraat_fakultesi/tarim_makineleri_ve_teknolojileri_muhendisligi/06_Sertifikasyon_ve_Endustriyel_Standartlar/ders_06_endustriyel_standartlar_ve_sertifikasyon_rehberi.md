[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Tarım Makineleri ve Teknolojileri Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Tarım Makineleri ve Teknolojileri Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu rehber, **Tarım Makineleri ve Teknolojileri Mühendisliği** eğitimini; traktör ve iş makineleri tip onayı, operatör güvenliği, ISOBUS hassas tarım haberleşmesi, akıllı otonomi ve uluslararası test laboratuvarı akreditasyonlarına dönüştüren teknik sertifikasyon kılavuzudur.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

Tarım makineleri sanayisinde üretilen ekipmanların Avrupa Birliği ve küresel pazarlarda satılabilmesi; zorunlu regülasyonlar, güvenlik testleri ve birlikte çalışabilirlik standartlarının eksiksiz sağlanmasına bağlıdır.

| Kategori | Standart / Sertifikasyon | Yetkili Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Traktör Tip Onayı** | **AB 167/2013 (Mother Regulation)** | AB Komisyonu / TSE | Tarım ve orman araçlarının frenleme, gürültü, emisyon (Stage V), aydınlatma ve yapısal güvenlik tip onay çerçevesidir. |
| **Makine Emniyeti** | **CE İşareti / AB 2023/1230 (Makine Yönetmeliği)** | AB / Sanayi ve Teknoloji Bak. | Kuyruk mili (PTO) muhafazaları, ezilme/kapılma risk analizleri (ISO 12100) ve teknik dosya beyanıdır. |
| **Devrilme Güvenliği** | **OECD Code 4 (ROPS) / ISO 5700 / FOPS** | OECD / ISO | Traktör kabin ve güvenlik çerçevelerinin (ROPS) darbe ve ezilme enerjisi absorpsiyon testlerini standardize eder. |
| **Hassas Tarım & Veri** | **ISO 11783 (ISOBUS) & AEF Uygunluk** | ISO / AEF | Farklı marka traktör ve ekipmanların tek terminal (VT), görev kontrolcüsü (TC-GEO/TC-SC) ve otomatik bölüm kapatma ile haberleşmesidir. |
| **Emisyon ve Motor** | **AB 2016/1628 (Stage V)** | AB Komisyonu | Traktör ve biçerdöver motorlarında NOx, CO, HC ve partikül madde (PM/PN) sınırlarını belirler; DPF ve SCR zorunluluğu getirir. |
| **Tarımsal Drone / İHA** | **SHGM İHA Pilot Lisansı & AB 2019/947** | SHGM / EASA | Tarımsal ilaçlama ve multispektral haritalama drone operasyonlarında uçuş güvenliği, ağırlık sınıfı ve ruhsat kurallarıdır. |
| **Ulusal Makine Deneyi** | **TSE / TAMTEST (Tarım Alet ve Makineleri Test)** | TSE / TOB | Zirai krediye uygunluk ve destekleme kapsamına girmek için iş başarısı, sağlamlık ve güvenlik deney raporudur. |

---

## 2. Sınav, Test ve Yetkinlik Dağılımı

AR-GE mühendisliği, CE/tip onayı uzmanlığı ve hassas tarım sistem entegratörü yetkinliği için önerilen hazırlık ağırlığı:

1. **Makine Tasarımı, Güç İletimi ve Hidrolik (%25):** Traktör çeki dinamiği, PTO torku, hidrolik valf/silindir hesabı, mukavemet ve FEA doğrulaması.
2. **Güvenlik, Tip Onayı ve Emisyon (%25):** ISO 12100 risk analizi, ISO 4254 tarım makinesi güvenliği, ROPS/FOPS ve Stage V egzoz sonrası arıtım sistemleri.
3. **ISOBUS, GNSS/RTK ve Otonomi (%25):** ISO 11783 mesaj yapısı (CAN-Bus), değişken oranlı uygulama (VRA), RTK doğruluk sınıfı (±2,5 cm) ve sensör füzyonu.
4. **İşletme Ekonomisi ve Alan Performansı (%25):** Teorik/efektif iş başarısı, tarla etkinliği (E_f), yakıt tüketimi (L/ha) ve makine kira/maliyet optimizasyonu.

---

## 3. Çözümlü Uygulama Vakası: Ekim Makinesi Efektif İş Başarısı ve Traktör Güç İhtiyacı

**Senaryo:** 180 hektarlık tahıl arazisinde **6 m iş genişliğine** sahip Pnömatik Hububat Ekim Makinesi kullanılacaktır. Çalışma hızı **v = 8 km/saat**, dönüşler, tohum doldurma ve duruşlar kaynaklı tarla etkinliği **E_f = 0,72**'dir. Toprak işleme ve çizi açma direnci birim genişlik başına **4,5 kN/m** olup traktörün patinaj oranı **%12**, güç iletim (çeki) randımanı ise **0,74**'tür. Ekim işlemi için toplam pencere **5 gün** (günde net 8 saat çalışma) olarak planlanmıştır.

**Çözüm:**
1. **Teorik ve Efektif İş Başarısı:**
   - Teorik iş başarısı: `C_teorik = (B × v) ÷ 10 = (6 × 8) ÷ 10 = 4,80 ha/saat`.
   - Efektif iş başarısı: `C_ef = C_teorik × E_f = 4,80 × 0,72 = 3,456 ha/saat`.
2. **Gerekli Toplam Çalışma Süresi ve Ekip Yeterliliği:**
   - Toplam süre: `180 ha ÷ 3,456 ha/saat ≈ 52,08 saat`.
   - 5 günlük mevcut kapasite: `5 gün × 8 saat/gün = 40 saat`.
   - *(Yorum: Tek makine ve günde 8 saatlik mesai ile 180 ha ekim 5 günde tamamlanamaz; ya günlük çalışma `52,1 ÷ 5 ≈ 10,4 saat/gün`'e çıkarılmalı ya da ikinci ekip/daha geniş makine (≥ 8 m) planlanmalıdır.)*
3. **Çeki Gücü ve Nominal Motor Gücü:**
   - Toplam çeki kuvveti: `F = 6 m × 4,5 kN/m = 27,0 kN`.
   - Gerçek çalışma hızı: `v_m/s = 8 ÷ 3,6 ≈ 2,222 m/s`.
   - Çeki gücü: `P_çeki = F × v_m/s = 27,0 × 2,222 = 60,0 kW`.
   - Güç iletim ve patinaj kaybı dahil tahmini motor gücü: `P_motor = P_çeki ÷ 0,74 ≈ 81,1 kW` (≈ `110 HP`).
   - Engebeli arazi ve yedek güç rezervi (%20) ile önerilen traktör sınıfı: `81,1 × 1,20 ≈ 97,3 kW` (≈ `132 HP`, yani **130–140 HP** sınıfı).

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **ISO 12100 Risk Değerlendirme Dosyası:** Tehlike tanımlama, risk puanlama, koruyucu tasarım ve kullanıcı kılavuzu güvenlik piktogramları.
- [ ] **ISOBUS / AEF Test Özeti:** Ekipman VT (Virtual Terminal) arayüz şeması, TC-SC bölüm kontrolü mantığı ve CAN-Bus mesaj haritası.
- [ ] **Alan Performans ve Yakıt Raporu:** GNSS iz kaydına dayalı bindirme (overlap) yüzdesi, saatlik yakıt tüketimi ve tarla etkinliği hesabı.
- [ ] **TAMTEST / CE Teknik Dosya Şablonu:** CAD montaj, malzeme listesi (BOM), dayanım hesap raporu ve AB Uygunluk Beyanı taslağı.

---

## 5. Kariyer Merdiveni ve Öz Değerlendirme

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / Test Mühendisi / Hassas Tarım Teknisyeni | CAD/CAM modelleme, prototip testi, RTK kurulumu ve servis kalibrasyonu. |
| **Kıdemli (L5)** | Ar-Ge Proje Lideri / Homologasyon Mühendisi | AB 167/2013 tip onayı, CE dosyası, ISOBUS yazılım entegrasyonu ve FEA doğrulama. |
| **Lider (L6)** | Mühendislik Müdürü / Fabrika Kalite Müdürü | ISO 9001/IATF üretim hatları, tedarikçi denetimi ve ürün lansmanı. |
| **Üst Düzey (L7+)** | Otonom Tarım Sistemleri CTO / Başmühendis | Elektrikli/otonom traktör platformları, yapay zeka tabanlı selektif ilaçlama ve küresel standartlar. |

### Öz Değerlendirme Soruları
1. AB 167/2013 (Mother Regulation) ile OECD Code 4 (ROPS) testinin operatör güvenliği açısından tamamlayıcı rollerini açıklayınız.
2. ISO 11783 (ISOBUS) standardı kapsamında TC-SC (Task Controller Section Control) modülünün tohum ve gübre maliyetlerine sağladığı somut tasarruf mekanizması nedir?
3. Stage V emisyon standardına uyum için traktör motorlarında kullanılan DPF ve SCR sistemlerinin saha bakımında dikkat edilmesi gereken riskler nelerdir?
4. Tarla etkinliğinin (E_f) 0,72'den 0,84'e çıkarılması (ör. RTK dümenleme ve lojistik optimizasyonla) aynı 180 ha ekimin toplam süresini kaç saat kısaltır? Hesaplayınız.

---

## Kaynakça
- ISO 11783 Series. *Tractors and machinery for agriculture and forestry — Serial control and communications data network (ISOBUS)*.
- European Union (2013). *Regulation (EU) No 167/2013 on the approval and market surveillance of agricultural and forestry vehicles*.
- European Union (2023). *Regulation (EU) 2023/1230 on machinery (Machinery Regulation)*.
- OECD. *Standard Codes for the Official Testing of Agricultural and Forestry Tractors (Code 4: ROPS)*.
- ISO 12100 (2010). *Safety of machinery — General principles for design — Risk assessment and risk reduction*.
