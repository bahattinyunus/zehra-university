[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Diyaliz: Temel Aksiyomlar ve Kuramsal Giriş
### *Diyaliz · Kademe 01 Ders ve Uygulama Modülü*

> *“Sağlıkta mükemmeliyet, her ölçümün, her kaydın ve her sterilizasyon adımının kusursuz tekrarındadır.” — **Florence Nightingale***

Bu modül, **Diyaliz** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir. Kronik veya akut böbrek yetmezliği olan hastaların yaşamı, her seansta litrelerce kanın vücut dışına alınıp yarı geçirgen bir zar üzerinden arıtıldığı ve tekrar hastaya döndürüldüğü ekstrakorporeal dolaşım sisteminin kusursuz yönetilmesine bağlıdır. Bu nedenle diyaliz teknikeri; fizyoloji, taşınım mekaniği, su arıtma kimyası, vasküler erişim bakımı ve enfeksiyon kontrolünü eksiksiz bir klinik protokol disiplini içinde birleştirir.

---

## 1. Epistemik Çekirdek İlkeler

Güvenli ve etkin bir diyaliz ünitesinin üç temel ilkesi vardır:

- **Protokol Sadakati ve Hasta Güvenliği:** Cihaz kalibrasyonu, diyalizat iletkenlik/sıcaklık kontrolü, heparin dozu, ultrafiltrasyon (UF) hedefi ve çift kimlik teyidinde sıfır hata kültürü. Yanlış hasta veya yanlış diyalizör bağlantısı gibi "hiç olmaması gereken olaylar" (never events) kontrol listeleriyle engellenir.
- **Asepsi, Sterilizasyon ve Biyogüvenlik:** Hemodiyaliz üniteleri kan yoluyla bulaşan enfeksiyonlar (Hepatit B, Hepatit C, HIV) ve bakteriyel sepsis açısından yüksek riskli alanlardır. El hijyeni, KKD, kateter/fistül asepsisi, tek kullanımlık/uygun dezenfeksiyon protokolleri ve serolojik izolasyon enfeksiyon zincirini kırar.
- **Hekim ve Ekiple Eşgüdüm:** Kuru ağırlık değişiklikleri, intradiyalitik hipotansiyon, kas krampları, hemoliz veya hava embolisi şüphesi gibi kritik belirtileri anında tanıyarak hekimi bilgilendirmek ve HBYS/seans takip formuna eksiksiz kaydetmek.

<!-- uaos:gorsel -->
![Hemodiyaliz](../../../assets/lessons/hemodialysis.webp)

> **🔎 Kavram Odağı · Hemodiyaliz** — Tıpta, hemodiyaliz, fistül, greft ya da kateter adı verilen uygun bir vasküler giriş yolu kullanılarak hastadan alınan kanın, bir makine ve pompa yardımıyla diyalizör adı verilen bir süzgeçten (yapay böbrek) geçirilirken sıvı ve solüt içeriğini düzenleyerek hastaya geri verilmesine verilen addır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hemodiyaliz)
>
> *Görsel: Wikimedia Commons · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hemodialysismachine.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Hemodiyalizin çalışma mantığı, doğal böbrek nefronunun süzme işlevini üç fiziksel mekanizmayla taklit etmeye dayanır.

### Difüzyon ve Ultrafiltrasyon (Taşınım Aksiyomları)
**Difüzyon**, üre ve potasyum gibi küçük moleküllü çözünmüş maddelerin (solütlerin) yarı geçirgen membran üzerinden yüksek konsantrasyondan (kan) düşük konsantrasyona (diyalizat) geçmesidir. Diyalizörde kan ve diyalizat birbirine **ters akım (counter-current)** yönünde akar; böylece membran boyunca konsantrasyon farkı maksimum tutulur. **Ultrafiltrasyon (UF)** ise kan ile diyalizat kompartmanı arasındaki hidrostatik basınç farkı (transmembran basıncı — $\text{TMP}$) yardımıyla hastadaki fazla sıvının çekilmesidir:

$$Q_{\text{UF}} = K_{\text{UF}} \cdot \text{TMP}$$

Burada $K_{\text{UF}}$ diyalizörün ultrafiltrasyon katsayısını ($\text{mL/(saat}\cdot\text{mmHg)}$), $\text{TMP}$ ise mmHg cinsinden transmembran basıncını ifade eder.

### Diyaliz Yeterliliği ($Kt/V$) ve Beş Doğru Kuralı
Seansın etkinliği üre klirensi ($K$), tedavi süresi ($t$) ve hastanın toplam vücut suyu hacmi ($V$) oranıyla ölçülür:

$$\text{Diyaliz Dozu} = \frac{K \cdot t}{V}$$

