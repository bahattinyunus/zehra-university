[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Perfüzyon Teknikleri: Temel Aksiyomlar ve Kuramsal Giriş
### *Perfüzyon Teknikleri · Kademe 01 Ders ve Uygulama Modülü*

> *“Klinik fizyolojide denge, bir organın değil bütün dolaşım ağının basınç, akım ve oksijenasyon uyumunda saklıdır.” — **John H. Gibbon Jr.***

Bu modül, **Perfüzyon Teknikleri** disiplinini ayakta tutan temel aksiyomları, kardiyopulmoner dolaşımın fiziksel yasalarını ve ekstrakorporeal yaşam desteğinin biçimsel ilkelerini tanıtmaktadır. Açık kalp cerrahisi sırasında kalbin ve akciğerlerin geçici olarak devre dışı bırakıldığı kardiyopulmoner baypas (KPB) uygulaması, insan fizyolojisinin mekanik, termodinamik ve biyokimyasal sınırlarının eşzamanlı olarak yönetildiği en hassas klinik mühendislik alanlarından biridir. Bu nedenle Kademe 02–04 arasındaki tüm ileri dersler, pompa teknolojileri, miyokard koruma stratejileri ve ekstrakorporeal membran oksijenasyonu (ECMO) uygulamaları bu ilk dersin aksiyomatik zemini üzerine inşa edilir.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Perfüzyon biliminin epistemolojik temeli, canlı organizmanın kesintisiz oksijen ve besin taşıma zorunluluğunun yapay bir devre tarafından ödünç alınması fikrine dayanır. Perfüzyon teknikeri yalnızca bir makine operatörü değildir; hastanın vücut yüzey alanı, metabolik hızı, hemoglobin düzeyi, hipotermi derecesi ve vasküler direnci arasındaki dinamik dengeyi gerçek zamanlı yorumlayan bir klinik fizyoloji uygulayıcısıdır. Bu sorumluluk üç temel çekirdek ilkeyle çerçevelenir.

İlk ilke **fizyolojik homeostazın ve yeterli doku perfüzyonunun korunmasıdır**. Doğal dolaşımda sol ventrikülün sağladığı pulsatil akım ve akciğer kapiller yatağında gerçekleşen gaz değişimi, ekstrakorporeal devrede oksijenatör membranı, kan pompası ve ısı değiştirici üzerinden sürdürülür. Amaç yalnızca belirli bir pompa devrine ulaşmak değil, arteriyel ortalama basıncı otoregülasyon sınırları içinde tutarken tüm organ sistemlerine yeterli oksijen sunumunu ($DO_2$) ulaştırmak ve mikrodolaşımda laktat birikimine yol açan hipoksiyi önlemektir.

İkinci ilke **hemodinamik güvenlik, sterilite ve antikoagülasyon disiplinidir**. Kanın biyolojik olmayan sentetik yüzeylerle (PVC tüp setleri, polipropilen/polimetilpenten fiberler, rezervuar duvarları) teması; pıhtılaşma kaskadını, kompleman aktivasyonunu ve sistemik inflamatuvar yanıtı tetikler. Bu yüzden heparinle yeterli antikoagülasyonun aktive edilmiş pıhtılaşma süresi (ACT) üzerinden doğrulanması, devrenin havadan tamamen arındırılması (de-airing), hava embolisi detektörlerinin aktif tutulması ve kapalı aseptik tekniklerin ödünsüz uygulanması yaşamsal önem taşır.

Üçüncü ilke **protokol sadakati ve disiplinlerarası ekip eşgüdümüdür**. Ameliyathanede cerrah, anestezist ve perfüzyonist arasındaki iletişim kapalı döngü (closed-loop) ilkesiyle yürütülmelidir. Çift kimlik teyidi, vücut ağırlığı-boy doğrulaması, kan grubu uygunluğu ve ısıtma-soğutma gradyanlarının kayıt altına alınması, sıradan bir bürokratik işlem değil; sıfır hata kültürünün doğrudan klinik güvencesidir.

<!-- uaos:gorsel -->
![Kalp ve damar cerrahisi](../../../assets/lessons/cardiac_surgery.webp)

> **🔎 Kavram Odağı · Kalp ve damar cerrahisi** — Kalp ve damar cerrahisi, kalp cerrahları tarafından gerçekleştirilen kalp veya dört büyük damar üzerinde yapılan cerrahi operasyonlardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kalp_ve_damar_cerrahisi)
>
> *Görsel: Wikimedia Commons · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Coronary_artery_bypass_surgery_Image_657B-PH.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Perfüzyon pratiği, akışkanlar mekaniği, solunum fizyolojisi ve klinik farmakolojinin birleştiği nicel bağıntılarla yönetilir. Her bir formül yalnızca aritmetik bir hesaplama aracı değil, ameliyathanedeki kriz anlarında güvenli karar alma sınırlarını çizen bir aksiyomdur.

