[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Lojistik Yönetimi: Araştırma Metodolojisi ve Bitirme Projesi
### *Lojistik Yönetimi · Kademe 04 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Lojistik Yönetimi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Lojistik yönetimi bitirme çalışmaları, tedarik zinciri ağındaki ulaştırma, envanter ve depolama maliyetlerini bütünleşik sistem bakış açısıyla optimize etmeyi amaçlar. Özellikle şehir içi dağıtım ve fabrika malzeme toplama süreçlerinde doğrudan gidiş-dönüş (point-to-point) seferleri, araçların boş dönmesine ve yüksek yakıt/karbon tüketimine neden olur. Döngüsel toplama (milk-run) ve araç rotalama problemi (VRP) yaklaşımları, bu israfı nicel olarak ortadan kaldıran temel yöneylem araştırması araçlarıdır.

Araştırma metodolojisinde iyi bir rotalama çalışması yalnızca kilometre tasarrufunu değil; araç kapasite kısıtını, müşteri zaman pencerelerini, günlük yakıt maliyetini ve yıllık emisyon azaltımını birlikte raporlar. Mevcut dağınık sefer planı ile önerilen milk-run rotasının aynı talep ve fiyat varsayımları altında karşılaştırılması, yöneticilerin yatırım kararını güvenle almasını sağlar.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Otomotiv Yan Sanayide Doğrudan Sefer ve Milk-Run Rotalaması Tasarruf Analizi

Bir ana sanayi fabrikası üç tedarikçiden (T1, T2, T3) günlük parça toplamaktadır. Fabrikaya olan tek yön mesafeler sırasıyla $40\text{ km}$, $55\text{ km}$ ve $60\text{ km}$'dir. Mevcut düzende her tedarikçiye ayrı araç gidip dönmektedir. Alternatif milk-run rotasında tek araç sırasıyla $\text{Fabrika} \xrightarrow{40} \text{T1} \xrightarrow{25} \text{T2} \xrightarrow{30} \text{T3} \xrightarrow{60} \text{Fabrika}$ döngüsünü izlemektedir (kapasite uygundur). Araç tüketimi $0.32\text{ L/km}$, motorin fiyatı $42\text{ TL/L}$ ve yıllık iş günü sayısı $250$'dir.

1. **Günlük toplam mesafe karşılaştırması:**
$$d_{\text{doğrudan}} = 2(40 + 55 + 60) = 310\text{ km/gün}$$
$$d_{\text{milk-run}} = 40 + 25 + 30 + 60 = 155\text{ km/gün}$$
Günlük mesafe tasarrufu: $310 - 155 = 155\text{ km/gün}$ ($\%50.0$ azalma).

2. **Yakıt ve yıllık maliyet tasarrufu:**
$$\Delta \text{Yakıt} = 155 \times 0.32 = 49.6\text{ L/gün}$$
$$\text{Günlük Tasarruf} = 49.6 \times 42 = 2083.2\text{ TL/gün}$$
$$\text{Yıllık Tasarruf} = 2083.2 \times 250 = 520\,800\text{ TL/yıl}$$

**Eleştirel Yorum:** Sadece rota birleştirmesiyle yılda yarım milyon TL üzerinde doğrudan yakıt tasarrufu ve üç araç yerine tek araçla yüksek doluluk elde edilmiştir. Ancak uygulama öncesinde her tedarikçinin yükleme zaman penceresi ve olası gecikmelerin zincirleme etkisi (buffer time) mutlaka simülasyonla test edilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Milk-Run Rotalamasının Her Zaman En Kısa Toplam Süreyi Verdiğini Varsaymak:** Birden fazla durakta yapılan yükleme ve bekleme süreleri eklendiğinde toplam tur süresi uzayabilir; acil ve çok büyük hacimli sevkiyatlarda doğrudan sefer üstün kalır.
2. **Yalnızca Yakıt Maliyetine Bakıp Araç Sürücü ve Sabit Maliyetlerini İhmal Etmek:** Sefer birleştirmek araç sayısını düşürerek amortisman, sigorta ve sürücü maliyetlerinde de ek kazanım sağlar; bunların ayrı gösterilmesi gerekir.
3. **Kuş Uçuşu (Öklid) Mesafesini Gerçek Karayolu Rotalaması İçin Doğrudan Kullanmak:** Tek yön caddeler, köprüler ve şehir içi trafik nedeniyle gerçek yol mesafesi Öklid uzaklığından genellikle %20–35 daha uzundur.

---

## 7. Öz Değerlendirme Soruları

1. Motorin litresi %25 zamlanarak 52.5 TL olursa yıllık yakıt tasarrufu kaç TL'ye çıkar?
   *İpucu: Mevcut 520 800 TL yıllık tasarrufun fiyatla doğru orantılı biçimde 1.25 katına çıktığını doğrulayın.*
2. Tedarikçilerden birindeki yükleme gecikmesinin tüm hattı durdurmasını önlemek için hangi operasyonel yöntem kullanılabilir?
   *İpucu: Sabit zaman pencereleri, değiştirilebilir kasa (swap body) veya küçük tampon stok stratejilerini açıklayın.*
3. Önerilen milk-run modeli günlük 49.6 L dizel azaltımıyla yaklaşık yıllık kaç ton $\text{CO}_2$ emisyonunu önler (2.68 kg/L)?
   *İpucu: $49.6 \times 250 \times 2.68 / 1000$ hesabını yaparak çevre katkısını raporlayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Kotler & K. L. Keller** — *Marketing Management*: Modern pazarlama ve değer önerisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
