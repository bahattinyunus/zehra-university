[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 İstatistik: Araştırma Metodolojisi ve Bitirme Projesi
### *İstatistik · Kademe 04 Ders ve Uygulama Modülü*

> *“Matematik, doğanın yazıldığı evrensel dildir; kesinlik onun grameridir.” — **Galileo Galilei***

Bu modül, **İstatistik** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

İstatistikte araştırma metodolojisi ve bitirme projesi, belirsizlik altında çıkarım yapma ilkelerini (nokta tahmini, aralık tahmini, hipotez testi ve model teşhisi) sağlam olasılık kuramıyla temellendirir. Bir veri seti üzerine regresyon veya sınıflama modeli kurmadan önce örnekleme tasarımının, bağımsızlık varsayımının ve aykırı gözlemlerin analiz üzerindeki etkisinin açıkça ortaya konulması gerekir.

Metodolojik kalite, yalnız bir yazılım paketinden çıktıyı aktarmaktan değil; tahmin edicinin standart hatasını, güven aralığının kapsama yorumunu ve hata payını küçültmenin örneklem maliyetini açıklayabilmektir. Açık kaynak kod, sabit rastgelelik tohumu (seed) ve varsayım ihlali duyarlılık testleri bitirme projesinin tekrarlanabilirlik standardını oluşturur.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Oran İçin %95 Güven Aralığı ve Hata Marjını Yarıya İndirme Maliyeti

Basit rastgele örnekleme ile seçilen $n = 400$ kişilik tüketici anketinde dijital bankacılık kullanım oranı $\hat{p} = 0{,}60$ bulunuyor. Araştırmacı $\%95$ güven düzeyinde ($Z = 1{,}96$) aralık tahmini oluşturuyor ve hata marjını yarıya düşürmenin maliyetini hesaplıyor.

1. Standart hata ve hata marjı ($E$):

$$\mathrm{SE} = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} = \sqrt{\frac{0{,}60 \times 0{,}40}{400}} = \sqrt{0{,}0006} \approx 0{,}02449$$

$$E = 1{,}96 \times 0{,}02449 = 0{,}0480\ (\%4{,}8)$$

2. $\%95$ güven aralığı: $0{,}60 \pm 0{,}048 \implies [0{,}552;\ 0{,}648]$.
3. Hata marjını $E' = 0{,}024$ düzeyine (yarısına) indirmek için gereken örneklem: $E \propto 1/\sqrt{n}$ olduğundan örneklem $2^2 = 4$ katına çıkarılmalıdır ($n' = 4 \times 400 = 1{,}600$). Bu karekök yasası, bitirme projelerinde hassasiyet kazancının azalan marjinal getiriyle geldiğini net biçimde gösterir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Parametre %95 Olasılıkla Aralıktadır:** Klasik (frekansçı) yorumda gerçek oran sabittir; $\%95$ güven, aynı yöntemle tekrarlı örneklemlerin $\%95$'inin gerçek parametreyi kapsayacağı anlamına gelir.
2. **Örneklemi İkiye Katlamak Hatayı Yarılar:** Standart hata $1/\sqrt{n}$ ile azaldığı için hata marjını yarıya indirmek örneklemi dört katına çıkarmayı gerektirir.
3. **Büyük Örneklem Yanlılığı Yok Eder:** Seçim yanlılığı taşıyan dev bir anket, çok dar bir güven aralığıyla yanlış merkezi değeri aşırı özgüvenle raporlar.

---

## 7. Öz Değerlendirme Soruları

1. Oran tahmini $\hat{p} = 0{,}50$ olsaydı aynı $n = 400$'de $\%95$ hata marjı neden en büyük değerine ulaşırdı?
   *İpucu: $p(1-p)$ çarpımı $p = 0{,}50$'de maksimum ($0{,}25$) olur ve en muhafazakâr marj $\pm 0{,}049$ bulunur.*
2. Kümeli (cluster) örnekleme yapıldığında basit rastgele örnekleme formülünü kullanmak güven aralığını nasıl bozar?
   *İpucu: Kümeler içi korelasyon nedeniyle gerçek varyans daha büyüktür; aralık yapay olarak fazla dar hesaplanır.*
3. Nokta tahmini yerine güven aralığı raporlamak karar vericiye hangi ek bilgiyi sağlar?
   *İpucu: Tahmin belirsizliğinin genişliğini ve sıfır/eşik değerin olası aralık içinde kalıp kalmadığını doğrudan gösterir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **G. Strang** — *Introduction to Linear Algebra*: Doğrusal cebirin sezgisel ve uygulamalı kanonu.
- **W. Rudin** — *Principles of Mathematical Analysis*: Kesin analiz ve ispat disiplini.
- **G. Casella & R. L. Berger** — *Statistical Inference*: Matematiksel istatistik temel eseri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
