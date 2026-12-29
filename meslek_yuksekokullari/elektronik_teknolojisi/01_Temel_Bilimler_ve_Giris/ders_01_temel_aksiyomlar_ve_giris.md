[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Elektronik Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Elektronik Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Elektronik Teknolojisi** programını ayakta tutan temel devre yasalarını (Ohm, Kirchhoff ve güç bağıntıları), RC zaman sabiti davranışını, lehimleme ve ESD (elektrostatik deşarj) güvenliğini ve sistematik arıza teşhisi aksiyomlarını inceler. Kademe 02–04 arasındaki analog/dijital elektronik, mikrodenetleyiciler, PCB tasarımı, güç elektroniği ve ölçme teknikleri dersleri bu kuramsal temel üzerine inşa edilir.

---

## 1. Disiplinin Doğası ve Epistemik Çekirdek İlkeler

Elektronik teknolojisi; algılayıcılardan aldığı zayıf fiziksel sinyalleri işleyen, güç kaynaklarını düzenleyen, haberleşme hatlarını yöneten ve otomasyon kararlarını gerçek dünyada harekete geçiren devre ve sistemlerin tasarım, üretim, test ve bakım bilimidir. Bir elektronik teknikerinin ayırt edici gücü, yalnızca devre şemasını okumak değil; bir kart çalışmadığında osiloskop ve multimetreyle rastgele tahmin yürütmeden **ölçülebilir fiziksel kanıtlar** üzerinden kök nedene ulaşmaktır.

Bu disiplin üç epistemik çekirdek ilke üzerinde durur. İlki **güvenli atölye ve İSG kültürüdür**. Şebeke gerilimiyle (230 V AC) çalışan güç kaynaklarında izolasyon trafosu, kilitleme-etiketleme (LOTO) ve yüksek voltajlı kondansatörlerin boşaltılması; düşük voltajlı hassas entegrelerde ise ESD bilekliği ve topraklı çalışma matı zorunludur. Ayrıca lehim dumanı aspirasyonu ve gözlük kullanımı uzun vadeli iş sağlığını korur. İkinci ilke **ölçüm, arıza teşhisi ve kalibrasyondur**. Ölçü aletinin kendisinin devreye yük etkisi yaratabileceği unutulmaz; direnç ve süreklilik ölçümleri daima **enerjisiz** devrede yapılır. Üçüncü ilke ise **standartlara uygun üretim ve lehim kalitesidir**. Baskı devre (PCB) montajı, IPC-A-610 lehim kabul ölçütleri, teknik resim ve kalite kontrol kayıtları eksiksiz biçimde uygulanır.

<!-- uaos:gorsel -->
![Lehimleme](../../../assets/lessons/soldering.webp)

> **🔎 Kavram Odağı · Lehimleme** — Lehimleme iki ya da daha fazla sayıda metal parçanın, görece düşük erime sıcaklığına sahip bir dolgu metali eritilip bağlantı yerine akıtılarak, tutturulması işlemidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Lehimleme)
>
> *Görsel: U.S. Air Force photo by Airman Jessica Struble · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Desoldering.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Devre Modelleri ve Elektronik Aksiyomları

### 2.1 Ohm Yasası ve Elektriksel Güç Bağıntısı
Doğrusal bir direnç elemanının uçları arasındaki gerilim ($V$), üzerinden geçen akım ($I$) ve direnç değeri ($R$) arasındaki temel ilişki şöyledir:

$$V = I \cdot R, \quad P = V \cdot I = I^2 R = \frac{V^2}{R}$$

Her elektronik bileşenin maksimum güç sınırı (örneğin `0.25 W` karbon/metal film direnç) vardır. Pratik tasarımda ısınma ve ömür güvenliği için bileşenler genellikle nominal güç sınırının **en fazla %50–60'ında** çalıştırılır.

