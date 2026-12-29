[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Görsel İletişim Tasarımı: İleri Uzmanlık ve Proje Tasarımı
### *Görsel İletişim Tasarımı · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, temel tipografi, görsel hiyerarşi, renk ve anlatı kuramını (**Kademe 00–02**) tamamlayan öğrencinin **Görsel İletişim Tasarımı** alanında erişilebilirlik, marka tutarlılığı, etkileşimli kullanılabilirlik ve çoklu ortam üretim kısıtları altında uçtan uca bir tasarım sistemi veya görsel deneyim projesi geliştirmesini hedefler.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **UX/UI & Tasarım Sistemleri** | Atomik tasarım (*design tokens*), erişilebilirlik, kullanılabilirlik testi | Belgelenmiş Figma tasarım sistemi ve prototip |
| **Marka Kimliği & Yayın Tasarımı** | Çok kanallı kimlik mimarisi, editoryal ızgara, baskı/ekran uyumu | Kapsamlı marka kılavuzu ve basılı/dijital set |
| **Hareketli Grafik & Kinetik Tipografi** | Ritim, zamanlama eğrileri (*easing*), ses-görüntü senkronizasyonu | Sesli/sessiz yayın paket ve tanıtım filmi |
| **Bilgi & Veri Görselleştirme** | Karmaşık veri setlerini doğru ve taranabilir görsel dile çevirme | Etkileşimli veya geniş format infografik seri |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Görsel İletişim Tasarımı** projelerinde öznel "güzel olmuş" yorumlarının ötesine geçilerek dört nesnel kısıt sınanır:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **İletişimsel Etki / Kullanılabilirlik** | Kullanıcı hedef görevi yardımsız tamamlayabiliyor mu? | `5+` katılımcılı görev testi ve **SUS** (*System Usability Scale*) |
| **Erişilebilirlik / Güvenilirlik** | Düşük görme, renk körlüğü ve küçük ekranlarda okunuyor mu? | WCAG 2.2 AA kontrast, renk körlüğü simülasyonu, duyarlı test |
| **Üretim / Performans Maliyeti** | Dosya boyutu, baskı rengi/kâğıt maliyeti ve bakım yükü yönetiliyor mu? | Değişken font/SVG bütçesi, baskı provası ve *token* mimarisi |
| **Etik / Sürdürülebilirlik** | Karanlık kalıplar (*dark patterns*) ve kültürel duyarsızlık dışlandı mı? | Etik tasarım denetimi, lisanslı font/görsel envanteri |

### Atomik Tasarım (*Atomic Design*) ve Tasarım Jetonları (*Tokens*)
Ölçeklenebilir bir görsel iletişim sisteminde kararlar sabit kodlu renk/boyutlar yerine anlamsal jetonlarla yönetilir:

- **İlkel Jeton (*Primitive*):** `color.blue.600 = #1E4E8C`, `space.4 = 16px`
- **Anlamsal Jeton (*Semantic*):** `color.action.primary = {color.blue.600}`, `text.body.size = {font.size.base}`
- **Bileşen Jetonu (*Component*):** `button.primary.bg = {color.action.primary}`

Bu katmanlama sayesinde tek bir marka rengi veya koyu tema (*dark mode*) dönüşümü, yüzlerce ekranı bozmadan tutarlı biçimde güncellenir.

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

```mermaid
flowchart LR
    A["Kullanıcı Araştırması & İçerik Envanteri"] --> B["Bilgi Mimarisi & Konsept Yönleri"]
    B --> C["Izgara, Token & Etkileşimli Prototip"]
    C --> D["Kullanılabilirlik (SUS) & WCAG Testi"]
    D --> E["Üretim / Baskı / Geliştirici Teslimi"]
    E -->|"Jüri & Kullanıcı Geri Bildirimi"| A
```

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, hedef kitle personaları, ölçülebilir başarı kriterleri (ör. `SUS >= 75`, görev tamamlama `>= %90`) ve teknik platform sınırları belirlenir.
2. **Alternatif Görsel Yön İncelemesi (Hafta 3–5):** En az iki farklı görsel dil/tipografik yön hazırlanır; marka uyumu, esneklik ve okunabilirlik matrisiyle karşılaştırılarak gerekçeli seçim yapılır.
3. **Sistem İnşası ve Doğrulama (Hafta 6–11):** Modüler bileşen kütüphanesi veya editoryal şablon üretilir; en az beş gerçek kullanıcıyla görev testi yürütülür ve tespit edilen sürtünmeler iterasyonla düzeltilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Kullanım kılavuzu, lisanslı varlık envanteri, erişilebilirlik raporu ve canlı prototip/baskı maketi jüri savunmasına sunulur.

---

## 4. Adım Adım Çalışılmış Vaka: Mobil Belediye Uygulaması SUS ve Kontrast Revizyonu

Bir kent ulaşım ve şikâyet bildirim arayüzünün ilk prototipi üzerinde `6` kullanıcıyla gerçekleştirilen test sonuçlarını değerlendirelim:

1. **Başlangıç Bulguları:** Kullanıcıların `4/6`'sı *"en yakın duraktan kalkan otobüsü bul"* görevini ilk `20` saniyede tamamlayamadı. **SUS** skoru hesaplaması: tek numaralı maddelerde $(\text{puan} - 1)$, çift numaralı maddelerde $(5 - \text{puan})$ toplanıp `2.5` ile çarpıldığında ortalama `54 / 100` (kabul edilemez düşük bölge) çıktı.
2. **Kök Neden Teşhisi:** İki temel tasarım kusuru belirlendi: (a) açık gri yardımcı metin (`#9A9A9A`) beyaz zemin üzerinde yalnızca `2.8:1` kontrast üretiyordu; (b) ana ekranda `9` eşit ağırlıklı buton görsel hiyerarşiyi öldürüyordu.
3. **Müdahale ve Tasarım Jetonu Güncellemesi:** Yardımcı metin `#595959` düzeyine (`7.0:1` AAA kontrast) çekildi; birincil eylem (*Hat Ara*) tam genişlikli kart ve `48×48 dp` dokunma hedefi hâline getirildi; diğer ikincil menüler alt gezinme çubuğuna gruplandı.
4. **Yeniden Test (İterasyon 2):** Aynı görev `6/6` kullanıcı tarafından ortalama `7.2` saniyede tamamlandı; yeni ortalama SUS skoru `82 / 100` (*çok iyi* düzeyi) olarak doğrulandı. İkinci iterasyonun en kritik dersi, görsel sadeleşmenin estetik bir tercih değil bilişsel yükü düşüren ölçülebilir bir iletişim aracı olduğudur. Proje tesliminde Figma bileşenleri, açık ve koyu tema jetonları, ekran okuyucu etiketleri (*alt text / aria-label*), dokunma hedefi ölçüleri ve geliştirici teslim notları (*redline / handoff*) tek bir sürüm kontrollü dosyada belgelenir; böylece tasarım ile son ürün arasındaki uygulama kaybı en aza indirilir.

---

## 5. Önerilen İleri Araç Yığını

- **2B, Tipografi & Sistem:** `Figma`, `Inkscape`, `GIMP / Krita`, `Scribus`
- **3B, Hareket & Etkileşim:** `Blender`, `Godot`, `DaVinci Resolve`, `Audacity`
- **Dokümantasyon & Araştırma:** `OBS`, `Tropy`, `Zotero`, açık kontrast/renk körlüğü denetleyicileri

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Tasarım sistemi yalnızca büyük teknoloji devleri için gereklidir":** Hayır. Tek kişilik bir dergi veya küçük bir ajans bile yeniden kullanılabilir tipografi/renk/ızgara kuralları kurduğunda üretim hızı artar ve tutarlılık korunur.
- **"Minimalizm her öğeyi gizlemek demektir":** Gereksiz bilgiyi gizlemek ile kritik eylemi görünmez kılmak farklıdır. Aşırı sadeleşmiş etiketsiz ikonlar (*gizemli et navigasyonu*) kullanılabilirliği düşürür.
- **"Tasarımcı kendi gözüne güvenmelidir, kullanıcı testi yaratıcılığı öldürür":** Tam tersine. Tasarımcı projeyi çok iyi bildiği için *bilgi lanetine* (*curse of knowledge*) yakalanır; gerçek kullanıcı testi, kör noktaları ortaya çıkararak doğru tasarım kararına güç katar.
- **"Karanlık kalıplar (*dark patterns*) dönüşümü artırdığı için başarılı tasarımdır":** Kullanıcıyı kandıran gizli abonelik veya sahte aciliyet mesajları kısa vadede tıklama getirse de marka güvenini yok eder ve giderek ağırlaşan yasal yaptırımlara tabidir.

---

## 7. Öz Değerlendirme Soruları

1. **Atomik tasarım jetonlarında doğrudan hex kodu (`#1E4E8C`) yerine `{color.action.primary}` anlamsal adını kullanmanın bakım avantajı nedir?** *(İpucu: Tema değişimi ve çoklu platform uyarlamasını düşünün.)*
2. **Nielsen'in 10 kullanılabilirlik sezgiseli (*heuristics*) içinde *sistem durumunun görünürlüğü* bir dosya yükleme ekranında nasıl sağlanır?** *(İpucu: İlerleme göstergesi, tahmini süre ve başarı/hata bildirimi verin.)*
3. **SUS skorunun `68` ortalamasına göre `54` ve `82` puanları nasıl yorumlanır?** *(İpucu: Uluslararası kıyas eşiği ve öncelikli yeniden tasarım kararını açıklayın.)*
4. **Kinetik tipografide yüksek hız ve ani yön değişimlerinin erişilebilirlik riski nedir?** *(İpucu: Vestibüler hassasiyet ve `prefers-reduced-motion` seçeneğine değinin.)*
5. **Ücretsiz indirilen bir fontun ticari marka kimliğinde kullanılması öncesinde hangi lisans maddesi kontrol edilmelidir?** *(İpucu: Kişisel kullanım vs ticari/web gömme (*webfont*) ve yeniden dağıtım kısıtlarını inceleyin.)*

---

## Kaynakça

- **B. Frost** — *Atomic Design* (Brad Frost Web): Modüler arayüz ve tasarım sistemi mimarisi.
- **S. Krug** — *Don't Make Me Think* (New Riders): Kullanılabilirlik ve görev testi pratiği.
- **J. Brooke** — *"SUS: A Quick and Dirty Usability Scale"* (*Usability Evaluation in Industry*): Sistem kullanılabilirlik ölçeği.
- **E. R. Tufte** — *The Visual Display of Quantitative Information* (Graphics Press): Bilgi ve veri görselleştirme kanonu.
- **J. Müller-Brockmann** — *Grid Systems in Graphic Design* (Niggli): Tipografik düzen ve kimlik sistemleri.
- **W3C** — *Web Content Accessibility Guidelines (WCAG) 2.2*: Kontrast, hareket ve erişilebilirlik standartları.
