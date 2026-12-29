[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚁 İnsansız Sistemler, Sayısal İkizler ve Kriz Karar Destek Tasarımı

### *Acil Yardım ve Afet Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Kentsel bir afetin karmaşıklığı ancak gerçek zamanlı sensör verisiyle beslenen yaşayan bir kentsel sayısal ikiz üzerinden yönetilebilir.”* — **Akıllı Dirençli Kentler İlkesi**

Büyük ölçekli bir deprem, sel veya endüstriyel afet sonrasındaki ilk 72 saat (“altın saatler”), klasik statik kâğıt haritalar ve merkezi telefon zincirleriyle yönetilemeyecek kadar yüksek belirsizlik, altyapı çöküşü ve zaman baskısı taşır. Çağdaş afet mühendisliği; enkaz üzerindeki **otonom insansız hava araçları (İHA)** ile elde edilen görüntüleri, kent içi ulaşım ve kritik altyapıları modelleyen **sayısal ikizlerle (Digital Twin)**, belirsizlik altında çalışan **stokastik lojistik optimizasyonuyla** ve baz istasyonu çöktüğünde dahi ayakta kalan **altyapısız mesh haberleşme ağlarıyla** birleştirir. Bu modül, Kademe 03 düzeyinde bütünleşik bir kriz karar destek sistemi tasarlamaya yönelik kuramsal ilkeleri, açık kaynak teknoloji yığınını ve bitirme projesi mimarisini sunar.

---

## 1. İleri Uzmanlaşma Odakları

Başarılı bir afet teknoloji mimarisi tek bir yazılım veya sensör satın alarak kurulmaz; algılama (İHA/uydu), haberleşme (mesh/DTN), mekânsal modelleme (CBS/sayısal ikiz) ve optimizasyon (araç rotalama) katmanlarının birlikte çalışabilir (*interoperable*) standartlarla bağlanmasını gerektirir.

| Odak Alanı | Çekirdek Problem Uzayı | Teknoloji Yığını | Beklenen Çıktı |
| :--- | :--- | :--- | :--- |
| **Otonom İHA Filo Tarama** | Afet sonrası yol blokajı ve bina çökmesi haritalama | `ROS 2`, `PX4`, `OpenDroneMap`, `YOLO` | Otonom ortofoto ve enkaz tespit hattı |
| **Kentsel Sayısal İkiz (Digital Twin)** | Kritik altyapı bağımlılıkları ve tahliye simülasyonu | `CesiumJS`, `QGIS`, `PostGIS`, `SUMO` | 3B kriz simülasyon ve tahliye haritası |
| **Stokastik Rotalama & CVaR** | Belirsiz yol ağı altında kuyruk riski minimize edilmiş yardım dağıtımı | `Python`, `OR-Tools`, `PuLP / Pyomo` | Çok senaryolu lojistik optimizasyon motoru |
| **Altyapısız Mesh Haberleşme** | Baz istasyonu yokluğunda düşük enerjili acil mesajlaşma | `LoRaWAN`, `Meshtastic`, `DTN`, `CAP` | Sahada çalışır acil durum röle ağı |

<!-- uaos:gorsel -->
![Arama-kurtarma](../../../assets/lessons/search_and_rescue.webp)

> **🔎 Kavram Odağı · Arama-kurtarma** — Arama-kurtarma, herhangi bir doğal ya da insan kaynaklı acil durum veya afet esnasında, acil yardıma ihtiyacı olan kimselerin yerini tespit etme, gerekirse ilk yardım uygulama ve daha kapsamlı yardım alabilecekleri güvenli bir yere nakletme faaliyetleri. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Arama-kurtarma)
>
> *Görsel: Bmpower at English Wikipedia · CC BY-SA 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Canada_Search_and_Rescue.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Biçimsel Modeller: Ağ Dayanıklılığı, CVaR ve Adalet Kısıtı

Afet lojistiği klasik ticari kargo rotalamasından temel bir noktada ayrılır: Ticari firmada amaç **ortalama maliyeti** düşürmektir; afette ise amaç **en kötü senaryoda (kuyruk riski) hayat kaybını ve mahrumiyet adaletsizliğini en aza indirmektir**.

1. **Belirsiz Yol Ağı ve Koşullu Riske Maruz Değer (CVaR):** Bir deprem sonrası her yol kenarının $e \in E$ açık kalma olasılığı $p_e$, kapalı olma olasılığı $1 - p_e$ olsun. Birden fazla hasar senaryosu $\omega \in \Omega$ altında toplam erişim veya gecikme maliyeti $Z(\mathbf{x}, \omega)$ ise, yalnızca beklenen değeri ($\mathbb{E}[Z]$) minimize etmek yerine en kötü $(1-\alpha)$ oranındaki senaryoların ortalamasını sınırlayan **CVaR** ölçütü kullanılır:

$$\mathrm{CVaR}_{\alpha}(Z) = \min_{\eta \in \mathbb{R}} \left\{ \eta + \frac{1}{1 - \alpha}\,\mathbb{E}\big[\max(0,\, Z(\mathbf{x}, \omega) - \eta)\big] \right\}$$

2. **Dağıtım ve Erişim Adaleti (*Equity*):** Yalnızca merkeze yakın ve yoğun nüfuslu mahallelere hizmet götüren bir model ortalama müdahale süresini (ETA) düşürebilir, ancak kenar mahalleleri veya kırılgan nüfusu (yaşlı bakım evleri, diyaliz hastaları) saatlerce yardımsız bırakır. Bu nedenle amaç fonksiyonuna en kötü erişilen bölgenin süresini ($\max_i T_i$) veya mahalleler arası erişim süresi varyansını cezalandıran bir **adalet kısıtı** eklenir.

3. **Birlikte Çalışabilir Veri Standartları:** Farklı kurumların (belediye, AFAD, sağlık, itfaiye) aynı veriyi okuyabilmesi için acil uyarılar **CAP v1.2** (*Common Alerting Protocol*), mekânsal enkaz ve rota katmanları **GeoJSON**, çok kurumlu lojistik ve hasta takas verileri ise **EDXL** şemasında üretilmelidir.

### Açık Kaynak Araç Yığını
- **CBS & Haritalama:** `QGIS`, `PostGIS`, `OpenStreetMap (HOT Tasking Manager)`, `OpenDroneMap`
- **Optimizasyon & Simülasyon:** `Google OR-Tools`, `Pyomo`, `NetworkX`, `Mesa` (Ajan-tabanlı tahliye)
- **Acil Veri Standartları:** `CAP v1.2`, `GeoJSON`, `EDXL`

---

## 3. Bitirme Projesi: Yapay Zekâ ve CBS Destekli Altın 72 Saat Karar Destek Sistemi

Öğrenci, sentetik veya tarihsel bir deprem senaryosu için bina hasar önceliklendirme ve ambulans/USAR rota planlama sistemi kurar:

```mermaid
flowchart TB
    IMG["Uydu / İHA Görüntüsü\n(xBD Formatı)"] --> CV["Hasar Sınıflandırıcı\n(Sınıf 0–3)"]
    OSM["Yol Ağı Grafiği\n(OSM + Kapanma Olasılığı)"] --> GRAPH["Ağırlıklı Ulaşım Grafiği"]
    CV --> GRAPH
    GRAPH --> VRP["Çoklu Depo USAR\nRotalama Motoru"]
    VRP --> MAP["Etkileşimli Kriz Panosu\n(ETA & Öncelik Matrisi)"]
```

### Adım Adım Çözümlü Saha Vaka Analizi: Yol Kapanması Altında USAR Ekip Yönlendirme
**Senaryo:** Bir kentsel bölgede büyüklüğü $M_w = 7.1$ olan deprem sonrasında `OpenDroneMap` ile birleştirilen İHA görüntüleri ve `xBD` standardına uygun sınıflandırıcı, 3 mahallede toplam 18 ağır hasarlı bina (Sınıf 3 — tam göçük) tespit etmiştir. İki USAR deposu aktiftir; ancak artçı sarsıntı ve enkaz yayılımı nedeniyle ana arter yolların **%30’u** kapalıdır.

**Adım 1 — Ağırlıklı Enkaz-Yol Grafiğinin Kurulması:** `OpenStreetMap` verisi `NetworkX` grafına aktarılır. Hasarlı binaların yüksekliğine bağlı **enkaz yayılım yarıçapı (en az bina yüksekliğinin $1/3$’ü kadar)** yol kenarlarıyla (`PostGIS` kesişim sorgusu) çakıştırılır. Blokaj olasılığı yüksek sokakların geçiş maliyeti sonsuza çekilir veya yüksek risk cezası ile güncellenir.

**Adım 2 — Öncelik Skoru Ataması:** Her göçük düğümüne yalnızca bina büyüklüğü değil; tahmini nüfus yoğunluğu, okul/hastane kırılganlığı ve ilk müdahalenin gecikme maliyeti ağırlıklandırılarak bir öncelik puanı ($w_i$) verilir.

**Adım 3 — Çoklu Depo Yeniden Rotalama (OR-Tools):** İlk hesaplamada Doğu deposundan 4 dakikada ulaşılan bir enkaz alanı, artçı sonrası bir köprünün kapatılmasıyla erişilemez hale gelir. Sistem $< 5\text{ s}$ içinde yeni bir `GeoJSON` rota hesaplayarak görevi Batı deposundaki yedek ekibe devreder; alternatif rotada ETA 4 dakikadan 11 dakikaya çıksa da sıfır erişim krizi önlenir.

**Adım 4 — İletişimsiz Sahaya CAP Bildirimi:** GSM şebekesinin kesik olduğu bölgedeki saha liderlerine, sıkıştırılmış bir `CAP v1.2` mesajı ve hedef koordinatlar düşük bant genişlikli `LoRaWAN / Meshtastic` mesh röle ağı üzerinden aktarılır.

