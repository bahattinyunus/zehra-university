[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 İş Sağlığı ve Güvenliği: İleri Uzmanlık ve Proje Tasarımı
### *İş Sağlığı ve Güvenliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **İş Sağlığı ve Güvenliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

İş Sağlığı ve Güvenliği (İSG) disiplini, sanayi devrimi sonrasındaki ağır iş kazalarına verilen tepkilerden doğarak 6331 sayılı kanun ve ISO 45001 yönetim sistemleriyle proaktif risk yönetimine evrilmiştir. Tehlike (zarar verme potansiyeli olan kaynak) ile risk (zararın gerçekleşme olasılığı ve şiddetinin bileşimi) arasındaki keskin kavramsal ayrım, önleyici mühendislik kültürünün temelidir.

Kademe 03 ileri proje tasarımı, gözleme dayalı genel kontrol listelerini Fine-Kinney, L-Matris ve HAZOP gibi nicel/yarı nicel risk değerlendirme yöntemleriyle bütünleştirir. Buradaki temel ilke kontrol hiyerarşisidir: bertaraf ve ikame her zaman mühendislik kontrollerinden, mühendislik kontrolleri de idari önlemler ve kişisel koruyucu donanımdan (KKD) üstündür. Etkili bir İSG projesi, uygulanan kontrol önleminin risk skorunu matematiksel olarak nasıl düşürdüğünü ve artık riskin kabul edilebilirliğini kanıtlamak zorundadır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![Safety sign](../../../assets/lessons/safety_sign.webp)

> **🔎 Kavram Odağı · Safety sign** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Safety_sign)
>
> *Görsel: iyoupapa · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:FOD%E7%82%B9%E6%A4%9C_%E7%A2%BA%E5%AE%9F%E3%81%AB%E5%AE%9F%E6%96%BD%E3%81%9B%E3%82%88%EF%BC%81_(9456300297).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **İş Sağlığı ve Güvenliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Fine-Kinney Risk Skoru ve Mühendislik Kontrolü Öncesi-Sonrası

Bir metal işleme atölyesinde koruyucu düzeneği bulunmayan giyotin makas istasyonunda operatörün el sıkışma/uzuv kaybı tehlikesi Fine-Kinney yöntemiyle ($R = O \times F \times S$) değerlendirilmektedir.

1. **Mevcut durum (kontrolsüz):**
- Olasılık ($O$): $6$ (kuvvetle muhtemel)
- Frekans ($F$): $6$ (sürekli, günde bir veya daha fazla)
- Şiddet ($S$): $15$ (ciddi yaralanma, uzuv kaybı)
$$R_1 = 6 \times 6 \times 15 = 540$$
$R_1 > 400$ olduğundan bu skor **Tolerans Gösterilemez Risk** sınıfındadır ve iş derhal durdurulmalıdır.
2. **Mühendislik kontrolü sonrası:** Çift el kumanda ve kategori 4 ışık perdesi monte edilmiştir. Fiziksel bariyer maruziyet sıklığını ($F$) veya olası yaralanma şiddetini ($S$) değil, tehlikeyle karşılaşma olasılığını düşürür: $O' = 0{,}5$, $F' = 6$, $S' = 15$.
$$R_2 = 0{,}5 \times 6 \times 15 = 45$$
3. **Etkinlik ve yorum:** Risk skoru $45$ ile **Olası Risk** ($20 < R < 70$) bandına inmiş, toplam azalma $\frac{540 - 45}{540} \times 100 = \%91{,}67$ olmuştur. Yine de düzenli sensör doğrulaması yapılmazsa $O'$ yeniden yükselerek sistemi gizli tehlikeye açık bırakır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **KKD Kullanımı Tek Başına Riski Sıfırlar:** Kişisel koruyucu donanım kontrol hiyerarşisinin son basamağıdır; tehlikeyi ortadan kaldırmaz, yalnızca bariyer başarısızlığındaki etkiyi hafifletir.
2. **Mühendislik Kontrolü Şiddet ($S$) Değerini Otomatik Düşürür:** Işık perdesi kesici bıçağın enerjisini azaltmadığı için $S = 15$ sabit kalır; düşen parametre olasılık ($O$) değeridir.
3. **Bir Kez Yapılan Risk Değerlendirmesi Süresiz Geçerlidir:** Yeni makine alımı, iş akışı değişikliği veya ramak kala olay sonrası risk matrisi yeniden hesaplanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Işık perdesi devre dışı bırakılarak ($O=3$) yalnızca uyarı levhası asılırsa yeni risk skoru kaç olur ve kabul edilebilir mi?
   *İpucu: $3 \times 6 \times 15$ çarpımını hesaplayarak Fine-Kinney'de 200–400 (Esaslı Risk) aralığıyla karşılaştırın.*
2. Aynı makasta tam otomatik besleme robotu kurularak operatörün tehlike alanına girmesi haftada bire indirilirse ($F=2$, $O=0{,}5$) skor ne olur?
   *İpucu: Frekans parametresinin 6'dan 2'ye inmesinin risk skorunu nasıl ek olarak üçte bire düşürdüğünü gösterin.*
3. İşçilerin hızlı üretim baskısıyla çift el kumandadan birini bantlaması risk değerlendirmesinde hangi insan faktörünü işaret eder?
   *İpucu: İdari denetim, ergonomi ve güvenlik kültürü açıklarının mühendislik kontrollerini nasıl baypas edebileceğini tartışın.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
