[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Elektronörofizyoloji: Temel Aksiyomlar ve Kuramsal Giriş
### *Elektronörofizyoloji · Kademe 01 Ders ve Uygulama Modülü*

> *“Sinir sisteminin dili elektrikseldir; onu doğru okumak, gürültüyü sinyallerden ayırma sanatına ve fizyolojiye duyulan derin saygıya bağlıdır.” — **Hans Berger’in elektrofizyoloji mirasına ithafen***

Elektronörofizyoloji, merkezi ve periferik sinir sisteminin yanı sıra çizgili kasların ürettiği biyoelektrik potansiyellerin kaydedilmesi, işlenmesi ve klinik olarak yorumlanabilir hâle getirilmesi üzerine kurulu uygulamalı bir sağlık teknolojisi disiplinidir. Bir elektronörofizyoloji teknikerinin masasında duran her elektroensefalogram (EEG), elektromiyogram (EMG), sinir iletim çalışması (SİÇ/ENG), uyarılmış potansiyel (EP) ya da polisomnografi (PSG) trasesi, aslında milyarlarca uyarılabilir hücrenin zarındaki iyon hareketlerinin makroskobik bir yansımasıdır. Kademe 01 modülünün amacı, ileri klinik çekim ve patoloji tanıma derslerine geçmeden önce bu sinyallerin hangi fiziksel ve fizyolojik aksiyomlardan doğduğunu, ölçüm zincirinin hangi noktalarda bozulabileceğini ve hasta güvenliği kültürünün laboratuvar pratiğine nasıl nüfuz ettiğini sağlam bir kuramsal çerçeveyle ortaya koymaktır.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Elektronörofizyoloji pratiği üç temel ilke üzerine inşa edilir: biyofiziksel sadakat, sinyal bütünlüğü ve hasta güvenliği. Biyofiziksel sadakat, ekranda izlenen her dalganın rastgele bir grafik çizgisi değil, hücre zarındaki sodyum ($Na^+$), potasyum ($K^+$), klorür ($Cl^-$) ve kalsiyum ($Ca^{2+}$) iyonlarının elektrokimyasal gradyanları doğrultusunda yer değiştirmesinden kaynaklanan gerçek bir potansiyel farkı olduğunu bilmek anlamına gelir. İstirahat hâlindeki bir nöronun ya da kas lifinin hücre içi ortamı dışarıya göre negatif yüklüdür; bu fark dinlenim zar potansiyeli olarak adlandırılır ve tipik olarak $-70\text{ mV}$ ile $-90\text{ mV}$ aralığında seyreder. Eşik değer aşıldığında ortaya çıkan aksiyon potansiyeli ise “ya hep ya hiç” yasasına uyarak akson boyunca iletilir. Dolayısıyla teknikerin aldığı her kayıt, canlı dokudaki bu iyon akımlarının elektrot arayüzünde iyonik akımdan elektron akımına dönüştürülmüş biçimidir.

Sinyal bütünlüğü ilkesi, klinik karar vericinin doğru tanıya ulaşabilmesi için gerçek biyolojik sinyalin çevresel ve fizyolojik artefaktlardan arındırılması gerekliliğini ifade eder. Beyinden elde edilen EEG potansiyelleri mikrovolt ($\mu\text{V}$) düzeyinde son derece zayıf sinyallerdir; oysa ortamda bulunan $50\text{ Hz}$ şebeke elektriği, hastanın göz kırpma hareketleri, çene kasılması veya elektrot altındaki yüksek cilt empedansı milivolt ($\text{mV}$) mertebesinde parazitler üretebilir. Teknikerin cilt hazırlığını özenle yapması, elektrot yerleşimini uluslararası 10–20 sistemine uygun biçimde ölçerek gerçekleştirmesi ve diferansiyel amplifikatörün ortak mod bastırma mantığını kavraması bu nedenle hayati önem taşır.

Hasta güvenliği ve etik sorumluluk ise ölçüm sürecinin ayrılmaz parçasıdır. Sinir iletim çalışmalarında kullanılan elektriksel uyarıların, kardiyak pili bulunan veya cilt bütünlüğü bozulmuş hastalarda dikkatle yönetilmesi gerekir. Elektriksel topraklama hataları mikroşok riski doğurabileceğinden cihazların kaçak akım ve kalibrasyon kontrolleri düzenli olarak doğrulanmalıdır. Aynı zamanda enfeksiyon kontrolü kapsamında iğne elektrotların sterilizasyonu veya tek kullanımlık materyallerin tıbbi atık protokolüne göre ayrıştırılması, el hijyeni ve çift kimlik doğrulaması her tetkikin değişmez başlangıç adımıdır.

<!-- uaos:gorsel -->
![Elektromiyografi](../../../assets/lessons/electromyography.webp)

> **🔎 Kavram Odağı · Elektromiyografi** — EMG veya elektromiyografi, sinir ve çizgili kasların elektrik potansiyelinin incelenmesine dayanan bir nörolojik tetkik yöntemidir. Bu yöntemde kullanılan tıbbi cihaza elektromiyograf, cihazın kaydettiği veriye elektromiyogram denir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Elektromiyografi)
>
> *Görsel: D. Gordon E. Robertson · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:EMG_-_SIMI.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Nernst ve Goldman-Hodgkin-Katz (GHK) Yaklaşımı

