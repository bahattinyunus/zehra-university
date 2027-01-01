[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Tekstil Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Tekstil Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Doğada hiçbir şey yoktan var olmaz, var olan da yok olmaz; yalnızca biçim değiştirir.” — **Antoine Lavoisier***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Tekstil Mühendisliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Tekstil mühendisliğinde ileri uzmanlık ve proje tasarımı; lif-iplik-kumaş yapısal mekaniğini teknik tekstiller (tıbbi, kompozit takviyeli, koruyucu), akıllı tekstiller ve düşük çevresel etkili boya-terbiye süreçleriyle birleştirir. Bir kumaşın mekanik dayanımı, hava geçirgenliği ve ıslanma davranışı yalnızca kullanılan polimerden değil; çözgü-atkı sıklığı, iplik numarası ve dokuma kıvrımı (crimp) geometrisinden doğrudan etkilenir.

Günümüzde Avrupa Yeşil Mutabakatı ve dijital ürün pasaportu (DPP) beklentileri doğrultusunda tasarım kararları su ayak izi, enerji tüketimi ve geri dönüştürülebilirlik metrikleriyle birlikte optimize edilir. İleri proje tasarımında mühendis, hedef teknik performansı (GSM, kopma mukavemeti) sağlarken flotte oranı (liquor ratio) ve kimyasal tüketimini asgariye indiren proses ödünleşimlerini sayısal olarak doğrular.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **İleri Malzemeler & Kompozitler** | Biyomalzeme, seramik, polimer ve yüksek performanslı alaşımlar | Karakterize edilmiş numune ve rapor |
| **Proses Tasarımı & Ölçek Büyütme** | PFD/P&ID, simülasyon ve enerji entegrasyonu (Pinch) | Aspen/DWSIM proses simülasyonu |
| **Biyoproses & Sürdürülebilir Üretim** | Fermantasyon, karbon yakalama ve döngüsel ekonomi | Yeşil proses yaşam döngüsü dosyası |
| **Proses Güvenliği & Kalite** | HAZOP, LOPA, istatistiksel proses kontrolü (SPC) | Risk ve güvenlik denetim paketi |

<!-- uaos:gorsel -->
![Tekstil üretimi](../../../assets/lessons/textile_manufacturing.webp)

> **🔎 Kavram Odağı · Tekstil üretimi** — Tekstil üretimi; lifin önce ipliğe, daha sonra giysiye dönüştürülmesine dayanan bir endüstri dalıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Tekstil_%C3%BCretimi)
>
> *Görsel: Museokeskus Vapriikki · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Finlaysonin_kutojia_vuonna_1951._Kuva_Veikko_Kanninen,_Vapriikin_kuva-arkisto._(16248493129).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Tekstil Mühendisliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Dokuma Kumaş Gramajı (GSM) Hesabı ve Düşük Flotte Oranlı Boyama Tasarrufu

Bezayağı bir pamuklu teknik kumaşta çözgü iplik sıklığı $n_1 = 28\text{ tel/cm}$, atkı sıklığı $n_2 = 24\text{ tel/cm}$, her iki iplik numarası $T_1 = T_2 = 30\text{ tex}$, çözgü kıvrımı $c_1 = 0{,}06$ ve atkı kıvrımı $c_2 = 0{,}08$ olarak verilmiştir. Kıvrımlı dokuma gramajı (g/$\text{m}^2$):

$$\text{GSM} = \frac{n_1 T_1 (1 + c_1) + n_2 T_2 (1 + c_2)}{10}$$

Çözgü ve atkı katkıları ayrı ayrı hesaplandığında:

$$\text{GSM}_{\text{çözgü}} = \frac{28 \times 30 \times 1{,}06}{10} = 89{,}04\text{ g/m}^2, \quad \text{GSM}_{\text{atkı}} = \frac{24 \times 30 \times 1{,}08}{10} = 77{,}76\text{ g/m}^2$$

Toplam kumaş gramajı $89{,}04 + 77{,}76 = 166{,}8\text{ g/m}^2$'dir. Bu kumaştan $1000\text{ kg}$ partinin boyanmasında konvansiyonel $1:12$ flotte oranı $12\,000\text{ L}$ su tüketirken, ultra düşük flotte oranlı jet boyama makinesinde ($1:5$) tüketim $5000\text{ L}$'ye inerek $\%58{,}3$ su ve buna paralel ısıl buhar tasarrufu sağlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kumaş gramajını hesaplarken çözgü ve atkı kıvrım (crimp) payını ihmal etmek:** Kıvrım payı dışlandığında kumaş kütlesi $\%6$–$10$ eksik tahmin edilir; büyük parti üretiminde hammadde maliyeti ve büzülme sapması oluşur.
2. **Flotte oranını düşürmenin yalnızca su faturasını azalttığını sanmak:** Daha az su ısıtıldığından doğalgaz/buhar enerjisi düşer, tuz-yardımcı kimyasal dozajı azalır ve arıtma tesisi yükü hafifler.
3. **Geri dönüştürülmüş lif oranını artırmanın otomatik olarak sürdürülebilirlik garantilediğini varsaymak:** Mekanik geri dönüşümde lif boyu kısalabilir; karıştırma oranı, dayanım kaybı ve kullanım ömrü birlikte değerlendirilmeden net ekolojik fayda belirlenemez.

---

## 6. Öz Değerlendirme Soruları

1. Aynı kumaşta iplik numarası $30\text{ tex}$ yerine $20\text{ tex}$ (daha ince) kullanılırsa toplam GSM ne kadar olur?
   *İpucu: GSM iplik tex değeriyle doğrusal orantılı olduğundan $166{,}8 \times (20/30) = 111{,}2\text{ g/m}^2$ değerine iner.*
2. Flotte oranı $1:5$'e indirildiğinde boyama düzgünlüğü (levelness) açısından hangi proses riskine dikkat edilmelidir?
   *İpucu: Düşük su hacminde boyarmadde derişimi ve mekanik temas yükseldiğinden kumaş-flotte çevrim hızının ve sıcaklık rampasının hassas kontrolü gerekir.*
3. Teknik tekstilde koruyucu kumaş tasarlarken yüksek mukavemet ile termal konfor arasında nasıl bir ödünleşim ortaya çıkar?
   *İpucu: Sık dokuma ve kaplama delinme/alev direncini artırır fakat hava ile su buharı geçirgenliğini düşürerek ısı stresi yaratabilir.*

---

## 7. Önerilen İleri Araç Yığını

- **Proses Simülasyonu:** `DWSIM`, `Cantera`, `Python (thermo, CoolProp)`
- **Karakterizasyon & Görüntü:** `ImageJ/Fiji`, `VESTA`, `GSAS-II`, `Origin/SciPy`
- **Moleküler & Veri:** `RDKit`, `ASE`, `Jupyter`, `LibreOffice Calc`
