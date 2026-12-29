[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Asansör Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Asansör Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Asansör Teknolojisi** programını ayakta tutan temel fizik, mekanik, hidrolik, elektrik ve iş sağlığı-güvenliği (İSG) aksiyomlarını inceler. Kademe 02–04 arasındaki makine-motor sistemleri, kumanda panoları, TS EN 81-20/50 standartları, periyodik bakım ve arıza teşhisi dersleri bu kuramsal temel üzerine inşa edilir.

---

## 1. Disiplinin Doğası ve Epistemik Çekirdek İlkeler

Asansör, her gün milyonlarca insanı dikey eksende taşıyan, yüksek potansiyel enerjiyle çalışan ve güvenlik zincirinin tek bir halkasındaki ihmalin ölümcül sonuç doğurabileceği kritik bir elektromekanik sistemdir. Bir asansör teknikerinin görevi yalnızca “kabin durduğunda yeniden çalıştırmak” değil; mekanik fren, hız regülatörü, paraşüt tertibatı, kapı kilitleri, çelik halatlar ve güvenlik devresinin uluslararası standartlara göre kusursuz çalışmasını sürekli doğrulamaktır.

Bu mesleki disiplin üç epistemik çekirdek ilkeye yaslanır. İlki **güvenli atölye ve İSG kültürüdür**. Kuyu içine girmeden, kumanda panosuna müdahale etmeden veya makine dairesinde bakım yapmadan önce **kilitleme-etiketleme (LOTO)**, acil stop testi, revizyon kumandasına alma ve kişisel koruyucu donanım (baret, çelik burunlu ayakkabı, emniyet kemeri, yalıtkan eldiven) tavizsiz uygulanır. İkinci ilke **ölçüm, arıza teşhisi ve bakımdır**. Multimetre, pens ampermetre, kumpas, takometre ve elektrik şemasıyla rastgele parça değiştirmek yerine sistematik kök neden analizi yapılır. Üçüncü ilke **standartlara uygun üretim ve denetimdir**. Tüm montaj, tolerans ve bakım kayıtları **TS EN 81-20 / EN 81-50** güvenlik kurallarına, Asansör İşletme ve Bakım Yönetmeliği'ne ve teknik dokümantasyona bağlı olarak yürütülür.

<!-- uaos:gorsel -->
![Elisha Otis](../../../assets/lessons/elisha_otis.webp)

> **🔎 Kavram Odağı · Elisha Otis** — Elisha Graves Otis (3 Ağustos 1811, Halifax-Vermont – 7 Nisan 1861), asansör güvenlik cihazının mucididir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Elisha_Otis)
>
> *Görsel: Unknown authorUnknown author · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Elisha_OTIS_1854.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Elektro-Mekanik Modeller ve Güvenlik Aksiyomları

### 2.1 Ohm ve Güç Yasası (Kumanda ve Tahrik Devreleri)
Asansör kumanda panosu, emniyet devresi, kapı motoru ve fren bobinlerindeki tüm elektriksel ölçümler ve yük hesapları Ohm ve güç yasalarına dayanır:

$$V = I \cdot R, \quad P = V \cdot I$$

Örneğin bir fren bobininde sargı direncinin düşmesi kısa devreye ve aşırı akım çekimine; yükselmesi veya açık devre olması ise frenin açmamasına ve kabinin kilitli kalmasına yol açar.

### 2.2 Pascal Basınç İlkesi (Hidrolik Asansörler)
Düşük-orta katlı yüksek yük kapasiteli asansörlerde yaygın olan hidrolik tahrik sistemleri, kapalı sıvı içindeki basıncın her yöne eşit iletildiği Pascal ilkesiyle çalışır:

$$\frac{F_1}{A_1} = \frac{F_2}{A_2}$$

Pompa tarafındaki küçük kesit alanı $A_1$ üzerinde üretilen kuvvet $F_1$, büyük piston kesit alanı $A_2$ ile orantılı biçimde katlanarak kabini yukarı iter.