Tek bir iyonun hücre zarının iki yanındaki konsantrasyon dengesini tanımlayan Nernst denklemi, nörofizyolojinin kuramsal temelidir. Belirli bir $i$ iyonu için denge potansiyeli ($E_i$), mutlak sıcaklık ($T$), evrensel gaz sabiti ($R$), Faraday sabiti ($F$), iyonun değerliği ($z$) ve hücre dışı ($[C_i]_o$) ile hücre içi ($[C_i]_i$) konsantrasyonları cinsinden aşağıdaki gibi ifade edilir:

$$E_i = \frac{RT}{zF} \ln \left( \frac{[C_i]_o}{[C_i]_i} \right)$$

Vücut sıcaklığında ($37\,^\circ\text{C} \approx 310\text{ K}$) tek değerlikli pozitif bir iyon ($z=+1$) için doğal logaritma onluk tabana çevrildiğinde bu bağıntı $E_i \approx 61.5 \cdot \log_{10}\left([C_i]_o / [C_i]_i\right)\text{ mV}$ biçiminde pratikleşir. Ancak gerçek bir hücre zarı aynı anda birden fazla iyona geçirgen olduğundan, dinlenim potansiyelini daha gerçekçi biçimde hesaplamak için her iyonun göreli geçirgenliğini ($P_i$) hesaba katan Goldman-Hodgkin-Katz denklemi kullanılır. Bir başka kritik varsayım sınırı da sinaps ve aksiyon potansiyeli sırasında geçirgenliklerin sabit kalmamasıdır; yani Nernst denklemi yalnızca denge anını tarif eder, dinamik impuls yayılımını tek başına açıklamaz.

### Nyquist-Shannon Örnekleme Teoremi ve Filtreleme

Biyolojik potansiyeller analog ve süreklidir; oysa modern EEG ve EMG cihazları bu sinyalleri dijital ortama aktararak saklar. Analog bir sinyalin bilgi kaybı ve örtüşme (*aliasing*) olmadan sayısallaştırılabilmesi için örnekleme frekansının ($f_s$), sinyaldeki en yüksek anlamlı frekans bileşeninin ($f_{\max}$) en az iki katı olması gerekir:

$$f_s \ge 2 f_{\max}$$

Klinik uygulamada bu kuramsal alt sınır güvenli bir marjla aşılır; örneğin tanısal EEG kayıtlarında tipik üst frekans ilgisi $70\text{ Hz}$ civarında iken $256\text{ Hz}$ veya $512\text{ Hz}$ örnekleme tercih edilir. İğne EMG gibi keskin ve yüksek frekanslı motor ünite aksiyon potansiyelleri (MÜAP) içeren tetkiklerde ise spektrum birkaç kilohertze uzandığından çok daha yüksek örnekleme hızları zorunludur.

### Empedans Dengesi ve Ortak Mod Bastırma Oranı (CMRR)

Elektronörofizyoloji cihazları, iki aktif giriş ($V_+$ ve $V_-$) arasındaki farkı büyütüp her iki girişte aynı anda bulunan ortak gürültüyü bastıran diferansiyel amplifikatörler kullanır. Bir amplifikatörün gürültüyü reddetme başarısı Ortak Mod Bastırma Oranı (CMRR) ile ölçülür:

$$\mathrm{CMRR}_{\text{dB}} = 20 \log_{10} \left( \frac{A_d}{A_{cm}} \right)$$

