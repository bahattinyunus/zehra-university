[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Elektronik ve Haberleşme Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Elektronik ve Haberleşme Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Haberleşme mühendisliğinde spektrum kıt, gürültü evrenseldir; her desibel kazanç ve her bant genişliği dilimi uluslararası standartlarla paylaştırılır ve kanıtlanır.”*

Bu modül, **Elektronik ve Haberleşme Mühendisliği** (RF/mikrodalga, anten tasarımı, 5G/6G hücresel sistemler, uydu/optik haberleşme ve sayısal sinyal işleme) birikimini küresel ITU-R, 3GPP, IEEE, ETSI/RED ve BTK spektrum/tip onayı standartlarına dönüştürür.

---

## 1. Küresel Telekomünikasyon ve RF Standartları Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Spektrum & Telsiz Kuralları** | **ITU-R Radio Regulations & BTK Tahsisi** | ITU / BTK | Küresel frekans bandı paylaşımı, EIRP limitleri ve uydu yörünge koordinasyonu. |
| **Hücresel Sistemler (5G/6G)** | **3GPP TS 38.xxx (5G NR Rel.16–18)** | 3GPP | Fiziksel katman, Massive MIMO, NR-NTN (uydu) ve URLLC gecikme garantileri. |
| **Avrupa Telsiz Direktifi** | **RED 2014/53/EU & ETSI EN 300 328 / 301 893** | AB / ETSI | 2,4 GHz ve 5 GHz Wi-Fi/BLE cihazlarında spektrum maskesi, saçılma ve güvenlik. |
| **ABD Tip Onayı** | **FCC Part 15 / Part 24 / Part 96** | FCC | Kasıtlı ve kasıtsız yayım yapan RF ekipmanların sertifikasyonu. |
| **RF Maruziyet & SAR** | **ICNIRP 2020 · IEC/IEEE 62209** | ICNIRP / IEC | İnsan sağlığı için özgül soğurma oranı (SAR ≤ 2,0 W/kg AB; 1,6 W/kg FCC). |
| **Kablosuz Yerel Ağ & IoT** | **IEEE 802.11ax/be (Wi-Fi 6/7) · LoRaWAN** | IEEE / LoRa | OFDM/OFDMA, MU-MIMO, düşük güç geniş alan (LPWAN) protokol uyumu. |
| **Optik & Taşıyıcı Ağ** | **ITU-T G.652/G.657 · IEEE 802.3 · O-RAN** | ITU-T / IEEE | Fiber optik kayıp/dispersiyon standartları ve açık radyo erişim arayüzleri. |
| **RF Ölçüm ve Uzmanlık** | **ISO/IEC 17025 · CISSP / CCNP / CWNA** | TÜRKAK / Cisco | VNA/spektrum analizör kalibrasyonu, kablosuz ağ tasarımı ve protokol testi. |

---

## 2. Sertifikasyon, Tip Onayı ve RF Test Odak Alanları

1. **Bağlantı Bütçesi ve Yayılım Modellemesi (%25):** Serbest uzay kaybı (FSPL), yağmur/atmosferik zayıflama (ITU-R P.618), sönümleme payı (*fade margin*) ve alıcı duyarlılığı.
2. **Spektrum Maskesi ve Verici Testleri (%25):** Komşu kanal güç oranı (ACPR), hata vektör büyüklüğü (EVM), faz gürültüsü, harmonikler ve spurious emisyonlar.
3. **Anten, Empedans Uyumu ve SAR (%25):** VNA ile $S_{11} \le -10\ \text{dB}$ (VSWR ≤ 2:1) bant genişliği, yankısız odada ışıma diyagramı ve ICNIRP/SAR insan maruziyet doğrulaması.
4. **Protokol, Güvenlik ve Tip Onayı Süreci (%25):** RED 2014/53/EU (Madde 3.1a güvenlik, 3.1b EMC, 3.2 verimli spektrum, 3.3 siber güvenlik) ve 3GPP uygunluk (conformance) testi.

---

## 3. Çözümlü Mühendislik Vakası: 5G / Mikrodalga Bağlantı Bütçesi (Link Budget) Hesabı

**Senaryo:** İki baz istasyonu arasında `f = 18 GHz` frekansında, `d = 6 km` mesafede nokta-dan-noktaya (PtP) geri taşıma (backhaul) mikrodalga linki kurulacaktır. Verici gücü $P_t = +20\ \text{dBm}$, her iki uçtaki parabolik anten kazancı $G_t = G_r = 38\ \text{dBi}$, toplam dalga kılavuzu/bağlayıcı kaybı $L_{\text{sys}} = 3\ \text{dB}$, alıcı kanal bant genişliği $B = 56\ \text{MHz}$, alıcı gürültü katsayısı $\text{NF} = 6\ \text{dB}$ ve hedef modülasyon (256-QAM) için gereken minimum SNR = `24 dB`'dir. Yağmur/atmosferik zayıflama için ayrılması istenen minimum sönümleme payı (*fade margin*) `25 dB`'dir.

**Çözüm:**

1. **Serbest Uzay Yol Kaybı (FSPL):**
   $$\text{FSPL} = 92{,}45 + 20\log_{10}(f_{\text{GHz}}) + 20\log_{10}(d_{\text{km}})$$
   $$\text{FSPL} = 92{,}45 + 20\log_{10}(18) + 20\log_{10}(6) = 92{,}45 + 25{,}11 + 15{,}56 = \mathbf{133{,}12\ \text{dB}}$$

2. **Alınan İşaret Gücü ($P_r$):**
   $$P_r = P_t + G_t + G_r - \text{FSPL} - L_{\text{sys}}$$
   $$P_r = 20 + 38 + 38 - 133{,}12 - 3 = \mathbf{-40{,}12\ \text{dBm}}$$

3. **Alıcı Termal Gürültü Tabanı ($N$) ve Duyarlılık ($S_{\min}$):**
   $$N = -174 + 10\log_{10}(56 \times 10^6) + \text{NF} = -174 + 77{,}48 + 6 = \mathbf{-90{,}52\ \text{dBm}}$$
   $$S_{\min} = N + \text{SNR}_{\text{gerekli}} = -90{,}52 + 24 = \mathbf{-66{,}52\ \text{dBm}}$$

4. **Sönümleme Payı (Fade Margin) Doğrulaması:**
   $$\text{FM} = P_r - S_{\min} = -40{,}12 - (-66{,}52) = \mathbf{26{,}40\ \text{dB}}$$
   - Hedeflenen `25 dB` sönümleme payı sağlanmıştır (**UYGUN**). Yoğun yağışta sinyal bu marjı aşarsa 3GPP/ETSI uyarlanabilir kodlama ve modülasyon (ACM) devreye girerek 256-QAM'den 64-QAM / QPSK'ye düşüp bağlantıyı ayakta tutar.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **RF Bağlantı Bütçesi & ITU-R P.530/P.618 Raporu:** Python tabanlı kullanılabilirlik (%99,99) ve yağış zayıflama hesabı.
- [ ] **Anten & Empedans Uyum Tasarımı:** HFSS/CST veya OpenEMS simülasyonu, Smith abakı ve $S_{11}$ ölçüm karşılaştırması.
- [ ] **RED 2014/53/EU Ön Uyum Kontrol Dosyası:** ETSI EN 300 328 / 301 893 maske, duty-cycle ve SAR referans listesi.
- [ ] **SDR (Software Defined Radio) / 5G Test Betiği:** GNU Radio veya Python ile OFDM/QPSK EVM ve BER eğrisi.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | RF / Telekom / Test Mühendisi | VNA/spektrum ölçümü, saha sürüş testi (drive test) ve link bütçesi. |
| **Kıdemli (L5)** | Senior RF / Antenna / 5G PHY Eng. | PA/LNA/filtre tasarımı, EMC/RED sertifikasyonu ve MIMO optimizasyonu. |
| **Kurmay (L6)** | Principal Telecom / Radio Architect | O-RAN/NTN ağ mimarisi, spektrum stratejisi ve 3GPP standart katkısı. |
| **Üst Düzey (L7+)** | RF Direktörü / Chief Network Scientist | Ulusal 6G/uydu haberleşme platformları ve regülasyon liderliği. |

---

## 5. Öz-Değerlendirme Soruları

1. AB RED 2014/53/EU Direktifine göre kablosuz bir IoT modülünün yalnızca CE işareti taşıması için karşılaması gereken 3.1a, 3.1b ve 3.2 temel gereklilikleri nelerdir?
2. Yukarıdaki 18 GHz bağlantı bütçesi vakasında frekans 18 GHz'ten 36 GHz'e çıkarılsaydı (aynı anten kazançları ve aynı mesafede) FSPL kaç dB artardı ve yeni fade margin değeri ne olurdu?
3. Bir anten girişinde $S_{11} = -10\ \text{dB}$ ve $S_{11} = -20\ \text{dB}$ değerleri sırasıyla güç cinsinden yüzde kaç yansıma anlamına gelir?
4. ITU-R düzenlemelerine göre lisanssız ISM bandında (2,4 GHz) çalışan bir Wi-Fi cihazının maksimum EIRP sınırlaması neden lisanslı hücresel bantlara göre çok daha düşüktür?
5. Yüksek veri hızlı 5G 256-QAM haberleşmesinde verici güç yükselticisinin (PA) doğrusal olmaması (non-linearity) EVM ve ACPR metriklerini nasıl bozar?

---

## Kaynakça

1. 3GPP. (2023). *TS 38.101 / TS 38.104: NR; User Equipment and Base Station Radio Transmission and Reception*.
2. European Union. (2014). *Directive 2014/53/EU on Radio Equipment (RED)*.
3. ETSI. (2019). *EN 300 328 V2.2.2: Wideband transmission systems (2,4 GHz)*.
4. ITU-R. (2021). *Recommendation P.618 / P.530: Propagation data and prediction methods*.
5. ICNIRP. (2020). *Guidelines for Limiting Exposure to Electromagnetic Fields (100 kHz to 300 GHz)*.
6. Pozar, D. M. (2011). *Microwave Engineering* (4th ed.). Wiley.
