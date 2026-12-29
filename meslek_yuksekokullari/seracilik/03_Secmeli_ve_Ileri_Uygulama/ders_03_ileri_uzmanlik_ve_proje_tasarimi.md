[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Seracılık: İleri Uzmanlık ve Proje Tasarımı
### *Seracılık · Kademe 03 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Seracılık** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar. Modern örtü altı yetiştiricilik (tünel sera, cam sera, topraksız kültür/hidroponik), yalnızca bitki bakımı değil; **mikroiklim mühendisliği, ısı ve nem dengesi, hassas fertirigasyon (EC/pH), entegre zararlı yönetimi (IPM) ve enerji-su ekonomisinin** eşzamanlı optimize edildiği kontrollü çevre tarımıdır. Kademe 03 aşamasında öğrenci, veriye dayalı, ölçülebilir ve kârlı bir sera üretim/otomasyon projesi tasarlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hassas Sera & Otomasyon** | Sıcaklık/nem/VPD sensörü, otomatik havalandırma ve damla/fertirigasyon kontrolü | IoT/Arduino izleme şeması ve verim-enerji optimizasyon raporu |
| **Çeşit, Islah & Yetiştirme** | Verimli/hastalık dayanıklı hibrit çeşit, aşılı fide ve dikim sıklığı denemeleri | Kontrollü deneme tasarımı ve istatistiksel karşılaştırma raporu |
| **Sürdürülebilir & Biyolojik Üretim** | Faydalı böcek (IPM), organik/İyi Tarım (GAP), yağmur suyu hasadı ve termal perde | Kalıntısız üretim ve İyi Tarım / Organik geçiş planı |
| **Hasat Sonrası & Soğuk Zincir** | Ön soğutma, paketleme, raf ömrü, izlenebilirlik ve gıda güvenliği | HACCP planı, hasat-kayıp tablosu ve izlenebilirlik dosyası |

<!-- uaos:gorsel -->
![Tünel sera](../../../assets/lessons/polytunnel.webp)

> **🔎 Kavram Odağı · Tünel sera** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Polytunnel)
>
> *Görsel: Val Vannet · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Polytunnel_Balhungie.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Seracılık** projelerinde yüksek verim uğruna ısıtma maliyetini veya pestisit kalıntısını kontrolsüz artırmak işletmeyi batırır. Bu nedenle dört temel kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | $\text{kg/m}^2$ verim, kalite sınıfı ve erken hasat hedefi tutturuluyor mu? | Pilot parsel ölçümü, önceki dönem kıyaslaması ve B/C oranı |
| **Güvenilirlik / Risk** | Don, aşırı nem (Botrytis), tuzlanma veya pompa arızası yönetiliyor mu? | Alarm eşikleri, FMEA, yedek enerji/su ve stres senaryosu |
| **Maliyet / Kaynak** | Yakıt/elektrik, su, gübre, işçilik ve örtü yenileme bütçesi korunuyor mu? | $\text{kWh/kg}$ enerji ve $\text{L/kg}$ su maliyeti analizi |
| **Etik / Sürdürülebilirlik** | Kalıntısız ürün (MRL), yeraltı suyu koruma ve plastik atık yönetiliyor mu? | GlobalGAP / İyi Tarım mevzuat kontrolü ve drenaj geri dönüşümü |

### Sera Isı Kaybı ve Buhar Basıncı Açığı (VPD) İlkeleri
Kış dönemi ısıtma bütçesinin temeli sera örtüsünden olan ısı kaybıdır:

$$Q = U \cdot A \cdot (T_{\text{iç}} - T_{\text{dış}})$$

Burada $Q$ ısı kaybını ($\text{W}$), $U$ genel ısı transfer katsayısını ($\text{W/(m}^2\cdot\text{K)}$; tek kat PE film $\sim 6$–$7$, çift kat şişme PE/termal perdeli $\sim 3{,}5$–$4{,}5$), $A$ örtü yüzey alanını ($\text{m}^2$) ifade eder. Bitkinin terleme ve besin alım dengesi ise sıcaklık ve bağıl neme ($RH$) bağlı **Buhar Basıncı Açığı (VPD)** ile yönetilir:

$$\text{VPD} = e_s(T) \cdot \left(1 - \frac{RH}{100}\right)$$

