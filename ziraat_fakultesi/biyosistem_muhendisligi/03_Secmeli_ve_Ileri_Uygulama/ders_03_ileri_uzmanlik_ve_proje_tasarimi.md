[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Biyosistem Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Biyosistem Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Biyosistem Mühendisliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Biyosistem Mühendisliği, klasik tarım makineleri ve sulama disiplinlerini sensör ağları, enerji dengesi modellemesi, sera iklimlendirmesi ve hassas tarım optimizasyonuyla bütünleştiren modern bir mühendislik alanıdır. Küresel iklim değişikliği ve azalan tatlı su rezervleri altında biyolojik üretim sistemlerinin verimliliği, bitkinin fizyolojik su tüketimini (evapotranspirasyon) doğru tahmin edip suyu minimum enerji kaybıyla kök bölgesine iletme becerisine bağlıdır.

Kademe 03 ileri proje tasarımı, Penman-Monteith temelli günlük su bütçesinden hidrolik şebeke debisine ve pompa elektrik gücü hesabına kadar uçtan uca bir mühendislik zinciri kurar. Sadece tarımsal verimi değil, uygulama randımanını ($\eta_u$) ve pompa verimini ($\eta_p$) birlikte optimize eden tasarımlar, hem su stresini hem de karbon ayak izini eşzamanlı olarak azaltır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hassas & Dijital Tarım** | İHA, uydu görüntüsü, sensör ve otomatik sulama | NDVI/verim optimizasyon raporu |
| **Islah & Biyoteknoloji** | Kurağa/hastalığa dayanıklı çeşit ve verim artırma | Deneme tasarımı ve analiz raporu |
| **Sürdürülebilir & Organik Üretim** | Onarıcı tarım, karbon tutulumu ve sertifikalı üretim | Organik/İyi Tarım geçiş planı |
| **Gıda Güvenliği & Soğuk Zincir** | HACCP, raf ömrü, işleme teknolojisi ve kalite | HACCP planı ve izlenebilirlik dosyası |

<!-- uaos:gorsel -->
![Drip irrigation](../../../assets/lessons/drip_irrigation.webp)

> **🔎 Kavram Odağı · Drip irrigation** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Drip_irrigation)
>
> *Görsel: Borisshin · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Button_dripper.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Biyosistem Mühendisliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Damla Sulama Su Bütçesi, Sistem Debisi ve Pompa Gücü Hesabı

$A = 10\,\text{ha}$ ($100{,}000\,\text{m}^2$) bir elma bahçesi için damla sulama sistemi tasarlanmaktadır. Günlük referans buharlaşma-terleme $ET_0 = 6{,}0\,\text{mm/gün}$, ürün katsayısı $K_c = 0{,}85$, damla sulama uygulama randımanı $\eta_u = 0{,}90$, toplam manometrik yükseklik $H = 35\,\text{m}$ ve pompa verimi $\eta_p = 0{,}72$'dir.

1. **Net ve brüt su ihtiyacı:**
$$ET_c = ET_0 \cdot K_c = 6{,}0 \times 0{,}85 = 5{,}10\,\text{mm/gün}, \qquad I_b = \frac{ET_c}{\eta_u} = \frac{5{,}10}{0{,}90} \approx 5{,}667\,\text{mm/gün}$$
2. **Günlük toplam hacim ve debi (günde 8 saat çalıştırma):**
$$V = 100{,}000 \times 0{,}005667 = 566{,}67\,\text{m}^3/\text{gün}$$
$$Q = \frac{566{,}67}{8 \times 3600} \approx 0{,}01968\,\text{m}^3/\text{s} = 19{,}68\,\text{L/s}$$
3. **Gerekli pompa mil gücü:**
$$P = \frac{\rho g Q H}{\eta_p} = \frac{1000 \times 9{,}81 \times 0{,}01968 \times 35}{0{,}72} \approx 9384\,\text{W} \approx 9{,}38\,\text{kW}$$
Tasarım güvenliği için piyasada $\%15$–$20$ rezervle $11\,\text{kW}$ standart elektrik motoru seçilmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Referans $ET_0$ Doğrudan Bitkinin Sulama İhtiyacıdır:** $ET_0$ yalnızca referans çim yüzeyi temsil eder; bahçenin gerçek tüketimi gelişim dönemine özgü $K_c$ katsayısı ile çarpılmalıdır.
2. **Damla Sulama Verimi Her Koşulda %100'dür:** Buharlaşma, düzensiz damlatıcı debisi, boru sızıntıları ve aşırı derin sızma nedeniyle gerçek uygulama randımanı genellikle %85–92 bandındadır.
3. **Sulama Süresini Yarıya İndirmek Pompa Enerjisini Değiştirmez:** Aynı hacmi 4 saatte basmak debiyi iki katına çıkarır; sürtünme kayıpları debinin karesiyle arttığı için $H$ ve gereken güç ciddi biçimde büyür.

---

## 6. Öz Değerlendirme Soruları

1. Aynı bahçe salma sulama ($\eta_u = 0{,}60$) ile sulansaydı günlük brüt su ihtiyacı kaç $\text{m}^3$ olurdu?
   *İpucu: Net $ET_c = 5{,}10\,\text{mm/gün}$ değerini 0,60'a bölüp $100{,}000\,\text{m}^2$ ile çarparak damla sulamayla karşılaştırın.*
2. Pompa verimi 0,72 yerine eskime nedeniyle 0,54'e düşerse gerekli elektrik gücü yüzde kaç artar?
   *İpucu: $0{,}72 / 0{,}54$ oranını hesaplayarak yıllık elektrik faturasına etkisini değerlendirin.*
3. Bahçeyi iki eşit sulama parselinde (5 ha + 5 ha) ardışık çalıştırmak boru çapı ve pompa gücüne nasıl avantaj sağlar?
   *İpucu: Anlık debi $Q$'nun yarıya inmesinin hidrolik kayıplar ve ilk yatırım maliyeti üzerindeki etkisini tartışın.*

---

## 7. Önerilen İleri Araç Yığını

- **Hassas Tarım & CBS:** `QGIS`, `ESA SNAP`, `Google Earth Engine`, `Arduino/LoRa`
- **İstatistik & Veri:** `R (agricolae)`, `Jamovi`, `Python (pandas)`
- **Yönetim & Kayıt:** `FarmOS`, `Excel/Sheets`, `Zotero`
