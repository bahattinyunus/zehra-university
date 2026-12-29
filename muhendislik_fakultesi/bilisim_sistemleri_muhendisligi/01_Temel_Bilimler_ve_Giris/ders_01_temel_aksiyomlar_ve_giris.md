[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Bilişim Sistemleri Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Bilişim Sistemleri Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Basitlik ve güvenilirlik, mühendislik zarafetinin ayrılmaz iki yüzüdür; karmaşıklık yönetilmediğinde sistemin sessiz düşmanıdır.” — **Edsger W. Dijkstra***

Bu modül, **Bilişim Sistemleri Mühendisliği** disiplinini ayakta tutan temel aksiyomları, sosyoteknik sistem mimarisini, performans ve kuyruk yasalarını (Amdahl, Little, Shannon), veri modelleme ve dağıtık sistem ödünleşimlerini (CAP teoremi), ayrıca siber güvenlik ve güvenilirlik (CIA üçlüsü ve SLO/SLA) temellerini bütüncül olarak tanıtır. Kademe 02–04 arasındaki veritabanı sistemleri, yazılım mimarisi, bilgisayar ağları, bulut bilişim ve bilgi güvenliği dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Sosyoteknik Sistem Yaklaşımı

Bilişim Sistemleri Mühendisliği yalnızca kod yazmak veya sunucu kurmak değildir; **donanım, yazılım, veri, ağ, süreç ve insanı** tek bir güvenilir, ölçülebilir ve ölçeklenebilir sosyoteknik sistem olarak tasarlama disiplinidir. Üç temel aksiyom geçerlidir:

1. **Soyutlama ve Arayüz Sözleşmeleri (Contract) Aksiyomu:** Karmaşık dağıtık sistemler; katmanlı soyutlama, açık API sözleşmeleri ve düşük bağlılık / yüksek uyum (*low coupling, high cohesion*) ilkeleriyle yönetilebilir tutulur. Bir bileşenin iç uygulaması değiştiğinde dış sözleşme bozulmamalıdır.
2. **Ölçülebilir Performans ve Ödünleşim Aksiyomu:** Hiçbir mimari her boyutta (gecikme, veri tutarlılığı, kullanılabilirlik, maliyet, güvenlik) aynı anda mutlak optimum olamaz. Kararlar sezgiyle değil; **p95/p99 gecikme**, **işlem hacmi (RPS/TPS)**, **zaman-bellek karmaşıklığı ($\mathcal{O}$)** ve **hata bütçesi (SLO)** ile verilir.
3. **Tasarımda Güvenlik ve Gözlemlenebilirlik Aksiyomu (Security & Observability by Design):** Güvenlik (Gizlilik, Bütünlük, Erişilebilirlik — **CIA üçlüsü**) ve gözlemlenebilirlik (log, metrik, dağıtık izleme/tracing) proje bitince eklenen yamalar değil, ilk mimari diyagramın parçalarıdır.

<!-- uaos:gorsel -->
![Bilgi sistemi](../../../assets/lessons/information_system.webp)

> **🔎 Kavram Odağı · Bilgi sistemi** — Bilgi sistemi; bilgiyi toplamak, işlemek, depolamak ve dağıtmak için tasarlanmış biçimsel, sosyoteknik ve örgütsel bir sistemdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bilgi_sistemi)
>
> *Görsel: Dbmesser · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:IS-Relationships-Chart.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Sistem Yasaları, Kuramlar ve Mimari Ödünleşimler

### Amdahl Yasası (Paralelleştirme Üst Sınırı)
Bir iş yükünün yalnızca $(1 - s)$ kesri paralelleştirilebiliyorsa ($s$ seri/ardışık zorunlu kesirdir), $P$ adet işlemci çekirdeğiyle elde edilebilecek kuramsal maksimum hızlanma:

$$S(P) = \frac{1}{s + \frac{1 - s}{P}} \quad \text{ve} \quad \lim_{P \to \infty} S(P) = \frac{1}{s}$$

Örneğin bir sistemin **%20'si** ($s = 0,20$) seri kilit/veritabanı yazma yüzünden paralelleştirilemiyorsa, sonsuz sayıda sunucu eklense bile hızlanma asla **$1/0,20 = 5$ katı** geçemez!

### Little Yasası (Kapasite ve Kuyruk Planlama)
Kararlı durumdaki herhangi bir kuyruk veya servis sisteminde ortalama içerdeki istek sayısı (**$L$** — eşzamanlılık/concurrency), ortalama varış hızı (**$\lambda$** — istek/sn) ve ortalama sistemde kalış süresi (**$W$** — sn) şu evrensel özdeşlikle bağlıdır:

$$L = \lambda \cdot W$$

