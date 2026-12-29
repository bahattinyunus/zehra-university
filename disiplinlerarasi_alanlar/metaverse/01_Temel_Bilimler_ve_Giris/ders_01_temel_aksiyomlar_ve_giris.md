[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Metaverse: Temel Aksiyomlar ve Kuramsal Giriş
### *Metaverse · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Metaverse** ve uzamsal bilişim (spatial computing) disiplinini ayakta tutan bilgisayar grafiği aksiyomlarını, insan algısı ve optik-algısal gecikme yasalarını, dağıtık durum senkronizasyonu modellerini ve birlikte çalışabilirlik (interoperability) ilkelerini tanıtır. Gerçekçi bir sanal veya karma gerçeklik ekosistemi, yalnızca üç boyutlu bir oyun sahnesinden ibaret değildir; gerçek zamanlı fotogerçekçi/fizik temelli görüntüleme, düşük gecikmeli algı-motor döngüsü, kalıcı dağıtık ağ mimarisi ve kullanıcı güvenliği ile gizliliğini bir araya getiren karmaşık bir sistem mühendisliği problemidir. Kademe 02–04 arasındaki tüm XR donanımı, grafik motoru, dijital ikiz ve uzamsal etkileşim dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Sanal dünyaların düşünsel kökeni, 1965'te Ivan Sutherland'in *"Ultimate Display"* vizyonu ve 1968'de geliştirdiği ilk başa takılı ekran (HMD — *Sword of Damocles*) prototipine dayanır. 1992'de Neal Stephenson *Snow Crash* romanında "Metaverse" terimini popülerleştirdi; 1990'larda VRML ve 2000'lerde *Second Life* gibi çok kullanıcılı sanal dünyalar kalıcı çevrimiçi mekânların ilk sosyal laboratuvarları oldu. 2010'larda düşük maliyetli ataletsel ölçüm birimleri (IMU), yüksek çözünürlüklü OLED/LCD paneller ve modern GPU gölgelendirici boru hatları (programmable shaders) tüketici düzeyinde sanal ve karma gerçekliği mümkün kıldı. Bugün alan; endüstriyel dijital ikizler, cerrahi simülasyonlar, uzaktan mühendislik iş birliği ve eğitim ortamlarıyla olgun bir **uzamsal bilişim** mühendisliğine dönüşmüştür.

Epistemolojik açıdan "Metaverse" kavramını spekülatif söylemlerden arındırıp bilimsel bir temele oturtmak üç çekirdek ilkeyi gerektirir:

- **İlk İlkelerden Fizik, Optik ve Ağ Modellemesi:** Görsel varlık hissini (presence) sloganlarla değil; ışınım taşınımı (rendering equation), açısal çözünürlük (PPD), hareket-foton gecikmesi (MTP) ve ağ senkronizasyon sınırlarıyla ölçmek.
- **Tekrarlanabilir Performans ve Açık Standartlar:** Tekelci kapalı formatlar yerine `OpenXR` (donanım soyutlama), `OpenUSD` (sahne grafiği) ve `glTF` (varlık aktarımı) gibi açık standartlarla kare hızı, bellek ve bant genişliği ölçümlerini sabit senaryolarda doğrulamak.
- **İnsan Sağlığı, Gizlilik ve Toplumsal Yönetişim:** Biyometrik telemetri (göz izleme, yürüyüş, el hareketi), sanal taciz, bağımlılık ve hareket hastalığı (cybersickness) risklerini platform tasarımının ilk katmanında ele almak.

<!-- uaos:gorsel -->
![Sanal gerçeklik](../../../assets/lessons/virtual_reality.webp)

> **🔎 Kavram Odağı · Sanal gerçeklik** — Sanal gerçeklik (İngilizce: virtual reality; VR), teknoloji kullanılarak oluşturulan kurgular ile gerçek ve hayalin birleştirilmesidir. Sanal öğrenme ortamları, gelişen teknolojinin eğitim-öğretim ortamlarına dahil edilmesiyle birlikte öğrencilerin öğrenme deneyimlerini zenginleştirmek için tasarlanmış platformlardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sanal_ger%C3%A7eklik)
>
> *Görsel: European Space Agency · CC BY-SA 3.0 igo · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Reality_check_ESA384313.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Işık Taşınımı ve Görüntüleme Denklemi (Rendering Equation)