Burada $A_d$ diferansiyel kazancı, $A_{cm}$ ise ortak mod kazancını gösterir. Yüksek CMRR değerine rağmen, iki kayıt elektrodu arasındaki cilt empedansları dengesizse şebeke gerilimi girişte farklı oranlarda düşüm yaparak sahte bir diferansiyel sinyale dönüşür. Bu nedenle EEG'de tüm elektrot empedanslarının yalnızca düşük (genellikle $<5\text{ k}\Omega$) değil, aynı zamanda birbirine yakın ve dengeli olması şarttır.

### Başlıca Elektronörofizyolojik Yöntemlerin Karşılaştırması

| Yöntem | Kaydedilen Kaynak | Tipik Genlik | Tipik Frekans Bandı | Yaygın Klinik Kullanım |
| :--- | :--- | :--- | :--- | :--- |
| **EEG** | Serebral korteks piramidal nöronları | $10 - 100\ \mu\text{V}$ | $0.5 - 70\text{ Hz}$ | Epilepsi, ensefalopati, beyin ölümü |
| **EMG (İğne)** | Motor ünite ve kas lifleri | $50\ \mu\text{V} - 5\text{ mV}$ | $20 - 10.000\text{ Hz}$ | Miyopati, nöropati, motor nöron hastalığı |
| **SİÇ / ENG** | Periferik sinir bileşik potansiyelleri | $5\ \mu\text{V} - 20\text{ mV}$ | $2 - 10.000\text{ Hz}$ | Karpal tünel, polinöropati, radikülopati |
| **VEP / BAEP** | Duyusal korteks / beyin sapı yolları | $0.5 - 10\ \mu\text{V}$ | $1 - 3.000\text{ Hz}$ | Demiyelinizan hastalıklar, işitme yolu |
| **PSG** | Çok kanallı uyku parametreleri | Değişken | $0.3 - 100\text{ Hz}$ | Uyku apne sendromu, parasomniler |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Bir elektronörofizyoloji tetkikinin güvenilirliği, istemin kabulünden hekimin raporlamasına kadar kesintisiz bir veri ve güvenlik zincirinin işletilmesine bağlıdır. İlk halkada çift kimlik doğrulaması ile birlikte klinik endikasyon ve kontrendikasyonlar (örneğin pace-maker, antikoagülan kullanımı, kafa içi basıncı artışı veya aktif enfeksiyon) taranır. Ardından cihaz kalibrasyonu, ortam sıcaklığı ve elektriksel gürültü kontrolü yapılır. Özellikle sinir iletim hızı ölçümlerinde ekstremite sıcaklığındaki düşüş iyon kanallarının açılma-kapanma kinetiğini yavaşlattığı için sinir iletimini yapay olarak yavaşlamış gösterebilir; bu yüzden cilt sıcaklığının ölçülmesi ve gerekirse ısıtılması temel bir kalite kontrol adımıdır.

```mermaid
flowchart LR
    A["Çift Kimlik, İstem ve Kontrendikasyon Kontrolü"] --> B["Cihaz Kalibrasyonu ve Ortam Gürültü Denetimi"]
    B --> C["Cilt Hazırlığı, 10-20 Ölçümü ve Empedans Dengesi"]
    C --> D["Sinyal Edinimi, Filtreleme ve Artefakt Yönetimi"]
    D --> E["Kalite Kontrol, Vital İzlem ve Güvenli Kayıt"]
    E -->|"Kritik Bulgu / Artefakt"| F["Tekrar Ölçüm veya Hekime Anında Bildirim"]
```

Ölçüm sırasında tekniker pasif bir başlat-durdur operatörü değildir; hastanın uyanıklık düzeyini, yutkunmasını, göz hareketlerini ve klinik belirtilerini gerçek zamanlı not ederek trasedeki her olağan dışı değişimi bağlamına yerleştirir. İşlem sonunda kayıtlar HBYS ve arşiv sistemine doğru montaj etiketleriyle aktarılır, tek kullanımlık malzemeler biyogüvenlik kurallarına göre imha edilir ve tekrar kullanılan yüzey elektrotları üretici protokolüne uygun olarak dezenfekte edilir.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: Median Sinir Motor İletim Hızı ve Empedans-CMRR Duyarlılık Analizi