### Shannon–Hartley Kanal Kapasitesi
Bant genişliği $B$ ($\text{Hz}$) ve sinyal-gürültü oranı $\mathrm{SNR}$ (doğrusal oran; dB değil!) altında gürültülü bir iletişim kanalının kuramsal maksimum hatasız veri iletim hızı ($\text{bit/sn}$):

$$C = B \log_2(1 + \mathrm{SNR})$$

### Dağıtık Sistemlerde CAP Teoremi ve Güvenilirlik Karşılaştırması

| Mimari Özellik / Tercih | Temel Tanım | Ödünleşim / Risk | Tipik Sistem Örneği |
| :--- | :--- | :--- | :--- |
| **Güçlü Tutarlılık (CP)** | Ağ bölünmesinde (P) her okuma en güncel yazmayı görür veya hata döner | Bölünme anında bazı düğümlerde erişilebilirlik kaybı | Banka defteri, dağıtık kilit (etcd, ZooKeeper) |
| **Yüksek Erişilebilirlik (AP)** | Ağ bölünmesinde düğümler yerel yanıt vermeye devam eder | Geçici tutarsızlık (*eventual consistency*) | Alışveriş sepeti, DNS, NoSQL önbellekler |
| **Dikey Ölçekleme (Scale-Up)** | Tek sunucunun CPU/RAM gücünü artırmak | Fiziksel üst sınır ve tek hata noktası (SPOF) | Küçük-orta ilişkisel veritabanları |
| **Yatay Ölçekleme (Scale-Out)** | Eşdeğer düğüm sayısını yük dengeleyici arkasına eklemek | Dağıtık koordinasyon ve ağ gecikmesi | Durumsuz (stateless) mikroservisler, Kubernetes |

### Erişilebilirlik (“Dokuzlar” Kuralı)
Bir hizmetin yıllık erişilebilirlik hedefi (SLA) izin verilen toplam kesinti süresini belirler: **%99,9** (*üç dokuz*) yılda **~8,76 saat**, **%99,99** (*dört dokuz*) yılda yalnızca **~52,6 dakika** plansız kesintiye izin verir.

---

## 3. Kavramsal Bilişim Sistemi Yaşam Döngüsü ve Güvenilirlik Akışı

```mermaid
flowchart LR
    A["Gereksinim, SLO & Tehdit Modeli"] --> B["Sistem Mimarisi & Veri Modeli"]
    B --> C["Kodlama, API Sözleşmesi & CI/CD"]
    C --> D["Birim / Entegrasyon / Yük Testi"]
    D --> E["Dağıtım, İzleme & Metrik (p95/p99)"]
    E -->|"Geri Bildirim, Olay Analizi & Evrim"| A
```

---

## 4. Adım Adım Uygulamalı Mühendislik Hesabı: E-Ticaret API Kapasite ve Ölçekleme Planı

**Senaryo:** Bir kampanya döneminde bir e-ticaret sisteminin ödeme-sipariş API'si saniyede ortalama **$\lambda = 400\text{ istek/sn}$ (RPS)** yük almaktadır. Veritabanı sorgusu ve iş mantığı dâhil ortalama yanıt süresi **$W = 250\text{ ms}$ ($0,25\text{ sn}$)** olarak ölçülmüştür. Ayrıca uygulama içindeki seri (tekil kilitli) bölümün toplam işlem süresinin **$s = 0,10$ (%10)** olduğu profil analizinde saptanmıştır.

1. **Adım 1 — Little Yasası ile Eşzamanlı Bağlantı / İş Parçacığı İhtiyacı:**
   $$L = \lambda \cdot W = 400\text{ istek/sn} \times 0,25\text{ sn} = \mathbf{100\text{ eşzamanlı istek}}$$
   Eğer uygulama sunucularındaki toplam iş parçacığı (worker/thread) havuzu yalnızca 64 ise sistem gelen trafiği **kuyrukta bekletecek**, $W$ şişecek ve zincirleme zaman aşımı (*cascading failure*) başlayacaktır! Güvenlik payı (%50) ile en az **150 eşzamanlı worker** planlanmalıdır.
2. **Adım 2 — Amdahl Yasası ile Çok Çekirdekli Hızlanma Sınırı:**
   $P = 8$ çekirdek eklendiğinde kuramsal hızlanma:
   $$S(8) = \frac{1}{0,10 + \frac{1 - 0,10}{8}} = \frac{1}{0,10 + 0,1125} = \frac{1}{0,2125} \approx \mathbf{4,71\text{ kat}}$$
   $P = 64$ çekirdeğe çıkılsa bile $S(64) = \frac{1}{0,10 + 0,90/64} \approx \mathbf{8,77\text{ kat}}$ (teorik üst limit $1/0,10 = 10$ kat!).