### 2.1. Kan Akım Hızı ve Kardiyak İndeks Bağıntısı

Kardiyopulmoner baypasta pompa debisi ($Q$), hastanın vücut yüzey alanı ($\text{BSA}$, $\text{m}^2$) ve hedeflenen kardiyak indeks ($\text{CI}$, $\text{L}\cdot\text{dk}^{-1}\cdot\text{m}^{-2}$) çarpımıyla belirlenir. Normotermide ($\approx 36\text{–}37\,^\circ\text{C}$) erişkinler için standart hedef kardiyak indeks genellikle $2{,}2\text{–}2{,}5\;\text{L}\cdot\text{dk}^{-1}\cdot\text{m}^{-2}$ aralığındadır:

$$Q = \text{BSA} \times \text{CI}$$

Hipotermi uygulandığında dokuların metabolik oksijen tüketimi ($VO_2$) Van ’t Hoff yasasına uygun biçimde yaklaşık her $10\,^\circ\text{C}$ düşüşte yarıya iner ($Q_{10} \approx 2{,}0\text{–}2{,}3$). Bu fizyolojik azalma, cerrahi alanın kansızlaştırılması gerektiğinde güvenli düşük akım periyotlarına olanak tanır; ancak yeniden ısınma fazında oksijen borcu birikmemesi için debi kademeli olarak artırılmalıdır.

### 2.2. Oksijen Sunumu ($DO_2$) ve Hemodilüsyon Dengesi

Bir hastanın dokularına birim zamanda ulaştırılan oksijen miktarı ($DO_2$, $\text{mL O}_2\cdot\text{dk}^{-1}$), pompa debisi ile arteriyel oksijen içeriğinin ($C_aO_2$) çarpımıdır. Oksijenin yaklaşık $\%98$'i hemoglobine bağlı taşındığından, prime solüsyonu nedeniyle oluşan hemodilüsyon doğrudan oksijen taşıma kapasitesini sınırlar:

$$DO_2 = Q \times \left(1{,}34 \times \text{Hb} \times S_aO_2 + 0{,}0031 \times P_aO_2\right) \times 10$$

Burada $Q$ kan akım hızını ($\text{L/dk}$), $\text{Hb}$ hemoglobin konsantrasyonunu ($\text{g/dL}$), $S_aO_2$ kesirli oksijen satürasyonunu ($0\text{–}1$), $P_aO_2$ ise çözünmüş oksijen kısmi basıncını ($\text{mmHg}$) ifade eder. Klinik literatürde kritik indeks eşiği $DO_{2i} \ge 270\text{–}280\;\text{mL}\cdot\text{dk}^{-1}\cdot\text{m}^{-2}$ olarak kabul edilir; bu eşiğin altına düşülmesi akut böbrek hasarı riskini anlamlı ölçüde yükseltir.

### 2.3. Hemodilüsyon Sonrası Tahmini Hematokrit ve Direnç Yasası

Prime hacmi ($V_{\text{prime}}$) ile hastanın tahminî kan hacminin ($V_{\text{kan}}$) karışımından doğan denge hematokriti ($\text{Hct}_{\text{KPB}}$) kütle korunumuyla hesaplanır:

$$\text{Hct}_{\text{KPB}} = \frac{V_{\text{kan}} \times \text{Hct}_{\text{baş}}}{V_{\text{kan}} + V_{\text{prime}}}$$

Öte yandan kanül ve tüp hatlarındaki basınç düşüşü laminer rejimde Hagen–Poiseuille bağıntısına göre yarıçapın dördüncü kuvvetiyle ters orantılıdır:

$$\Delta P = \frac{8 \mu L Q}{\pi r^4}$$

Dolayısıyla arteriyel kanül çapındaki küçük bir daralma bile hat içi basıncı dramatik biçimde artırarak mekanik hemolize ve yüksek kesme gerilmesine yol açabilir. Ayrıca temel klinik güvenlikte **Beş Doğru Kuralı** (doğru hasta, doğru işlem, doğru doz/parametre, doğru zaman, doğru kayıt) ve **Enfeksiyon Zinciri** (kaynak → bulaş yolu → konak halkalarından en az birinin kesilmesi) tüm ekstrakorporeal hazırlık aşamalarının değişmez ön koşuludur.

| Parametre / Yasa | Matematiksel / Kavramsal İfade | Tipik Klinik Referans | Kritik Sınır / Bozulma Koşulu |
| :--- | :--- | :--- | :--- |
| Pompa Debisi ($Q$) | $\text{BSA} \times \text{CI}$ | $2{,}2\text{–}2{,}5\;\text{L/dk/m}^2$ ($36\,^\circ\text{C}$) | Aşırı hipotermi/hipertermi veya septik vazopleji |
| Oksijen Sunumu ($DO_{2i}$) | $Q_{\text{index}} \times C_aO_2 \times 10$ | $> 280\;\text{mL/dk/m}^2$ | Derin hemodilüsyon ($\text{Hct} < \%22$) ve düşük $Q$ |
| Poiseuille Direnci | $\Delta P \propto L Q / r^4$ | Hat basıncı $< 250\text{–}300\;\text{mmHg}$ | Türbülans, kanül kıvrılması veya pıhtı oluşumu |
| Antikoagülasyon (ACT) | Pıhtılaşma süresi doğrulaması | $\ge 480\;\text{sn}$ (KPB öncesi) | Heparin direnci, antitrombin-III eksikliği |
| Isıtma-Soğutma Gradyanı | $\Delta T = |T_{\text{su}} - T_{\text{kan}}|$ | $< 10\,^\circ\text{C}$ (maks. güvenli) | Gaz kabarcığı oluşumu (çözünürlük düşüşü) |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Kardiyopulmoner baypasın kurulumundan sonlandırılmasına kadar uzanan iş akışı, her aşamanın bir sonraki aşamayı doğruladığı doğrusal ve geri beslemeli bir güvenlik zinciridir. Prime aşamasında kristalloid veya kolloid sıvı ile devre yıkanıp havası çıkarılırken tüm basınç dönüştürücüler sıfırlanır ve gaz karıştırıcısı ($F_iO_2$ ve sweep gaz akışı) test edilir.

```mermaid
flowchart LR
    A["Çift Kimlik & BSA / Prime Hesabı"] --> B["Devre Kurulumu, De-airing & Güvenlik Kontrolü"]
    B --> C["Antikoagülasyon & ACT >= 480 sn Teyidi"]
    C --> D["KPB Başlatma & DO2 / Kan Gazı İzlemi"]
    D --> E["Hipotermi / Miyokard Koruma & Yeniden Isıtma"]
    E --> F["KPB'den Ayrılma, Kayıt & Hemostaz"]
    D -->|"Anormal Basınç / DO2 Düşüşü"| G["Kök Neden Kontrolü & Ekibe Bildirim"]
```

---

## 4. Adım Adım Çözümlü Örnek: Erişkin KPB Öncesi Debi, Hematokrit ve $DO_{2i}$ Analizi

