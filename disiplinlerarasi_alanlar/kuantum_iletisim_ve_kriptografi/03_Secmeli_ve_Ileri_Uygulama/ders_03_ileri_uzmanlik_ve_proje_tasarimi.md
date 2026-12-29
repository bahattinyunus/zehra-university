[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Kuantum İletişim ve Kriptografi: İleri Uzmanlık ve Proje Tasarımı
### *Kuantum İletişim ve Kriptografi · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Kuantum İletişim ve Kriptografi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya fiziksel kanal kısıtları, yan kanal riskleri ve standardizasyon gereksinimleri altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Teknik Bağlam

Shoar algoritmasının 1994'te RSA ve eliptik eğri gibi açık anahtarlı kriptosistemlerin gelecekteki hata toleranslı kuantum bilgisayarlarca kırılabileceğini göstermesi, modern siber güvenliği iki tamamlayıcı mühendislik hattına yöneltmiştir: (1) klasik donanım üzerinde çalışan matematiksel temelli **Kuantum-Sonrası Kriptografi (PQC — ör. NIST ML-KEM / ML-DSA)** ve (2) güvenliğini hesaplama zorluğuna değil fizik yasalarına (*kopyalamama teoremi*, *ölçüm bozulması*) dayandıran **Kuantum Anahtar Dağıtımı (QKD — BB84, E91, CV-QKD)**.

Kademe 03 proje tasarımında amaç ideal laboratuvar denklemlerini kâğıt üzerinde tekrarlamak değil; **fiber zayıflaması, dedektör karanlık sayımı, sonlu anahtar etkileri, kimlik doğrulama zorunluluğu ve klasik-kuantum hibrit geçiş maliyetini** birlikte modelleyen savunulabilir bir mimari üretmektir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **QKD Protokolleri & Bilgi Kuramı** | BB84, tuzak durumlu (*decoy-state*) BB84, sonlu anahtar güvenliği ve hata düzeltme | QBER–gizli anahtar hızı analiz raporu ve simülasyon |
| **Hibrit Sistem & PQC Göç Mimarisi** | ML-KEM / klasik ECDH hibrit TLS entegrasyonu ve kripto-çeviklik (*crypto-agility*) | Açık kaynak prototip ve göç yol haritası |
| **Kanal Ölçümü, Eval & Yan Kanal Testi** | Fiber kayıp karakterizasyonu, dedektör körleme saldırıları ve PRNG denetimi | Kıyaslama ve zafiyet test paketi |
| **Yönetişim, Standart & Politika** | ETSI QKD / NIST PQC uyumu, “şimdi topla sonra çöz” (HNDL) risk yönetimi | Kurumsal geçiş ve risk çerçevesi |

---

## 2. Ödünleşim (Trade-Off), Biçimsel Modeller ve Tasarım Doğrulama Çerçevesi

İleri düzey **Kuantum İletişim ve Kriptografi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedef mesafede yeterli gizli anahtar hızı (bps) veya düşük gecikme sağlanıyor mu? | Link bütçesi ve sonlu anahtar simülasyonu |
| **Güvenilirlik / Risk** | QBER sıçramaları, yan kanal sızıntıları ve kimlik doğrulama riski yönetiliyor mu? | Stres testi, FMEA ve tehdit modeli analizi |
| **Maliyet / Kaynak** | Soğutmalı dedektör (SNSPD), karanlık fiber veya işlemci yükü bütçeye uyuyor mu? | TCO/maliyet tablosu ve PQC alternatifi analizi |
| **Etik / Sürdürülebilirlik** | Yasal uyumluluk, kritik altyapı güvenliği ve enerji tüketimi kabul edilebilir mi? | Mevzuat, gizlilik ve yaşam döngüsü kontrolü |

### Optik Kanal Zayıflaması ve BB84 Asimptotik Gizli Anahtar Hızı
Tek-modlu standart optik fiberde ($\alpha \approx 0.2\ \text{dB/km}$, $1550\ \text{nm}$) iletim olasılığı mesafe ($L$) ile üstel olarak azalır:

$$\eta_{\text{ch}}(L) = 10^{-\alpha L / 10}$$

Asimptotik BB84 protokolünde kuantum bit hata oranı ($Q$ / QBER) altında birim eleme (*sifted*) bit başına elde edilebilecek gizli anahtar kesri (Shor–Preskill sınırı):

$$r = \max\left(0,\; 1 - f_{\text{EC}} H_2(Q) - H_2(Q)\right)$$

Burada $H_2(x) = -x\log_2 x - (1-x)\log_2(1-x)$ ikili Shannon entropisi, $f_{\text{EC}} \approx 1.1\text{–}1.2$ ise hata düzeltme verimsizlik katsayısıdır. İdeal durumda ($f_{\text{EC}}=1$) $Q \approx 11.0\%$ eşiğinde gizli anahtar hızı sıfıra iner; gerçekçi $f_{\text{EC}}=1.16$ için bu eşik yaklaşık $9.5\%$ düzeyindedir.

---

## 3. Adım Adım İleri Tasarım ve Link Bütçesi Atölyesi

**Proje Senaryosu:** İki veri merkezi arasında $L = 50\ \text{km}$ uzunluğunda karanlık fiber hat ($\alpha = 0.20\ \text{dB/km}$) üzerinden BB84 tabanlı anahtar yenileme hattı planlanmaktadır. Darbe tekrar hızı $R_{\text{pulse}} = 100\ \text{MHz}$, zayıf lazer kaynak ortalama foton sayısı $\mu = 0.5$, dedektör verimi $\eta_{\text{det}} = 0.20$, dahili optik kayıp $3\ \text{dB}$ ($\eta_{\text{opt}} \approx 0.50$), baz eşleşme oranı $q = 0.5$, ölçülen $Q = 0.035$ (%3.5) ve $f_{\text{EC}} = 1.16$ verilmiştir. İkili entropi $H_2(0.035) \approx 0.219\ \text{bit}$'tir. Beklenen asimptotik gizli anahtar hızını ($R_{\text{key}}$) hesaplayınız.

**Adım 1 — Kanal ve Toplam İletim Olasılığı:**
- Fiber kaybı: $0.20 \times 50 = 10\ \text{dB} \implies \eta_{\text{ch}} = 10^{-10/10} = 0.10$
- Toplam sistem geçirgenliği:
  $$\eta_{\text{tot}} = \eta_{\text{ch}} \cdot \eta_{\text{opt}} \cdot \eta_{\text{det}} = 0.10 \times 0.50 \times 0.20 = 0.010\ (\%1.0)$$

**Adım 2 — Eleme (*Sifted*) Anahtar Hızı:**
Tek yönlü yaklaşık yaklaşım ile:

$$R_{\text{sift}} \approx R_{\text{pulse}} \cdot q \cdot \mu \cdot \eta_{\text{tot}} = 10^8 \times 0.5 \times 0.5 \times 0.010 = 2.5 \times 10^5\ \text{bit/s} = 250\ \text{kbps}$$

**Adım 3 — Gizli Anahtar Kesri ve Net Hız:**

$$r = 1 - (1.16 + 1) H_2(0.035) = 1 - 2.16 \times 0.219 = 1 - 0.473 = 0.527\ \text{bit/sifted bit}$$

$$R_{\text{key}} = R_{\text{sift}} \cdot r = 250\,000 \times 0.527 \approx 131.8\ \text{kbps}$$

*(Not: Gerçekçi tasarımda çoklu-foton saldırısına — PNS — karşı tuzak durumlu BB84, sonlu anahtar düzeltmesi ve karanlık sayım katkısı ayrıca modellenmelidir.)*

**Adım 4 — Hibrit Mimari Kararı:**
$131.8\ \text{kbps}$ hız, AES-256 oturum anahtarlarının saniyede yüzlerce kez yenilenmesi için fazlasıyla yeterlidir; ancak **QKD tek başına kimlik doğrulama sağlamaz** ve nokta-nokta karanlık fiber gerektirir. Bu nedenle proje çıktısında kimlik doğrulama ve geniş alan ağı erişimi için **PQC (ML-DSA / ML-KEM) ile hibrit katman** önerilir.

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam, Tehdit Modeli ve Kısıt Belgesi (Hafta 1–2):** HNDL varlık ömrü, mesafe/fiber özellikleri, başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** Tuzak durumlu QKD, CV-QKD ve salt PQC yaklaşımları maliyet, olgunluk ve güvenlik matrisiyle karşılaştırılır.
3. **Prototip, Simülasyon ve Yan Kanal Doğrulaması (Hafta 6–11):** QBER/sonlu anahtar simülatörü veya hibrit TLS laboratuvar demosu stres testleriyle revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir kod/veri ve yönetici özeti jüri değerlendirmesine sunulur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“QKD Mutlak ve Kırılamaz Güvenlik Verir” Yanılgısı:** Bilgi-kuramsal güvenlik yalnızca ideal matematiksel model içindir. Gerçek cihazlarda dedektör körleme, zamanlama yan kanalı, kusurlu rastgele sayı üreteci ve **güvenilen düğüm (*trusted node*)** tekrarlayıcıları ciddi saldırı yüzeyi oluşturur.
2. **“QKD ile Kimlik Doğrulama Gerekmez” Yanılgısı:** Kimlik doğrulamalı klasik kanal olmadan bir araya giren saldırgan (*man-in-the-middle*) hem gönderici hem alıcıyla ayrı ayrı kusursuz QKD oturumu kurabilir.
3. **“PQC Tamamen Risk-Sizdir” Yanılgısı:** Kafes tabanlı algoritmalar henüz RSA kadar uzun kriptanaliz geçmişine sahip değildir; bu nedenle kritik sistemlerde klasik + PQC **hibrit şifreleme** ve kripto-çeviklik önerilir.
4. **“Kuantum Bilgisayarlar Simetrik Şifreleri (AES-256) Tamamen Kırar” Yanılgısı:** Grover algoritması simetrik aramada yalnızca karekök hızlanma sağlar; AES-256 etkin güvenliği kuantum saldırgana karşı da yaklaşık 128-bit düzeyinde korur.

---

## 6. Öz Değerlendirme Soruları

1. Optik fiber uzunluğu $50\ \text{km}$'den $100\ \text{km}$'ye çıkarıldığında ($\alpha = 0.20\ \text{dB/km}$) kanal geçirgenliği ($\eta_{\text{ch}}$) kaç kat düşer?
   *İpucu: Ek $10\ \text{dB}$ kaybın $1/10$ faktörüne karşılık geldiğini hesaplayınız.*
2. Yukarıdaki BB84 örneğinde $Q$ %3.5'ten %10.0'a ($H_2(0.10)\approx 0.469$) çıkarsa $f_{\text{EC}} = 1.16$ için gizli anahtar üretilebilir mi?
   *İpucu: $1 - 2.16 \times 0.469$ işaretini kontrol ediniz.*
3. Zayıf lazer darbelerinde çoklu foton oluşumu neden **Foton Sayısı Bölme (PNS)** saldırısına kapı açar ve tuzak durumlu (*decoy-state*) yöntem bunu nasıl engeller?
   *İpucu: Farklı yoğunluklardaki ($\mu, \nu$) darbelerin kanal geçirgenliğinin karşılaştırılmasını açıklayınız.*
4. “Şimdi Topla, Sonra Çöz” (HNDL) tehdidi hangi tür veriler için bugün acil göç planlaması gerektirir?
   *İpucu: Mosca teoremi ($X + Y > Z$) üzerinden gizlilik ömrünü değerlendiriniz.*
5. Kuantum güvenli mimaride *crypto-agility* (kripto-çeviklik) neden uzun vadeli bir yazılım mühendisliği zorunluluğudur?
   *İpucu: Bir algoritmanın gelecekte zayıflaması durumunda kod tabanını yeniden yazmadan değişim yapılabilmesini tartışınız.*

---

## 7. Önerilen İleri Araç Yığını

- **Hesaplama & Simülasyon:** `Python`, `QuTiP`, `Qiskit/Cirq`, `OpenSSL / liboqs (OQS)`, `Git`
- **Eval & Takip:** `pytest`, `Docker`, `Benchmarks`, `NIST ACVP`
- **Literatür & Standartlar:** `arXiv (quant-ph / cs.CR)`, `NIST PQC`, `ETSI QKD`, `Zotero`, `LaTeX`

---

## Kaynakça

- **M. A. Nielsen & I. L. Chuang** — *Quantum Computation and Quantum Information*, Cambridge University Press.
- **V. Scarani et al.** — *The security of practical quantum key distribution*, Reviews of Modern Physics (2009).
- **C. H. Bennett & G. Brassard** — *Quantum cryptography: Public key distribution and coin tossing* (BB84, 1984).
- **NIST** — *FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA)* Standartları (2024).
- **M. Mosca** — *Cybersecurity in an Era with Quantum Computers: Will We Be Ready?*, IEEE Security & Privacy (2018).
- **ETSI** — *GS QKD Series (Quantum Key Distribution Standards)*.
