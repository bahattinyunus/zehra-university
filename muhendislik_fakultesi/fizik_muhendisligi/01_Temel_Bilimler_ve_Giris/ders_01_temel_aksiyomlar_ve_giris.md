[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Fizik Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Fizik Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Fizik Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Fizik Mühendisliği, doğanın temel yasalarını keşfeden kuramsal fizik ile bu yasaları ölçülebilir, tekrarlanabilir ve ölçeklenebilir sistemlere dönüştüren mühendislik yaklaşımının kesişiminde yer alır. Galilei'nin deneysel kinematik yönteminden Newton mekaniğine, Maxwell elektromanyetizmasından modern metrolojinin 2019 SI temel sabit tanımlarına uzanan tarihsel çizgi, disiplinin belkemiğini oluşturur. Bir fizik mühendisi için denklem kurmak kadar, o denklemin boyutsal tutarlılığını, geçerlilik sınırlarını ve deneysel belirsizliğini nicel olarak denetlemek de zorunludur.

Kademe 01'de odaklanılan aksiyomatik çekirdek; SI temel birimleri, boyutsal analiz, korunum yasaları ve rastgele hataların yayılımı ilkeleridir. Ölçüm belirsizliği raporlanmamış bir fiziksel nicelik mühendislik kararı için eksik kabul edilir. Bu nedenle giriş düzeyi eğitim, formül ezberlemek yerine model varsayımlarını sorgulama ve deneysel verinin güven aralığını hesaplama disiplinini inşa eder.

---

## 1. Epistemik Çekirdek İlkeler

- **Korunum Yasaları:** Kütle, momentum ve enerji korunumunu kontrol hacmi ve serbest cisim diyagramları üzerinden kurmak.
- **Tasarım–Malzeme–İmalat Üçgeni:** Mekanik dayanımı, ağırlık, yorulma ömrü ve üretilebilirlik kısıtlarıyla birlikte optimize etmek.
- **Deneysel Doğrulama ve Tolerans:** CAD/FEA/CFD tahminlerini fiziksel test verisi ve GD&T boyutsal toleranslarla eşleştirmek.

<!-- uaos:gorsel -->
![Lazer](../../../assets/lessons/laser.webp)

> **🔎 Kavram Odağı · Lazer** — Lazer (İngilizce: Laser) ışığın uyarılmış radyasyon ile yükseltilmesini sağlayan bir optik düzenektir. İsmini "Light Amplification by Stimulated Emission of Radiation" kelimelerinin baş harflerinden alır ve bu, "ışığın uyarılmış ışıma ile yükseltilmesi" anlamına gelir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Lazer)
>
> *Görsel: ESO/A. Ghizzi Panizza (www.albertoghizzipanizza.com) · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Guiding_the_Milky_Way_(potw2222a).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Newton–Euler Hareket
Öteleme ve dönme dinamiklerinin temel denklemleri.

$$\sum \mathbf{F} = m\mathbf{a}, \quad \sum \mathbf{M}_G = I_G\boldsymbol{\alpha} + \boldsymbol{\omega} \times (I_G\boldsymbol{\omega})$$

### Termodinamiğin 1. ve 2. Yasası
Kapalı ve açık sistemlerde enerji korunumu ile entropi üretimi.

$$\dot{Q} - \dot{W} = \sum \dot{m}_e h_e - \sum \dot{m}_i h_i, \quad \dot{S}_{\text{gen}} \ge 0$$

### Hooke Yasası ve von Mises
Elastik davranış ve sünek malzemeler için eşdeğer akma kriteri.

