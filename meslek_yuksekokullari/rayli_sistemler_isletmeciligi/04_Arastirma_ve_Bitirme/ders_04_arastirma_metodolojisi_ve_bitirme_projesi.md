[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Raylı Sistemler İşletmeciliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Raylı Sistemler İşletmeciliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler İşletmeciliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Raylı sistemler işletmeciliğinde araştırma metodolojisi ve bitirme projesi, demiryolu sinyalizasyon güvenliğini, çizelgeleme (timetable) optimizasyonunu ve yolcu akışı kapasitesini nicel işletme mühendisliği ilkeleriyle birleştirir. Bir metro veya banliyö hattında sefer sıklığını artırma kararı yalnız daha fazla tren satın alarak çözülemez; blok uzunluğu, frenleme mesafesi, istasyon bekleme süresi ve terminal dönüş zamanları hattın fiziksel üst sınırını belirler.

Bitirme araştırmasında öğrenci, sabit blok veya hareketli blok (CBTC) varsayımları altında minimum sefer aralığını (headway) hesaplar ve gecikme yayılımı senaryolarını test eder. Emniyet mesafeleriyle yüksek yolcu kapasitesi arasındaki ödünleşim, tekrarlanabilir hesaplama ve veri tabanlı zaman etüdüyle raporlanır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sabit Bloklu Metro Hattında Minimum Sefer Aralığı ve Kapasite Hesabı

Bir kent içi raylı sistem bitirme projesinde sabit blok uzunluğu $L_b = 1{,}200\ \mathrm{m}$, tren boyu $L_t = 200\ \mathrm{m}$, seyir hızı $v = 20\ \mathrm{m/s}$ ($72\ \mathrm{km/sa}$), sinyalizasyon ve reaksiyon payı $t_r = 10\ \mathrm{s}$, istasyon bekleme (dwell) süresi $t_d = 30\ \mathrm{s}$ ve tek tren kapasitesi $C_t = 1{,}200$ yolcu olarak veriliyor.

1. Basitleştirilmiş minimum sefer aralığı (headway):

$$h_{\min} = \frac{L_b + L_t}{v} + t_r + t_d = \frac{1{,}200 + 200}{20} + 10 + 30 = 70 + 40 = 110\ \mathrm{s}$$

2. Saatlik maksimum tren sayısı ve hat yolcu kapasitesi:

$$N_{\text{sa}} = \frac{3{,}600}{110} \approx 32{,}7 \implies 32\ \text{tren/sa}$$

$$C_{\text{hat}} = 32 \times 1{,}200 = 38{,}400\ \text{yolcu/sa/yön}$$

Pratik işletmede küçük gecikmeleri emmek için en az $\%10\text{–}15$ tampon süre ayrıldığından (örneğin $h = 120\ \mathrm{s}$), güvenilir kapasite $30\ \text{tren/sa} = 36{,}000\ \text{yolcu/sa/yön}$ olarak planlanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Fazla Tren = Daha Yüksek Kapasite:** Emniyet aralığının altına inilemez; aşırı tren sayısı sinyal beklemelerine ve darboğazlarda birikimli gecikmeye yol açar.
2. **İstasyon Bekleme Süresi Önemsizdir:** Zirve saatte kapılarda oluşan $10$ saniyelik ekstra gecikme tüm hattın sefer aralığını büyüterek saatlik kapasiteyi doğrudan düşürür.
3. **Ortalama Hız = Maksimum Hat Hızı:** Dur-kalk ivmelenme, eğim ve kurp kısıtları nedeniyle ticari işletme hızı maksimum tasarım hızının çok altındadır.

---

## 7. Öz Değerlendirme Soruları

1. Hareketli blok (CBTC) teknolojisine geçilip etkin takip mesafesi $L_b = 1{,}200\ \mathrm{m}$'den $600\ \mathrm{m}$'ye düşerse yeni $h_{\min}$ kaç saniye olur?
   *İpucu: $h_{\min} = (600 + 200)/20 + 10 + 30 = 80\ \mathrm{s}$ olur; saatlik kapasite yaklaşık $45$ trene yaklaşır.*
2. İstasyon bekleme süresi $30\ \mathrm{s}$'den $50\ \mathrm{s}$'ye uzarsa saatlik maksimum tam tren sayısı $32$'den kaça düşer?
   *İpucu: $h_{\min} = 130\ \mathrm{s}$ olur ve $3{,}600 / 130 \approx 27{,}69 \implies 27$ tren/saate düşer.*
3. Tampon (recovery) süresinin zaman çizelgesinden tamamen silinmesi işletmede hangi zincirleme olayı tetikler?
   *İpucu: Küçük bir kapı arızası veya yolcu yoğunluğu tüm ardışık trenlere yayılarak kartopu gecikmesine (knock-on delay) dönüşür.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
