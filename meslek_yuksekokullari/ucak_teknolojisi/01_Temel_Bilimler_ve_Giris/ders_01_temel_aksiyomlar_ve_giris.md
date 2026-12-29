[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Uçak Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Uçak Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Havacılıkta kurallar mürekkeple değil, geçmişten çıkarılmış güvenlik dersleriyle yazılmıştır; bir cıvatanın torku, bir uçağın kaderidir.” — **Orville Wright***

Bu modül, **Uçak Teknolojisi** disiplinini ayakta tutan temel aksiyomları, aerodinamik ve yapısal prensipleri, hidrolik-elektrik sistem yasalarını ve uçuşa elverişlilik (airworthiness) bakım kültürünü tanıtmaktadır. Hava araçları, yüksek güvenlik katsayılarının aşırı ağırlık kısıtıyla çatıştığı en katı mühendislik sistemleridir. Yerde yapılan bir hatayı havada telafi etme imkânı sınırlı olduğundan, Kademe 02–04 arasındaki gövde-motor bakımı, aviyonik, gaz türbinleri ve EASA/SHGM mevzuatı dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Uçak teknolojisinin epistemolojisi, **"minimum ağırlıkla maksimum güvenilirlik"** ve **"sıfır belirsizlikli bakım"** ilkeleri üzerine oturur. Kara taşıtlarında arıza anında sağa çekip durmak mümkündür; havacılıkta ise uçak sürekli bir akışkan ortamda dengede tutulmak zorundadır. Bu nedenle disiplin üç temel çekirdek ilkeyle yönetilir.

Birinci ilke **insan faktörleri (Human Factors), LOTO ve bakım emniyeti kültürüdür**. Hangarda çalışan teknisyen için yorgunluk, zaman baskısı, dikkat dağınıklığı ve varsayımda bulunma ("kirli düzine / Dirty Dozen") en az mekanik aşınma kadar büyük risk kaynağıdır. Yüksek basınçlı hidrolik hatlar ($3\,000\;\text{psi}$), jet yakıtı buharları, dönen pervaneler ve enerji verilmiş aviyonik baralar üzerinde çalışırken kilitleme-etiketleme (LOTO), emniyet pimleri ve alet kontrolü (FOD — yabancı madde hasarı önleme) zorunludur.

İkinci ilke **onaylı teknik dokümana (AMM/SRM/IPC) mutlak sadakattir**. Havacılıkta hafızadan iş yapmak kesinlikle yasaktır. Her tork değeri, kablo kelepçe aralığı, sızdırmazlık macunu süresi ve perçin toleransı güncel Bakım El Kitabı (AMM) üzerinden okunur, kalibre edilmiş ölçüm cihazlarıyla (tork anahtarı, mikrometre, multimetre, boroskop) uygulanır ve çift imza/bağımsız kontrolle (RII — Required Inspection Item) onaylanır.

Üçüncü ilke **sistematik arıza teşhisi ve yedeklilik (redundancy) bilincidir**. Modern hava araçlarında uçuş kumandaları, hidrolik hatlar ve elektrik jeneratörleri çoklu yedekli tasarlanır. Bir göstergedeki anomalinin gerçek bir mekanik arıza mı yoksa sensör/kablo kopukluğu mu olduğu, 5-adımlı arıza teşhis döngüsüyle ve izlenebilir bakım kayıtlarıyla doğrulanır.

<!-- uaos:gorsel -->
![Hangar](../../../assets/lessons/hangar.webp)

> **🔎 Kavram Odağı · Hangar** — Hangar, uçak veya uzay araçlarını barındırmak için kullanılan kapalı bir yapıdır. Hangarlar, metal, ahşap ve betondan yapılmakta olup hava taşıtlarını hava ve doğrudan güneş ışığından korumak ile onarım, imalat, montaj ve barındırmak için kullanılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hangar)
>
> *Görsel: Hangar.jpeg: created by NASA / derivative work: Malyszkz · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hangar.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Bir hava aracının havada kalışı, yüzeylerin kumanda edilmesi ve elektrik/aviyonik sistemlerin beslenmesi üç temel fiziksel bağıntı ailesiyle açıklanır.

