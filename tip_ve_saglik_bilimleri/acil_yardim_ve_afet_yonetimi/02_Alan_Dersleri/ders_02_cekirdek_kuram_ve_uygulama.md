[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🛰️ CBS/Uzaktan Algılama, Stokastik Afet Lojistiği ve Kriz Haberleşmesi

### *Acil Yardım ve Afet Yönetimi · Kademe 02 Ders ve Uygulama Modülü*

> *“Kriz anında doğrulanmamış bilgi gürültüdür; zamanında ulaşmayan yardım ise lojistik başarısızlıktır.”* — **İnsani Lojistik İlkesi**

### Tarihsel ve Kavramsal Çerçeve

Acil yardım ve afet yönetiminde CBS/uzaktan algılama, stokastik lojistik ve kriz haberleşmesi, belirsizlik altında hayat kurtarıcı karar alma mimarisinin üç taşıyıcı sütununu oluşturur. Deprem, sel veya endüstriyel kaza sonrasında ilk 72 saatte talep düğümlerindeki ihtiyaç verisi eksiktir, yol şebekesi kısmen çökmüştür ve arz miktarı talebin gerisindedir. Bu nedenle klasik ticari tedarik zincirlerinin maliyet minimizasyonu tek başına yetersiz kalır.

Bu dersin kuramsal çerçevesi, verimlilik ile hakkaniyet (eşitlik) arasındaki ödünleşimi sayısal olarak kurmayı hedefler. Uydu görüntülerinden üretilen hasar haritaları talep ağırlıklarını belirlerken, eşitlikçi yardım dağıtım modelleri en dezavantajlı bölgenin hizmet seviyesini yukarı çekmeye odaklanır; dayanıklı kriz haberleşmesi ise bu geri besleme döngüsünün kesintiye uğramadan çalışmasını güvence altına alır.

---

## 1. Haftalık Çekirdek Müfredat Planı (14 Hafta)

| Hafta | Alan | İşlenecek Çekirdek Konular | Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **1–2** | CBS & Uzaktan Algılama | Sentinel-1 SAR interferometri (InSAR), optik değişim tespiti, DEM | Afet öncesi/sonrası hasar maskesi |
| **3–4** | Sismik & Taşkın Modelleme | Shakemap interpolasyonu, HEC-RAS taşkın yayılımı, heyelan duyarlılığı | QGIS ile çoklu tehlike katmanı |
| **5–6** | Acil Haberleşme Ağları | Uydu (LEO/GEO), TETRA, LoRa/Meshtastic ad-hoc mesh topolojileri | Kesintisiz ağ kapsama simülasyonu |
| **7–8** | Ön Konumlandırma (Pre-Positioning) | İki aşamalı stokastik programlama, depo yeri seçimi | Stokastik depo optimizasyon modeli |
| **9–10** | İnsani Yardım Rotalama | Kapasite kısıtlı VRP, yol çökmesi olasılığı, İHA destekli teslimat | Python/OR-Tools ile yardım rotalama |
| **11–12** | Kentsel Arama-Kurtarma Tek. | Akustik/sismik dinleme, UWB duvar arkası radar, termal İHA tarama | USAR sensör füzyonu senaryosu |
| **13–14** | Kritik Altyapı Dayanıklılığı | Enerji, su ve hastane şebekelerinin kademeli çökme (cascading failure) analizi | Şebeke dayanıklılık simülasyonu |

<!-- uaos:gorsel -->
![Triyaj](../../../assets/lessons/triage.webp)

> **🔎 Kavram Odağı · Triyaj** — Triyaj, savaşta ve acil servislerde tıbbî müdahale önceliklerini belirleme sistemi. Bu öncelikler, hastanın yaşama şansı, durumunun aciliyeti gibi unsurlara dayanarak belirlenir ve olan yoğun bakım üniteleri gibi sıkıntı olan yerlere kimin girebileceğine karar verilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Triyaj)
>
> *Görsel: Vogler · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:M%C3%B6lndals_sjukhus_provtagningst%C3%A4lt_2020.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Modeller ve Teknoloji Mimarisi

### 2.1 İki Aşamalı Stokastik Afet Lojistiği
1. **Afet Öncesi (First-Stage):** $i \in I$ aday merkezlerinde $x_i$ depo açma ve $s_i$ stok tutma kararları verilir.
2. **Afet Sonrası (Second-Stage, Senaryo $\omega \in \Omega$):** $p_\omega$ olasılıklı senaryoda hasarlı yol kapasiteleri ve talep $d_j(\omega)$ gerçekleşir; amaç toplam maliyet ile **karşılanamayan talep cezasını** en aza indirmektir:

$$\min_{x, s} \; c^{\top} x + \mathbb{E}_{\omega}\left[ Q(x, s, \omega) \right]$$

```mermaid
flowchart LR
    SAT["Uydu & İHA Verisi\n(SAR / Optik / Termal)"] --> GIS["CBS Hasar & Yol\nDurum Motoru"]
    SENSOR["Sismik & IoT Sensörler\n(EEW / Su Seviyesi)"] --> GIS
    GIS --> OPT["Stokastik Lojistik &\nRotalama Çözücüsü"]
    OPT --> HUB["Bölgesel Afet Lojistik\nDepoları"]
    HUB --> FIELD["Saha Ekipleri & Mobil\nSağlık / Barınma"]
```

---

## 3. Sayısal Laboratuvar: Python ile Afet Sonrası Eşitlikçi Yardım Dağıtımı

