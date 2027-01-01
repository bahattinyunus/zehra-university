[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Raylı Sistemler Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Raylı Sistemler Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Raylı Sistemler Mühendisliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Raylı sistemler mühendisliğinde ileri uzmanlaşma; araç dinamiği, cer gücü (elektrifikasyon), sinyalizasyon (ETCS/CBTC) ve hat üstyapısı arasındaki etkileşimlerin bütüncül sistem mühendisliğiyle yönetilmesini gerektirir. Bir hızlı trenin hız profili yalnızca motor gücüne değil; pantograf-katener dinamik temasına, sinyal blok aralığına, tünel basınç dalgasına ve tekerlek-ray sürtünme limitine bağlıdır.

İleri proje tasarımı aşamasında mühendis, performans kazancı ile yaşam döngüsü maliyeti (LCC) ve güvenlik (RAMS / EN 50126) arasındaki ödünleşimleri sayısallaştırmak zorundadır. Örneğin eğim veya hız artışının gerektirdiği cer gücü artışı, yalnızca lokomotif tasarımını değil; trafo merkezi aralığını, soğutma sistemini ve rejeneratif frenleme verimini de doğrudan yeniden şekillendirir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Yapısal Tasarım & Titreşim** | Yorulma, kırılma mekaniği, hafifletme ve topoloji optimizasyonu | FEA onaylı yük taşıyıcı mekanizma |
| **Isıl Sistemler & Enerji** | Türbomakine, HVAC, batarya termal yönetimi ve ısı eşanjörleri | CFD destekli soğutma/ısıtma tasarımı |
| **İmalat & Endüstri 4.0** | CNC, eklemeli imalat, kalite kontrol ve dijital ikiz | Üretim hücresi simülasyonu |
| **Mobilite & Güç Aktarma** | Elektrikli aktarma organları, süspansiyon ve raylı/kara araçları | Alt sistem dinamiği modeli |

<!-- uaos:gorsel -->
![Demiryolu sinyalizasyon sistemi](../../../assets/lessons/railway_signalling.webp)

> **🔎 Kavram Odağı · Demiryolu sinyalizasyon sistemi** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Railway_signalling)
>
> *Görsel: Chris McKenna · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Freightliner_66549_gives_way_to_a_FGW_HST.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Raylı Sistemler Mühendisliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Davis Direnç Formülü ile Eğimde Çekiş Gücü ve Katener Talebi Hesabı

Kütlesi $m = 400\text{ ton}$ olan bir yolcu treni $s = 12‰$ ($0{,}012$) tırmanma eğiminde $v = 108\text{ km/sa} = 30\text{ m/s}$ sabit hızla seyretmektedir. Davis katsayıları $A = 6{,}0\text{ kN}$, $B = 0{,}08\text{ kN}\cdot\text{s/m}$ ve aerodinamik katsayı $C = 0{,}012\text{ kN}\cdot\text{s}^2/\text{m}^2$ olarak alınmıştır. Düz hat seyir direnci:

$$F_d = A + Bv + Cv^2 = 6{,}0 + 0{,}08(30) + 0{,}012(900) = 6{,}0 + 2{,}4 + 10{,}8 = 19{,}2\text{ kN}$$

Eğim direnci ($g = 9{,}81\text{ m/s}^2$):

$$F_g = m g \sin\theta \approx 400\,000 \times 9{,}81 \times 0{,}012 = 47{,}1\text{ kN}$$

Toplam gerekli çekiş kuvveti $F_t = 19{,}2 + 47{,}1 = 66{,}3\text{ kN}$ ve tekerlekteki mekanik güç:

$$P = F_t \cdot v = 66{,}3 \times 30 = 1989\text{ kW} \approx 1{,}99\text{ MW}$$

Cer zinciri verimi $\eta = 0{,}88$ olduğunda katenerden çekilen elektriksel güç $P_e = 1989 / 0{,}88 = 2260\text{ kW}$ ($2{,}26\text{ MW}$) olur; $25\text{ kV}$ AC hatlarda güç katsayısı etkisi ayrıca trafo boyutlandırmasına dahil edilmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüksek hızda en büyük direnç bileşeninin yuvarlanma sürtünmesi olduğunu sanmak:** Aerodinamik direnç hızın karesiyle ($v^2$), gücü ise hızın küpüyle ($v^3$) büyüdüğünden yüksek hızlı trenlerde baskın enerji kaybı hava direncidir.
2. **Daha yüksek azami hızın hat kapasitesini otomatik olarak artırdığını düşünmek:** Hız arttıkça frenleme mesafesi karesel olarak uzar; sinyal blokları genişleyebileceğinden karma işletmede (yük + yolcu) hat kapasitesi düşebilir.
3. **Rejeneratif frenleme enerjisinin tamamının şebekeye geri kazanıldığını varsaymak:** Aynı besleme bölgesinde enerjiyi tüketecek başka bir tren veya enerji depolama sistemi yoksa gerilim yükselmesini önlemek için enerji dirençlerde ısıya dönüşür.

---

## 6. Öz Değerlendirme Soruları

1. Eğer tünel içinde aerodinamik katsayı $C$ $\%50$ artarsa $30\text{ m/s}$ hızda gereken mekanik güç ne kadar yükselir?
   *İpucu: $\Delta F_d = 0{,}5 \times 10{,}8 = 5{,}4\text{ kN}$ olur; ek güç $\Delta P = 5{,}4 \times 30 = 162\text{ kW}$ artışı doğrulanır.*
2. ETCS Seviye 2 ile Seviye 1 arasındaki temel altyapı ve güvenlik farkı nedir?
   *İpucu: Seviye 2'de hareket izni (MA) sabit balizler yerine sürekli GSM-R/FRMCS telsiz bağlantısıyla RBC'den iletilir ve yol kenarı ışık sinyali zorunluluğu kalkabilir.*
3. Eğimli bir hatta adezyon katsayısı yağış nedeniyle $\mu = 0{,}15$'e düşerse kalkış ivmesi nasıl etkilenir?
   *İpucu: Çekici dingil yükü üzerinden maksimum çekiş kuvveti $\mu W_{\text{çekici}}$ ile sınırlanır; patinajı önlemek için tork sınırlandırılır ve kalkış süresi uzar.*

---

## 7. Önerilen İleri Araç Yığını

- **CAD & Teknik Resim:** `FreeCAD`, `SolidWorks`, `Siemens NX`, `Fusion 360`
- **FEA & CFD:** `OpenFOAM`, `CalculiX`, `Code_Aster`, `ANSYS`, `ParaView`
- **Hesap & Test:** `Python (NumPy/SciPy)`, `MATLAB`, `Arduino/DAQ`, `Gmsh`
