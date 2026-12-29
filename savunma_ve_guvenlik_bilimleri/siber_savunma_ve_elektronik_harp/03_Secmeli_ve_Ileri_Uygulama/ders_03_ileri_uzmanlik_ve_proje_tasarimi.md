[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Bilişsel Elektronik Harp, RF-Siber Füzyon ve İleri Proje Tasarımı

### *Siber Savunma ve Elektronik Harp · Kademe 03 Ders ve Uygulama Modülü*

> *“Sabit tehdit kütüphaneleri bilinmeyen dalga formları karşısında kördür; yeni nesil savunma, spektrumda çevrimiçi öğrenen bilişsel döngüler gerektirir.”* — **Simon Haykin**

Modern harekât ve kritik altyapı savunması artık fiziksel elektromanyetik spektrum ile dijital paket ağlarını iki ayrı dünya olarak ele alamaz. Bir radar veya taktik telsiz aynı zamanda yazılım tanımlı bir ağ düğümüdür; bir ağ sızması ise RF vericisinin gücünü, frekans atlama düzenini veya anten yönelimini değiştirebilir. Bu yakınsama alanı **Siber ve Elektromanyetik Etkinlikler (CEMA)** olarak adlandırılır. Kademe 03 düzeyindeki bu ileri modül, sabit imzalara dayanan klasik elektronik destek (ED) ve siber tespit (IDS) sistemlerinin sınırlarını aşarak; bilişsel RF öğrenmesi, düşük yakalanma olasılıklı (LPI/LPD) haberleşme dayanıklılığı, aviyonik veri yolu güvenliği ve gerçek zamanlı **RF–Siber Korelasyon Motoru** tasarımının mimari ve nicel esaslarını sunar.

---

## 1. İleri Uzmanlaşma Odakları ve Teknoloji Ekosistemi

İleri düzey uzmanlaşma dört yüksek kaldıraçlı problem uzayında yoğunlaşır. İlk odak, bilinmeyen ve frekans çevikliğine sahip tehdit radarlarına karşı pekiştirmeli öğrenmeyle (RL) dinamik savunma tepkisi üreten **bilişsel spektrum adaptasyonudur**. İkinci odak, tespit edilebilirliği düşüren yayılı spektrum ve OFDM tabanlı **LPI/LPD dalga formlarının** gürültü tabanı altındaki sinyal-gürültü (SNR) performans sınırlarının incelenmesidir. Üçüncü ve dördüncü odaklar ise platform içi kritik veri yollarının (`MIL-STD-1553B`, `ARINC 429`, `CAN`) enjeksiyon anomalilerine karşı korunması ile taşıyıcı frekans kayması (CFO) ve I/Q dengesizliği gibi analog donanım kusurlarından yararlanan **fiziksel katman RF parmak izi doğrulamasıdır**.

| Uzmanlaşma Alanı | Çekirdek Problem Uzayı | Referans Teknoloji Yığını | Hedeflenen Çıktı |
| :--- | :--- | :--- | :--- |
| **Bilişsel Jamming & RL** | Bilinmeyen çevik radarlara karşı dinamik dalga formu seçimi | `PyTorch`, `Gymnasium`, `GNU Radio` | Q-learning / PPO tabanlı uyarlanabilir karıştırıcı |
| **LPI / LPD Dalga Formları** | Düşük yakalanma olasılıklı haberleşme ve radar tasarımı | `OFDM`, `FHSS/DSSS`, `USRP B210` | Gürültü altı tespit dirençli link prototipi |
| **Avionik & Taktik Veri Yolu Güvenliği** | `MIL-STD-1553B`, `ARINC 429`, `CAN` hatlarında enjeksiyon tespiti | `Scapy`, `Zeek`, `YARA`, Donanım TAP | Gerçek zamanlı bus anomali IDS motoru |
| **RF Parmak İzi & Siber-RF Köprüsü** | Cihaz donanım kusurlarından (CFO, I/Q dengesizliği) kimlik doğrulama | `SciPy`, `SoapySDR`, Spektrum Analizörü | Donanım tabanlı RF kimlik doğrulama sınıflandırıcısı |

<!-- uaos:gorsel -->
![Radar jamming and deception](../../../assets/lessons/radar_jamming_and_deception.webp)

> **🔎 Kavram Odağı · Radar jamming and deception** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Radar_jamming_and_deception)
>
> *Görsel: U.S. Air Force · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:AGM-88_and_AIM-9_on_Tornado.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Temeller ve Nicel Performans Sınırları

### 2.1. İşleme Kazancı (*Processing Gain*) ve Spektrum Dayanıklılığı
LPI/LPD sistemleri ile elektronik karşı-tedbirlere (EKT) dirençli haberleşmenin temel ölçütü yayılı spektrum **işleme kazancıdır ($G_p$)**:

$$G_p = \frac{B_{\text{RF}}}{R_b} \quad \implies \quad G_{p,\text{dB}} = 10 \log_{10}\!\left(\frac{B_{\text{RF}}}{R_b}\right)$$