Burada $e_s(T)$ o sıcaklıktaki doygun buhar basıncıdır ($\text{kPa}$). Çoğu sera sebzesinde (domates, biber, hıyar) vejetatif-generatif ideal bant kabaca **0,8–1,2 kPa** aralığındadır.

---

## 3. Uygulamalı Proje Süreç Mimarisi

```mermaid
flowchart LR
    A["İklim Verisi, Ürün & Pazar Kapsamı"] --> B["Isı, Su, EC/pH & VPD Modeli"]
    B --> C["Alternatif Örtü / Otomasyon Matrisi"]
    C --> D["Prototip: Sensör, Sulama & IPM Planı"]
    D --> E["Pilot Ölçüm, Kalıntı & Risk Testi"]
    E --> F["Ekonomik Analiz, Rapor & Savunma"]
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Sera tipi, toplam taban/örtü alanı, hedef ürün, yetiştirme takvimi, minimum iç sıcaklık, su kalitesi (başlangıç EC/pH) ve yatırım tavanı belirlenir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki teknik seçenek (ör. tek kat PE vs. çift kat/termal perdeli örtü; zamanlayıcılı sulama vs. VPD/drenaj kontrollü fertirigasyon) yatırım geri dönüş süresiyle kıyaslanır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Fertirigasyon reçetesi, ısı yükü tablosu, sensör yerleşim/alarm şeması (Arduino/LoRa veya mevcut kontrolcü) ve haftalık gözlem/IPM günlüğü oluşturulur.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, enerji/su/maliyet tabloları, HACCP/İyi Tarım kontrol listesi ve yönetici özeti sunulur.

---

## 5. Adım Adım Çözümlü Sera Tasarım Vakası

**Vaka:** **500 m² taban alanlı** bir plastik tünel seranın toplam örtü yüzey alanı **$A = 850\ \text{m}^2$**'dir. Soğuk bir kış gecesinde dış sıcaklık **$T_{\text{dış}} = 2\,^\circ\text{C}$** iken domates bitkisi için minimum iç sıcaklık **$T_{\text{iç}} = 14\,^\circ\text{C}$** tutulacaktır. İki örtü/yalıtım seçeneği inceleniyor:
- *Alternatif A:* Tek kat PE film ($U_A = 6{,}5\ \text{W/(m}^2\cdot\text{K)}$)
- *Alternatif B:* Tek kat PE + gece çekilen **termal perde** ($U_B = 4{,}0\ \text{W/(m}^2\cdot\text{K)}$)
Ayrıca gündüz sera içi sıcaklık **24 °C** ($e_s(24\,^\circ\text{C}) \approx 2{,}98\ \text{kPa}$) ve bağıl nem **$RH = \%85$** ölçüldüğünde VPD değeri değerlendirilecektir.

**Adım 1 — Isı Kaybı Karşılaştırması ($\Delta T = 14 - 2 = 12\,^\circ\text{C}$):**
- *Alternatif A:*
$$Q_A = 6{,}5 \times 850 \times 12 = 66.300\ \text{W} = 66{,}3\ \text{kW}$$
- *Alternatif B (Termal perde):*
$$Q_B = 4{,}0 \times 850 \times 12 = 40.800\ \text{W} = 40{,}8\ \text{kW}$$
Termal perde yalnızca bu koşulda anlık ısı kaybını **$25{,}5\ \text{kW}$ (%38,5)** düşürür. 10 saatlik soğuk gecede tasarruf edilen ısı enerjisi **255 kWh** olur.

**Adım 2 — Gündüz VPD ve Hastalık Riski Analizi:**
$$\text{VPD} = 2{,}98 \times \left(1 - \frac{85}{100}\right) = 2{,}98 \times 0{,}15 \approx 0{,}45\ \text{kPa}$$
0,45 kPa **çok düşüktür** (hava neme doymaya yakındır). Bu durumda bitkinin terlemesi ve kalsiyum taşınımı (çiçek burnu çürüklüğü riski) yavaşlar, yaprakta çiy yoğunlaşarak *Botrytis cinerea* (kurşuni küf) riski hızla yükselir.

**Adım 3 — Müdahale Planı:**
Kademeli çatı havalandırması ve sirkülasyon fanları devreye alınarak bağıl nem %65 civarına çekildiğinde $\text{VPD} = 2{,}98 \times 0{,}35 \approx 1{,}04\ \text{kPa}$ ile ideal bölgeye ulaşılır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Sera ne kadar sıcak ve nemli olursa bitki o kadar hızlı büyür."** Yanlıştır. Aşırı nem (düşük VPD) terlemeyi durdurup mantari hastalıkları patlatır; aşırı sıcaklık (çok yüksek VPD) ise stoma kapanmasına ve çiçek dökülmesine yol açar.
- **"Topraksız tarımda hiç hastalık çıkmaz."** Yanlıştır. Toprak kaynaklı zararlılar azalsa da kök bölgesinde *Pythium* veya su/besin kaynağı kaynaklı bakteriyel hastalıklar hızla yayılabilir; hijyen ve drenaj kontrolü zorunludur.
- **"Daha yüksek EC (gübre konsantrasyonu) her zaman daha yüksek verim sağlar."** Yanlıştır. Optimum EC aşıldığında ozmotik stres nedeniyle bitki su çekemez, yaprak kenarları yanar ve toplam verim düşer.
- **"Havalandırma yalnızca sıcaklığı düşürmek için açılır."** Yanlıştır. Havalandırma aynı zamanda fazla nemi atmak ve bitkilerin fotosentez için tükettiği $\text{CO}_2$'yi yenilemek için kullanılır.

---

## 7. Öz Değerlendirme Soruları

1. **Isı Kaybı Hesabı:** $U = 5{,}0\ \text{W/(m}^2\cdot\text{K)}$ olan $1.000\ \text{m}^2$ örtü alanlı bir serada iç sıcaklık 16 °C ve dış sıcaklık 6 °C ise anlık ısı kaybı kaç kW'tır? *(İpucu: $Q = U \cdot A \cdot \Delta T$.)*
2. **pH ve Besin Alımı:** Hidroponik domates üretiminde besin çözeltisi pH'ı 7,8'e çıkarsa demir gibi mikro elementlerin alımı neden bozulur? *(İpucu: Çökme / çözünürlük kaybı.)*
3. **VPD ve Kalsiyum:** Uzun süre $RH > \%90$ kalan bir serada toprakta yeterli kalsiyum olmasına rağmen meyvelerde çiçek burnu çürüklüğü neden görülür? *(İpucu: Kalsiyumun ksilemle terlemeye bağlı taşınması.)*
4. **Drenaj Oranı:** Topraksız tarımda verilen besin suyunun belirli bir yüzdesinin (%20–30) drenaj olarak dışarı alınmasının (veya dezenfekte edilip geri dönüştürülmesinin) amacı nedir? *(İpucu: Kök bölgesinde tuz birikimini önleme.)*
5. **Entegre Mücadele (IPM):** Sarı yapışkan tuzak ve faydalı böcek (ör. *Encarsia* veya *Orius*) kullanımı neden kimyasal ilaçlamadan önce tercih edilir? *(İpucu: Direnç gelişimi, kalıntı ve tozlaşma arılarının korunması.)*

---

## 8. Önerilen İleri Araç Yığını

- **Hassas Tarım & CBS:** `QGIS`, `ESA SNAP`, `Google Earth Engine`, `Arduino/LoRa`
- **İstatistik & Veri:** `R (agricolae)`, `Jamovi`, `Python (pandas)`
- **Yönetim & Kayıt:** `FarmOS`, `Excel/Sheets`, `Zotero`

---

## Kaynakça

- **G. P. A. Bot / C. Stanghellini & B. Van 't Ooster** — *Greenhouse Horticulture: Technology for Optimal Crop Production*: Sera fiziği, VPD ve enerji dengesi klasiği.
- **FAO** — *Good Agricultural Practices for Greenhouse Vegetable Crops*: Örtü altı yetiştiricilik, IPM ve sürdürülebilirlik rehberi.
- **H. M. Resh** — *Hydroponic Food Production*: Topraksız kültür, EC/pH ve fertirigasyon esasları.
- **L. Taiz & E. Zeiger** — *Plant Physiology and Development*: Fotosentez, terleme ve mineral beslenme.
- **T.C. Tarım ve Orman Bakanlığı** — *İyi Tarım Uygulamaları (İTU) ve Örtü Altı Kayıt Sistemi Rehberleri*: Mevzuat ve izlenebilirlik.
