[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Artırılmış Gerçeklik Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Artırılmış Gerçeklik Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Artırılmış Gerçeklik Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm optik tasarım, uzamsal konumlandırma (SLAM), gerçek zamanlı görüntü işleme ve insan faktörleri dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Artırılmış gerçekliğin (AR) kuramsal temeli, Ivan Sutherland'in 1968'de geliştirdiği ve baş pozisyonuna göre tel kafes görüntüleri optik bir prizma üzerinden fiziksel sahneye bindiren *Sword of Damocles* başa takılı ekranına dayanır. Tom Caudell ve David Mizell ise 1990'ların başında uçak kablo demeti montajında teknisyene dijital kılavuz sağlayan sisteme **artırılmış gerçeklik** adını vermiştir. Paul Milgram ve Fumio Kishino'nun 1994 tarihli **Gerçeklik–Sanallık Sürekliliği** (Reality–Virtuality Continuum) modeli ise fiziksel gerçeklikten tamamen sanal dünyalara uzanan spektrumu tanımlayarak karma gerçeklik (MR) ve AR'nin yerini biçimsel olarak netleştirmiştir.

Ronald Azuma'nın (1997) klasik tanımına göre bir sistemin artırılmış gerçeklik sayılması için üç koşulu eşzamanlı sağlaması gerekir: (1) gerçek ve sanal içeriği birleştirmesi, (2) gerçek zamanlı olarak etkileşimli olması ve (3) sanal nesneleri fiziksel dünyaya **üç boyutlu olarak doğru hizalaması (3D registration)**. Günümüz AR mühendisliği bu üç koşulu; kırınımlı dalga kılavuzu (waveguide) optiği, düşük gecikmeli görsel-ataletsel kestirim (VIO/SLAM), derinlik algılama, termal/batarya bütçesi ve insan görsel algı fizyolojisi sınırları altında eşzamanlı optimize eden disiplinlerarası bir mühendislik alanıdır.

---

## 1. Epistemik Çekirdek İlkeler

- **İlk İlkelerden Modelleme:** Mevcut başlık tasarımlarını taklit etmek yerine geometrik optik, dalga kırınımı, hareketten fotona gecikme (*motion-to-photon latency*) ve insan gözünün çözünürlük/konfor sınırlarına inmek.
- **Tekrarlanabilir Prototipleme ve Ölçülebilirlik:** Her izleme (tracking), hizalama veya görüntü kalitesi iddiasını açık kod, sabit referans veri seti (ör. ATE/RPE pozisyon hatası, MTF, PPD) ve kontrollü kullanıcı testleriyle sınamak.
- **Algısal Ergonomi ve Fizyolojik Güvenlik:** Vergence-accommodation çatışması, hareket hastalığı, optik yorgunluk ve durumsal farkındalık kaybı gibi biyolojik kısıtları baştan tasarım parametresi kabul etmek.
- **Gizlilik, Güvenlik ve Yönetişim:** Sürekli ortam taraması ve göz izleme verileri toplayan giyilebilir sistemlerde veri minimizasyonu, yerel işleme ve toplumsal kabul ilkelerini tasarım aşamasında güvenceye almak.

<!-- uaos:gorsel -->
![Başa takılı ekran](../../../assets/lessons/head_mounted_display.webp)

> **🔎 Kavram Odağı · Başa takılı ekran** — Başa takılı ekran (HMD) kullanıcı için sanal gerçeklik ve artırılmış gerçeklik sağlayan bir cihazdır. Kafa ya da bir kaskın bir parçası olarak giyilir. Önünde küçük bir ekran optik (monoküler veya binoküler HMD) bulunuyor. Ayrıca optik başa takılı ekran (OHMD) türü de vardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Ba%C5%9Fa_tak%C4%B1l%C4%B1_ekran)
>
> *Görsel: Sergeant Rupert Frere RLC · OGL v1.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Soldier_Using_Virtual_Reality_Headset_MOD_45158483.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### İğne Deliği Kamera ve Perspektif İzdüşüm Modeli
Sanal içeriğin fiziksel sahneye doğru bindirilmesi, üç boyutlu dünya noktasının ($\mathbf{X}_w = [X, Y, Z, 1]^T$) kamera görüntü düzlemine ($\mathbf{x} = [u, v, 1]^T$) yansıtılmasına dayanır:

$$s\begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = \mathbf{K} \begin{bmatrix} \mathbf{R} & \mathbf{t} \end{bmatrix} \begin{bmatrix} X \\ Y \\ Z \\ 1 \end{bmatrix}, \qquad \mathbf{K} = \begin{bmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{bmatrix}$$

Burada $\mathbf{K}$ içsel kalibrasyon matrisini (odak uzaklığı ve optik merkez), $[\mathbf{R}\mid\mathbf{t}] \in SE(3)$ ise kameranın dünyaya göre 6 serbestlik dereceli (6-DoF) dönme ve öteleme pozunu ifade eder.

### Açısal Çözünürlük (PPD) ve Bilgi Entropisi
Bir başa takılı ekranın görsel keskinliği, derece başına düşen piksel sayısı (Pixels Per Degree, **PPD**) ile ölçülür. İnsan gözünün 20/20 görüş keskinliğine yaklaşık olarak 60 PPD karşılık gelir:

$$\text{PPD} \approx \frac{N_h}{\theta_{\text{FoV}}}$$

Sensör-algoritma veri sıkıştırması ve belirsizlik ölçümü ise Shannon bilgi entropisiyle nicellenir:

$$H(X) = -\sum_i p_i \log_2 p_i$$

### Hareketten Fotona Gecikme ve Güç Yasası Ölçeklemesi
Kafa hareketinin algılanıp güncellenen görüntünün göze ulaşmasına kadar geçen süre ($\tau_{\text{MTP}}$), gerçek-sanal kayma hatasını ($\Delta \theta$) belirler. Sabit açısal hız $\omega$ altında:

$$\Delta \theta = \omega \cdot \tau_{\text{MTP}}$$

Algısal kalite veya model kayıp fonksiyonunun hesaplama ve enerji bütçesine ($C$) bağımlılığı çoğunlukla güç yasasıyla ölçeklenir:

$$L(C) \approx \left(\frac{C_0}{C}\right)^{\alpha}$$

### Yarar–Risk Dengesi
Giyilebilir AR donanımlarında optik görüş alanı, çözünürlük, işlem gücü ve pil ömrü birbirini doğrudan kısıtlar; yetenek artışı daima termal güvenlik, görsel konfor ve gizlilik denetimiyle birlikte yürütülmelidir.

| Alt Sistem | Ana Mühendislik Metriği | Tipik Hedef / Sınır | Başlıca Kısıt / Ödünleşim |
| :--- | :--- | :--- | :--- |
| **Optik & Ekran** | FoV, PPD, parlaklık ($\text{cd}\cdot\text{m}^{-2}$) | $\ge 30\text{–}60$ PPD, dış mekânda $>1500$ nit | Boyut, ağırlık, ışık verimliliği |
| **İzleme (VIO/SLAM)** | ATE, $\tau_{\text{MTP}}$, yeniden yerelleştirme | $\tau_{\text{MTP}} < 20\ \text{ms}$, hata $<1\ \text{cm}$ | Doku zayıf ortam, işlem gücü |
| **Hesaplama & Güç** | Watt başına FPS, cilt temas sıcaklığı | $<2\text{–}4\ \text{W}$ (hafif gözlük), $<40^\circ\text{C}$ | Batarya kapasitesi, gecikme |
| **İnsan Faktörleri** | Vergence-accommodation farkı | $\le 0.25\text{–}0.33\ \text{D}$ konfor bölgesi | Derinlik algısı ve göz yorgunluğu |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İlk İlkeler & Hipotez"] --> B["Baseline & Eval Harness"]
    B --> C["Prototip / Mimari Deney"]
    C --> D["Ablasyon & Stres Testi"]
    D --> E["Güvenlik, Etik & Yayın"]
    E -->|"Açık Kaynak Geri Bildirim"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Tasarım Atölyesi

**Problem:** Optik saydam (optical see-through) bir AR gözlüğünün yatay görüş alanı $\theta_{\text{FoV}} = 40^\circ$ ve her göz için yatay ekran çözünürlüğü $N_h = 1280$ pikseldir. Sistemin hareketten fotona gecikmesi ilk prototipte $\tau_{\text{MTP}}^{(1)} = 45\ \text{ms}$, optimize edilmiş ikinci prototipte ise $\tau_{\text{MTP}}^{(2)} = 15\ \text{ms}$'dir. Kullanıcı başını $\omega = 90^\circ/\text{s}$ hızla çevirdiğinde ve sanal bir uyarı etiketi $d = 2.0\ \text{m}$ uzaklıkta konumlandırıldığında: (a) Açısal çözünürlüğü (PPD) bulunuz. (b) Her iki prototip için açısal ve doğrusal kayma hatasını (mm cinsinden) hesaplayınız. (c) Sonuçları tasarım kararları açısından değerlendiriniz.

**Adım 1 — Açısal Çözünürlüğün (PPD) Hesabı:**

$$\text{PPD} = \frac{N_h}{\theta_{\text{FoV}}} = \frac{1280}{40^\circ} = 32\ \text{piksel/derece}$$

Her bir pikselin kapladığı açısal genişlik $\Delta \alpha = 1/32 = 0.03125^\circ \approx 1.875\ \text{ark-dakika}$'dır. Bu değer metin okumak için kullanılabilir düzeydedir ancak 20/20 keskinlik sınırının (60 PPD) yaklaşık yarısıdır.

**Adım 2 — Kayma Hatasının (Swim Error) Hesabı:**
- **Prototip 1 ($\tau = 0.045\ \text{s}$):**
  $$\Delta \theta_1 = 90^\circ/\text{s} \times 0.045\ \text{s} = 4.05^\circ$$
  Doğrusal kayma: $\Delta x_1 = d \cdot \tan(4.05^\circ) \approx 2.0 \times 0.0708 = 0.142\ \text{m} = 14.2\ \text{cm}$
- **Prototip 2 ($\tau = 0.015\ \text{s}$):**
  $$\Delta \theta_2 = 90^\circ/\text{s} \times 0.015\ \text{s} = 1.35^\circ$$
  Doğrusal kayma: $\Delta x_2 = d \cdot \tan(1.35^\circ) \approx 2.0 \times 0.0236 = 0.047\ \text{m} = 4.7\ \text{cm}$

**Adım 3 — Piksel Karşılığı ve Mühendislik Yorumu:**
İlk prototipte $4.05^\circ$'lik kayma, $4.05 \times 32 \approx 130$ piksellik belirgin bir “sanal nesne yüzmesi” (*swim*) yaratır; cerrahi veya hassas montaj kılavuzluğu için tamamen kabul edilemezdir. İkinci prototipte bile hızlı baş hareketinde 4.7 cm'lik artık hata kalır. Bu nedenle modern AR sistemleri ham gecikmeyi düşürmenin yanında **IMU tabanlı ileri tahmin (timewarp / late-stage reprojection)** uygulayarak algılanan gecikmeyi 5 ms'nin altına çekmeyi hedefler.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Daha Yüksek Ekran Çözünürlüğü Her Zaman Daha İyi Görüntü Demektir” Yanılgısı:** Çözünürlük tek başına anlamsızdır; görüş alanı (FoV) genişledikçe PPD düşer. Ayrıca gözlüğün modülasyon aktarım fonksiyonu (MTF) ve dalga kılavuzu dağılımı düşükse yüksek piksel sayısı bulanıklık nedeniyle boşa gider.
2. **VR ve AR Tasarım İlkelerinin Özdeş Olması:** Sanal gerçeklikte kullanıcı tamamen kapalı bir sahnedeyken, AR'de gerçek dünya ışığı optik kayıpla rekabet eder. Parlaklık, kontrast oranı, odak düzlemi ve dış ortam aydınlatması AR'de çok daha sert mühendislik sınırları oluşturur.
3. **Kamera FPS = Hareketten Fotona Gecikme Yanılgısı:** 60 Hz yenileme hızı (16.7 ms/kare), uçtan uca gecikmenin 16.7 ms olduğu anlamına gelmez. Pozlama, sensör okuma, SLAM çıkarımı, çizim (rendering) ve ekran sürücü gecikmeleri toplandığında 60 Hz bir sistem kolayca 50 ms üstüne çıkabilir.
4. **Hizalama Hatasının Yalnızca Yazılımsal Olduğu Varsayımı:** Mekanik esneme, sıcaklık değişimiyle odak kayması ve kamera-IMU zaman senkronizasyon sapmaları en gelişmiş SLAM algoritmalarının bile doğruluğunu sınırlar.

---

## 6. Öz Değerlendirme Soruları

1. Bir AR gözlüğünde yatay görüş alanı iki katına çıkarılıp ekran çözünürlüğü sabit bırakılırsa PPD ve algılanan metin keskinliği nasıl değişir?
   *İpucu: $\text{PPD} = N_h/\theta_{\text{FoV}}$ oranını inceleyiniz.*
2. IMU (ataletsel ölçüm birimi) ile kameranın birleştirildiği VIO mimarisi, yalnızca kamera kullanan görsel SLAM'e göre hızlı baş dönüşlerinde neden daha dayanıklıdır?
   *İpucu: Örnekleme frekansı (200–1000 Hz vs. 30–60 Hz) ve hareket bulanıklığı etkisini karşılaştırınız.*
3. Vergence-accommodation çatışması neden baş ağrısı ve göz yorgunluğuna yol açar?
   *İpucu: Göz eksenlerinin yakınsadığı mesafe ile merceğin odaklandığı sabit optik düzlem farkını açıklayınız.*
4. Optik saydam (OST) ve video saydam (VST) AR yaklaşımlarından hangisi güvenlik açısından elektrik kesintisi durumunda daha doğal bir geri dönüş (*fail-safe*) sunar?
   *İpucu: Gerçek dünya ışığının göze doğrudan ulaşıp ulaşmadığını düşününüz.*
5. Sürekli çalışan gözlüklü AR cihazlarında ham kamera görüntüsünü buluta göndermek yerine kenar cihazda (*on-device*) özellik çıkarmak hangi gizlilik ve gecikme avantajlarını sağlar?
   *İpucu: Kişisel veri minimizasyonu ve ağ gidiş-dönüş gecikmesini değerlendiriniz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Artırılmış Gerçeklik Mühendisliği* için en az 12 temel kavramı (PPD, FoV, SLAM, VIO, timewarp, MTF, wave-guide, $SE(3)$, kamera kalibrasyonu, vergence-accommodation, OST/VST, gecikme bütçesi) birbirine bağlayan bir sistem haritası çizin.
2. **Gecikme Bütçesi Tasarımı:** Bir AR gözlüğünde pozlama, transfer, izleme, render ve ekran tarama aşamalarına milisaniye payı dağıtarak toplam $\le 20\ \text{ms}$ hedefini tutturacak bir tablo hazırlayın.
3. **Çözümlü Problem Varyasyonu:** Yukarıdaki örnekte kullanıcı baş hızını $\omega = 150^\circ/\text{s}$ kabul edip $1.0\ \text{cm}$ doğrusal doğruluk elde etmek için izin verilebilecek azami $\tau_{\text{MTP}}$ değerini hesaplayın.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinden ilgili bölümü okuyarak 300 kelimelik eleştirel değerlendirme yazın.

---

## Kaynakça

- **R. T. Azuma** — *A Survey of Augmented Reality*, Presence: Teleoperators and Virtual Environments (1997).
- **P. Milgram & F. Kishino** — *A Taxonomy of Mixed Reality Visual Displays*, IEICE Transactions (1994).
- **S. M. LaValle** — *Virtual Reality*, Cambridge University Press.
- **R. Hartley & A. Zisserman** — *Multiple View Geometry in Computer Vision*, Cambridge University Press.
- **I. Goodfellow, Y. Bengio & A. Courville** — *Deep Learning*, MIT Press.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*, Pearson.
