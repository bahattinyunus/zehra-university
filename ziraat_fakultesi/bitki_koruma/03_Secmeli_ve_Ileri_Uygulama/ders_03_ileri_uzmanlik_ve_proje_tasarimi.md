[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Bitki Koruma: İleri Uzmanlık ve Proje Tasarımı
### *Bitki Koruma · Kademe 03 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Bitki Koruma** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları (pestisit direnci, maksimum kalıntı limitleri `MRL`, arı/polinatör güvenliği, iklim değişikliği kaynaklı yeni istilacı türler, bütçe ve mevzuat) altında uçtan uca **Entegre Zararlı Yönetimi (*IPM*)** projesi tasarlamasını sağlar. İleri bitki koruma, zararlıyı her koşulda sıfırlamaya değil; ekolojik dengeyi ve çiftçi kârlılığını koruyarak popülasyonu **Ekonomik Zarar Eşiği (`EIL`)** altında tutmaya odaklanır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Kademe 03 öğrencisi aşağıdaki dört uzmanlaşma hattından birini seçerek 14 haftalık saha/analiz tabanlı bir tasarım projesi yürütür:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hassas & Dijital Bitki Koruma** | İHA multispektral/NDVI stres tespiti, tuzak ağları, hastalık tahmin-uyarı modelleri | Değişken oranlı ilaçlama haritası ve erken uyarı raporu |
| **Biyolojik Mücadele & Biyopestisit** | Predatör/parazitoit salımı, *Bacillus thuringiensis*, feromon şaşırtma teknikleri | Örtü altı / bahçe biyolojik mücadele protokolü |
| **Pestisit Direnç Yönetimi & `IRAC`/`FRAC`** | Etki mekanizması rotasyonu, biyodeney (*bioassay*), `LC50` hesaplama ve `MRL` uyumu | Çok yıllık direnç kırma ve ruhsatlı ilaçlama takvimi |
| **Karantina, İstilacı Türler & İklim Riski** | Hastalık üçgeni modelleme, derece-gün (*GDD*) tahmini, tohum/fide biyogüvenliği | Bölgesel zararlı risk haritası ve biyogüvenlik eylem planı |

### 1.1 Ekonomik Zarar Eşiği (`EIL`) ve Derece-Gün (`GDD`) Denklemleri
Rasyonel kimyasal veya biyolojik müdahale kararı, zararlı sayısına değil **maliyet–fayda dengesine** dayanır:

$$\mathrm{EIL} = \frac{C}{V \cdot I \cdot D \cdot K}$$

Burada $C$ mücadele maliyeti ($\mathrm{TL/da}$), $V$ ürün piyasa değeri ($\mathrm{TL/kg}$), $I$ zararlı birimi başına hasar yoğunluğu, $D$ hasar başına verim kaybı ($\mathrm{kg/da}$) ve $K$ mücadelenin kontrol etkinliği oranıdır ($0 < K \le 1$). Zararlının gelişim zamanlamasını tahmin etmek için ise **Büyüme Derece-Gün (`GDD`)** birikimi izlenir:

$$\mathrm{GDD} = \sum \max\left(0,\ \frac{T_{\max} + T_{\min}}{2} - T_{\text{taban}}\right)$$

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Bitki Koruma** projelerinde yalnızca “en yüksek öldürme yüzdesi” hedeflenmez; aşağıdaki dört kısıt eşzamanlı optimize edilir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Etkinlik / Verim Koruma** | Zararlı popülasyonu ekonomik eşiğin altında tutulup pazarlanabilir verim korunuyor mu? | Rastgele bloklar denemesi (`RCBD`), `ANOVA`, Abbott/Henderson–Tilton formülü |
| **Güvenilirlik / Direnç Riski** | Aynı etki grubunun (`IRAC`/`FRAC`) tekrarıyla direnç gelişme riski yönetiliyor mu? | Rotasyon matrisi, alternatif biyolojik/kültürel katman |
| **Maliyet / Kaynak** | Dekar başına mücadele, işçilik ve su maliyeti çiftçi gelirine göre sürdürülebilir mi? | Fayda–maliyet oranı (`BCR`) ve `EIL`/`ET` duyarlılık tablosu |
| **Etik / Çevre & Gıda Güvenliği** | `MRL`, son ilaçlama ile hasat arası süre (`PHI`), arı/faydalı fauna ve yeraltı suyu korunuyor mu? | Mevzuat kontrol listesi, kalıntı analizi ve tampon bölge planı |

```mermaid
flowchart TD
    A["Saha Sürveyi & Tanı\n(Zararlı/Hastalık Teşhisi, GDD, NDVI)"] --> B["Eşik Analizi (EIL / ET)\nve Hastalık Üçgeni"]
    B --> C{"ET Aşıldı mı?"}
    C -->|"Hayır"| D["İzlemeye Devam &\nKültürel/Biyolojik Destek"]
    C -->|"Evet"| E["Alternatif Mücadele Matrisi\n(IRAC/FRAC Rotasyonu, Biyolojik, Hassas İlaç)"]
    E --> F["Doğrulama & Etkinlik Ölçümü\n(Abbott %, MRL, Arı Güvenliği)"]
    F --> G["Sezon Sonu Raporu & Jüri Savunması"]
```

---

## 3. Uygulamalı Proje Geliştirme Aşamaları (14 Hafta)

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Hedef kültür ve zararlı/hastalık kompleksi (ör. elmada elma içkurdu *Cydia pomonella* veya domateste *Tuta absoluta*), parsel özellikleri, ihracat `MRL` sınırları ve başarı ölçütleri netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** Konvansiyonel takvim bazlı ilaçlama ile **IPM + feromon/biyolojik + seçici ilaç** alternatifi etkinlik, maliyet ve kalıntı riski matrisiyle karşılaştırılır.
3. **Prototip, Deneme ve Doğrulama (Hafta 6–11):** `RCBD` deneme deseni, tuzak/İHA verisi veya kalibrasyon raporu kurulup istatistiksel olarak (`R/agricolae` veya `Jamovi`) analiz edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir analiz dosyaları, güvenlik veri sayfaları (`SDS`) ve çiftçi uygulama kartı jüriye sunulur.

---

## 4. Adım Adım Atölye Vakası: Ekonomik Zarar Eşiği (`EIL`) ve `NDVI` Destekli Müdahale

**Senaryo:** Bir üreticinin $50\,\text{da}$ elma bahçesinde zararlı mücadelesi planlanmaktadır. Seçici ilaç + uygulama maliyeti **$C = 600\,\mathrm{TL/da}$**, elma satış fiyatı **$V = 20\,\mathrm{TL/kg}$**, tuzak/sürvey başına hasar faktörü $I \cdot D = 10\,\mathrm{kg/da}$ ve uygulamanın beklenen etkinliği **$K = 0{,}80$**'dir. Ayrıca **uygulama öncesi** 100 yaprakta ortalama $40$ canlı zararlı sayılmış; uygulamadan 7 gün sonra ilaçlı parselde **$6$**, ilaçsız kontrolde ise doğal ölümlerle **$30$** canlı zararlı kaydedilmiştir.

**Adım 1 — Ekonomik Zarar Eşiği (`EIL`) ve Ekonomik Eşik (`ET`):**
$$\mathrm{EIL} = \frac{C}{V \cdot I \cdot D \cdot K} = \frac{600}{20 \times 10 \times 0{,}80} = \frac{600}{160} = \mathbf{3{,}75\,\text{zararlı birimi}}$$

Pratikte müdahale kararı zararın önüne geçmek için genellikle `EIL`'in %75–80'i olan **Ekonomik Eşik (`ET`)** düzeyinde ($\approx \mathbf{3{,}0\,\text{birim}}$) alınır.

**Adım 2 — Gerçek Mücadele Etkinliği (Henderson–Tilton Formülü):**
Hem uygulama öncesi farkı hem de kontrol parselindeki doğal değişimi hesaba katan doğru etkinlik formülü:
$$\%E = \left(1 - \frac{T_a \cdot C_b}{T_b \cdot C_a}\right) \times 100$$

Bu örnekte başlangıç sayıları eşit ($T_b = C_b = 40$) olduğu için sadeleşir:
$$\%E = \left(1 - \frac{6}{30}\right) \times 100 = (1 - 0{,}20) \times 100 = \mathbf{\%80{,}0}$$

**Adım 3 — Uygulamalı Yorum:** Etkinlik beklenen $K = 0{,}80$ ile tam örtüşmektedir. Eğer yalnızca “$40$'tan $6$'ya düştü = %85” denseydi kontrol parselindeki %25'lik doğal düşüş göz ardı edilerek etkinlik **abartılı** raporlanmış olurdu!

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Tarlada tek bir zararlı bile görülürse hemen geniş spektrumlu ilaç atılmalıdır.”**  
   *Eleştirel Analiz:* Eşik (`ET`) altındaki ilaçlama, kârı düşürmenin yanında faydalı predatörleri yok eder ve **ikincil zararlı patlamasına** (ör. kırmızı örümcek artışı) yol açar.
2. **“İki ilacı doz düşürerek sürekli karıştırmak direnci önler.”**  
   *Eleştirel Analiz:* Etiket dışı düşük doz, kısmi dayanıklı bireyleri hayatta bırakıp direnci **hızlandırır**. Doğru strateji etiket dozunda ve farklı `IRAC`/`FRAC` etki mekanizmalı gruplarla kuşak bazlı rotasyondur.
3. **“Biyolojik mücadele ajanları kimyasallarla tamamen aynı hızda etki eder.”**  
   *Eleştirel Analiz:* Biyolojik ürünler daha yavaş ama kalıcı ve kalıntısız kontrol sağlar; başarı için erken salım, uygun nem/sıcaklık ve seçici ilaç uyumu şarttır.

---

## 6. Öz Değerlendirme Soruları

1. **‘Ekonomik Zarar Eşiği (`EIL`)’ ile ‘Ekonomik Eşik (`ET`)’ arasındaki farkı ve neden `ET < EIL` seçildiğini açıklayın.**  
   *İpucu: Müdahale uygulaması için gereken lojistik ve etki süresinde popülasyonun büyümeye devam etmesini vurgulayın.*
2. **Ürün piyasa fiyatı ($V$) yarıya düştüğünde `EIL` nasıl değişir ve bu durum çiftçinin ilaçlama kararını nasıl etkiler?**  
   *İpucu: $V$ paydada olduğu için `EIL` iki katına çıkar; düşük gelirli üründe agresif kimyasal harcama rasyonel olmaktan çıkar.*
3. **Henderson–Tilton formülü, uygulama öncesi–sonrası basit yüzde hesabından neden bilimsel olarak üstündür?**  
   *İpucu: Kontrol parselindeki doğal iklim/predatör kaynaklı ölüm dalgalanmasını düzeltmesini açıklayın.*
4. **`IRAC`/`FRAC` etki mekanizması kodlarını proje takviminde kullanmak neden pestisit direncini yavaşlatır?**  
   *İpucu: Farklı ticari isimlere sahip aynı etki gruplu ilaçların farkında olmadan arka arkaya kullanılmasını önleme işlevini yazın.*
5. **Çiçeklenme dönemindeki bir meyve bahçesinde arı ve tozlayıcıları korumak için uygulayacağınız üç somut önlemi sıralayın.**  
   *İpucu: Gündüz ilaçlama yasağı, arıya zehirsiz/seçici preparat, yabancı ot çiçek yönetimi ve arıcılara ön bildirim.*

---

## 7. Önerilen İleri Araç Yığını

- **Hassas Tarım & CBS:** `QGIS`, `ESA SNAP`, `Google Earth Engine`, `Arduino/LoRa` tuzak sensörleri
- **İstatistik & Veri:** `R (agricolae)`, `Jamovi`, `Python (pandas)`
- **Yönetim & Kayıt:** `FarmOS`, `IRAC/FRAC` rehberleri, `Excel/Sheets`, `Zotero`

---

## Kaynakça

- Pedigo, L. P., Rice, M. E., & Krell, R. K. (2021). *Entomology and Pest Management* (7th ed.). Waveland Press.
- Agrios, G. N. (2005). *Plant Pathology* (5th ed.). Elsevier Academic Press.
- Radcliffe, E. B., Hutchison, W. D., & Cancelado, R. E. (Eds.). (2009). *Integrated Pest Management*. Cambridge University Press.
- FAO. (2020). *Guidelines on Integrated Pest Management (IPM)*. Food and Agriculture Organization.
- IRAC & FRAC. (2024). *Mode of Action Classification Schemes*. Resistance Action Committees.
- Abbott, W. S. (1925). A method of computing the effectiveness of an insecticide. *Journal of Economic Entomology*, 18(2), 265–267.
