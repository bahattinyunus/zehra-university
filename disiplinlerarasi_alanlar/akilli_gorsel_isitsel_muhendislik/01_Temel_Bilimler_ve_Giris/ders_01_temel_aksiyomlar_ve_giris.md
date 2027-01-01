[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Akıllı Görsel İşitsel Mühendislik: Temel Aksiyomlar ve Kuramsal Giriş
### *Akıllı Görsel İşitsel Mühendislik · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğanın enerjisini anlamak ve onu insanlığın hizmetine dönüştürmek mühendisliğin en saf sanatlarındandır.” — **Nikola Tesla***

Bu modül, **Akıllı Görsel İşitsel Mühendislik** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Akıllı görsel işitsel mühendislik, insan algı fizyolojisi ile sayısal sinyal işleme aksiyomlarını tek bir tasarım disiplini altında birleştirir. Sesin zamansal basınç dalgası ve ışığın uzamsal-zamansal örneklemesi, algısal kayıpları sınırlandıracak biçimde sayısallaştırılmak zorundadır. Nyquist–Shannon örnekleme teoremi, Weber–Fechner algısal ölçeklemesi ve entropi temelli kodlama sınırları bu alanın değişmez ilkelerini oluşturur.

Başlangıç düzeyinde öğrenci, bir medya sisteminin yalnızca "çözünürlük" veya "bit derinliği" etiketleriyle değil, fiziksel veri hızı, dinamik aralık ve senkronizasyon bütçesiyle nasıl tanımlandığını kavrar. Bu temel aksiyomlar, ileriki kademelerde yapay zekâ tabanlı sıkıştırma, mekânsal ses ve düşük gecikmeli yayın mimarilerinin doğrulanabilir tasarım zemini olacaktır.

---

## 1. Epistemik Çekirdek İlkeler

- **Alan ve Devre Dualitesi:** Maxwell denklemlerinin toplu elemanlı devre modellerine indirgenmesi ve sınır koşullarının korunması.
- **Sinyal, Gürültü ve Bant Genişliği:** Bilgi iletimini zaman ve frekans domenlerinde SNR ve distorsiyon sınırları içinde optimize etmek.
- **Güç Kalitesi ve Elektromanyetik Uyumluluk:** Enerji dönüşüm verimliliği, harmonik bastırma ve EMC/EMI standartlarına tam uyum.

<!-- uaos:gorsel -->
![Mikrofon](../../../assets/lessons/microphone.webp)

> **🔎 Kavram Odağı · Mikrofon** — Mikrofon, ses dalgalarını elektriksel titreşimlere çeviren, elektroakustik bir cihazdır. Mikrofon ses dalgalarına göre sinyal gerilimi verdiğinden hoparlörü tamamlayan bir unsurdur. Bir ses dalgasındaki titreşimlerin elektriksel benzeri olan sinyali üretmeye yarayan birçok fiziksel prensip vardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Mikrofon)
>
> *Görsel: Holger.Ellgaard · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Shure_mikrofon_55S.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Kirchhoff Yasaları (KCL/KVL)
Düğümde akımların ve kapalı çevrimde gerilimlerin cebirsel toplamı sıfırdır.

$$\sum_k I_k = 0, \quad \sum_m V_m = 0$$

### Maxwell–Faraday ve Ampère
Değişen manyetik ve elektrik alanların uzaysal kuplajı.

$$\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}, \quad \nabla \times \mathbf{H} = \mathbf{J} + \frac{\partial \mathbf{D}}{\partial t}$$

### Bode / Nyquist Kararlılık
Kapalı çevrim transfer fonksiyonunda kutupların sol yarı düzlemde yer alma koşulu.

$$T(s) = \frac{G(s)}{1 + G(s)H(s)}$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Fiziksel Model & Spesifikasyon"] --> B["Devre / RF / Güç Simülasyonu"]
    B --> C["Şematik & Çok Katmanlı PCB"]
    C --> D["Gömülü Yazılım & Kontrol"]
    D --> E["Osiloskop / VNA / EMC Testi"]
    E -->|"Revizyon"| B
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Akıllı Görsel İşitsel Mühendislik* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sayısal Ses Veri Hızı, Dinamik Aralık ve Dudak Senkronu Bütçesi