Burada $B_{\text{RF}}$ yayılan RF bant genişliğini, $R_b$ ise bilgi bit hızını temsil eder. Geniş bir bant genişliği üzerine yayılan sinyal, dar bantlı karıştırıcıları veya gürültü tabanı üstünde arama yapan pasif algılayıcıları bastırarak negatif SNR bölgelerinde dahi çalışabilme kabiliyeti kazanır.

### 2.2. Neyman–Pearson Tespit ve Yanlış Alarm Dengesi
Bir RF–siber korelasyon motoru karar üretirken *tespit olasılığı ($P_d$)* ile *yanlış alarm olasılığı ($P_{fa}$)* arasında temel bir ödünleşimle karşılaşır. Karşılaştırma eşiği $\eta$ yükseltildiğinde yanlış alarmlar azalır ancak zayıf veya sinsi saldırılar kaçırılır. Beyaz Gauss gürültüsü altında enerji tabanlı basit bir algılayıcıda sistem performansı ROC (*Receiver Operating Characteristic*) eğrisiyle değerlendirilir; çoklu sensör füzyonunun amacı ise aynı düşük $P_{fa}$ (ör. $< 10^{-3}$) düzeyinde daha yüksek $P_d$ bölgesine çıkmaktır.

### 2.3. Açık Kaynak Araç Yığını
- **SDR & RF Simülasyon:** `GNU Radio`, `SoapySDR`, `gqrx`, `inspectrum`, `Liquid-DSP`
- **Ağ & Taktik Güvenlik:** `Suricata`, `Zeek`, `Wireshark`, `Ghidra` (Gömülü RF firmware tersine mühendislik)
- **Modelleme ve Doğrulama:** `NumPy`, `SciPy`, `MATLAB/Octave`, `PyTorch`

---

## 3. Adım Adım Vaka Analizi: Zaman-Senkronlu RF–Siber Anomali Korelasyonu

Bir taktik komuta merkezindeki sensör füzyon hattının laboratuvar testinde iki eşzamanlı olay yakalanmış olsun:
1. **Pasif RF Akışı (SDR / PDW):** `t = 12.400 s` anında bilinen bir haberleşme kanalında ortalama güç tabanı aniden $+14\text{ dB}$ yükselmiş ve normalde `120 µs` civarında olan çerçeve aralığında bozulmalar gözlenmiştir.
2. **Taktik Ağ Sensörü (Zeek / NetFlow):** `t = 12.422 s` anında (yani 22 ms sonra) aynı sektördeki bir ağ geçidi kontrol düğümünde yeniden iletim (retransmission) oranı %2'den %68'e fırlamış ve hemen ardından aynı iç IP adresinden alışılmadık sıklıkta yedek yönetim portuna periyodik bağlantılar (*C2 beacon* şüphesi) başlamıştır.

**Adım 1 — Zaman Eşitleme ve Bütçe Kontrolü:**
RF ve ağ sensörlerinin kendi yerel saatleri kayabilir (*clock drift*). İki akış `PTP (IEEE 1588)` veya GNSS disiplinli zaman damgasıyla hizalanmadan korelasyon yapılamaz. Örnek olayda $\Delta t = 22\text{ ms} \le 50\text{ ms}$ bütçesi içinde kaldığı için iki olay aynı korelasyon penceresine düşer.

**Adım 2 — Bileşik Yanlış Alarm Analizi:**
Eğer RF sensörü tek başına $P_{fa,\text{RF}} = 10^{-2}$ ve ağ sensörü tek başına $P_{fa,\text{NET}} = 10^{-2}$ yanlış alarm oranına sahipse, iki bağımsız sinyalin aynı 50 ms pencerede tesadüfen örtüşme olasılığı yaklaşık $10^{-2} \times 10^{-2} = 10^{-4}$ düzeyine geriler! Bu korelasyon, operatörün “alarm yorgunluğu” (*alert fatigue*) yaşamasını önler.

**Adım 3 — Mühendislik ve Karşı-Tedbir Yorumu:**
Salt ağ verisine bakan bir SOC analisti sorunu “donanım arızası veya kötü kablolama” sanabilir; salt spektruma bakan bir ED operatörü ise yalnızca yerel RF gürültüsü görür. Birleşik korelasyon motoru ise iki olay arasındaki zamansal nedenselliği işaretleyerek hem kanal değiştirme/süzme (*spectrum maneuver*) hem de ilgili ağ segmentinin izolasyonu ve paket incelemesi önerisini tek bir zaman çizelgesinde sunar.

---

## 4. Bitirme Projesi Tasarımı: CEMA Taktik Spektrum ve Ağ Korelasyon Motoru

Öğrenci, bir taktik komuta merkezindeki **pasif RF izleme (SDR)** ile **taktik IP ağ telemetrisini (Zeek)** tek bir zaman-senkronlu korelasyon motorunda birleştiren prototip tasarlar:

```mermaid
flowchart TB
    SDR["SDR Ön Uç\n(I/Q & PDW Akışı)"] --> FUSE["Zaman-Senkronlu\nCEMA Korelasyon Motoru"]
    NET["Taktik Ağ Sensörü\n(Zeek / NetFlow)"] --> FUSE
    FUSE --> DET1["RF Anomali\n(Sahte Baz İstasyonu / Jamming)"]
    FUSE --> DET2["Siber Anomali\n(C2 Beacon / ICS Komut Enjeksiyonu)"]
    DET1 & DET2 --> DASH["Karar Destek Panosu\n(Olay Zinciri & Karşı-Tedbir Önerisi)"]
```

### Değerlendirme Rubriği
1. **Yanlış Alarm Oranı ($P_{fa}$):** Sentetik karmaşık spektrum gürültüsünde $P_{fa} < 10^{-3}$ altında $\ge \%92$ tespit doğruluğu.
2. **Gecikme Bütçesi:** PDW çıkarımından uyarı üretimine kadar uçtan uca gecikme $\le 50\text{ ms}$.
3. **Tekrarlanabilirlik:** Docker/Python ortamında deterministik sentetik veri setiyle tam yeniden üretilebilir test raporu ve ablasyon analizi (salt RF vs. salt ağ vs. birleşik füzyon).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Derin öğrenme modeli, etiketli veri ve fiziksel sinyal bilgisi olmadan tüm yeni dalga formlarını çözer.”** Dağılım dışı (out-of-distribution) ortamlarda eğitimsiz modeller kolayca yüksek güvenli yanlış alarmlar üretir; ayrıca hasımlı RF saldırılarına (*adversarial jamming*) açıktır. En dayanıklı mimari klasik sinyal işleme ile hibrit makine öğrenmesinin birleşimidir.
2. **“RF parmak izi doğrulaması kriptografinin yerine geçer.”** Geçmez. Ortam sıcaklığı, çok yollu yayılım (multipath) ve alıcı ön-uç gürültüsü donanım özelliklerini kaydırabilir; RF parmak izi kriptografik kimlik doğrulamaya ek *derinlemesine savunma* katmanıdır.
3. **“Yüksek bant genişliğiyle her zaman düşük yakalanma olasılığı elde edilir.”** Yalnızca bant genişliği değil, yayın gücü kontrolü, yönlü anten hüzmesi ve görev çevrim süresi (burst duration) birlikte optimize edilmelidir.

---

## 6. Öz Değerlendirme Soruları

1. Bilgi bit hızı $R_b = 100\text{ kbps}$ olan bir bağlantı $B_{\text{RF}} = 10\text{ MHz}$ bant genişliğine yayıldığında elde edilen teorik işleme kazancı ($G_p$) kaç dB'dir? *(İpucu: $10 \log_{10}(B_{\text{RF}}/R_b)$.)*
2. Pasif RF ve taktik ağ sensörleri arasında **zaman senkronizasyonu** (ör. PTP/GNSS) bozulursa korelasyon motorunda ne tür yanlış çıkarımlar doğar? *(İpucu: Kaçırılan tespit veya ilgisiz olayları bağlama.)*
3. Yukarıdaki vaka çalışmasında bağımsız iki sensörün birleşiminin yanlış alarm oranını nasıl düşürdüğünü olasılık mantığıyla açıklayın ve “bağımsızlık” varsayımının ne zaman bozulabileceğini tartışın. *(İpucu: Ortak elektrik/çevre paraziti.)*
4. Bir avionik veya endüstriyel `CAN / MIL-STD-1553B` veri yolunda neden klasik Ethernet güvenlik duvarları tek başına uygulanamaz? *(İpucu: Deterministik gerçek zamanlı gecikme kısıtları ve şifresiz/hafif protokol yapısı.)*
5. Bitirme projesi rubriğinde istenen **ablasyon analizinde** (*salt RF vs. salt ağ vs. birleşik*) hangi karşılaştırma grafiği füzyonun gerçek katkısını en net kanıtlar? *(İpucu: Üç yöntemin ROC eğrilerini aynı grafikte çizmek.)*

---

## Kaynakça

- **S. Haykin** — *Cognitive Dynamic Systems / Cognitive Radio*: Bilişsel RF döngüsü ve çevrimiçi adaptasyon temelleri.
- **D. Adamy** — *EW 101 / EW 102 / EW 104* (Artech House): Elektronik harp, ED/EKT ve modern RF mühendisliği klasikleri.
- **G. W. Stimson** — *Introduction to Airborne Radar*: Radar sinyali, PDW ve algılama kuramı.
- **P. E. Pace** — *Detecting and Classifying Low Probability of Intercept Radar* (Artech House): LPI/LPD dalga formları ve zaman-frekans analizi.
- **J. G. Proakis & M. Salehi** — *Digital Communications* (McGraw-Hill): Yayılı spektrum, OFDM ve gürültü altında tespit sınırları.
