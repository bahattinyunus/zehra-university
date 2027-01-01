[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Deniz Ulaştırma ve İşletme: İleri Uzmanlık ve Proje Tasarımı
### *Deniz Ulaştırma ve İşletme · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Deniz Ulaştırma ve İşletme** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Deniz Ulaştırma ve İşletme disiplini, SOLAS can güvenliği, MARPOL çevre koruma ve COLREG çatışmayı önleme tüzüğü çerçevesinde geminin güvenli seyrini ve yük operasyonunu yöneten uygulamalı bir denizcilik mühendisliği alanıdır. Bir ticaret gemisinin denizde alabora olmadan dik kalabilmesi, en temel stabilite göstergesi olan başlangıç metasantrik yüksekliğine ($GM$) bağlıdır. Yükleme sırasında yüksek güverte yükleri ağırlık merkezini ($KG$) yukarı taşırken, kısmen dolu sıvı tanklardaki çalkalanma (serbest yüzey etkisi) geminin etkin dengesini sinsi biçimde zayıflatır.

Kademe 03 ileri uzmanlık ve proje tasarımı, güverte zabiti adayına sörvey ve kalkış öncesi stabilite kitapçığı üzerinden serbest yüzey düzeltmeli $GM_{\text{etkin}}$ hesabını yaptırır. IMO Intact Stability Code alt sınırları ($GM \ge 0{,}15\,\text{m}$) yalnızca teorik bir çizgi değil, açık deniz dalga yüklerine karşı yaşamla kaza arasındaki kritik emniyet marjıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![Ship's wheel](../../../assets/lessons/ship_s_wheel.webp)

> **🔎 Kavram Odağı · Ship's wheel** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Ship%27s_wheel)
>
> *Görsel: Paul Keleher from Mass, US · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gloucester_MA_-_Fisherman%27s_Memorial.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Deniz Ulaştırma ve İşletme** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Gemide Serbest Yüzey Etkisi (FSE) ve Etkin Metasantrik Yükseklik ($GM$) Hesabı

Deplasmanı $\Delta = 10{,}000\,\text{ton}$ olan bir kuru yük gemisinin kalkış öncesi metasantr yüksekliği $KM = 8{,}20\,\text{m}$ ve ağırlık merkezi yüksekliği $KG = 7{,}10\,\text{m}$'dir. Gemide kısmen dolu, dikdörtgen kesitli bir balast tankı bulunmaktadır: boy $L = 12{,}0\,\text{m}$, en $B = 8{,}0\,\text{m}$, deniz suyu yoğunluğu $\rho = 1{,}025\,\text{t/m}^3$.

1. **Düzeltilmemiş metasantrik yükseklik ($GM_0$):**
$$GM_0 = KM - KG = 8{,}20 - 7{,}10 = 1{,}10\,\text{m}$$
2. **Serbest yüzey düzeltmesi ($FSE$):**
Dikdörtgen tank için ikinci alan momenti $i = \frac{L \cdot B^3}{12} = \frac{12 \times 8^3}{12} = 512\,\text{m}^4$.
$$FSE = \frac{\rho \cdot i}{\Delta} = \frac{1{,}025 \times 512}{10{,}000} \approx 0{,}0525\,\text{m}$$
3. **Etkin $GM$ ve denizcilik yorumu:**
$$GM_{\text{etkin}} = GM_0 - FSE = 1{,}10 - 0{,}0525 = 1{,}0475\,\text{m}$$
Tek tankın etkisi $5{,}25\,\text{cm}$ gibi küçük görünse de en ($B$) teriminin küpü nedeniyle tank genişliği iki katına çıkarsa kayıp **sekiz kat** büyür. Birçok tank aynı anda kısmen dolu olduğunda gemi kolayca kararsız ($GM < 0$) hâle gelebilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tanktaki Sıvı Miktarı Azaldıkça Serbest Yüzey Etkisi Kaybolur:** Tank tamamen boş veya ağzına kadar dolu (pressed-up) olmadığı sürece sıvı yüzeyi gemiyle yataylaşır; dikdörtgen tankta $FSE$ neredeyse doluluktan bağımsızdır.
2. **Tankın Uzunluğu Eninden Daha Tehlikelidir:** Serbest yüzey formülünde $B^3$ enin küpü olduğundan yanal genişlik denge kaybında boydan dramatik ölçüde daha etkilidir.
3. **Mümkün Olan En Yüksek $GM$ Her Zaman En Konforlu ve Güvenlidir:** Aşırı yüksek $GM$ (stiff ship) gemiyi çok sert yalpa yaptırarak yük kaymasına ve mürettebat yaralanmalarına yol açar.

---

## 6. Öz Değerlendirme Soruları

1. Aynı balast tankı ortadan boylamasına su geçirmez bir perdeyle iki eşit ($B=4\,\text{m}$) bölmeye ayrılırsa toplam $FSE$ kaçta birine iner?
   *İpucu: İki dar tankın $(4^3 + 4^3)$ toplamını tek geniş tankın $8^3$ değeriyle oranlayın.*
2. Bir konteyner gemisinde üç adet $B=16\,\text{m}$, $L=12\,\text{m}$ tank kısmen dolu bırakılırsa toplam $FSE$ kaybı ne olur?
   *İpucu: Enin iki katına çıkmasının etkisini 8 kat olarak kullanıp 3 tankla çarpın.*
3. Kalkıştan sonra yakıt tüketimi dip tanklarda gerçekleştiğinde $KG$ nasıl değişir ve serbest yüzeyle birlikte $GM$'i nasıl etkiler?
   *İpucu: Alt kısımdaki ağırlığın azalmasının $KG$'yi yükselterek $GM$'i düşürdüğünü yorumlayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
