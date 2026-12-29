[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Akıllı Görsel İşitsel Mühendislik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Akıllı Görsel İşitsel Mühendislik · Kademe 06 Ders ve Uygulama Modülü*

> *“Ses ve görüntünün sayısal taşınımında kalite, algısal mükemmeliyet ile deterministik zamanlama mühendisliğinin kesişiminde ölçülür.”*

Bu modül, **Akıllı Görsel İşitsel Mühendislik** alanında geliştirilen profesyonel ses, görüntü, uzamsal medya ve IP tabanlı yayın sistemlerinin küresel endüstri standartlarına, uyumluluk testlerine ve mesleki sertifikasyon süreçlerine dönüştürülmesini kapsar. Modern AV sistemleri; yüksek bant genişlikli video matrisleri, düşük gecikmeli çok kanallı ses ağları ve yapay zekâ destekli görüntü/ses işleme birimlerini tek bir ağ omurgasında birleştirdiğinden, birlikte çalışabilirlik (interoperability) ve senkronizasyon güvencesi zorunludur.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Profesyonel AV IP İletimi** | **SMPTE ST 2110 / ST 2059** | SMPTE | Sıkıştırılmamış video, ses ve yardımcı verinin ayrı IP akışlarıyla ve PTP (IEEE 1588v2) senkronizasyonuyla taşınımı. |
| **Ağ Tabanlı Ses** | **AES67 / AES70 (OCA)** | AES | Farklı üreticilerin AoIP sistemleri (Dante, Ravenna, Livewire) arasında Layer 3 uyumluluğu ve cihaz kontrol mimarisi. |
| **AV-over-IP Kontrol ve Keşif** | **AMWA NMOS (IS-04 / IS-05 / IS-08)** | AMWA | Yayın tesislerinde cihaz keşfi, bağlantı yönetimi ve kanal eşleştirme otomasyonu. |
| **Görüntü Kalitesi ve HDR** | **ITU-R BT.2020 / BT.2100** | ITU-R | Geniş renk gamı (WCG), 10/12-bit renk derinliği ve PQ/HLG yüksek dinamik aralık (HDR) referans eğrileri. |
| **Ses Yüksekliği (Loudness)** | **EBU R128 / ITU-R BS.1770-5** | EBU / ITU | Yayın ve dijital platformlarda `-23 LUFS` hedef ses yüksekliği ve `-1.0 dBTP` gerçek tepe (True Peak) sınırı. |
| **AV Sistem Güvenliği** | **IEC 62368-1 / CISPR 32** | IEC | Ses/görüntü ve BT ekipmanları için tehlike temelli elektriksel güvenlik ve EMC yayım sınırları. |
| **Mesleki Sertifikasyon** | **AVIXA CTS / CTS-D / CTS-I** | AVIXA | AV sistem tasarımı, entegrasyonu ve saha devreye alma alanında küresel geçerliliğe sahip akredite sertifika (ISO/IEC 17024). |
| **Yayın Video Kodlama** | **ISO/IEC 23008-2 (HEVC) / AV1** | ISO / AOM | Ultra yüksek çözünürlüklü (UHD/8K) içerik dağıtımı ve adaptif bit hızı (ABR) akışı. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Profesyonel bir AV-over-IP altyapısında kabul testleri üç kritik katmanda doğrulanır:

1. **Zamanlama ve Senkronizasyon (PTP & Dudak Senkronu):** SMPTE ST 2059-2 profiline göre Grandmaster saat hassasiyeti mutlak `±1 µs` içinde tutulmalıdır. ITU-R BT.1359 uyarınca algılanabilir dudak senkronizasyonu (lip-sync) toleransı sesin görüntüden **en fazla 15 ms erken** veya **45 ms geç** kalmasını kabul eder (`-15 ms` ile `+45 ms` arası).
2. **Ağ Hizmet Kalitesi (QoS):** AES67 ses akışlarında DSCP `EF (46)` (PTP için `EF/46` veya `CS7`), video akışlarında `AF41 (34)` işaretlenir. Ağ anahtarlarında paket gecikme değişimi (PDV/jitter) ses oynatma tamponunu aşmayacak şekilde `250 µs` altında tutulur.
3. **Erişim ve Kalibrasyon Standartları:** Kontrol odası monitörleri ITU-R BT.2100 D65 beyaz noktası (`x = 0.3127, y = 0.3290`) ve `≤ 2.0` ortalama `ΔE2000` renk doğruluğu ile kalibre edilir.

```text
[Kamera / Mikrofon] -> [SDI/AES3 -> IP Encoder] -> [Leaf-Spine Anahtar (PTP v2)]
                                                        |-> [ST 2110-20 Video Akışı]
                                                        |-> [ST 2110-30 / AES67 Ses Akışı]
                                                        |-> [ST 2110-40 Yardımcı Veri]
```

---

## 3. Çözümlü Mühendislik Vakası: ST 2110 UHD Yayın Akışı Bant Genişliği ve Gecikme Bütçesi

**Senaryo:** Bir canlı yayın stüdyosunda `3840 × 2160` (UHD-1), `59.94 fps`, `4:2:2` renk örnekleme ve `10-bit` derinlikte sıkıştırılmamış bir **SMPTE ST 2110-20** video akışı ile **AES67 / ST 2110-30** (`48 kHz`, `24-bit`, `16 kanal`, `1 ms` paket süresi) ses akışı tek bir 10GbE/25GbE bağlantıda taşınacaktır. Bağlantı kapasitesinin yeterli olup olmadığını ve EBU R128 uyum eşiğini hesaplayınız.

**Çözüm:**
1. **Aktif piksel video ham bit hızı:**
   `4:2:2` örneklemede her piksel ortalama `2` bileşen taşır (1 parlaklık `Y` + ortalama 1 krominans `Cb/Cr`). `10-bit` derinlikte piksel başına `2 × 10 = 20 bit` kullanılır:
   $$R_{\text{video, aktif}} = 3840 \times 2160 \times 59.94 \times 20 \approx 9{,}943 \text{ Gbps}$$
2. **SMPTE ST 2110-20 paketleme ve Ethernet/IP/UDP/RTP ek yükü (~%3,5–5):**
   $$R_{\text{video, hat}} \approx 9{,}943 \times 1{,}045 \approx 10{,}39 \text{ Gbps}$$
   *Sonuç:* **10GbE** arayüz kapasitesi aşılmaktadır (`10.39 Gbps > 10.0 Gbps`). Aktif-piksel iletiminde dahi `59.94 fps` UHD 10-bit akış için en az **25GbE SFP28** bağlantı seçilmelidir.
3. **AES67 ses akışı bant genişliği:**
   $$R_{\text{ses, ham}} = 48\,000 \times 24 \times 16 = 18{,}432 \text{ Mbps}$$
   `1 ms` paket süresinde saniyede `1000` paket gönderilir; her pakete `58 bayt` (`Ethernet 18B + IP 20B + UDP 8B + RTP 12B`) başlık eklenir:
   $$R_{\text{başlık}} = 1000 \times 58 \times 8 = 0{,}464 \text{ Mbps} \implies R_{\text{ses, hat}} \approx 18{,}90 \text{ Mbps}$$
4. **Toplam hat kullanımı:** `10.39 + 0.019 ≈ 10.41 Gbps`, yani 25GbE arayüzde **%41,6 doluluk**. Bu oran güvenli tek-akış marjı ve yedekli ST 2022-7 (hitless merge) ikiz ağ tasarımına uygundur.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Önerilen Sınav Hazırlık Ağırlıkları (CTS-D / ST 2110 Yetkinlik Profili):**
1. **AV Ağları, IP Protokolleri ve Senkronizasyon (%30):** PTP, IGMPv2/v3, QoS, ST 2110 ve NMOS.
2. **Sinyal İşleme, Renk Bilimi ve Akustik (%25):** HDR eğrileri, `ΔE2000`, EBU R128 loudness ve oda akustiği.
3. **Sistem Tasarımı ve Güç/Kablo Bütçesi (%25):** Bant genişliği hesabı, fiber optik zayıflama, termal yük ve yedeklilik.
4. **Elektriksel Güvenlik, EMC ve Kabul Testleri (%20):** IEC 62368-1, CISPR 32, devreye alma protokolleri.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **ST 2110 / AES67 Ağ Topolojisi:** Leaf-Spine şeması, multicast IP tahsis tablosu ve PTP zamanlama diyagramı.
- [ ] **Bant Genişliği ve Gecikme Bütçesi Tablosu:** Video/ses bit hızları, tampon süreleri ve lip-sync bütçesi.
- [ ] **EBU R128 Ölçüm Raporu:** Integrated Loudness (`-23 LUFS ± 0.5`), LRA ve True Peak (`≤ -1.0 dBTP`) çıktısı.
- [ ] **Kabul Test Prosedürü (ATP):** IEC 62368-1 güvenlik, EMC saha doğrulaması ve ST 2022-7 kesinti geçiş testi.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | AV Sistem / Yayın Destek Mühendisi | Cihaz kurulumu, NMOS yönlendirme, EBU R128 kalite kontrol ve temel arıza tespiti. |
| **Kıdemli (L5)** | Senior Broadcast / AV Systems Engineer | ST 2110/AES67 ağ tasarımı, PTP optimizasyonu, CTS-D uyumlu teknik şartname hazırlama. |
| **Kurmay (L6)** | Lead Media Systems Architect | Çok stüdyolu yayın altyapıları, ST 2022-7 yedeklilik mimarisi ve bulut-yerel hibrit iş akışları. |
| **Başmimar (L7+)** | Chief Broadcast / Media CTO | Küresel standart komitesi temsiliyeti, UHD/HDR/AI medya platformu stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. SMPTE ST 2110-20'nin eski SDI tabanlı iletimden farkı nedir ve video, ses ile yardımcı verinin ayrı multicast akışları halinde taşınmasının operasyonel avantajını açıklayınız.
2. ITU-R BT.1359'a göre dudak senkronizasyonu (lip-sync) algısal kabul aralığı neden asimetriktir?
3. `48 kHz / 24-bit / 8 kanal` bir AES67 akışında paket süresi `1 ms` yerine `125 µs` seçildiğinde bant genişliği ve uçtan uca gecikme nasıl değişir?
4. EBU R128 standardında Integrated Loudness (`LUFS`) ile True Peak (`dBTP`) metriklerinin her ikisinin birden kontrol edilmesinin nedenini belirtiniz.
5. Bir yayın merkezinde ST 2022-7 çift-yol yedekliliği uygulanırken PTP kilit kaybının önüne geçmek için hangi tasarım önlemleri alınmalıdır?

---

## Kaynakça

1. SMPTE (2017–2023). *SMPTE ST 2110 Suite: Professional Media Over Managed IP Networks* & *ST 2059: Generation and Alignment of Interface Signals to the SMPTE Epoch*.
2. Audio Engineering Society (2013). *AES67: AES Standard for Audio Applications of Networks — High-Performance Streaming Audio-over-IP Interoperability*.
3. EBU (2023). *EBU R128: Loudness Normalisation and Permitted Maximum Level of Audio Signals* & ITU-R BS.1770-5.
4. ITU-R (2018). *Recommendation ITU-R BT.2100-2: Image Parameter Values for High Dynamic Range Television*.
5. ITU-R (1998). *Recommendation ITU-R BT.1359-1: Relative Timing of Sound and Vision for Broadcasting*.
6. IEC (2023). *IEC 62368-1: Audio/Video, Information and Communication Technology Equipment — Safety Requirements*.
7. AVIXA. *Certified Technology Specialist (CTS / CTS-D / CTS-I) Exam Content Outlines (ISO/IEC 17024)*.
