[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Kuantum İletişim ve Kriptografi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Kuantum İletişim ve Kriptografi · Kademe 06 Ders ve Uygulama Modülü*

> *“Kuantum çağında veri güvenliği, bugün kaydedilip gelecekte çözülmesi (HNDL) riskine karşı hem matematiksel kuantum-sonrası algoritmaları hem de fizik tabanlı anahtar dağıtımını birlikte standartlaştırmayı gerektirir.”*

Bu modül, **Kuantum İletişim ve Kriptografi** alanında geliştirilen Kuantum Anahtar Dağıtımı (QKD), Kuantum Rastgele Sayı Üreteçleri (QRNG) ve Kuantum-Sonrası Kriptografi (PQC) göç mimarilerinin küresel standardizasyon, güvenlik değerlendirme ve sertifikasyon çerçevelerini sunar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **PQC Anahtar Kapsülleme** | **NIST FIPS 203 (ML-KEM / Kyber)** | NIST | Genel anahtar şifreleme ve anahtar değişimi için kafes tabanlı kuantum-sonrası standart. |
| **PQC Dijital İmza** | **NIST FIPS 204 (ML-DSA) & 205 (SLH-DSA)** | NIST | Dilithium (kafes) ve SPHINCS+ (özet tabanlı) kuantum-dirençli dijital imza standartları. |
| **QKD Mimarisi & Arayüz** | **ETSI GS QKD 004 / 014 / 015** | ETSI | QKD uygulamaları için REST API (`014`), anahtar dağıtım katmanı ve SDN kontrol arayüzleri. |
| **QKD Güvenlik Değerlendirme** | **ISO/IEC 23837-1 / -2** | ISO / IEC | QKD cihazlarının güvenlik gereksinimleri ve yan kanal / dedektör saldırılarına karşı test yöntemleri. |
| **Kuantum Ağ Mimarisi** | **ITU-T Y.3800 – Y.3818 Serisi** | ITU-T | Çok düğümlü QKD ağları (QKDN), anahtar yönetimi (KMS) ve ağ katmanı birlikte çalışabilirliği. |
| **Kriptografik Modül Testi** | **FIPS 140-3 & Common Criteria (ISO 15408)** | NIST / ISO | HSM, QRNG ve QKD düğümlerinin fiziksel/mantıksal güvenlik seviyesi (Seviye 1–4 / EAL4+). |
| **Bilgi Güvenliği & Kripto Çeviklik** | **ISO/IEC 27001 / CNSA 2.0** | ISO / NSA | Ulusal/kurumsal sistemlerde kriptografik çeviklik (*crypto-agility*) ve 2030+ PQC geçiş takvimi. |
| **QRNG Kalite Testi** | **NIST SP 800-90B / BSI AIS 20/31** | NIST / BSI | Kuantum entropi kaynaklarının minimum entropi tahmini ve sağlık testleri. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Kuantum-güvenli bir iletişim altyapısı dört ölçülebilir doğrulama kriteri üzerine kurulur:

1. **Hibrit Geçiş (PQC + Klasik):** Tek bir matematiksel varsayıma bağımlılığı azaltmak için TLS 1.3 ve IPsec oturumlarında klasik `X25519` ile `ML-KEM-768` birlikte (*X25519MLKEM768*) çalıştırılır; böylece en az biri kırılmadığı sürece oturum gizliliği korunur.
2. **QKD Kuantum Bit Hata Oranı (QBER):** BB84 tabanlı bir fiber QKD hattında ortam gürültüsü, dedektör karanlık sayımı ve olası gizli dinleme etkisi **QBER** (*Quantum Bit Error Rate*) ile ölçülür. Kuramsal güvenlik eşiği yaklaşık **%11**'dir (pratik sistemlerde güvenli anahtar üretimi için hedef **`QBER ≤ %4–6`**).
3. **Kriptografik Envanter ve Çeviklik (CBOM):** `NIST IR 8547` ve `CNSA 2.0` kapsamında kurumlar tüm sertifika, VPN, HSM ve API anahtarlarını bir **Cryptographic Bill of Materials (CBOM)** içinde envanterler; algoritma değişimleri uygulama kodunu yeniden derlemeden yapılandırılabilir olmalıdır.
4. **QRNG Entropi Güvencesi:** `NIST SP 800-90B` uyarınca ham kuantum gürültü kaynağından alınan örneklerde minimum entropi (`H_min`) doğrulanmalı ve sürekli tekrarlama/adaptif oran sağlık testleri (*RCT / APT*) çalışmalıdır.

---

## 3. Çözümlü Mühendislik Vakası: BB84 QKD Fiber Kayıp ve Güvenli Anahtar Hızı Hesabı

**Senaryo:** İki veri merkezi arasındaki `L = 40 km` uzunluğunda standart tek modlu fiber (`1550 nm` dalga boyunda zayıflama $\alpha = 0{,}20\text{ dB/km}$) üzerinde bir **BB84 QKD** bağlantısı kurulacaktır. Ek bağlantı/anahtarlayıcı kaybı $L_{\text{ek}} = 2{,}0\text{ dB}$, tek foton dedektör verimi $\eta_d = \%20$ (`-7.0 dB` eşdeğeri), kaynak atım hızı $f_s = 100\text{ MHz}$ ve ortalama foton sayısı $\mu = 0{,}5$ olarak verilmiştir. Sistemde ölçülen hata oranı $\text{QBER} = \%3{,}0$ (`e = 0.03`) ve hata düzeltme verimsizlik katsayısı $f_{\text{EC}} = 1{,}16$ olduğuna göre yaklaşık **ham algılama hızını** ve **asimptotik güvenli anahtar hızını (`R_sec`)** hesaplayınız.

**Çözüm:**
1. **Toplam optik kanal iletimi (`η_kanal`):**
   $$\text{Toplam kayıp} = (40 \times 0{,}20) + 2{,}0 = 10{,}0\text{ dB} \implies \eta_{\text{kanal}} = 10^{-10/10} = 0{,}10$$
   Dedektör verimi dahil toplam iletim: $\eta = \eta_{\text{kanal}} \cdot \eta_d = 0{,}10 \times 0{,}20 = 0{,}02$.
2. **Elenmiş (sifted) anahtar hızı (BB84 baz eşleşme faktörü `1/2`):**
   $$R_{\text{sifted}} \approx \frac{1}{2} \cdot f_s \cdot \mu \cdot \eta = 0{,}5 \times 10^8 \times 0{,}5 \times 0{,}02 = 5{,}0 \times 10^5\text{ bit/s} = 500\text{ kbps}$$
3. **İkili Shannon entropisi (`h₂(e)`), `e = 0.03` için:**
   $$h_2(0{,}03) = -0{,}03 \log_2(0{,}03) - 0{,}97 \log_2(0{,}97) = 0{,}1518 + 0{,}0426 = 0{,}1944$$
4. **Asimptotik güvenli anahtar oranı ve hızı (Shor-Preskill yaklaşımı):**
   $$r_{\text{sec}} = 1 - f_{\text{EC}} \cdot h_2(e) - h_2(e) = 1 - (1{,}16 + 1) \times 0{,}1944 = 1 - 0{,}4199 = 0{,}5801$$
   $$R_{\text{sec}} = 500\text{ kbps} \times 0{,}5801 \approx 290{,}1\text{ kbps}$$
   *Değerlendirme:* `290 kbps` güvenli anahtar hızı, `AES-256` simetrik anahtarlarını saniyede yüzlerce kez yenilemek için fazlasıyla yeterlidir (`ETSI GS QKD 014` arayüzüyle kurumsal şifreleyicilere beslenebilir). (Not: Zayıf koherent darbeli gerçek sistemlerde *decoy-state* düzeltmesi eklenir.)

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **PQC Algoritmaları ve Göç Mimarisi (%30):** FIPS 203/204/205, hibrit TLS 1.3, boyut/performans ödünleşimi ve CBOM.
2. **QKD Fiziği ve Ağ Standartları (%25):** BB84, Decoy-State, QBER, ETSI GS QKD 014 ve ITU-T Y.3800.
3. **Güvenlik Değerlendirme ve Yan Kanal Testi (%25):** ISO/IEC 23837, FIPS 140-3, AIS 20/31 ve Trojan-horse savunması.
4. **Yönetişim, HNDL Riski ve Uyumluluk (%20):** CNSA 2.0, ISO/IEC 27001 ve kritik altyapı düzenlemeleri.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **Kriptografik Envanter (CBOM) ve PQC Göç Planı:** Mevcut RSA/ECC kullanım noktaları ve HNDL risk puanlaması.
- [ ] **Hibrit TLS 1.3 Prototipi:** `X25519 + ML-KEM-768` el sıkışma boyutu, gecikme ve Wireshark/OpenSSL doğrulaması.
- [ ] **QKD Bağlantı Bütçesi Hesaplayıcısı:** Mesafe, fiber kaybı ve QBER'e bağlı güvenli anahtar hızı grafiği.
- [ ] **QRNG Sağlık Test Raporu:** NIST SP 800-90B `H_min` tahmini ve `RCT/APT` test çıktıları.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Kriptografi / Ağ Güvenliği Mühendisi | CBOM envanteri, PQC kütüphane entegrasyonu (liboqs/OpenSSL) ve TLS testi. |
| **Kıdemli (L5)** | Senior PQC / QKD Systems Engineer | Hibrit VPN/HSM mimarisi, ETSI QKD 014 entegrasyonu ve FIPS 140-3 testleri. |
| **Kurmay (L6)** | Lead Quantum-Safe Architect | Finans/savunma/telekom ağlarında çok düğümlü QKDN ve CNSA 2.0 geçiş liderliği. |
| **Başmimar (L7+)** | Principal Cryptographer / Security Fellow | Yeni nesil kuantum internet protokolleri ve uluslararası standart komitesi liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. **Harvest Now, Decrypt Later (HNDL)** tehdidi neden özellikle uzun gizlilik ömrüne (>10 yıl) sahip sağlık, savunma ve diplomatik veriler için acil PQC geçişi gerektirir?
2. `NIST FIPS 203 (ML-KEM)` ve `FIPS 204 (ML-DSA)` algoritmalarının klasik RSA/ECDSA'ya kıyasla açık anahtar ve imza boyutlarındaki artış ağ protokollerini (özellikle UDP/QUIC ve TLS el sıkışmasını) nasıl etkiler?
3. BB84 QKD sisteminde ideal durumda `%11` **QBER** eşiği aşıldığında güvenli anahtar üretimi neden tamamen durdurulur?
4. **ETSI GS QKD 014** standardı, QKD donanımını klasik ağ şifreleyicilerinden nasıl soyutlar?
5. Bir QRNG cihazında istatistiksel testlerden (`NIST SP 800-22` vb.) geçmek tek başına neden kriptografik yeterlilik kanıtı sayılmaz?

---

## Kaynakça

1. NIST (2024). *FIPS 203 (ML-KEM)*, *FIPS 204 (ML-DSA)* & *FIPS 205 (SLH-DSA)*.
2. ISO/IEC (2023). *ISO/IEC 23837-1 / -2: Information Security — Security Requirements, Test and Evaluation Methods for Quantum Key Distribution*.
3. ETSI. *ETSI GS QKD 004 / 014 / 015: Quantum Key Distribution (QKD) Application and SDN Interfaces*.
4. ITU-T. *Y.3800 Series: Overview on Networks Supporting Quantum Key Distribution*.
5. NIST (2018 / 2019). *SP 800-90B (Entropy Sources)* & *FIPS 140-3 (Security Requirements for Cryptographic Modules)*.
6. NSA (2022). *Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)*.
