[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Düşük İrtifa Teknolojisi ve İHA: Temel Aksiyomlar ve Kuramsal Giriş
### *Düşük İrtifa Teknolojisi ve İHA · Kademe 01 Ders ve Uygulama Modülü*

> *“Uçmak, yerçekimini inkâr etmek değil; fiziğin yasalarını kusursuz bir hassasiyetle yönetmektir.” — **Orville Wright***

Bu modül, **Düşük İrtifa Teknolojisi ve İHA** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm aerodinamik tasarım, itki-batarya bütçelemesi, otonom seyrüsefer ve insansız hava trafik yönetimi (UTM) dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Kontrollü motorlu uçuşun 1903'teki Wright kardeşler dönüm noktasından sonra havacılık mühendisliği uzun süre daha hızlı ve daha yüksek irtifa uçuşlarına odaklanmıştır. Ancak son yirmi yılda lityum-polimer (LiPo/Li-ion) bataryaların enerji yoğunluğunun artması, MEMS tabanlı ataletsel ölçüm birimlerinin (IMU) minyatürleşmesi, fırçasız elektrik motorlarının yaygınlaşması ve gömülü işlemcilerin gelişmesi, yaklaşık **yer seviyesinden $1000\text{–}3000\ \text{m}$ irtifaya kadar olan alt hava sahasını** yeni bir ekonomik ve teknolojik katmana dönüştürmüştür.

Bugün **düşük irtifa ekonomisi**; sabit kanatlı, döner kanatlı (multirotor) ve hibrit eVTOL insansız hava araçlarının (İHA) tarımsal hassas ilaçlamadan altyapı denetimine, afet haritalamadan acil tıbbi lojistiğe kadar pek çok görevi otonom olarak yürütmesini kapsar. Düşük irtifa uçuşunun kendine özgü güçlüğü, türbülanslı atmosferik sınır tabaka (ABL), kentsel rüzgâr koridorları, GNSS engellenmesi, yüksek engel yoğunluğu ve yerdeki üçüncü taraflar için oluşturduğu doğrudan çarpma riskidir.

---

## 1. Epistemik Çekirdek İlkeler

- **Ağırlık–İtki–Sürükleme Dengesi:** Her gram kütleyi taşıma/sürükleme oranı ($L/D$), disk yüklemesi ve özgül yakıt veya enerji tüketimi üzerinden gerekçelendirmek; kütle büyümesinin kartopu etkisini (*mass growth factor*) baştan kontrol etmek.
- **Uçuş Güvenliği, Hata Toleransı ve Yedeklilik:** Kritik aviyonik, sensör, batarya ve eyleyici bileşenlerinde tek nokta arızasına karşı çoklu yedeklilik (triple-modular redundancy) ve güvenli düşüş/eve dönüş (*fail-safe*) kipleri tasarlamak.
- **Sınır Tabaka ve Hava Sahası Farkındalığı:** Düşük irtifada rüzgâr kesmesi, ısı kaynaklı türbülans ve görünmez engellerle baş edebilecek durumsal farkındalık ile *algıla-ve-kaçın* (DAA) yeteneğini temel gereksinim kabul etmek.
- **Sertifikasyon ve İzlenebilir Doğrulama:** Her alt sistemi gereksinimden 6-DoF simülasyona, donanım-döngüde (HIL) testine ve kademeli uçuş testine uzanan V-model doğrulama zinciriyle (ör. SORA risk değerlendirmesi) onaylamak.

<!-- uaos:gorsel -->
![Kuadkopter](../../../assets/lessons/quadcopter.webp)

> **🔎 Kavram Odağı · Kuadkopter** — Kuadkopter veya kuadrotor, dört pervaneye sahip bir helikopter veya multicopterdir. Her ne kadar dört rotorlu helikopterler ve dönebilir kanatlı uçaklar uzun süredir deneysel olarak uçurulsa da, konfigürasyonu, modern insansız hava aracı veya insansız hava aracının gelişine kadar bir merak konusu olarak kaldı. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kuadkopter)
>
> *Görsel: Josh Sorenson · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Quadcopter_camera_drone_in_flight.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Tsiolkovsky Roket Denklemi
Genel havacılık ve yüksek hızlı/roket tahrikli sistemlerde itki ve hız değişimi ($\Delta v$) bütçesinin temel korunum bağıntısıdır:

$$\Delta v = I_{\mathrm{sp}} g_0 \ln\left(\frac{m_0}{m_f}\right)$$

Burada $I_{\mathrm{sp}}$ özgül itkiyi ($\text{s}$), $g_0 = 9.81\ \text{m/s}^2$ standart yerçekimi ivmesini, $m_0$ başlangıç ve $m_f$ yakıt sonrası kütleyi temsil eder.

### Breguet Menzil Bağıntısı ve Elektrikli İHA Uyarlaması
Yakıtlı pervaneli/jet hava araçlarında menzil ($R$), seyir hızı ($V$), özgül yakıt tüketimi ($c$) ve aerodinamik verimlilik ($L/D$) ile belirlenir:

$$R = \frac{V}{c}\frac{L}{D}\ln\left(\frac{W_i}{W_f}\right)$$

Elektrikli İHA'larda uçuş süresince kütle sabit kaldığından, batarya enerjisi ($E_{\text{bat}}$), sistem toplam verimi ($\eta_{\text{tot}}$) ve kullanılabilir deşarj derinliği ($\mathrm{DoD}$) üzerinden menzil şu biçime indirgenir:

$$R_{\text{elec}} = \eta_{\text{tot}} \cdot \mathrm{DoD} \cdot \frac{E_{\text{bat}}}{W}\left(\frac{L}{D}\right)$$

### Taşıma Kuvveti ve Döner Kanat Askıda Kalma (Hover) Gücü
Sabit kanatlı bir İHA'nın taşıma kuvveti dinamik basınç ($\frac{1}{2}\rho V^2$), kanat alanı ($S$) ve taşıma katsayısı ($C_L$) ile tanımlanır:

$$L = \frac{1}{2}\rho V^2 S C_L$$

Döner kanatlı (kuadkopter vb.) araçlarda ise momentum kuramına göre askıda kalmak için gereken ideal indüklenmiş güç, kalkış ağırlığı ($W = mg$), hava yoğunluğu ($\rho$) ve toplam rotor disk alanı ($A = n\pi r^2$) ile ilişkilidir:

$$P_{\text{ideal}} = \frac{W^{3/2}}{\sqrt{2\rho A}}$$

Bu bağıntı, neden aynı kütledeki geniş rotorlu araçların küçük rotorlu araçlardan çok daha düşük güçle havada kalabildiğini (düşük disk yüklemesi avantajını) açıklar.

| Platform Tipi | Tipik $L/D$ veya Verim | Havada Kalış / Menzil | Güçlü Yönü ve Başlıca Kısıtı |
| :--- | :--- | :--- | :--- |
| **Multirotor (Kuad/Hekza)** | Düşük (askıda kalma odaklı) | 20–55 dk, kısa menzil | Dikey iniş-kalkış, yüksek manevra; enerji tüketimi yüksek |
| **Sabit Kanatlı İHA** | Yüksek ($L/D \approx 10\text{–}20$) | 2–12+ saat, uzun menzil | Yüksek seyir verimliliği; pist veya mancınık gereksinimi |
| **Hibrit VTOL** | Orta-Yüksek ($L/D \approx 8\text{–}14$) | 1–4 saat, orta-uzun menzil | Pist gerektirmeyen uzun görev; ek motor/ağırlık cezası |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Görev Gereksinimleri"] --> B["Aerodinamik & Kütle Bütçesi"]
    B --> C["Yapı, İtki & Aviyonik"]
    C --> D["6-DoF Simülasyon & HIL"]
    D --> E["Rüzgar Tüneli & Uçuş Testi"]
    E -->|"Sertifikasyon"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Görev Boyutlandırma Atölyesi