### 2.3 Karşı Ağırlık ve Çekiş (Sürtünme) Dengesi
Halatlı (elektrikli) asansörlerde motorun her seferinde tüm kabin + yolcu ağırlığını kaldırmaması için **karşı ağırlık** kullanılır. Tasarım standardına göre karşı ağırlık genellikle kabin boş ağırlığı ile nominal yükün **%40–50'sinin** toplamına eşittir:

$$M_{\text{ka}} = M_{\text{kabin}} + (0.45 \sim 0.50)\,Q_{\text{nominal}}$$

### 2.4 Sistem Türlerinin Karşılaştırması ve 5-Adım Arıza Teşhisi

| Özellik | Halatlı (Çekişli / Elektrikli) Asansör | Hidrolik Asansör |
| :--- | :--- | :--- |
| **Temel Çalışma İlkesi** | Tahrik kasnağı sürtünmesi ve karşı ağırlık dengesi | Pascal ilkesi, hidrolik pompa ve silindir pistonu |
| **Tipik Seyir Yüksekliği** | Orta ve yüksek katlı yapılar (çok yüksek binalar dâhil) | Düşük-orta katlı yapılar (genellikle 2–6 durak) |
| **Enerji ve Isı Profili** | Karşı ağırlık sayesinde dengeli, rejeneratif sürücüye uygun | Yukarı yönde yüksek güç; aşağı yönde yerçekimi |
| **Kritik Güvenlik Elemanı** | Hız regülatörü, paraşüt freni, çift halat/emniyet | Hortum patlama valfi, basınç emniyet valfi |

Her arıza durumunda **5-Adım Arıza Teşhisi** uygulanır: **Güvenliği sağla (LOTO/revizyon)** → **Belirtiyi gözle ve hata kodunu oku** → **Şematikten yola çıkarak ölç** → **Kök nedeni onar (emniyet köprüleme yok!)** → **Yükte ve boşta fonksiyon testi yapıp kaydet**.

---

## 3. Kavramsal Bakım ve Güvenli Müdahale Akışı

```mermaid
flowchart LR
    A["İş Emri, İSG ve LOTO"] --> B["Şematik ve Görsel İnceleme"]
    B --> C["Multimetre Ölçüm ve Arıza Teşhisi"]
    C --> D["Onarım, Ayar veya Parça Değişimi"]
    D --> E["Güvenlik ve Fonksiyon Testi"]
    E -->|"5S, Etiketleme ve Bakım Defteri"| A
```

---

## 4. Adım Adım Çözümlü Uygulama: Hidrolik Kuvvet ve Karşı Ağırlık Hesabı

**Problem A (Pascal İlkesi — Hidrolik Yük Asansörü):** *Bir hidrolik asansörde pompa piston alanı $A_1 = 0.002\text{ m}^2$ ve ana kaldırma silindiri piston alanı $A_2 = 0.04\text{ m}^2$'dir. Kabin ve yükün toplam ağırlığı $F_2 = 16\,000\text{ N}$ olduğuna göre gerekli minimum sistem basıncı ($P$) ve pompa tarafındaki eşdeğer kuvvet ($F_1$) kaçtır?*

**Çözüm:**
1. Kaldırma silindirindeki basınç:
   $$P = \frac{F_2}{A_2} = \frac{16\,000\text{ N}}{0.04\text{ m}^2} = 400\,000\text{ Pa} = 4.0\text{ bar}$$
2. Pascal ilkesine göre $F_1 = P \cdot A_1$:
   $$F_1 = 400\,000 \times 0.002 = 800\text{ N}$$
3. **Birim ve Güvenlik Doğrulaması:** Alan oranı $A_2 / A_1 = 20$ olduğundan kuvvet de **20 kat** büyütülmüştür ($16\,000 / 800 = 20$). Gerçek tasarımda sürtünme kayıpları ve ani kalkış ivmesi için ek emniyet katsayısı eklenir.

