[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Medikal Cihaz ve Ekipman Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Medikal Cihaz ve Ekipman Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir tıbbi cihazın mühendislik başarısı prototipin çalışmasıyla değil; risk yönetimi, elektriksel güvenliği ve klinik izlenebilirliğiyle regülatör denetimini geçmesiyle tescillenir.”*

Bu modül, **Medikal Cihaz ve Ekipman Mühendisliği** alanında tasarlanan aktif elektronik tıbbi cihazların, görüntüleme sistemlerinin, in vitro tanı (IVD) ekipmanlarının ve implante edilebilir donanımların küresel kalite, güvenlik, yazılım, kullanılabilirlik ve piyasa arzı (**CE / FDA / TİTCK-ÜTS**) standartlarını kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Kalite Yönetim Sistemi** | **ISO 13485:2016** | ISO | Tıbbi cihaz tasarım, üretim, kurulum ve satış sonrası gözetim için temel KYS standardı. |
| **Risk Yönetimi** | **ISO 14971:2019** | ISO | Tehlike tanımlama, risk tahmini, kontrol önlemleri ve artık risk-fayda analizi. |
| **Elektriksel Güvenlik & EMC** | **IEC 60601-1 / -1-2** | IEC | Aktif tıbbi cihazlarda temel güvenlik, yalıtım (`MOPP/MOOP`) ve elektromanyetik uyumluluk. |
| **Tıbbi Yazılım Döngüsü** | **IEC 62304 (+A1:2015)** | IEC | Sınıf A/B/C tıbbi cihaz yazılımlarında izlenebilirlik, mimari, doğrulama ve SOUP yönetimi. |
| **Biyouyumluluk** | **ISO 10993 Serisi** | ISO | Hasta ile temas eden malzemelerde sitotoksisite, hassasiyet, tahriş ve kimyasal karakterizasyon. |
| **Kullanılabilirlik Mühendisliği** | **IEC 62366-1** | IEC | Kritik kullanım hatalarını önlemeye yönelik biçimlendirici ve özetleyici (summative) insan faktörleri testleri. |
| **Siber Güvenlik & Veri** | **IEC 81001-5-1 / UL 2900** | IEC / UL | Ağ bağlantılı tıbbi cihazlarda tehdit modelleme, güvenli güncelleme ve SBOM yönetimi. |
| **Piyasa Arzı Mevzuatı** | **AB MDR 2017/745 / FDA 510(k)-PMA / ÜTS** | AB / FDA / TİTCK | Sınıf I, IIa, IIb, III cihaz uygunluk değerlendirmesi, CE işareti ve TİTCK Ürün Takip Sistemi kaydı. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Tıbbi cihaz teknik dosyası (**Design History File — DHF / Technical Documentation**) dört zorunlu güvence sütununa dayanır:

1. **Yalıtım ve Hasta Güvenliği (IEC 60601-1):** `240 V_AC` şebeke gerilimiyle çalışan cihazlarda hasta koruması için **2 × MOPP** (*Means of Patient Protection*) şart koşulur (ör. `4000 V_AC` dielektrik dayanım, `≥ 8.0 mm` yüzeysel kaçak yolu / creepage mesafesi).
2. **Risk Önceliklendirmesi ve Artık Risk (ISO 14971):** Tüm tehlikeler Şiddet (`S`) × Olasılık (`P`) matrisinde değerlendirilir; **ALARP / AFAP** (*As Far As Possible*) yaklaşımıyla tasarım değişikliği → koruyucu önlem → güvenlik bilgisi/etiket sırası izlenir.
3. **Yazılım Güvenlik Sınıfı (IEC 62304):** Yazılım hatası yaralanmaya yol açmıyorsa **Sınıf A**, ciddi olmayan yaralanma riskinde **Sınıf B**, ölüm veya ağır yaralanma riskinde **Sınıf C** (en katı birim/entegrasyon testleri, risk yönetimi ve izlenebilirlik) uygulanır.
4. **AB MDR ve İzlenebilirlik (UDI):** Her cihaza **UDI (Unique Device Identification)** kodu atanır, **EUDAMED** / **ÜTS** sistemine kaydedilir ve satış sonrası klinik takip (**PMCF**) ile periyodik güvenlik güncelleme raporu (**PSUR**) sürdürülür.

---

## 3. Çözümlü Mühendislik Vakası: İnfüzyon Pompası Risk Sınıflandırması ve IEC 60601-1 Yalıtım Kontrolü

**Senaryo:** `230 V_AC` şebekeden beslenen ve hastanın damar içine doğrudan ilaç veren bir **infüzyon pompası** tasarlanmaktadır.
1. AB MDR 2017/745 (Ek VIII) sınıfını ve gömülü doz kontrol yazılımının `IEC 62304` güvenlik sınıfını belirleyiniz.
2. Prototip güç kaynağında şebeke primer ile izole hasta tarafı arasında PCB üzerinde ölçülen yüzeysel kaçak yolu (**creepage**) `6.2 mm` ve hava aralığı (**clearance**) `4.5 mm` olarak tasarlanmıştır. **IEC 60601-1 `2 × MOPP` (`250 V_rms` çalışma gerilimi, Kirlilik Derecesi 2)** uyumluluğunu değerlendiriniz.

**Çözüm:**
1. **Düzenleyici ve yazılım sınıflandırması:**
   - İlaç dozunun potansiyel olarak tehlikeli biçimde verilebilmesi nedeniyle aktif terapötik infüzyon pompaları AB MDR Kural 12 kapsamında tipik olarak **Sınıf IIb** tıbbi cihazdır (Onaylanmış Kuruluş / Notified Body denetimi zorunludur).
   - Yazılımda aşırı doz hatası ölüm veya ağır yaralanmaya yol açabileceğinden doz kontrol yazılımı **IEC 62304 Sınıf C**'dir. Bağımsız ikinci donanım bekçisi (watchdog) / akış sensörü kesicisi eklenirse yazılım riski azaltılır; ancak mimari kanıt olmadan sınıf düşürülemez.
2. **IEC 60601-1 `2 × MOPP` yalıtım doğrulaması (`250 V_rms`, PD2, ≤2000 m):**
   - `2 × MOPP` minimum **Clearance (hava aralığı)**: `5.0 mm` → Mevcut: `4.5 mm` (**UYGUNSUZ**, `+0.5 mm` eksik).
   - `2 × MOPP` minimum **Creepage (yüzeysel kaçak yolu)**: `8.0 mm` → Mevcut: `6.2 mm` (**UYGUNSUZ**, `+1.8 mm` eksik).
   - **Düzeltici tasarım:** PCB'de primer-sekonder arasına en az `1.0–2.0 mm` yalıtım yarığı (*isolation slot*) açılmalı, trafo üç katmanlı yalıtımlı telle (TIW) güncellenmeli ve `4000 V_AC` tip testi tekrarlanmalıdır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları (RAC / ISO 13485 Baş Denetçi):**
1. **AB MDR / FDA Mevzuat ve Sınıflandırma (%30):** Ek VIII kuralları, 510(k)/PMA/De Novo, UDI ve PMS/PSUR.
2. **ISO 13485 & ISO 14971 (%25):** DHF, CAPA, tedarikçi kontrolü, risk yönetimi ve fayda-risk analizi.
3. **Elektriksel Güvenlik, EMC ve Biyouyumluluk (%25):** IEC 60601-1/-1-2, MOPP/MOOP ve ISO 10993.
4. **Yazılım, Kullanılabilirlik ve Siber Güvenlik (%20):** IEC 62304, IEC 62366-1, SOUP ve IEC 81001-5-1.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **İzlenebilirlik Matrisi (RTM):** Kullanıcı gereksinimi → Tasarım girdisi → Risk kontrolü → V&V testi bağlantısı.
- [ ] **ISO 14971 Risk Yönetim Dosyası:** FMEA/FTA tablosu, ön/son risk skorları ve artık risk onayı.
- [ ] **IEC 60601-1 Yalıtım ve Kaçak Akım Diyagramı:** `MOPP/MOOP` bariyerleri ve `BF/CF` uygulama sınıfı.
- [ ] **IEC 62366-1 Kullanılabilirlik Dosyası:** Kritik görev analizi, kullanım hatası senaryoları ve doğrulama protokolü.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Kalite / V&V / Biyomedikal Test Müh. | Doğrulama protokolü yürütme, DHF dokümantasyonu ve IEC 60601 ön testleri. |
| **Kıdemli (L5)** | Senior R&D / Regulatory Engineer | ISO 14971 risk dosyası, IEC 62304 mimari uyumu ve CAPA/denetim yönetimi. |
| **Kurmay (L6)** | QA/RA Manager / PRRC | AB MDR Madde 15 Uyumdan Sorumlu Kişi (PRRC), CE/FDA teknik dosya onayı. |
| **Başmimar (L7+)** | VP Quality & Regulatory / CTO | Küresel ruhsatlandırma stratejisi ve klinik kanıt/ürün portföyü liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. IEC 60601-1 standardında **MOOP** (Operatör Koruma Aracı) ile **MOPP** (Hasta Koruma Aracı) arasındaki yalıtım mesafesi ve dielektrik test gerilimi farkını açıklayınız.
2. **ISO 14971:2019**'da "tasarım değişikliği ile riski ortadan kaldırma" ile "kullanım kılavuzuna uyarı ekleme" arasındaki etkinlik sıralaması neden kritiktir?
3. **IEC 62304** kapsamında **SOUP** (*Software of Unknown Provenance*) bileşenleri için hangi doğrulama ve anomali izleme kayıtları zorunludur?
4. AB MDR 2017/745'in önceki MDD direktifine kıyasla klinik değerlendirme ve **PMCF (Piyasa Sonrası Klinik Takip)** yükümlülüklerini nasıl sıkılaştırdığını açıklayınız.
5. **IEC 62366-1** kullanılabilirlik testlerinde biçimlendirici (*formative*) ve özetleyici (*summative*) değerlendirmelerin amaç farkını belirtiniz.

---

## Kaynakça

1. ISO (2016 / 2019). *ISO 13485:2016* & *ISO 14971:2019: Application of Risk Management to Medical Devices*.
2. IEC (2020). *IEC 60601-1 (Ed. 3.2)* & *IEC 60601-1-2 (EMC)*.
3. IEC (2015). *IEC 62304: Medical Device Software* & *IEC 62366-1: Usability Engineering*.
4. IEC (2021). *IEC 81001-5-1: Health Software and Health IT Systems Safety, Effectiveness and Security*.
5. European Union (2017). *Regulation (EU) 2017/745 on Medical Devices (MDR)*.
6. T.C. Sağlık Bakanlığı / TİTCK. *Tıbbi Cihaz Yönetmeliği* ve *Ürün Takip Sistemi (ÜTS) Kılavuzları*.
