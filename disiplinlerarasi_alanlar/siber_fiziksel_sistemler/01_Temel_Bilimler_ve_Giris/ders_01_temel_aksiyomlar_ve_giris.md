[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Siber-Fiziksel Sistemler: Temel Aksiyomlar ve Kuramsal Giriş
### *Siber-Fiziksel Sistemler · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Siber-Fiziksel Sistemler (CPS)** disiplinini ayakta tutan hibrit dinamik aksiyomlarını, geri bildirim kontrol yasalarını, gerçek zamanlı görev çizelgeleme (real-time scheduling) sınırlarını ve ağ/güvenlik tasarım ilkelerini tanıtır. Bir siber-fiziksel sistem, yalnızca internete bağlı bir sensör değildir; hesaplama (yazılım), iletişim (ağ) ve fiziksel süreçlerin (mekanik, ısıl, elektriksel) **sıkı bir kapalı çevrimde ve katı zamanlama kısıtları altında** birbirini etkilediği bütünleşik bir mimaridir. Otonom araçlardan akıllı enerji şebekelerine, insansız hava araçlarından tıbbi infüzyon pompalarına ve endüstriyel robotlara kadar kritik altyapıların tamamı bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Siber-fiziksel sistemlerin kuramsal atası, 1948'de Norbert Wiener'in kontrol ve iletişimi canlılarda ve makinelerde birleştiren **Sibernetik** kuramı ile 1950'lerde havacılık ve roketçilikteki analog geri bildirim sistemleridir. 1970'lerde mikroişlemcinin icadıyla gömülü kontrol üniteleri doğdu; 1973'te C. L. Liu ve James Layland gerçek zamanlı görev çizelgelemenin matematiksel sınırlarını kanıtladı. 1990'lar ve 2000'lerde kablosuz sensör ağları ve **Nesnelerin İnterneti (IoT)** bağlantılı cihaz sayısını milyarlara taşıdı. "Cyber-Physical Systems" terimi ise 2006'da ABD Ulusal Bilim Vakfı (NSF) bünyesinde, klasik bilgi işlem soyutlamalarının (zamanı yalnızca "hızlı/yavaş" gören yazılım bilimi) fiziksel dünyanın **sürekli zaman ve güvenlik** yasalarıyla uyuşmadığını vurgulamak için ortaya atıldı.

Epistemolojik açıdan CPS tasarımında klasik yazılım mühendisliği refleksleri tek başına tehlikelidir; çünkü masaüstü bir programda 500 milisaniyelik çöp toplayıcı (garbage collection) duraklaması yalnızca kullanıcıyı sıkar, oysa bir fren kontrol ünitesinde veya kalp pilinde ölümcüldür. Alan üç çekirdek ilkeyle hareket eder:

- **İlk İlkelerden Hibrit Modelleme:** Fiziksel dünyayı sürekli diferansiyel denklemlerle ($\dot{x} = f(x, u)$), yazılım ve ağ katmanını ise ayrık durum makineleri ve zamanlama modelleriyle aynı çatı altında incelemek.
- **Deterministik Zamanlama ve Tekrarlanabilir Stres Testi:** Sistem başarımını yalnızca ortalama gecikme (average latency) ile değil, **en kötü durum yürütme süresi (WCET)**, titreşim (jitter), paket kaybı ve donanım-döngüde (HIL) simülasyonlarla doğrulamak.
- **Güvenlik, Emniyet (Safety) ve Siber-Fiziksel Dayanıklılık:** Siber saldırıların fiziksel hasara dönüşmesini önlemek için hem kriptografik savunma hem de fiziksel değişmezlere (physical invariants) dayalı anomali algılama ve güvenli duruş (fail-safe) tasarlamak.

<!-- uaos:gorsel -->
![Nesnelerin interneti](../../../assets/lessons/internet_of_things.webp)

> **🔎 Kavram Odağı · Nesnelerin interneti** — Nesnelerin interneti (İngilizce: internet of things, IoT), fiziksel nesnelerin birbirleriyle veya daha büyük sistemlerle bağlantılı olduğu iletişim ağıdır. İnternet üzerinden diğer cihazlara ve sistemlere bağlanmak ve veri alışverişi yapmak amacıyla sensörler, yazılımlar ve diğer teknolojilerle gömülüdür. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Nesnelerin_interneti)
>
> *Görsel: Leenaborbarua · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Internet_of_Things_using_NEST.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Hibrit Dinamik Sistem ve Örnekleme Sınırı

