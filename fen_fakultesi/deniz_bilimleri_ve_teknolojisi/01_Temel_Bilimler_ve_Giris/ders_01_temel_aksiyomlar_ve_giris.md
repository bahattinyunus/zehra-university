[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Deniz Bilimleri ve Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Deniz Bilimleri ve Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğa yalnızca en sade ve en derin yasalarla konuşur; deney ise tek hakemdir.” — **Richard Feynman***

Bu modül, **Deniz Bilimleri ve Teknolojisi** disiplinini ayakta tutan fiziksel, kimyasal, biyolojik ve jeolojik oşinografi aksiyomlarını tanıtır. Kıyı mühendisliği, sualtı akustiği, iklim-okyanus etkileşimi, denizel ekosistem yönetimi ve otonom sualtı araçları (**ROV/AUV**) üzerine kurulu Kademe 02–04 dersleri bu nicel temel üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

- **Gözlem, Hipotez ve Yanlışlanabilirlik:** Okyanus sistemleri doğrudan kontrol edilebilir laboratuvar ölçeğinden çok büyük olduğundan; araştırma gemisi gözlemleri (**CTD** profilleri), şamandıra ağları (*Argo floats*), uydu uzaktan algılaması ve sayısal sirkülasyon modelleri birlikte sınanır.
- **Ölçekler Arası Bağlantı:** Moleküler su dipolü ve hidrojen bağlarının olağanüstü yüksek ısı sığası; termoklin tabakalaşmasını, küresel termohalin dolaşımı (*conveyor belt*), muson/iklim düzenini ve mercan resiflerinin biyojeokimyasal sağlığını belirler.
- **Ölçüm Belirsizliği ve Hata Yayılımı:** Tuzluluk (`PSU`), sıcaklık, basınç ve akustik derinlik ölçümlerinde sensör sürüklenmesi (*drift*), termal tabakalaşma ve ses hızı profili kaynaklı hatalar **kalibrasyon eğrileri** ve anlamlı basamak disipliniyle raporlanır.
- **Çok Disiplinli Bütünlük:** Deniz bilimleri dört kenetlenmiş sütundan oluşur: **Fiziksel**, **Kimyasal**, **Biyolojik** ve **Jeolojik** oşinografi; tek bir süreç (ör. mercan ağarması) ancak bu dört katman birlikte okunduğunda açıklanabilir.

<!-- uaos:gorsel -->
![Mercan resifi](../../../assets/lessons/coral_reef.webp)

> **🔎 Kavram Odağı · Mercan resifi** — Mercan resifleri canlı organizmaların ürettiği aragonit yapılardır. Az miktar besin içeren deniz sularında bulunur. Çoğu resifte, baskın organizmalar kalsiyum karbonattan oluşan bir dış iskelete sahip taş mercanları, kolonyal sölenterlerdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Mercan_resifi)
>
> *Görsel: Richard Ling wikipedia@rling.com · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Blue_Linckia_Starfish.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Enerji, Termodinamik ve Denizel Karbonat Dengesi
Deniz suyunda mineral çökelmesi, çözünmesi ve gaz alışverişinin yönü Gibbs serbest enerjisiyle belirlenir:

$$\Delta G = \Delta H - T\Delta S$$

Mercan resifleri kalsiyum karbonatı (`CaCO₃`, çoğunlukla *aragonit* fazı) olarak biriktirir. Atmosferik $\text{CO}_2$ arttığında deniz suyunun karbonat kimyası kayar:

$$\text{CO}_2 + \text{H}_2\text{O} \rightleftharpoons \text{H}_2\text{CO}_3 \rightleftharpoons \text{H}^+ + \text{HCO}_3^- \rightleftharpoons 2\text{H}^+ + \text{CO}_3^{2-}$$

Artan $\text{H}^+$ derişimi $\text{pH}$'ı düşürür (**okyanus asitlenmesi**) ve mevcut $\text{CO}_3^{2-}$ iyonlarını tüketerek aragonit doygunluk oranını ($\Omega_{\text{arag}}$) azaltır; $\Omega_{\text{arag}} < 1$ olduğunda aragonit dış iskeletlerin çözünmesi termodinamik olarak ($\Delta G < 0$) avantajlı hâle gelir.

### Dalga–Frekans Bağıntısı: Elektromanyetik vs. Akustik Okyanus Keşfi
Deniz ortamındaki en çarpıcı mühendislik gerçeği, **ışık ve radyo dalgalarının suda hızla soğurulması**, buna karşılık **akustik (ses) dalgalarının kilometrelerce yayılabilmesidir**:

$$v = \lambda f, \qquad E = h f$$

