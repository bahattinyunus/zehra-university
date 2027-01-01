[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Uçak Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Uçak Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Uçak Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Uçak teknolojisi bitirme projesi, havacılık emniyet kültürünün gerektirdiği izlenebilirlik, ölçüm belirsizliği ve standart uyumunu araştırma tasarımının merkezine yerleştirir. Bakım, onarım ve revizyon (MRO) süreçlerinde gözlemlenen arıza modları, tahribatsız muayene (NDT) bulguları veya aerodinamik performans verileri ancak kontrollü deney protokolleri, kalibrasyon sertifikaları ve istatistiksel doğrulama adımlarıyla bilimsel kanıta dönüşebilir.

Metodolojik çerçeve kurulurken SHGM/EASA düzenlemeleriyle uyumlu teknik el kitapları (AMM, SRM) normatif referans alınmalı, fakat akademik araştırma bundan bir adım ileri giderek parametre duyarlılığını ve güvenlik katsayılarının fiziksel kökenini nicel olarak sınamalıdır. Böylece öğrenci hem uçuşa elverişlilik kısıtlarını hem de deneysel tekrarlanabilirliği koruyan savunulabilir bir mühendislik raporu üretebilir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Hava Aracı Manevra Yük Faktörü ve Stall Hızı Analizi

Hafif eğitim uçağına ait bir bakım-performans bitirme çalışmasında kalkış ağırlığı $W = 10{,}800\ \mathrm{N}$, kanat alanı $S = 15{,}0\ \mathrm{m^2}$, maksimum taşıma katsayısı $C_{L,\max} = 1{,}60$ ve deniz seviyesi hava yoğunluğu $\rho = 1{,}225\ \mathrm{kg/m^3}$ olarak ölçülüyor. Öğrenci, düz uçuş ($n = 1$) ve sert yatışlı dönüş ($n = 2{,}25$) durumlarında stall hızındaki artışı inceliyor.

1. Düz uçuşta ($n = 1$) stall hızı:

$$V_s = \sqrt{\frac{2W}{\rho S C_{L,\max}}} = \sqrt{\frac{2 \times 10{,}800}{1{,}225 \times 15{,}0 \times 1{,}60}} = \sqrt{\frac{21{,}600}{29{,}40}} \approx \sqrt{734{,}69} = 27{,}11\ \mathrm{m/s}$$

2. Kilometre/saat cinsinden düz uçuş stall hızı: $27{,}11 \times 3{,}6 = 97{,}6\ \mathrm{km/sa}$.
3. $n = 2{,}25$ yük faktöründe (yaklaşık $63{,}6^\circ$ yatış açısı) etkin stall hızı:

$$V_{s,n} = V_s \sqrt{n} = 27{,}11 \times \sqrt{2{,}25} = 27{,}11 \times 1{,}50 = 40{,}66\ \mathrm{m/s}\ (146{,}4\ \mathrm{km/sa})$$

Bu hesap, yük faktöründeki $2{,}25$ kat artışın stall hızını $\%50$ yükselttiğini ve yapısal emniyet zarfı kadar hız göstergesi doğrulamasının da hayati olduğunu kanıtlar. Bitirme raporunda pitot-statik ölçüm hatası ve kütle-denge sapmalarının bu hız marjını nasıl daralttığı duyarlılık tablosuyla gösterilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Stall Hızı Sabittir Sanısı:** Stall hızının uçağa ait değişmez bir değer olduğu düşünülür; oysa ağırlık, hava yoğunluğu ve yük faktörü arttıkça stall hızı da büyür.
2. **Yük Faktörüyle Doğrusal Artış:** 2 kat yük faktörünün stall hızını 2 katına çıkaracağı yanılgısı karekök ilişkisini ($V_{s,n} = V_s\sqrt{n}$) gözden kaçırır.
3. **Tek NDT Testiyle Mutlak Onay:** Bir muayene yönteminde çatlak görülmemesinin yapısal hasar yokluğunu kesin kanıtladığı sanılır; olasılıksal tespit sınırı (POD) ihmal edilmemelidir.

---

## 7. Öz Değerlendirme Soruları

1. Yüksek rakımlı sıcak bir meydanda $\rho$ değeri $\%15$ azalırsa gerçek stall hızı (TAS) yaklaşık yüzde kaç artar?
   *İpucu: $V_s \propto 1/\sqrt{\rho}$ olduğundan $1/\sqrt{0{,}85} \approx 1{,}085$, yani yaklaşık $\%8{,}5$ artış beklenir.*
2. Manevra hızı ($V_A$) neden maksimum brüt ağırlıkta tanımlanır ve daha hafif uçakta neden düşer?
   *İpucu: Hafif uçak aynı hızda daha erken stall olmaz, gövdeye yüksek ani yük bindirebilir; koruma için $V_A \propto \sqrt{W}$ ile azalır.*
3. Bakım veri setinde eksik kayıtları dışlarken hangi yanlılık türünü risk olarak belirtirsiniz?
   *İpucu: Ağır arızaların veya iptal edilen uçuşların sistematik biçimde farklı raporlanması seçim ve sağkalım yanlılığı doğurur.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
