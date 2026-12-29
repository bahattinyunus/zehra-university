[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Turizm ve Seyahat Hizmetleri: Temel Aksiyomlar ve Kuramsal Giriş
### *Turizm ve Seyahat Hizmetleri · Kademe 01 Ders ve Uygulama Modülü*

> *“Seyahat, yalnızca coğrafyayı değil; kültürel ufkumuzu, güven ağlarımızı ve hizmet tasarımı becerimizi genişleten bir sistem sanatıdır.” — **Turizm Bilimi İlkesi***

Bu modül, **Turizm ve Seyahat Hizmetleri** disiplinini ayakta tutan temel aksiyomları, seyahat acentacılığı ve tur operatörlüğü yapısını, havayolu biletleme ve GDS/PNR ekosistemini, paket tur maliyetlendirme/başabaş (break-even) matematiğini ve tüketici hakları/sigorta mevzuatını bütüncül olarak tanıtır. Kademe 02–04 arasındaki biletleme (Amadeus/Galileo), tur planlama, destinasyon yönetimi, turist rehberliği koordinasyonu ve vize/seyahat hukuku dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Seyahat Değer Zinciri

Turizm ve seyahat hizmetleri; ulaşım, konaklama, rehberlik, vize/sigorta ve yerel deneyimleri tek bir **sorunsuz (seamless) değer zinciri** olarak birleştiren aracılık ve deneyim mühendisliğidir. Sektörün üç temel aksiyomu şunlardır:

1. **Doğru Bilgi, Şeffaflık ve Sözleşme Güvencesi Aksiyomu:** Uçuş saati, bagaj hakkı, iptal/iade kuralı (fare rules), vize koşulları ve otel pansiyon tipi gibi kritik bilgiler satış öncesinde eksiksiz ve yazılı olarak bildirilmelidir. Gizli ücret ve yanlış bilgilendirme hem güveni yıkar hem de 6502 sayılı Tüketici Kanunu kapsamında hukuki sorumluluk doğurur.
2. **Risk Dağıtımı ve Operasyonel Yedeklilik Aksiyomu:** Rötar, iptal, hava muhalefeti, pasaport/vize reddi veya overbooking seyahat operasyonunun olağan parçalarıdır. Profesyonel acenta her kritik bağlantı için **minimum aktarma süresi (MCT)**, alternatif uçuş ve zorunlu paket tur sigortası ile B planı kurar.
3. **Kültürel Özgünlük ve Sürdürülebilir Destinasyon Aksiyomu:** Kitle turizminin taşıma kapasitesini zorladığı bölgelerde yerel kültürü, doğayı ve toplumsal refahı koruyan sorumlu rotalar oluşturmak sektörün uzun ömürlü olmasının ön koşuludur.

<!-- uaos:gorsel -->
![Uçak bileti](../../../assets/lessons/airline_ticket.webp)

> **🔎 Kavram Odağı · Uçak bileti** — Bir uçak bileti, bir kişinin uçakta uçuşta koltuk hakkına sahip olduğunu doğrulayan bir havayolu şirketi veya seyahat acentası tarafından verilen belge veya elektronik kayıttır. Uçak bileti iki tipten biri olabilir: makbuz veya kupon içeren bir kağıt bilet; ve bir elektronik bilet (genellikle e-bilet olarak anılır). [Vikipedi'de oku](https://tr.wikipedia.org/wiki/U%C3%A7ak_bileti)
>
> *Görsel: Austrian Airlines · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Austrian_Airlines_air_ticket_cover.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Seyahat Ekosistemi, GDS/PNR Mantığı ve Tur Maliyetlendirme Yasaları

### Acenta vs. Tur Operatörü ve Dağıtım Kanalları
- **Tur Operatörü (Toptancı):** Ulaşım (charter/blok koltuk), konaklama (kontenjan) ve transferleri önceden toplu satın alarak **paket tur** üretir; riskin büyük bölümünü taşır.
- **Seyahat Acentası (Perakendeci):** Tur operatörünün paketlerini ve havayolu/otel ürünlerini son tüketiciye satar, **komisyon** veya **hizmet bedeli** üzerinden gelir elde eder. Türkiye'de bu faaliyetler **1618 sayılı TÜRSAB Kanunu** ile düzenlenir (A, B, C grubu işletme belgeleri).

### Havayolu Biletleme: PNR (Passenger Name Record) ve IATA Temelleri
Küresel Dağıtım Sistemlerinde (**GDS**: Amadeus, Sabre, Travelport) oluşturulan her rezervasyonun omurgası **PNR** kaydıdır. Geçerli bir PNR oluşturmak için temel **PRINT** öğeleri zorunludur:
- **P**hone (İletişim bilgisi)
- **R**eceived from (Kaydı oluşturan/değiştiren kişi)
- **I**tinerary (Uçuş güzergâhı, tarih, saat, rezervasyon sınıfı — RBD)
- **N**ame (Pasaport/kimlikle birebir eşleşen yolcu adı)
- **T**icketing time limit (Biletleme opsiyon süresi — TL)

Ayrıca ücret yapısı; *baz ücret (base fare)* + *havayolu yakıt/taşıyıcı harcı (YR/YQ)* + *havalimanı ve devlet vergileri* toplamından oluşur. **E-bilet (e-ticket)** numarası genellikle 13 hanelidir (ilk 3 hane IATA havayolu kodu, ör. Türk Hava Yolları = `235`).

### Paket Tur Başabaş (Break-Even) ve Doluluk Matematiği
Bir turun zarar etmeden maliyetlerini karşılayacağı minimum yolcu sayısı ($N_{\text{BE}}$):

$$N_{\text{BE}} = \frac{F}{P - V}$$

Burada $F$ toplam sabit maliyet (otobüs/charter kiralama, rehber, otoyol/otopark, tanıtım), $P$ kişi başı satış fiyatı, $V$ ise kişi başı değişken maliyettir (otel oda/yemek payı, müze girişi, seyahat sigortası, yerel transfer).

### Turizm Aracılarında Başlıca Gelir ve Sorumluluk Yapıları Tablosu

| İş Modeli | Temel Gelir Kaynağı | Stok Riski | Öne Çıkan Yasal Sorumluluk |
| :--- | :--- | :--- | :--- |
| **Geleneksel Acenta (A Grubu)** | Komisyon + hizmet bedeli + paket satışı | Orta / Yüksek | 1618 sayılı Kanun, Paket Tur Yönetmeliği |
| **Tur Operatörü** | Paket tur marjı (toptan-perakende farkı) | **Yüksek** (blok koltuk/yatak) | Zorunlu paket tur sigortası, mücbir sebep yönetimi |
| **OTA (Çevrimiçi Acenta)** | Dinamik komisyon / aracılık ücreti | Düşük (çoğunlukla envantersiz) | KVKK, mesafeli satış sözleşmesi, 7/24 çağrı desteği |
| **DMC (Destinasyon Yönetimi)** | Yerel operasyon ve etkinlik yönetim marjı | Düşük / Orta | Bölgesel tedarikçi kalitesi, kriz ve sağlık güvenliği |

---

## 3. Kavramsal Paket Tur ve Biletleme Operasyon Akışı

```mermaid
flowchart LR
    A["Pazar & Destinasyon Araştırması"] --> B["Tedarikçi Sözleşmeleri (Ulaşım / Otel / Rehber)"]
    B --> C["Maliyetlendirme, Break-Even & Fiyatlama"]
    C --> D["GDS / OTA Dağıtım, PNR & Sözleşme"]
    D --> E["Operasyon, Transfer & Kriz Yönetimi"]
    E -->|"Anket, Finansal Kapama & Geri Bildirim"| A
```

---

## 4. Adım Adım Uygulamalı Örnek: 3 Günlük Kültür Turu Maliyetlendirme ve Fiyatlama

**Senaryo:** Bir A grubu seyahat acentası 44 kişilik konforlu bir otobüsle 2 gece / 3 günlük Kapadokya kültür turu planlamaktadır.
- **Sabit Maliyetler ($F$):** Otobüs + yakıt + şoför = 66.000 TL, profesyonel kokartlı turist rehberi = 15.000 TL, yerel reklam/tanıtım = 9.000 TL → Toplam **$F = 90.000\text{ TL}$**.
- **Kişi Başı Değişken Maliyetler ($V$):** 2 gece yarım pansiyon otel (iki kişilik odada kişi başı) = 3.600 TL, zorunlu paket tur sigortası + yerel harçlar = 250 TL, öğle yemekleri = 650 TL → Toplam **$V = 4.500\text{ TL/kişi}$**.
- **Planlanan Satış Fiyatı ($P$):** **7.500 TL/kişi** (KDV dâhil basitleştirilmiş hesap).

1. **Adım 1 — Kişi Başı Katkı Payı:**
   $$P - V = 7.500 - 4.500 = 3.000\text{ TL/kişi}$$
2. **Adım 2 — Başabaş Yolcu Sayısı ($N_{\text{BE}}$):**
   $$N_{\text{BE}} = \frac{90.000\text{ TL}}{3.000\text{ TL/kişi}} = \mathbf{30\text{ kişi}}$$
   Otobüsün 44 koltuk kapasitesinde başabaş doluluk oranı: $30 / 44 \times 100 \approx \mathbf{\%68,2}$.
3. **Adım 3 — Kâr Duyarlılık Analizi (3 Farklı Senaryo):**
   - **Kötümser (26 kişi):** Net Kâr $= (26 \times 3.000) - 90.000 = \mathbf{-12.000\text{ TL}}$ (zarar!).
   - **Baz (36 kişi):** Net Kâr $= (36 \times 3.000) - 90.000 = \mathbf{+18.000\text{ TL}}$.
   - **İyimser (42 kişi):** Net Kâr $= (42 \times 3.000) - 90.000 = \mathbf{+36.000\text{ TL}}$.
4. **Operasyonel Karar:** Tur kesin hareket kararı için minimum 30–32 kayıt eşiği belirlenir; kayıt sayısı başlangıcın altında kalırsa yasal bildirim süresi içinde tur ertelenir veya daha küçük araç (27 kişilik midibüs) kiralanarak sabit maliyet düşürülür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “PNR oluşturmak yolcunun biletinin kesinleştiği anlamına gelir.”** *Eleştiri:* PNR yalnızca geçici koltuk rezervasyonudur. Opsiyon süresi (*ticketing time limit*) içinde e-bilet numarası kesilmezse havayolu sistemi rezervasyonu otomatik iptal eder (HX).
- **Yanılgı 2: “Otel/tur broşüründeki ‘tek kişilik oda’ ile ‘iki kişilik odada kişi başı’ fiyat aynıdır.”** *Eleştiri:* Otel odası sabit bir envanterdir; tek kişi konakladığında **single supplement** (tek oda farkı) eklenir. Acenta teklifte bu ayrımı açıkça yazmalıdır.
- **Yanılgı 3: “Uçak geciktiğinde tüm sorumluluk sadece yolcuya aittir.”** *Eleştiri:* Uluslararası Montreal Sözleşmesi, AB **EC 261/2004** ve Türkiye'deki **SHY-YOLCU** yönetmeliği yolcuya yemek, konaklama, alternatif uçuş ve belirli koşullarda tazminat hakları tanır.
- **Yanılgı 4: “Rehber olmadan acenta personelinin ören yerlerinde anlatım yapması serbesttir.”** *Eleştiri:* 6326 sayılı Turist Rehberliği Meslek Kanunu gereği Türkiye'de ücretli veya paket tur kapsamında rehberlik hizmetini yalnızca **çalışma kartlı kokartlı turist rehberleri** verebilir.

---

## 6. Öz Değerlendirme Soruları

1. **Bir GDS sisteminde geçerli PNR kaydı oluşturmak için gerekli beş zorunlu bilgi grubunu (PRINT) kısaca açıklayın.** *(İpucu: Phone, Received from, Itinerary, Name, Ticketing time limit.)*
2. **Sabit maliyeti 120.000 TL, kişi başı değişken maliyeti 2.000 TL ve satış fiyatı 5.000 TL olan bir turun başabaş yolcu sayısı kaçtır?** *(İpucu: $F / (P - V)$.)*
3. **Bağlantılı (aktarmalı) bir uçuşta iki uçak arasında ayrı ayrı alınmış iki tek yön bilet yerine tek PNR altında biletleme yapmanın operasyonel avantajı nedir?** *(İpucu: İlk uçuş rötarında havayolunun aktarma sorumluluğu ve bagajın son noktaya etiketlenmesi.)*
4. **“Mücbir sebep” kavramının paket tur iptal ve iade süreçlerinde nasıl ele alındığını örnek bir durumla açıklayın.** *(İpucu: Doğal afet, resmi seyahat yasağı ve zorunlu sigorta kapsamı.)*
5. **Büyük bir tur operatörü ile küçük bir yerel seyahat acentası arasındaki stok riski ve kâr yapısı farkını karşılaştırın.** *(İpucu: Blok/charter taahhüdü vs. komisyon/aracılık modeli.)*

---

## Kaynakça

- **C. Cooper, J. Fletcher et al.** — *Tourism: Principles and Practice*: Turizm sistemi, aracılar ve talep analizi.
- **G. D. S. Holloway & C. Humphreys** — *The Business of Tourism*: Seyahat acentacılığı ve tur operatörlüğü.
- **IATA** — *Airline Ticket & Passenger Services Manual*: GDS, PNR, e-bilet ve fare rules temelleri.
- **T.C. Mevzuatı** — *1618 Sayılı Seyahat Acentaları Kanunu*, *6326 Sayılı Turist Rehberliği Meslek Kanunu*, *Paket Tur Sözleşmeleri Yönetmeliği* ve *SHGM SHY-YOLCU*.
- **UN Tourism (UNWTO)** — *Sustainable Tourism Development Guidelines*: Taşıma kapasitesi ve sürdürülebilir destinasyon ilkeleri.
