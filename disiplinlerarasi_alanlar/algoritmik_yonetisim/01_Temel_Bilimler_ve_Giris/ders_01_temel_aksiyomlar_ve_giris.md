[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Algoritmik Yönetişim: Temel Aksiyomlar ve Kuramsal Giriş
### *Algoritmik Yönetişim · Kademe 01 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Algoritmik Yönetişim** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler, düzenleyici etki analizleri ve oyun-teorik vaka atölyeleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Hukuk kurallarının kodlaştırılmasına ilişkin düşünsel kökler, Leibniz'in biçimsel akıl yürütme tasarısına ve 20. yüzyıl ortasındaki sibernetik yönetişim tartışmalarına kadar uzanır. Modern anlamda **algoritmik yönetişim** (veya literatürdeki karşılığıyla *algokrasi*), kamu otoritelerinin, düzenleyici kurumların ve büyük ölçekli dijital platformların kural koyma, denetleme, kaynak tahsis etme ve yaptırım uygulama süreçlerini veri odaklı algoritmik sistemlere ve otomatikleştirilmiş karar mimarilerine devretmesini veya bu sistemlerle desteklemesini inceler.

Lawrence Lessig'in *“Kod yasadır” (Code is law)* önermesi, dijital mimarinin yalnızca teknik bir altyapı olmadığını, normatif sonuçlar üreten bir davranış düzenleme aracı olduğunu ortaya koymuştur. Buna karşılık, klasik bürokrasilerde karar alma süreci genel ve yoruma açık normlar üzerinden insan yargısıyla yürütülürken, algoritmik yönetişimde bu yargılar nesnel veri şemalarına, olasılıksal risk skorlarına ve optimizasyon amaç fonksiyonlarına dönüştürülür. Bu dönüşüm hız, ölçek ve tutarlılık sağlarken; açıklanabilirlik açığı, veri kaynaklı yapısal önyargı, demokratik meşruiyet erozyonu ve hesap verebilirlik boşluğu gibi ağır anayasal gerilimleri de beraberinde getirir.

---

## 1. Epistemik Çekirdek İlkeler

- **Normatif Çerçeve ve Hukuk Devleti:** Algoritmik karar sistemlerini pozitif hukuk normları, anayasal ilkeler (eşitlik, ölçülülük, gerekçeli karar hakkı) ve uluslararası insan hakları sözleşmeleri ışığında temellendirmek.
- **Çok Aktörlü Güç ve Teşvik Analizi:** Devlet, düzenleyici kurum, teknoloji tedarikçisi, yurttaş ve uluslararası aktörlerin çıkar, bilgi asimetrisi ve stratejik etkileşimlerini gerçekçi biçimde okumak.
- **Ölçüm ve Amaç Fonksiyonu Eleştirisi:** Her algoritmanın belirli bir değer tercihini matematiksel bir hedefe kodladığını kabul etmek; vekil değişkenler (*proxy variables*) ile gerçek toplumsal refah arasındaki sapmayı görünür kılmak.
- **Kaynak Doğrulama ve Nesnellik:** Birincil metinleri (mevzuat, yüksek mahkeme kararı, teknik denetim raporu, model kartı) ikincil yorum ve pazarlama iddialarından titizlikle ayırmak.
- **Anlamlı İnsan Denetimi (Human-in-the-Loop):** Temel hakları etkileyen nihai kararlarda insan karar vericinin algoritmik çıktıyı reddetme yetkisine, yeterli zamana ve teknik okuryazarlığa sahip olmasını şart koşmak.

<!-- uaos:gorsel -->
![Algokrasi](../../../assets/lessons/government_by_algorithm.webp)

> **🔎 Kavram Odağı · Algokrasi** — Algokrasi (Algoritma ile yönetim), özellikle yapay zeka ve blok zinciri gibi teknolojiler başta olmak üzere, bilgisayar algoritmalarının yasal düzenlemelerde, kanun yapımında ve genellikle ulaşım veya tapu kaydı gibi günlük yaşamın herhangi bir yerinde kullanıldığı alternatif bir hükûmet veya sosyal düzen biçimidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Algokrasi)
>
> *Görsel: Geysirhead · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:AlgorithmicGovernance.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Nash Dengesi İlkesi
Çok aktörlü bir düzenleyici ortamda (örneğin kamu kurumu ile platform işletmecisi veya iki devlet arasında) hiçbir aktörün tek taraflı strateji değişikliğiyle faydasını artıramadığı denge profili Nash dengesidir:

$$u_i(s_i^*, s_{-i}^*) \ge u_i(s_i, s_{-i}^*) \quad \forall i \in \{1,\dots,n\},\ \forall s_i \in S_i$$

Algoritmik yönetişimde aktörlerin kurallara uyumu yalnızca hukuki metinle değil, denetim olasılığı ($p$) ve yaptırım şiddeti ($F$) tarafından şekillenen beklenen fayda dengesiyle belirlenir.

### İmkânsızlık Teoremleri ve Algoritmik Adalet Metrikleri
Algoritmik sınıflandırmada sık kullanılan üç temel adalet ölçütü gruplar ($g \in \{A, B\}$) arasında tanımlanır:
- **Demografik Parite (Demographic Parity):** $P(\hat{Y}=1 \mid G=A) = P(\hat{Y}=1 \mid G=B)$
- **Eşitlenmiş Fırsat (Equal Opportunity):** $P(\hat{Y}=1 \mid Y=1, G=A) = P(\hat{Y}=1 \mid Y=1, G=B)$
- **Kalibrasyon / Öngörücü Parite:** $P(Y=1 \mid \hat{Y}=1, G=A) = P(Y=1 \mid \hat{Y}=1, G=B)$

Chouldechova ve Kleinberg-Mullainathan-Raghavan teoremlerine göre, iki grup arasında temel oranlar ($P(Y=1\mid G=A) \ne P(Y=1\mid G=B)$) farklı olduğunda ve sınıflandırıcı mükemmel değilse, yanlış pozitif oranı, yanlış negatif oranı ve pozitif öngörü değeri eşzamanlı olarak eşitlenemez. Bu nedenle “tamamen tarafsız algoritma” teknik bir yanılgıdır; hangi hata türünün önceliklendirileceği **normatif ve siyasal bir tercihtir**.

### Güvenlik İkilemi ve Dijital Egemenlik
Bir aktörün gözetim, siber savunma veya otomatik yaptırım kapasitesini artırması, diğer aktörlerde tehdit algısı ve karşı-otomatizasyon yaratarak sistemik tırmanma doğurabilir.

### Hukuki Kesinlik, Gerekçelilik ve Öngörülebilirlik
Hukuk devleti ilkesi uyarınca kurallar açık, genel, erişilebilir, öngörülebilir ve geriye yürümez olmalıdır. Kara kutu (açıklanamaz) bir skorla yurttaşın sosyal yardımdan dışlanması veya kredi/vize reddi alması bu ilkeyi doğrudan zedeler.

| Yönetişim Boyutu | Klasik Bürokratik Model | Algoritmik Yönetişim Modeli | Temel Risk / Gerilim |
| :--- | :--- | :--- | :--- |
| **Kural Kaynağı** | Yazılı kanun, yönetmelik, içtihat | Veri seti, eğitim etiketi, kod ve ağırlıklar | Demokratik denetim dışılık |
| **Karar Gerekçesi** | Metinsel, hukuki yorum ve emsal | Olasılıksal skor, özellik ağırlıkları | Açıklanabilirlik ve itiraz güçlüğü |
| **Ölçek ve Hız** | Sınırlı insan kapasitesi, yavaş | Milyonlarca işlemde milisaniye hızında | Toplu ve sistematik hata yayılımı |
| **Güncelleme** | Yasama/idari süreç, açık müzakere | Model yeniden eğitimi, A/B testi | Sessiz norm kayması (*drift*) |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Stratejik / Hukuki Soru"] --> B["Birincil Mevzuat & Kaynak"]
    B --> C["Hipotez & Aktör Analizi (ACH)"]
    C --> D["Senaryo & Risk Değerlendirmesi"]
    D --> E["Politika / Hukuki Görüş"]
    E -->|"Geri Bildirim & Uygulama"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Vaka Atölyesi