- Deniz suyunda ses hızı ortalama $v \approx 1500\ \text{m/s}$'dir (sıcaklık, tuzluluk ve basınç/derinlikle değişir).
- Görünür ışığın derinlikle zayıflaması **Beer–Lambert yasasıyla** ($I(z) = I_0 e^{-k_d z}$) üstel olarak gerçekleşir; bu nedenle GPS/Wi-Fi su altında çalışmaz, oşinografik iletişim ve batimetri **sonar** ile yürütülür.

### Üstel Bozunma ve Denizel Çökelti Yaş Tayini
Deniz tabanından alınan karotlarda (*sediment cores*), organik mercan/foraminifer kalıntılarının yaşlandırılması ($^{14}\text{C}$ veya $^{210}\text{Pb}$) ve ışığın su sütunundaki soğurulması üstel yasa izler:

$$N(t) = N_0 e^{-\lambda t}$$

### Denizel İletişim ve Algılama Teknolojileri Karşılaştırması

| Yöntem | Dalga Türü | Tipik Menzil (Su Altı) | Çözünürlük | Ana Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **Multibeam Sonar** | Akustik (yüksek $f$, 100–400 kHz) | 10–300 m | Çok yüksek (cm–dm) | Sığ kıyı ve resif batimetrisi |
| **Derin Deniz Sonarı** | Akustik (düşük $f$, 12–30 kHz) | 3.000–11.000 m | Orta (m) | Abisal ova ve deniz dağı haritalama |
| **Optik / Kamera / LiDAR** | Elektromanyetik (mavi-yeşil ~532 nm) | 1–50 m (berraklık bağımlı) | Ultra yüksek (mm) | Mercan izleme, arkeolojik batık tarama |
| **Uydu Altimetre / Okyanus Rengi** | Elektromanyetik (yüzey) | Küresel (üst birkaç metre) | km | Deniz seviyesi, klorofil-a ve sıcaklık |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Doğa Gözlemi & Soru\n(Örn. Resif, Akıntı, Batimetri)"] --> B["Yanlışlanabilir Hipotez\n(Kimyasal/Fiziksel/Biyolojik)"]
    B --> C["Kontrollü Deney / Saha Ölçümü\n(CTD, Sonar, Karot, Uydu)"]
    C --> D["İstatistiksel & Hata Analizi\n(Kalibrasyon, Ses Hızı Profili)"]
    D --> E["Model Doğrulama / Revizyon\n(Dolaşım & Ekosistem Modeli)"]
    E -->|"Yeni Öngörü"| A
