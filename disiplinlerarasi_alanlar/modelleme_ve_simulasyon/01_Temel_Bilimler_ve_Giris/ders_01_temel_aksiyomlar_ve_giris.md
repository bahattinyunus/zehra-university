[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Modelleme ve Simülasyon: Temel Aksiyomlar ve Kuramsal Giriş
### *Modelleme ve Simülasyon · Kademe 01 Ders ve Uygulama Modülü*

> *“Basitlik ve güvenilirlik, mühendislik zarafetinin ayrılmaz iki yüzüdür.” — **Edsger W. Dijkstra***

Bu modül, **Modelleme ve Simülasyon** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Modelleme ve Simülasyon, doğadaki ve mühendislik sistemlerindeki sürekli dinamik süreçleri matematiksel denklemlere döküp dijital bilgisayarda ayrık zaman adımlarıyla çözme disiplinidir. Sürekli bir model (diferansiyel denklem) ile bilgisayarın ürettiği sayısal çözüm arasında her zaman kesme hatası (truncation error), yuvarlama hatası ve kararlılık sınırı bulunur. Bu nedenle disiplinin temel aksiyomu, doğrulama (verification: denklemi doğru çözmek) ile geçerleme (validation: doğru denklemi çözmek) süreçlerinin birbirinden kesin biçimde ayrılmasıdır.

Kademe 01 kuramsal giriş çerçevesi, birinci dereceden bir adi diferansiyel denklemin (ODE) İleri Euler yöntemiyle adım boyuna ($h$) bağlı duyarlılığını somutlaştırır. Kararlılık bölgesi dışında seçilen büyük bir zaman adımı, fiziksel olarak sönümlenen bir sistemi sayısal olarak patlatabilir veya sahte sıfıra çökertebilir.

---

## 1. Epistemik Çekirdek İlkeler

- **Soyutlama ve Arayüz Sözleşmeleri:** Karmaşık donanım, ağ ve yazılım katmanlarını deterministik arayüzlerle ayrıştırarak bakım ve ölçeklenebilirlik sağlamak.
- **Algoritmik ve Kaynak Verimliliği:** Zaman-bellek karmaşıklığını ($\mathcal{O}$-notasyonu) gecikme, bant genişliği ve enerji bütçesiyle birlikte optimize etmek.
- **Doğrulanabilirlik ve Güvenlik:** Biçimsel yöntemler, otomatik test piramidi ve tehdit modellemesiyle sistem değişmezlerini güvenceye almak.

<!-- uaos:gorsel -->
![Hesaplamalı akışkanlar dinamiği](../../../assets/lessons/computational_fluid_dynamics.webp)

> **🔎 Kavram Odağı · Hesaplamalı akışkanlar dinamiği** — Hesaplamalı akışkanlar dinamiği (HAD), nümerik analiz ve veri yapıları kullanarak akışkan akışı problemlerini analiz eden ve çözmeye çalışan akışkanlar mekaniğinin bir dalıdır. Akışkanın akışını ve sınır değerlerince tanımlanmış yüzey ile olan etkileşimlerini hesaplamak için bilgisayarları kullanılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hesaplamal%C4%B1_ak%C4%B1%C5%9Fkanlar_dinami%C4%9Fi)
>
> *Görsel: Lawrence Livermore National Laboratory · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Rayleigh-Taylor_instability.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Amdahl Yasası
Paralelleştirilemeyen kesir $s$ ve işlemci sayısı $P$ için kuramsal hızlanma sınırı.

$$S(P) = \frac{1}{s + \frac{1 - s}{P}}$$

### Little Yasası
Kararlı kuyruk sistemlerinde ortalama öğe sayısı $L$, varış hızı $\lambda$ ve bekleme süresi $W$ ilişkisi.

$$L = \lambda \cdot W$$

### Shannon Kanal Kapasitesi
Bant genişliği $B$ ve sinyal-gürültü oranı $SNR$ altında hatasız maksimum iletim hızı.

$$C = B \log_2(1 + \mathrm{SNR})$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Gereksinim & Tehdit Analizi"] --> B["Sistem Mimarisi & Veri Modeli"]
    B --> C["Çekirdek Uygulama & Otomasyon"]
    C --> D["Test, Doğrulama & Kıyaslama"]
    D --> E["Üretim Dağıtımı & Gözlemlenebilirlik"]
    E -->|"Geri Bildirim & SLO"| A
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Modelleme ve Simülasyon* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İleri Euler Yönteminde Adım Boyu ($h$), Hata ve Kararlılık Sınırı