Bir yayın stüdyosu, akıllı görsel işitsel yakalama hattını $f_s = 48\ \mathrm{kHz}$ örnekleme frekansı, $b = 24$ bit çözünürlük, $c = 2$ (stereo) kanal ve $60\ \mathrm{fps}$ video hızıyla yapılandırıyor.

1. Sıkıştırmasız ham ses veri hızı:

$$R = f_s \cdot b \cdot c = 48{,}000 \times 24 \times 2 = 2{,}304{,}000\ \mathrm{bit/s} = 2{,}304\ \mathrm{Mbps}$$

Bir saatlik ($3600\ \mathrm{s}$) ham stereo kayıt hacmi: $2{,}304 \times 3600 / 8 = 1036{,}8\ \mathrm{MB} \approx 1{,}01\ \mathrm{GiB}$.
2. Kuantalama gürültüsüne göre kuramsal dinamik aralık (SNR):

$$\mathrm{SNR} \approx 6{,}02\,b + 1{,}76 = 6{,}02 \times 24 + 1{,}76 = 146{,}24\ \mathrm{dB}$$

3. Video kare süresi ve senkron penceresi: $T_{\text{kare}} = 1000 / 60 = 16{,}67\ \mathrm{ms}$. Uluslararası yayın toleransı genellikle sesin görüntüden $-15\ \mathrm{ms}$ ila $+45\ \mathrm{ms}$ sapma sınırları içinde kalmasını ister; dolayısıyla $60\ \mathrm{fps}$ akışta tek bir karelik tamponlama hatası bile negatif yönde algısal sınırın dışına çıkabilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Yüksek $f_s$ Her Zaman Duyulur:** İnsan işitme sınırı yaklaşık $20\ \mathrm{kHz}$ olduğundan $48\ \mathrm{kHz}$ üzerindeki örnekleme çoğunlukla analog filtre tasarımını rahatlatmaya yarar.
2. **24 Bit Gürültüsüz Fiziksel Kayıt:** Kuramsal $146{,}2\ \mathrm{dB}$ dinamik aralık, mikrofon ve ön yükselteçlerin termal gürültü tabanı nedeniyle pratikte $115\text{–}125\ \mathrm{dB}$ bandında sınırlanır.
3. **Görüntü ve Ses Gecikmesi Eşittir:** Sesin görüntüden erken gelmesi insan beyni tarafından geç gelmesine kıyasla çok daha rahatsız edici ve belirgin algılanır.

---

## 7. Öz Değerlendirme Soruları

1. Örnekleme frekansı $44{,}1\ \mathrm{kHz}$ yerine $48\ \mathrm{kHz}$'e çıkarıldığında video kareleriyle neden daha temiz tamsayı oranı kurulur?
   *İpucu: $48{,}000 / 24 = 2000$, $48{,}000 / 30 = 1600$ ve $48{,}000 / 60 = 800$ örnek/kare gibi tam değerler elde edilir.*
2. Bit derinliği $16$'dan $24$'e çıktığında kuantalama SNR'si yaklaşık kaç desibel artar?
   *İpucu: $8 \times 6{,}02 \approx 48{,}16\ \mathrm{dB}$ artış sağlanır.*
3. Örtüşme (aliasing) önlemek için $f_s = 48\ \mathrm{kHz}$ sisteminde kesim frekansı en fazla kaç $\mathrm{kHz}$ olmalıdır?
   *İpucu: Nyquist sınırı olan $f_s / 2 = 24\ \mathrm{kHz}$'in altında, pratikte $20\text{–}22\ \mathrm{kHz}$ bandında tutulmalıdır.*

---

## 8. Kanonik Giriş Kaynakları

- **Adel S. Sedra & Kenneth C. Smith** — *Microelectronic Circuits*: Analog ve sayısal elektronik devre tasarımının temel kaynağı.
- **Alan V. Oppenheim & Alan S. Willsky** — *Signals and Systems*: Zaman-frekans analizi ve doğrusal sistem teorisi.
- **David K. Cheng / M. N. O. Sadiku** — *Field and Wave Electromagnetics*: Elektromanyetik alan ve dalga yayılım temelleri.
- **Muhammad H. Rashid** — *Power Electronics*: Anahtarlamalı güç dönüştürücüleri ve motor sürücüleri.