Sanal bir sahnedeki fiziksel gerçekçiliğin temel aksiyomu, 1986'da James Kajiya tarafından enerji korunumundan türetilen **görüntüleme denklemidir**:

$$L_o(\mathbf{x}, \omega_o) = L_e(\mathbf{x}, \omega_o) + \int_{\Omega} f_r(\mathbf{x}, \omega_i, \omega_o)\, L_i(\mathbf{x}, \omega_i)\, (\mathbf{n}\cdot \omega_i)\, \mathrm{d}\omega_i$$

Burada $L_o$ yüzeyden çıkış ışınırlığını (radiance), $L_e$ yüzeyin kendi yayımını, $f_r$ yüzeyin malzeme yanıtını (**BRDF**), $L_i$ gelen ışığı ve $(\mathbf{n}\cdot \omega_i)$ Lambert kosinüs terimini ifade eder. Bu integral analitik olarak çözülemediğinden gerçek zamanlı sistemler rasterizasyon, ekran uzayı yaklaşımları veya gürültü gidermeli ışın izleme (real-time ray tracing) ile yaklaşık çözüm üretir.

### Algısal Sınırlar: Açısal Çözünürlük (PPD) ve Hareket-Foton Gecikmesi (MTP)

Yukarıdaki görselde bir başlıkla çalışan kullanıcıda gerçeklik duygusunu (presence) belirleyen iki katı fizyolojik sınır vardır. Birincisi **derece başına piksel yoğunluğudur (PPD)**: insan gözünün foveal keskinliği yaklaşık $1$ yay-dakikaya ($\approx 60\,\mathrm{PPD}$) karşılık gelir. Görüş alanı $\mathrm{FOV}$ (derece) ve göz başına yatay çözünürlük $W_{\mathrm{piksel}}$ için:

$$\mathrm{PPD} \approx \frac{W_{\mathrm{piksel}}}{\mathrm{FOV}}$$

İkinci sınır ise kullanıcının başını çevirmesi ile ekranda yeni görüntünün foton olarak görünmesi arasında geçen **Motion-to-Photon (MTP)** gecikmesidir. Vestibülo-oküler refleksle çakışmaması ve mide bulantısı (cybersickness) yaratmaması için MTP gecikmesinin **$< 20\,\mathrm{ms}$** altında tutulması gerekir. Ayrıca çoğu sabit odaklı XR başlıkta gözlerin odaklandığı mesafe (vergence) ile ekranın optik odak düzlemi (accommodation) çelişir (**VAC — Vergence-Accommodation Conflict**); bu da uzun süreli kullanımlarda göz yorgunluğuna yol açar.

### Dağıtık Durum Senkronizasyonu ve Bant Genişliği Ölçeklemesi

Aynı sanal dünyada $N$ eş zamanlı avatar bulunduğunda, her kullanıcının konum/rotasyon güncellemesini diğer herkese doğrudan yayınlaması $O(N^2)$ ağ mesajı üretir; kalabalık bir etkinlikte bu maliyet hızla çöker. Bu nedenle dağıtık sanal dünyalar **İlgi Alanı Filtrelemesi (Area of Interest — AOI)**, uzamsal bölümleme (octree/grid), istemci tarafı tahmin (dead reckoning) ve sunucu yetkili (authoritative) delta sıkıştırma kullanır. Bilgi kuramı açısından (Shannon entropisi $H(X)$) bir avatarın durağan durduğu anlarda tam durum matrisi göndermek yerine yalnızca öngörüden sapma (residual) bilgisini iletmek bant genişliğini dramatik biçimde azaltır.

