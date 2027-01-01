[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Sualtı Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Sualtı Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Sualtı Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Sualtı teknolojisi alanında bitirme araştırması, yalnızca dalış prosedürlerinin betimlenmesine değil, hidrostatik basınç, solunum gazı fizyolojisi ve ekipman güvenilirliğini ölçülebilir hipotezlerle sınayan uygulamalı metodolojiye dayanır. Bir araştırma tasarımı kurulurken dalış derinliği, dip süresi, su sıcaklığı, akıntı hızı ve gaz karışımı gibi bağımsız değişkenlerin açık biçimde kontrol edilmesi; dekompresyon durakları, doku azot satürasyonu veya ROV konumlama hatası gibi çıktıların ise tekrarlanabilir göstergelerle kaydedilmesi zorunludur.

Bilimsel açıdan geçerli bir sualtı bitirme projesi, saha verisiyle kuramsal modeli aynı çerçevede buluşturmalıdır. Bühlmann tarzı doku yarı ömür modelleri, hidrostatik yük hesapları ve bakım günlüklerinden elde edilen zaman serileri birleştirildiğinde öğrenci, standart dalış tablolarının hangi güvenlik varsayımlarına dayandığını sorgulayabilir ve endüstriyel dalış operasyonlarında kanıta dayalı risk azaltma önerileri geliştirebilir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Bühlmann Tek Doku Azot Yüklenmesi ve Dekompresyon Güvenlik Kontrolü

Bir araştırma ekibi, deniz suyunda ($\rho = 1025\ \mathrm{kg/m^3}$, $g = 9{,}81\ \mathrm{m/s^2}$, $P_0 = 1{,}013\ \mathrm{bar}$) $z = 30\ \mathrm{m}$ derinliğe yapılan $t = 20\ \mathrm{dk}$'lık hava dalışında ($f_{\mathrm{N_2}} = 0{,}79$) yarı ömrü $t_{1/2} = 20\ \mathrm{dk}$ olan bir doku bölmesinin azot gerilimini hesaplıyor.

1. Mutlak ortam basıncı: $P_{\mathrm{ort}} = P_0 + \rho g z / 10^5 = 1{,}013 + 3{,}017 = 4{,}030\ \mathrm{bar}$.
2. Alveolar azot kısmi basıncı (su buharı düzeltmesi $P_{\mathrm{H_2O}} = 0{,}063\ \mathrm{bar}$ ihmal edilmezse): $P_{\mathrm{alv}} = 0{,}79 \times (4{,}030 - 0{,}063) = 3{,}134\ \mathrm{bar}$.
3. Başlangıç doygunluğu $P_{t,0} = 0{,}79 \times (1{,}013 - 0{,}063) = 0{,}751\ \mathrm{bar}$ ve $t = t_{1/2}$ olduğundan $1 - e^{-kt} = 0{,}50$:

$$P_t(20) = 0{,}751 + (3{,}134 - 0{,}751) \times 0{,}50 = 1{,}9425 \approx 1{,}943\ \mathrm{bar}$$

Bulunan $1{,}943\ \mathrm{bar}$ değeri, deniz yüzeyi ortam basıncı olan $1{,}013\ \mathrm{bar}$'ın üzerindedir; ancak aşırı doygunluk oranı $1{,}943 / 1{,}013 \approx 1{,}92$ düzeyindedir ve $20\ \mathrm{dk}$'lık hızlı dokularda tipik $M$-değeri sınırlarına yaklaşıldığını gösterir. Bu nedenle bitirme deneyinde yalnız hızlı tek bir bölmeye bakılmamalı, farklı $t_{1/2}$ değerleri birlikte taranarak muhafazakâr çıkış hızı ve emniyet durağı zorunluluğu raporlanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tek Doku Yeterliliği:** Tüm vücudun tek bir ortalama yarı ömürle modellenebileceği yanılgısı; oysa kan, kas ve kemik dokuları farklı hızlarda gaz yüklenir ve boşaltır.
2. **Basınç-Derinlik Doğrusallığı:** Her 10 metrede kesin olarak 1{,}00 bar artış varsaymak, tuzluluk ve sıcaklık kaynaklı yoğunluk değişimlerini ve su buharı düzeltmesini göz ardı eder.
3. **Sadece Tabloya Güvenmek:** Standart dalış tablolarının yorgunluk, soğuk su veya ardışık mikro kabarcık riskini otomatik kapsadığı düşüncesi saha metodolojisinde ciddi güvenlik açığı doğurur.

---

## 7. Öz Değerlendirme Soruları

1. Aynı dalış süresi ($20\ \mathrm{dk}$) $t_{1/2} = 40\ \mathrm{dk}$ olan daha yavaş bir doku için hesaplansa satürasyon yüzdesi ne olur?
   *İpucu: Üstel terim $1 - 2^{-20/40} = 1 - 2^{-0{,}5} \approx 0{,}293$ değerine düşer.*
2. Bitirme projesinde saha dalış verisiyle kuramsal modeli karşılaştırırken hangi hata metriğini raporlarsınız?
   *İpucu: Derinlik-zaman profiline göre hesaplanan maksimum sapma, RMSE ve güvenli eşik ihlal oranını birlikte değerlendirin.*
3. Dalış sonrası tekrar yükselme (uçuş) yasağı neden azot yüklenme eğrisinin boşaltım kuyruğuyla ilişkilidir?
   *İpucu: Düşen kabin basıncı ortam $P_{\mathrm{ort}}$ değerini azaltır ve yavaş dokuların aşırı doygunluk oranını yükseltir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
