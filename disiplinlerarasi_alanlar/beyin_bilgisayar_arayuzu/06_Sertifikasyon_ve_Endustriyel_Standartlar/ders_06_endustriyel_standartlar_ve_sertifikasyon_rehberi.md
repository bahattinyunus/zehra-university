[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Beyin-Bilgisayar Arayüzü (BCI): Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Beyin-Bilgisayar Arayüzü (BCI) · Kademe 06 Ders ve Uygulama Modülü*

> *“Nöral sinyali doğrudan eyleme çeviren her sistem, hem elektriksel hasta güvenliğini hem de zihinsel mahremiyet dokunulmazlığını aynı mühendislik katmanında güvence altına almalıdır.”*

Bu modül, **Beyin-Bilgisayar Arayüzü (BCI)** alanında geliştirilen invaziv olmayan (EEG, fNIRS) ve invaziv (ECoG, intrakortikal elektrot) donanımların, sinyal çözümleme algoritmalarının ve nöroveri platformlarının tıbbi cihaz mevzuatı, elektriksel güvenlik, biyouyumluluk, birlikte çalışabilirlik ve nöroetik standartlarıyla uyumunu kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Tıbbi Elektriksel Güvenlik** | **IEC 60601-1 / -1-2 / -2-26** | IEC | Tıbbi elektrikli cihaz güvenliği (`CF` uygulama bölümü), EMC bağışıklığı ve EEG cihazlarına özgü (`-2-26`) şartlar. |
| **Kalite Yönetim Sistemi** | **ISO 13485:2016** | ISO | Tıbbi ve klinik BCI cihazlarının tasarımından satış sonrası izlemesine kadar zorunlu kalite sistemi. |
| **Biyouyumluluk** | **ISO 10993 Serisi** | ISO | İmplante edilebilir elektrot ve kablolar için sitotoksisite, implantasyon ve kronik toksisite testleri. |
| **Risk Yönetimi** | **ISO 14971:2019** | ISO | Yanlış pozitif/negatif komut, aşırı uyarım ve enfeksiyon dahil tıbbi cihaz risk yönetimi. |
| **Tıbbi Yazılım Döngüsü** | **IEC 62304 (Sınıf A/B/C)** | IEC | Gerçek zamanlı dekoder ve kapalı döngü uyarım yazılımlarının güvenilirlik ve doğrulama süreçleri. |
| **Siber Güvenlik & Tıbbi Veri** | **IEC 81001-5-1 / ISO 27001** | IEC / ISO | Kablosuz implantlarda kimlik doğrulama, veri şifreleme ve nöroveri gizliliği koruması. |
| **Nöroveri ve Standart Format** | **IEEE P2794 / BIDS / EDF+** | IEEE / Topluluk | EEG/ECoG veri paylaşımı, tekrarlanabilir deney meta verisi ve açık klinik kayıt formatları. |
| **Ruhsatlandırma & Nöroetik** | **AB MDR 2017/745 / FDA IDE-PMA / UNESCO** | AB / FDA / UNESCO | İnvaziv BCI için Sınıf III tıbbi cihaz onayı, klinik çalışma izni ve nöroteknoloji etik çerçevesi. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Klinik veya yardımcı teknoloji amaçlı bir BCI sistemi dört katı güvenlik ve performans eşiğinden geçirilir:

1. **Hasta Kaçak Akımı ve İzolasyon (IEC 60601-1 Tip CF):** Doğrudan beyin veya kalp dokusuna temas riski taşıyan invaziv elektrotlarda normal durumda hasta kaçak akımı **≤ 10 µA** (tek hata durumunda `≤ 50 µA`) sınırını aşmamalıdır. EEG gibi yüzeysel uygulamalarda Tip BF (`≤ 100 µA` normal durum) asgari standarttır.
2. **EEG Sinyal Kalitesi (IEC 60601-2-26):** Giriş referanslı gürültü seviyesi tipik olarak `< 1–2 µV_rms` (`0.5–50 Hz`), ortak mod bastırma oranı (**CMRR**) ise `50/60 Hz` şebeke gürültüsünü bastırmak için **≥ 100–110 dB** düzeyinde doğrulanır.
3. **Bilgi Aktarım Hızı (ITR — *Information Transfer Rate*):** Wolpaw formülüyle `bit/dakika` cinsinden ölçülen BCI performansı; sınıf sayısı (`N`), doğruluk (`P`) ve seçim süresi (`T`) üzerinden raporlanır. Hatalı komutun fiziksel tehlike yaratabildiği uygulamalarda (ör. tekerlekli sandalye kontrolü) `IEC 62304 Sınıf B/C` ve "acil durdurma / paylaşımlı otonomi" katmanı zorunludur.
4. **Bilişsel Özgürlük ve Nöroveri Mahremiyeti:** Ham nöral veriler biyometrik ve hassas sağlık verisi niteliğindedir (KVKK/GDPR Özel Nitelikli Kişisel Veri); cihaz üstü (edge) çıkarım ve açık rıza ile amaç sınırlaması uygulanır.

---

## 3. Çözümlü Mühendislik Vakası: BCI Bilgi Aktarım Hızı (ITR) ve Güvenlik Limit Analizi

**Senaryo:** Dört sınıflı (`N = 4`: yukarı, aşağı, sol, sağ) bir SSVEP tabanlı EEG-BCI yazım/kontrol arayüzü her denemede `T = 2.0 s` karar penceresi (`30 deneme/dk`) ile çalışmakta ve ortalama `P = 0.90` (`%90`) sınıflandırma doğruluğu elde etmektedir. Ayrıca kullanılan kuru EEG yükseltecinin `50 Hz` ortak mod bastırma oranı `CMRR = 100 dB`, şebeke kaynaklı ortak mod gerilimi `V_cm = 100 mV_rms` olarak ölçülmüştür. Sistemin **ITR (`bit/dk`)** değerini ve girişe yansıyan `50 Hz` artık gürültü genliğini hesaplayınız.

**Çözüm:**
1. **Wolpaw Bilgi Aktarım Hızı (bit/deneme):**
   $$B = \log_2(N) + P \log_2(P) + (1 - P) \log_2\left(\frac{1 - P}{N - 1}\right)$$
   Değerleri yerine koyalım (`N = 4`, `P = 0.90`):
   - $\log_2(4) = 2{,}000$
   - $0{,}90 \cdot \log_2(0{,}90) = 0{,}90 \times (-0{,}1520) = -0{,}1368$
   - $0{,}10 \cdot \log_2(0{,}10 / 3) = 0{,}10 \times (-4{,}9069) = -0{,}4907$
   $$B = 2{,}000 - 0{,}1368 - 0{,}4907 = 1{,}3725\text{ bit/deneme}$$
2. **Dakika başına ITR (`30 deneme/dk`):**
   $$\text{ITR} = B \times \frac{60}{T} = 1{,}3725 \times 30 = 41{,}18\text{ bit/dk}$$
   *Değerlendirme:* `41.18 bit/dk`, temel iletişim ve imleç seçimi için klinik açıdan işlevsel bir performanstır.
3. **Ortak mod bastırma (CMRR = 100 dB = `10^5` doğrusal oran):**
   $$V_{\text{artık}} = \frac{V_{\text{cm}}}{10^{\text{CMRR}/20}} = \frac{100\text{ mV}}{10^{100/20}} = \frac{100\text{ mV}}{10^5} = 1{,}0\ \mu\text{V}_{\text{rms}}$$
   *Değerlendirme:* `50 Hz` artık gürültü `1.0 µV_rms` seviyesindedir; tipik EEG genliğinin (`10–100 µV`) altında tutulabilmesi için ayrıca `50 Hz` dijital notch filtresi uygulanmalıdır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Nörosinyal İşleme ve Dekodlama (%30):** EEG/ECoG filtreleme, CSP, SSVEP, ITR ve çevrimdışı/çevrimiçi validasyon.
2. **Tıbbi Elektriksel Güvenlik ve Biyouyumluluk (%25):** IEC 60601-1/-2-26, ISO 10993, CMRR ve elektrot empedansı.
3. **Kalite, Risk ve Yazılım Güvencesi (%25):** ISO 13485, ISO 14971, IEC 62304 ve FDA/MDR sınıflandırması.
4. **Siber Güvenlik ve Nöroetik (%20):** IEC 81001-5-1, BIDS/EDF+ veri standardı, bilişsel mahremiyet ve insan gözetimi.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **BIDS/EDF+ Uyumlu Deney Deposu:** Etiketli ham kayıtlar, tekrarlanabilir ön işleme ve denek-dışı (cross-subject) doğrulama.
- [ ] **ITR ve Gecikme Raporu:** Karışıklık matrisi, `bit/dk` grafiği ve gerçek zamanlı pencereleme gecikmesi.
- [ ] **ISO 14971 Risk Matrisi:** Yanlış komut, elektrot ısınması ve kablosuz bağlantı kopması için azaltım önlemleri.
- [ ] **IEC 60601-1 Güvenlik Doğrulama Notu:** İzolasyon bariyeri, kaçak akım bütçesi ve `BF/CF` sınıflandırma gerekçesi.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Nörosinyal / Medikal Test Mühendisi | EEG veri toplama, BIDS dönüştürme, IEC 60601 test desteği ve temel dekoder. |
| **Kıdemli (L5)** | Senior BCI / Embedded Bio-Engineer | Düşük gürültülü AFE donanımı, gerçek zamanlı DSP/ML ve IEC 62304 doğrulaması. |
| **Kurmay (L6)** | Lead Neurotechnology Regulatory Architect | FDA IDE / AB MDR Sınıf III teknik dosya, klinik protokol ve risk yönetimi. |
| **Başmimar (L7+)** | Principal Neuro-Engineer / CTO | İnvaziv/hibrit BCI platform stratejisi ve nöroetik yönetişim liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. IEC 60601-1 standardında **Tip BF** ile **Tip CF** uygulama bölümleri arasındaki hasta kaçak akım sınırlarını ve BCI seçimi üzerindeki etkisini açıklayınız.
2. `N = 4` sınıflı bir BCI'da sınıflandırma doğruluğu `P = 0.25` (rastgele şans seviyesi) olduğunda Wolpaw ITR değeri neden tam olarak `0` çıkar?
3. AB MDR 2017/745 kapsamında korteks içine yerleştirilen bir BCI elektrot dizisinin yüksek riskli (Sınıf III) olarak değerlendirilmesinin gerekçeleri nelerdir?
4. IEC 62304 yazılım güvenlik sınıflandırmasında (`Sınıf A/B/C`), motor nöroprotezi kontrol eden kapalı döngü bir dekoder yazılımı hangi sınıfa atanmalıdır?
5. Kablosuz bir implant BCI sisteminde IEC 81001-5-1 kapsamında uçtan uca şifreleme ile düşük güç/gecikme kısıtı arasındaki ödünleşim nasıl yönetilir?

---

## Kaynakça

1. IEC (2020). *IEC 60601-1: Medical Electrical Equipment — Part 1: General Requirements* & *IEC 60601-2-26: Electroencephalographs*.
2. ISO (2016 / 2019). *ISO 13485: Medical Devices — Quality Management Systems* & *ISO 14971: Risk Management*.
3. IEC (2015 / 2021). *IEC 62304: Medical Device Software — Software Life Cycle Processes* & *IEC 81001-5-1: Health Software Security*.
4. European Union (2017). *Regulation (EU) 2017/745 on Medical Devices (MDR)*.
5. Wolpaw, J. R., & Wolpaw, E. W. (2012). *Brain-Computer Interfaces: Principles and Practice*. Oxford University Press.
6. UNESCO (2023–2025). *Ethics of Neurotechnology Recommendation Framework* & *Brain Imaging Data Structure (BIDS-EEG)*.
