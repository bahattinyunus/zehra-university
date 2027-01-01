[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Deniz Ulaştırma ve İşletme: Araştırma Metodolojisi ve Bitirme Projesi
### *Deniz Ulaştırma ve İşletme · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Deniz Ulaştırma ve İşletme** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Deniz ulaştırma ve işletme bitirme araştırmaları; gemi işletmeciliği, sefer planlama, yük elleçleme güvenliği ve çevre uyumu (IMO MARPOL / CII) kararlarını somut sefer verileriyle çözümleyen uygulamalı çalışmalardır. Açık deniz taşımacılığında hız, yakıt tüketimi, navlun geliri ve liman bekleme süreleri birbirine doğrusal olmayan fiziksel yasalarla bağlı olduğundan, yalnızca anekdot düzeyinde kaptan/armatör görüşleri yeterli kanıt oluşturmaz.

Araştırmanın yöntemsel güvenilirliği; öğle raporu (noon report) veya AIS verilerinin temizlenmesini, hava/akıntı etkisinin ayrıştırılmasını ve temel hidrodinamik/ekonomik ilişkilerin (küp yasası, denge yüksekliği $GM$, başabaş navlun) doğru kurulmasını gerektirir. Böylece enerji verimliliği ve rota optimizasyonu önerileri hem işletme bilançosu hem de karbon yoğunluğu açısından savunulabilir hale gelir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Yavaş Seyir (Slow Steaming) ile Küp Yasası Yakıt ve CO2 Azaltım Analizi

Bir yük gemisinin $d = 1800\text{ deniz mili}$ mesafedeki normal servis hızı $v_1 = 15\text{ knot}$ ve bu hızdaki günlük ana makine yakıt tüketimi $F_1 = 25{,}0\text{ ton/gün}$ olarak ölçülmüştür. Seyir süresi $t_1 = 1800 / 15 = 120\text{ saat}$ ($5{,}0\text{ gün}$) ve toplam sefer yakıtı $Q_1 = 5{,}0 \times 25{,}0 = 125{,}0\text{ ton}$'dur.

Hız $\%20$ düşürülerek $v_2 = 12\text{ knot}$ seçildiğinde süre $t_2 = 1800 / 12 = 150\text{ saat}$ ($6{,}25\text{ gün}$) olur. Küp yasası ($F \propto v^3$) gereği yeni günlük tüketim:

$$F_2 = F_1 \left(\frac{v_2}{v_1}\right)^3 = 25{,}0 \times \left(\frac{12}{15}\right)^3 = 25{,}0 \times 0{,}512 = 12{,}8\text{ ton/gün}$$

Toplam sefer yakıtı $Q_2 = 6{,}25 \times 12{,}8 = 80{,}0\text{ ton}$'a düşer; tasarruf $45{,}0\text{ ton}$ ($\%36$) olup emisyon faktörü $3{,}114\text{ t CO}_2/\text{t VLSFO}$ ile sefer başına $140{,}1\text{ ton CO}_2$ önlenir. Ancak uzayan $1{,}25$ günlük seferin kira ve yardımcı makine yakıt maliyeti de net kârlılık hesabına eklenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Gemi hızını %20 azaltmanın toplam sefer yakıtını da yalnızca %20 azaltacağını sanmak:** Sefer süresi $1/v$ ile uzarken günlük tüketim $v^3$ ile düştüğünden toplam sefer yakıtı $v^2$ ile orantılı azalır ($1 - 0{,}8^2 = \%36$).
2. **Küp yasasının çok düşük hızlarda ve ağır denizde birebir geçerli olduğunu varsaymak:** Ana makine düşük yükte verim kaybeder ve akıntı/dalga direnci sabit terim oluşturur; ayrıca yardımcı jeneratör tüketimi hıza bağlı değildir.
3. **Bütün yakıt tasarrufunu saf net kâr olarak raporlamak:** Zaman uzaması geminin yıllık yapabildiği sefer sayısını düşürür; yüksek navlun piyasasında fırsat maliyeti yakıt tasarrufunu aşabilir.

---

## 7. Öz Değerlendirme Soruları

1. Navlun piyasası çok güçlü olduğunda yavaş seyir kararını neden yeniden gözden geçirmeniz gerekir?
   *İpucu: Kazançlı ek seferlerden feragat etme maliyeti (günlük zaman çarteri eşdeğeri / TCE), düşen yakıt faturasından büyük hale gelebilir.*
2. IMO Karbon Yoğunluğu Göstergesi (CII) derecelendirmesinde hız optimizasyonunun yanında hangi operasyonel önlemler incelenebilir?
   *İpucu: Limana tam zamanında varış (just-in-time arrival), gövde/pervane temizliği ve hava akımına göre rota seçimi başlıca yöntemlerdir.*
3. Öğle raporu (noon report) verileriyle yapılan bir araştırmada veri temizliği neden kritiktir?
   *İpucu: Kötü hava koşulları, rüzgâr/akıntı sapmaları ve sensör hataları ayrıştırılmadığında makine performans eğrileri yanlış tahmin edilir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