Karpal tünel sendromu ön tanısıyla laboratuvara gelen 42 yaşındaki bir hastanın sağ kolunda median sinir motor iletim çalışması yapılmaktadır. Elde edilen veriler şu şekildedir: el bileği distal uyarısında bileşik kas aksiyon potansiyeli (BKAP) distal latansı $t_d = 3.8\text{ ms}$, dirsek proksimal uyarısında latans $t_p = 8.3\text{ ms}$ olarak ölçülmüştür. Distal ve proksimal uyarı noktaları arasındaki yüzey mesafesi $\Delta x = 24.3\text{ cm}$'dir. Ayrıca aynı oturumda çekilen kısa bir EEG örneğinde amplifikatörün diferansiyel kazancı $A_d = 10^5$, ortak mod kazancı $A_{cm} = 2$ olarak verilmiştir.

**Adım 1 — Birim Dönüşümü ve Zaman Farkının Bulunması:**
İletim hızı uluslararası pratikte $\text{m/s}$ cinsinden raporlanır. Öncelikle mesafeyi metreye, zaman farkını saniyeye dönüştürelim:
$$\Delta x = 24.3\text{ cm} = 0.243\text{ m}$$
$$\Delta t = t_p - t_d = 8.3\text{ ms} - 3.8\text{ ms} = 4.5\text{ ms} = 4.5 \times 10^{-3}\text{ s}$$

**Adım 2 — Motor İletim Hızının (MİH) Hesaplanması:**
Distal latans, sinirin terminal dallarındaki yavaşlamayı ve nöromüsküler kavşak gecikmesini de içerdiği için hız hesabında tek nokta yerine iki nokta arasındaki fark kullanılır:
$$v = \frac{\Delta x}{\Delta t} = \frac{0.243\text{ m}}{4.5 \times 10^{-3}\text{ s}} = 54.0\text{ m/s}$$

**Adım 3 — Klinik ve Teknik Yorum:**
Üst ekstremite median sinir motor iletim hızı için $54.0\text{ m/s}$ değeri normal sınırlar içindedir (genellikle $\ge 50\text{ m/s}$). Distal motor latansın $3.8\text{ ms}$ civarında bulunması ise üst sınıra yakın olduğundan, duyu iletim çalışması ve avuç içi sıcaklığının kontrol edilmesi (örneğin el soğuksa latans yapay olarak uzayabilir) klinik değerlendirme için belirleyicidir.

**Adım 4 — CMRR Hesabı:**
EEG amplifikatörünün ortak mod bastırma oranı:
$$\mathrm{CMRR}_{\text{dB}} = 20 \log_{10}\left(\frac{10^5}{2}\right) = 20 \cdot (5 - 0.301) \approx 94.0\text{ dB}$$
Bu değer iyi bir giriş kalitesine işaret etmekle birlikte, elektrot empedansları arasında $10\text{ k}\Omega$ gibi belirgin bir dengesizlik oluşursa ortak mod bastırma etkinliği hızla düşer ve trasede kalın bir $50\text{ Hz}$ bandı ortaya çıkar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Bilimsel ve Klinik Gerçek | Laboratuvar Sonucu |
| :--- | :--- | :--- |
| *“Notch filtre ($50\text{ Hz}$) açıksa cilt hazırlığına gerek yoktur.”* | Notch filtre yalnızca $50\text{ Hz}$ bandını keser; yüksek ve dengesiz empedans kaynaklı kaymaları, geniş bantlı gürültüyü ve elektrot patlamalarını gidermez; ayrıca gerçek sivri dalgaların şeklini bozabilir. | Önce mekanik/fiziksel kaynak giderilmeli, filtre en son çare olarak kullanılmalıdır. |
| *“Distal latansı doğrudan mesafeye bölersek sinir hızını buluruz.”* | Distal latans, sinir iletim süresinin yanı sıra nöromüsküler kavşak gecikmesi ve kas lifi aktivasyon süresini de içerir. | İki uyarı noktası arasındaki fark ($\Delta x / \Delta t$) kullanılmalıdır. |
| *“Sinyal ne kadar yüksek frekanslı filtreyle kesilirse o kadar temiz görünür.”* | Aşırı alçak geçiren (low-pass) filtreleme, epileptiform dikenleri yavaş dalgalara benzetebilir ve kas/EMG artefaktını nöronal aktivite gibi gösterebilir. | Standart tanısal filtre pencereleri korunmalı, değişiklik yapılırsa mutlaka raporlanmalıdır. |
| *“Ekstremite sıcaklığının sinir iletimine etkisi önemsizdir.”* | Sıcaklıktaki her $1\,^\circ\text{C}$ düşüş motor iletim hızını yaklaşık $1.5 - 2.4\text{ m/s}$ yavaşlatabilir ve latansı uzatabilir. | Sağlıklı hastada yanlışlıkla demiyelinizan nöropati tanısı riski doğar. |