### 2.2 Kirchhoff Yasaları (KCL ve KVL)
- **Kirchhoff Akım Yasası (KCL):** Bir düğüm noktasına giren akımların toplamı, o düğümden çıkan akımların toplamına eşittir ($\sum I_{\text{giren}} = \sum I_{\text{çıkan}}$). Yükün korunumu ilkesidir.
- **Kirchhoff Gerilim Yasası (KVL):** Herhangi bir kapalı devre gözü boyunca gerilim artışları ve düşüşlerinin cebirsel toplamı sıfırdır ($\sum V = 0$). Enerjinin korunumu ilkesidir.

### 2.3 RC Zaman Sabiti ($\tau$) ve Filtre Davranışı
Bir direnç ($R$) ile kondansatörün ($C$) oluşturduğu devrede şarj/deşarj hızı **zaman sabiti** $\tau = R \cdot C$ ile belirlenir. Kondansatör $1\tau$ sürede hedef gerilimin yaklaşık **%63.2'sine**, $5\tau$ sürede ise **%99.3'üne** (pratikte tam dolu/boş) ulaşır. Bu aksiyom güç kaynağı filtreleme, zamanlayıcı devreler ve buton titreşim önleme (*debouncing*) uygulamalarının temelidir.

| Ölçüm / İşlem | Doğru Bağlantı | Enerji Durumu | Tipik Başlangıç Hatası |
| :--- | :--- | :--- | :--- |
| **Gerilim (DC/AC)** | Ölçülecek elemana **paralel** | Enerjili | Probları akım soketinde unutmak (kısa devre!) |
| **Akım** | Devre yolunu keserek **seri** | Enerjili | Ampermetreyi kaynağa paralel bağlamak |
| **Direnç / Diyot Testi** | Bileşen uçlarına paralel | **Enerjisiz** | Enerjili veya yüklü kondansatörlü devrede ölçmek |
| **Lehimleme (THT/SMD)** | Havya ucu + ped + bacak birlikte | **Enerjisiz** | Havya yerine lehime dokunmak (soğuk lehim!) |

---

## 3. Kavramsal Arıza Teşhisi ve Üretim Akışı

Elektronik atölyesinde her arıza **5-Adım Arıza Teşhisi** disiplinini izler: **Güvenliği sağla (LOTO/ESD)** → **Belirtiyi ve fiziksel hasarı gözle** → **Şematikten yola çıkarak ölç** → **Kök nedeni onar** → **Yükte test edip kaydet**.

```mermaid
flowchart LR
    A["İş Emri, İSG, ESD ve LOTO"] --> B["Şematik ve Görsel İnceleme"]
    B --> C["Multimetre / Osiloskop Ölçümü"]
    C --> D["Onarım, Lehimleme veya Montaj"]
    D --> E["Yükte Fonksiyon Testi ve Kayıt"]
    E -->|"5S, Kalibrasyon ve Teslim"| A
```

---

## 4. Adım Adım Çözümlü Uygulama: LED Ön Direnci ve RC Zaman Sabiti Hesabı

**Problem A (Ohm Yasası ve Güvenli Güç Seçimi):** *$V_s = 12\text{ V DC}$ bir güç kaynağından, ileri yön gerilim düşümü $V_f = 2.0\text{ V}$ ve çalışma akımı $I = 20\text{ mA}$ ($0.02\text{ A}$) olan kırmızı bir LED güvenli şekilde çalıştırılacaktır. Seri bağlanması gereken direnç değerini ($R$), üzerinde harcanan gücü ($P_R$) ve seçilecek standart direnç watt değerini bulunuz.*

**Çözüm:**
1. KVL uyarınca direnç üzerindeki gerilim düşümü:
   $$V_R = V_s - V_f = 12 - 2.0 = 10.0\text{ V}$$
2. Ohm Yasası ile direnç hesabı:
   $$R = \frac{V_R}{I} = \frac{10.0\text{ V}}{0.02\text{ A}} = \mathbf{500\ \Omega}$$
   E24 standart serisinde bir üst güvenli değer **`510 Ω`** (veya `560 Ω`) seçilir; `510 Ω` seçildiğinde gerçek akım $I = 10 / 510 \approx 19.6\text{ mA}$ olur.
3. Direnç üzerinde harcanan güç:
   $$P_R = V_R \cdot I = 10.0 \times 0.0196 \approx \mathbf{0.196\text{ W}}$$
