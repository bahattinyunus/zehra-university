[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 CFA (Chartered Financial Analyst): İleri Uzmanlık ve Proje Tasarımı
### *CFA (Chartered Financial Analyst) · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **CFA (Chartered Financial Analyst)** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

CFA ileri uzmanlık düzeyi, tekil finansal oran okumalarının ötesine geçerek kurumsal değerleme, sabit getirili menkul kıymet risk yönetimi, türev araçlarla korunma (hedging) ve portföy performans atfını bütünleşik bir yatırım komitesi disipliniyle birleştirir. Yatırım kararlarında mutlak getiri kadar alınan faktör riski, likidite primi ve vergi sonrası nakit akışı tutarlılığı da sorgulanır.

İleri proje tasarımında analist, yalnızca nokta tahmini bir hedef fiyat üretmekle yetinmemeli; ağırlıklı ortalama sermaye maliyeti (WACC), terminal büyüme oranı ve faaliyet marjı varsayımlarına yönelik duyarlılık ile senaryo matrisleri oluşturmalıdır. Bu yaklaşım, CFA Etik ve Mesleki Standartlar Kodunun gerektirdiği objektiflik, makul dayanak (reasonable basis) ve çıkar çatışması şeffaflığının uygulamalı karşılığıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Kantitatif Finans & Değerleme** | Portföy optimizasyonu, türev fiyatlama ve şirket değerleme | DCF + Monte Carlo değerleme modeli |
| **Ekonometri & Politika Analizi** | Nedensel çıkarım, makro tahmin ve etki değerlendirme | Politika etki analizi makalesi |
| **Denetim, Vergi & Raporlama** | IFRS/TFRS uyumu, iç denetim ve vergi planlaması | Tam mali tablo denetim dosyası |
| **Risk, Bankacılık & Sigorta** | Kredi/piyasa riski, Basel III ve aktüeryal fiyatlama | Stres testi ve risk raporu |

<!-- uaos:gorsel -->
![Mum grafiği](../../../assets/lessons/candlestick_chart.webp)

> **🔎 Kavram Odağı · Mum grafiği** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Candlestick_chart)
>
> *Görsel: Probe-meteo.com · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Candlestick_chart_scheme_01-en.svg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **CFA (Chartered Financial Analyst)** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İki Aşamalı FCFF İndirgenmiş Nakit Akışı Değerlemesi ve Terminal Değer Ağırlığı

Bir sanayi şirketinin hedef sermaye yapısında özsermaye ağırlığı $w_e = 0{,}70$, borç ağırlığı $w_d = 0{,}30$, özsermaye maliyeti $r_e = 11{,}5\%$, vergi öncesi borç maliyeti $r_d = 6{,}0\%$ ve kurumlar vergisi oranı $T = 25\%$ olsun:

$$\text{WACC} = 0{,}70(0{,}115) + 0{,}30(0{,}060)(1 - 0{,}25) = 0{,}0805 + 0{,}0135 = 9{,}40\%$$

Cari firma serbest nakit akışı $\text{FCFF}_0 = 100{,}0\text{ milyon TL}$; büyüme oranları $g_1 = 8\%$, $g_2 = 6\%$ ve ikinci yıl sonrası kalıcı $g = 3\%$ varsayılsın. Tahmini nakit akışları $\text{FCFF}_1 = 108{,}0$, $\text{FCFF}_2 = 114{,}48\text{ milyon TL}$ ve ikinci yıl sonundaki terminal değer:

$$\text{TV}_2 = \frac{114{,}48 \times 1{,}03}{0{,}094 - 0{,}03} = \frac{117{,}9144}{0{,}064} = 1842{,}41\text{ milyon TL}$$

Firma değeri:

$$V_0 = \frac{108{,}0}{1{,}094} + \frac{114{,}48 + 1842{,}41}{1{,}094^2} = 98{,}72 + 1635{,}05 \approx 1733{,}8\text{ milyon TL}$$

Toplam değerin $\%88$'den fazlasının terminal değerden gelmesi, $g$ ve WACC varsayımlarındaki küçük sapmaların bile değerlemeyi sert biçimde değiştireceğini gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **FCFF nakit akışlarını özsermaye maliyetiyle ($r_e$) iskonto etmek:** FCFF tüm sermaye sağlayıcılarına (borç + özsermaye) ait olduğundan WACC ile iskonto edilmelidir; özsermaye maliyeti yalnızca FCFE için uygundur.
2. **Terminal büyüme oranını ekonominin uzun dönem nominal büyümesinin üzerinde tutmak:** Bir şirketin sonsuza dek ekonomiden hızlı büyümesi sonunda tüm ekonomiyi aşması anlamına gelir; bu nedenle $g$ makul uzun dönem nominal GSYH artışıyla sınırlandırılır.
3. **Muhasebe defter değeri ağırlıklarıyla WACC hesaplamak:** Sermaye maliyeti güncel piyasa fırsat maliyetini yansıttığından borç ve özsermaye ağırlıklarında defter değeri yerine piyasa değeri (veya hedef yapı) kullanılmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki örnekte kalıcı büyüme $g = 3\%$ yerine $2\%$ alınırsa firma değeri nasıl etkilenir?
   *İpucu: $\text{TV}_2 = 114{,}48(1{,}02)/(0{,}094 - 0{,}02)$ hesabını yapıp iskonto ederek %1'lik $g$ değişiminin değer üzerindeki esnekliğini ölçün.*
2. Firma değerinden özsermaye değerine geçerken net borcun yanı sıra hangi bilanço kalemleri çıkarılır veya eklenir?
   *İpucu: İmtiyazlı hisseler ve azınlık payları çıkarılır; faaliyet dışı nakit ve likit menkul kıymetler net borç hesabında düşülmüşse ayrıca çift sayılmamalıdır.*
3. Düşük likiditeli gelişmekte olan piyasa hisselerinde CAPM beta tahmini neden yanıltıcı olabilir?
   *İpucu: Seyrek işlem görme nedeniyle kovaryans yapay olarak düşük çıkar; düzeltilmiş/Blume beta veya karşılaştırılabilir sektör betası (bottom-up beta) tercih edilir.*

---

## 7. Önerilen İleri Araç Yığını

- **Veri & Ekonometri:** `Python (pandas/statsmodels)`, `R (fixest/AER)`, `Stata/gretl`, `SQL`
- **Modelleme & Raporlama:** `Excel/LibreOffice`, `Power BI`, `EVDS/FRED API`, `Quarto`
- **Dokümantasyon:** `LaTeX`, `Zotero`, `Git`