Eleştirel bir bakış açısıyla, modern dijital cihazların sunduğu otomatik dalga ölçüm algoritmaları ve yapay zekâ destekli artefakt temizleme yazılımları teknikere büyük hız kazandırsa da hiçbir algoritma kaliteli bir fiziksel kaydın yerini tutamaz. Örneğin hareket hâlindeki bir hastada dijital filtreleme ile düzleştirilmiş bir trase, aslında gerçek serebral yavaşlama ya da epileptik deşarjı maskeleyerek kritik bir klinik hataya yol açabilir.

---

## 6. Öz Değerlendirme Soruları

1. Hücre zarındaki dinlenim potansiyelinin tek bir iyon yerine Goldman-Hodgkin-Katz denklemiyle açıklanmasının temel fizyolojik nedeni nedir?  
   *İpucu:* Zarın istirahat anında birden fazla iyona (özellikle $K^+$, $Na^+$, $Cl^-$) farklı oranlarda geçirgen olmasını düşünün.
2. Maksimum anlamlı frekans bileşeni $120\text{ Hz}$ olan bir biyolojik sinyali örtüşme (*aliasing*) olmadan dijitalleştirmek için teorik minimum örnekleme frekansı kaç olmalıdır ve klinik pratikte neden daha yüksek bir değer seçilir?  
   *İpucu:* Nyquist-Shannon teoremini uygulayın ve anti-aliasing filtrelerin kesim eğimini hesaba katın.
3. İki aktif EEG elektrodunun empedansları sırasıyla $2\text{ k}\Omega$ ve $18\text{ k}\Omega$ olduğunda, yüksek CMRR'ye sahip bir amplifikatör neden yine de $50\text{ Hz}$ gürültüsü gösterir?  
   *İpucu:* Ortak mod geriliminin iki giriş kolunda oluşturduğu asimetrik gerilim düşümünü değerlendirin.
4. Bir sinir iletim çalışmasında hastanın eli $27\,^\circ\text{C}$ ölçüldüğünde distal latans ve iletim hızı bulgularında hangi yönde hata beklenir ve bu durum nasıl düzeltilir?  
   *İpucu:* Sıcaklığın voltaj kapılı sodyum kanallarının kinetiği üzerindeki etkisini hatırlayın.
5. Aynı hastadan alınan iki farklı EEG montajında (bipolar ve referansiyel) görülen bir dalganın gerçek kortikal deşarj mı yoksa göz/kas artefaktı mı olduğunu ayırt etmek için hangi gözlem ve kayıt stratejilerini uygularsınız?  
   *İpucu:* Fizyolojik alan dağılımı, simetri, eş zamanlı EOG/EMG kanalları ve klinik video korelasyonunu karşılaştırın.

---

## Kaynakça

- **Kandel, E. R., Koester, J. D., Mack, S. H. & Siegelbaum, S. A.** — *Principles of Neural Science* (6th ed.): Hücre zarı biyofiziği, aksiyon potansiyeli ve nöral sinyal iletimi.
- **Guyton, A. C. & Hall, J. E.** — *Tıbbi Fizyoloji*: Sinir ve kas dokusunun uyarılabilirliği, elektrokimyasal gradyanlar ve otonom kontrol.
- **Preston, D. C. & Shapiro, B. E.** — *Electromyography and Neuromuscular Disorders*: Sinir iletim çalışmaları, iğne EMG prensipleri ve sıcaklık artefaktları.
- **Niedermeyer, E. & Lopes da Silva, F.** — *Electroencephalography: Basic Principles, Clinical Applications, and Related Fields*: EEG kaydı, 10–20 sistemi ve filtreleme ilkeleri.
- **T.C. Sağlık Bakanlığı** — *Sağlıkta Kalite Standartları (SKS)*: Hasta güvenliği, çift kimlik doğrulama ve tıbbi cihaz kalibrasyon süreçleri.
- **American Clinical Neurophysiology Society (ACNS)** — *Guideline 1: Minimum Technical Requirements for Performing Clinical Electroencephalography*: Klinik empedans, CMRR ve örnekleme standartları.