**Vaka Tanımı:** Elektif koroner arter baypas greftleme (CABG) operasyonu planlanan bir hastanın $\text{BSA} = 1{,}90\;\text{m}^2$, tahminî kan hacmi $V_{\text{kan}} = 5\,000\;\text{mL}$ ($\text{70 mL/kg}$), başlangıç hematokriti $\text{Hct}_{\text{baş}} = \%39$, hemoglobin düzeyi $\text{Hb}_{\text{baş}} = 13{,}0\;\text{g/dL}$ ve seçilen devrenin prime hacmi $V_{\text{prime}} = 1\,500\;\text{mL}$ olarak ölçülmüştür.

**Adım 1 — Normotermik Pompa Debisinin Hesaplanması:** Hedef kardiyak indeks $\text{CI} = 2{,}4\;\text{L}\cdot\text{dk}^{-1}\cdot\text{m}^{-2}$ seçilirse:
$$Q = 1{,}90 \times 2{,}4 = 4{,}56\;\text{L/dk}$$

**Adım 2 — Prime Sonrası Denge Hematokriti ve Hemoglobin Tahmini:** Kütle korunumundan hareketle:
$$\text{Hct}_{\text{KPB}} = \frac{5\,000 \times 0{,}39}{5\,000 + 1\,500} = \frac{1\,950}{6\,500} = 0{,}30 \; (\%30)$$
Benzer oranla tahmini hemoglobin düzeyi:
$$\text{Hb}_{\text{KPB}} = 13{,}0 \times \frac{5\,000}{6\,500} = 10{,}0\;\text{g/dL}$$

**Adım 3 — Oksijen Sunumu İndeksinin ($DO_{2i}$) Doğrulanması:** KPB sırasında $S_aO_2 = 0{,}99$ ve $P_aO_2 = 200\;\text{mmHg}$ kabul edilirse arteriyel oksijen içeriği:
$$C_aO_2 = (1{,}34 \times 10{,}0 \times 0{,}99) + (0{,}0031 \times 200) = 13{,}27 + 0{,}62 = 13{,}89\;\text{mL O}_2\text{/dL}$$
Birim dönüşümü ($\times 10$, $\text{mL/dL} \to \text{mL/L}$) ile toplam ve indeks oksijen sunumu:
$$DO_2 = 4{,}56 \times 13{,}89 \times 10 = 633{,}4\;\text{mL O}_2\text{/dk}$$
$$DO_{2i} = \frac{633{,}4}{1{,}90} = 333{,}4\;\text{mL O}_2\cdot\text{dk}^{-1}\cdot\text{m}^{-2}$$

**Yorum:** Hesaplanan $DO_{2i} = 333{,}4\;\text{mL}\cdot\text{dk}^{-1}\cdot\text{m}^{-2}$ değeri kritik eşik olan $270\text{–}280$ sınırının belirgin biçimde üzerindedir; dolayısıyla bu hastada normotermide ekstra eritrosit süspansiyonu eklemeden kristalloid prime ile güvenli perfüzyon başlatılabilir. Buna karşılık aynı prime hacmi $\text{Hct}_{\text{baş}} = \%29$ olan küçük yapılı ($V_{\text{kan}} = 3\,500\;\text{mL}$) bir hastada kullanılsaydı denge hematokriti $\%20{,}3$'e düşecek ve retrograd otolog priming (RAP) veya kan prime stratejisi zorunlu hâle gelecekti.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Perfüzyon eğitiminde en sık karşılaşılan yanılgılardan biri, yüksek arteriyel oksijen kısmi basıncının ($P_aO_2 > 350\;\text{mmHg}$) dokulara sınırsız güvenlik sağladığı düşüncesidir. Oysa $C_aO_2$ denklemindeki çözünmüş oksijen katsayısı yalnızca $0{,}0031$ olup $P_aO_2$'nin $100$'den $300\;\text{mmHg}$'ya çıkması toplam oksijen içeriğine ancak $0{,}62\;\text{mL/dL}$ ekler; buna karşılık aşırı hiperoksi serbest oksijen radikali üretimini ve oksidatif doku hasarını artırır.

