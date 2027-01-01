[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Jeoloji: Araştırma Metodolojisi ve Bitirme Projesi
### *Jeoloji · Kademe 04 Ders ve Uygulama Modülü*

> *“Doğa yalnızca en sade ve en derin yasalarla konuşur; deney ise tek hakemdir.” — **Richard Feynman***

Bu modül, **Jeoloji** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Jeoloji bitirme araştırması, saha gözleminin (haritalama, kesit ölçümü, yapısal doğrultu-eğim kayıtları) laboratuvar analitiği (ince kesit petrografisi, XRD, jeokimya, tane boyu analizi) ve sayısal yerbilimleri modelleriyle sınandığı çok ölçekli bir bilimsel süreçtir. Yöntemsel disiplinin temeli, yorumdan önce doğrudan gözlemi (litoloji, dokusal ilişki, fosil içeriği, fay kinematiği) konum koordinatı ve belirsizliğiyle birlikte tarafsız biçimde kaydetmektir.

Özellikle hidrojeoloji, mühendislik jeolojisi ve maden aramacılığı odaklı bitirme projelerinde arazi örneklemesinin mekânsal temsiliyeti ile fiziksel yasaların (Darcy yasası, Mohr-Coulomb yenilme ölçütü, kütle korunumu) doğru uygulanması belirleyicidir. Araştırmacı, elde ettiği parametrelerin doğal heterojenlik aralığını raporlamalı ve tek bir nokta ölçümünü tüm havzaya genellemekten kaçınmalıdır.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Kontrollü Laboratuvar Deneyi** | Kör/kontrol gruplu tekrarlı ölçüm ve sistematik hata ayıklama. |
| **Arazi Örneklemesi ve İzleme** | Tranşekt, quadrat, sondaj veya astronomik/okyanografik gözlem. |
| **Sayısal Modelleme** | Fiziksel/ekolojik süreçlerin Python/R üzerinde simülasyonu. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **İklim değişikliği altında ekosistem eşik noktalarının (tipping points) erken tespiti**
2. **Çok ölçekli gözlem verilerinin (uydu, sensör, laboratuvar) bütünleştirilmesi**
3. **Açık bilim ve deneysel tekrarlanabilirlik krizinin çözümü**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Serbest Akiferde Darcy Debisi ve Kirletici Taşınım Süresi Kestirimi

Kumlu-çakıllı bir alüvyon akiferde ortalama kesit alanı $A = 500\text{ m}^2$ (genişlik $100\text{ m}$, doygun kalınlık $5\text{ m}$), iki gözlem kuyusu arası mesafe $\Delta L = 250\text{ m}$ ve hidrolik yük farkı $\Delta h = 1{,}8\text{ m}$ olarak ölçülmüştür. Pompaj testiyle hidrolik iletkenlik $K = 4{,}0 \times 10^{-4}\text{ m/s}$, etkin gözeneklilik ise $n_e = 0{,}25$ bulunmuştur. Hidrolik eğim ve Darcy debisi:

$$i = \frac{\Delta h}{\Delta L} = \frac{1{,}8}{250} = 0{,}0072, \quad Q = K \cdot i \cdot A = (4{,}0 \times 10^{-4})(0{,}0072)(500) = 1{,}44 \times 10^{-3}\text{ m}^3/\text{s}$$

Bu debi günde $1{,}44 \times 10^{-3} \times 86\,400 \approx 124{,}4\text{ m}^3/\text{gün}$ su geçişine karşılık gelir. Kirletici hızı için gözenek boşluklarını esas alan gerçek (lineer) hız:

$$v_a = \frac{K \cdot i}{n_e} = \frac{2{,}88 \times 10^{-6}}{0{,}25} = 1{,}152 \times 10^{-5}\text{ m/s} \approx 0{,}995\text{ m/gün}$$

Adveksiyon altında $\Delta L = 250\text{ m}$ mesafeye ilk varış yaklaşık $251\text{ gün}$ sürer; ancak dispersiyon ve kil merceklerinin yarattığı heterojenlik bu süreyi belirgin biçimde değiştirebilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Darcy hızını ($q = Ki$) yeraltı suyunun gerçek parçacık hızı sanmak:** Darcy hızı tüm kesit alanına bölünmüş sanal akıdır; akış yalnızca bağlı gözeneklerden geçtiğinden gerçek hız $v_a = q / n_e$ formülüyle daha büyüktür.
2. **Toplam gözeneklilik ile etkin gözenekliliği aynı kabul etmek:** Kil gibi yüksek gözenekli kayaçlar suyu tutar fakat geçirmez; akış hızında yalnızca birbirine bağlı ve boşalabilir etkin gözeneklilik ($n_e$) kullanılır.
3. **Bir kuyu logunu veya ince kesiti tüm formasyonun sabit özelliği olarak genellemek:** Sedimanter ve kırıklı kayaçlarda geçirgenlik birkaç metre içinde bile katlarca değişebileceğinden çok noktalı örnekleme ve log-normal aralık raporlaması gerekir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı akiferde yerel bir kil bant nedeniyle $K$ değeri $10$ kat düşerse debi ve kirletici taşınım süresi nasıl değişir?
   *İpucu: Doğrusal Darcy rejiminde $Q$ ve $v_a$ onda birine iner, advektif taşınım süresi ise yaklaşık $10$ katına çıkar.*
2. Darcy yasası hangi akış rejiminde geçerliliğini yitirir ve bunu hangi boyutsuz sayıyla kontrol edersiniz?
   *İpucu: Geniş çatlak veya iri çakıldaki yüksek hızlı türbülanslı akışlarda geçerliliğini yitirir; gözenekli ortam Reynolds sayısı ($Re$) yaklaşık $1$–$10$ bandını aştığında Forchheimer düzeltmesi gerekir.*
3. Bitirme saha çalışmasında alınan jeolojik örneklerin koordinat sistemini ve datum bilgisini raporlamak neden zorunludur?
   *İpucu: Farklı zamanlarda alınan haritaların ve sondaj verilerinin CBS ortamında kayma olmadan çakıştırılabilmesi ve tekrarlanabilirlik için (ör. WGS84 / ITRF96 UTM).*

---

## 8. Temel Referanslar ve Yazım Araçları

- **D. Halliday, R. Resnick, J. Walker** — *Fundamentals of Physics*: Temel fizik ve problem çözme.
- **P. Atkins & J. de Paula** — *Physical Chemistry*: Termodinamik, kinetik ve spektroskopi.
- **N. A. Campbell & J. B. Reece** — *Campbell Biology*: Modern biyoloji ve ekoloji temelleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
