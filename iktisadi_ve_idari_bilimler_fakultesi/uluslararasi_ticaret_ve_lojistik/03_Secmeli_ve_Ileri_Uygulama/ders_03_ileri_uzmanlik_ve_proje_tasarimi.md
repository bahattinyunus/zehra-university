[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Uluslararası Ticaret ve Lojistik: İleri Uzmanlık ve Proje Tasarımı
### *Uluslararası Ticaret ve Lojistik · Kademe 03 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Uluslararası Ticaret ve Lojistik** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Uluslararası ticaret ve lojistikte ileri uzmanlık, taşıma modlarının (deniz, hava, kara, demiryolu, intermodal) hız, maliyet, hacim ve karbon ayak izi eksenlerinde en uygun karmasını kurgulamayı gerektirir. Küresel tedarik zincirinde navlun fiyatlaması yalnızca gerçek brüt ağırlığa (actual weight) değil, taşıma aracının sınırlı hacmini korumaya yönelik hacimsel ağırlığa (chargeable / volumetric weight veya W/M) dayanır.

Bu ileri proje tasarımı kademesinde uzman, bir sevkiyat için hava kargo, deniz parsiyel (LCL) ve tam konteyner (FCL) seçeneklerini aynı birimlerle kıyaslamalı ve ayrıca taşıma süresinden doğan yoldaki stok (in-transit inventory) finansman maliyetini karara dahil etmelidir. Aksi hâlde en ucuz navlun teklifi her zaman toplam tedarik zinciri maliyeti açısından en doğru seçim olmayabilir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Kurumsal Strateji & Danışmanlık** | Rekabet analizi, birleşme-devralma ve dönüşüm yönetimi | Yönetim kurulu strateji sunumu |
| **Uluslararası Ticaret & Lojistik** | Çok modlu taşımacılık, gümrük ve tedarik sözleşmeleri | Uçtan uca ihracat/ithalat dosyası |
| **İnsan Kaynakları & Liderlik** | Yetenek mimarisi, ücretlendirme ve örgütsel gelişim | İK politika ve OKR çerçevesi |
| **Girişimcilik & Yenilik Yönetimi** | Ürün-pazar uyumu, yatırım hazırlığı ve büyüme | Yatırımcı sunumu (pitch deck) |

<!-- uaos:gorsel -->
![Havayolu kargosu](../../../assets/lessons/air_cargo.webp)

> **🔎 Kavram Odağı · Havayolu kargosu** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Air_cargo)
>
> *Görsel: Maarten Visser from Capelle aan den IJssel, Nederland · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:N885FD_B777F_Fedex_(7001569004).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Uluslararası Ticaret ve Lojistik** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Uluslararası Sevkiyatta Hava, Deniz LCL ve 20' FCL Navlun Modu Seçim Analizi

Bir ihracatçı, brüt ağırlığı $W = 4200\text{ kg}$ ve toplam hacmi $V = 14.0\text{ m}^3$ olan makine ekipmanlarını Avrupa limanına gönderecektir. Alınan teklifler şöyledir: Hava kargo birim fiyatı $3.80\text{ USD/kg}$ ($1\text{ m}^3 = 167\text{ kg}$ hacimsel katsayı), Deniz LCL navlunu $110\text{ USD/(W/M)}$ + $420\text{ USD}$ THC/konşimento ($1\text{ m}^3 = 1000\text{ kg}$) ve Deniz 20' FCL konteyner $1950\text{ USD}$ + $380\text{ USD}$ yerel masraflardır.

1. **Hava kargo toplam maliyeti:**
$$\text{Hacimsel Ağırlık} = 14.0 \times 167 = 2338\text{ kg} \implies \text{Ücretlendirilebilir} = \max(4200, 2338) = 4200\text{ kg}$$
$$C_{\text{hava}} = 4200 \times 3.80 = 15\,960\text{ USD}$$

2. **Deniz LCL toplam maliyeti:**
$$\text{W/M} = \max(4.2\text{ ton}, 14.0\text{ m}^3) = 14.0\text{ W/M}$$
$$C_{\text{LCL}} = (14.0 \times 110) + 420 = 1540 + 420 = 1960\text{ USD}$$

3. **Deniz 20' FCL toplam maliyeti:**
$$C_{\text{FCL}} = 1950 + 380 = 2330\text{ USD}$$

**Eleştirel Yorum:** Deniz LCL doğrudan navlunda $370\text{ USD}$ daha ucuzdur; ancak $14\text{ m}^3$ hacim bir 20' konteynerin yaklaşık yarısına ulaştığından aktarma hasarı, ek liman beklemesi ve gümrük ayrıştırma riski göz önüne alındığında FCL mühürlü konteyner hız ve güvenlik açısından çoğu zaman tercih edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Hacimli Fakat Hafif Yüklerin Taşıma Ücretinin Yalnızca Terazi Ağırlığına Göre Kesildiğini Sanmak:** Uçaklarda ve gemilerde alan kısıtlıdır; bu nedenle taşıyıcı daima gerçek ağırlık ile hacimsel eşdeğerden büyük olanı (chargeable weight / W/M) faturalandırır.
2. **LCL Navlununu Her Zaman FCL'den Daha Güvenli ve Hızlı Kabul Etmek:** Parsiyel konteynerlerde konsolidasyon ve elleçleme aşamaları arttığından gecikme, kayıp ve hasar olasılığı mühürlü FCL'ye göre belirgin biçimde yüksektir.
3. **Taşıma Modu Kıyaslamasında Yoldaki Stok Maliyetini Sıfır Saymak:** Çok pahalı ve acil yüksek katma değerli ürünlerde deniz yolunun 30 günlük sermaye bağlama veya hat duruşu cezası hava kargo farkını aşabilir.

---

## 6. Öz Değerlendirme Soruları

1. Hacim 14 m³ yerine 19 m³ olsaydı deniz LCL maliyeti 2330 USD olan FCL'yi aşar mıydı?
   *İpucu: $(19 \times 110) + 420$ işlemini yaparak 2330 USD FCL bedeliyle kıyaslayın.*
2. Sevkiyat 4200 kg değil 1000 kg ama yine 14 m³ olsaydı hava kargoda ücretlendirilebilir ağırlık kaç kg olurdu?
   *İpucu: $\max(1000, 14 \times 167)$ kuralıyla hacimsel ağırlığın baskın hâle geldiğini doğrulayın.*
3. İntermodal (deniz + demiryolu) taşımacılık tek başına karayolu sevkiyatına göre hangi çevresel ve ticari avantajı sunar?
   *İpucu: Konteyner bütünlüğü, sınır geçiş verimliliği ve ton-km başına karbon emisyonu üzerinden açıklayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Analiz & Raporlama:** `Excel/Sheets`, `Power BI/Metabase`, `SQL`, `Python`
- **Proje & İşbirliği:** `Notion`, `Jira/Linear`, `Miro`, `Trello`
- **Süreç & Finans:** `BPMN/Draw.io`, `Odoo/ERPNext`, `Zotero`