Tipik bir CPS'te fiziksel tesis (plant) sürekli zamanlı durum uzayı denklemleriyle davranır ($\dot{\mathbf{x}}(t) = f(\mathbf{x}(t), \mathbf{u}(t))$), ancak mikrodenetleyici bu süreci yalnızca ayrık zaman anlarında sensörden okur ve eyleyiciye komut yazar. **Nyquist–Shannon örnekleme teoremi** gereği örtüşme kaybı olmadan bilgi taşımak için $f_s \ge 2 f_{\max}$ şarttır; pratik geri bildirim kontrol döngülerinde kararlılık faz payını korumak için örnekleme frekansı genellikle sistem bant genişliğinin **$10$–$20$ katı** seçilir.

### Klasik Geri Bildirim Kontrolü: PID Yasası

Hedef referans $r(t)$ ile sensörden ölçülen gerçek değer $y(t)$ arasındaki anlık hata $e(t) = r(t) - y(t)$ için endüstriyel CPS'lerin omurgasını oluşturan **PID kontrol yasası**:

$$u(t) = K_p\,e(t) + K_i \int_0^t e(\tau)\,\mathrm{d}\tau + K_d\,\frac{\mathrm{d}e(t)}{\mathrm{d}t}$$

Oransal terim ($K_p$) anlık tepki verir, integral terimi ($K_i$) kalıcı durum hatasını sıfırlar ve türev terimi ($K_d$) aşımı (overshoot) sönümler. Ancak iletişim ağından kaynaklanan bir **gecikme ($\tau$)**, sistemin frekans yanıtına $-\omega \tau$ kadar **faz kaybı** ekler; faz payı sıfırın altına indiğinde kararlı bir sistem kendiliğinden salınıma ve kontrolden çıkmaya başlar.

### Gerçek Zamanlı Çizelgeleme: Liu–Layland RMS Sınırı

Tek işlemcili bir gömülü denetleyicide her birinin en kötü yürütme süresi $C_i$ ve periyodu/son teslim tarihi $T_i$ olan $n$ adet periyodik görevin **Hız-Monoton Çizelgeleme (Rate-Monotonic Scheduling — RMS)** ile (en kısa periyotlu göreve en yüksek öncelik verilerek) hiçbir son teslim tarihini kaçırmadan çalışacağının *yeterli* koşulu:

$$U = \sum_{i=1}^{n} \frac{C_i}{T_i} \le n\left(2^{1/n} - 1\right)$$

Burada $n \to \infty$ sınırında üst sınır $\ln 2 \approx 0.693$ ($\%69.3$) olur. Bu ünlü teorem, bir gerçek zamanlı işlemciyi $\%95$ ortalamayla çalıştırmanın neden kritik bir son teslim tarihi ihlali (deadline miss) felaketine davetiye çıkardığını kanıtlar.

### CPS Mimari Katmanlarının Karşılaştırması

| Katman | Zaman Ölçeği | Temel Zorluk / Kısıt | Örnek Teknoloji / Standart | Tipik Başarısızlık Modu |
| :--- | :--- | :--- | :--- | :--- |
| **Fiziksel Süreç & Sensör/Eyleyici** | Sürekli ($\mu\mathrm{s}$–$\mathrm{s}$) | Gürültü, sürüklenme, mekanik yıpranma | ADC, IMU, motor sürücü, PWM | Sensör yanılması, doyma (saturation) |
| **Gömülü Kontrol (Edge / RTOS)** | Sert gerçek zaman ($\mathrm{ms}$) | WCET, determinizm, enerji sınırı | `FreeRTOS`, `CAN-FD`, PID/MPC | Deadlock, öncelik ters çevirme |
| **İletişim ve Ağ Katmanı** | Yumuşak gerçek zaman ($\mathrm{ms}$–$\mathrm{s}$) | Paket kaybı, jitter, saldırı yüzeyi | `MQTT`, `TSN`, `5G URLLC`, `OPC-UA` | Gecikme kaynaklı faz kararsızlığı |
| **Bulut / Dijital İkiz / Yönetişim** | Saniye–gün | Büyük ölçek, senkronizasyon, güvenlik | Dijital ikiz, anomali tespiti | Ağ kopmasında güvenli duruş eksikliği |

---

## 3. Kapalı Çevrim Siber-Fiziksel Sistem Akışı

