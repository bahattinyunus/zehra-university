[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Sivil Hava Ulaştırma İşletmeciliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Sivil Hava Ulaştırma İşletmeciliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Sivil Hava Ulaştırma İşletmeciliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Sivil hava ulaştırma işletmeciliği bitirme projeleri; havayolu rota kârlılığı, havalimanı yer hizmetleri (turnaround) darboğazları, slot yönetimi ve yolcu memnuniyetini IATA/ICAO operasyon standartlarıyla analiz eden uygulamalı çalışmalardır. Havacılık sektöründe sabit maliyetler (uçak kirası, ekip, bakım, iniş-konma) son derece yüksek olduğundan, birim gelir (RASK) ve birim maliyet (CASK) dengesi ile doluluk oranı yönetimi işletmenin ayakta kalmasını belirler.

Güçlü bir araştırma tasarımı, yalnızca yolcu sayısı artışını başarı göstergesi kabul etmez; gelir kalitesini (yield), yan gelirleri (ancillary revenue), zamanında kalkış performansını (OTP) ve başabaş doluluk oranını (BELF) birlikte değerlendirir. Kullanılan trafik veya finans verilerinin mevsimsellikten arındırılması ve şeffaf varsayımlarla modellenmesi raporun sektörel geçerliliğini yükseltir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tek Koridorlu Uçakta Rota Bazlı RASK, CASK ve Başabaş Doluluk Oranı (BELF)

Kapasitesi $180$ koltuk olan bir uçağın $d = 1000\text{ km}$ mesafeli tek yön uçuşunda arz edilen koltuk-kilometre $\text{ASK} = 180 \times 1000 = 180\,000$'dir. Birim maliyet $\text{CASK} = 0{,}065\text{ EUR/ASK}$ olduğunda toplam sefer maliyeti $C = 180\,000 \times 0{,}065 = 11\,700\text{ EUR}$ olur.

Ortalama bilet geliri (yield) $0{,}082\text{ EUR/RPK}$ (yolcu başı $82\text{ EUR}$) varsayıldığında başabaş doluluk oranı:

$$\text{BELF} = \frac{\text{CASK}}{\text{Yield}} = \frac{0{,}065}{0{,}082} \approx 0{,}793 = 79{,}3\%\quad (\approx 143\text{ yolcu})$$

Gerçekleşen doluluk oranı $\%85$ ($153$ yolcu, $\text{RPK} = 153\,000$) olduğunda sefer geliri $153\,000 \times 0{,}082 = 12\,546\text{ EUR}$, faaliyet kârı $846\text{ EUR}$ ve birim gelir $\text{RASK} = 12\,546 / 180\,000 \approx 0{,}0697\text{ EUR/ASK}$ elde edilir. Yakıt fiyatındaki $\%10$'luk artış $\text{CASK}$'ı yukarı taşıyarak başabaş eşiğini hızla sıkıştırır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüksek doluluk oranına ($\,\%90$) ulaşan her hattı otomatik olarak kârlı saymak:** Eğer biletler düşük promosyon fiyatıyla satılıyorsa yield düşer; $\text{BELF} > \%90$ olduğunda uçak dolu uçsa bile hat zarar edebilir.
2. **Havalimanı yer hizmetleri gecikmesini yalnızca yakıt maliyetine bağlamak:** Uzayan dönüş (turnaround) süresi uçak günlük kullanım saatini düşürür, ekip görev süresini aşar ve aktarma yolcusu tazminatlarını (SHY-Yolcu/EC261) tetikler.
3. **Düşük maliyetli taşıyıcı (LCC) ile ağ taşıyıcısının (FSC) CASK değerlerini uçuş mesafesine göre düzeltmeden kıyaslamak:** Uzun menzilli uçuşlarda sabit iniş-kalkış maliyetleri daha fazla kilometreye bölündüğü için CASK doğal olarak daha düşüktür (stage-length etkisi).

---

## 7. Öz Değerlendirme Soruları

1. Yukarıdaki uçuşta yolcu başına ortalama $12\text{ EUR}$ yan gelir (bagaj/koltuk) eklenirse yeni etkin yield ve BELF ne olur?
   *İpucu: Yeni yield $0{,}094\text{ EUR/RPK}$ olur; $\text{BELF} = 0{,}065 / 0{,}094 \approx 69{,}1\%$ seviyesine inerek kârlılık marjını genişletir.*
2. Bir havalimanı kuyruk analizinde kritik yol (critical path) üzerindeki yer hizmeti faaliyetlerine neden odaklanılır?
   *İpucu: Yalnızca kritik yoldaki (ör. temizlik, biniş, ikram/yakıt) gecikme toplam turnaround süresini doğrudan uzatır.*
3. Yolcu memnuniyeti anketinde uçuş sonrası online anket gönderirken hangi seçim yanlılığı riski doğar?
   *İpucu: Aşırı memnun veya aşırı şikâyetçi uç değer yolcuların yanıt verme olasılığı yüksek olduğundan ortalama puanlar uçlara kayabilir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