4. **Güvenli Watt Seçimi:** Harcanan güç `0.20 W` olduğu için standart `0.25 W` direnç sürekli çalışmada limitine (%78) yaklaşarak aşırı ısınır. Pratik emniyet payıyla **`0.5 W`** (yarım watt) direnç seçilmelidir.

**Problem B (RC Zaman Sabiti):** *Aynı atölyede bir zamanlayıcı devrede $R = 10\text{ k}\Omega$ ($10^4\ \Omega$) ve $C = 100\ \mu\text{F}$ ($10^{-4}\text{ F}$) seri bağlanırsa:*
$$\tau = R \cdot C = 10^4 \times 10^{-4} = 1.0\text{ s}$$
Kondansatör yaklaşık **1 saniyede** %63.2 şarj olur; **5 saniyede** ($5\tau$) tam dolu sayılır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Atölye ortamında sık görülen ilk yanılgı, **“soğuk lehim”in yalnızca estetik bir kusur olduğunu** sanmaktır. Mat, çatlak veya topaklanmış bir lehim eklemi ilk gün çalışıyor görünse bile yüksek direnç, titreşim altında kopma ve aralıklı (*intermittent*) arıza üretir; bu tür hatalar sahada teşhisi en zor problemlerdir.

İkinci yanılgı, **“yüksek gerilim olmasa bile devre bileşeni bozulmaz”** inancıdır. İnsan vücudunun hissetmediği 100–200 V'luk bir elektrostatik deşarj (ESD), modern CMOS/MOSFET ve mikrodenetleyici kapı oksitlerini anında delebilir; bu hasar bazen kartı hemen öldürür, bazen haftalar sonra rastgele arıza yaratır.

Üçüncü yanılgı ise **direnç ölçümünü devrenin içinde ve enerji açıkken yapmaktır**. Hem yanlış değer okunur (paralel bağlı diğer elemanlar ölçümü bozar) hem de multimetrenin ohm kademesi zarar görebilir.

---

## 6. Öz Değerlendirme Soruları

1. $5\text{ V DC}$ kaynaktan $V_f = 3.0\text{ V}$, $I = 15\text{ mA}$ çalışan mavi bir LED için gerekli seri direnç ve üzerinde harcanan güç kaçtır? *(İpucu: $V_R = 2.0\text{ V}$, $R = V_R / 0.015$.)*
2. Multimetre ile akım ölçmek isterken cihazı yanlışlıkla güç kaynağına **paralel** bağlamak neden sigortayı attırır veya kısa devre yaratır? *(İpucu: Ampermetrenin iç direnci çok düşüktür.)*
3. Bir RC devresinde $R = 47\text{ k}\Omega$ ve $C = 10\ \mu\text{F}$ ise zaman sabiti $\tau$ ve yaklaşık tam şarj süresi ($5\tau$) kaç saniyedir? *(İpucu: $\tau = 0.47\text{ s}$.)*
4. İyi bir lehim ekleminin (IPC-A-610 mantığıyla) görsel ve elektriksel üç temel özelliği nedir? *(İpucu: Parlak/pürüzsüz içbükey yüzey, tam ıslatma, düşük direnç.)*
5. Direnç üzerinde hesaplanan güç `0.21 W` olduğunda neden `0.25 W` yerine `0.5 W` direnç tercih edilir? *(İpucu: Isıl güvenlik payı ve uzun ömür.)*

---

## Kaynakça

- **R. L. Boylestad**, *Introductory Circuit Analysis*, Pearson.
- **P. Horowitz & W. Hill**, *The Art of Electronics*, Cambridge University Press.
- **C. K. Alexander & M. N. O. Sadiku**, *Fundamentals of Electric Circuits*, McGraw-Hill.
- **IPC**, *IPC-A-610 Acceptability of Electronic Assemblies*.
- **TSE / MEB Modülleri**, *Teknik Resim, Ölçme Bilgisi ve Temel Elektronik Atölyesi*.
- **M. Groover**, *Automation, Production Systems, and Computer-Integrated Manufacturing*, Pearson.
