[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Yer Bilimleri: Araştırma Metodolojisi ve Bitirme Projesi
### *Yer Bilimleri · Kademe 04 Ders ve Uygulama Modülü*

> *“Doğa yalnızca en sade ve en derin yasalarla konuşur; deney ise tek hakemdir.” — **Richard Feynman***

Bu modül, **Yer Bilimleri** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Yer bilimleri araştırmaları; saha gözlemi ve stratigrafik kesit çıkarmayı laboratuvar jeokimyası, uzaktan algılama (GIS/InSAR) ve sayısal jeofizik modellemeyle birleştirir. Doğal sistemlerde kontrollü laboratuvar tekrarı çoğu zaman mümkün olmadığından, belirsizlik analizi ve çoklu bağımsız kanıt yakınsaması bilimsel çıkarımın temelidir.

Bitirme tezinde tüm numune koordinatları (datum ve projeksiyon belirtilmiş), ölçüm cihazı hassasiyetleri ve harita ölçeği eksiksiz raporlanmalıdır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Stratigrafik Yaşlandırmada Radyometrik Oran ve Hata Yayılımı

**Problem:** Bir volkanik kül tabakasından alınan zirkon örneklerinde ölçülen ebeveyn-kız oranı kullanılarak yapılan yarılanma ömrü hesabında $T_{1/2} = 5\,730\ \text{yıl}$ (organik karbon-14 referans kalibrasyonu) için kalan oran $N/N_0 = 0.25 \pm 0.02$ olarak bulunmuştur. Örnek yaşını ve bağıl belirsizlik yorumunu çıkarınız.

**Adım 1 — Yaş Hesabı:**
$$t = -\frac{T_{1/2}}{\ln 2}\ln\left(\frac{N}{N_0}\right) = -\frac{5\,730}{0.6931}\ln(0.25) = 5\,730 \times 2 = 11\,460\ \text{yıl}$$

**Adım 2 — Belirsizlik Hesabı:** $\sigma_t \approx (T_{1/2}/\ln 2)\cdot(\sigma_r / r) = 8\,267 \times (0.02/0.25) \approx \pm 661\ \text{yıl}$.

**Yorum:** Raporlanan yaş $11\,460 \pm 660\ \text{yıl}$ biçiminde anlamlı basamaklarıyla verilmeli; ayrıca atmosferik $^{14}\text{C}$ değişimi için kalibrasyon eğrisi (IntCal) uygulanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Ham Radyokarbon Yılını Takvim Yılı Sanma:** Atmosferik $^{14}\text{C}$ üretimi zamanla değiştiği için kalibrasyon yapılmadan tarihler yüzlerce yıl kayabilir.
2. **Koordinat Sistemini (Datum) Yazmama:** WGS84 ve ED50 arasındaki fark sahada yüzlerce metrelik konum kaymasına yol açar.
3. **Tek Numune ile Bölgesel Genelleme:** Yerel bozunma veya yeniden çökelme riskine karşı birden çok kesit ve kontrol örneği gerekir.

---

## 7. Öz Değerlendirme Soruları

1. Karbon-14 yöntemi neden milyonlarca yıllık Mesozoik kayaçların yaşlandırılmasında kullanılamaz?
   *İpucu: Yarı ömür sınırını ve kalan izotop miktarının ölçüm limitini değerlendiriniz.*
2. Bir saha haritasında lejant, ölçek çubuğu ve kuzey okuna ek olarak hangi meta veri zorunludur?
   *İpucu: Projeksiyon/datum ve veri üretim tarihini düşününüz.*
3. Bağıl hata $\sigma_r/r$ değeri $0.02/0.25$ yerine daha yaşlı bir örnekte $0.02/0.05$ olursa yaş belirsizliği nasıl değişir?
   *İpucu: Hata yayılımı bağıntısını karşılaştırınız.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **D. Halliday, R. Resnick, J. Walker** — *Fundamentals of Physics*: Temel fizik ve problem çözme.
- **P. Atkins & J. de Paula** — *Physical Chemistry*: Termodinamik, kinetik ve spektroskopi.
- **N. A. Campbell & J. B. Reece** — *Campbell Biology*: Modern biyoloji ve ekoloji temelleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