Radyoaktif bozunma veya RC devre deşarjını temsil eden $\frac{dy}{dt} = -2y$, $y(0) = 1$ başlangıç değer problemi $t = 1\,\text{s}$ anında çözülmektedir. Analitik gerçek çözüm $y(1) = e^{-2} \approx 0{,}1353$'tür. İleri Euler güncellemesi $y_{n+1} = y_n + h(-2y_n) = (1 - 2h)y_n$ şeklindedir.

1. **Kararlılık sınırı:** $|1 - 2h| \le 1 \implies 0 < h \le 1{,}0\,\text{s}$ olmalıdır.
2. **$h = 0{,}50\,\text{s}$ ($2$ adım):**
$$y_1 = (1 - 1{,}0)(1) = 0, \qquad y_2 = 0$$
Bağıl hata $\%100$'dür; sistem iki adımda yapay olarak tamamen sönmüş görünür.
3. **$h = 0{,}25\,\text{s}$ ($4$ adım):**
$$y_4 = (1 - 0{,}50)^4 \cdot 1 = (0{,}50)^4 = 0{,}0625$$
Bağıl hata: $\frac{|0{,}0625 - 0{,}1353|}{0{,}1353} \times 100 \approx \%53{,}82$.
4. **Sayısal yorum:** İleri Euler birinci dereceden ($O(h)$) bir yöntem olduğundan hatayı $\%1$'in altına indirmek için çok küçük adım gerekir; aynı işlem bütçesiyle dördüncü dereceden Runge-Kutta (RK4, $O(h^4)$) dramatik biçimde daha yüksek doğruluk sağlar.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Karmaşık Simülasyon Modeli Her Zaman Daha Doğrudur:** Aşırı parametreli modeller aşırı uyum (overfitting) üretir ve deneysel veriyle kalibre edilemeyen parametreler belirsizliği büyütür.
2. **Simülasyon Çökmeden Bir Sayı Ürettiyse Çözüm Doğrudur:** Kararlılık sınırındaki bir çözüm çökmez ama %54 veya %100 hata içerebilir; adım boyu yakınsama (mesh/step independence) testi şarttır.
3. **Doğrulama (Verification) ve Geçerleme (Validation) Aynı Anlama Gelir:** Doğrulama kodun matematiksel modeli doğru çözdüğünü, geçerleme ise seçilen modelin gerçek fiziksel dünyayı temsil ettiğini kanıtlar.

---

## 7. Öz Değerlendirme Soruları

1. Aynı denklemde adım boyu $h = 1{,}25\,\text{s}$ seçilirse $y_1$ ve $y_2$ değerleri hangi işaretle ve büyüklükle salınır?
   *İpucu: $1 - 2(1{,}25) = -1{,}5$ çarpanının karesel büyümesini inceleyerek sayısal kararsızlığı gösterin.*
2. $h = 0{,}10\,\text{s}$ (10 adım) kullanıldığında $y_{10} = (0{,}8)^{10} \approx 0{,}1074$ çıkar; bağıl hata %53,82'den kaça düşer?
   *İpucu: $|0{,}1074 - 0{,}1353| / 0{,}1353$ oranını hesaplayarak $O(h)$ yakınsama hızını gözlemleyin.*
3. Çok farklı zaman ölçeklerine sahip 'katı' (stiff) diferansiyel denklemlerde neden açık Euler yerine örtük (implicit) yöntemler tercih edilir?
   *İpucu: Büyük negatif özdeğerlerin açık yöntemlerde izin verilen $h$ adımını nasıl aşırı küçülttüğünü açıklayın.*

---

## 8. Kanonik Giriş Kaynakları

- **Martin Kleppmann** — *Designing Data-Intensive Applications*: Dağıtık veri sistemleri, replikasyon ve güvenilirlik mimarisi.
- **Thomas H. Cormen et al.** — *Introduction to Algorithms (CLRS)*: Algoritmik analiz ve temel veri yapıları kanonu.
- **Ian Sommerville / R. Pressman** — *Software Engineering*: Süreç modelleri, gereksinim ve kalite güvence temelleri.
- **James F. Kurose & Keith W. Ross** — *Computer Networking: A Top-Down Approach*: Uygulamadan fiziksel katmana ağ mimarisi.
