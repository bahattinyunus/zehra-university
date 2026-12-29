[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Nükleer Tıp Teknikleri: Temel Aksiyomlar ve Kuramsal Giriş
### *Nükleer Tıp Teknikleri · Kademe 01 Ders ve Uygulama Modülü*

> *“Radyasyon ne korkulacak bir bilinmez ne de hafife alınacak bir araçtır; fizik yasalarıyla anlaşıldığında şifa veren en keskin tanı ışığıdır.” — **Marie Curie’nin radyoloji ve nükleer tıp mirasına ithafen***

Nükleer tıp, az miktarda radyoaktif madde içeren radyofarmasötiklerin hastaya uygulanmasının ardından, bu maddelerin organ ve dokulardaki metabolik ya da fizyolojik dağılımının gama kamera, SPECT veya PET sistemleriyle görüntülenmesi üzerine kurulu fonksiyonel tanı ve tedavi disiplinidir. Röntgen veya BT gibi anatomik yöntemler organın şeklini ve yoğunluğunu gösterirken, nükleer tıp hücre düzeyindeki **işlevi** (örneğin tiroit hormon sentezi, miyokart perfüzyonu, kemik döngüsü veya tümör glikoz tüketimi) ortaya çıkarır. Bu modül, Kademe 02–04 arasındaki radyofarmasi, gama kamera fiziği, klinik sintigrafi ve radyasyon güvenliği derslerinin dayandığı nükleer fizik yasalarını ve ALARA ilkelerini kurar.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Nükleer tıp teknikleri üç temel ilke üzerinde durur: **ALARA radyasyon korunma kültürü**, **radyofarmasötik kalite ve Beş Doğru uygulaması**, ve **dedektör kalibrasyonu ile görüntü bütünlüğü**. Radyolojik kaynak hastanın dışında (örneğin röntgen tüpünde) değil, çekim süresince ve sonrasında **hastanın bizzat kendisindedir**; hasta hareketli bir radyasyon kaynağıdır. Bu nedenle radyasyon güvenliği yalnızca kurşun duvar arkasında durmakla değil; zaman, mesafe ve zırhlama üçlüsünü her adımda bilinçli biçimde optimize etmekle sağlanır.

ALARA (*As Low As Reasonably Achievable* — makul olarak ulaşılabilir en düşük düzey) ilkesi üç temel radyasyon korunma aksiyomuna dayanır: **gerekçelendirme** (yararı zarardan üstün olmayan işlem yapılmaz), **optimizasyon** (tanısal kaliteden ödün vermeden mümkün olan en düşük aktivite kullanılır) ve **doz sınırları** (çalışan ve halk için yasal limitler asla aşılmaz). Teknikerin elinde tuttuğu şırınga kalkanı, doz kalibratörü ve kişisel dozimetre bu kültürün somut araçlarıdır.

İkinci ilke **Beş Doğru Kuralı**dır: doğru hasta (çift kimlik teyidi ve gebelik/emzirme sorgusu!), doğru radyofarmasötik, doğru aktivite ($\text{MBq}$ / $\text{mCi}$), doğru uygulama yolu ve zamanı (enjeksiyon-çekim arası bekleme süresi), ve doğru kayıt. Yanlış hastaya veya yanlış aktivitede verilen bir izotop geri alınamaz biçimde hastaya gereksiz radyasyon yükler.

<!-- uaos:gorsel -->
![Gamma camera](../../../assets/lessons/gamma_camera.webp)

> **🔎 Kavram Odağı · Gamma camera** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Gamma_camera)
>
> *Görsel: Mco44 (talk) · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lung_scintigraphy_keosys.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Radyoaktif Bozunma Yasası ve Yarı Ömürler

Bir radyonüklidin anlık aktivitesi ($A(t)$), başlangıç aktivitesi ($A_0$), bozunma sabiti ($\lambda = \ln 2 / T_{1/2}$) ve geçen süre ($t$) ile üstel olarak azalır:

$$A(t) = A_0 \, e^{-\lambda t} = A_0 \left(\frac{1}{2}\right)^{t / T_{1/2}}$$

Nükleer tıpta vücuttaki gerçek temizlenme yalnızca fiziksel bozunmaya ($T_p$) bağlı değildir; böbrek veya safra yoluyla biyolojik atılım ($T_b$) da etkilidir. Bu nedenle hastadaki **etkin yarı ömür** ($T_e$):

$$\frac{1}{T_e} = \frac{1}{T_p} + \frac{1}{T_b}$$

Teknesyum-99m ($^{99m}\text{Tc}$), $6.0\text{ saatlik}$ ideal fiziksel yarı ömrü ve $140\text{ keV}$ tek gama enerjisi sayesinde konvansiyonel nükleer tıbbın omurgasını oluşturur. PET görüntülemede ise pozitron yayan Flor-18 ($^{18}\text{F}$, $T_{1/2} \approx 110\text{ dk}$) $511\text{ keV}$ anihilasyon fotonları üretir.

### Ters Kare Yasası ve Zırhlama (Üstel Zayıflama)

Nokta kabul edilebilecek bir radyasyon kaynağından uzaklık ($d$) arttıkça radyasyon şiddeti mesafenin karesiyle ters orantılı azalır:

$$I_2 = I_1 \left(\frac{d_1}{d_2}\right)^2$$

Zırhlama malzemesinin (kurşun, tungsten veya beton) kalınlığı ($x$) ve doğrusal zayıflama katsayısı ($\mu$) ile foton şiddetindeki azalma ise üstel yasaya uyar:

$$I = I_0 \, e^{-\mu x}$$

Pratikte foton şiddetini yarıya düşüren malzeme kalınlığına **Yarı Değer Kalınlığı** ($\mathrm{HVL} = \ln 2 / \mu$) denir. $140\text{ keV}$ gama ışını için kurşunun $\mathrm{HVL}$'si yaklaşık $0.27\text{ mm}$ iken, $511\text{ keV}$ PET fotonları için yaklaşık $4.1\text{ mm}$'dir; bu fark PET ünitelerinde neden çok daha kalın zırhlama gerektiğini açıklar.

### Başlıca Nükleer Tıp Radyonüklidleri

| Radyonüklit | Fiziksel $T_{1/2}$ | Ana Foton Enerjisi | Yaygın Klinik Kullanım |
| :--- | :--- | :--- | :--- |
| **$^{99m}\text{Tc}$** | $6.0\text{ saat}$ | $140\text{ keV}$ (gama) | Kemik, miyokart, böbrek, tiroit sintigrafisi |
| **$^{18}\text{F}$ (FDG)** | $109.8\text{ dk}$ | $511\text{ keV}$ ($\beta^+$ anihilasyon) | Onkoloji, nöroloji, canlılık PET/BT |
| **$^{131}\text{I}$** | $8.0\text{ gün}$ | $364\text{ keV}$ (+ $\beta^-$) | Tiroit kanseri / hipertiroidi tedavisi ve tarama |
| **$^{123}\text{I}$** | $13.2\text{ saat}$ | $159\text{ keV}$ (gama) | Tanısal tiroit ve nörogörüntüleme (düşük doz) |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Nükleer tıp kliniğindeki iş akışı **sıcak oda (radyofarmasi)**, **enjeksiyon/bekleme alanı** ve **çekim odası** arasında sıkı radyasyon zonlamasıyla yürütülür. Günlük cihaz kalite kontrolü (gama kamera üniformite, enerji piki, arka plan sayımı ve doz kalibratörü sabitlik testi) tamamlanmadan hasta çekimine geçilmez.