Klinik uygulamada **Beş Doğru Kuralı** (doğru hasta, doğru işlem/diyalizör/ilaç, doğru doz/UF hedefi, doğru zaman, doğru kayıt) her seansın vazgeçilmez güvenlik kilididir. Ayrıca **enfeksiyon zinciri** (kaynak → bulaş yolu → duyarlı konak) halkalarından en az birinin kesilmesi bulaşı önler. Girişimsel görüntüleme veya taşınabilir röntgen gerektiğinde mesafenin karesiyle azalan radyasyon korunması (ALARA: $I_2 = I_1 (d_1/d_2)^2$) dikkate alınır.

| Parametre / Bileşen | Temel Görevi | Tipik İzlem / Kontrol | Olası Sapma ve Klinik Risk |
| :--- | :--- | :--- | :--- |
| **Vasküler Erişim (AV Fistül)** | Yeterli kan akımı ($Q_b$) sağlamak | Tril/üfürüm palpasyonu, enfeksiyon kontrolü | Tromboz, stenoz, kanama, enfeksiyon |
| **Su Arıtma Sistemi (RO)** | Diyalizatı ultra saf suyla hazırlamak | İletkenlik, sertlik, klor/kloramin, endotoksin | Hemoliz (kloramin), ateş reaksiyonu (endotoksin) |
| **Diyalizör (Yapay Böbrek)** | Solüt ve sıvı değişimini yürütmek | Yüzey alanı, akı (high/low-flux), priming | Pıhtılaşma, kan kaçağı, membran reaksiyonu |
| **Diyalizat (Asit + Bikarbonat)** | Elektrolit ve asit-baz dengesini sağlamak | İletkenlik ($\sim 13{,}5$–$14{,}5\ \text{mS/cm}$), sıcaklık ($36$–$37\,^\circ\text{C}$) | Hiponatremi/hipernatremi, termal hemoliz |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Çift Kimlik, Kilo & İstem Kontrolü"] --> B["Su Arıtma, Cihaz Testi & Priming"]
    B --> C["Aseptik Bağlantı & Seans Başlatma"]
    C --> D["Vital, TMP, Kan Akımı & UF İzlem"]
    D --> E["Seans Sonlandırma, Kan İadesi & Kayıt"]
    E -->|"Komplikasyon / Alarm"| F["Müdahale & Hekime Bildirim"]