**Vaka:** Bir belediye, sosyal yardım başvurularını önceliklendirmek için algoritmik bir risk skoru modeli devreye alacaktır. Toplam 1.000 başvuruluk pilot doğrulama verisi iki bölgeye (Grup A ve Grup B) ayrıldığında aşağıdaki karışıklık matrisi elde edilmiştir:

- **Grup A (500 kişi):** Gerçekten ihtiyaç sahibi ($Y=1$) = 200 kişi. Modelin doğru tespit ettiği (TP) = 160, kaçırdığı (FN) = 40. İhtiyaç sahibi olmayan ($Y=0$) = 300 kişi. Modelin yanlışlıkla yardım önerdiği (FP) = 60, doğru reddettiği (TN) = 240.
- **Grup B (500 kişi):** Gerçekten ihtiyaç sahibi ($Y=1$) = 100 kişi. TP = 80, FN = 20. İhtiyaç sahibi olmayan ($Y=0$) = 400 kişi. FP = 80, TN = 320.

**Adım 1 — Grup Bazında Temel Oran ve Hata Metriklerinin Hesabı:**
- **Temel oranlar:** Grup A için $P(Y=1) = 200/500 = 0.40$; Grup B için $P(Y=1) = 100/500 = 0.20$.
- **Doğru Pozitif Oranı (TPR / Fırsat Eşitliği):**
  - $\text{TPR}_A = 160/200 = 0.80$
  - $\text{TPR}_B = 80/100 = 0.80$ (Eşitlenmiş fırsat sağlanmıştır.)
- **Yanlış Pozitif Oranı (FPR):**
  - $\text{FPR}_A = 60/300 = 0.20$
  - $\text{FPR}_B = 80/400 = 0.20$ (Hata oranları eşittir.)

**Adım 2 — Pozitif Öngörü Değeri (PPV / Kalibrasyon) Kontrolü:**
- Grup A için $\text{PPV}_A = \frac{\text{TP}_A}{\text{TP}_A + \text{FP}_A} = \frac{160}{160+60} = \frac{160}{220} \approx 0.727$ (%72.7)
- Grup B için $\text{PPV}_B = \frac{\text{TP}_B}{\text{TP}_B + \text{FP}_B} = \frac{80}{80+80} = \frac{80}{160} = 0.500$ (%50.0)

**Adım 3 — Yönetişim Yorumu ve Politika Önerisi:**
Görüldüğü üzere model her iki grupta da hem TPR (%80) hem FPR (%20) eşitliğini sağlarken, **pozitif öngörü değerinde (PPV) 22.7 puanlık bir fark** üretmektedir. Sosyal yardım bağlamında temel hak kaybı riski yanlış negatifte (gerçekten ihtiyaç sahibinin yardım alamaması, FN) yoğunlaştığından, belediyenin salt kalibrasyona değil TPR ve insan incelemesine (itiraz kanalı + saha sosyal çalışmacısı doğrulaması) ağırlık vermesi ölçülülük ilkesiyle daha uyumludur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Algoritmalar İnsandan Daha Tarafsızdır” Yanılgısı:** Algoritmalar tarihsel verideki yapısal eşitsizlikleri ve insan karar vericilerin geçmiş önyargılarını yüksek ölçekte öğrenip yeniden üretir; yalnızca bu önyargıyı matematiksel görünümle gizler.
2. **Şeffaflık = Kaynak Kodunu Yayınlamak Yanılgısı:** Bir yapay zeka sisteminin kaynak kodunun açık olması tek başına denetlenebilirlik sağlamaz. Eğitim verisi dağılımı, özellik seçimi, karar eşiği ve model performansının alt gruplara göre kırılımı olmadan anlamlı hesap verebilirlik kurulamaz.
3. **Otomasyon Önyargısı (Automation Bias):** “İnsan döngüde” şartı kâğıt üzerinde konulsa bile, aşırı iş yükü altındaki memurlar sistem çıktısını sorgulamadan onaylama eğilimindedir. Etkin denetim; bağımsız itiraz süresi, gerekçe gösterimi ve geri bildirim ölçütleri gerektirir.
4. **Goodhart Yasası’nın İhmal Edilmesi:** Bir metrik (örneğin vaka kapatma süresi veya risk skoru) doğrudan hedef haline getirildiğinde, aktörler gerçek kamu yararı yerine o metriği manipüle etmeye başlar ve sistem iyi bir ölçüt olmaktan çıkar.

