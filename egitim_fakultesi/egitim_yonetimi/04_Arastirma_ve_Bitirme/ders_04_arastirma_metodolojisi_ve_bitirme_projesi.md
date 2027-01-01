[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Eğitim Yönetimi: Araştırma Metodolojisi ve Bitirme Projesi
### *Eğitim Yönetimi · Kademe 04 Ders ve Uygulama Modülü*

> *“Eğitim, bilgi aktarmaktan ibaret değil; öğrenenin düşünme kapasitesini özgürleştirmektir.” — **John Dewey***

Bu modül, **Eğitim Yönetimi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Eğitim yönetimi araştırmalarında örgütsel kültür, okul liderliği ve öğretmen iş doyumu gibi değişkenler, doğası gereği iç içe geçmiş (hiyerarşik) yapılarda ortaya çıkar: öğrenciler sınıflara, sınıflar okullara, okullar ise ilçe ve il yönetimlerine gömülüdür. Bu nedenle bitirme projelerinde klasik tek düzeyli regresyon veya ANOVA kullanımı, grup içi bağımlılığı ihmal ederek standart hataları yapay biçimde küçültebilir.

Yöntemsel kalite, önce okul düzeyindeki kümeleşme oranının Sınıf İçi Korelasyon Katsayısı (ICC) ile ölçülmesini, ardından gerekiyorsa Çok Düzeyli Modelleme (HLM) veya sağlam (robust) küme standart hatalarının kullanılmasını gerektirir. Ayrıca algıya dayalı ölçeklerde ortak yöntem yanlılığı riskini azaltmak için öğretmen anketlerinin okul başarı veya devamsızlık gibi nesnel kurumsal göstergelerle birleştirilmesi önerilir.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Eylem Araştırması** | Sınıf içi sorunu çözmeye yönelik planla-uygula-gözlemle-yansıt döngüsü. |
| **Ön Test–Son Test Desenleri** | Öğretim müdahalesinin etki büyüklüğünün (Cohen's $d$) ölçümü. |
| **Ders Gözlemi ve İçerik Analizi** | Yapılandırılmış gözlem formlarıyla öğretim niteliğinin incelenmesi. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Üretken yapay zekanın akademik dürüstlük ve üst düzey düşünme ile sağlıklı bütünleştirilmesi**
2. **Bireyselleştirilmiş öğrenme teknolojilerinin eşitlikçi ve erişilebilir kılınması**
3. **Öğretmen tükenmişliğini azaltan etkili destek ve mesleki gelişim modelleri**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Okul İklimi Araştırmasında Çok Düzeyli ICC ve Etkin Örneklem Hesabı

Bir eğitim yönetimi tezinde $20$ okulun her birinden $25$ öğretmen olmak üzere toplam $n = 500$ öğretmenden liderlik algısı verisi toplanmıştır. Kurulan boş (null) çok düzeyli modelde okullar arası varyans $\tau_{00} = 0{,}18$ ve okul içi varyans $\sigma^2 = 0{,}72$ bulunmuştur. Sınıf İçi Korelasyon Katsayısı:

$$\text{ICC} = \frac{\tau_{00}}{\tau_{00} + \sigma^2} = \frac{0{,}18}{0{,}18 + 0{,}72} = 0{,}20$$

Bu değer toplam varyansın $\%20$'sinin okul düzeyinden kaynaklandığını gösterir. Küme büyüklüğü $m = 25$ için tasarım etkisi ve etkin örneklem büyüklüğü:

$$\text{DEFF} = 1 + (m - 1)\cdot\text{ICC} = 1 + (24)(0{,}20) = 5{,}8 \implies n_{\text{eff}} = \frac{500}{5{,}8} \approx 86{,}2$$

Öğretmenler bağımsızmış gibi klasik OLS veya $t$-testi çalıştırıldığında gerçekte yaklaşık $86$ bağımsız gözleme eşdeğer olan bilgi $500$ gibi işlenir ve Tip I hata (sahte anlamlılık) oranı ciddi ölçüde şişer.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Okul düzeyindeki ortalama puanla bireysel düzeydeki korelasyonu eşdeğer yorumlamak:** Toplu okul ortalamasından bireysel öğretmen davranışına çıkarım yapmak ekolojik yanılgıdır (ecological fallacy); düzeyler arası ilişkiler ayrı modellenmelidir.
2. **Yüksek Cronbach $\alpha$ değerini ($>0{,}90$) ölçeğin tek boyutlu ve geçerli olduğuna kanıt saymak:** Çok yüksek $\alpha$ birbirini tekrar eden maddelerden kaynaklanabilir; yapı geçerliliği için doğrulayıcı faktör analizi (DFA) raporlanmalıdır.
3. **Kesitsel bir anketle okul müdürü liderliğinin öğretmen tükenmişliğini 'azalttığını' iddia etmek:** Tek zamanlı ölçümde ters nedensellik olasıdır; tükenmiş öğretmen kadrosu da müdürün liderlik algısını olumsuz etkileyebilir.

---

## 7. Öz Değerlendirme Soruları

1. Eğer aynı $500$ öğretmen $20$ okul yerine $50$ okuldan $10$'ar kişi seçilerek toplansaydı ($\text{ICC} = 0{,}20$), yeni $\text{DEFF}$ ve $n_{\text{eff}}$ ne olurdu?
   *İpucu: $\text{DEFF} = 1 + 9(0{,}20) = 2{,}8$ ve $n_{\text{eff}} = 500/2{,}8 \approx 178{,}6$ olup istatistiksel güç iki katından fazla artar.*
2. Okul müdürü ve öğretmen algısını aynı ankette toplarken oluşan 'ortak yöntem yanlılığı' nasıl azaltılabilir?
   *İpucu: Veri kaynaklarını ayırın (ör. liderliği öğretmenlere, akademik başarıyı e-Okul verisine bağlayın) ve ölçüm zamanlarını bölüştürün.*
3. $\text{ICC} < 0{,}05$ çıktığında yöntem bölümünde nasıl bir karar gerekçesi yazarsınız?
   *İpucu: Okullar arası varyansın çok düşük olduğunu raporlayıp yine de küme düzeltmeli standart hata veya basit modelin yeterliliğini kanıtlayabilirsiniz.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **J. Biggs & C. Tang** — *Teaching for Quality Learning at University*: Yapıcı hizalama standardı.
- **R. E. Slavin** — *Educational Psychology*: Gelişim, öğrenme ve sınıf uygulaması.
- **G. Wiggins & J. McTighe** — *Understanding by Design*: Geri yönlü öğretim tasarımı.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