```mermaid
flowchart LR
    A["Çift Kimlik, Gebelik / Emzirme ve İstem Kontrolü"] --> B["Sıcak Oda: Elüsyon, İşaretleme ve Doz Kalibratörü"]
    B --> C["ALARA Kalkanlı Enjeksiyon ve Bekleme Protokolü"]
    C --> D["Gama Kamera / SPECT / PET Çekim ve Hareket Kontrolü"]
    D --> E["Görüntü Kalite Kontrolü, Arşiv (PACS) ve Atık Yönetimi"]
    E -->|"Kontaminasyon / Ekstravazasyon"| F["Dekontaminasyon ve RSO / Hekim Bildirimi"]
```

Enjeksiyon sonrası damar dışına kaçış (*ekstravazasyon*) hem görüntü kalitesini bozar hem de lokal doku dozunu yükseltir. Şüpheli bir dökülme veya kontaminasyonda alan derhal işaretlenir, giriş-çıkış kısıtlanır, KKD ile dıştan içe doğru temizlik yapılır ve Radyasyon Güvenliği Sorumlusuna (RSO) raporlanır.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: $^{99m}\text{Tc}$ Aktivite Bozunması ve Ters Kare Mesafe Güvenliği

Sabah saat `08:00`'de doz kalibratöründe ölçülen bir $^{99m}\text{Tc}$-MDP şırıngasının aktivitesi $A_0 = 800\text{ MBq}$'dir ($T_{1/2} = 6.0\text{ saat}$). Hasta geciktiği için enjeksiyon saat `11:00`'de (3 saat sonra) yapılacaktır. Ayrıca enjeksiyon sonrası hastadan $d_1 = 0.5\text{ m}$ mesafede ölçülen doz hızı $I_1 = 48\ \mu\text{Sv/saat}$'tir.

**Adım 1 — Bozunma Sabiti ($\lambda$) ve Saat `11:00`'deki Kalan Aktivite:**
$$\lambda = \frac{\ln 2}{T_{1/2}} = \frac{0.693}{6.0\text{ saat}} \approx 0.1155\text{ saat}^{-1}$$
Geçen süre $t = 3.0\text{ saat}$:
$$A(3) = 800 \cdot e^{-0.1155 \times 3.0} = 800 \cdot e^{-0.3466} \approx 800 \times 0.7071 \approx 565.7\text{ MBq}$$
*(Hızlı kontrol: 3 saat yarım yarı ömürdür; $800 / \sqrt{2} \approx 565.7\text{ MBq}$!)*

**Adım 2 — Klinik Karar:**
Eğer erişkin kemik sintigrafisi protokolü için hedeflenen doz $740\text{ MBq}$ ise bu şırınga artık yetersiz kalmıştır; **doz kalibratöründe** doğrulanmış yeni bir aktivite hazırlanmalıdır. Tersine, $565.7\text{ MBq}$'lik enjeksiyonun $800\text{ MBq}$ olarak kaydedilmesi hastanın ve hekimin hatalı veriyle çalışmasına yol açar.

**Adım 3 — Teknikerin Mesafe Optimizasyonu ($d_2 = 2.0\text{ m}$):**
Ters kare yasasına göre hasta ile mesafe $0.5\text{ m}$'den $2.0\text{ m}$'ye (4 katına) çıkarıldığında:
$$I_2 = 48 \left(\frac{0.5}{2.0}\right)^2 = 48 \times \frac{1}{16} = 3.0\ \mu\text{Sv/saat}$$
Yalnızca $1.5\text{ m}$ geri adım atmak, maruz kalınan doz hızını **16 kat** düşürmüştür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Fiziksel ve Klinik Gerçek | Güvenlik / Kalite Sonucu |
| :--- | :--- | :--- |
| *“Hasta çekim odasından çıktığında artık radyasyon yaymaz.”* | Radyofarmasötik hastanın vücudunda kalır ve fiziksel/biyolojik yarı ömrüne göre azalarak yaymaya devam eder. | Özellikle $^{131}\text{I}$ ve $^{18}\text{F}$ sonrası yazılı temas/emzirme talimatları zorunludur. |
| *“İki kat kalın kurşun önlük $511\text{ keV}$ PET fotonlarını tamamen durdurur.”* | Standart $0.5\text{ mm}$ kurşun önlük $140\text{ keV}$'de oldukça etkilidir, ancak $511\text{ keV}$'de çok az zayıflatma sağlar ve ağır olduğu için çalışma süresini uzatarak dozu bile artırabilir. | PET'te birincil korunma **hız, mesafe ve kalın tungsten kalkanlardır.** |
| *“Günlük dozimetri rozeti radyasyonu emer ve bizi korur.”* | Dozimetre koruyucu değildir; yalnızca pasif olarak maruz kalınan toplam dozu ölçer. | Kişisel dozimetre düzenli okunmalı, yüksek değerde kök neden araştırılmalıdır. |
| *“Radyoaktif atıklar normal tıbbi atık poşetine konabilir.”* | Yarılanma süresi bekletme (*decay-in-storage*) kuralına göre izole edilmeden atılan izotoplar çevre ve halk sağlığını tehdit eder. | Atıklar izotop ve yarı ömre göre ayrıştırılıp etiketlenir. |