**Problem B (Karşı Ağırlık ve Fren Bobini):** *Kabin boş kütlesi $M_{\text{kabin}} = 750\text{ kg}$ ve nominal taşıma kapasitesi $Q = 630\text{ kg}$ (8 kişilik) olan bir asansörde karşı ağırlık oranı %45 seçilirse:*
$$M_{\text{ka}} = 750 + (0.45 \times 630) = 750 + 283.5 = 1033.5\text{ kg}$$
Aynı asansörde fren bobini nominal gerilimi $V = 110\text{ V DC}$ ve sargı direnci $R = 55\ \Omega$ ise çekilen akım $I = 110 / 55 = 2.0\text{ A}$, bobin gücü $P = 110 \times 2.0 = 220\text{ W}$ olur. Ölçümde $R = 12\ \Omega$ okunursa sargılar arası kısa devre şüphesi vardır ve bobin devreye alınmadan değiştirilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Sektörde karşılaşılan en ölümcül yanlış uygulama, **arıza tespitini hızlandırmak için güvenlik devresini (kapı fiş/kontağı veya aşırı hız şalterini) kalıcı olarak köprülemektir (*baypas*)**. Köprülü bırakılmış bir kat kapısı kontağı, kabin orada değilken kapının açılmasına ve insanların asansör boşluğuna düşmesine yol açar. Güvenlik devresi asla normal işletme hâlinde köprülenmez.

İkinci yanılgı, **“kırmızı etiket”i yalnızca bürokratik bir ceza** sanmaktır. Periyodik kontrollerde verilen kırmızı etiket, can güvenliğini doğrudan tehdit eden ağır bir uygunsuzluktur (örneğin aşınmış halat, çalışmayan paraşüt tertibatı, eksik kuyu dibi stop butonu); giderilene kadar asansörün işletmeye kapatılması yasal ve vicdani zorunluluktur.

Üçüncü yanılgı, **bakımın yalnızca yağlama ve temizlikten ibaret olduğunu** düşünmektir. Doğru periyodik bakım, elektriksel yalıtım ölçümlerini, fren balata açıklığı kontrolünü, kapı kilidi mekanik doğrulamasını ve kayıtlı trend takibini kapsayan önleyici bir mühendislik sürecidir.

---

## 6. Öz Değerlendirme Soruları

1. Elisha Otis'in icat ettiği güvenlik mekanizmasının temel çalışma mantığı bugünkü hız regülatörü ve paraşüt tertibatında nasıl yaşamaktadır? *(İpucu: Aşırı hız algılama ve rayları mekanik kavrama.)*
2. Bir halatlı asansörde karşı ağırlığın kabin boş ağırlığı + yükün yaklaşık %45–50'si olarak seçilmesinin enerji tüketimi açısından nedeni nedir? *(İpucu: Ortalama yolcu yükünde motor torkunu minimize etmek.)*
3. Pascal ilkesine göre çalışan bir hidrolik asansörde küçük piston alanı $0.005\text{ m}^2$, büyük piston alanı $0.05\text{ m}^2$ ise $25\,000\text{ N}$'luk yük için gereken pompa kuvveti $F_1$ kaç N olur? *(İpucu: Alan oranı 10.)*
4. Fren bobini nominal $48\text{ V DC}$ gerilimde $1.5\text{ A}$ akım çekiyorsa bobinin direnci ve gücü kaçtır? *(İpucu: $R = V/I$, $P = V\cdot I$.)*
5. Asansör bakımında “güvenlik kontağının köprülenmesi” neden mutlak bir etik ve hukuki ihlal sayılır? *(İpucu: Kabin hareket hâlindeyken açık kapı veya düşme tehlikesi.)*

---

## Kaynakça

- **R. L. Boylestad**, *Introductory Circuit Analysis*, Pearson.
- **TSE**, *TS EN 81-20 ve TS EN 81-50 Asansör Güvenlik Kuralları*.
- **T.C. Sanayi ve Teknoloji Bakanlığı**, *Asansör İşletme ve Bakım Yönetmeliği*.
- **M. Groover**, *Automation, Production Systems, and Computer-Integrated Manufacturing*, Pearson.
- **T. R. Chandrupatla**, *Introduction to Quality Control*, Wiley.
- **TSE / MEB Modülleri**, *Teknik Resim, Ölçme Bilgisi ve Elektrik-Elektronik Atölyesi*.
