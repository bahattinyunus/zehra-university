[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Makine Resim ve Konstrüksiyon: Araştırma Metodolojisi ve Bitirme Projesi
### *Makine Resim ve Konstrüksiyon · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Makine Resim ve Konstrüksiyon** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Makine resim ve konstrüksiyon bitirme projesi; mekanik bir düzeneğin yalnızca CAD ortamında görsel olarak modellenmesi değil, imal edilebilirlik (DFM), montaj tolerans zinciri, standart makine elemanları seçimi ve teknik resim normlarına (ISO 128, ISO 286, ISO GPS) eksiksiz uyumla belgelenmesidir. Konstrüksiyon kararlarının mukavemet ve tolerans hesaplarıyla doğrulanması, prototip üretiminde gereksiz revizyon ve hurda maliyetini önler.

Özellikle geçme toleransları ve tolerans yığılması (stack-up) analizinde en kötü durum (worst-case) ile istatistiksel (RSS) yaklaşımlar arasındaki farkın kavranması gerekir. İyi bir bitirme çalışması, parça resimlerinde yüzey pürüzlülüğü, geometrik toleranslar, malzeme ısıl işlemi ve malzeme listesini (BOM) birbiriyle tutarlı bir imalat paketi olarak sunar.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Arıza Modu ve Etkileri (FMEA)** | Sık yaşanan arızaların şiddet, olasılık ve tespit puanlaması. |
| **Ölçüm Sistem Analizi** | Tekrarlanabilir ölçüm ve kumpas/cihaz doğrulama. |
| **Verim ve Duruş Analizi** | MTBF/MTTR metrikleriyle bakım etkinliği hesabı. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Eski ekipmanlara düşük maliyetli IoT sensörleriyle kestirimci bakım eklenmesi**
2. **Enerji verimliliğini artıracak sürücü ve yalıtım iyileştirmeleri**
3. **Güvenlik kritik tesislerde dijital ikiz destekli personel eğitimi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: ISO 286 Kapsamında $\varnothing 40\text{ H7/g6}$ Geçme ve Tolerans Yığılması Analizi

Bir rulman yatağı burcunda nominal çap $\varnothing 40\text{ mm}$ için boşluklu **H7/g6** geçme seçilmiştir. ISO 286 tablosuna göre ($30$–$50\text{ mm}$ kademesi) delik $\text{H7}$ tolerans bandı $+0{,}025 / 0{,}000\text{ mm}$ ($40{,}000$–$40{,}025\text{ mm}$), mil $\text{g6}$ bandı ise $-0{,}009 / -0{,}025\text{ mm}$ ($39{,}975$–$39{,}991\text{ mm}$) olup genişlikler $T_H = 0{,}025\text{ mm}$ ve $T_S = 0{,}016\text{ mm}$'dir.

En kötü durum (worst-case) boşluk sınırları:

$$C_{\max} = 40{,}025 - 39{,}975 = 0{,}050\text{ mm}, \quad C_{\min} = 40{,}000 - 39{,}991 = 0{,}009\text{ mm}$$

Ortalama boşluk $C_{\text{ort}} = 0{,}0295\text{ mm}$ ve toplam en kötü durum toleransı $T_H + T_S = 0{,}041\text{ mm}$'dir. Bağımsız normal dağılım altında istatistiksel (RSS) toplam yayılım:

$$T_{\text{RSS}} = \sqrt{T_H^2 + T_S^2} = \sqrt{0{,}025^2 + 0{,}016^2} \approx 0{,}0297\text{ mm}$$

RSS yaklaşımı yayılımı $\%27{,}6$ daraltır; ancak kritik güvenlik parçalarında süreç yeterliliği ($C_{pk}$) doğrulanmadan en kötü durum kontrolü terk edilmemelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Her ölçüye olabilecek en dar toleransı vererek parçanın daha kaliteli olacağını düşünmek:** Gereksiz dar toleranslar CNC işleme süresini, taşlama maliyetini ve hurda oranını katlar; işlevsel olmayan yüzeylerde genel tolerans (ISO 2768-m) yeterlidir.
2. **CAD montajında sıfır çakışma (interference) görmeyi üretilebilirlik garantisi saymak:** Nominal model gerçek üretim sapmalarını göstermez; en büyük/en küçük malzeme sınırları (MMC/LMC) ve takım erişimi mutlaka kontrol edilmelidir.
3. **Yüzey pürüzlülüğünü ($R_a$) tolerans sınıfından bağımsız seçmek:** IT6–IT7 gibi hassas bir toleransı kaba tornalama pürüzlülüğüyle üretmek mümkün değildir; pürüzlülük yüksekliği tolerans bandının küçük bir kesri olmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı $\varnothing 40\text{ mm}$ geçmesinde boşluk yerine hafif sıkı geçme gerekiyorsa hangi ISO mil tolerans harfine yönelirsiniz?
   *İpucu: Delik esaslı sistemde H7 deliğe karşılık geçiş için k6/m6, belirgin sıkı geçme için ise p6/r6 gibi pozitif alt sapmalı miller incelenir.*
2. Eşmerkezlilik veya konumsallık toleransını boyutsal $\pm$ toleransla neden tam ifade edemeyiz?
   *İpucu: Boyutsal tolerans yalnızca çapı veya mesafeyi sınırlar; eksenlerin göreli kaymasını ve eğikliğini ISO GPS geometrik tolerans çerçevesi tanımlar.*
3. Çok parçalı bir montajda RSS yöntemi kullanabilmek için üretim hattı hakkında hangi varsayım gerekir?
   *İpucu: Ölçülerin birbirinden bağımsız, hedef değere merkezlenmiş ve yeterince kararlı/normal dağılımlı olması gerekir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