Eleştirel bir bakış açısıyla, nükleer tıpta en sık ihmal edilen risk “radyasyon görünmez ve ağrısız olduğu için” gelişen kanıksamadır. Şırıngayı çıplak parmakla hızlıca tutmak, dozimetreyi önlükte unutmak veya hasta yakınlarını bekleme alanına kontrolsüz almak küçük ama biriken hatalar yaratır.

---

## 6. Öz Değerlendirme Soruları

1. Fiziksel yarı ömrü $6\text{ saat}$ ve biyolojik yarı ömrü $6\text{ saat}$ olan bir radyofarmasötiğin etkin yarı ömrü ($T_e$) kaç saattir?  
   *İpucu:* $1/T_e = 1/T_p + 1/T_b$ bağıntısını uygulayın.
2. Radyasyon kaynağından mesafeyi $1\text{ m}$'den $3\text{ m}$'ye çıkarmak anlık doz hızını kaç kat azaltır?  
   *İpucu:* Ters kare yasasını kullanın.
3. $^{99m}\text{Tc}$ ($140\text{ keV}$) ve $^{18}\text{F}$ ($511\text{ keV}$) arasındaki foton enerjisi farkı zırhlama tasarımını ve kolimatör seçimini nasıl değiştirir?  
   *İpucu:* Yarı değer kalınlığını ($\mathrm{HVL}$) ve PET'te fiziksel kolimatör yerine elektronik koinsidans kullanılmasını düşünün.
4. Enjeksiyon öncesinde özellikle doğurganlık çağındaki kadın hastalarda hangi iki klinik sorunun sorulması yasal ve etik zorunluluktur?  
   *İpucu:* Gebelik şüphesi ve emzirme durumunu belirtin.
5. Doz kalibratörü ve gama kamera günlük kalite kontrolü yapılmadan çekime başlanması hangi tanısal hatalara yol açabilir?  
   *İpucu:* Yanlış aktivite ölçümü ve dedektör homojensizliğinin sahte lezyon/soğuk alan oluşturmasını açıklayın.

---

## Kaynakça

- **Cherry, S. R., Sorenson, J. A. & Phelps, M. E.** — *Physics in Nuclear Medicine* (4th ed.): Bozunma, dedektörler, gama kamera ve PET/SPECT fiziği.
- **Saha, G. B.** — *Fundamentals of Nuclear Pharmacy*: Radyofarmasötikler, $^{99m}\text{Tc}$ jeneratörü ve kalite kontrol.
- **IAEA** — *Radiation Protection and Safety in Medical Uses of Ionizing Radiation*: ALARA, doz limitleri ve sıcak oda güvenliği.
- **T.C. Sağlık Bakanlığı & NDK (Nükleer Düzenleme Kurumu)** — *Radyasyon Güvenliği Yönetmeliği*: Lisans, dozimetri ve radyoaktif atık kuralları.
- **Guyton, A. C. & Hall, J. E.** — *Tıbbi Fizyoloji*: Organ perfüzyonu ve metabolik izleme temelleri.