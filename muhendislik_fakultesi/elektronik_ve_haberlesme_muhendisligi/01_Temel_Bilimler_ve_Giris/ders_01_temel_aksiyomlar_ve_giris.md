[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Elektronik ve Haberleşme Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Elektronik ve Haberleşme Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğanın enerjisini anlamak ve onu insanlığın hizmetine dönüştürmek mühendisliğin en saf sanatlarındandır.” — **Nikola Tesla***

Bu modül, **Elektronik ve Haberleşme Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Elektronik ve Haberleşme Mühendisliği, James Clerk Maxwell'in elektromanyetik alan denklemlerinden Harry Nyquist'in örnekleme teoremine ve Claude Shannon'ın 1948 bilgi kuramına uzanan matematiksel bir iletişim omurgası üzerine kuruludur. Bir haberleşme kanalının fiziksel sınırları; bant genişliği ($B$), işaret gücü ($S$) ve termal/çevresel gürültü gücü ($N$) arasındaki dengeyle çizilir. Shannon-Hartley teoremi, ne kadar karmaşık modülasyon veya hata düzeltme kodu kullanılırsa kullanılsın, hatasız veri iletim hızının aşamayacağı mutlak teorik tavanı belirler.

Kademe 01 temel aksiyomları, desibel (dB) ölçeğini doğrusal güç oranına doğru çevirmeyi ve kanal kapasitesinin bant genişliğiyle doğrusal, işaret-gürültü oranıyla ($SNR$) yalnızca logaritmik büyüdüğünü kavramayı hedefler. Bu fiziksel içgörü, 5G/Wi-Fi sistem tasarımlarındaki temel spektrum ve güç ödünleşimlerinin çıkış noktasıdır.

---

## 1. Epistemik Çekirdek İlkeler

- **Alan ve Devre Dualitesi:** Maxwell denklemlerinin toplu elemanlı devre modellerine indirgenmesi ve sınır koşullarının korunması.
- **Sinyal, Gürültü ve Bant Genişliği:** Bilgi iletimini zaman ve frekans domenlerinde SNR ve distorsiyon sınırları içinde optimize etmek.
- **Güç Kalitesi ve Elektromanyetik Uyumluluk:** Enerji dönüşüm verimliliği, harmonik bastırma ve EMC/EMI standartlarına tam uyum.

<!-- uaos:gorsel -->
![Anten](../../../assets/lessons/antenna_radio.webp)

> **🔎 Kavram Odağı · Anten** — Elektronikte antenler, boşluktaki elektromanyetik dalgaları toplayarak bu dalgaların iletim hatları içerisinde yayılmasını sağlayan ("alıcı anten") veya iletim hatlarından gelen sinyalleri boşluğa dalga olarak yayan ("verici anten") cihazlardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Anten_%28elektronik%29)
>
> *Görsel: Adityamadhav83 · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:A_television_antenna_in_Kakinada.JPG)*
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

1. **Kavram Haritası:** *Elektronik ve Haberleşme Mühendisliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Shannon-Hartley Kanal Kapasitesi ve $SNR$ Değişiminin Etkisi

Toplamsal beyaz Gauss gürültülü (AWGN) bir kablosuz haberleşme kanalı $B = 20\,\text{MHz}$ bant genişliğinde çalışmaktadır. İki farklı işaret-gürültü senaryosu ($SNR_1 = 30\,\text{dB}$ ve $SNR_2 = 10\,\text{dB}$) karşılaştırılmaktadır.

1. **Desibelden doğrusal güç oranına dönüşüm ($S/N = 10^{SNR_{\text{dB}}/10}$):**
- $30\,\text{dB}$ için: $S/N_1 = 10^{30/10} = 10^3 = 1{,}000$.
- $10\,\text{dB}$ için: $S/N_2 = 10^{10/10} = 10^1 = 10$.
2. **Shannon-Hartley kanal kapasitesi ($C = B \log_2(1 + S/N)$):**
$$C_1 = 20 \times 10^6 \log_2(1 + 1000) = 20 \log_2(1001) \approx 20 \times 9{,}9672 \approx 199{,}34\,\text{Mbps}$$
$$C_2 = 20 \times 10^6 \log_2(1 + 10) = 20 \log_2(11) \approx 20 \times 3{,}4594 \approx 69{,}19\,\text{Mbps}$$
3. **Mühendislik yorumu:** İşaret gücü $100$ kat ($20\,\text{dB}$) düşürüldüğünde kapasite $100$ kat değil yalnızca $2{,}88$ kat düşmüştür. Yüksek hız artışı gerektiğinde verici gücünü katlamak yerine bant genişliğini genişletmek veya MIMO uzamsal çoğullama kullanmak çok daha verimlidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kapasite İşaret Gücüyle Doğrusal Olarak Artar:** Shannon formülünde $S/N$ logaritma içindedir; $3\,\text{dB}$ (2 kat) güç artışı yüksek $SNR$'de kapasiteye yalnızca ~1 bit/s/Hz ekler.
2. **30 dB Oranı Doğrusalda 30 Kat Anlamına Gelir:** Güç oranlarında $dB = 10\log_{10}(S/N)$ olduğundan $30\,\text{dB}$ tam $1{,}000$ katlık güç oranıdır.
3. **Shannon Sınırına Pratik Modülasyonla Kayıpsız Ulaşılır:** LDPC/Polar kodlar sınıra çok yaklaşır ancak sonlu gecikme, kanal kestirim hatası ve güç yükselteci doğrusalsızlığı gerçek hızı tavanın altında tutar.

---

## 7. Öz Değerlendirme Soruları

1. Aynı 10 dB gürültülü kanalda ($C_2 \approx 69{,}19\,\text{Mbps}$) verici gücü sabit tutulup bant genişliği 40 MHz'e çıkarılırsa teorik kapasite ne olur?
   *İpucu: Bant genişliği $B$'nin kapasite üzerindeki doğrusal çarpan etkisini hesaplayın (sabit gürültü yoğunluğu $N_0$ varsayımı dışında sabit $SNR$ altında).*
2. Gerçek bir sistemde gürültü spektral yoğunluğu $N_0$ sabitse, bant genişliğini sonsuza götürmek kapasiteyi sonsuza taşır mı?
   *İpucu: $N = N_0 B$ olduğunda $C = B\log_2(1 + S/(N_0 B))$ limitinin $1{,}44\,S/N_0$ değerine yakınsadığını tartışın.*
3. Analog bir ses sinyali en yüksek 4 kHz bileşen içeriyorsa örtüşme (aliasing) olmadan Nyquist örnekleme frekansı en az kaç Hz olmalıdır?
   *İpucu: $f_s \ge 2 f_{\max}$ şartını uygulayarak gerçek filtre geçiş payını ekleyin.*

---

## 8. Kanonik Giriş Kaynakları

- **Adel S. Sedra & Kenneth C. Smith** — *Microelectronic Circuits*: Analog ve sayısal elektronik devre tasarımının temel kaynağı.
- **Alan V. Oppenheim & Alan S. Willsky** — *Signals and Systems*: Zaman-frekans analizi ve doğrusal sistem teorisi.
- **David K. Cheng / M. N. O. Sadiku** — *Field and Wave Electromagnetics*: Elektromanyetik alan ve dalga yayılım temelleri.
- **Muhammad H. Rashid** — *Power Electronics*: Anahtarlamalı güç dönüştürücüleri ve motor sürücüleri.