**Problem:** Kalkış kütlesi $m = 4.0\ \text{kg}$ ($W = mg = 39.24\ \text{N}$) olan dört rotorlu bir keşif kuadkopteri, deniz seviyesinde ($\rho = 1.225\ \text{kg/m}^3$) askıda kalma testi yapacaktır. Her bir pervanenin yarıçapı $r = 0.18\ \text{m}$'dir. Sistemde kullanılan batarya $22.2\ \text{V}$ nominal gerilimli ve $10\ \text{Ah}$ kapasitelidir ($E_{\text{bat}} = 222\ \text{Wh}$). Güvenli iniş rezervi için kullanılabilir deşarj oranı $\mathrm{DoD} = 0.80$, rotor aerodinamik performans katsayısı (figure of merit) $\mathrm{FM} = 0.65$ ve motor-ESC elektriksel verimi $\eta_{\text{el}} = 0.82$ olarak verilmiştir. (a) Toplam disk alanını ve ideal hover gücünü bulunuz. (b) Gerçek elektriksel hover gücünü ve tahmini askıda kalma süresini hesaplayınız.

**Adım 1 — Toplam Disk Alanı ve İdeal Güç:**
Tek rotor alanı $A_1 = \pi r^2 = \pi (0.18)^2 \approx 0.1018\ \text{m}^2$. Dört rotor için toplam disk alanı:

$$A = 4 \times 0.1018 \approx 0.4072\ \text{m}^2$$

Momentum kuramından ideal indüklenmiş güç:

$$P_{\text{ideal}} = \frac{(39.24)^{3/2}}{\sqrt{2 \times 1.225 \times 0.4072}} = \frac{245.8}{\sqrt{0.9976}} \approx 246.1\ \text{W}$$

**Adım 2 — Gerçek Elektriksel Güç ve Aviyonik Yükü:**
Aerodinamik ve elektriksel kayıplar hesaba katıldığında itki sistemi gücü:

$$P_{\text{itki}} = \frac{P_{\text{ideal}}}{\mathrm{FM} \cdot \eta_{\text{el}}} = \frac{246.1}{0.65 \times 0.82} = \frac{246.1}{0.533} \approx 461.7\ \text{W}$$

Otopilot, telemetri ve kamera yükü için yaklaşık $P_{\text{aviy}} = 20\ \text{W}$ eklendiğinde toplam güç $P_{\text{top}} \approx 481.7\ \text{W}$ bulunur.

**Adım 3 — Tahmini Askıda Kalma Süresi:**
Kullanılabilir enerji: $E_{\text{kul}} = 222\ \text{Wh} \times 0.80 = 177.6\ \text{Wh}$.

$$t_{\text{hover}} = \frac{E_{\text{kul}}}{P_{\text{top}}} = \frac{177.6}{481.7} \approx 0.369\ \text{saat} \approx 22.1\ \text{dakika}$$

**Mühendislik Yorumu:** Yalnızca ideal güç kullanılsaydı yanıltıcı biçimde 43 dakika üzerinde bir süre öngörülecekti. Gerçekçi kayıplar ve %20 iniş rezervi uygulandığında uçuş süresi yarıya yakın düşer. Daha büyük pervane seçilerek disk alanı artırıldığında güç tüketimi $\propto A^{-1/2}$ oranında azalır ve görev süresi kayda değer ölçüde uzar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Daha Büyük Batarya Eklemek Her Zaman Uçuş Süresini Orantılı Artırır” Yanılgısı:** Batarya eklendikçe toplam ağırlık artar ve döner kanatta güç ihtiyacı $W^{3/2}$ ile büyür. Belirli bir eşikten sonra ek batarya kütlesi kendi taşıma maliyetini karşılayamaz hale gelir (azalan verim sınırı).
2. **İrtifa Artınca Uçuş Performansının Değişmediği Varsayımı:** Yüksek irtifada veya sıcak yaz günlerinde hava yoğunluğu ($\rho$) düşer; aynı taşıma kuvvetini üretmek için daha yüksek hız veya daha fazla rotor gücü gerekir.
3. **GNSS Her Zaman Güvenilirdir Varsayımı:** Kentsel kanyonlarda çoklu yansıma (multipath), köprü altlarında sinyal kaybı ve elektronik karıştırma (jamming/spoofing) yaygındır. Güvenli otonomi; IMU, barometre, optik akış ve görsel-ataletsel yedeklilik gerektirir.
4. **Sivil Hava Sahası Riskinin Yalnızca Uçuş Yüksekliğiyle Ölçülmesi:** Düşük irtifada yer riski (nüfus yoğunluğu, kritik altyapı, toplanma alanları) ve hava riski (helikopter koridorları, göçmen kuşlar) birlikte değerlendirilmelidir; SORA çerçevesi bu iki boyutu ayrı ayrı puanlar.

