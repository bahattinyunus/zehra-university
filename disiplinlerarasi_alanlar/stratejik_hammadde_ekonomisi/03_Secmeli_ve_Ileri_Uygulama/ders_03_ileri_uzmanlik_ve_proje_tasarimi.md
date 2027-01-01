[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Stratejik Hammadde Ekonomisi: İleri Uzmanlık ve Proje Tasarımı
### *Stratejik Hammadde Ekonomisi · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Stratejik Hammadde Ekonomisi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Stratejik hammadde ekonomisinde ileri uzmanlık ve proje tasarımı, enerji dönüşümü ve savunma sanayiinin bağımlı olduğu kritik minerallerde (lityum, kobalt, nadir toprak elementleri) jeopolitik yoğunlaşma riskini nicel araçlarla modellemeye odaklanır. Bir tedarik zinciri tasarımında en düşük birim fiyat seçimi, tek kaynaklı arz kesintisi, ihracat kotası veya navlun şoku yaşandığında tüm endüstriyel ekosistemi durma noktasına getirebilir.

Ödünleşim ve doğrulama çerçevesinde uzman, fiyat maliyeti ile tedarik dayanıklılığı (resilience) arasındaki dengeyi Herfindahl–Hirschman Endeksi (HHI), geri dönüşüm payı ve stratejik stok maliyetleriyle sayısallaştırır. Böylece kamu ve özel sektör kararları, kısa vadeli spot piyasa dalgalanmalarının ötesinde uzun dönemli arz güvenliği portföyü olarak optimize edilir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Kantitatif Finans & Değerleme** | Portföy optimizasyonu, türev fiyatlama ve şirket değerleme | DCF + Monte Carlo değerleme modeli |
| **Ekonometri & Politika Analizi** | Nedensel çıkarım, makro tahmin ve etki değerlendirme | Politika etki analizi makalesi |
| **Denetim, Vergi & Raporlama** | IFRS/TFRS uyumu, iç denetim ve vergi planlaması | Tam mali tablo denetim dosyası |
| **Risk, Bankacılık & Sigorta** | Kredi/piyasa riski, Basel III ve aktüeryal fiyatlama | Stres testi ve risk raporu |

<!-- uaos:gorsel -->
![Critical raw materials](../../../assets/lessons/critical_raw_materials.webp)

> **🔎 Kavram Odağı · Critical raw materials** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Critical_raw_materials)
>
> *Görsel: International Energy Agency · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Price-developments-of-minerals-and-metals-by-category-january-2020-april-2024_with-legend.png)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Stratejik Hammadde Ekonomisi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kritik Mineral Tedarik Yoğunlaşması: HHI Risk Analizi ve Çeşitlendirme

Bir batarya üretim konsorsiyumu, işlenmiş rafine lityum tedarikinin 4 ülkeden sağlandığı mevcut portföyde pazar paylarını $s_1 = \%60, s_2 = \%20, s_3 = \%12, s_4 = \%8$ olarak raporluyor. Yönetişim kurulu, yeni rafineri ve geri dönüşüm ortaklıklarıyla payları $\%40, \%25, \%20, \%15$ düzeyine çeşitlendirme senaryosunu değerlendiriyor.

1. Mevcut yoğunlaşma (Herfindahl–Hirschman Endeksi, $\mathrm{HHI} = \sum s_i^2$, $0\text{–}10{,}000$ ölçeği):

$$\mathrm{HHI}_1 = 60^2 + 20^2 + 12^2 + 8^2 = 3{,}600 + 400 + 144 + 64 = 4{,}208$$

2. Çeşitlendirme sonrası yoğunlaşma:

$$\mathrm{HHI}_2 = 40^2 + 25^2 + 20^2 + 15^2 = 1{,}600 + 625 + 400 + 225 = 2{,}850$$

$\mathrm{HHI}$ değerinin $4{,}208$'den $2{,}850$'ye düşmesi $1{,}358$ puanlık belirgin risk azalışı sağlar. Bununla birlikte $2{,}500$ üzeri hâlen "yüksek yoğunlaşma" bandında olduğundan ek olarak şehir madenciliği (ikincil geri dönüşüm) ve alternatif batarya kimyası (sodyum-iyon) opsiyonları da değerlendirilmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Maden Rezervi = Rafineri Kapasitesi:** Bir ülkenin düşük maden rezervine sahip olması tedarik hâkimiyetini engellemez; darboğaz çoğunlukla kimyasal işleme ve rafinasyondadır.
2. **Düşük Fiyatlı Tek Kaynak En Verimlidir:** Beklenen kesinti maliyeti ve üretim duruş riski hesaplandığında çeşitlendirilmiş portföy daha düşük risk-düzeltilmiş maliyet sunar.
3. **Geri Dönüşüm Kısa Vadede Talebi Karşılar:** Hızlı büyüyen yeşil dönüşüm talebi nedeniyle ömrünü tamamlamış ürünlerden gelen ikincil arz 10–15 yıllık gecikmeyle büyür.

---

## 6. Öz Değerlendirme Soruları

1. Eğer tedarik $\%100$ tek ülkeden sağlansaydı $\mathrm{HHI}$ değeri kaç olurdu; 4 eşit kaynaklı ($\ \%25$'er) portföyde kaçtır?
   *İpucu: Tek kaynakta $100^2 = 10{,}000$; dört eşit kaynakta $4 \times 25^2 = 2{,}500$ olur.*
2. HHI hesabına neden yalnız coğrafi pay değil ülke yönetişim/politik risk katsayısı (WGI) da çarpılarak eklenir?
   *İpucu: Benzer pazar payına sahip istikrarlı ve yüksek riskli tedarikçiler aynı arz kesintisi olasılığına sahip değildir.*
3. Stratejik hammadde projesinde ikame edilebilirlik (substitutability) düşükse fiyat esnekliği nasıl davranır?
   *İpucu: Kısa vadede talep fiyat esnekliği çok düşüktür; küçük arz şokları aşırı fiyat sıçramaları üretir.*

---

## 7. Önerilen İleri Araç Yığını

- **Veri & Ekonometri:** `Python (pandas/statsmodels)`, `R (fixest/AER)`, `Stata/gretl`, `SQL`
- **Modelleme & Raporlama:** `Excel/LibreOffice`, `Power BI`, `EVDS/FRED API`, `Quarto`
- **Dokümantasyon:** `LaTeX`, `Zotero`, `Git`
