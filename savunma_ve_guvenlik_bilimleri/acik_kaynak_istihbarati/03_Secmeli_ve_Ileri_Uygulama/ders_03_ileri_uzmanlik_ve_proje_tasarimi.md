[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Açık Kaynak İstihbaratı (OSINT): İleri Uzmanlık ve Proje Tasarımı
### *Açık Kaynak İstihbaratı (OSINT) · Kademe 03 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Açık Kaynak İstihbaratı (OSINT)** alanında yalnızca ham veri toplayan değil; **kaynak güvenilirliğini derecelendiren, rekabet eden hipotezleri yapılandırılmış biçimde sınayan (ACH), görsel/mekânsal doğrulama yapan ve etik-hukuki sınırlar içinde savunulabilir istihbarat brifingi üreten** uçtan uca bir proje yürütmesini sağlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Görüntü Doğrulama & GEOINT** | Uydu görüntüsü analizi, coğrafi konumlama (geolocation), kronolokasyon ve gölge/güneş açısı hesabı | Çok kaynaklı doğrulanmış vaka dosyası + harita paketi |
| **Deniz & Hava Takibi (MARINT/AIRINT)** | AIS gemi sinyalleri, ADS-B uçuş rotaları, "dark ship" anomali tespiti ve yaptırım/lojistik analizi | Zaman çizelgeli hareket analizi ve anomali raporu |
| **Kurumsal & Ağ Analizi (SOCMINT/Corporate)** | Şirket sicil kayıtları, tedarik zinciri bağımlılıkları, bağlantı grafikleri ve dezenformasyon ağı tespiti | Ağ grafiği (Gephi/NetworkX) + kaynak dereceli brifing |
| **Yasal, Etik & Delil Zinciri Yönetimi** | KVKK/GDPR uyumu, pasif/aktif sınırları, web arşivleme, SHA-256 bütünlük ve mahkeme/gazetecilik standartları | OSINT delil toplama SOP'si ve hukuki uygunluk değerlendirmesi |

---

## 2. Doğrulama Matrisi: Admiralty Sistemi ve Rekabet Eden Hipotezler (ACH)

Ham açık kaynak verisi **istihbarat değildir**; veri ancak doğrulandığında, çapraz teyit edildiğinde ve karar vericinin belirsizliğini azalttığında istihbarata dönüşür. Tüm bulgular **NATO/Admiralty 6×6 derecelendirme sistemiyle** etiketlenir:

| Kaynak Güvenilirliği (Harf) | Bilgi Doğruluğu / Güvenilirliği (Rakam) |
| :--- | :--- |
| **A** — Tamamen güvenilir (doğrulanmış tarihsel kayıt) | **1** — Bağımsız diğer kaynaklarca kesin doğrulandı |
| **B** — Çoğunlukla güvenilir | **2** — Muhtemelen doğru (mantıklı ve tutarlı) |
| **C** — Oldukça güvenilir | **3** — Olası doğru (tek kaynaklı ama çelişkisiz) |
| **D** — Genellikle güvenilmez | **4** — Şüpheli (doğrulama yok / olağan dışı) |
| **E** — Güvenilmez (dezenformasyon geçmişi var) | **5** — Olası değil (diğer kanıtlarla çelişiyor) |
| **F** — Güvenilirliği değerlendirilemez (yeni kaynak) | **6** — Doğruluğu değerlendirilemez |

*(Örnek: Bağımsız ticari uydu görüntüsüyle teyit edilmiş bir denizcilik bakanlığı duyurusu **`A1`** iken, ilk kez görülen anonim bir sosyal medya videosu doğrulama yapılana kadar **`F6`** olarak işaretlenir.)*

**Güneş Açısı ile Kronolokasyon (Zaman Doğrulama) İlkesi:** Bir fotoğraf veya videoda yüksekliği $h$ olan dikey bir nesnenin (direk, bina) gölge uzunluğu $l$ ölçülebiliyorsa güneşin yükseklik açısı ($\alpha_{\text{güneş}}$):

$$\tan(\alpha_{\text{güneş}}) = \frac{h}{l}$$

Bu değer ve gölgenin yönü (azimut), konumun enlem/boylamı bilindiğinde astronomik güneş konumu hesaplayıcılarıyla (ör. SunCalc) karşılaştırılarak görselin **iddia edilen tarih ve saatte çekilip çekilmediği** kesin olarak sınanır.

---

## 3. Uçtan Uca OSINT Araştırma ve Brifing Süreci

```mermaid
flowchart LR
    A["1. İstihbarat İhtiyacı (PIR / Kapsam & Hukuk)"] --> B["2. Pasif Veri Toplama & Arşivleme (Hash)"]
    B --> C["3. Admiralty Derecelendirme & GEOINT / Zaman Testi"]
    C --> D["4. Hipotez Analizi (ACH Matrisi & Önyargı Denetimi)"]
    D --> E["5. Belirsizlik Dilli Brifing & Karşı İnceleme"]
```

1. **Öncelikli İstihbarat İhtiyacı ve Hukuki Sınır (Hafta 1–2):** Yasal sınırlar (yalnızca kamuya açık pasif kaynaklar, yetkisiz erişim ve kişisel veri ihlali yasağı) ile operasyonel güvenlik (OPSEC) kuralları yazılı hâle getirilir.
2. **Toplama ve Değiştirilemez Arşivleme (Hafta 3–5):** Web sayfaları ve görseller silinme/değiştirilme ihtimaline karşı zaman damgalı arşivlenir (`Wayback Machine`, ekran görüntüsü + `SHA-256` özet değeri).
3. **Teknik Doğrulama (Hafta 6–9):** Uydu görüntüsü eşleştirme, güneş açısı, metadata/ters görsel arama ve AIS/ADS-B çapraz kontrolü yürütülür.
4. **Analitik Yapılandırma ve ACH (Hafta 10–12):** Doğrulama önyargısına (confirmation bias) karşı kanıtlar *doğrulamak* yerine *çürütmek* üzere düzenlenir.
5. **Final Brifing ve Savunma (Hafta 13–14):** Olasılıksal kesinlik dili ("yüksek olasılıkla", "orta güvenle"), açık kaynak ekleri ve karşıt argümanlar bölümüyle savunma yapılır.

---

## 4. Adım Adım Vaka Atölyesi: Liman Anomalisi Doğrulama ve Kronolokasyon

**Senaryo:** Açık bir sosyal medya kanalında, belirli bir ticari limanda gece/gündüz saatlerinde *"normalde hiç görülmemiş bir yük gemisinin demirlediği"* iddia edilen bir fotoğraf yayımlanmıştır (ilk etiket: **`F6`**). Paylaşım metni fotoğrafın *"dün öğlen 12:00 yerel saatte"* çekildiğini öne sürmektedir.

**Doğrulama Adımları:**

1. **Adım — İlk Sabitleme ve Bütünlük:** Görselin orijinal URL'si arşivlenir, dosya indirilir ve `SHA-256` özeti rapora kaydedilir. Ters görsel arama (Google Lens / TinEye / Yandex) ile görselin daha eski bir tarihte internette yayımlanıp yayımlanmadığı taranır.
2. **Adım — Coğrafi Konumlama (Geolocation):** Fotoğraftaki 3–5 sabit nirengi noktası (vinç düzeni, dalgakıran açısı, arka plandaki tepenin silüeti ve depo çatı renkleri) güncel yüksek çözünürlüklü uydu görüntüsüyle (Google Earth / Sentinel-2) açı-mesafe açısından eşleştirilir. *Sonuç: Konum doğrulandı.*
3. **Adım — Gölge Açısı ile Kronolokasyon Testi:** Fotoğraftaki yüksekliği $h = 20\;\text{m}$ olduğu bilinen bir liman aydınlatma direğinin gölge boyu uydu ölçümü üzerinden $l = 34{,}6\;\text{m}$ olarak ölçülmüştür:
   $$\tan(\alpha_{\text{güneş}}) = \frac{20}{34{,}6} = 0{,}578 \implies \alpha_{\text{güneş}} \approx \mathbf{30{,}0^\circ}$$
   Aynı gün (yaz mevsimi, $40^\circ$ kuzey enlemi) öğlen 12:00'de güneş yükseklik açısı yaklaşık **$70^\circ$** olmalıdır; $30^\circ$ yükseklik açısı yalnızca **sabah erken saatlere (~07:45)** veya **öğleden sonra geç saatlere (~16:30)**, yahut **kış aylarına** karşılık gelebilir! Gölge yönü de batı-kuzeybatıya değil doğu-kuzeydoğuya düşüyorsa iddia edilen *"öğlen 12:00"* zaman damgası **kesinlikle çürütülmüştür**.
4. **Adım — Çok Kaynaklı Çapraz Doğrulama (AIS + Uydu):** İlgili tarih aralığında kamuya açık AIS izleri ve Sentinel-2 geçiş görüntüleri kontrol edilir. Eğer gemi o saatte bölgede hiç görünmüyor ve Sentinel görüntüsünde rıhtım boşsa, bulgu **`E5`** olarak yeniden sınıflandırılır (eski veya manipüle edilmiş içerik şüphesi).
5. **Adım — ACH Matrisi ile Sonuç:**
   - *Hipotez 1:* Fotoğraf dün öğlen çekildi → Gölge açısı (`tutarsız`), AIS (`tutarsız`). **Elendi.**
   - *Hipotez 2:* Fotoğraf kışın veya ikindi vaktinde farklı bir günde çekildi → Gölge açısı (`tutarlı`), tarihsel arşiv (`doğrulanıyor`). **Desteklendi.**

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir iddia on farklı haber sitesi veya sosyal medya hesabında tekrar ediliyorsa on bağımsız kaynaktan doğrulanmış sayılır."*
   **Gerçek:** **Yankı odası (circular reporting)** etkisiyle 10 farklı site aynı tek bir güvenilmez kaynaktan (`F6`) kopyalama yapıyor olabilir. Doğrulama için **birincil kaynak zincirini** köke kadar takip etmek zorunludur.

2. **Yanılgı:** *"Açık kaynakta bulunan her veri etik ve yasal olarak serbestçe toplanıp yayımlanabilir."*
   **Gerçek:** Kamuya açık olması, kişisel verilerin kitlesel kazınmasının (scraping), özel hayat gizliliğinin ihlalinin veya sızdırılmış (hacklenmiş) verilerin yasal olarak serbest olduğu anlamına gelmez. Pasif ve hukuka uygun kaynak kullanımı mesleki kırmızı çizgidir.

3. **Yanılgı:** *"İstihbarat analizinde en başarılı rapor, kesin ve iddialı bir dille 'bu kesinlikle böyle olacaktır' diyen rapordur."*
   **Gerçek:** Gerçek belirsizlikleri gizlemek karar vericiyi yanlış stratejik riske sokar. Profesyonel analiz **açık güven düzeyi** (Düşük / Orta / Yüksek) ve hangi yeni kanıtın sonucu değiştireceğini (**indicators & warnings**) net olarak belirtir.

4. **Yanılgı:** *"ACH (Rekabet Eden Hipotezler) matrisinde en çok 'tutarlı (+)' işareti alan hipotez her zaman doğrudur."*
   **Gerçek:** ACH'nin bilimsel özü Popperyan yanlışlamacılıktır: en iyi hipotez en çok destek alan değil, **en az çelişen ('tutarsız / -') kanıta sahip olan** hipotezdir.

---

## 6. Önerilen İleri Araç Yığını ve Öz Değerlendirme Soruları

- **GEOINT & Haritalama:** `QGIS`, `Google Earth Pro`, `Sentinel Hub / EO Browser`, `SunCalc`
- **Ağ & Araştırma:** `Gephi`, `Python (networkx)`, `Wayback Machine`, `Zotero`
- **Takip & Delil Bütünlüğü:** `MarineTraffic/AIS`, `ADS-B Exchange`, `ExifTool`, `sha256sum`

**Öz Değerlendirme Soruları:**

1. **Soru:** Bir sosyal medya gönderisi orijinal fotoğraf dosyası yerine ekran görüntüsü olarak paylaşılmışsa neden **EXIF metadata** doğrulaması genellikle işe yaramaz ve alternatif olarak ne kullanılır?
   *İpucu:* Platformların yükleme sırasında metadata temizlemesini ve görsel/gölge/nirengi tabanlı GEOINT'i açıklayın.

2. **Soru:** Bir kaynak geçmişte hep doğru bilgi vermiş ancak son raporunda henüz bağımsız teyidi olmayan olağan dışı bir iddia paylaşmışsa Admiralty ölçeğinde yaklaşık nasıl etiketlenir?
   *İpucu:* Kaynak güvenilirliği harfi ile bilgi doğruluğu rakamının **birbirinden bağımsız** değerlendirildiğini hatırlayın (ör. `B3` veya `B4`).

3. **Soru:** Bir geminin AIS vericisini açık denizde bilinçli olarak kapatması ("AIS gap / dark activity") tek başına yasa dışı faaliyet kanıtı mıdır?
   *İpucu:* Uydu kapsama boşluğu, teknik arıza ve güvenli seyir nedenleriyle alternatif hipotezleri (**ACH**) değerlendirin.

4. **Soru:** **Doğrulama önyargısı (confirmation bias)** nedir ve ACH matrisi bu önyargıyı nasıl sınırlar?
   *İpucu:* Tüm kanıtları aynı anda tüm hipotezlere karşı sütun sütun değil **satır satır (kanıt bazlı)** puanlamayı açıklayın.

5. **Soru:** Web üzerindeki önemli bir açık kaynak delilini rapora eklerken yalnızca URL bağlantısı vermek neden yetersizdir?
   *İpucu:* Bağlantı ölümü (*link rot*), içerik düzenlenmesi ve kriptografik bütünlük (`SHA-256` + arşivleme) gereksinimini açıklayın.

---

## Kaynakça

- **Richards J. Heuer Jr.** — *Psychology of Intelligence Analysis*, Center for the Study of Intelligence (CIA).
- **Eliot Higgins** — *We Are Bellingcat: Global Crime, Online Sleuths, and the Bold Future of News*, Bloomsbury.
- **Michael Bazzell** — *Open Source Intelligence Techniques: Resources for Searching and Analyzing Online Information*.
- **Berkeley Protocol** — *Berkeley Protocol on Digital Open Source Investigations*, OHCHR & UC Berkeley.
- **NATO** — *AJP-2.1 (Allied Joint Doctrine for Intelligence Procedures)* — Admiralty derecelendirme standardı.