---

## 6. Öz Değerlendirme Soruları

1. Aynı kalkış kütlesine sahip iki kuadkopterden birinde pervane çapı %25 büyütülürse ideal hover gücü yaklaşık yüzde kaç azalır?
   *İpucu: Disk alanının çapın karesiyle ($A \propto d^2$), gücün ise $A^{-1/2} \propto d^{-1}$ ile ölçeklendiğini kullanınız.*
2. Sabit kanatlı bir elektrikli İHA'da batarya enerjisinin yarısını harcayarak menzil hesaplarken neden Breguet denklemindeki logaritmik terim ($\ln(W_i/W_f)$) yerine doğrusal terim kullanılır?
   *İpucu: Uçuş boyunca kütle kaybının sıfıra yakın olduğunu düşününüz.*
3. Yüksek sıcaklığa sahip bir yaz gününde ($38^\circ\text{C}$) deniz seviyesindeki bir İHA'nın azami kalkış performansı neden soğuk bir kış gününe ($5^\circ\text{C}$) kıyasla düşer?
   *İpucu: İdeal gaz yasasına göre yoğunluk-sıcaklık ilişkisini ($\rho \propto 1/T$) taşıma ve hover denklemlerine bağlayınız.*
4. Bir multirotorda batarya deşarj oranının %100 yerine %80 olarak sınırlandırılmasının iki temel teknik gerekçesi nedir?
   *İpucu: Rüzgâr/pas geçme güvenlik payı ve LiPo hücre ömrünü (derin deşarj hasarı) inceleyiniz.*
5. Düşük irtifa kent içi İHA operasyonlarında “yer riski sınıfı” (GRC) hangi iki ana parametreyle düşürülebilir?
   *İpucu: Kinetik çarpma enerjisinin (kütle-hız, paraşüt) azaltılması ve uçuş rotasının nüfussuz koridorlardan geçirilmesini düşününüz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Düşük İrtifa Teknolojisi ve İHA* için en az 12 temel kavramı (disk yüklemesi, $L/D$, $\mathrm{FM}$, SORA, DAA, UTM, 6-DoF, HIL, ABL, GNSS-denied, kütle büyüme katsayısı, DoD) birbirine bağlayan bir sistem şeması çizin.
2. **Duyarlılık Analizi:** Yukarıdaki kuadkopter örneğinde yük kütlesi $0.8\ \text{kg}$ artırıldığında ($m = 4.8\ \text{kg}$) yeni hover gücünü ve uçuş süresini hesaplayarak yorumlayın.
3. **Platform Seçim Matrisi:** Tarımsal haritalama ($200\ \text{ha}$), bina cephesi denetimi ve $40\ \text{km}$ tıbbi kargo görevleri için multirotor, sabit kanat ve hibrit VTOL seçeneklerini gerekçelendirerek karşılaştırın.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinin ilgili bölümünü okuyup 300 kelimelik yapılandırılmış özet çıkarın.

---

## Kaynakça

- **John D. Anderson** — *Introduction to Flight & Fundamentals of Aerodynamics*, McGraw Hill.
- **Daniel P. Raymer** — *Aircraft Design: A Conceptual Approach*, AIAA.
- **Robert C. Nelson** — *Flight Stability and Automatic Control*, McGraw Hill.
- **Howard D. Curtis** — *Orbital Mechanics for Engineering Students*, Butterworth-Heinemann.
- **G. D. Padfield** — *Helicopter Flight Dynamics* / **J. G. Leishman** — *Principles of Helicopter Aerodynamics*, Cambridge University Press.
- **JARUS** — *Specific Operations Risk Assessment (SORA)* Kılavuzu.
