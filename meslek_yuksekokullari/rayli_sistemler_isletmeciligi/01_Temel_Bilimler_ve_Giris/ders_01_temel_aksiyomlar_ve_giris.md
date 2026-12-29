[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Raylı Sistemler İşletmeciliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Raylı Sistemler İşletmeciliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler İşletmeciliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir. Demiryolu ve metro işletmeciliği; yüksek sabit yatırım, kısıtlı hat kapasitesi, karmaşık zaman çizelgeleme (tarife), istasyon yolcu güvenliği ve anlık arıza/gecikme yönetimi (dispeçerlik) gerektiren hassas bir ulaştırma sistemidir. Bir işletmecinin temel hedefi, **sıfır kaza** sınırından ödün vermeden dakiklik, yolcu konforu ve enerji/filo verimliliğini en üst düzeye çıkarmaktır.

---

## 1. Epistemik Çekirdek İlkeler

Raylı sistemler işletmeciliği üç temel ilkeye dayanır:

- **Emniyet Önceliği ve İSG Kültürü:** Sinyal, makas kilitlemesi, hemzemin geçit güvenliği ve peron kapı protokolleri asla tarife baskısı uğruna esnetilmez. Hat bakım ve enerji kesim çalışmalarında kilitleme-etiketleme (LOTO), KKD ve resmi hat teslim tutanağı eksiksiz uygulanır.
- **Ölçüm, Trafik İzleme ve Kök Neden Analizi:** Gecikme dakikaları, sefer iptalleri, istasyon bekleme süreleri (dwell time) ve doluluk oranları nesnel verilerle izlenir; tekrarlayan gecikmenin kaynağı (kapı arızası, yolcu yoğunluğu, sinyal darboğazı, tek hat buluşma gecikmesi) sistematik olarak teşhis edilir.
- **Standartlara Uygun Operasyon ve İletişim:** TCDD / Ulaştırma Bakanlığı emniyet kuralları, EN 50126 (RAMS), resmi telsiz/GSM-R konuşma disiplini (tekrarlı doğrulama) ve yolcu bilgilendirme standartlarına bağlı çalışmak.

<!-- uaos:gorsel -->
![Tren istasyonu](../../../assets/lessons/train_station.webp)

> **🔎 Kavram Odağı · Tren istasyonu** — Tren istasyonu, trenlerin yolcu veya yük alıp bırakmak için düzenli olarak durdukları demiryolu tesisidir. Genellikle en az bir platform ve bilet satışı ile bekleme odalarının olduğu bir istasyon binasına sahiptir. Daha büyük tren istasyonları gar olarak adlandırılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Tren_istasyonu)
>
> *Görsel: Diliff · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gare_Du_Nord_Interior,_Paris,_France_-_Diliff_(cropped).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Bir metro veya ana hat demiryolunun taşıyabileceği maksimum tren ve yolcu sayısı doğrudan matematiksel ilişkilere bağlıdır.

### Sefer Aralığı (Headway) ve Hat Kapasitesi Yasası
Bir hattın saatte tek yönde geçirebileceği maksimum tren sayısı ($N_{\max}$), iki ardışık tren arasındaki minimum güvenli sefer aralığının ($h$, saniye) tersiyle orantılıdır:

$$N_{\max} = \frac{3.600}{h\ (\text{s})}$$

Buna bağlı olarak hattın maksimum **saatlik tek yönlü yolcu taşıma kapasitesi ($C$)**, tren kapasitesi ($K_{\text{tren}}$) ile çarpılarak bulunur:

$$C = N_{\max} \cdot K_{\text{tren}} = \frac{3.600}{h} \cdot K_{\text{tren}}$$

### Filo Büyüklüğü (Döngü Süresi) Bağıntısı
Bir metro/banliyö hattında hedeflenen sefer aralığını ($h$) sürdürebilmek için hatta aynı anda aktif olması gereken minimum tren seti sayısı ($M$), gidiş-dönüş toplam döngü süresine ($T_{\text{döngü}}$, dakika; istasyon bekleme ve uç dönüş payları dâhil) bağlıdır:

$$M = \left\lceil \frac{T_{\text{döngü}}}{h_{\text{dk}}} \right\rceil$$

