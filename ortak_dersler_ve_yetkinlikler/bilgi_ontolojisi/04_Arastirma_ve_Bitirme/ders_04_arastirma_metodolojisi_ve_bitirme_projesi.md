[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Bilgi Ontolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Bilgi Ontolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Kendi zihnini ve alışkanlıklarını yöneten insan, dış dünyanın dalgalanmaları karşısında sarsılmaz.” — **Marcus Aurelius***

Bu modül, **Bilgi Ontolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Bilgi ontolojisi araştırmaları; Aristotelesçi kategori sistemlerinden modern biçimsel ontolojilere (OWL/RDF), bilgi graflarına ve büyük dil modelleri için yapılandırılmış bellek mimarilerine uzanır. Disiplinlerarası bir ekip veya yazılım sistemi, aynı kavramı farklı anlamlarda kullandığında veri entegrasyonu başarısız olur; ontoloji tam bu anlamsal belirsizliği çözen ortak şemadır.

Bitirme projesinde alan sınırları, yetkinlik soruları (*competency questions*), sınıf-ilişki aksiyomları ve otomatik tutarlılık denetimi (Hermit/Pellet) metodolojinin ayrılmaz parçasıdır.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **N=1 Öz-Deney (Self-Experiment)** | Bir değişkeni (uyku, blok süresi, not yöntemi) 14 gün ölçerek test etme. |
| **Karar Günlüğü Analizi** | Tahmin edilen ve gerçekleşen sonuçların kalibrasyon kıyası. |
| **Klasik ve Modern Literatür Sentezi** | Felsefi birincil metinlerle güncel bilişsel bilimi eşleştirme. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Sürekli bildirim ve algoritmik dikkat ekonomisinde derin tefekkür kapasitesini koruma**
2. **Bilgi tüketimi (input) ile somut üretim (output) arasındaki sağlıklı denge**
3. **Yapay zeka araçlarıyla bilişsel tembelliğe düşmeden zihinsel kaldıraç kurma**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Bilgi Grafı Taksonomisinde İlişki Kapsama ve Yetkinlik Sorusu Testi

**Senaryo:** Bir üniversite müfredat ontolojisi $120$ kavram sınıfı, $360$ alt-sınıf bağıntısı ve $25$ tanımlı yetkinlik sorusuyla (SPARQL sorgusu) modellenmiştir. Yapılan ilk doğrulamada 25 sorudan 21'i eksiksiz ve tekil yanıt döndürürken, 4 soruda eksik ters özellik (*inverseOf*) veya geçişli ilişki (*transitive*) yüzünden eksik sonuç alınmıştır.

**Adım 1 — Kapsama Oranı:**
$$K = \frac{21}{25} \times 100 = \%84.0$$

**Adım 2 — İyileştirme ve Mantıksal Tutarlılık:** İki nesne özelliğine `owl:TransitiveProperty` ve birine `owl:inverseOf` eklendikten sonra sorgu başarısı $25/25$ ($\%100$) olmuş ve mantıksal çıkarıcı sıfır çelişkili sınıf raporlamıştır. Bu test, ontolojinin yalnızca çizim değil çalışan bir bilgi modeli olduğunu gösterir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Ontoloji = Kelime Listesi:** Sözlük sadece terimleri sıralar; ontoloji sınıflar arası mantıksal kısıt, eşdeğerlik ve çıkarım kuralları taşır.
2. **Her Şeyi Modelleme Tuzağı:** Yetkinlik sorularıyla sınırlandırılmayan ontolojiler hızla bakımı imkânsız dev şemalara dönüşür.
3. **Açık Dünya Varsayımını Göz Ardı Etme:** OWL'de bir bilginin yazılmamış olması onun yanlış olduğu anlamına gelmez (veritabanı kapalı dünya varsayımından farklıdır).

---

## 7. Öz Değerlendirme Soruları

1. Önkoşul ilişkisi (`onkosulu`) geçişli tanımlandığında A→B ve B→C varsa çıkarıcı hangi yeni bağı üretir?
   *İpucu: Geçişlilik (`TransitiveProperty`) kuralını uygulayınız.*
2. Açık dünya varsayımı ile ilişkisel veritabanlarının kapalı dünya varsayımı arasındaki pratik fark nedir?
   *İpucu: Eksik veri yorumunu örneklendiriniz.*
3. Yetkinlik soruları (*competency questions*) proje başında neden yazılmalıdır?
   *İpucu: Kapsam kontrolü ve doğrulanabilir kabul kriterini açıklayınız.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **Marcus Aurelius** — *Kendime Düşünceler (Meditations)*: Öz-disiplin ve stoik denge klasiği.
- **C. Newport** — *Deep Work*: Dikkat ekonomisinde derin odaklanma.
- **D. Kahneman** — *Thinking, Fast and Slow*: Karar alma ve bilişsel önyargılar.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
