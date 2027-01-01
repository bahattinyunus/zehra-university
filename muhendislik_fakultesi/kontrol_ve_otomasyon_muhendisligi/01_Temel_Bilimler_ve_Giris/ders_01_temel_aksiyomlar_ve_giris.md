[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Kontrol ve Otomasyon Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Kontrol ve Otomasyon Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğanın enerjisini anlamak ve onu insanlığın hizmetine dönüştürmek mühendisliğin en saf sanatlarındandır.” — **Nikola Tesla***

Bu modül, **Kontrol ve Otomasyon Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Kontrol ve otomasyon mühendisliği, fiziksel sistemlerin (robot kolları, süreç vanaları, uçuş kontrol yüzeyleri, otonom araçlar) istenen referans davranışı dış bozuculara rağmen kararlı biçimde izlemesini sağlayan matematiksel bir disiplindir. Tarihsel olarak James Watt'ın buhar makinesi santrifüj regülatöründen Maxwell'in kararlılık analizine ve Nyquist/Bode frekans yöntemlerine uzanan temel aksiyom, **negatif geri beslemedir** (negative feedback).

Bu temel kademede mühendisin ilk yetkinliği, karmaşık mekanik veya elektriksel sistemleri ikinci dereceden standart bir prototip transfer fonksiyonuyla ($G(s) = \frac{\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2}$) ilişkilendirmektir. Sönüm oranı ($\zeta$) ve doğal açısal frekans ($\omega_n$) yalnızca soyut kutup koordinatları değildir; sistemin yüzde aşımını ($\%M_p$), yükselme/tepe zamanını ($t_p$) ve yerleşme süresini ($t_s$) doğrudan belirleyen tasarım kollarıdır.

---

## 1. Epistemik Çekirdek İlkeler

- **Alan ve Devre Dualitesi:** Maxwell denklemlerinin toplu elemanlı devre modellerine indirgenmesi ve sınır koşullarının korunması.
- **Sinyal, Gürültü ve Bant Genişliği:** Bilgi iletimini zaman ve frekans domenlerinde SNR ve distorsiyon sınırları içinde optimize etmek.
- **Güç Kalitesi ve Elektromanyetik Uyumluluk:** Enerji dönüşüm verimliliği, harmonik bastırma ve EMC/EMI standartlarına tam uyum.

<!-- uaos:gorsel -->
![PLC](../../../assets/lessons/programmable_logic_controller.webp)

> **🔎 Kavram Odağı · PLC** — PLC (Programlanabilir Mantıksal Denetleyici, İngilizce: programmable logic controller) fabrikalardaki imalat hatları veya makinelerin kontrolü gibi işleçlerin denetiminde kullanılan özel bilgisayar. İlk PLC 1968 yılında şimdiki adı Modicon olan Associates firması tarafından üretilmiştir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/PLC)
>
> *Görsel: Pierre75000 · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Automate_industriel_WAGO_pour_un_syst%C3%A8me_de_monitoring_en_industrie_pharmaceutique.jpg)*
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

1. **Kavram Haritası:** *Kontrol ve Otomasyon Mühendisliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İkinci Dereceden Servo Konum Sisteminde Aşım, Tepe ve Yerleşme Süresi Analizi

Kapalı çevrimli bir DC servo motor konum kontrol sisteminin standart ikinci dereceden transfer fonksiyonu aşağıdaki gibi modellenmiştir:
$$G(s) = \frac{16}{s^2 + 4s + 16}$$

1. **Temel dinamik parametrelerin okunması:**
Standart form $s^2 + 2\zeta\omega_n s + \omega_n^2$ ile karşılaştırıldığında $\omega_n^2 = 16 \implies \omega_n = 4.0\text{ rad/s}$ ve $2\zeta\omega_n = 4 \implies \zeta = \frac{4}{2 \times 4} = 0.50$ (eksik sönümlü sistem) bulunur.