Ayrıca teknik sistem tarafında fren sistemleri Pascal ilkesiyle ($F_1/A_1 = F_2/A_2$), enerji beslemesi ise Ohm/güç yasasıyla ($V=I\cdot R,\ P=V\cdot I$) değerlendirilir; işletmeci bu fiziksel sınırlar içinde **5-adım arıza yönetimi** uygular (emniyete al → gözle/bildir → ölç/kaydet → geçici/kalıcı önlem → doğrula ve trafiğe aç).

| Sistem / İşletme Türü | Tipik Sefer Aralığı ($h$) | Ortalama Hız / Yapı | Temel Darboğaz |
| :--- | :--- | :--- | :--- |
| **Otomatik Metro (CBTC)** | 90 – 180 s | Sık duraklı, tam ayrılmış hat | İstasyon kapı bekleme (dwell time) |
| **Konvansiyonel Metro / LRT** | 3 – 8 dk | Sabit bloklu, kent içi | Uç istasyon makas ve dönüş süresi |
| **Banliyö / Tek Hat Bölgesel** | 15 – 60 dk | Uzun aralık, yük-yolcu karması | Karşılaşma (kroazman) istasyonu |
| **Yüksek Hızlı Tren (YHT)** | 10 – 30 dk | Ayrılmış hızlı koridor | Fren mesafesi ve terminal peron sayısı |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Talep Tahmini & İşletme Emri"] --> B["Tarife, Headway & Filo Planlama"]
    B --> C["Sinyalizasyon, Ekip & İstasyon Hazırlığı"]
    C --> D["Trafik İzleme, GSM-R & Dispeçerlik"]
    D --> E["Dakiklik, Güvenlik & Enerji Kaydı"]
    E -->|"Gecikme Analizi & İyileştirme"| B