3. **Adım 3 — Mimari İyileştirme Kararı:** 8 çekirdeğin ötesinde sadece donanım büyütmek **azalan verim** üretir. Öncelikle ortalama yanıt süresini önbellek (*Redis*) ve veritabanı indekslemesiyle $250\text{ ms} \to 50\text{ ms}$ seviyesine çekmek ($L$ ihtiyacını $100 \to 20$'ye indirir!) ve seri kilidi (%10 → %2) azaltmak çok daha ekonomik ve ölçeklenebilir bir çözümdür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Ortalama yanıt süresi (mean latency) iyiyse kullanıcıların tamamı memnundur.”** *Eleştiri:* Ortalama, ekstrem yavaşlıkları (*tail latency*) gizler. Kullanıcıların %95'i 50 ms alırken %5'i 4 saniye bekliyorsa yoğun sayfalarda her kullanıcının neredeyse her seansında takılma yaşanır. Bu yüzden **p95 ve p99** izlenir.
- **Yanılgı 2: “Sunucu sayısını iki katına çıkarırsak sistem hızı her zaman iki katına çıkar.”** *Eleştiri:* Amdahl yasası gereği paylaşımlı veritabanı, tekil kilit (mutex) veya ağ darboğazı ($s$) ölçeklenmeyi sınırlar. Gerçek yatay ölçekleme paylaşımsız (*shared-nothing*) tasarım ister.
- **Yanılgı 3: “Yüksek erişilebilirlik (%99,99) aynı zamanda sıfır veri kaybı demektir.”** *Eleştiri:* Erişilebilirlik (*uptime*), dayanıklılık (*durability* / **RPO**) ve kurtarma süresi (**RTO**) farklı metriklerdir. Yedekleri test edilmemiş bir sistem ayakta kalıp sessiz veri bozulması yaşayabilir.
- **Yanılgı 4: “Her projeye mikroservis mimarisiyle başlamak en modern ve en doğru yoldur.”** *Eleştiri:* Dağıtık ağ gecikmesi, veri tutarlılığı ve operasyonel karmaşıklık küçük ekiplerde üretkenliği öldürür. Çoğu sistem için iyi modülerleştirilmiş bir **modüler monolit** ile başlayıp darboğazlara göre ayrıştırmak çok daha sağlamdır.

---

## 6. Öz Değerlendirme Soruları

1. **Little yasasını kullanarak, ortalama yanıt süresi 0,4 sn olan bir web servisinde aynı anda en fazla 200 istek işlenebiliyorsa sistemin maksimum kararlı işlem hızı ($\lambda$) kaç istek/sn'dir?** *(İpucu: $\lambda = L / W$.)*
2. **Bir algoritmanın %25'i seri ($s = 0,25$) ise 4 çekirdekle ve sonsuz çekirdekle ulaşılabilecek maksimum Amdahl hızlanması kaç kattır?** *(İpucu: $S(P) = 1 / (s + (1-s)/P)$.)*
3. **Banka EFT havalesi sistemi ile sosyal medya beğeni sayacı tasarımlarını CAP teoremi (CP vs. AP) açısından gerekçelendirerek karşılaştırın.** *(İpucu: Finansal çift harcama riski vs. kesintisiz kullanıcı deneyimi.)*
4. **“Ortalama gecikme” yerine neden p95 veya p99 kuyruk gecikmesi (tail latency) SLO tanımlamak için daha güvenilirdir?** *(İpucu: Aykırı değerlerin kullanıcı deneyimine ve paralel mikroservis çağrılarına etkisi.)*
5. **Bilgi güvenliğindeki CIA üçlüsünden (Gizlilik, Bütünlük, Erişilebilirlik) her birini ihlal eden birer somut bilişim saldırısı veya arıza örneği verin.** *(İpucu: Veri sızıntısı, yetkisiz kayıt değiştirme, DDoS kesintisi.)*

---

## Kaynakça

- **M. Kleppmann** — *Designing Data-Intensive Applications*: Dağıtık veri sistemleri, replikasyon, tutarlılık ve güvenilirlik kanonu.
- **B. Beyer et al. (Google)** — *Site Reliability Engineering (SRE)*: SLO, SLA, hata bütçesi ve gözlemlenebilirlik ilkeleri.
- **T. H. Cormen, C. E. Leiserson, R. L. Rivest & C. Stein** — *Introduction to Algorithms (CLRS)*: Algoritmik karmaşıklık ve veri yapıları.
- **J. F. Kurose & K. W. Ross** — *Computer Networking: A Top-Down Approach*: Ağ katmanları ve Shannon kapasite temelleri.
- **R. C. Martin / M. Richards & N. Ford** — *Fundamentals of Software Architecture*: Soyutlama, modülerlik ve mimari ödünleşimler.
