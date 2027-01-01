[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Bağcılık: İleri Uzmanlık ve Proje Tasarımı
### *Bağcılık · Kademe 03 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Bağcılık** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Bağcılık, terroir ekolojisi, asma fizyolojisi ve modern tarım ekonomisini birleştiren köklü bir uygulamalı bilim dalıdır. Asmanın (*Vitis vinifera*) tomurcuk patlamasından çiçeklenmeye, ben düşmeden teknolojik ve fenolik olgunluğa uzanan fenolojik takvimi, büyük ölçüde sıcaklık birikimi, güneşlenme ve toprak su stresi tarafından yönetilir. Amerine ve Winkler'ın 1944'te geliştirdiği ısı toplamı (GDD) sınıflandırması, bir bölgede hangi üzüm çeşidinin dengeli olgunlaşacağını belirlemenin temel nicel aracıdır.

Kademe 03 ileri uygulama ve proje tasarımı, bağ yönetimini yalnızca geleneksel budama deneyimine değil; meteorolojik derece-gün hesaplarına, şeker (Brix) ve titrasyon asitliği oranına dayalı objektif hasat kararlarına bağlar. Sofralık ve şaraplık üretim hedefleri birbirinden farklı olgunluk pencereleri gerektirdiğinden, yanlış tarihte yapılan birkaç günlük erken veya geç hasat doğrudan ürünün piyasa sınıfını değiştirir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hassas & Dijital Tarım** | İHA, uydu görüntüsü, sensör ve otomatik sulama | NDVI/verim optimizasyon raporu |
| **Islah & Biyoteknoloji** | Kurağa/hastalığa dayanıklı çeşit ve verim artırma | Deneme tasarımı ve analiz raporu |
| **Sürdürülebilir & Organik Üretim** | Onarıcı tarım, karbon tutulumu ve sertifikalı üretim | Organik/İyi Tarım geçiş planı |
| **Gıda Güvenliği & Soğuk Zincir** | HACCP, raf ömrü, işleme teknolojisi ve kalite | HACCP planı ve izlenebilirlik dosyası |

<!-- uaos:gorsel -->
![Vitis vinifera üzüm asması](../../../assets/lessons/vitis_vinifera.webp)

> **🔎 Kavram Odağı · Vitis vinifera üzüm asması** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Vitis_vinifera)
>
> *Görsel: Wikimedia Commons · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cabernet_Sauvignon_Gaillac.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Bağcılık** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen ölçüt ölçülebilir düzeyde karşılanıyor mu? | Kıyaslama, test verisi veya pilot uygulama |
| **Güvenilirlik / Risk** | Kenar durumlar ve olası arıza modları yönetiliyor mu? | Stres testi, FMEA veya duyarlılık analizi |
| **Maliyet / Kaynak** | Zaman, bütçe, enerji veya iş gücü sınırı korunuyor mu? | Bütçe/maliyet tablosu ve alternatif analizi |
| **Etik / Sürdürülebilirlik** | Yasal, çevresel ve toplumsal etki kabul edilebilir mi? | Mevzuat, gizlilik ve yaşam döngüsü kontrolü |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, ölçülebilir başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yaklaşım avantaj/dezavantaj matrisiyle karşılaştırılır ve gerekçeli seçim yapılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan model, analiz, vaka dosyası veya tasarım iterasyonlarla test edilerek revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir dosyalar ve yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Winkler Isı Toplamı (GDD) ve Hasat Olgunluk Oranı Hesabı

Bir Ege bölgesi bağında $180$ günlük aktif vejetasyon döneminde günlük ortalama sıcaklıkların ortalaması $\bar{T} = 21{,}5^\circ\text{C}$ olarak ölçülmüş olup tüm günlerde $T_{\text{ort}} > T_{\text{taban}} = 10{,}0^\circ\text{C}$ koşulu sağlanmaktadır. Hasat öncesi alınan şıra örneğinde çözünür kuru madde $23{,}4^\circ\text{Brix}$ ve tartarik asit cinsinden titrasyon asitliği $6{,}5\,\text{g/L}$ bulunmuştur.

1. **Winkler Isı Toplamı (GDD):**
$$GDD = \sum_{i=1}^{180} (T_i - 10{,}0) = 180 \times (21{,}5 - 10{,}0) = 180 \times 11{,}5 = 2070^\circ\text{C}\cdot\text{gün}$$
$2070^\circ\text{C}\cdot\text{gün}$ değeri **Winkler Bölge IV (Sıcak İklim: 1945–2222)** sınıfına girer.
2. **Brix / Asitlik olgunluk oranı:**
$$\text{Olgunluk Oranı} = \frac{\text{Brix}}{\text{TA (g/L)}} = \frac{23{,}4}{6{,}5} = 3{,}60$$
3. **Teknik yorum:** $3{,}60$ oranı sek şaraplık dengeli olgunluk aralığı ($\approx 3{,}0$–$3{,}8$) içindedir. Sıcak iklimde yüksek gece sıcaklıkları malik asit solunumunu hızlandırdığından, hasadın birkaç gün gecikmesi şekeri yükseltip asitliği $5{,}0\,\text{g/L}$ altına düşürerek şarabın tazeliğini bozabilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **En Yüksek Brix Değeri Her Zaman En Kaliteli Üzümü Gösterir:** Aşırı yüksek şeker beraberinde düşük asitlik ve yüksek pH getirerek fermentasyon riski ve dengesiz alkol-asit profili yaratır.
2. **GDD Sadece Toplam Yıllık Sıcaklıktır:** Asma fizyolojik eşiği $10^\circ\text{C}$ altındaki günler ve gece-gündüz sıcaklık farkları toplam GDD'nin tek başına gösteremediği asitlik korumasını etkiler.
3. **Tüm Çeşitler Aynı Terbiye ve Budama Sistemine Uygundur:** Göz verimliliği ve sürgün gelişim gücü çeşide özgüdür; kısa budama her çeşitte dengeli salkım yükü vermez.

---

## 6. Öz Değerlendirme Soruları

1. Hasat 10 gün geciktirilip Brix 25,0 ve asitlik 5,0 g/L olursa yeni olgunluk oranı kaça çıkar ve nasıl yorumlanır?
   *İpucu: 25,0/5,0 = 5,0 oranının dengeli aralıkla (3,0–3,8) farkını açıklayın.*
2. GDD değeri aynı (2070) olan iki bölgeden gece sıcaklığı daha serin olanın asitlik dengesi neden genellikle daha iyidir?
   *İpucu: Gece solunumuyla parçalanan malik asit mekanizmasını sıcaklık farkıyla ilişkilendirin.*
3. Büyüme döneminde 10 gün boyunca ortalama sıcaklık $8^\circ\text{C}$ olarak gerçekleşirse bu günler GDD toplamına negatif değer olarak eklenir mi?
   *İpucu: Derece-gün tanımında $\max(0, T_{\text{ort}} - T_{\text{taban}})$ kuralının neden kullanıldığını belirtin.*

---

## 7. Önerilen İleri Araç Yığını

- **Hassas Tarım & CBS:** `QGIS`, `ESA SNAP`, `Google Earth Engine`, `Arduino/LoRa`
- **İstatistik & Veri:** `R (agricolae)`, `Jamovi`, `Python (pandas)`
- **Yönetim & Kayıt:** `FarmOS`, `Excel/Sheets`, `Zotero`
