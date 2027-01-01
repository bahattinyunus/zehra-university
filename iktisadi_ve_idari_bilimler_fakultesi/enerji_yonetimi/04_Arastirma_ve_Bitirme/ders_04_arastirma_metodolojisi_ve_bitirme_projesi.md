[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Enerji Yönetimi: Araştırma Metodolojisi ve Bitirme Projesi
### *Enerji Yönetimi · Kademe 04 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Enerji Yönetimi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Enerji yönetimi alanında araştırma metodolojisi ve bitirme projesi, teknik enerji dengesi (kWh, MW, emisyon faktörü) ile finansal yatırım değerlendirmesini (geri ödeme süresi, NPV, LCOE) bütünleştirir. İklim krizi, karbon sınır düzenlemeleri (CBAM) ve oynak enerji fiyatları nedeniyle bir tesisin yalnızca enerji tüketimini izlemesi yetersizdir; tüketim profiline uygun yenilenebilir üretim ve verimlilik projelerinin nicel olarak sıralanması gerekir.

Metodolojik açıdan güvenilir bir enerji fizibilite çalışması, ışınım ve yük verilerini mevsimsel gerçekçilikle ele alır, işletme-bakım (O&M) giderlerini asla sıfır kabul etmez ve çevresel kazanımı şebeke emisyon faktörüyle ($kg\ \text{CO}_2/\text{kWh}$) ton cinsinden raporlar. Böylece teknik mühendislik raporu ile kurumsal sürdürülebilirlik ve finans kararı aynı veri tabanında birleşir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 400 kWp Çatı GES Yatırımının Basit Geri Ödeme Süresi ve Karbon Azaltım Analizi

Bir sanayi işletmesinin çatısına kurulacak $P = 400\text{ kWp}$ gücündeki güneş enerjisi santrali (GES) için anahtar teslim yatırım maliyeti $\text{CAPEX} = 4\,800\,000\text{ TL}$ olarak teklif edilmiştir. Bölgesel özgül üretim $1450\text{ kWh/(kWp}\cdot\text{yıl)}$, işletmenin şebekeden kaçındığı elektrik birim fiyatı $3.20\text{ TL/kWh}$, yıllık işletme-bakım ve sigorta gideri $\text{O\&M} = 90\,000\text{ TL/yıl}$ ve ulusal şebeke emisyon faktörü $0.44\text{ kg CO}_2/\text{kWh}$ kabul edilmiştir.

1. **Yıllık üretim ve net parasal tasarruf:**
$$E = 400 \times 1450 = 580\,000\text{ kWh/yıl}$$
$$\text{Net Tasarruf} = (580\,000 \times 3.20) - 90\,000 = 1\,856\,000 - 90\,000 = 1\,766\,000\text{ TL/yıl}$$

2. **Basit geri ödeme süresi ve yıllık $\text{CO}_2$ azaltımı:**
$$\text{SPB} = \frac{4\,800\,000}{1\,766\,000} \approx 2.72\text{ yıl}$$
$$\Delta \text{CO}_2 = \frac{580\,000 \times 0.44}{1000} = 255.2\text{ ton CO}_2/\text{yıl}$$

**Eleştirel Yorum:** $2.72$ yıllık geri ödeme süresi son derece caziptir; ancak bitirme çalışmasında basit geri ödeme süresine ek olarak paranın zaman değerini içeren iskonto edilmiş nakit akışı (NPV/IRR), panel verim düşüşü (yıllık $\approx \%0.5$) ve öz tüketim-şebekeye satış tarifesi farkı da duyarlılık analizine eklenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kurulu Güç (kWp) İle Yıllık Üretilen Enerji (kWh) Birimlerini Birbirine Karıştırmak:** kWp anlık maksimum güç kapasitesidir; yıllık enerji üretimi ise kapasiteyi bölgenin eşdeğer güneşlenme süresiyle çarparak (kWh) bulunur.
2. **Yatırım Fizibilitesinde Yalnızca Basit Geri Ödeme Süresine Bakarak Karar Vermek:** SPB, iskonto oranını, ekipman ömrünü ve yatırımın geri döndükten sonraki 20 yıllık nakit akışını görmez; NPV ve LCOE tamamlayıcı olmalıdır.
3. **Yenilenebilir Enerji Tesislerinde Yıllık İşletme-Bakım (O&M) Giderini Sıfır Varsaymak:** Panel temizliği, inverter değişimi, sigorta ve uzaktan izleme maliyetleri ihmal edildiğinde yatırım getirisi sistemik olarak abartılır.

---

## 7. Öz Değerlendirme Soruları

1. Elektrik tarifesi reel olarak %20 düşerse yıllık net tasarruf ve basit geri ödeme süresi nasıl değişir?
   *İpucu: Yeni tarife $3.20 \times 0.80 = 2.56\text{ TL/kWh}$ için O&M düşülmüş tasarrufu ve 4.8 M TL oranını yeniden hesaplayın.*
2. AB Sınırda Karbon Düzenlemesi (CBAM) kapsamında ton başına 70 EUR karbon fiyatı uygulansaydı yıllık 255.2 ton azaltımın ek değeri ne olurdu?
   *İpucu: 255.2 ton ile 70 EUR/ton değerini doğrudan çarparak finansal katkıyı bulun.*
3. Bir işletmenin öğle saatlerinde tüketimi düşükse yüksek kapasiteli çatı GES tasarımında mahsuplaşma veya depolama nasıl önem kazanır?
   *İpucu: Fazla üretimin şebekeye satış limiti veya batarya depolama maliyeti üzerinden öz tüketim oranını tartışın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Kotler & K. L. Keller** — *Marketing Management*: Modern pazarlama ve değer önerisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