### Değerlendirme Rubriği
1. **Ağ Dayanıklılığı:** Yolların %30'u rastgele kapatıldığında dahi alternatif erişim rotalarını $\le 5\text{ s}$ içinde yeniden hesaplama.
2. **Adalet Kısıtı (Equity):** En uzak/dezavantajlı mahallelerin ortalama erişim süresi varyansını kontrol altına alma.
3. **Standart Çıktı:** Müdahale planının `GeoJSON` ve `CAP` mesaj formatında dışa aktarılabilir olması.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Sayısal İkiz Sadece Güzel Bir 3B Haritadır” Yanılgısı:** Gerçek zamanlı sensör, hasar verisi ve simülasyon motoruyla çift yönlü beslenmeyen bir 3B model yalnızca pasif bir görselleştirmedir; karar destek kapasitesi yoktur.
2. **“Yapay Zekâ Hasar Tespiti %100 Doğru Olduğu İçin Saha Keşfine Gerek Yoktur” İnanışı:** Uydu veya dikey (nadir) İHA görüntüleri yan cephe çökmelerini, kolon kırılmalarını veya bulut/duman altındaki binaları kaçırabilir. Bu nedenle AI çıktısı **belirsizlik skoruyla** sunulmalı ve insan saha ekipleriyle doğrulanmalıdır.
3. **“Bulut Tabanlı Sistem Her Koşulda Çalışır” Hatası:** Büyük afetlerde fiber hatlar, baz istasyonları ve enerji şebekesi ilk saatlerde çökebilir. Kriz yazılımlarının mutlaka **çevrimdışı öncelikli (offline-first)** ve yerel sunucu/mesh ağıyla çalışır mimaride tasarlanması gerekir.
4. **“En Kısa Yol Algoritması En İyi Tahliye Planıdır” Düşüncesi:** Dar bir sokağı tüm tahliye edenlere en kısa yol olarak önermek, **izdiham ve darboğaz (bottleneck)** yaratarak gerçek tahliye süresini katlar; kapasite kısıtlı ve ajan tabanlı akış modellemesi şarttır.

---

## 5. Öz Değerlendirme Soruları

1. Afet lojistiğinde beklenen maliyeti ($\mathbb{E}[Z]$) minimize etmek yerine neden `CVaR` ölçütünü kullanmak hayati önem taşır?
   *İpucu: Düşük olasılıklı ama yıkıcı sonuçlar doğuran en kötü senaryoların (kuyruk riski) maliyetini düşünün.*
2. Yolların %30’unun rastgele kapandığı bir kent grafiğinde en hızlı alternatif rotayı $\le 5\text{ s}$ içinde yeniden hesaplamak için hangi veri yapısı ve algoritma tercihlerini uygularsınız?
   *İpucu: `Dijkstra`/`A*`, ön hesaplı hiyerarşik yol ağları veya kenar ağırlığı güncelleme stratejilerini açıklayın.*
3. Kriz karar destek sisteminde yalnızca `PostGIS` ve özel JSON kullanmak yerine neden `CAP v1.2` ve `GeoJSON` standartlarına uyulmalıdır?
   *İpucu: Kurumlar arası birlikte çalışabilirlik (interoperability) ve acil bilgi zincirinin hızını vurgulayın.*
4. Bir deprem sonrası `LoRaWAN / Meshtastic` mesh ağının hücresel şebekeye göre avantajı ve en büyük teknik kısıtı nedir?
   *İpucu: Altyapı bağımsızlığı ve düşük güç tüketimi ile çok düşük veri hızı (bant genişliği) arasındaki dengeyi açıklayın.*
5. Yapay zekâ destekli bir enkaz sınıflandırıcısının “yanlış negatif” (ağır hasarlı binayı hasarsız sayma) hatası ile “yanlış pozitif” hatasının afet müdahalesindeki maliyet farkını karşılaştırınız.
   *İpucu: Arama-kurtarma gecikmesinin can kaybı maliyeti ile gereksiz saha keşfi maliyetini kıyaslayın.*

---

## Kaynakça

- Coppola, D. P. (2020). *Introduction to International Disaster Management* (4. baskı). Butterworth-Heinemann.
- Gupta, R. et al. (2019). *xBD: A Dataset for Assessing Building Damage from Satellite Imagery*. CVPR Workshops.
- Holguín-Veras, J., Jaller, M., Van Wassenhove, L. N., Pérez, N. & Wachtendorf, T. (2012). On the unique features of post-disaster humanitarian logistics. *Journal of Operations Management*, 30(7–8), 494–506.
- OASIS Standard (2010). *Common Alerting Protocol Version 1.2 (CAP v1.2)*.
- Rockafellar, R. T. & Uryasev, S. (2000). Optimization of conditional value-at-risk. *Journal of Risk*, 2(3), 21–42.