Aşağıdaki Python betiği, sınırlı acil yardım stokunu (ör. su/tıbbi kit) üç hasarlı bölgeye öncelik ve marjinal fayda azalması (maksimum kapsama / minimum adaletsizlik) gözeterek dağıtır:

```python
# Kısıtlı stok altında ağırlıklı en-küçük-karşılanmayan-oran (Min-Max Deprivation) dağıtımı
bolgeler = [
    {"ad": "Bölge-A", "talep": 1200, "oncelik": 1.5},
    {"ad": "Bölge-B", "talep": 800,  "oncelik": 1.2},
    {"ad": "Bölge-C", "talep": 500,  "oncelik": 1.0},
]
toplam_stok = 1500

# Ağırlıklı oransal tahsis + tam sayı yuvarlama düzeltmesi
agirlikli_toplam = sum(b["talep"] * b["oncelik"] for b in bolgeler)
tahsisler = {}
for b in bolgeler:
    pay = int(toplam_stok * (b["talep"] * b["oncelik"]) / agirlikli_toplam)
    tahsisler[b["ad"]] = min(pay, b["talep"])

kalan = toplam_stok - sum(tahsisler.values())
for b in bolgeler:
    if kalan == 0:
        break
    ek = min(kalan, b["talep"] - tahsisler[b["ad"]])
    tahsisler[b["ad"]] += ek
    kalan -= ek

for b in bolgeler:
    oran = 100 * tahsisler[b["ad"]] / b["talep"]
    print(f"{b['ad']}: Tahsis={tahsisler[b['ad']]} / Talep={b['talep']} (Karşılama: %{oran:.1f})")
```

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İki Bölgeli Eşitlikçi Yardım Dağıtımı ve Karşılama Oranı Analizi

Deprem sonrası ilk sevkiyatta elde $S = 120$ palet temel tıbbi ve su yardımı bulunuyor. Uzaktan algılama hasar analizi iki ayrı yerleşimde talepleri $D_1 = 80$ palet ve $D_2 = 120$ palet (toplam talep $200$ palet) olarak tahmin ediyor. Amaç, bölgelerin karşılama oranlarını $r_i = x_i / D_i$ tanımlayarak minimum karşılama oranını maksimize eden (max-min) eşitlikçi tahsisi bulmaktır.

1. Toplam arz/talep oranı: $r^* = S / (D_1 + D_2) = 120 / 200 = 0{,}60$ ($\%60$).
2. Eşitlikçi (oransal) dağıtım miktarları: $x_1 = 0{,}60 \times 80 = 48$ palet, $x_2 = 0{,}60 \times 120 = 72$ palet ($48 + 72 = 120$).
3. Naive eşit adet dağıtımıyla ($x_1 = 60, x_2 = 60$) karşılaştırma:

$$r_1^{\text{eşit}} = \frac{60}{80} = 0{,}75,\quad r_2^{\text{eşit}} = \frac{60}{120} = 0{,}50,\quad |r_1 - r_2| = 0{,}25$$

Eşit adet dağıtımında toplam karşılanan talep aynı ($120$ palet) kalsa da büyük nüfuslu bölge $\%50$ düzeyine geriler ve bölgesel adaletsizlik farkı $25$ yüzde puanına çıkar. Oransal dağıtım en düşük hizmet seviyesini $\%50$'den $\%60$'a yükseltir. Gerçek operasyonda buna ek olarak yol riski ve hastane yoğunluğu katsayıları da ağırlık olarak eklenmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Eşit Adet = Adalet Yanılgısı:** Her bölgeye aynı sayıda tır veya palet göndermek, farklı nüfus ve hasar büyüklüklerinde ağır yoksunluk farkları yaratır.
2. **İlk Saatlerde Kesin Talep Verisi:** Uzaktan algılama ve ilk ihbarların hatasız talep ürettiği varsayımı stokastik yeniden planlama gereğini gözden kaçırır.
3. **Haberleşme Yalnızca Destek Unsurudur:** Kriz haberleşmesinin çökmesi, araç ve stok mevcut olsa bile yanlış düğüme yönlendirme nedeniyle etkin kapasiteyi sıfırlayabilir.

---

## 6. Öz Değerlendirme Soruları

1. Bölge 1'de yol kapalı olduğu için palet başına teslim süresi 3 kat uzunsa max-min modeline nasıl bir ceza veya öncelik eklersiniz?
   *İpucu: Zaman ağırlıklı yoksunluk maliyeti fonksiyonu veya bölgeye özel hava/alternatif koridor kapasite kısıtı ekleyin.*
2. Arz $120$ yerine $160$ palete çıktığında karşılama oranı $r^*$ ve karşılanamayan toplam açık ne olur?
   *İpucu: $r^* = 160/200 = \%80$; açık $40$ palet olur ($16$ ve $24$ palet).*
3. CBS tabanlı hasar tespitinde bulut örtüsü optik görüntüleri engellediğinde hangi sensör türüne geçilir?
   *İpucu: Buluttan etkilenmeyen Sentetik Açıklıklı Radar (SAR) interferometrisi tercih edilir.*

---

## 7. Kanonik Ders Kitapları

- **M. Tomasini & L. N. Van Wassenhove**, *Humanitarian Logistics* (Palgrave Macmillan).
- **Brian Tomaszewski**, *Geographic Information Systems (GIS) for Disaster Management* (CRC Press).
- **C. Scawthorn & W. F. Chen**, *Earthquake Engineering Handbook* (CRC Press).
