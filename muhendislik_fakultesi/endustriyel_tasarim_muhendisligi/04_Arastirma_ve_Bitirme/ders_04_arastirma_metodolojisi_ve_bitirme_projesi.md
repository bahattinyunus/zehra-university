[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Endüstriyel Tasarım Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Endüstriyel Tasarım Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Bu modül, **Endüstriyel Tasarım Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Endüstriyel tasarım mühendisliği bitirme çalışmaları, kullanıcı merkezli ergonomi ve form tasarımını mekanik dayanım, malzeme seçimi ve seri üretim ekonomisi (DFMA) ile tek mühendislik dosyasında buluşturur. Estetik açıdan başarılı bir konsept, enjeksiyon kalıbından çıkamıyor veya yorulma yükü altında kırılıyorsa tamamlanmış sayılmaz.

Bu kademede parametrik 3B CAD modeli, sonlu elemanlar (FEA) doğrulaması, fiziksel prototip tolerans ölçümü ve parça başı maliyet dökümü birlikte sunulmalıdır.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Matematiksel Programlama** | Büyük ölçekli MILP/MINLP modellerin ayrıştırma ve dal-sınır yöntemleriyle çözümü. |
| **Simülasyon–Optimizasyon Hibritleri** | Belirsizlik altında dayanıklı (robust) politika arama. |
| **Süreç Madenciliği ve Saha Gözlemi** | ERP/MES olay günlüklerinden darboğaz ve sapma keşfi. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Jeopolitik ve iklim şokları altında maliyet-dayanıklılık dengeli tedarik zinciri tasarımı**
2. **Gerçek zamanlı sipariş/üretim akışında pekiştirmeli öğrenme destekli çizelgeleme**
3. **İnsan-robot işbirliği hücrelerinde ergonomi ve verimlilik eş-optimizasyonu**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Ürün Gövdesinde Enjeksiyon Kalıp Amortismanı ve DFMA Sadeleştirmesi

**Problem:** Taşınabilir bir medikal sensörün mevcut gövdesi 8 ayrı parçadan oluşuyor (parça + montaj maliyeti $62\ \text{TL}$) ve toplam kalıp yatırımı $400\,000\ \text{TL}$ tutuyor. DFMA revizyonu ile geçmeli (snap-fit) tasarım sayesinde parça sayısı 4'e indirildiğinde birim üretim+montaj maliyeti $44\ \text{TL}$'ye düşüyor; yeni kalıp maliyeti ise $480\,000\ \text{TL}$ oluyor.

**Adım 1 — Başabaş Üretim Adedi:**
$$62\,N + 400\,000 = 44\,N + 480\,000 \implies 18\,N = 80\,000 \implies N^* \approx 4\,445\ \text{adet}$$

**Adım 2 — Mühendislik Yorumu:** Yıllık talep $10\,000$ adet olduğunda DFMA revizyonu ilk yıl sonunda $10\,000(18) - 80\,000 = 100\,000\ \text{TL}$ net tasarruf sağlar; ayrıca vida ve bağlantı elemanı azalması saha bakım güvenilirliğini artırır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kalıp Yatırımını Birim Maliyetten Ayırmak:** Düşük adetli üretimde pahalı kalıpla birim parça ucuzlatmak toplam maliyeti artırabilir.
2. **Her Yüzeyde Aşırı Sıkı Tolerans:** İşlevsel olmayan yüzeylerde gereksiz dar GD&T toleransları imalat ve muayene giderini katlar.
3. **Prototip Başarısı = Seri Üretim Başarısı:** 3B yazıcıyla kusursuz çıkan geometri çekme açısı (draft angle) yoksa kalıptan hasarsız çıkmaz.

---

## 7. Öz Değerlendirme Soruları

1. Yukarıdaki projede toplam üretim yalnızca $2\,000$ adet planlanırsa hangi tasarım daha ekonomiktir?
   *İpucu: Başabaş adedi $4\,445$ ile karşılaştırınız.*
2. Enjeksiyon parçada duvar kalınlığının her bölgede mümkün olduğunca eşit tutulması neden kritik bir DFMA kuralıdır?
   *İpucu: Çökme izi (*sink mark*) ve çarpılma riskini düşününüz.*
3. Ergonomik el aleti tasarımında 5–95. persentil yerine neden bazen yalnızca 5. persentil el açıklığı esas alınır?
   *İpucu: En kısıtlayıcı kullanıcı grubuna göre ulaşılabilirlik tasarımını açıklayınız.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **W. L. Winston** — *Operations Research: Applications and Algorithms*: Yöneylem araştırması kanonu.
- **Wallace J. Hopp & Mark L. Spearman** — *Factory Physics*: Üretim ve akış fiziğinin temel yasaları.
- **Douglas C. Montgomery** — *Introduction to Statistical Quality Control*: SPC ve deney tasarımı.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