### 2.1. Aerodinamik Taşıma Denklemi ve Bernoulli İlkesi

Bir kanat kesitinin (airfoil) etrafındaki hava akışından doğan taşıma kuvveti ($L$), hava yoğunluğuna ($\rho$), gerçek hava hızının karesine ($V^2$), kanat alanına ($S$) ve hücum açısıyla değişen taşıma katsayısına ($C_L$) bağlıdır:

$$L = \frac{1}{2} \rho V^2 S C_L$$

Düz ve sabit irtifalı uçuşta $L = W$ (ağırlık) ve $T = D$ (itki = sürükleme) dengesi sağlanır. Hızın yarıya düşmesi taşıma kuvvetini dörtte bire indireceğinden, kritik hücum açısı aşıldığında akım ayrılması (stall) başlar.

### 2.2. Pascal İlkesi ve Uçak Hidrolik Aktüatörleri

Uçuş kumanda yüzeyleri (aileron, elevator, rudder) ve iniş takımları genellikle $3\,000\;\text{psi}$ ($\approx 207\;\text{bar}$) basınçlı hidrolik sistemlerle çalıştırılır. Kapalı sistemde basınç her yöne eşit iletilir:

$$\frac{F_1}{A_1} = \frac{F_2}{A_2} \implies F_{\text{çıkış}} = P \cdot A_{\text{piston}}$$

### 2.3. Ohm ve Güç Yasası ($28\text{ V DC}$ / $115\text{ V AC}$)

Hava araçlarının birincil DC baraları genellikle $28\text{ V DC}$, ana AC baraları ise ağırlık tasarrufu amacıyla yüksek frekanslı $115\text{ V AC} / 400\;\text{Hz}$ standardındadır. Devre arıza ve kablo kesit kontrolleri şu bağıntılarla yapılır:

$$V = I \cdot R, \qquad P = V \cdot I = I^2 R$$

Kablo direnci kaynaklı gerilim düşümü $\Delta V = I \cdot R_{\text{kablo}}$, havacılık standartlarında kritik yükler için besleme geriliminin belirli bir yüzdesinin (tipik olarak $28\text{ V DC}$ sistemde $1\;\text{V}$) altında tutulmalıdır.

| Sistem / Yasa | Biçimsel Bağıntı | Standart Havacılık Değeri | Kritik Arıza / Güvenlik Sınırı |
| :--- | :--- | :--- | :--- |
| Taşıma Kuvveti | $L = \frac{1}{2}\rho V^2 S C_L$ | $L = W$ (düz uçuş) | Stall (kritik hücum açısı aşımı) |
| Hidrolik Kuvvet | $F = P \cdot A$ | $3\,000\;\text{psi}$ ($\approx 207\;\text{bar}$) | İç/dış kaçak, hava kilidi |
| DC Elektrik Barası | $V = IR$, $P = VI$ | $28\text{ V DC}$ (batarya/TR) | Aşırı gerilim düşümü, kısa devre |
| FOD & Tork Disiplini | Sıfır yabancı madde + kalibre tork | AMM tolerans aralığı | Motor yutması, yorulma gevşemesi |
| 5-Adım Arıza Teşhisi | Güvenlik → Gözlem → Ölç → Onar → Test | RII çift kontrol onayı | Tekrarlı arıza, uçuşa elverişsizlik |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Hangar içi hat veya üs bakım operasyonu, iş emrinin açılmasından uçuşa elverişlilik sertifikasının (CRS — Certificate of Release to Service) imzalanmasına kadar katı bir denetim zinciriyle ilerler.