```

Özellikle **tampon süre (buffer time)** eklenmemiş aşırı sıkışık bir tarife, ilk küçük gecikmenin tüm hatta domino etkisiyle yayılmasına (ikincil gecikme) neden olur.

---

## 4. Adım Adım Çözümlü Uygulama Senaryosu

**Senaryo:** Bir kent içi metro hattında bir uçtan diğer uca tek yön sürüş süresi **26 dakika**, her uç istasyonda dönüş ve ekip kontrol süresi (layover/turnaround) **4 dakikadır**. İşletme zirve saatte **$h = 3\ \text{dk}$ ($180\ \text{s}$)** sefer aralığıyla çalışmayı hedeflemektedir. Her tren setinin maksimum yolcu kapasitesi **1.200 yolcudur**. Bakım rezervi olarak %10 yedek tren tutulacaktır.

**Adım 1 — Gidiş-Dönüş Döngü Süresi ($T_{\text{döngü}}$):**
$$T_{\text{döngü}} = (26 + 4) + (26 + 4) = 60\ \text{dakika}$$

**Adım 2 — Gerekli Aktif ve Toplam Filo Sayısı:**
Zirve saatte 3 dakikalık aralığı korumak için hatta aktif olması gereken tren sayısı:
$$M_{\text{aktif}} = \frac{60}{3} = 20\ \text{tren seti}$$
Bakım/arıza yedeği eklendiğinde (%10 = 2 tren):
$$M_{\text{toplam}} = 20 + 2 = 22\ \text{tren seti}$$

**Adım 3 — Saatlik Tek Yönlü Kapasite ($C$):**
$$N_{\max} = \frac{3.600}{180} = 20\ \text{tren/saat}$$
$$C = 20 \times 1.200 = 24.000\ \text{yolcu/(saat}\cdot\text{yön)}$$
Eğer yoğun bir aktarma istasyonunda yolcu iniş-binişi uzayıp sefer aralığı **4 dakikaya (240 s)** sarkarsa saatlik kapasite $15 \times 1.200 = 18.000$ yolcuya (%25) düşer. Bu hesap, istasyon içi yönlendirmenin ve peron disiplininin neden doğrudan kapasiteyi belirlediğini gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Hatta daha fazla tren sürmek kapasiteyi her zaman artırır."** Yanlıştır. Sinyalizasyon bloğunun ve istasyon dönüş kapasitesinin izin verdiğinden fazla tren hatta verilirse trenler tünelde kırmızı ışıkta beklemeye başlar; ortalama hız ve verim düşer.
- **"Dakiklik yalnızca makinistin hızlı sürmesiyle sağlanır."** Yanlıştır. Kent içi raylı sistemlerde gecikmelerin en büyük kısmı ara istasyonlardaki aşırı bekleme (kapıların açık tutulması, düzensiz yolcu dağılımı) ve uç istasyon dönüş aksaklıklarından doğar.
- **"Sabit blok ile hareketli blok (CBTC) aynı kapasiteyi sunar."** Yanlıştır. Sabit blokta trenler arasındaki mesafe en uzun blok ve tam güvenlik payıyla sınırlıdır; CBTC ise trenlerin anlık hız ve konumuna göre dinamik takip mesafesi kurarak sefer aralığını belirgin biçimde kısaltır.
- **"Yük ve yolcu trenleri aynı hızda gitmezse sorun olmaz."** Yanlıştır. Hız farkı arttıkça ("heterojen trafik") hızlı tren yavaş trenin arkasında kalarak hat kapasitesini hızla tüketir; sollama cepleri veya zaman ayrımı gerekir.

---

## 6. Öz Değerlendirme Soruları

1. **Headway ve Kapasite:** Bir metro hattında sefer aralığı 180 saniyeden 120 saniyeye indirilirse saatlik tren sayısı kaçtan kaça çıkar? *(İpucu: $3.600 / h$ hesabını karşılaştırın.)*
2. **Dwell Time Etkisi:** Bir aktarma istasyonunda yolcuların tek bir kapı önünde yığılması neden tüm hattın sefer aralığını bozar? *(İpucu: Kapı kapanma gecikmesi ve domino etkisi.)*
3. **Yedek Tren Payı:** Filoda hiç yedek tren (%0 rezerv) bulundurulmaması durumunda tek bir kapı veya pantograf arızası hizmet kalitesini nasıl etkiler? *(İpucu: Sefer iptali ve headway uzaması.)*
4. **Tek Hat İşletmeciliği:** Tek hatlı bir bölgesel demiryolunda iki trenin buluşma (kroazman) istasyonlarından birine giren trenin 15 dakika gecikmesi karşı yöndeki treni nasıl etkiler? *(İpucu: Emniyetli buluşma kilidi ve yayılan gecikme.)*
5. **Telsiz Disiplini:** Dispeçer ile makinist arasındaki hat kapatma veya manevra emirlerinde neden "anlaşıldı" demek yerine emrin kelimesi kelimesine tekrarlanması (read-back) zorunludur? *(İpucu: Yanlış makas/hat numarası riski.)*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Raylı Sistemler İşletmeciliği* için en az 12 temel kavramı (headway, dwell time, döngü süresi, filo rezervi, sabit blok, CBTC, makas, kroazman, GSM-R, dakiklik, RAMS, tampon süre) neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Hat kapasitesinin yalnızca ray geometrisine değil sinyalizasyon, fren mesafesi ve yolcu davranışına neden birlikte bağlı olduğunu açıklayın.
3. **Başlangıç Problemi:** Tek yön süresi 35 dk, dönüş süresi 5 dk ve hedef sefer aralığı 4 dk olan bir hat için aktif tren sayısını, %15 yedekle toplam filoyu ve 1.000 kişilik trenlerle saatlik kapasiteyi hesaplayın.
4. **Literatür Özeti:** Demiryolu trafik yönetimi veya istasyon güvenliği üzerine aşağıdaki kaynakların giriş bölümlerinden birini okuyarak 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **V. R. Vuchic** — *Urban Transit: Operations, Planning, and Economics*: Headway, hat kapasitesi, filo ve tarife tasarımının temel eseri.
- **J. Pachl** — *Railway Operation and Control*: Blok sistemleri, sinyalizasyon, dispeçerlik ve gecikme yönetimi klasiği.
- **I. A. Hansen & J. Pachl (Eds.)** — *Railway Timetabling & Operations*: Zaman çizelgesi, tampon süre ve kapasite analizi.
- **TCDD / Ulaştırma ve Altyapı Bakanlığı** — *Demiryolu İşletme ve Emniyet Yönetmelikleri*: Ulusal mevzuat ve iletişim protokolleri.
- **T. R. Chandrupatla** — *Introduction to Quality Control*: Dakiklik ve süreç iyileştirme araçları.