### Uzamsal Bilişim Bileşenlerinin Karşılaştırması

| Sistem Katmanı | Temel Darboğaz | Tipik Mühendislik Hedefi | Açık Standart / Protokol | Başlıca Başarısızlık Modu |
| :--- | :--- | :--- | :--- | :--- |
| **Görüntüleme (Rendering)** | GPU doldurma hızı ve gölgelendirici | $90$–$120\,\mathrm{Hz}$ ($8.3$–$11.1\,\mathrm{ms/kare}$) | `Vulkan`, `WebGPU`, `OpenXR` | Kare düşmesi (judder), termal kısma |
| **Optik ve Ekran** | PPD, ağırlık, VAC, FOV | $\ge 30$–$60\,\mathrm{PPD}$, $\ge 100^\circ\,\mathrm{FOV}$ | Pancake / waveguide optik | Ekran ızgarası (screen-door), yorgunluk |
| **İzleme ve Girdi (Tracking)** | Hareket-foton gecikmesi (MTP) | $< 20\,\mathrm{ms}$ (6-DoF) | SLAM, IMU + kamera füzyonu | Kayma (drift), örtülme (occlusion) |
| **Ağ ve Kalıcı Sahne** | $O(N^2)$ durum yayını | $< 50$–$80\,\mathrm{ms}$ RTT, AOI | `OpenUSD`, `glTF`, `WebRTC`/QUIC | Desenkronizasyon, kauçuk bant etkisi |

---

## 3. Kavramsal Uzamsal Bilişim (XR) Çalışma Döngüsü

```mermaid
flowchart LR
    A["6-DoF Sensör & IMU İzleme"] --> B["Sahne Durumu & Ağ Senkronu (AOI)"]
    B --> C["Fizik & Etkileşim Güncellemesi"]
    C --> D["Stereoskopik Görüntüleme (Çift Göz)"]
    D --> E["Zaman Kaydırma (Reprojection) & Ekran"]
    E -->|"Kullanıcı Hareketi (< 20 ms)"| A
```

---

## 4. Adım Adım Çözümlü Örnek: XR Başlık Bütçesi ve Ağ Bant Genişliği Hesabı

**Problem:** Yeni bir sanal eğitim laboratuvarı için iki mühendislik bütçesi doğrulanacaktır:
1. Göz başına $2\,160 \times 2\,160$ piksel çözünürlük, $100^\circ$ yatay görüş alanı ve $90\,\mathrm{Hz}$ yenileme hızı kullanan bir XR başlığın ortalama **PPD** değeri, **kare süresi bütçesi** ve saniyedeki toplam piksel gölgelendirme yükü (iki göz birlikte) nedir?
2. Aynı sanal konferans salonunda $N = 200$ avatar bulunmaktadır; her avatar $20\,\mathrm{Hz}$ hızında ve güncelleme başına $40\,\mathrm{bayt}$ (konum + quaternion rotasyon + ses durumu) veri üretmektedir. **Saf tam yayın ($O(N^2)$)** ile **kişi başına yalnızca en yakın $k = 20$ komşuyu ileten AOI** mimarisinin sunucu çıkış (egress) bant genişliklerini karşılaştırın.

**Adım 1 — PPD, Kare Süresi ve Piksel Yükü:**
Yatay ortalama açısal çözünürlük:
$$\mathrm{PPD} = \frac{2\,160}{100} = 21.6\,\mathrm{PPD}$$
Bu değer insan gözünün $60\,\mathrm{PPD}$ sınırının yaklaşık üçte biridir; dolayısıyla çok küçük teknik metinler veya devre şemaları yakına getirilmeden keskin okunamaz. $90\,\mathrm{Hz}$ tazeleme hızı için toplam kare bütçesi:
$$t_{\mathrm{kare}} = \frac{1\,000\,\mathrm{ms}}{90} \approx 11.11\,\mathrm{ms}$$
Stereo görüntüleme (iki göz) için saniyede işlenen piksel sayısı (kenar bozulma düzeltmesi ve supersampling öncesi):
$$\text{Piksel hızı} = 2 \times 2\,160 \times 2\,160 \times 90 \approx 8.40 \times 10^8\,\mathrm{piksel/s} = 840\,\mathrm{MP/s}$$
Mercek bükülmesi düzeltmesi için genelde $1.4\times$ supersampling gerektiğinden gerçek yük $\sim 1.65\,\mathrm{GP/s}$ düzeyine çıkar. **Foveated rendering** (gözün baktığı merkez dışını düşük çözünürlükte çizme) bu yükü $\%50$–$70$ azaltabilir.

