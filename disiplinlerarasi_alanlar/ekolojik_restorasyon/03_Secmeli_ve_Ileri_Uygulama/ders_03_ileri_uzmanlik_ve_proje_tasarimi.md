[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Ekolojik Restorasyon: İleri Uzmanlık ve Proje Tasarımı
### *Ekolojik Restorasyon · Kademe 03 Ders ve Uygulama Modülü*

> *“Doğa yalnızca en sade ve en derin yasalarla konuşur; deney ise tek hakemdir.” — **Richard Feynman***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Ekolojik Restorasyon** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Ekolojik Restorasyon, bozulmuş, kirlenmiş veya parçalanmış ekosistemlerin yapı, işlev ve tür bileşimini belirli bir referans ekosisteme göre onarmayı amaçlayan disiplinlerarası bir bilim ve mühendislik alanıdır. Uluslararası Ekolojik Restorasyon Derneği (SER) standartlarına göre başarılı bir restorasyon projesi, yalnızca rastgele ağaç dikimi değil; toprak biyokimyası, hidrolojik akış, istilacı tür baskısı ve biyoçeşitlilik dinamiklerini kapsayan uzun vadeli bir izleme planıdır.

Kademe 03 ileri uzmanlık ve proje tasarımı, gözlemsel doğa koruma anlatısını Shannon-Wiener çeşitlilik indeksi ($H'$) ve Pielou eşitlilik indeksi ($J'$) gibi nicel ekolojik göstergelerle destekler. Tür sayısının (zenginlik) tek başına yanıltıcı olabildiği ortamlarda bireylerin türlere dağılım dengesi, ekosistemin dış şoklara ve iklim dalgalanmalarına karşı direncini (resilience) doğrudan yansıtır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Deneysel & Analitik Bilim** | İleri enstrümantasyon, spektroskopi ve hassas ölçüm | Kalibre edilmiş deney protokolü |
| **Saha, Ekoloji & Koruma** | Habitat izleme, restorasyon ve çevresel risk değerlendirme | Arazi envanteri ve yönetim planı |
| **Kuramsal & Hesaplamalı Modelleme** | Sayısal simülasyon, diferansiyel modeller ve veri bilimi | Açık kaynak simülasyon paketi |
| **Bilim İletişimi & Politika** | Bilimsel veri sentezi, raporlama ve doğa politikası | Kanıt temelli politika özeti |

<!-- uaos:gorsel -->
![Yeniden yabanileştirme](../../../assets/lessons/rewilding.webp)

> **🔎 Kavram Odağı · Yeniden yabanileştirme** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Rewilding)
>
> *Görsel: PeterEastern · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Longhorn_cattle_freeranging_at_Knepp_Wildland.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Ekolojik Restorasyon** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Restorasyon Öncesi ve Sonrası Shannon-Wiener Çeşitlilik İndeksi Analizi

Yangın ve aşırı otlatma sonrası bozulmuş bir maki sahasında 3 yıllık doğal rejenerasyon ve yerel tür ekimi sonrası bitki topluluğu izlenmiştir.

1. **Başlangıç durumu ($S_1 = 3$ tür, baskın tek otsu tür):** Birey oranları $p = (0{,}80,\; 0{,}15,\; 0{,}05)$.
$$H'_1 = -\sum p_i \ln p_i = -(0{,}80\ln 0{,}80 + 0{,}15\ln 0{,}15 + 0{,}05\ln 0{,}05) \approx 0{,}6129$$
Pielou eşitlilik indeksi: $J'_1 = \frac{H'_1}{\ln 3} = \frac{0{,}6129}{1{,}0986} \approx 0{,}5579$.
2. **Restorasyon sonrası 3. yıl ($S_2 = 5$ tür):** Birey oranları $p = (0{,}30,\; 0{,}25,\; 0{,}20,\; 0{,}15,\; 0{,}10)$.
$$H'_2 = -(0{,}30\ln 0{,}30 + 0{,}25\ln 0{,}25 + 0{,}20\ln 0{,}20 + 0{,}15\ln 0{,}15 + 0{,}10\ln 0{,}10) \approx 1{,}5445$$
Pielou eşitlilik indeksi: $J'_2 = \frac{1{,}5445}{\ln 5} = \frac{1{,}5445}{1{,}6094} \approx 0{,}9596$.
3. **Ekolojik yorum:** Hem tür zenginliği 3'ten 5'e çıkmış hem de çeşitlilik indeksi $0{,}61$'den $1{,}54$'e yükselmiştir. Eşitlilik indeksinin $0{,}96$'ya ulaşması, tek bir baskın türün sahayı tekele almadığını gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Çok Fidan Dikmek Otomatik Olarak Restorasyondur:** Tek tür egzotik ağaçlandırmalar tür çeşitliliğini ve yerel fauna bağlantısını azaltarak ekolojik işlevi zayıflatabilir.
2. **Yüksek Shannon İndeksi İstilacı Tür Sorununu Dışlar:** İstilacı yabancı türler de eşit dağılırsa $H'$ yüksek çıkabilir; endeks mutlaka yerel-istilacı tür ayrımıyla birlikte okunmalıdır.
3. **Restorasyon 1–2 Yıllık İzlemeyle Tamamlanır:** Toprak organik karbonu, mikoriza ağları ve çok yıllık çalı süksesyonu on yıllara yayılan periyodik izleme gerektirir.

---

## 6. Öz Değerlendirme Soruları

1. Eğer 3. yılda sahada yine 5 tür olsaydı ancak bir istilacı ot bireylerin %80'ini oluştursaydı $H'$ nasıl değişirdi?
   *İpucu: Eşitsiz dağılımın $\ln p_i$ ağırlıklı toplama etkisini düşünerek yüksek tür zenginliğiyle düşük çeşitliliği ayırt edin.*
2. Pielou eşitlilik indeksi $J'$ neden 0 ile 1 arasında sınırlıdır ve $J'=1$ hangi teorik duruma karşılık gelir?
   *İpucu: Tüm $S$ türün birey paylarının $p_i = 1/S$ olduğu durumda $H' = \ln S$ eşitliğini gösterin.*
3. Referans ekosistem seçilirken yalnızca tarihi 100 yıl önceki bitki örtüsüne dönmeye çalışmak iklim değişikliği altında neden riskli olabilir?
   *İpucu: Gelecekteki sıcaklık-kuraklık rejimine dayanıklı fonksiyonel türlerin rolünü değerlendirin.*

---

## 7. Önerilen İleri Araç Yığını

- **Veri & Modelleme:** `Python (SciPy/Matplotlib/Astropy)`, `R (vegan/ggplot2)`, `Jupyter`
- **Gözlem & Mekansal:** `QGIS`, `ImageJ/Fiji`, `Zotero`, `Stellarium`
- **Laboratuvar & Yazım:** `LaTeX`, `OpenLab/ELN`, `Git`, `LibreOffice`