```mermaid
flowchart LR
    A["İş Emri, AMM Kontrolü & LOTO"] --> B["Emniyet Pimleri & Görsel/FOD Muayene"]
    B --> C["Ölçüm & 5-Adım Arıza Teşhisi"]
    C --> D["Onarım, Parça Değişimi & Kalibre Tork"]
    D --> E["Fonksiyon / Sızdırmazlık Testi & RII"]
    E --> F["Alet Sayımı, Kayıt & CRS İmza"]
    E -->|"Limit Dışı Sonuç"| C
```

---

## 4. Adım Adım Çözümlü Örnek: Taşıma Kuvveti, Hidrolik Aktüatör ve $28\text{ V DC}$ Hat Kontrolü

**Vaka Tanımı:** Hangarda bakım sonrası kontrol edilen küçük bir eğitim/genel havacılık uçağı için üç temel mühendislik doğrulaması yapılmaktadır: (a) Uçağın toplam kütlesi $m = 1\,200\;\text{kg}$ ($g = 9{,}81\;\text{m/s}^2$), kanat alanı $S = 16\;\text{m}^2$, deniz seviyesi hava yoğunluğu $\rho = 1{,}225\;\text{kg/m}^3$ ve seyir hızı $V = 60\;\text{m/s}$ ($216\;\text{km/saat}$) ise düz uçuşta gereken taşıma katsayısı ($C_L$) nedir? (b) Hidrolik iniş takımı aktüatöründe sistem basıncı $P = 207\;\text{bar}$ ($20{,}7\;\text{MPa}$) ve piston çapı $d = 50\;\text{mm}$ ($0{,}05\;\text{m}$) ise üretilen teorik kuvvet nedir? (c) $28\text{ V DC}$ barasından beslenen $P = 140\;\text{W}$ gücündeki bir iniş lambasının çektiği akım ve gidiş-dönüş toplam kablo direnci $R_k = 0{,}15\;\Omega$ olduğunda kablo üzerindeki gerilim düşümü nedir?

**Adım 1 — Gerekli Taşıma Katsayısı ($C_L$):** Düz uçuşta $L = W = 1\,200 \times 9{,}81 = 11\,772\;\text{N}$ olmalıdır:
$$C_L = \frac{2L}{\rho V^2 S} = \frac{2 \times 11\,772}{1{,}225 \times 60^2 \times 16} = \frac{23\,544}{70\,560} \approx 0{,}334$$
Bu değer tipik bir seyir hücum açısına karşılık gelen güvenli bölgededir (stall öncesi $C_{L,\max}$ genellikle $1{,}4\text{–}1{,}8$ civarındadır).

**Adım 2 — Hidrolik Aktüatör Kuvveti (Pascal İlkesi):**
$$A = \frac{\pi (0{,}05)^2}{4} \approx 1{,}963 \times 10^{-3}\;\text{m}^2$$
$$F = P \cdot A = (20{,}7 \times 10^6\;\text{Pa}) \times (1{,}963 \times 10^{-3}\;\text{m}^2) \approx 40\,634\;\text{N} \approx 40{,}6\;\text{kN}$$
Yalnızca $5\;\text{cm}$ çapındaki küçük bir piston, yaklaşık $4{,}1\;\text{ton}$ kuvveti anında üretebilmektedir.

**Adım 3 — $28\text{ V DC}$ Akım ve Gerilim Düşümü:**
$$I = \frac{P}{V} = \frac{140}{28} = 5{,}0\;\text{A}$$
$$\Delta V = I \cdot R_k = 5{,}0 \times 0{,}15 = 0{,}75\;\text{V}$$
Lambanın uçlarına ulaşan gerçek gerilim $28 - 0{,}75 = 27{,}25\;\text{V}$ olur ve bu düşüm tipik $1\;\text{V}$ limitinin altındadır.

