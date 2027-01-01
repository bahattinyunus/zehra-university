[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Optik Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Optik Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Optik Mühendisliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Optik mühendisliğinde ileri uzmanlık ve proje tasarımı, geometrik ışın izlemenin ideal varsayımlarından kırınım, aberasyon ve dedektör gürültüsünün belirlediği gerçek fiziksel sınırlara geçişi temsil eder. Bir görüntüleme veya lazer sistemi tasarlanırken açıklık çapı, odak uzaklığı, dalga boyu ve piksel boyutu birbirinden bağımsız seçilemez; çözünürlük kazanımı sıklıkla alan derinliği daralması, ışık kaybı veya kütle artışı olarak geri döner.

Doğrulama çerçevesinde tasarımcı, Rayleigh kriteri ve modülasyon transfer fonksiyonu (MTF) gibi dalga optiği ölçütlerini sensör örneklemesiyle eşleştirmek zorundadır. Böylece yalnızca teorik olarak keskin odak oluşturan değil, üretim toleransları ve ısıl kaymalar altında da hedef performansını koruyan uygulanabilir bir optik mimari ortaya çıkar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Çekirdek Kuram & Algoritma** | Yeni mimariler, verimlilik ve matematiksel sınırlar | Kuramsal/deneysel makale taslağı |
| **Sistem & Uçtan Uca Prototip** | Donanım-yazılım eş-tasarımı ve ölçekleme | Açık kaynak çalışan demo |
| **Ölçüm, Eval & Güvenilirlik** | Otomatik değerlendirme ve sağlamlık kıyaslaması | Açık benchmark paketi |
| **Yönetişim, Politika & Strateji** | Standart, düzenleme ve toplumsal etki analizi | Politika ve risk çerçevesi |

<!-- uaos:gorsel -->
![Optik fiber](../../../assets/lessons/optical_fiber.webp)

> **🔎 Kavram Odağı · Optik fiber** — Fiberoptik ya da optik fiber, kendi boyunca içinden ışığın yönlendirebildiği plastik veya cam fiberlerden oluşmuş bir optik liftir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Optik_fiber)
>
> *Görsel: Hustvedt · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Fiber_optic_illuminated.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Optik Mühendisliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İnce Mercek Görüntüleme ve Rayleigh Kırınım Sınırı Eşleştirmesi

Görünür bölgede ($\lambda = 550\ \mathrm{nm}$) çalışan kompakt bir denetim kamerası için ince mercek odak uzaklığı $f = 50\ \mathrm{mm}$, açıklık çapı $D = 25\ \mathrm{mm}$ ($f/2$) ve nesne mesafesi $d_o = 250\ \mathrm{mm}$ seçiliyor.

1. Görüntü mesafesi ve büyütme oranı:

$$\frac{1}{d_i} = \frac{1}{f} - \frac{1}{d_o} = \frac{1}{50} - \frac{1}{250} = \frac{4}{250} \implies d_i = 62{,}5\ \mathrm{mm}$$

$$M = -\frac{d_i}{d_o} = -\frac{62{,}5}{250} = -0{,}25$$

2. Rayleigh açısal çözünürlük sınırı:

$$\theta = 1{,}22\frac{\lambda}{D} = 1{,}22 \times \frac{5{,}5 \times 10^{-7}}{2{,}5 \times 10^{-2}} = 2{,}684 \times 10^{-5}\ \mathrm{rad}$$

3. Görüntü düzleminde Airy diski yarıçapı (sonlu mesafede $d_i$ kullanılır): $r_{\text{Airy}} = \theta \cdot d_i = 2{,}684 \times 10^{-5} \times 62{,}5\ \mathrm{mm} \approx 1{,}68\ \mathrm{\mu m}$. Sensör piksel aralığı $3{,}4\ \mathrm{\mu m}$ ise sistem Nyquist sınırında iyi eşleşmiştir; daha küçük piksel ($0{,}8\ \mathrm{\mu m}$) seçmek optik olarak kırınım tarafından zaten bulanıklaştırılan detayı büyütmekten başka kazanç sağlamaz.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Küçük Piksel = Daha Net Görüntü:** Piksel boyutu Airy diskinin çok altına indiğinde çözünürlüğü artık sensör değil, kırınım sınırı belirler ve sinyal-gürültü oranı düşer.
2. **Küçük Açıklık Her Zaman Keskinleştirir:** Diyaframı aşırı kısmak aberasyonları azaltır fakat $1{,}22\lambda/D$ terimini büyüterek kırınım bulanıklığını baskın hâle getirir.
3. **Büyütme İşaretsizdir:** Tek mercekte negatif $M$, gerçek ve ters görüntü oluşumunu ifade eder; işaretin göz ardı edilmesi sanal/gerçek görüntü ayrımını bozar.

---

## 6. Öz Değerlendirme Soruları

1. Açıklık çapı $D = 12{,}5\ \mathrm{mm}$ ($f/4$) yapılırsa görüntü düzlemindeki Airy diski yarıçapı nasıl değişir?
   *İpucu: Yarıya inen açıklık açıyı iki katına çıkarır; $r_{\text{Airy}}$ yaklaşık $3{,}36\ \mathrm{\mu m}$ olur.*
2. Sonsuzdaki nesneleri görüntülemek için $d_i$ ve Airy yarıçapı formülü nasıl sadeleşir?
   *İpucu: $d_i = f$ olur ve klasik $r_{\text{Airy}} = 1{,}22 \lambda f / D = 1{,}22 \lambda (f/\#)$ ifadesi elde edilir.*
3. Renk sapmasını (kromatik aberasyon) azaltmak için tek mercek yerine hangi temel yapı kullanılır?
   *İpucu: Farklı Abbe sayılarına sahip camlardan oluşan akromatik ikili (doublet) mercek tercih edilir.*

---

## 7. Önerilen İleri Araç Yığını

- **Hesaplama & ML:** `Python`, `PyTorch`, `JAX`, `Jupyter`, `Git`
- **Eval & Takip:** `Weights & Biases/MLflow`, `pytest`, `Docker`, `DVC`
- **Literatür:** `arXiv`, `Semantic Scholar`, `Zotero`, `LaTeX`