---

## 6. Öz Değerlendirme Soruları

1. Chouldechova teoremine göre temel oranların farklı olduğu iki grupta hangi koşullarda kalibrasyon ve hata oranı eşitliği aynı anda sağlanabilir?
   *İpucu: Mükemmel sınıflandırıcı ($\text{FPR}=\text{FNR}=0$) sınır durumunu düşününüz.*
2. Kamu kurumlarında yüksek riskli otomatik karar sistemleri için “anlamlı açıklama” ile “algoritmik kaynak kodu ifşası” arasındaki fark nedir?
   *İpucu: Karşı-olgusal açıklamaların (counterfactual explanation) yurttaş itirazı açısından işlevini inceleyiniz.*
3. Bir düzenleyici kurum platform denetiminde yaptırım cezalarını artırdığında Nash dengesi hangi koşullarda uyum yönüne kayar?
   *İpucu: Beklenen ceza ($p \cdot F$) ile kural ihlalinden elde edilen ek kârı karşılaştırınız.*
4. Bir belediyenin kentsel hizmet tahsisinde yalnızca geçmiş şikâyet verisini eğitim verisi olarak kullanması hangi yapısal yanlılığı doğurur?
   *İpucu: Dijital erişim ve kuruma güven farklarından kaynaklanan temsil yanlılığını düşününüz.*
5. Goodhart yasasına verilebilecek kamu yönetimi kaynaklı bir örnek yazınız ve bunu önleyecek ikili metrik tasarımı öneriniz.
   *İpucu: Hız/miktar metriğini kalite/yeniden başvuru metriğiyle dengelemeyi deneyiniz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Algoritmik Yönetişim* için en az 12 temel kavramı (algokrasi, Nash dengesi, kalibrasyon, fırsat eşitliği, Goodhart yasası, otomasyon önyargısı, vekil değişken, insan denetimi vb.) ilişkisel oklarla görselleştirin.
2. **Normatif Çözümleme:** Yukarıdaki sosyal yardım vakasında, karar eşiği değiştirildiğinde TP/FP/FN değerlerinin nasıl etkileneceğini ve anayasal ölçülülük ilkesiyle ilişkisini açıklayın.
3. **ACH Uygulaması:** Bir kamu kurumunun otomatik yüz tanıma veya risk skorlama sistemi kullanıp kullanmaması gerektiğine dair üç rakip hipotez oluşturup kanıt ağırlıklarını tablolayın.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinin ilgili bölümünü okuyup 300 kelimelik yapılandırılmış özet hazırlayın.

---

## Kaynakça

- **K. N. Waltz** — *Theory of International Politics*, Addison-Wesley.
- **M. Shaw** — *International Law*, Cambridge University Press.
- **R. J. Heuer Jr.** — *Psychology of Intelligence Analysis*, Center for the Study of Intelligence.
- **C. von Clausewitz** — *On War (Savaş Üzerine)*, Princeton University Press.
- **L. Lessig** — *Code: Version 2.0*, Basic Books.
- **S. Barocas, M. Hardt & A. Narayanan** — *Fairness and Machine Learning: Limitations and Opportunities*, MIT Press.
- **A. Chouldechova** — *Fair Prediction with Disparate Impact: A Study of Bias in Recidivism Prediction Instruments*, Big Data (2017).