İkinci kritik yanılgı, normal arteriyel kan basıncını otomatik olarak yeterli organ perfüzyonuyla eşitlemektir. Vazokonstrüktör ilaçlarla yüksek basınç elde edilebilir; ancak pompa debisi düşükse veya vasküler direnç aşırı yükselmişse kapiller yataktaki akım düşer ve venöz oksijen satürasyonu ($S_vO_2$) azalırken laktat yükselmeye başlar. Bu nedenle basınç, debi, $S_vO_2$ ve idrar çıkışı birlikte yorumlanmalıdır. Üçüncü yanılgı ise yeniden ısınma sürecinde su sıcaklığını hızla yükseltmektir; Henry yasasına göre ısınan kanda gazların çözünürlüğü azaldığından $10\,^\circ\text{C}$'yi aşan su-kan sıcaklık farkı mikro gaz embolisi ve nörolojik komplikasyon riskini büyütür.

---

## 6. Öz Değerlendirme Soruları

1. Bir hastanın prime sonrası hematokritinin $\%24$'ün altına düşeceği öngörülüyorsa $DO_{2i}$ düzeyini güvenli eşikte tutmak için hangi iki mühendislik/klinik strateji uygulanabilir?  
   *İpucu:* Prime hacmini azaltan yöntemler ile debiyi artırmanın $DO_2$ denklemindeki rolünü karşılaştırın.
2. Arteriyel kanül iç çapının $24\text{ Fr}$ yerine $18\text{ Fr}$ seçilmesi sabit debi altında basınç düşüşünü Poiseuille yasasına göre yaklaşık nasıl etkiler?  
   *İpucu:* $\Delta P$'nin yarıçapın dördüncü kuvvetiyle ters orantılı olduğunu kullanarak oran kurun.
3. KPB sırasında $P_aO_2 = 180\;\text{mmHg}$ ve $S_aO_2 = \%99$ iken $S_vO_2$ değerinin $\%60$'ın altına inmesi neyi gösterir?  
   *İpucu:* Oksijen sunumu ($DO_2$) ile oksijen tüketimi ($VO_2$) arasındaki dengeyi ve anestezi/sıcaklık düzeyini sorgulayın.
4. Isı değiştiricide su ile kan arasındaki sıcaklık farkının $10\,^\circ\text{C}$ ile sınırlandırılmasının fiziksel gerekçesi nedir?  
   *İpucu:* Gazların sıvı içindeki çözünürlüğünün sıcaklıkla değişimini (Henry yasası) hatırlayın.
5. Hagen–Poiseuille denklemi gerçek pulsatil veya yüksek hızlı kanül akışında hangi varsayımları nedeniyle yaklaşık sonuç verir?  
   *İpucu:* Newtonian akışkan, rijit boru ve laminer akış kabullerini kanın viskozite davranışıyla kıyaslayın.

---

## Kaynakça

1. Gravlee, G. P., Davis, R. F., Hammon, J., & Kussman, B. (2016). *Cardiopulmonary Bypass and Mechanical Support: Principles and Practice* (4th ed.). Wolters Kluwer.
2. Hall, J. E., & Hall, M. E. (2021). *Guyton and Hall Textbook of Medical Physiology* (14th ed.). Elsevier.
3. Hensley, F. A., Martin, D. E., & Gravlee, G. P. (2013). *A Practical Approach to Cardiac Anesthesia* (5th ed.). Lippincott Williams & Wilkins.
4. Türk Kalp ve Damar Cerrahisi Derneği / Perfüzyonistler Derneği. *Ekstrakorporeal Dolaşım Uygulama Kılavuzları ve Kalite Standartları*.
5. T.C. Sağlık Bakanlığı. *Sağlıkta Kalite Standartları (SKS) — Ameliyathane ve Yoğun Bakım Hizmetleri*.
