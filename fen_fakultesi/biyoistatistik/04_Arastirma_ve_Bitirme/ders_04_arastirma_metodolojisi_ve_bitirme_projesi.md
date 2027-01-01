[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Biyoistatistik: Araştırma Metodolojisi ve Bitirme Projesi
### *Biyoistatistik · Kademe 04 Ders ve Uygulama Modülü*

> *“Matematik, doğanın yazıldığı evrensel dildir; kesinlik onun grameridir.” — **Galileo Galilei***

Bu modül, **Biyoistatistik** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Biyoistatistikte araştırma metodolojisi ve bitirme projesi, klinik ve biyomedikal verilerin tasarım aşamasından sonuç yorumuna kadar tip I ($\alpha$) ve tip II ($\beta$) hata olasılıklarını matematiksel olarak denetim altında tutma sanatıdır. Bir klinik araştırmada örneklem büyüklüğü yetersiz seçilirse gerçek tedavi etkisi istatistiksel olarak yakalanamaz ve etik kaynak israfı doğar; aşırı büyük seçilirse de hastalar gereksiz risk veya maliyete maruz bırakılır.

Bu nedenle biyoistatistik bitirme çalışması, veri toplamadan önce güç (power) analizi yapmayı, randomizasyon ve körleme protokollerini tanımlamayı ve kayıp veri (dropout/missingness) mekanizmalarını önceden modellemeyi zorunlu kılar. Tekrarlanabilir analiz kodu ve şeffaf raporlama (CONSORT/STROBE ilkeleri) çalışmanın bilimsel geçerliğini tamamlar.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Aksiyomatik Teorem Geliştirme** | Yeni yapıların varlık, teklik ve kararlılık ispatları. |
| **Monte Carlo ve Bootstrap** | Analitik kapalı biçimi olmayan dağılımların sayısal tahmini. |
| **Çapraz Doğrulama ve Model Seçimi** | AIC, BIC ve örneklem dışı kestirim hatasıyla karşılaştırma. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Yüksek boyutlu istatistikte az örneklemli ve dayanıklı kestirim sınırları**
2. **Nedensel çıkarım ile makine öğrenmesi tahminlerinin biçimsel birleştirilmesi**
3. **Ekstrem iklim ve finans olaylarının ağır kuyruklu (heavy-tailed) risk modellemesi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İki Kollu Klinik Çalışmada Örneklem Büyüklüğü ve Kayıp Düzeltmesi

Bir hipertansiyon tedavisi bitirme tasarımında iki bağımsız grup arasında sistolik kan basıncında klinik olarak anlamlı fark $\Delta = 5{,}0\ \mathrm{mmHg}$, beklenen standart sapma $\sigma = 12{,}0\ \mathrm{mmHg}$, iki yönlü anlamlılık düzeyi $\alpha = 0{,}05$ ($Z_{1-\alpha/2} = 1{,}96$) ve istatistiksel güç $1 - \beta = 0{,}80$ ($Z_{1-\beta} = 0{,}84$) seçiliyor.

1. Kol başına gereken minimum teorik örneklem sayısı:

$$n = \frac{2\sigma^2 (Z_{1-\alpha/2} + Z_{1-\beta})^2}{\Delta^2} = \frac{2 \times 144 \times (1{,}96 + 0{,}84)^2}{25} = \frac{288 \times 7{,}84}{25} = 90{,}32$$

Yukarı yuvarlanarak kol başına $n = 91$ katılımcı gerekir.
2. Çalışma boyunca $\%15$ hasta takipten kopma (dropout) bekleniyorsa başlangıçta alınması gereken düzeltilmiş sayı:

$$n_{\text{düz}} = \frac{91}{1 - 0{,}15} = \frac{91}{0{,}85} \approx 107{,}06 \implies 108\ \text{hasta/kol}$$

Toplam $216$ katılımcıyla planlanan çalışma, hedef gücü koruyarak klinik olarak anlamlı $5\ \mathrm{mmHg}$ düşüşü güvenilir biçimde test eder.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Veri Topladıktan Sonra Güç Hesabı:** Gözlenen p-değerinden türetilen geriye dönük (post-hoc) güç yalnız p-değerinin bir dönüşümüdür ve tasarımsal ek bilgi üretmez.
2. **Kayıp Hastalar Rastgele Dağılır:** Yan etki nedeniyle ayrılan hastalar sistematik farklılık taşıdığından dışlama analizi tedavi etkisini yapay olarak şişirebilir.
3. **Klinik = İstatistiksel Anlamlılık:** Çok büyük örneklemde $0{,}8\ \mathrm{mmHg}$ gibi klinikte önemsiz bir fark yüksek istatistiksel anlamlılık verebilir.

---

## 7. Öz Değerlendirme Soruları

1. Klinik anlamlı fark beklentisi $\Delta = 5$'ten $\Delta = 10\ \mathrm{mmHg}$'ye çıkarılsaydı kol başına gereken $n$ nasıl değişirdi?
   *İpucu: Payda $\Delta^2$ dört katına çıkacağından gereken örneklem dörtte bire ($91/4 \approx 23$ hasta/kol) iner.*
2. Çalışmada gücü $\%80$'den $\%90$'a yükseltmek örneklem maliyetini neden artırır?
   *İpucu: $Z_{1-\beta}$ değeri $0{,}84$'ten $1{,}28$'e çıkarak $(Z_{\alpha/2}+Z_\beta)^2$ terimini büyütür.*
3. Randomize klinik deneyde yalnız çalışmayı tamamlayanları analiz etmek yerine neden Intention-to-Treat (ITT) ilkesi savunulur?
   *İpucu: Randomizasyon dengesini ve gerçek yaşam tedavi etkinliği tahminini koruyarak seçim yanlılığını önler.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **G. Strang** — *Introduction to Linear Algebra*: Doğrusal cebirin sezgisel ve uygulamalı kanonu.
- **W. Rudin** — *Principles of Mathematical Analysis*: Kesin analiz ve ispat disiplini.
- **G. Casella & R. L. Berger** — *Statistical Inference*: Matematiksel istatistik temel eseri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
