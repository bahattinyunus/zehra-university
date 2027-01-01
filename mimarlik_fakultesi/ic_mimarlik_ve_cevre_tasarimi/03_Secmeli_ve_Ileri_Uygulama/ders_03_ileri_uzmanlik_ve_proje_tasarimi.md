[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 İç Mimarlık ve Çevre Tasarımı: İleri Uzmanlık ve Proje Tasarımı
### *İç Mimarlık ve Çevre Tasarımı · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **İç Mimarlık ve Çevre Tasarımı** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

İç mimarlık ve çevre tasarımında ileri uzmanlık ve proje tasarımı, mekânın yalnızca görsel kompozisyonunu değil akustik konforunu, doğal aydınlatma dengesini, termal performansını ve kullanıcı ergonomisini aynı anda optimize eden bütüncül bir tasarım mühendisliğidir. Cam, beton ve ahşap gibi malzemeler estetik karakter kazandırırken aynı zamanda ses yutuculuğu, ısı ataleti ve yansıma katsayılarıyla mekânın duyusal kalitesini doğrudan belirler.

Tasarım doğrulama sürecinde öğrenci, malzeme seçimleri arasındaki ödünleşimleri ölçülebilir hedeflerle sınar. Örneğin açık ofislerde şeffaf bölme duvarlar gün ışığını derinlere taşır ama yankılanma süresini uzatarak konuşma gizliliğini bozabilir; bu çelişkiler Sabine hesabı ve aydınlık simülasyonlarıyla somutlaştırılıp dengeli çözümler üretilir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Mekansal ve Çevresel Tasarım** | İç/dış mekan, ışık, sürdürülebilirlik ve kullanıcı akışı | Uygulama paftası ve ölçekli maket |
| **Ürün, Malzeme ve Endüstriyel Tasarım** | İmalat uyumlu form, ergonomi ve prototipleme | Üretilebilir ürün dosyası |
| **Görsel Kültür, Medya ve Dijital Sanat** | Tipografi, animasyon, etkileşimli sahne ve kürasyon | Küratörlü dijital eser/film |
| **Koruma, Tarih ve Araştırma** | Kültürel miras belgeleme, eleştiri ve sergi tasarımı | Araştırma ve sergi kataloğu |

<!-- uaos:gorsel -->
![Aydınlatma tasarımcısı](../../../assets/lessons/lighting_design.webp)

> **🔎 Kavram Odağı · Aydınlatma tasarımcısı** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Lighting_design)
>
> *Görsel: Rossi101 · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sangshad_inside.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **İç Mimarlık ve Çevre Tasarımı** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Açık Ofis ve Seminer Mekânında Sabine Yankılanma Süresi Tasarımı

$V = 480\ \mathrm{m^3}$ hacimli bir mimari seminer odasında ($10\ \mathrm{m} \times 12\ \mathrm{m} \times 4\ \mathrm{m}$) başlangıçta sert sıva, cam ve seramik yüzeyler nedeniyle $500\ \mathrm{Hz}$ bandındaki toplam eşdeğer ses yutuculuğu $A_1 = 60\ \mathrm{m^2\ Sabin}$ olarak hesaplanıyor. Konuşma anlaşılırlığı için hedeflenen yankılanma süresi $RT_{60,\text{hedef}} = 0{,}60\ \mathrm{s}$'dir.

1. Mevcut yankılanma süresi (Sabine denklemi):

$$RT_{60,1} = \frac{0{,}161\,V}{A_1} = \frac{0{,}161 \times 480}{60} = \frac{77{,}28}{60} = 1{,}288\ \mathrm{s}$$

2. Hedeflenen $0{,}60\ \mathrm{s}$ için gereken toplam yutuculuk:

$$A_2 = \frac{0{,}161 \times 480}{0{,}60} = 128{,}8\ \mathrm{m^2\ Sabin}$$

3. İlave edilmesi gereken yutuculuk $\Delta A = 128{,}8 - 60 = 68{,}8\ \mathrm{m^2\ Sabin}$. Tavana akustik yutucu panel ($\alpha = 0{,}80$) uygulanırsa gereken panel alanı $68{,}8 / 0{,}80 = 86{,}0\ \mathrm{m^2}$'dir ($120\ \mathrm{m^2}$ tavanın $\%71{,}7$'si). Böylece aydınlatma armatürleri ve mekanik menfezler için tavanın yaklaşık $\%28$'i serbest bırakılarak konfor ve estetik birlikte korunur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yalıtım = Akustik Yutuculuk:** Yoğun ve ağır malzemeler sesin yan odaya geçmesini (yalıtım) engeller; ancak oda içi yankıyı azaltmak için gözenekli yutucu yüzey gerekir.
2. **Her Mekânda Aynı $RT_{60}$ İdealdir:** Konuşma sınıfı için $0{,}5\text{–}0{,}7\ \mathrm{s}$ hedeflenirken, klasik müzik konser salonunda $1{,}8\text{–}2{,}2\ \mathrm{s}$ yankı zenginlik sağlar.
3. **Tek Frekans Hesabı Yeterlidir:** İnce halılar yalnız tiz frekansları yutar; konuşma anlaşılırlığı için $500\text{–}2000\ \mathrm{Hz}$ bandında dengeli performans şarttır.

---

## 6. Öz Değerlendirme Soruları

1. Tavan paneli $\alpha = 0{,}80$ yerine $\alpha = 0{,}50$ olan ahşap delikli panel seçilse kaç $\mathrm{m^2}$ alan gerekirdi?
   *İpucu: $68{,}8 / 0{,}50 = 137{,}6\ \mathrm{m^2}$ gerekir; tavan alanı ($120\ \mathrm{m^2}$) yetmeyeceğinden duvarlara da panel eklenmelidir.*
2. Mekânda kişi sayısı arttığında $RT_{60}$ neden düşer?
   *İpucu: İnsan vücudu ve giysileri önemli ölçüde ses yutar ve toplam $A$ değerini büyütür.*
3. Sabine formülü hangi koşullarda ($\alpha$ değeri açısından) doğruluğunu kaybetmeye başlar?
   *İpucu: Çok yüksek ortalama yutuculuk ($\bar{\alpha} > 0{,}3$) durumunda Eyring formülü daha doğru sonuç verir.*

---

## 7. Önerilen İleri Araç Yığını

- **2B & Tipografi:** `Inkscape`, `GIMP/Krita`, `Figma`, `Scribus`
- **3B & Modelleme:** `Blender`, `FreeCAD`, `Rhino/Grasshopper`, `Godot`
- **Video, Ses & Kürasyon:** `DaVinci Resolve`, `Audacity`, `OBS`, `Tropy`