```

Seans öncesi cihaz testinin ve priming (hava çıkarma ve serum fizyolojikle yıkama) işleminin eksiksiz tamamlanması, seans sırasında hava embolisi veya sterilizasyon artığı reaksiyonlarını önleyen en kritik adımdır.

---

## 4. Adım Adım Çözümlü Uygulama Senaryosu

**Senaryo:** Kronik hemodiyaliz programındaki bir hastanın kuru ağırlığı **70,0 kg** olarak belirlenmiştir. Hasta seans öncesi tartıldığında **73,2 kg** gelmiştir. Seans sırasında yıkama/kan iadesi ve ilaç uygulaması için toplam **0,4 L (400 mL)** sıvı verileceği öngörülmektedir. Planlanan seans süresi **4 saattir**. Diyalizörün $K_{\text{UF}}$ değeri **$10\ \text{mL/(saat}\cdot\text{mmHg)}$**'dir. Ayrıca hastanın seans sonu hedefi için üre klirensi $K = 220\ \text{mL/dk}$ ve vücut sıvı hacmi $V = 40\ \text{L}$ varsayılsın.

**Adım 1 — Net Ultrafiltrasyon (UF) Hedefi ve Saatlik UF Hızı:**
İnterdiyalitik ağırlık artışı: $73{,}2 - 70{,}0 = 3{,}2\ \text{kg} \approx 3.200\ \text{mL}$.
Seans içi verilen sıvı eklendiğinde toplam çekilecek sıvı:
$$\text{Toplam UF} = 3.200 + 400 = 3.600\ \text{mL}$$
Saatlik UF hızı:
$$Q_{\text{UF}} = \frac{3.600\ \text{mL}}{4\ \text{saat}} = 900\ \text{mL/saat}$$
Hastanın kilosuna göre saatlik UF oranı: $900 / 70 \approx 12{,}9\ \text{mL/(kg}\cdot\text{saat)}$. (Klinik olarak güvenli üst sınır genellikle $10$–$13\ \text{mL/(kg}\cdot\text{saat)}$ kabul edilir; bu nedenle kan basıncı yakından izlenmelidir.)

**Adım 2 — Yaklaşık Transmembran Basıncı ($\text{TMP}$):**
$$\text{TMP} = \frac{Q_{\text{UF}}}{K_{\text{UF}}} = \frac{900}{10} = 90\ \text{mmHg}$$

**Adım 3 — Yaklaşık $Kt/V$ Kontrolü:**
Süre $t = 4 \times 60 = 240\ \text{dk}$, $K = 0{,}220\ \text{L/dk}$ alındığında:
$$\frac{K \cdot t}{V} = \frac{0{,}220 \times 240}{40} = \frac{52{,}8}{40} = 1{,}32$$
(Haftada 3 seans için genel kabul gören hedef $spKt/V \ge 1{,}2$–$1{,}4$ bandındadır.)

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Diyaliz suyu içme suyu kalitesindeyse yeterlidir."** Kesinlikle yanlıştır. Haftada yaklaşık 360–450 litre diyalizatla temas eden bir hastada musluk suyundaki eser kloramin, alüminyum veya endotoksin bile ölümcül hemolize ve pirojenik reaksiyona yol açar. Çok aşamalı ters ozmoz (RO) ve günlük su testi zorunludur.
- **"Hastadan ne kadar hızlı sıvı çekilirse seans o kadar başarılı olur."** Yanlıştır. Plazma yeniden dolum hızını aşan agresif UF, intradiyalitik hipotansiyona, miyokard iskemisine, krampa ve kalıcı böbrek/fistül hasarına neden olur.
- **"Fistüllü koldan tansiyon ölçmek veya kan almak sakıncasızdır."** Yanlıştır. AV fistül bulunan kola manşon takmak veya damar yolu açmak tromboz ve erişim kaybına yol açar; hastanın yaşam hattı olan fistül titizlikle korunmalıdır.
- **"Makine alarmını susturmak sorunu çözer."** Yanlıştır. Alarmlar (hava dedektörü, kan kaçağı, venöz basınç) yaşam kurtaran güvenlik bariyerleridir; kök neden doğrulanmadan alarm geçersiz kılınmaz.

---

## 6. Öz Değerlendirme Soruları

1. **Ters Akım İlkesi:** Hemodiyalizörde kan ve diyalizat neden aynı yönde değil de ters yönde akıtılır? *(İpucu: Membran boyunca konsantrasyon gradyanının korunmasını düşünün.)*
2. **İletkenlik Sapması:** Diyaliz makinesinin iletkenlik alarmı beklenmedik biçimde düşük değer gösteriyorsa hangi olası hazırlık hatası araştırılmalıdır? *(İpucu: Konsantre bidon bağlantısı veya su-konsantre karışım oranını kontrol edin.)*
3. **Kloramin Riski:** Su arıtma sistemindeki karbon filtrelerin düzenli değiştirilmemesi hastada hangi akut tabloyu tetikleyebilir? *(İpucu: Eritrosit yıkımı / hemoliz ilişkisini düşünün.)*
4. **UF Hızı Sınırı:** 60 kg kuru ağırlığındaki bir hastadan 4 saatte 4.000 mL sıvı çekilmesi neden yüksek hipotansiyon riski taşır? *(İpucu: $\text{mL/(kg}\cdot\text{saat)}$ oranını hesaplayın.)*
5. **Enfeksiyon Kontrolü:** Hepatit B yüzey antijeni (HBsAg) pozitif hastaların neden ayrı oda ve ayrı makinede diyalize alınması gerekir? *(İpucu: Kan yoluyla bulaş ve çevresel kontaminasyon zincirini değerlendirin.)*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Diyaliz* için en az 12 temel kavramı (difüzyon, ultrafiltrasyon, TMP, diyalizör, AV fistül, kuru ağırlık, ters ozmoz, endotoksin, $Kt/V$, heparin, hipotansiyon, priming) neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Difüzyon ve ultrafiltrasyon arasındaki fiziksel farkı açıklayarak üre ile fazla sıvının hangi mekanizmayla uzaklaştırıldığını karşılaştırın.
3. **Başlangıç Problemi:** Kuru ağırlığı 64 kg, giriş kilosu 66,8 kg, seans içi sıvı alımı 300 mL ve süresi 4 saat olan bir hasta için toplam UF, saatlik UF hızı ve $K_{\text{UF}}=12$ için $\text{TMP}$ değerini hesaplayın.
4. **Literatür Özeti:** Aşağıdaki kaynakların böbrek fizyolojisi, el hijyeni veya kalite standartları bölümlerinden birini okuyarak 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **J. T. Daugirdas, P. G. Blake & T. S. Ing** — *Handbook of Dialysis*: Hemodiyaliz, su arıtma, $Kt/V$ ve komplikasyon yönetiminin temel başvuru kitabı.
- **T.C. Sağlık Bakanlığı** — *Diyaliz Merkezleri Hakkında Yönetmelik ve Sağlıkta Kalite Standartları (SKS)*: Ulusal mevzuat ve güvenlik kriterleri.
- **A. C. Guyton & J. E. Hall** — *Tıbbi Fizyoloji*: Böbrek fonksiyonu, sıvı-elektrolit dengesi ve asit-baz düzenlemesi.
- **WHO** — *Guidelines on Hand Hygiene in Health Care*: Enfeksiyon zincirini kırma ve steril alan standartları.
- **AAMI / ISO 23500** — *Preparation and Quality Management of Fluids for Haemodialysis*: Diyaliz suyu saflık ve test standartları.