```mermaid
flowchart LR
    A["Fiziksel Süreç (Plant)"] --> B["Sensör & Örnekleme (ADC)"]
    B --> C["Ağ / İletişim (TSN / CAN / IoT)"]
    C --> D["Siber Kontrolcü (RTOS + PID / MPC)"]
    D --> E["Güvenlik Kapısı & Eyleyici (Actuator)"]
    E -->|"Fiziksel Etki (< Faz Sınırı)"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Gerçek Zamanlı Kontrolcü Çizelgeleme ve Ağ Gecikme Analizi

**Problem:** Bir otonom sera / akıllı bina kontrol ünitesi (yukarıdaki görseldeki IoT ağ düğümüne benzer bir gömülü cihaz), tek çekirdekli bir RTOS üzerinde üç periyodik görev çalıştırmaktadır:
- **Görev 1 (Acil güvenlik kesmesi):** $C_1 = 2\,\mathrm{ms},\ T_1 = 10\,\mathrm{ms}$
- **Görev 2 (PID kontrol döngüsü):** $C_2 = 5\,\mathrm{ms},\ T_2 = 20\,\mathrm{ms}$
- **Görev 3 (Telemetri / bulut senkronu):** $C_3 = 10\,\mathrm{ms},\ T_3 = 50\,\mathrm{ms}$

1. Liu–Layland RMS sınırını kullanarak bu üç görevin son teslim tarihlerini kesin olarak karşılayıp karşılamayacağını kontrol edin.
2. Eğer bulut telemetrisi Görev 3'ün yürütme süresini $C_3 = 10\,\mathrm{ms}$'den $C_3 = 15\,\mathrm{ms}$'ye çıkarırsa sistemin çizelgelenebilirlik durumu ne olur?

**Adım 1 — İşlemci Kullanım Oranı ($U$) Hesabı:**
$$U = \frac{2}{10} + \frac{5}{20} + \frac{10}{50} = 0.20 + 0.25 + 0.20 = 0.65 \ (\%65)$$

**Adım 2 — Liu–Layland Yeterlilik Sınırı ($n = 3$):**
$$U_{\mathrm{bound}}(3) = 3\left(2^{1/3} - 1\right) \approx 3(1.2599 - 1) = 0.7798 \ (\%78.0)$$
**Karar:** $U = 0.65 \le 0.7798$ olduğundan **Rate-Monotonic Scheduling altında üç görev de hiçbir koşulda son teslim tarihini kaçırmaz!**

**Adım 3 — Telemetri Yükü Artarsa ($C_3 = 15\,\mathrm{ms}$) Analiz:**
Yeni kullanım oranı:
$$U_{\mathrm{yeni}} = 0.20 + 0.25 + \frac{15}{50} = 0.20 + 0.25 + 0.30 = 0.75 \ (\%75)$$
$0.75 \le 0.7798$ olduğundan sistem hâlâ çizelgelenebilirdir; ancak $n \to \infty$ asimptotik sınırı olan $\%69.3$'ün üstüne çıkılmıştır ve yeni bir görev eklenmesi için neredeyse hiç marj kalmamıştır. Daha kritik bir gözlem şudur: eğer **Görev 3'e** (en uzun periyotlu düşük öncelikli göreve) yanlışlıkla en yüksek öncelik verilirse, güvenlik görevi (Görev 1, $T_1 = 10\,\mathrm{ms}$) $15\,\mathrm{ms}$ boyunca kilitlenerek **son teslim tarihini kaçırır**. Bu nedenle CPS'lerde öncelik sırası işlevin "süslülüğüne" değil, **periyodun kısalığına ve fiziksel kritikliğine** göre atanır.

**Adım 4 — Ağ Gecikmesi Etkisi (Kısa Kontrol):**
Eğer PID kontrol döngüsünün geçiş frekansı $\omega_c = 5\,\mathrm{rad/s}$ ($\sim 0.8\,\mathrm{Hz}$) ve faz payı $45^\circ$ ($0.785\,\mathrm{rad}$) ise, sistemi kararsızlığa iten maksimum ek ağ/iletişim gecikmesi:
$$\tau_{\max} = \frac{\phi_m}{\omega_c} = \frac{0.785\,\mathrm{rad}}{5\,\mathrm{rad/s}} \approx 0.157\,\mathrm{s} = 157\,\mathrm{ms}$$
İnternet/bulut gidiş-dönüş gecikmesi $200\,\mathrm{ms}$'yi aştığında bu kontrol döngüsü buluttan yönetilirse sistem **salınıma girip kararsızlaşır**; bu yüzden hızlı kontrol döngüsü mutlaka yerel uçta (edge) çalışmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Kritik geri bildirim kontrolünü buluta taşımak her zaman daha esnektir"
Bulut sunucuları güçlü analiz ve dijital ikiz yeteneği sunar, fakat belirsiz ağ gecikmesi ve kopma riski taşır. Yukarıdaki faz payı hesabının gösterdiği gibi, hızlı stabilizasyon döngüleri mutlaka yerel uçta (edge/mikrodenetleyici) koşmalıdır; bulut yalnızca yavaş optimizasyon ve izleme katmanı olmalıdır.

### Yanılgı 2: "Hızlı bir ortalama işlemci kullanımı (%50 ortalama) gerçek zamanlı güvenliği garantiler"
Gerçek zamanlı sistemlerde *ortalama* hiçbir şeyi garanti etmez; önemli olan **en kötü durum yürütme süresi (WCET)** ve öncelik çakışmalarının (priority inversion — örneğin 1997 Mars Pathfinder sorunu) yönetilmesidir.

### Yanılgı 3: "Klasik IoT şifrelemesi CPS'leri tüm saldırılara karşı korur"
TLS/AES şifreleme ağ paketlerini korur; ancak fiziksel bir sensöre dışarıdan ultrasonik gürültü veya sahte manyetik alan enjekte edilmesi (**fiziksel katman yanıltması**) şifrelemeden önce gerçekleşir. Bu yüzden CPS güvenliği, ölçüm verilerini fiziksel modelin (dijital ikiz/Kalman filtresi) öngörüsüyle karşılaştıran **fiziksel değişmez denetimi** gerektirir.

### Yanılgı 4: "Çalışan bir yazılım simülasyonu fiziksel prototiple aynı davranır"
Gerçek dünyada sensör gecikmesi, aktüatör sürtünmesi, kablo gürültüsü, sıcaklık sürüklenmesi ve kuantizasyon hatası simülasyonda çoğunlukla eksiktir. Bu **"sim-to-real" boşluğu** donanım-döngüde (HIL) testler ve saha pilotlarıyla kapatılmalıdır.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Siber-Fiziksel Sistemler* için hibrit dinamik, Nyquist sınırı, PID kontrolü, faz payı, WCET, RMS çizelgeleme, Liu–Layland sınırı, öncelik ters çevirme, edge vs cloud kontrol, dijital ikiz, fiziksel değişmez ve fail-safe kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Yukarıdaki ağ gecikmesi örneğinde kontrol döngüsünün geçiş frekansı $\omega_c = 50\,\mathrm{rad/s}$ olan daha hızlı bir drone motor kontrolüne geçtiğinde $\tau_{\max}$ sınırının kaç milisaniyeye düşeceğini hesaplayıp neden Wi-Fi/bulut kullanılamayacağını açıklayın.
3. **Başlangıç Problemi:** $n = 4$ görev için Liu–Layland yeterlilik sınırını ($4(2^{1/4}-1)$) hesaplayın ve periyotları $10, 20, 40, 80\,\mathrm{ms}$ (harmonik) olan görevlerde gerçekte %100 kullanımın neden mümkün olabileceğini araştırın.
4. **Literatür Özeti:** E. A. Lee & S. A. Seshia'nın *Introduction to Embedded Systems* kitabının ilk bölümünü okuyup 300 kelimelik eleştirel özet hazırlayın.

---

## 7. Öz Değerlendirme Soruları

1. **Bir IoT sistemi ile tam anlamıyla bir Siber-Fiziksel Sistem (CPS) arasındaki temel mimari vurgu farkı nedir?**  
   *İpucu:* IoT ağırlıklı olarak veri toplama ve bağlanabilirliğe odaklanırken CPS katı zamanlamalı kapalı çevrim fiziksel kontrol ve emniyeti merkeze alır.
2. **Liu–Layland teoremine göre $n \to \infty$ sayıda görev için garantili RMS kullanım sınırı yaklaşık yüzde kaçtır?**  
   *İpucu:* $\ln 2 \approx 0.693$ ($\%69.3$).
3. **Ağ gecikmesi ($\tau$) bir PID kontrol döngüsünde neden salınıma ve kararsızlığa yol açar?**  
   *İpucu:* Gecikme, frekans alanında $-\omega \tau$ kadar faz kaybı ekleyerek sistemin faz payını eritir.
4. **Kriptografik olarak şifrelenmiş bir otonom araç sisteminde sensör yanıltma (spoofing) saldırısı nasıl savuşturulabilir?**  
   *İpucu:* Çoklu sensör füzyonu (kamera+radar+IMU) ve fiziksel model/Kalman filtresi tabanlı tutarlılık denetimi.
5. **Ağ tamamen koptuğunda kritik bir CPS'te (ör. tıbbi pompa, akıllı şebeke) nasıl bir tasarım ilkesi devreye girmelidir?**  
   *İpucu:* Yerel özerklik (edge fallback) ve önceden tanımlanmış güvenli duruş durumu (fail-safe).

---

## Kaynakça

- **E. A. Lee & S. A. Seshia** — *Introduction to Embedded Systems: A Cyber-Physical Systems Approach* (2. Baskı, MIT Press, 2017): Alanın kurucu ders kitabı.
- **K. J. Åström & R. M. Murray** — *Feedback Systems: An Introduction for Scientists and Engineers* (2. Baskı, Princeton University Press): Kontrol kuramı ve faz payı kanonu.
- **C. L. Liu & J. W. Layland** — *Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment* (Journal of the ACM, 1973).
- **R. Baheti & H. Gill** — *Cyber-physical Systems* (The Impact of Control Technology, IEEE CSS, 2011).
- **N. G. Leveson** — *Engineering a Safer World: Systems Thinking Applied to Safety* (MIT Press, 2012): CPS emniyet mühendisliği yaklaşımı.