$$\sigma_{\text{vm}} = \sqrt{\frac{(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2}{2}}$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İşlev & Yük Tanımı"] --> B["Analitik Hesap & Malzeme"]
    B --> C["Parametrik 3B CAD & GD&T"]
    C --> D["FEA / CFD / Termal Doğrulama"]
    D --> E["Prototip & Test Standı"]
    E -->|"Tasarım İyileştirme"| C
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Fizik Mühendisliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Basit Sarkaçla Yerçekimi İvmesi ve Belirsizlik Yayılımı

Küçük açı yaklaşımıyla ($\theta \ll 1\,\text{rad}$) çalışan bir basit sarkaç deneyinde etkin boy $L = 1{,}000 \pm 0{,}004\,\text{m}$ ve periyot $T = 2{,}006 \pm 0{,}004\,\text{s}$ olarak ölçülmüştür. Yerçekimi ivmesi $g = \frac{4\pi^2 L}{T^2}$ bağıntısıyla hesaplanmaktadır.

1. **Merkezi değer hesabı:**
$$g = \frac{4\pi^2 (1{,}000)}{(2{,}006)^2} = \frac{39{,}4784}{4{,}0240} \approx 9{,}8107\,\text{m/s}^2$$
2. **Bağımsız hata yayılımı (bağıl belirsizlikler):**
$$\frac{\delta g}{g} = \sqrt{\left(\frac{\delta L}{L}\right)^2 + \left(2\frac{\delta T}{T}\right)^2}$$
Sayısal değerler: $\frac{\delta L}{L} = 0{,}004$ ve $2\frac{\delta T}{T} = 2 \times \frac{0{,}004}{2{,}006} \approx 0{,}00399$.
$$\frac{\delta g}{g} = \sqrt{(0{,}004)^2 + (0{,}00399)^2} \approx 0{,}00565 \quad (\%0{,}565)$$
3. **Mutlak belirsizlik ve yorum:** $\delta g = 9{,}8107 \times 0{,}00565 \approx 0{,}0554\,\text{m/s}^2$ olduğundan sonuç $g = 9{,}81 \pm 0{,}06\,\text{m/s}^2$ olarak raporlanır. $T$'nin kareli bağımlılığı nedeniyle periyot ölçümündeki bağıl hata $g$'ye iki kat ağırlıkla yansır; bu yüzden duyarlılığı artırmak için önce kronometre veya çoklu periyot ortalaması iyileştirilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Boyutsal Tutarlılık Formülün Kesin Doğruluğunu Kanıtlar:** Boyut analizi $2\pi$ veya $1/2$ gibi boyutsuz katsayıları yakalayamaz; gerekli ama tek başına yeterli olmayan bir doğrulama aracıdır.
2. **Ölçüm Sayısını Artırmak Sistematik Hatayı Giderir:** Tekrarlı ölçüm yalnızca rastgele hatanın ortalamadaki standart sapmasını düşürür; sıfır kayması veya kalibrasyon hatası sistematik olarak kalır.
3. **Hata Yayılımında Bağıl Hatalar Doğrusal Toplanır:** İstatistiksel olarak bağımsız rastgele belirsizlikler doğrudan toplanmaz; kareler toplamının karekökü (quadrature) ile birleştirilir.

---

## 7. Öz Değerlendirme Soruları

1. Tek bir periyot yerine 10 tam salınım süresi ölçülüp 10'a bölünürse, aynı mutlak zamanlama hatası $\delta T$'yi nasıl etkiler?
   *İpucu: Toplam ölçüm süresindeki $\pm 0{,}004\,\text{s}$ hatasının tek periyoda bölündüğünde nasıl küçüldüğünü inceleyin.*
2. Küçük açı yaklaşımı bozulup başlangıç açısı $30^\circ$ yapılırsa ölçülen periyot ve hesaplanan $g$ nasıl sapar?
   *İpucu: Gerçek sarkaç periyodunun $\sin\theta \approx \theta - \theta^3/6$ düzeltmesi nedeniyle arttığını ve paydadaki $T^2$'nin etkisini düşünün.*
3. Deney sonucu $9{,}81 \pm 0{,}06\,\text{m/s}^2$ iken İstanbul'un referans değeri $9{,}803\,\text{m/s}^2$ ile uyumluluk nasıl değerlendirilir?
   *İpucu: Referans değerin ölçülen güven aralığı içine düşüp düşmediğini kontrol edin.*

---

## 8. Kanonik Giriş Kaynakları

- **R. C. Hibbeler** — *Engineering Mechanics & Mechanics of Materials*: Statik, dinamik ve mukavemetin standart ders kaynağı.
- **Yunus A. Çengel & Michael A. Boles** — *Thermodynamics: An Engineering Approach*: Termodinamik ve enerji çevrimleri.
- **Frank M. White** — *Fluid Mechanics*: Akışkanlar mekaniği ve boyutsuz analiz.
- **Richard G. Budynas & J. Keith Nisbett** — *Shigley's Mechanical Engineering Design*: Makine elemanları ve yorulma tasarımı.
