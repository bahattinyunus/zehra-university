[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Adli Bilişim Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Adli Bilişim Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Basitlik ve güvenilirlik, mühendislik zarafetinin ayrılmaz iki yüzüdür.” — **Edsger W. Dijkstra***

Bu modül, **Adli Bilişim Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Adli Bilişim Mühendisliği, Edmund Locard'ın "her temas bir iz bırakır" ilkesinin sayısal ortama taşınmasıyla şekillenmiş, hukuk ile bilgisayar mühendisliğinin kesiştiği kanıt temelli bir disiplindir. ISO/IEC 27037 ve NIST SP 800-86 standartlarına göre dijital bir delilin mahkemede kabul edilebilir olması; orijinal medyada tek bir bit dahi değiştirilmeden elde edilmesine (yazma koruyucu / write-blocker), kesintisiz delil zincirine (chain of custody) ve kriptografik özet (hash) değerleriyle bütünlüğünün doğrulanmasına bağlıdır.

Kademe 01 temel aksiyomları üç direğe dayanır: uçucu verinin (RAM, ağ oturumları) kalıcı disk verisinden önce toplanması (uçuculuk sırası), bit-düzeyi adli imajlama ve çakışma direnci yüksek SHA-256 doğrulaması. Bu ilkelerden en ufak bir sapma, teknik olarak doğru bir bulguyu dahi hukuken geçersiz (meyvesi zehirli ağaç) hâle getirebilir.

---

## 1. Epistemik Çekirdek İlkeler

- **Soyutlama ve Arayüz Sözleşmeleri:** Karmaşık donanım, ağ ve yazılım katmanlarını deterministik arayüzlerle ayrıştırarak bakım ve ölçeklenebilirlik sağlamak.
- **Algoritmik ve Kaynak Verimliliği:** Zaman-bellek karmaşıklığını ($\mathcal{O}$-notasyonu) gecikme, bant genişliği ve enerji bütçesiyle birlikte optimize etmek.
- **Doğrulanabilirlik ve Güvenlik:** Biçimsel yöntemler, otomatik test piramidi ve tehdit modellemesiyle sistem değişmezlerini güvenceye almak.

<!-- uaos:gorsel -->
![Sabit disk sürücüsü](../../../assets/lessons/hard_disk_drive.webp)

> **🔎 Kavram Odağı · Sabit disk sürücüsü** — Sabit disk sürücüsü ya da hard disk kısaca HDD veri depolanması amacı ile kullanılan manyetik kayıt ortamı. Sabit disklerin en yoğun kullanım yeri bilgisayarlardır. Ses, görüntü, yazılımlar, veritabanları gibi büyük miktarlarda bilgi, gerektiğinde kullanılmak üzere sabit disklerde saklanır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sabit_disk_s%C3%BCr%C3%BCc%C3%BCs%C3%BC)
>
> *Görsel: User5515 · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ST3320620AS.jpg)*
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

1. **Kavram Haritası:** *Adli Bilişim Mühendisliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Adli Disk İmajlama Süresi ve Kriptografik Bütünlük (SHA-256) Analizi

Bir siber olay müdahalesinde şüpheli iş istasyonundaki $4\,\text{TB}$ ($4{,}000{,}000\,\text{MB}$, ondalık SI) boyutundaki SSD sürücüden donanımsal yazma koruyucu (write-blocker) üzerinden bit-düzeyi imaj ve eşzamanlı SHA-256 özeti alınacaktır. Sürekli okuma/yazma darboğaz hızı $v = 250\,\text{MB/s}$'dir.

1. **Tek geçişli imajlama süresi:**
$$t = \frac{4{,}000{,}000\,\text{MB}}{250\,\text{MB/s}} = 16{,}000\,\text{s} = \frac{16{,}000}{3600} \approx 4{,}44\,\text{saat}$$
İmaj sonrası ayrıca bağımsız doğrulama okumasını çalıştırmak toplam sahada kalma süresini yaklaşık $8{,}89\,\text{saat}$'e çıkarır.
2. **Özet algoritması çakışma güvenliği (Doğum günü sınırı):**
- Eski **MD5** ($128$-bit) teorik sınırı $2^{64}$ iken pratik seçilmiş önekli çakışmalar dakikalar içinde üretilebilmektedir.
- **SHA-256** ($256$-bit) için doğum günü sınırı $\approx 2^{128} \approx 3{,}4 \times 10^{38}$ denemedir; pratik manipülasyon olasılığı ihmal edilebilir düzeydedir.
3. **Adli yorum:** İki ayrı araçla aynı SHA-256 çıktısının elde edilmesi, delilin kopyalama sürecinde tek bir bitinin dahi değişmediğinin matematiksel güvencesidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Klasörleri Kopyalamak Adli İmaj Almakla Eşdeğerdir:** Standart dosya kopyalama silinmiş alanları, ayrılmamış (unallocated) sektörü ve zaman damgalarını (MAC times) kaybeder veya bozar.
2. **Bilgisayarın Fişini Çekmek Her Zaman En Güvenli Adımdır:** Disk şifreleme anahtarları (BitLocker/LUKS) ve aktif zararlı süreçler yalnızca RAM'de bulunur; güç kesildiğinde bu uçucu deliller kalıcı olarak kaybolur.
3. **MD5 Tek Başına Mahkeme Delili Doğrulamasında Hâlâ Yeterlidir:** Bilinen çakışma saldırıları nedeniyle SHA-256 veya çiftli özet (ör. SHA-256 + SHA-512) günümüz standardıdır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı 4 TB sürücü USB 3.0 yerine 100 MB/s darboğazlı eski bir bağlantıdan kopyalansaydı tek geçişli imaj süresi kaç saat olurdu?
   *İpucu: 4.000.000 MB değerini 100 MB/s'ye bölüp 3.600'e oranlayın.*
2. Büyük kurumsal veri merkezlerinde 4 TB yerine 40 TB bellek-disk havuzu varsa olay müdahale uzmanı neden canlı triyaj ve mantıksal toplama yapar?
   *İpucu: Zaman kısıtı ve iş sürekliliği baskısıyla tam bit-düzeyi imajlama arasındaki operasyonel ödünleşimi tartışın.*
3. Adli kopyadaki tek bir bitin değişmesi SHA-256 çıktısında yaklaşık kaç bitin değişmesine yol açar?
   *İpucu: Kriptografik özet fonksiyonlarının çığ etkisini (avalanche effect; beklenen ~%50 bit değişimi) açıklayın.*

---

## 8. Kanonik Giriş Kaynakları

- **Martin Kleppmann** — *Designing Data-Intensive Applications*: Dağıtık veri sistemleri, replikasyon ve güvenilirlik mimarisi.
- **Thomas H. Cormen et al.** — *Introduction to Algorithms (CLRS)*: Algoritmik analiz ve temel veri yapıları kanonu.
- **Ian Sommerville / R. Pressman** — *Software Engineering*: Süreç modelleri, gereksinim ve kalite güvence temelleri.
- **James F. Kurose & Keith W. Ross** — *Computer Networking: A Top-Down Approach*: Uygulamadan fiziksel katmana ağ mimarisi.
