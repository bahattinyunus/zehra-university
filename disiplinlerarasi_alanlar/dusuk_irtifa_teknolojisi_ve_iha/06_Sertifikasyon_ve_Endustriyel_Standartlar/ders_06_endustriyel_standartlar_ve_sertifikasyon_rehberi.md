[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Düşük İrtifa Teknolojisi ve İHA: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Düşük İrtifa Teknolojisi ve İHA · Kademe 06 Ders ve Uygulama Modülü*

> *“Düşük irtifa hava sahasında her uçuş izni, kanıtlanmış bir tasarım emniyet seviyesi ve hesaplanmış bir yer/hava risk bütçesinin sonucudur.”*

Bu modül, **Düşük İrtifa Teknolojisi ve İnsansız Hava Araçları (İHA)** alanında geliştirilen döner/sabit kanat platformların, otonom uçuş kontrol bilgisayarlarının, görüş hattı ötesi (BVLOS) operasyonların ve alçak irtifa trafik yönetim (UTM/U-Space) sistemlerinin sivil ve havacılık standartlarıyla uyumunu kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Operasyonel Risk Değerlendirmesi** | **JARUS SORA 2.5** | JARUS / EASA | Yer (GRC) ve hava (ARC) risk sınıfına göre **SAIL I–VI** güvence seviyesi belirleyen uluslararası BVLOS yöntemi. |
| **Ulusal İHA Mevzuatı** | **SHGM SHT-İHA** | SHGM (TR) | İHA0–İHA3 sınıflandırması, kayıt, pilot lisanslama, sigorta ve uçuş izin usulleri. |
| **Avrupa Sınıf ve U-Space** | **AB 2019/947 & 2019/945 / U-Space** | EASA | C0–C6 sınıf etiketleri, Açık/Özel/Sertifikalı kategoriler ve dijital hava sahası (2021/664). |
| **Yazılım Güvencesi** | **RTCA DO-178C / ED-12C** | RTCA / EUROCAE | Uçuş kritik aviyonik ve otopilot yazılımları için DAL A–E geliştirme/doğrulama standardı. |
| **Donanım Güvencesi** | **RTCA DO-254 / ED-80** | RTCA / EUROCAE | FPGA/ASIC ve karmaşık uçuş kontrol donanımlarının tasarım güvence sertifikasyonu. |
| **Sistem Emniyeti** | **SAE ARP4754A / ARP4761** | SAE | Sistem geliştirme, işlevsel tehlike değerlendirmesi (FHA), FTA ve FMEA süreçleri. |
| **Çevresel Dayanım** | **RTCA DO-160G / MIL-STD-810H** | RTCA / DoD | Titreşim, sıcaklık şoku, nem, yağmur, yıldırım ve EMI/EMC çevresel yeterlilik testleri. |
| **Kalite & Uzaktan Kimlik** | **AS9100D / ASTM F3411 (Remote ID)** | IAQG / ASTM | Havacılık kalite yönetim sistemi ve düşük irtifada yayın/ağ tabanlı uzaktan kimlik yayını. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Sivil ve endüstriyel İHA sertifikasyonunda teknik dosya dört temel katmana dayanır:

1. **SHGM İHA Ağırlık Sınıfları:** Kalkış ağırlığına göre `İHA0` (`500 g – 4 kg`), `İHA1` (`4 – 25 kg`), `İHA2` (`25 – 150 kg`) ve `İHA3` (`≥ 150 kg`) sınıfları belirlenir; sınıf büyüdükçe özel pilot lisansı, uçuşa elverişlilik ve bakım kayıt şartları ağırlaşır.
2. **SORA GRC–ARC–SAIL Matrisi:** Başlangıç Yer Risk Sınıfı (`iGRC`), karakteristik İHA boyutu ve nüfus yoğunluğuna göre bulunur; paraşüt/enerji emme (**M2**) veya uçuş sonlandırma sistemi (**M1**) gibi azaltımlarla nihai GRC düşürülür. Hava Risk Sınıfı (`ARC-a`–`ARC-d`) ile birleştirilerek **SAIL I–VI** ve zorunlu **OSO (Operational Safety Objectives)** hedefleri türetilir.
3. **Çarpma Kinetik Enerjisi ve Öldürücülük Sınırı:** Yer riskinde `E_k = 0.5 · m · v²` belirleyicidir. Kontrolsüz düşüşte C2/C3 sınıf limitleri ve paraşütlü iniş hızı (`v_iniş ≤ 4–6 m/s`) üzerinden ölümcül darbe enerjisinin düşürüldüğü testle kanıtlanır.
4. **C2 Veri Bağı ve Fail-Safe (DO-377 / ASTM F3548):** Kayıp bağlantı (*Lost Link*) durumunda önceden programlanmış eve dönüş (**RTH**), güvenli iniş alanı seçimi ve şifreli/anti-jamming telemetri bağı ile U-Space **Remote ID** yayını (`≥ 1 Hz`) doğrulanır.

---

## 3. Çözümlü Mühendislik Vakası: SORA Enerji Azaltımı ve Paraşütlü Düşüş Kontrolü

**Senaryo:** Kentsel teslimat denemesi yapacak bir `İHA1` multirotor (`m = 12 kg`) normal seyirde `h = 40 m` irtifada uçmaktadır. Tam güç kaybı (serbest düşüş) durumu ile acil durum balistik paraşütü (`v_iniş = 5.0 m/s`) devreye girdiğindeki çarpma kinetik enerjisini (`E_k`) karşılaştırınız (hava direnci serbest düşüşte ihmal edilmiştir, `g = 9.81 m/s²`). Ayrıca `SAIL II` ve `SAIL IV` için DO-178C/Tasarım Güvence beklentisi farkını belirtiniz.

**Çözüm:**
1. **Paraşütsüz serbest düşüş çarpma hızı ve enerjisi:**
   $$v_{\text{serbest}} = \sqrt{2 g h} = \sqrt{2 \times 9{,}81 \times 40} = \sqrt{784{,}8} \approx 28{,}01\text{ m/s}$$
   $$E_{k,\text{serbest}} = \frac{1}{2} m v^2 = 0{,}5 \times 12 \times (28{,}01)^2 = 4\,709\text{ J}$$
   *Değerlendirme:* `4709 J` enerji, insan temasında yüksek olasılıkla ölümcül darbe eşiğinin (`~34–80 J` korumasız sınırlar) çok üzerindedir.
2. **Balistik paraşütlü kontrollü düşüş enerjisi (`v = 5.0 m/s`):**
   $$E_{k,\text{paraşüt}} = 0{,}5 \times 12 \times (5{,}0)^2 = 150\text{ J}$$
   Enerji azaltım oranı:
   $$\frac{4709 - 150}{4709} \times 100 = \%96{,}8\text{ azalma}$$
   *Not:* `ASTM F3322` uyumlu paraşüt sistemi sertifikalı testlerle (en az `45` düşüş testi) doğrulandığında **SORA M2** azaltımı olarak GRC değerinden `-1` (yüksek güvenilirlikte `-2`) puan düşürür.
3. **SAIL ve yazılım güvence etkisi:** `SAIL II` düşük/orta riskli operasyonlarda temel doğrulama gerektirirken, `SAIL IV` (kentsel BVLOS) düzeyinde bağımsız tasarım doğrulaması, **DO-178C/DO-254 DAL C** eşdeğeri izlenebilirlik ve **FTS (Flight Termination System)** zorunlu hâle gelir.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **İHA Mevzuatı ve SORA Risk Analizi (%30):** SHGM SHT-İHA, AB 2019/947, U-Space ve GRC/ARC/SAIL.
2. **Aviyonik, GNC ve Yazılım/Donanım Güvencesi (%25):** DO-178C, DO-254, ARP4754A/4761 ve Fail-Safe.
3. **Uçuş Performansı ve Enerji/İtki Bütçesi (%25):** Kütle, batarya C-oranı, menzil, rüzgâr limiti ve kinetik enerji.
4. **Çevresel Test, EMC ve Bakım (%20):** DO-160G, MIL-STD-810H, Remote ID ve AS9100D kayıt yönetimi.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **ConOps ve SORA 2.5 Dosyası:** Operasyon hacmi (`FG`, `CV`, `GRB`), GRC/ARC hesabı ve `OSO` uyum tablosu.
- [ ] **6-DoF / SITL-HITL Test Raporu:** Kayıp C2 bağı, tek motor arızası ve rüzgâr hamlesi simülasyonları.
- [ ] **FHA / FMEA Emniyet Matrisi:** Kritik alt sistem hata kipleri ve azaltım mekanizmaları.
- [ ] **Uçuş Test Planı ve Bakım Defteri:** Uçuş öncesi/sonrası kontrol listeleri ve çevresel test doğrulama kayıtları.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | İHA Uçuş Test / GNC Mühendisi | SITL/HITL testleri, saha uçuş izinleri ve SHGM/SORA veri hazırlığı. |
| **Kıdemli (L5)** | Senior UAV Systems / Safety Engineer | ARP4761 FHA/FMEA liderliği, BVLOS ConOps ve DO-160G doğrulama testleri. |
| **Kurmay (L6)** | Chief UAS Certification Architect | DO-178C/254 uyum stratejisi, U-Space/UTM entegrasyonu ve filo yönetimi. |
| **Başmimar (L7+)** | Principal Airworthiness Fellow | eVTOL/kargo İHA tip sertifikasyonu ve düzenleyici otorite koordinasyonu. |

---

## 6. Öz Değerlendirme Soruları

1. JARUS SORA metodolojisinde **Yer Risk Tamponu (Ground Risk Buffer)** neden operasyon hacminin dışında ayrı bir halka olarak tanımlanır?
2. `DO-178C` standardında `DAL A` ile `DAL C` arasındaki test kapsamı (özellikle **MC/DC** şartı) farkını açıklayınız.
3. SHGM SHT-İHA mevzuatına göre ticari `İHA1` (`12 kg`) operasyonu için gerekli temel kayıt ve pilotluk adımları nelerdir?
4. **Remote ID (ASTM F3411)** sisteminde *Broadcast* (doğrudan yayın) ve *Network* (ağ tabanlı) yöntemleri arasındaki altyapı farkını belirtiniz.
5. Çok motorlu (heksakopter/oktakopter) bir İHA'da tek motor kaybı riskinin **ARP4761** hata ağacı analizinde (FTA) nasıl azaltıldığını açıklayınız.

---

## Kaynakça

1. JARUS (2024). *Specific Operations Risk Assessment (SORA) v2.5*.
2. EASA. *Commission Implementing Regulation (EU) 2019/947*, *Delegated Regulation (EU) 2019/945* & *U-Space Regulation (EU) 2021/664*.
3. SHGM. *İnsansız Hava Aracı Sistemleri Talimatı (SHT-İHA)*.
4. RTCA / EUROCAE. *DO-178C (ED-12C)*, *DO-254 (ED-80)* & *DO-160G (ED-14G)*.
5. SAE International. *ARP4754A* & *ARP4761: Guidelines for Conducting the Safety Assessment Process*.
6. ASTM International. *F3322 (sUAS Parachutes)* & *F3411 (Remote ID and Tracking)*.