```

---

## 4. Çözümlü Uygulama Atölyesi: Sonar Derinlik, Dalga Boyu ve Öfotik Bölge Hesabı

**Problem A — Çok Işınlı Sonar (Batimetri) Hesabı:**
Bir araştırma gemisindeki **150 kHz** frekanslı multibeam sonar, tabandan dönen akustik yankıyı gidiş–dönüş toplam $\Delta t = 0.24\ \text{s}$ sürede algılamıştır. Deniz suyunda ortalama ses hızı $v = 1500\ \text{m/s}$ kabul edilirse:
1. **Su derinliği ($d$):** Ses gidiş-dönüş yolunu katettiği için mesafe ikiye bölünür:
   $$d = \frac{v \cdot \Delta t}{2} = \frac{1500\ \text{m/s} \times 0.24\ \text{s}}{2} = 180\ \text{m}$$
2. **Akustik dalga boyu ($\lambda$):**
   $$\lambda = \frac{v}{f} = \frac{1500\ \text{m/s}}{150 \times 10^3\ \text{s}^{-1}} = 0.01\ \text{m} = 1.0\ \text{cm}$$
   *Yorum:* Dalga boyunun 1 cm olması yüksek mekânsal çözünürlük sağlar; ancak yüksek frekanslı ses suda düşük frekansa göre daha hızlı soğurulduğundan 3.000 metrelik okyanus tabanı için **12 kHz** (~12.5 cm dalga boylu) sistem tercih edilir.

**Problem B — Mercan Resifi İçin Öfotik Bölge (Beer–Lambert) Hesabı:**
Berrak bir tropikal resif suyunda ışık zayıflama katsayısı $k_d = 0.046\ \text{m}^{-1}$ olsun. Fotosentezin sürdürülebildiği öfotik zon alt sınırı yüzey ışığının **%1**'ine ($I/I_0 = 0.01$) düştüğü derinlik olarak tanımlanırsa:
$$0.01 = e^{-0.046\,z} \implies z_{\text{öfotik}} = -\frac{\ln(0.01)}{0.046} = \frac{4.605}{0.046} \approx 100\ \text{m}$$
Bulanık bir kıyı körfezinde $k_d = 0.46\ \text{m}^{-1}$ olursa öfotik sınır yalnızca **10 m**'ye düşer; bu da aşırı sediment ve alg patlamasının (*ötrofikasyon*) mercanların ortak yaşamcı alglerini (*zooxanthellae*) nasıl ışıksız bıraktığını nicel olarak gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Deniz suyunda sıcaklık arttıkça daima daha fazla oksijen çözünür.”** — *Eleştiri:* Tam tersine, gazların sudaki çözünürlüğü sıcaklıkla **ters orantılıdır** (*Henry yasası*). Isınan okyanuslar daha az çözünmüş $\text{O}_2$ tutar; bu da kıyısal *ölü bölgeleri* (*hypoxia*) büyütür.
2. **“Okyanus asitlenmesi denizin pH değerinin 7'nin altına düşüp sirke gibi asidik olması demektir.”** — *Eleştiri:* Deniz suyu hâlâ baziktir (pH ~8.2'den ~8.1'e gerilemiştir). Ancak pH logaritmik bir ölçek olduğundan **0.1 birimlik düşüş, $\text{H}^+$ iyon derişiminde yaklaşık %26 artış** anlamına gelir ve kalsifikasyon yapan organizmaları ağır strese sokar.
3. **“Deniz tabanı tamamen düz ve çamur kaplı bir yüzeydir.”** — *Eleştiri:* Uydu ve sonar haritalaması okyanus tabanında karadaki en büyük dağlardan uzun *okyanus ortası sırtlar*, 11 km derinlikte *hendekler*, aktif *hidrotermal bacalar* ve dev kanyonlar bulunduğunu ortaya koymuştur.
4. **“Yüksek frekanslı sonar her zaman en iyi derinlik ölçümünü verir.”** — *Eleştiri:* Yüksek frekans çözünürlüğü artırır ancak soğurulma kaybı nedeniyle menzili kısaltır; derin deniz haritalamasında menzil–çözünürlük ödünleşimi kaçınılmazdır.

---

## 6. Öz Değerlendirme Soruları ve Kademe 01 Görevleri

1. **Soru:** Sonar derinlik hesabında neden $\Delta t$ değeri 2'ye bölünür ve sıcaklık-tuzluluk profili düzeltilmezse nasıl bir sistematik hata oluşur?
   *İpucu:* Gidiş-dönüş yolu ve ses hızının termoklin/haloklin boyunca değişimini ($c(T,S,P)$) açıklayın.
2. **Soru:** Berrak açık okyanus sularında neden kırmızı ışık ilk birkaç metrede kaybolup mavi ışık en derine ulaşır?
   *İpucu:* Su moleküllerinin dalga boyuna bağlı soğurma spektrumunu ve $k_d(\lambda)$ katsayısını tartışın.
3. **Soru:** Atmosferik $\text{CO}_2$ artışının deniz suyundaki $\text{CO}_3^{2-}$ iyonlarını azaltması mercan resiflerinin büyümesini nasıl engeller?
   *İpucu:* Karbonat denge tepkimelerini ve aragonit doygunluk durumunu ($\Omega_{\text{arag}}$) adım adım gösterin.
4. **Soru:** Öfotik zon hesabında kıyısal bulanıklık katsayısı $k_d$ iki katına çıkarsa fotosentez yapılabilen derinlik nasıl değişir?
   *İpucu:* $z_{\text{öfotik}} = \frac{\ln(100)}{k_d}$ ters orantısını kullanın (yarıya iner).
5. **Soru:** Bir otonom sualtı aracı (AUV) ile derin deniz görevi planlarken kablosuz GPS yerine hangi konumlandırma yöntemleri tercih edilir?
   *İpucu:* Akustik konumlandırma (*USBL/LBL*), ataletsel navigasyon (*INS*) ve Doppler hız ölçeri (*DVL*) karşılaştırın.

**Kademe 01 Uygulama Görevi:** *Deniz Bilimleri ve Teknolojisi* için en az 12 kavramlık (termoklin, tuzluluk, sonar, aragonit, öfotik zon, $\Omega$, akıntı, $\text{CO}_2$ tamponu, CTD, AUV vb.) tek sayfalık kavram haritası hazırlayın ve aşağıdaki kaynaklardan birinin ilk bölümünü 300 kelimeyle özetleyin.

---

## Kaynakça

- **Marshak, S.** *Earth: Portrait of a Planet.* W. W. Norton.
- **Halliday, D., Resnick, R., & Walker, J.** *Fundamentals of Physics.* Wiley.
- **Atkins, P. & de Paula, J.** *Physical Chemistry.* Oxford University Press.
- **Campbell, N. A., Reece, J. B. et al.** *Campbell Biology.* Pearson.
- **Talley, L. D., Pickard, G. L., Emery, W. J., & Swift, J. H.** *Descriptive Physical Oceanography: An Introduction.* Academic Press.
- **Garrison, T. & Ellis, R.** *Oceanography: An Invitation to Marine Science.* Cengage Learning.
