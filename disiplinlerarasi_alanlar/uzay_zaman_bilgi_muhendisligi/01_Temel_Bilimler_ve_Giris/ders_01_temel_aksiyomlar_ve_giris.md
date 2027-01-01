[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Uzay Zaman Bilgi Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Uzay Zaman Bilgi Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Basitlik ve güvenilirlik, mühendislik zarafetinin ayrılmaz iki yüzüdür.” — **Edsger W. Dijkstra***

Bu modül, **Uzay Zaman Bilgi Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Uzay zaman bilgi mühendisliği, klasik Newtonian mutlak zaman varsayımını terk ederek bilgi aktarım hızının ışık hızı ($c$) ile sınırlı olduğunu ve saatlerin kütleçekim potansiyeli ile bağıl hıza göre farklı hızlarda işlediğini başlangıç aksiyomu kabul eder. Dağıtık uzay ağları, hassas zamanlama (PNT) ve uydu navigasyon sistemleri bu fiziksel sınırların mühendislik düzeyinde yönetilmesini gerektirir.

Giriş aşamasında öğrenci, elektromanyetik yayılım gecikmesiyle göreli zaman sapmalarının neden doğrudan konum ve senkronizasyon hatasına dönüştüğünü mertebe analiziyle kavrar. Bu temel aksiyomlar, ileriki kademelerde derin uzay haberleşmesi, atomik saat toplulukları ve uzay-zaman tabanlı veri tutarlılığı protokollerini kurmanın zorunlu dilidir.

---

## 1. Epistemik Çekirdek İlkeler

- **Soyutlama ve Arayüz Sözleşmeleri:** Karmaşık donanım, ağ ve yazılım katmanlarını deterministik arayüzlerle ayrıştırarak bakım ve ölçeklenebilirlik sağlamak.
- **Algoritmik ve Kaynak Verimliliği:** Zaman-bellek karmaşıklığını ($\mathcal{O}$-notasyonu) gecikme, bant genişliği ve enerji bütçesiyle birlikte optimize etmek.
- **Doğrulanabilirlik ve Güvenlik:** Biçimsel yöntemler, otomatik test piramidi ve tehdit modellemesiyle sistem değişmezlerini güvenceye almak.

<!-- uaos:gorsel -->
![Coğrafi bilgi sistemi](../../../assets/lessons/geographic_information_system.webp)

> **🔎 Kavram Odağı · Coğrafi bilgi sistemi** — Coğrafi bilgi sistemi (CBS); Dünya üzerindeki karmaşık sosyal, ekonomik, çevresel vb. sorunların çözümüne yönelik mekana/konuma dayalı karar verme süreçlerinde kullanıcılara yardımcı olmak üzere, büyük hacimli coğrafi verilerin toplanması, depolanması, işlenmesi, yönetimi, mekansal analizi, sorgulaması ve sunulması… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Co%C4%9Frafi_bilgi_sistemi)
>
> *Görsel: original image: Geo arbo vectorization: Own work · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Fig_4.4.svg)*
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

1. **Kavram Haritası:** *Uzay Zaman Bilgi Mühendisliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Uydu Zaman Senkronizasyonunda Görelilik Sapması ve Konum Hatası

Orta Dünya yörüngesindeki bir navigasyon uydusunda ($r \approx 26{,}560\ \mathrm{km}$, yörünge hızı $v \approx 3{,}87\ \mathrm{km/s}$) yer alan atomik saat, yeryüzündeki ($R_E \approx 6{,}371\ \mathrm{km}$) referans saatle karşılaştırılıyor. Bir günlük sürede ($T = 86{,}400\ \mathrm{s}$) iki temel göreli etki ortaya çıkar ($c = 2{,}998 \times 10^8\ \mathrm{m/s}$).

1. Özel görelilik (hız kaynaklı yavaşlama):

$$\frac{\Delta\tau_{\text{ÖG}}}{T} \approx -\frac{v^2}{2c^2} = -\frac{(3{,}87 \times 10^3)^2}{2 \times (2{,}998 \times 10^8)^2} \approx -8{,}33 \times 10^{-11} \implies -7{,}2\ \mathrm{\mu s/gün}$$

2. Genel görelilik (zayıf yerçekiminde hızlanma, $\Delta\Phi/c^2 \approx +5{,}3 \times 10^{-10}$): yaklaşık $+45{,}8\ \mathrm{\mu s/gün}$.
3. Net göreli saat kayması ve karşılık gelen günlük konum hatası:

$$\Delta t_{\text{net}} = +45{,}8 - 7{,}2 = +38{,}6\ \mathrm{\mu s/gün}$$

$$\Delta x = c \cdot \Delta t_{\text{net}} \approx (3{,}0 \times 10^8) \times (38{,}6 \times 10^{-6}) \approx 11{,}580\ \mathrm{m} \approx 11{,}6\ \mathrm{km/gün}$$

Yalnızca birkaç mikrosaniyelik zaman sapması düzeltilmezse sistem bir günde kilometrelerce hatalı konum üretir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Görelilik Yalnızca Kozmolojide Önemlidir:** Günlük hayatta kullanılan GPS/GNSS alıcıları bile genel ve özel görelilik düzeltmeleri olmadan çalışamaz.
2. **Bilgi Anlık Olarak Senkronize Edilebilir:** Işık hızı sınırı nedeniyle farklı noktalardaki düğümler arasında fiziksel yayılım gecikmesi ($d/c$) sıfırlanamaz.
3. **Özel ve Genel Görelilik Aynı Yönde Kaydırır:** Uydu hızı saati yavaşlatırken, yüksek irtifadaki zayıf yerçekimi potansiyeli saati daha büyük ölçüde hızlandırır.

---

## 7. Öz Değerlendirme Soruları

1. Yalnız $10\ \mathrm{ns}$ ($10^{-8}\ \mathrm{s}$) büyüklüğünde bir zaman senkronizasyon hatası yaklaşık kaç metre konum hatası üretir?
   *İpucu: $\Delta x = c \cdot \Delta t = (3{,}0 \times 10^8)(10^{-8}) = 3{,}0\ \mathrm{m}$ hata üretir.*
2. Alçak Dünya yörüngesindeki (LEO) bir uyduda özel görelilik etkisi MEO'ya göre neden daha büyüktür?
   *İpucu: Dünya'ya daha yakın yörüngede hız $v$ arttığından $-v^2/(2c^2)$ terimi büyür; net kayma işareti bile tersine dönebilir.*
3. Dünya yüzeyindeki deniz seviyesi saatleri ile dağ tepesindeki bir atomik saat neden farklı hızda ilerler?
   *İpucu: Kütleçekimsel potansiyel farkı nedeniyle daha yüksekteki saat genel görelilik gereği hafifçe daha hızlı işler.*

---

## 8. Kanonik Giriş Kaynakları

- **Martin Kleppmann** — *Designing Data-Intensive Applications*: Dağıtık veri sistemleri, replikasyon ve güvenilirlik mimarisi.
- **Thomas H. Cormen et al.** — *Introduction to Algorithms (CLRS)*: Algoritmik analiz ve temel veri yapıları kanonu.
- **Ian Sommerville / R. Pressman** — *Software Engineering*: Süreç modelleri, gereksinim ve kalite güvence temelleri.
- **James F. Kurose & Keith W. Ross** — *Computer Networking: A Top-Down Approach*: Uygulamadan fiziksel katmana ağ mimarisi.
