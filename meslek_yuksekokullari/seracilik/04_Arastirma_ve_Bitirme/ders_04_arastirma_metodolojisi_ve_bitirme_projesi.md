[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Seracılık: Araştırma Metodolojisi ve Bitirme Projesi
### *Seracılık · Kademe 04 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, **Seracılık** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Seracılıkta bitirme araştırması, örtüaltı mikroiklim kontrolü (sıcaklık, bağıl nem, ışık, $\text{CO}_2$), topraksız tarım besin çözeltisi yönetimi (EC/pH) ve biyolojik mücadelenin bitki verimine etkisini kontrollü denemelerle sınar. Sera ortamı dış iklimden kısmen yalıtılmış olsa da gün içi güneş ışınımı ve havalandırma dalgalanmaları yüksek olduğundan, tekil günlük ölçümler yerine veri kaydedicilerle (datalogger) sürekli izleme bilimsel geçerlilik için şarttır.

Özellikle domates, biber veya hıyar yetiştiriciliğinde yalnızca sıcaklık ve nem değerlerini ayrı ayrı okumak yanıltıcıdır; bitkinin terleme (transpirasyon) ve mantari hastalık riskini belirleyen temel fiziksel parametre Buhar Basıncı Açığıdır (VPD). Sağlam bir araştırma, iklim ve fertigasyon verilerini pazarlanabilir verim ve enerji tüketimiyle birlikte raporlar.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Bloklu Arazi/Sera Denemeleri** | RCBD ve ANOVA ile istatistiksel olarak anlamlı verim farkı testi. |
| **Laboratuvar Kalite Analizi** | Toprak/yaprak, nem, protein, yağ, şeker (Brix) ve kalıntı testleri. |
| **Uzaktan Algılama ve Haritalama** | Sentinel-2 ve termal sensörlerle stres tespiti. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Kuraklık ve sıcaklık stresine dayanıklı çeşitlerin hızlı geliştirilmesi**
2. **Toprak organik karbonunun korunması ve tarımsal emisyonların azaltılması**
3. **Hasat sonrası gıda kayıplarının soğuk zincir ve sensörlerle düşürülmesi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Örtüaltı İklim Yönetiminde Buhar Basıncı Açığı (VPD) ve Hastalık Risk Analizi

Bir domates serasında sabah saatlerinde iç sıcaklık $T = 24\,^\circ\text{C}$ ve bağıl nem $\text{RH} = \%80$ ölçülmüştür. Tetens denklemiyle doygun buhar basıncı:

$$e_s(T) = 0{,}6108 \exp\left(\frac{17{,}27 T}{T + 237{,}3}\right) = 0{,}6108 \exp\left(\frac{414{,}48}{261{,}3}\right) \approx 2{,}98\text{ kPa}$$

Gerçek buhar basıncı $e_a = 0{,}80 \times 2{,}98 = 2{,}38\text{ kPa}$ ve buhar basıncı açığı:

$$\text{VPD}_1 = e_s - e_a = 2{,}98 - 2{,}38 = 0{,}60\text{ kPa}$$

$0{,}60\text{ kPa}$ düzeyi düşük terlemeye, kalsiyum taşınım bozukluğuna ve *Botrytis cinerea* (kurşuni küf) riskine işaret eder. Kontrollü havalandırma/nem alma ile sıcaklık $24\,^\circ\text{C}$'de tutulup $\text{RH} = \%65$'e indirildiğinde $\text{VPD}_2 = 2{,}98 \times (1 - 0{,}65) \approx 1{,}04\text{ kPa}$ olur ve bitki ideal gelişim aralığına ($0{,}8$–$1{,}2\text{ kPa}$) taşınır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Her sıcaklıkta aynı bağıl nem yüzdesinin ($\,\%70$) bitki için eşdeğer olduğunu sanmak:** Sıcak hava çok daha fazla su buharı tutabildiğinden $\text{RH} = \%70$, $16\,^\circ\text{C}$ ile $30\,^\circ\text{C}$'de tamamen farklı VPD değerleri ve terleme hızları üretir.
2. **Besin çözeltisinde yüksek EC değerinin her zaman daha yüksek meyve verimi sağladığını düşünmek:** Aşırı elektriksel iletkenlik (EC) kök bölgesinde ozmotik stresi artırarak su alımını zorlaştırır ve çiçek burnu çürüklüğü riskini yükseltir.
3. **Sera verim denemelerinde kenar sırasındaki bitkileri kontrol olarak seçmek:** Yan duvarlardaki sıcaklık kaçağı ve farklı ışık açıları kenar bitkilerinin davranışını bozar; homojen iç parsellerden örnekleme yapılmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı serada sıcaklık $24\,^\circ\text{C}$'den $30\,^\circ\text{C}$'ye çıkarken $\text{RH} = \%65$ sabit kalırsa VPD nasıl değişir?
   *İpucu: $e_s(30\,^\circ\text{C}) \approx 4{,}24\text{ kPa}$ olduğundan $\text{VPD} \approx 1{,}49\text{ kPa}$'a yükselir; stoma kapanma ve su stresi riski artar.*
2. Topraksız tarımda drenaj oranı ($\,\%20$–$30$) ve drenaj EC/pH ölçümü neden günlük izlenmelidir?
   *İpucu: Kök bölgesinde tuz birikimini ve bitkinin besin/su tüketim dengesini erken fark edip fertigasyon reçetesini düzeltmek için.*
3. Isıtma enerjisi tasarrufu için seraya çekilen termal perde (screen) yanlış zamanda kapatılırsa hangi yan etki oluşur?
   *İpucu: Hava değişiminin azalması nemi hızla yükselterek yaprak yüzeyinde yoğuşma ve fungal enfeksiyon riskini tetikler.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. R. Weil & N. C. Brady** — *The Nature and Properties of Soils*: Toprak bilimi başyapıtı.
- **L. Taiz & E. Zeiger** — *Plant Physiology and Development*: Bitki fizyolojisi kanonu.
- **J. M. Jay** — *Modern Food Microbiology*: Gıda mikrobiyolojisi ve güvenliği.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
