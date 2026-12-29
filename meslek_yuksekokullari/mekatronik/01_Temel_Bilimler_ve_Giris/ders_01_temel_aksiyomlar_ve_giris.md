[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Mekatronik: Temel Aksiyomlar ve Kuramsal Giriş
### *Mekatronik · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Mekatronik; mekanik sistemler, elektronik donanım, kontrol kuramı ve gömülü/endüstriyel yazılımın birbirinden ayrılmaz bir bütün olarak tasarlandığı sinerjik mühendislik disiplinidir. Bir endüstriyel robot kolu, CNC eksen sürücüsü, otonom mobil taşıyıcı (AGV) ya da hassas tıbbi dozajlama pompası yalnızca mekanik bir gövdeye motor takılarak çalışmaz; fiziksel ortamı sensörlerle algılar, bu veriyi kontrolcüde işler, eyleyicilerle (motor, pnömatik/hidrolik valf) hassas kuvvet veya konum üretir ve geri beslemeyle hatasını sürekli sıfırlar. Bu giriş modülü, Kademe 02–04 arasındaki PLC, mikrodenetleyici, sensör-eyleyici ve otomasyon derslerinin dayandığı temel aksiyomları, devre/kontrol yasalarını ve güvenli atölye kültürünü kurar.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Mekatronik düşüncenin çekirdeği üç temel ilke etrafında şekillenir: **kapalı çevrim geri besleme**, **eşzamanlı sistem entegrasyonu** ve **arıza emniyetli (*fail-safe*) elektriksel/mekanik güvenlik**. Açık çevrim bir sistemde (örneğin enkoder geri beslemesi olmayan bir step motora yalnızca belirli sayıda darbe göndermek) yük aniden arttığında motor adım kaçırabilir ve kontrolcü bu hatayı asla fark edemez. Oysa kapalı çevrim bir sistemde sensör sürekli gerçek çıktıyı ölçer, referans değerle kıyaslar ve aradaki hatayı düzeltmek için eyleyiciyi dinamik olarak sürer.

İkinci ilke, mekanik ve elektronik/yazılım kararlarının sırayla değil birbirini besleyerek alınmasıdır. Mekanik dişli kutusundaki bir boşluk (*backlash*) veya şasi titreşimi yalnızca yazılımdaki PID katsayılarını oynayarak gizlenmeye çalışıldığında sistem kararsızlığa sürüklenir. İyi bir mekatronikçi, sorunun mekanikten mi, besleme gürültüsünden mi, sensör kalibrasyonundan mı yoksa kontrol algoritmasından mı kaynaklandığını ayırt eden bütünsel bir teşhis becerisine sahiptir.

Üçüncü ilke ise enerjili sistemlerde **LOTO (Kilitleme–Etiketleme)**, topraklama ve acil stop mimarisidir. Pnömatik hatlardaki artık hava basıncı, sürücü kondansatörlerinde saklanan yüksek DC bara gerilimi ve hareketli robot eksenleri ciddi yaralanma riski oluşturur. Gerçek endüstriyel sistemlerde acil durdurma devresi (*E-stop*) hiçbir zaman yalnızca yazılım döngüsüne bırakılmaz; donanımsal güvenlik rölesi üzerinden güç kesilir.

<!-- uaos:gorsel -->
![Stepper motor](../../../assets/lessons/stepper_motor.webp)

> **🔎 Kavram Odağı · Stepper motor** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Stepper_motor)
>
> *Görsel: Nicolas Kruse · CC BY-SA 2.0 de · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Schrittmotorfoto.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Elektriksel, Mekanik ve Güç Bağıntıları

Mekatronik sistemin enerji zinciri elektriksel domainden mekanik domaine dönüşür. Ohm ve güç yasaları ($V = I \cdot R$, $P = V \cdot I$) kontrol ve besleme devrelerini yönetirken; dönen bir motorda mil gücü tork ($T$) ve açısal hızla ($\omega$) ifade edilir:

$$P = T \cdot \omega, \qquad \omega = \frac{2\pi n}{60}$$

Mekanik redüksiyon (dişli oranı $i = n_{\text{giriş}} / n_{\text{çıkış}}$) hızı düşürürken torku verim ($\eta$) oranında artırır:

$$T_{\text{çıkış}} = T_{\text{giriş}} \cdot i \cdot \eta$$

Hidrolik ve pnömatik eyleyicilerde ise temel kuvvet bağıntısı Pascal ilkesinden gelir: $F = P \cdot A$ (burada $P$ efektif basınç, $A$ piston etkin alanıdır).

### Step Motor Adım Açısı ve Çözünürlük

$N_s$ tam adım/tur sayısına sahip bir step motorda (örneğin $200$ adım/tur) tam adım açısı ($\theta_s$) ve mikro-adım faktörü ($m$) ile etkin açısal çözünürlük:

$$\theta_s = \frac{360^\circ}{N_s}, \qquad \theta_{\text{mikro}} = \frac{\theta_s}{m}$$

### PID Kapalı Çevrim Kontrol Yasası

Endüstriyel otomasyonun en yaygın geri besleme algoritması olan PID kontrolcü, anlık hata sinyaline ($e(t) = r(t) - y(t)$) üç bileşenle yanıt verir:

$$u(t) = K_p e(t) + K_i \int_0^t e(\tau)\, d\tau + K_d \frac{de(t)}{dt}$$

Oransal terim ($P$) hatanın büyüklüğüne anında tepki verir; integral terimi ($I$) kalıcı durum hatasını sıfırlar; türev terimi ($D$) ise hatanın değişim hızını öngörerek aşımı (*overshoot*) ve salınımı sönümler.

### Başlıca Mekatronik Eyleyicilerin Karşılaştırması

| Eyleyici Tipi | Enerji Kaynağı | Hassasiyet / Geri Besleme | Tipik Güç ve Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Step Motor** | Elektrik (Darbe/Sürücü) | Yüksek (açık/kapalı çevrim) | 3B yazıcı, hafif CNC, dozajlama |
| **Servo Motor** | Elektrik (AC/DC + Enkoder) | Çok yüksek (kapalı çevrim) | Robot kolu, hızlı paketleme, CNC |
| **Pnömatik Silindir** | Basınçlı hava ($4-8\text{ bar}$) | Düşük (genelde uçtan uca) | Hızlı sıkıştırma, itme-çekme |
| **Hidrolik Silindir** | Basınçlı yağ ($100-350\text{ bar}$) | Orta–Yüksek (oransal valfle) | Ağır pres, iş makinesi, yüksek kuvvet |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Bir mekatronik sistem mimarisi dört temel katmandan oluşur: **Algılama (Sensörler)**, **Karar/İşleme (PLC / Mikrodenetleyici)**, **Eyleyici ve Güç Elektroniği (Sürücüler / Röleler / Motorlar)** ve **Mekanik Gövde**. Bu dört katmanı koruyan güvenlik zarfı ise LOTO, acil stop ve izole beslemedir.

```mermaid
flowchart LR
    A["Referans Girdi (Hedef Konum / Hız)"] --> B["Kontrolcü (PLC / MCU — PID)"]
    B --> C["Sürücü / Güç Katı (PWM / İnverter / Valf)"]
    C --> D["Eyleyici ve Mekanik Sistem (Motor / Redüktör)"]
    D --> E["Fiziksel Çıktı (Hareket / Kuvvet / Sıcaklık)"]
    E -->|"Sensör Geri Beslemesi (Enkoder / LVDT)"| B
```

Saha arıza teşhisinde altın kural **enerji ve sinyal akışını ikiye bölerek** ölçüm yapmaktır: önce besleme gerilimleri ve emniyet zinciri doğrulanır, ardından sensör giriş sinyali, kontrolcü çıkışı ve son olarak eyleyici mekanik yükü incelenir.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: Vidalı Milli Lineer Eksende Step Motor Çözünürlüğü ve Çıkış Torku Hesabı

Bir otomasyon hattındaki lineer hareket ekseni, tur başına $N_s = 200$ tam adımlı bir step motorla sürülmektedir. Sürücü $m = 8$ mikro-adım modunda ayarlanmıştır. Motor çıkışı, dişli oranı $i = 5$ ve verimi $\eta = 0.85$ olan bir redüktöre bağlıdır. Motor nominal torku $T_{\text{giriş}} = 1.2\text{ N}\cdot\text{m}$'dir. Redüktör çıkışı ise hatvesi $p = 5\text{ mm/tur}$ olan bir vidalı mili döndürmektedir.

**Adım 1 — Tam ve Mikro Adım Açısı:**
$$\theta_s = \frac{360^\circ}{200} = 1.8^\circ/\text{adım}, \qquad \theta_{\text{mikro}} = \frac{1.8^\circ}{8} = 0.225^\circ/\text{darbe}$$
Motorun tam bir tur dönmesi için gereken darbe sayısı: $200 \times 8 = 1.600\text{ darbe/tur}$.

**Adım 2 — Lineer Eksende Teorik Konum Çözünürlüğü:**
Redüktör oranı $i = 5$ olduğundan vidalı milin 1 tur dönmesi için motorun 5 tur dönmesi gerekir:
$$\text{Toplam Darbe / vidalı mil turu} = 1.600 \times 5 = 8.000\text{ darbe/tur}$$
Vidalı mil 1 turda $5\text{ mm}$ ilerlediğinden darbe başına doğrusal ilerleme:
$$\Delta x = \frac{5\text{ mm}}{8.000\text{ darbe}} = 0.000625\text{ mm/darbe} = 0.625\ \mu\text{m/darbe}$$
*(Not: Gerçek mekanik tekrarlanabilirlik vida boşluğu, rulman esnemesi ve adım kayması nedeniyle bu teorik değerden daha kabadır.)*