**Yorum:** Aynı iniş lambası hattında oksitlenme veya gevşek terminal nedeniyle direnç $0{,}15\;\Omega$'dan $0{,}50\;\Omega$'a çıkarsa gerilim düşümü $2{,}5\;\text{V}$'ye yükselir ve bağlantı noktasında $P_{\text{kayıp}} = I^2 R = 12{,}5\;\text{W}$ yerel ısınma oluşarak yangın riski doğurur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Havacılık eğitiminde yaygın bir yanılgı, **"uçakların yalnızca Bernoulli ilkesi nedeniyle uçtuğunu"** ve üst yüzeydeki havanın alt yüzeydeki havayla aynı anda firar kenarında buluşmak zorunda olduğunu söyleyen "eşit geçiş süresi" mitidir. Gerçekte üst yüzeydeki akım çok daha hızlı hareket eder; taşıma kuvveti basınç farkı, sirkülasyon ve Newton’un üçüncü yasası (havanın aşağı doğru yönlendirilmesi) birlikte düşünülerek doğru açıklanır.

İkinci yanılgı, **"yüksek tork daha sağlam bağlantı sağlar"** düşüncesidir. Alüminyum ve kompozit uçak yapılarında aşırı sıkılan bir cıvata veya somun, dişi sıyırarak ya da yüksek ön gerilmeyle mikro çatlak başlatarak uçuş sırasında titreşim altında kopmaya (yorulma kırılmasına) yol açar. Üçüncü yanılgı ise "küçük bir vida veya rondelanın motor dışında bir şey yapmayacağı" ihmalidir; oysa tek bir metal parça (FOD), türbin kanatçıklarına çarpıp zincirleme arıza yaratabilir veya uçuş kumanda kablosunu kilitleyebilir.

---

## 6. Öz Değerlendirme Soruları

1. Düz uçuşta hız $V$'den $0{,}5V$'ye düşürülürse aynı ağırlığı taşımak için $C_L$ katsayısının kaç katına çıkması gerekir?  
   *İpucu:* Taşıma denklemindeki $V^2$ çarpanını kullanarak oran kurun.
2. Yüksek basınçlı ($3\,000\;\text{psi}$) bir hidrolik hattındaki çok ince bir sızıntıya neden asla çıplak elle dokunulmamalıdır?  
   *İpucu:* Sıvı jetinin yüksek hız ve enerji yoğunluğunu deri altı enjeksiyon yaralanması açısından değerlendirin.
3. Bir $28\text{ V DC}$ devresinde sigorta/devre kesici (circuit breaker) attığında arızayı araştırmadan tekrar tekrar kurmaya (resetlemeye) çalışmak neden yasaktır?  
   *İpucu:* Kısa devre akımının ($P = I^2 R$) kablo demeti yangınına yol açma riskini açıklayın.
4. Havacılık bakımında kullanılan "alet sayımı" (tool control) ve "emniyet teli" (safety wire) uygulamaları hangi riski bertaraf eder?  
   *İpucu:* FOD ve titreşim kaynaklı gevşeme kavramlarını eşleştirin.
5. AMM prosedüründe "kalibre edilmiş tork anahtarı" kullanımının yanında neden son kalibrasyon tarihinin kontrolü de zorunludur?  
   *İpucu:* Yay yorulması ve ölçüm sapmasının uçuşa elverişliliğe etkisini tartışın.

---

## Kaynakça

1. Federal Aviation Administration (FAA). *Aviation Maintenance Technician Handbook — General* (FAA-H-8083-30A).
2. Anderson, J. D. (2017). *Introduction to Flight* (8th ed.). McGraw-Hill.
3. Kroes, M. J., Wild, T. W., Bent, R. D., & McKinley, J. L. (2013). *Aircraft Powerplants* (8th ed.). McGraw-Hill.
4. Boylestad, R. L. (2016). *Introductory Circuit Analysis* (13th ed.). Pearson.
5. EASA / SHGM. *Part-66 / SHT-66 Hava Aracı Bakım Personeli Temel Bilgi Modülleri ve Part-145 Kuralları*.