2. **Birim basamak yanıtı performans metrikleri:**
- **Sönümlü doğal frekans:** $\omega_d = \omega_n\sqrt{1 - \zeta^2} = 4\sqrt{0.75} \approx 3.464\text{ rad/s}$
- **Tepe zamanı:** $t_p = \frac{\pi}{\omega_d} = \frac{\pi}{3.464} \approx 0.907\text{ s}$
- **Yüzde aşım ($\%M_p$):**
$$\%M_p = 100 \cdot e^{-\frac{\pi \zeta}{\sqrt{1-\zeta^2}}} = 100 \cdot e^{-\frac{0.5\pi}{0.866}} \approx 16.30\%$$
- **$\%2$ bandında yerleşme süresi:** $t_s \approx \frac{4}{\zeta\omega_n} = \frac{4}{2} = 2.00\text{ s}$

**Eleştirel Yorum:** $\zeta = 0.50$ hızlı bir yanıt verir; ancak bir robotik kaynak kolunda veya hassas CNC ekseninde $\%16.3$'lük aşım iş parçasına çarpma yaratabilir. Daha yüksek türev kazancı ($K_d$) ile $\zeta$'yı $0.707$ civarına taşımak aşımı $\%4.3$ düzeyine çekerek hız-güvenlik dengesini iyileştirir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Oransal Kazancı ($K_p$) Sürekli Artırmanın Hem Hızı Hem Kararlılığı İyileştireceğini Sanmak:** Yüksek $K_p$ kalıcı durum hatasını küçültüp tepkiyi hızlandırır fakat sönüm oranını düşürerek aşırı aşım, salınım ve hatta kararsızlık üretir.
2. **Kutup Noktaları Sol Yarı Düzlemdeyse Geçici Rejim Performansının Önemli Olmadığını Düşünmek:** Kararlılık yalnızca çıkışın patlamamasını garanti eder; sanal eksene çok yakın kutuplar pratikte kabul edilemez derecede yavaş veya salınımlı yanıt verir.
3. **İkinci Dereceden Yaklaşımı Sıfır (Zero) ve Zaman Gecikmesi İçeren Tüm Sistemlere Körlemesine Uygulamak:** Baskın kutup çiftine yakın ek bir sıfır aşımı beklenmedik biçimde büyütürken, taşıma gecikmesi ($e^{-Ls}$) faz marjını eriterek kararlılığı bozar.

---

## 7. Öz Değerlendirme Soruları

1. Aynı sistemde doğal frekans $\omega_n = 4$ rad/s sabit tutulup $\zeta$ değeri 0.50'den 0.707'ye çıkarılırsa %2 yerleşme süresi nasıl değişir?
   *İpucu: $t_s = 4 / (\zeta \omega_n)$ bağıntısında paydanın 2.0'dan 2.828'e çıktığını hesaplayın.*
2. Kapalı çevrim transfer fonksiyonu $s$-düzleminde sanal eksen üzerinde bir çift kutba sahip olsaydı ($\zeta = 0$) basamak yanıtı nasıl davranırdı?
   *İpucu: Sönümsüz sinüzoidal sürekli salınım (sınırda kararlılık) kavramını açıklayın.*
3. Bir PID kontrolörde integral (I) terimi kalıcı durum hatasını sıfırlarken neden doyma (integrator windup) riski taşır?
   *İpucu: Aktüatör fiziksel sınırına dayandığında hatanın birikmeye devam etmesinin yaratacağı büyük aşımı tartışın.*

---

## 8. Kanonik Giriş Kaynakları

- **Adel S. Sedra & Kenneth C. Smith** — *Microelectronic Circuits*: Analog ve sayısal elektronik devre tasarımının temel kaynağı.
- **Alan V. Oppenheim & Alan S. Willsky** — *Signals and Systems*: Zaman-frekans analizi ve doğrusal sistem teorisi.
- **David K. Cheng / M. N. O. Sadiku** — *Field and Wave Electromagnetics*: Elektromanyetik alan ve dalga yayılım temelleri.
- **Muhammad H. Rashid** — *Power Electronics*: Anahtarlamalı güç dönüştürücüleri ve motor sürücüleri.
