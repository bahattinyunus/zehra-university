[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Ekolojik Restorasyon: Araştırma Metodolojisi ve Bitirme Projesi
### *Ekolojik Restorasyon · Kademe 04 Ders ve Uygulama Modülü*

> *“Doğa yalnızca en sade ve en derin yasalarla konuşur; deney ise tek hakemdir.” — **Richard Feynman***

Bu modül, **Ekolojik Restorasyon** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Ekolojik restorasyon araştırmaları; bozulmuş ekosistemlerin (maden sahaları, sulak alanlar, yanmış ormanlar) yalnızca ağaçlandırma ile değil, toprak mikrobiyomu, hidroloji, yerli tür çeşitliliği ve referans ekosistem karşılaştırmasıyla bütüncül biçimde onarılmasını hedefler. Başarı ölçütü ilk yıl dikilen fidan sayısı değil, ekosistemin kendini sürdürebilme kapasitesidir.

Bitirme projesinde referans saha seçimi, biyolojik çeşitlilik indeksleri (ör. Shannon-Wiener), izleme takvimi ve yerel paydaş katılımı açık bir deney planına bağlanmalıdır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Restorasyon Sahasında Shannon-Wiener Çeşitlilik İndeksi Karşılaştırması

**Senaryo:** Bozulmuş bir dere kıyısında restorasyon öncesi ve 2 yıl sonrası bitki örtüsü 100 bireylik örneklemlerle sayılmıştır. Öncesinde tek baskın istilacı tür (%85) ve iki yerli tür (%10, %5); sonrasında ise dört dengeli yerli tür (%35, %30, %20, %15) kaydedilmiştir.

**Adım 1 — Restorasyon Öncesi ($H'_1$):**
$$H'_1 = -\left[0.85\ln(0.85) + 0.10\ln(0.10) + 0.05\ln(0.05)\right] \approx 0.138 + 0.230 + 0.150 = 0.518$$

**Adım 2 — Restorasyon Sonrası ($H'_2$):**
$$H'_2 = -\left[0.35\ln(0.35) + 0.30\ln(0.30) + 0.20\ln(0.20) + 0.15\ln(0.15)\right] \approx 0.367 + 0.361 + 0.322 + 0.285 = 1.335$$

**Yorum:** Çeşitlilik indeksinin $0.518$'den $1.335$'e çıkması hem tür zenginliğinin hem de eşit dağılımın (*evenness*) güçlü biçimde iyileştiğini kanıtlar.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Ağaçlandırma = Ekolojik Restorasyon:** Bozkır veya sulak alana egzotik ağaç dikmek mevcut doğal biyolojik çeşitliliği yok edebilir.
2. **Tek Seferlik Müdahale Yeterli Sanısı:** İstilacı tür geri dönüşü ve kuraklık stresi için çok yıllı adaptif izleme şarttır.
3. **Sadece Tür Sayısına Bakmak:** Eşit dağılım göz ardı edilirse baskın tek türün kapladığı saha sağlıklı görünebilir.

---

## 7. Öz Değerlendirme Soruları

1. Dört türün tamamı eşit oranda (%25'er) bulunsaydı Shannon indeksi ($H'$) kaça çıkardı?
   *İpucu: $-\sum 0.25\ln(0.25) = \ln(4)$ değerini hesaplayınız.*
2. Bir restorasyon projesinde 'referans ekosistem' seçimi neden zorunludur?
   *İpucu: Ulaşılabilir ve ekolojik olarak uyumlu başarı hedefi tanımını açıklayınız.*
3. Toprak sıkışması giderilmeden yapılan fidan dikiminde kök gelişimi neden başarısız olur?
   *İpucu: Gözeneklilik, su sızması ve oksijen difüzyonunu düşününüz.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **D. Halliday, R. Resnick, J. Walker** — *Fundamentals of Physics*: Temel fizik ve problem çözme.
- **P. Atkins & J. de Paula** — *Physical Chemistry*: Termodinamik, kinetik ve spektroskopi.
- **N. A. Campbell & J. B. Reece** — *Campbell Biology*: Modern biyoloji ve ekoloji temelleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
