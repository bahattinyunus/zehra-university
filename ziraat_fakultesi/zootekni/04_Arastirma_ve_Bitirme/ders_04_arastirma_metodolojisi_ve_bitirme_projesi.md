[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Zootekni: Araştırma Metodolojisi ve Bitirme Projesi
### *Zootekni · Kademe 04 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, **Zootekni** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Zootekni alanında yürütülen bitirme projeleri, klasik gözleme dayalı sürü takibinden biyometri, kantitatif genetik ve hassas hayvancılık (PLF) sensörlerine uzanan bir yöntemsel dönüşümün ürünüdür. Hayvan refahı, yemden yararlanma oranı (FCR), çevresel metan salımı ve ürün kalitesi aynı deney düzeneğinde birbirini etkileyen çok boyutlu çıktılardır; bu nedenle yalnızca ortalama verim artışı raporlamak bilimsel açıdan yetersiz kabul edilir.

Bu kademede araştırma sorusunun rastgele blok deneme deseni, uygun örneklem büyüklüğü ve etik kurul onayıyla kurgulanması beklenir. Ham verideki mevsim, ırk, yaş ve bakım koşulu gibi karıştırıcı etkenler istatistiksel modele açıkça dahil edilmeden elde edilen sonuçlar saha ölçeğine aktarılamaz.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Rasyon Denemesinde Yemden Yararlanma Oranı ve İstatistiksel Güç Değerlendirmesi

**Senaryo:** İki farklı protein kaynağı içeren rasyonun (Grup A: kontrol, Grup B: deneme) etlik piliçlerde 42 günlük canlı ağırlık artışına ve FCR değerine etkisi araştırılmaktadır. Her grupta 4 tekrarlı bölme ($n = 4$ deney birimi, her bölmede 50 hayvan) kurulmuştur. Grup A'da ortalama yem tüketimi $4.20\ \text{kg}$ ve canlı ağırlık artışı $2.40\ \text{kg}$; Grup B'de yem tüketimi $4.12\ \text{kg}$ ve canlı ağırlık artışı $2.50\ \text{kg}$ ölçülmüştür.

**Adım 1 — FCR Hesabı:**
$$\text{FCR}_A = \frac{4.20}{2.40} = 1.75, \qquad \text{FCR}_B = \frac{4.12}{2.50} \approx 1.65$$

**Adım 2 — Ekonomik ve İstatistiksel Yorum:** $0.10$ birimlik FCR düşüşü, $10\,000$ hayvanlık bir kümes için $10\,000 \times 2.50 \times 0.10 = 2\,500\ \text{kg}$ yem tasarrufu anlamına gelir. Ancak istatistiksel analizde deney birimi tekil piliç ($200$) değil **bölme** ($4$) olarak alınmalıdır; aksi halde sözde-tekrarlama (*pseudoreplication*) nedeniyle Tip I hata olasılığı yapay olarak şişer.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Sözde-Tekrarlama Hatası:** Aynı bölmedeki 50 hayvanı birbirinden bağımsız deney birimi gibi analiz etmek serbestlik derecesini yapay olarak büyütür.
2. **Sadece Verim Odaklı Yorum:** Canlı ağırlık artışını yem maliyeti, ölüm oranı ve karkas kalitesi olmadan değerlendirmek ekonomik geçerliliği bozar.
3. **Düşük Örneklemle Sıfır Etki İddiası:** İstatistiksel olarak anlamsız çıkan küçük bir denemede rasyonların tamamen eşdeğer olduğunu ileri sürmek güç analizini ihmal etmektir.

---

## 7. Öz Değerlendirme Soruları

1. Bir kümes denemesinde aynı yemlik ve çevre koşulunu paylaşan hayvanlar neden ayrı ayrı deney birimi sayılmaz?
   *İpucu: Bölme içi korelasyon ve bağımsızlık varsayımını düşününüz.*
2. FCR değerindeki 0.10'luk iyileşme neden tek başına yüksek proteinli rasyonun kârlı olduğunu kanıtlamaz?
   *İpucu: Birim yem fiyatı ile tasarruf edilen yem miktarını karşılaştırınız.*
3. Hayvan deneylerinde etik kurul onayına ek olarak hangi üç '3R' ilkesi araştırma protokolünde açıklanır?
   *İpucu: İkame, azaltma ve iyileştirme kavramlarını hatırlayınız.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. R. Weil & N. C. Brady** — *The Nature and Properties of Soils*: Toprak bilimi başyapıtı.
- **L. Taiz & E. Zeiger** — *Plant Physiology and Development*: Bitki fizyolojisi kanonu.
- **J. M. Jay** — *Modern Food Microbiology*: Gıda mikrobiyolojisi ve güvenliği.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
