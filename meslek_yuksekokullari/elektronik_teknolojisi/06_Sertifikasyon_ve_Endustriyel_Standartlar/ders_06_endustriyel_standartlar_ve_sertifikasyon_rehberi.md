[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Elektronik Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Elektronik Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Elektronik Teknolojisi** önlisans programındaki analog/dijital devreler, mikrodenetleyiciler, PCB tasarım ve lehimleme, güç elektroniği, ölçüm cihazları ve arıza teşhisi birikimini; uluslararası IPC/IEC/CE standartlarına, ESD disiplinine ve doğrulanabilir bir teknik portfolyoya dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon / Direktif | Yetkili Kurum | Kapsam, Sınıf ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Elektronik Montaj Kabulü** | **IPC-A-610 (Sınıf 1 / 2 / 3)** | IPC | PCB ve lehim bağlantılarının görsel kabul kriterleri (Sınıf 1 tüketici, Sınıf 2 endüstriyel, Sınıf 3 yüksek güvenilirlik — savunma/medikal/havacılık). |
| **Lehimleme Gereksinimleri** | **IPC J-STD-001** | IPC | THT ve SMD lehimleme süreç kontrolü, flux kalıntısı, kurşunsuz alaşım (SAC305) ve operatör sertifikasyonu. |
| **ESD (Elektrostatik Deşarj) Koruması** | **IEC 61340-5-1 / ANSI/ESD S20.20** | IEC / ESDA | EPA (ESD Korumalı Alan) kurulumu, topraklı bileklik (1 MΩ seri direnç), antistatik mat, iyonizer ve paketleme standartları. |
| **CE, Elektriksel Güvenlik & EMC** | **LVD (2014/35/AB) & EMC (2014/30/AB)** | AB / Sanayi Bak. | Alçak gerilim emniyeti, elektromanyetik uyumluluk (ışıma/bağışıklık) ve piyasaya arz öncesi CE uygunluk beyanı. |
| **Çevre ve Zararlı Madde Kısıtı** | **RoHS 2/3 & WEEE / AEEE Yönetmeliği** | AB / ÇŞİDB | Kurşun (Pb), cıva, kadmiyum ve bazı alev geciktiricilerin kısıtlanması; elektronik kart/pil atıklarının ayrı toplanması. |
| **Elektrik Tesisat ve Makine Emniyeti** | **TS EN 60204-1 & IEC 60364** | TSE / IEC | Pano topraklama, kaçak akım koruması (RCD), kablo kesiti, izolasyon testi ve acil durdurma devreleri. |
| **Mesleki Yeterlilik & Kalite** | **MYK Elektrik/Elektronik Yeterlilikleri & ISO 9001** | MYK / ISO | Endüstriyel bakım-onarım, kalibrasyon (ISO/IEC 17025) ve üretim hattı kalite takibi. |
| **İş Sağlığı ve Güvenliği** | **6331 Sayılı Kanun, ISO 45001 & LOTO** | ÇSGB / ISO | Yüksek gerilim kondansatör deşarjı, lehim dumanı emişi, izolasyon eldiveni ve kilitleme-etiketleme prosedürü. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Yol Haritası

Savunma sanayii, otomotiv elektroniği, beyaz eşya, PCB üretim (EMS) fabrikaları, medikal cihaz servisleri ve Ar-Ge laboratuvarları için çalışma dağılımı:

1. **Devre Analizi, Ölçüm ve Arıza Teşhisi (%30):** Osiloskop (prob 10× kompanzasyonu, tetikleme), multimetre, LCR metre, mantık analizörü, şematik okuma, termal kamera ve kök neden bulma.
2. **PCB Tasarımı, SMD/THT Lehimleme ve IPC (%25):** KiCad/Altium katman ve iz genişliği kuralları, *Gerber/BOM/Pick&Place* üretimi, sıcak hava istasyonu, *reflow* profili ve IPC-A-610 görsel kontrolü.
3. **Güç Elektroniği, Gömülü Sistemler ve EMC (%25):** Doğrultucu/SMPS, buck-boost topolojileri, STM32/ESP32/Arduino, UART/SPI/I2C protokolleri, *decoupling* kapasitörleri, topraklama ve gürültü azaltma.
4. **ESD, RoHS, LOTO ve Kalite (%20):** EPA günlük bileklik/ayakkabı testi, lehim dumanı ve flux güvenliği (SDS), kurşunsuz yeniden işleme (*rework*) ve kalibrasyon etiket takibi.

---

## 3. Uygulamalı Hesaplama ve PCB / Arıza Test Kontrol Listesi

### A. Seri LED Sürücü Direnci ve Güç Kaybı Hesabı
**Senaryo:** **24 V DC** güç kaynağından seri bağlı **3 adet** beyaz LED ($V_f = 3,2\text{ V}$ her biri) sürülecektir. Hedef akım **$I = 20\text{ mA}$ ($0,02\text{ A}$)**’dir. (a) Gerekli seri direnç değerini (en yakın E24 standart değeriyle), (b) direnç üzerindeki güç kaybını hesaplayıp güvenli watt sınıfını seçiniz.

**Çözüm:**
1. **Toplam LED İleri Gerilimi:**
   $$V_{\text{LED,top}} = 3 \times 3,2 = \mathbf{9,6\text{ V}}$$
2. **Direnç Üzerindeki Gerilim ve Direnç Değeri:**
   $$V_R = 24 - 9,6 = \mathbf{14,4\text{ V}} \implies R = \dfrac{V_R}{I} = \dfrac{14,4}{0,02} = \mathbf{720\ \Omega}$$
   - **Standart Seçim:** E24 serisinde en yakın güvenli üst değer **750 Ω**’dur ($I_{\text{gerçek}} = 14,4 / 750 = \mathbf{19,2\text{ mA}}$).
3. **Direnç Güç Kaybı ve Güç Sınıfı (en az %50–100 güvenlik payı / *derating*):**
   $$P_R = I^2 \cdot R = (0,0192)^2 \times 750 \approx \mathbf{0,276\text{ W}}$$
   - **Seçim:** Standart 0,25 W (1/4 W) direnç **aşırı ısınır**! Bu nedenle en az **0,5 W (1/2 W)** veya endüstriyel güvenilirlik için **1 W** direnç seçilmelidir.

### B. Kart Enerjilendirme Öncesi & ESD Kontrol Listesi
- [ ] **ESD Hazırlığı:** Antistatik mat topraklandı, bileklik direnci test istasyonunda **0,75–35 MΩ** aralığında geçti.
- [ ] **Görsel & Kısa Devre Testi (Enerjisiz):** IPC-A-610 kapsamında lehim köprüsü, soğuk lehim ve ters kutuplu kondansatör/diyot yok; `VCC–GND` arası ohm/diyot modunda kısa devre yok.
- [ ] **Akım Sınırlı İlk Çalıştırma:** Laboratuvar güç kaynağı önce beklenen akımın biraz üzerine (ör. 100 mA) sınırlandırılarak enerji verildi.
- [ ] **EMC & Dokümantasyon:** Test noktası gerilimleri, osiloskop dalga şekilleri ve seri numarası servis raporuna işlendi.

---

## 4. Profesyonel Portfolyo ve Belgelendirme Kontrol Listesi

- [ ] **PCB Tasarım Paketi (KiCad/Altium):** Şematik, 2/4 katmanlı yerleşim, Gerber, BOM ve 3D önizleme dosyaları.
- [ ] **Arıza Teşhisi Vaka Föyü (5 Kart):** Belirti, ölçüm değeri (V/Ω/dalga şekli), bozuk bileşen ve düzeltici aksiyon raporu.
- [ ] **Mikrodenetleyici / Sensör Prototipi:** Kaynak kodu + devre şeması + osiloskop/seri monitör doğrulama ekran görüntüsü.
- [ ] **Kalibrasyon & ESD Günlük Takip Şablonu:** Multimetre/osiloskop/havya ucu sıcaklık doğrulama çizelgesi.

---

## 5. Kariyer Merdiveni ve DGS Geçiş Seçenekleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Elektronik Teknisyeni/Teknikeri, Kart Test ve Lehimleme Operatörü | SMD/THT montaj, fonksiyonel test, temel ölçüm ve arıza kaydı. |
| **Deneyimli (2–5 yıl)** | Ar-Ge Prototip Teknikeri, Servis/Kalibrasyon Uzmanı, Kalite Kontrol (IPC) | PCB revizyon, SMPS/gömülü sistem hata ayıklama, EMC ön test ve kök neden analizi. |
| **Yönetici (5+ yıl)** | Elektronik Test/Bakım Şefi, EMS Üretim/Kalite Lideri | Hat verimliliği, test fikstürü tasarımı, ISO/IPC denetimi ve ekip yönetimi. |
| **DGS / Lisans Geçişi** | Elektrik-Elektronik Mühendisliği, Elektronik ve Haberleşme Müh., Mekatronik Müh. | ÖSYM DGS ile lisans tamamlama (güncel kılavuz esastır). |

---

## 6. Öz Değerlendirme Soruları

1. **IPC-A-610 Sınıf 3** ile **Sınıf 2** arasındaki temel fark nedir?
   - *Yanıt İpucu:* Sınıf 2 genel endüstriyel/sürekli hizmet ürünleri içindir; Sınıf 3 ise kesinti/arızanın kabul edilemediği savunma, havacılık ve kritik yaşam destek sistemleri için en katı lehim/montaj toleranslarını şart koşar.
2. ESD bilekliğinde neden **1 MΩ** seri direnç bulunur?
   - *Yanıt İpucu:* Statik yükün güvenli yavaşlıkta toprağa akmasını sağlarken, teknikerin yanlışlıkla şebeke/yüksek gerilime dokunması durumunda ölümcül elektrik çarpmasını sınırlamak için.
3. Kurşunsuz lehimde (**SAC305**) erime sıcaklığı klasik kurşunlu (Sn63/Pb37) lehime göre nasıl değişir?
   - *Yanıt İpucu:* Klasik Sn63/Pb37 yaklaşık **183 °C**’de erirken, kurşunsuz SAC305 yaklaşık **217–220 °C**’de erir; daha yüksek ısı profili ve dikkatli termal kontrol gerekir.
4. **0,276 W** güç harcayan bir direnç için neden **0,25 W** yerine en az **0,5 W – 1 W** seçilir?
   - *Yanıt İpucu:* Güvenli güç düşümü (*derating*); aşırı ısınma, direnç değeri kayması, PCB yanığı ve erken arızayı önlemek için.
5. **EMC** uyumluluğunda bir PCB üzerinde her IC’nin besleme pinine yakın konulan **100 nF seramik *decoupling* kapasitörünün** görevi nedir?
   - *Yanıt İpucu:* Yüksek frekanslı anahtarlama akım darbelerini yerel olarak karşılayıp besleme hattındaki gürültüyü ve elektromanyetik ışımayı bastırmak.

---

## Kaynakça

- IPC. *IPC-A-610 Acceptability of Electronic Assemblies* ve *IPC J-STD-001 Requirements for Soldered Electrical and Electronic Assemblies*.
- IEC. *IEC 61340-5-1 (Protection of Electronic Devices from Electrostatic Phenomena)* ve *EN 60204-1*.
- Avrupa Birliği. *LVD (2014/35/EU)*, *EMC (2014/30/EU)*, *RoHS (2011/65/EU)*.
- T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı. *Atık Elektrikli ve Elektronik Eşyaların Yönetimi Hakkında Yönetmelik*.
- T.C. Mevzuat Bilgi Sistemi. *6331 Sayılı İş Sağlığı ve Güvenliği Kanunu* ve *ISO 9001:2015*.
