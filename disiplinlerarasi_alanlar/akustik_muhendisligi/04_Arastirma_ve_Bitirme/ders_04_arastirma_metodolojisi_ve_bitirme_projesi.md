[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Akustik Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Akustik Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Akustik Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Akustik mühendisliği araştırmaları, Helmholtz ve Sabine döneminin analitik dalga kuramlarından modern sayısal çözümleyicilere (FEM/BEM), ışın izleme yazılımlarına ve anekoik oda ölçümlerine evrilmiştir. Konser salonu çınlama kalitesi, araç içi gürültü azaltımı veya ultrasonik tıbbi dönüştürücüler gibi farklı uygulama alanlarının tamamı ses basıncı düzeyi, frekans yanıtı ve sönümleme fiziğinde birleşir.

Bitirme çalışmasında ölçülen desibel değerleri mutlaka A-ağırlıklı veya oktav bant kırılımıyla, arka plan gürültüsü düzeltmesiyle ve mikrofon kalibrasyon belgesiyle birlikte raporlanmalıdır. Tek bir genel dB sayısı, insan kulağının frekans duyarlılığını ve mekânsal yansıma örüntüsünü gizlediği için bilimsel kanıt oluşturmaz.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Sistematik Ablasyon Deneyleri** | Hipotezin hangi bileşenden kaynaklandığını izole etme. |
| **Kırmızı Takım (Red-Teaming)** | Adversarial senaryolarla başarısızlık modlarını keşfetme. |
| **Çoğaltma Çalışması (Replication)** | Önde gelen makalelerin bulgularını bağımsız kodla doğrulama. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Düşük veri ve enerjiyle yüksek genelleme başarımı sağlayan verimli mimariler**
2. **Karmaşık çoklu ajan sistemlerinde güvenilirlik ve hata birikiminin kontrolü**
3. **Sınır teknolojilerin küresel erişim, etik ve güvenlik dengesi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sabine Formülü ile Konferans Salonu Çınlama Süresi Tasarımı

**Problem:** Hacmi $V = 1\,200\ \text{m}^3$ olan bir konferans salonunun mevcut toplam ses yutma alanı $500\ \text{Hz}$ bandında $A_1 = 96\ \text{m}^2\text{ Sabin}$ olarak belirlenmiştir. Konuşma anlaşılabilirliği için hedef çınlama süresi $T_{60} = 0.80\ \text{s}$ olduğuna göre eklenecek akustik panelin en az kaç Sabin ek yutma sağlaması gerekir?

**Adım 1 — Mevcut Çınlama Süresi:**
$$T_{60,\text{mevcut}} = \frac{0.161\,V}{A_1} = \frac{0.161 \times 1\,200}{96} \approx 2.01\ \text{s}$$

**Adım 2 — Hedef Yutma Alanı:**
$$A_{\text{hedef}} = \frac{0.161 \times 1\,200}{0.80} = 241.5\ \text{Sabin} \implies \Delta A = 241.5 - 96 = 145.5\ \text{Sabin}$$

**Yorum:** Yutma katsayısı $\alpha = 0.75$ olan panel seçilirse yaklaşık $145.5 / 0.75 = 194\ \text{m}^2$ panel gerekir. Eğer salon çok yüksek yutmalı olsaydı Sabine yerine Eyring formülü tercih edilmeliydi.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **dB Değerlerini Doğrusal Toplama:** Eşit fazdışı iki $70\ \text{dB}$ kaynağın toplamı $140\ \text{dB}$ değil yaklaşık $73\ \text{dB}$'dir.
2. **Sabine Formülünün Her Odada Kesinliği:** Düzgün olmayan yüzey yutmasında veya çok yüksek $\bar{\alpha}$ değerlerinde Sabine sapma verir.
3. **Yutma ve Yalıtımı Karıştırma:** İç yüzey süngeri yankıyı azaltır ancak komşu odadan gelen hava doğuşlu ses geçişini yüksek kütleli bariyer kadar kesmez.

---

## 7. Öz Değerlendirme Soruları

1. Aynı salonda ses yutma alanı iki katına çıkarıldığında $T_{60}$ nasıl değişir?
   *İpucu: Sabine denklemindeki ters orantıyı kontrol ediniz.*
2. Konuşma anlaşılabilirliği (STI) ölçümünde yalnızca $T_{60}$ neden yetersiz kalabilir?
   *İpucu: Arka plan gürültüsü ve sinyal-gürültü oranını değerlendiriniz.*
3. Bir gürültü ölçüm raporunda kalibrasyon öncesi ve sonrası sapmanın kaydedilmesi neden zorunludur?
   *İpucu: Ölçüm belirsizliği ve tekrarlanabilirlik ölçütlerini düşününüz.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