**Adım 2 — Ağ Bant Genişliği Karşılaştırması:**
Tek bir avatarın ürettiği ham güncelleme hızı $20 \times 40 = 800\,\mathrm{bayt/s} = 6.4\,\mathrm{kbps}$'dir.

- **Saf tam yayın ($N(N-1)$ alıcı-gönderici çifti):**
  $$BW_{\mathrm{tam}} = 200 \times 199 \times 6.4\,\mathrm{kbps} = 254.72\,\mathrm{Mbps}$$
  (Oysa $N = 1\,000$ olduğunda bu rakam $6.4\,\mathrm{Gbps}$'ye fırlayarak karesel patlama yaratır!)
- **AOI filtrelemeli ($k = 20$ yakın komşu):**
  $$BW_{\mathrm{AOI}} = 200 \times 20 \times 6.4\,\mathrm{kbps} = 25.60\,\mathrm{Mbps}$$
  Yalnızca basit bir uzamsal komşuluk filtresiyle sunucu çıkış trafiği yaklaşık **$10$ kat** küçültülmüştür; uzak avatarlar için güncelleme frekansı $20\,\mathrm{Hz}$'den $2\,\mathrm{Hz}$'e düşürülerek ek kazanç sağlanır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Metaverse mutlaka kripto/blokzincir veya VR gözlük gerektirir"
Uzamsal bilişim ve kalıcı çok kullanıcılı dünyalar teknik olarak blokzincirden bağımsızdır; WebRTC, oyun motorları ve açık sahne standartlarıyla (`OpenUSD`, `glTF`) masaüstü, mobil veya XR cihazlarda da çalışabilir. Blokzincir yalnızca dijital varlık sahipliği veya merkeziyetsiz ödeme katmanlarından biri olarak isteğe bağlı entegre edilir.

### Yanılgı 2: "Yüksek ekran çözünürlüğü (4K) tek başına keskin görüntü sağlar"
Bir akıllı telefonda 4K ekran olağanüstü keskin görünürken, aynı piksel sayısı $100^\circ$ FOV'lu bir VR merceğine yayıldığında PPD hızla düşer ve tekil pikseller belirginleşir. Optik performansı değerlendirirken ham piksel sayısı yerine her zaman **PPD** esas alınmalıdır.

### Yanılgı 3: "Klasik 2D web arayüzlerini 3D boşluğa yapıştırmak iyi bir XR tasarımıdır"
İnsanların derinlik algısı, boyun ergonomisi ve kol yorgunluğu (**Gorilla Arm** etkisi) masaüstü kullanımından tamamen farklıdır. Etkili uzamsal deneyim, 2D pencereleri çoğaltmak yerine nesne ölçeğini, dokunsal/sesli ipuçlarını ve doğal bakış-el etkileşimini kullanmalıdır.

### Yanılgı 4: "VR'da toplanan veriler yalnızca ekran görüntüsüdür"
Baş ve göz izleme, gözbebeği büyüklüğü, el titremesi ve yürüme ritmi, kişinin dikkat durumunu, yorgunluğunu ve bazı nörolojik/duygusal eğilimlerini ortaya çıkarabilen son derece hassas **biyometrik** verilerdir. Bu nedenle yerel cihazda işleme (on-device processing) ve veri minimizasyonu temel gizlilik kuralı olmalıdır.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Metaverse / Uzamsal Bilişim* için görüntüleme denklemi, BRDF, PPD, MTP gecikmesi, VAC, 6-DoF SLAM, foveated rendering, AOI, dead reckoning, `OpenXR`, `OpenUSD` ve biyometrik gizlilik kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Yukarıdaki örnekte $20$ milisaniyelik MTP bütçesinin sensör okuma, CPU/ağ, GPU çizim ve ekran tarama aşamaları arasında nasıl paylaştırılacağını gösteren bir gecikme bütçe tablosu hazırlayın.
3. **Başlangıç Problemi:** $60\,\mathrm{PPD}$ ("retina düzeyinde") görsel keskinliğe ulaşmak ve $110^\circ$ yatay görüş alanını kapsamak için göz başına yaklaşık kaç yatay piksel gerektiğini hesaplayın ve $120\,\mathrm{Hz}$'de stereo piksel hızını bulun.
4. **Literatür Özeti:** Steven M. LaValle'in ücretsiz çevrimiçi *Virtual Reality* kitabının algısal veya izleme bölümünden birini okuyup 300 kelimelik eleştirel özet yazın.

---

## 7. Öz Değerlendirme Soruları

1. **Sanal gerçeklikte Motion-to-Photon (MTP) gecikmesinin $20\,\mathrm{ms}$ sınırını aşması neden hareket hastalığına yol açar?**  
   *İpucu:* İç kulaktaki vestibüler sistemin anlık hareket sinyali ile görsel sistemdeki gecikmiş sahne arasındaki duyusal uyuşmazlık.
2. **$100^\circ$ görüş alanında insan gözünün foveal keskinliği olan $60\,\mathrm{PPD}$'yi yakalamak neden bugünkü GPU ve bant genişliği için zordur?**  
   *İpucu:* Göz başına $\sim 6\,000 \times 6\,000$ piksel gerekir; foveated rendering olmadan saniyede milyarlarca piksel gölgelenmelidir.
3. **Görüntüleme denklemindeki (Kajiya) $f_r(\mathbf{x}, \omega_i, \omega_o)$ (BRDF) terimi fiziksel olarak neyi temsil eder?**  
   *İpucu:* Yüzeyin gelen bir ışık yönünden çıkan bir gözlem yönüne ne oranda yansıma yaptığını (pürüzlülük, metaliklik vb.).
4. **Kalabalık çok kullanıcılı sanal dünyalarda Area of Interest (AOI) algoritması hangi karmaşıklık patlamasını engeller?**  
   *İpucu:* Herkesin herkese yayın yaptığı $O(N^2)$ ağ ve işlem yükünü yerel komşulukla yaklaşık $O(N \cdot k)$ düzeyine indirir.
5. **Sabit odak düzlemli ekranlarda Vergence-Accommodation Conflict (VAC) nedir ve kullanıcıyı nasıl etkiler?**  
   *İpucu:* Gözlerin yakındaki bir sanal nesneye içe doğru bakarken (vergence) merceğin fiziksel ekran mesafesine odaklanması (accommodation) arasındaki çelişki.

---

## Kaynakça

- **S. M. LaValle** — *Virtual Reality* (Cambridge University Press, 2023): Algı, optik, izleme ve hareket hastalığı matematiği.
- **M. Pharr, W. Jakob & G. Humphreys** — *Physically Based Rendering: From Theory to Implementation* (4. Baskı, MIT Press): Görüntüleme denklemi ve ışın izleme kanonu.
- **T. Akenine-Möller et al.** — *Real-Time Rendering* (4. Baskı, CRC Press): GPU boru hattı, gölgelendiriciler ve kare bütçesi optimizasyonu.
- **J. T. Kajiya** — *The Rendering Equation* (ACM SIGGRAPH, 1986): Fotogerçekçi görüntü sentezinin kurucu makalesi.
- **Khronos Group / AOUSD** — *OpenXR & OpenUSD Specification Notes*: Uzamsal donanım ve sahne birlikte çalışabilirlik standartları.
