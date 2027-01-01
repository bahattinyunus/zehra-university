[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Peyzaj Mimarlığı: İleri Uzmanlık ve Proje Tasarımı
### *Peyzaj Mimarlığı · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Peyzaj Mimarlığı** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Peyzaj Mimarlığı, yalnızca estetik bitkilendirme ve açık alan düzenlemesi değil; kent ekolojisi, yağmur suyu yönetimi, mikroiklim düzenlemesi ve biyoçeşitlilik koridorlarını bütünleştiren mekânsal mühendislik disiplinidir. İklim kriziyle artan ani sağanaklar karşısında geleneksel geçirimsiz asfalt ve beton meydanlar kentsel sel ve ısı adası etkisini şiddetlendirmektedir. Bu nedenle çağdaş "sünger şehir" (LID/SuDS) yaklaşımı, yağmur suyunu hızla kanala atmak yerine düştüğü yerde sızdırmayı, filtrelemeyi ve depolamayı hedefler.

Kademe 03 ileri uzmanlık ve proje tasarımı, peyzaj tasarım kararlarını Rasyonel Yöntem ($Q = C \cdot I \cdot A$) üzerinden hidrolojik pik debi hesabıyla doğrular. Yüzey akış katsayısını ($C$) düşüren geçirgen kaplamalar, biyotutma çukurları ve yağmur bahçeleri belediye yağmur suyu şebekesindeki taşkın yükünü doğrudan sayısal olarak azaltır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Mekansal ve Çevresel Tasarım** | İç/dış mekan, ışık, sürdürülebilirlik ve kullanıcı akışı | Uygulama paftası ve ölçekli maket |
| **Ürün, Malzeme ve Endüstriyel Tasarım** | İmalat uyumlu form, ergonomi ve prototipleme | Üretilebilir ürün dosyası |
| **Görsel Kültür, Medya ve Dijital Sanat** | Tipografi, animasyon, etkileşimli sahne ve kürasyon | Küratörlü dijital eser/film |
| **Koruma, Tarih ve Araştırma** | Kültürel miras belgeleme, eleştiri ve sergi tasarımı | Araştırma ve sergi kataloğu |

<!-- uaos:gorsel -->
![Gardens of Versailles](../../../assets/lessons/gardens_of_versailles.webp)

> **🔎 Kavram Odağı · Gardens of Versailles** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Gardens_of_Versailles)
>
> *Görsel: ToucanWings · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Vue_a%C3%A9rienne_du_domaine_de_Versailles_le_20_ao%C3%BBt_2014_par_ToucanWings_-_Creative_Commons_By_Sa_3.0_-_22.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Peyzaj Mimarlığı** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sünger Şehir Tasarımında Yüzey Akışı Pik Debisi (Rasyonel Yöntem)

Kentsel dönüşüm kapsamında yeniden tasarlanan $A = 2{,}0\,\text{ha}$ ($20{,}000\,\text{m}^2$) büyüklüğündeki bir kent meydanı için $I = 50\,\text{mm/saat}$ ($0{,}050\,\text{m/saat}$) tasarım yağışı altında mevcut asfalt durum ile geçirgen sünger şehir senaryosu karşılaştırılmaktadır.

1. **Birim dönüşümlü Rasyonel Yöntem:**
$$Q\,(\text{L/s}) = C \cdot \frac{0{,}050\,\text{m}}{3600\,\text{s}} \cdot 20{,}000\,\text{m}^2 \cdot 1000\,\text{L/m}^3$$
2. **Mevcut geçirimsiz asfalt yüzey ($C_1 = 0{,}85$):**
$$Q_1 = 0{,}85 \times 277{,}78 \approx 236{,}11\,\text{L/s}$$
3. **Geçirgen taş ve yağmur bahçesi senaryosu ($C_2 = 0{,}35$):**
$$Q_2 = 0{,}35 \times 277{,}78 \approx 97{,}22\,\text{L/s}$$
4. **Tasarım yorumu:** Pik yüzey akışı $138{,}89\,\text{L/s}$ yani $\frac{236{,}11 - 97{,}22}{236{,}11} \times 100 \approx \%58{,}82$ oranında düşürülmüştür. Bu azalma mevcut yağmur suyu kolektörünün genişletme maliyetini ortadan kaldırırken yeraltı su tablasını besler.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Peyzaj Tasarımındaki Çim Alan Her Zaman Tamamen Geçirgendir:** Yoğun yaya trafiğiyle sıkışmış killi toprak üzerindeki çim, yağışın başında asfalt kadar yüksek yüzey akışı üretebilir.
2. **Yağmur Bahçesi Sadece Süs Havuzudur:** Doğru katmanlı biyotutma sistemi suyu saatler içinde filtreleyip sızdırır; sürekli durgun su sivrisinek üreme alanıdır.
3. **Ağaçlandırma Yalnızca Gölge Sağlar:** Buharlaşma-terleme (evapotranspirasyon) ve kök gözenekleri hem yerel hava sıcaklığını düşürür hem yağışın bir kısmını taçta tutar (intersepsiyon).

---

## 6. Öz Değerlendirme Soruları

1. Meydanın yalnızca yarısında (1 ha) geçirgen dönüşüm yapılırsa ortalama yüzey akış katsayısı $C_{\text{ort}}$ ve pik debi $Q$ kaç olur?
   *İpucu: Ağırlıklı katsayıyı $0{,}5(0{,}85) + 0{,}5(0{,}35) = 0{,}60$ alarak $Q$'yu hesaplayın.*
2. 1 saat süren 50 mm sağanakta iki senaryo arasındaki toplam sızdırılan/tutulan su hacmi farkı yaklaşık kaç $\text{m}^3$'tür?
   *İpucu: Saniyelik debi farkı $138{,}89\,\text{L/s}$ değerini 3.600 saniye ile çarpıp 1.000'e bölün.*
3. Kışın yoğun don ve tuzlama yapılan bir meydanda geçirgen asfalt seçerken bakım ve tıkanma riski nasıl yönetilmelidir?
   *İpucu: Vakumlu süpürme, gözenek temizliği ve donma-çözülme döngüsüne dayanıklı alt temel agregası gereksinimini değerlendirin.*

---

## 7. Önerilen İleri Araç Yığını

- **2B & Tipografi:** `Inkscape`, `GIMP/Krita`, `Figma`, `Scribus`
- **3B & Modelleme:** `Blender`, `FreeCAD`, `Rhino/Grasshopper`, `Godot`
- **Video, Ses & Kürasyon:** `DaVinci Resolve`, `Audacity`, `OBS`, `Tropy`