**Adım 3 — Redüktör Çıkış Torkunun Hesaplanması:**
$$T_{\text{çıkış}} = 1.2 \times 5 \times 0.85 = 5.10\text{ N}\cdot\text{m}$$
Motor hızının yüksek olduğu bölgelerde step motorların tork eğrisi hızla düşer; bu nedenle sistem tasarımında mutlaka nominal statik tork yerine çalışma devrindeki dinamik tork eğrisine bakılmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Mühendislik Gerçeği | Sistem Arızası |
| :--- | :--- | :--- |
| *“Mikro-adım faktörünü 1/64 yaparsak eksen 64 kat daha hassas konumlanır.”* | Mikro-adım hareketi yumuşatır ve titreşimi azaltır; ancak adım başına tutma torkunu keskin düşürür ve sürtünme nedeniyle mutlak doğruluğu aynı oranda artırmaz. | Yük altında adım kaybı ve pozisyon sapması. |
| *“Acil durdurma (E-stop) düğmesini PLC girişine bağlayıp yazılımda durdurmak yeterlidir.”* | PLC donması veya kablo kopması durumunda sistem durmaz; güvenlik normları donanımsal kesmeyi ve *fail-safe* devreyi şart koşar. | Ağır yaralanma ve makine çarpışması. |
| *“Bir sensör $24\text{ V}$ görüyorsa doğru ölçüm yapıyor demektir.”* | Besleme gerilimi sağlam olsa bile algılama yüzeyi kirli, kabloda gürültü veya çıkış transistörü arızalı olabilir. | Yanlış tetikleme ve sıralama bozukluğu. |
| *“PID'de $K_d$ katsayısını yükseltmek daima sistemi daha kararlı yapar.”* | Türev terimi yüksek frekanslı sensör gürültüsünü doğrudan büyütür. | Eyleyicide aşırı titreme ve sürücü ısınması. |

Eleştirel bir değerlendirmeyle, mekatronik sistemlerde en pahalı hata “doğrulama yapmadan simülasyon veya kod güveniyle enerji vermektir.” Gerçek donanıma güç uygulanmadan önce akım sınırlı güç kaynağı kullanımı, limit switch yön kontrolü ve mekanik hareket sınırlarının elle kontrolü profesyonel alışkanlık olmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Açık çevrim step motor sistemi ile enkoderli kapalı çevrim servo sistem arasındaki temel farkı yük dalgalanmaları açısından açıklayın.  
   *İpucu:* Adım kaçırma durumunda kontrolcünün hatadan haberdar olup olmamasını karşılaştırın.
2. Tur başına $200$ adımlı bir step motor yarım adım ($m=2$) modunda çalıştırıldığında $1$ tam tur için kaç darbe gerekir ve her darbe kaç derece döndürür?  
   *İpucu:* $360^\circ / (200 \times 2)$ bağıntısını uygulayın.
3. PID kontrolcüde integral ($I$) teriminin görevi nedir ve hangi durumda “integral sarımı” (*wind-up*) problemi ortaya çıkabilir?  
   *İpucu:* Kalıcı durum hatasını ve eyleyicinin fiziksel doyuma ulaşmasını düşünün.
4. Piston çapı $50\text{ mm}$ olan bir pnömatik silindir $6\text{ bar}$ ($0.6\text{ MPa}$) basınçta teorik olarak yaklaşık kaç Newton itme kuvveti üretir (sürtünme ihmal)?  
   *İpucu:* $A = \pi r^2$ alanını $\text{mm}^2$ cinsinden hesaplayıp $0.6\text{ N/mm}^2$ ile çarpın.
5. Hareketli bir robot veya otomasyon hücresinde acil stop (*E-stop*) devresi neden Normalde Kapalı (NC) kontak yapısıyla tasarlanır?  
   *İpucu:* Kablo kopması veya gevşek terminal durumunda sistemin güvenli moda geçmesini (*fail-safe*) değerlendirin.

---

## Kaynakça

- **Bolton, W.** — *Mechatronics: Electronic Control Systems in Mechanical and Electrical Engineering*: Sensörler, eyleyiciler, PLC ve sistem entegrasyonu.
- **Bishop, R. H.** — *The Mechatronics Handbook*: Dinamik modelleme, gömülü sistemler ve hareket kontrolü.
- **Groover, M. P.** — *Automation, Production Systems, and Computer-Integrated Manufacturing*: Endüstriyel otomasyon ve üretim hatları.
- **Ogata, K.** — *Modern Control Engineering*: Geri besleme, kararlılık ve PID kontrol kuramı.
- **ISO 13849 / EN 60204-1** — *Makine Güvenliği ve Elektrik Donanımı*: Acil stop, güvenlik röleleri ve risk azaltma.