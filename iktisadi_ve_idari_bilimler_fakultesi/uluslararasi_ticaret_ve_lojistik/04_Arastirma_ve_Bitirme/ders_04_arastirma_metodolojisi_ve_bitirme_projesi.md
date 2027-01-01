[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Uluslararası Ticaret ve Lojistik: Araştırma Metodolojisi ve Bitirme Projesi
### *Uluslararası Ticaret ve Lojistik · Kademe 04 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Uluslararası Ticaret ve Lojistik** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Uluslararası ticaret ve lojistik bitirme araştırmaları, küresel tedarik zincirlerini yalnızca deskriptif ihracat-ithalat istatistikleriyle değil; envanter kuramı, ulaştırma ekonomisi, gümrük mevzuatı ve ekonometrik dış ticaret modelleriyle çözümleyen uygulamalı çalışmalardır. Incoterms 2020 teslim şekilleri, liman bekleme süreleri, navlun oynaklığı ve tedarik süresi (lead time) belirsizliği, hem işletme düzeyinde toplam sahip olma maliyetini hem de makro ölçekte rekabet gücünü belirler.

Güçlü bir araştırma tasarımı, veri kaynağının güvenilirliğini (TÜİK, UN Comtrade, Dünya Bankası LPI veya işletme ERP kayıtları) açıkça tanımlar; teslimat ve talep değişkenliğini ayrı ayrı ölçer. Özellikle denizyolu ithalatı gibi uzun tedarik süreli operasyonlarda ortalama değerlere dayalı modeller stok tükenmesine yol açtığından stokastik emniyet stoku ve duyarlılık analizleri bilimsel geçerliliğin temelidir.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Çoklu Vaka Çalışması** | Farklı sektör performanslarının yapılandırılmış karşılaştırması. |
| **Anket ve Örgütsel Ölçüm** | Güvenilirlik (Cronbach $\alpha$) ve yapı geçerliliği analizleri. |
| **Karar Matrisi & Senaryo Planlama** | Belirsizlik altında alternatif stratejilerin ağırlıklı puanlaması. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Hibrit/uzaktan çalışma düzeninde verimlilik ve aidiyet dengesinin kurulması**
2. **Küresel tedarik zinciri bölgeselleşmesinde (nearshoring) maliyet optimizasyonu**
3. **Yapay zeka dönüşümünde iş modeli yenileme ve etik yönetişim**

---

## 3. 14 Haftalık Bitirme Projesi Takvimi

| Faz | Hafta | Ana Kilometre Taşı | Teslimat |
| :--- | :---: | :--- | :--- |
| **I. Keşif & Soru** | 1–3 | Literatür taraması, araştırma boşluğu ve hipotez tanımı | Öneri formu (Proposal) |
| **II. Tasarım & Etik** | 4–5 | Veri/örneklem/araç seçimi ve etik/güvenlik onayı | Yöntem bölümü taslağı |
| **III. Uygulama** | 6–10 | Deney, saha, simülasyon, analiz veya vaka yürütme | Ara rapor ve ham bulgular |
| **IV. Doğrulama** | 11–12 | Hata/duyarlılık analizi, sınırlılıklar ve karşılaştırma | Bulgular & tartışma bölümü |
| **V. Yazım & Savunma** | 13–14 | Redaksiyon, kaynakça denetimi ve jüri sunumu | Nihai tez/rapor & savunma |

---

## 4. Kalite, Tekrarlanabilirlik ve Savunma Kontrol Listesi

- [ ] **Açık Araştırma Sorusu:** Ölçülebilir, daraltılmış ve literatürdeki bir boşluğa bağlanmış soru.
- [ ] **Kanıt ve Veri Bütünlüğü:** Ham veriler, kaynaklar veya hesap adımları bağımsız doğrulamaya hazır.
- [ ] **Sınırlılıkların Bildirimi:** Çalışmanın geçerli olduğu sınırlar ve olası yanlılıklar şeffafça tartışıldı.
- [ ] **Etik ve Atıf Uyumu:** İntihal taraması, gizlilik/KVKK kontrolü ve tutarlı kaynakça biçimi tamamlandı.
- [ ] **Temiz Sunum:** 10–15 dakikalık akıcı savunma sunumu ve olası jüri sorularına yedek ekler hazır.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Denizyolu İthalatında Değişken Tedarik Süresiyle EOQ ve Emniyet Stoku Hesabı

Bir dış ticaret işletmesinde yıllık talep $D = 12\,000$ adet (günlük ortalama $\bar{d} = 12\,000 / 360 = 33{,}33$ adet, $\sigma_d = 8$ adet/gün), sipariş maliyeti $S = 400\text{ USD}$ ve yıllık elde tutma maliyeti $H = 6\text{ USD/adet}$ olarak verilmiştir. Ekonomik sipariş miktarı:

$$\text{EOQ} = \sqrt{\frac{2 D S}{H}} = \sqrt{\frac{2 \times 12\,000 \times 400}{6}} = \sqrt{1\,600\,000} \approx 1265\text{ adet}$$

Liman sıkışıklığı nedeniyle tedarik süresi ortalama $\bar{L} = 30$ gün, standart sapması $\sigma_L = 4$ gün ise tedarik süresi boyunca talep standart sapması:

$$\sigma_{DL} = \sqrt{\bar{L}\sigma_d^2 + \bar{d}^2\sigma_L^2} = \sqrt{30(64) + (33{,}33)^2(16)} = \sqrt{1920 + 17\,778} \approx 140{,}4\text{ adet}$$

$\%95$ hizmet düzeyi ($z = 1{,}645$) için emniyet stoku $SS = 1{,}645 \times 140{,}4 \approx 231$ adet ve yeniden sipariş noktası $\text{ROP} = 30(33{,}33) + 231 = 1231$ adettir. Eğer $\sigma_L$ ihmal edilseydi $SS$ yalnızca $72$ adet çıkacak ve stok tükenme riski üç kattan fazla küçümsenecekti.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Toplam ithalat maliyetini yalnızca FOB birim fiyatı ve navlun toplamı sanmak:** Gümrük vergileri, demuraj, sigorta, liman ardiyesi ve finansman/elde tutma maliyeti dahil edilmeden yapılan karşılaştırmalar yanlış tedarikçi seçimine yol açar.
2. **Tedarik süresini sabit ortalama bir gün sayısı olarak modellemek:** Küresel taşımacılıkta varyansın en büyük kısmı çoğu zaman talep dalgalanmasından değil liman ve gümrük kaynaklı $\sigma_L$ sapmasından doğar.
3. **Incoterms kurallarının mülkiyet devrini düzenlediğini varsaymak:** Incoterms 2020 yalnızca masraf, teslim noktası ve hasar/risk geçişini tanımlar; mülkiyet devri ve uyuşmazlık çözümü satış sözleşmesinde belirlenir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı işletmede tedarik süresi sapması $\sigma_L = 4$ günden $2$ güne düşürülürse emniyet stoku ne kadar azalır?
   *İpucu: Yeni $\sigma_{DL} = \sqrt{1920 + (33{,}33)^2(4)}$ değerini hesaplayıp $1{,}645$ ile çarparak öngörülebilirliğin nakit akışına katkısını yorumlayın.*
2. Dış ticaret çekim (gravity) modelini panel veriyle tahmin ederken neden çok taraflı direnç terimleri (sabit etkiler) eklenir?
   *İpucu: İthalatçı-yıl ve ihracatçı-yıl sabit etkileri, gözlemlenmeyen fiyat endekslerini ve kurumsal şokları kontrol ederek katsayı sapmasını önler.*
3. CIF ve DDP teslim şekilleri arasında alıcının karşılaştığı temel risk farkı nedir?
   *İpucu: CIF'te risk yükleme limanında gemide alıcıya geçerken DDP'de satıcı ithalat gümrüğü ve vergiler dahil varış noktasında teslim sorumluluğu taşır.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Kotler & K. L. Keller** — *Marketing Management*: Modern pazarlama ve değer önerisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
