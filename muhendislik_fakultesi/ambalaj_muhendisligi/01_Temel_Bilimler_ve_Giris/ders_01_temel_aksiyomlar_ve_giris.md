[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Ambalaj Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Ambalaj Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“En iyi ambalaj, ürünü yalnızca koruyan değil; yaşam döngüsü boyunca en az kaynak, enerji ve atıkla ürün kaybını sıfıra yaklaştıran görünmez bir koruyucu mühendislik sistemidir.” — **Ambalaj Bilimi İlkesi***

Bu modül, **Ambalaj Mühendisliği** disiplinini ayakta tutan temel aksiyomları, ambalajın dört temel işlevini (koruma, taşıma, bilgilendirme, kolaylık), bariyer ve kütle transferi yasalarını (Fick difüzyonu, WVTR/OTR), oluklu mukavva ve kutu sıkışma dayanımı (McKee denklemi), ayrıca döngüsel ekonomi/yaşam döngüsü analizi (LCA) ilkelerini bütüncül olarak tanıtır. Kademe 02–04 arasındaki polimer ambalaj malzemeleri, kâğıt/karton teknolojisi, raf ömrü modellemesi, şok/titreşim testleri ve sürdürülebilir ambalaj tasarımı dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Ambalaj Sistem Düşüncesi

Ambalaj mühendisliğinde bir kutu veya film tek başına değerlendirilmez; **ürün + birincil/ikincil/üçüncül ambalaj + lojistik ortam + tüketici + atık yönetimi** birlikte bir sistem oluşturur. Üç temel aksiyom geçerlidir:

1. **Toplam Çevresel Etki = Ürün İsrafı + Ambalaj Etkisi Aksiyomu:** Çoğu gıda ve ilaç ürününde (ör. et, peynir, kahve, aşı), ürünün kendi üretimindeki karbon ve su ayak izi ambalajınkinden **10–50 kat** büyüktür. Dolayısıyla ambalajı körü körüne azaltmak ürünün bozulmasına yol açıyorsa toplam çevresel hasar artar!
2. **Yapı–Bariyer–Performans İlişkisi Aksiyomu:** Bir malzemenin kristallik derecesi, kalınlığı, lif yönelimi (MD/CD) ve çok katmanlı dizilimi; gaz/nem geçirgenliğini, darbe direncini ve ısıl yapışma (heat-seal) kabiliyetini belirler.
3. **Döngüsel Tasarım (Design for Recycling) ve Gıda Güvenliği Aksiyomu:** Ambalajdan ürüne zararlı madde geçişi (**migrasyon**) uluslararası limitler (EU 10/2011, Türk Gıda Kodeksi) altında tutulmalı; geri dönüşüm verimini düşüren gereksiz çok malzemeli laminatlar yerine tek polimerli (*mono-material*) veya kolay ayrılabilir çözümler hedeflenmelidir.

<!-- uaos:gorsel -->
![Oluklu mukavva](../../../assets/lessons/corrugated_fiberboard.webp)

> **🔎 Kavram Odağı · Oluklu mukavva** — Oluklu mukavva iki düz kâğıt kökenli plaka arasına yivle dalga verilmiş kâğıt kökenli malzeme konulması ile oluşturulan malzemedir. Genellikle kutu üretiminde kullanılmaktadır. Oluklu mukavva, genellikle 0.25 mm kalınlığın üzerindeki kâğıt levhalardan oluşmaktadır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Oluklu_mukavva)
>
> *Görsel: Richard Wheeler (Zephyris) · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Corrugated_Cardboard.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Bariyer Fiziği, Kütle Transferi ve Kutu Dayanım Denklemleri

### Fick Yasası ve Polimer Film Geçirgenliği
Esnek ve sert ambalajlarda oksijen ($\mathrm{O}_2$), su buharı ($\mathrm{H}_2\mathrm{O}$) ve aroma kaybının fiziksel temeli **Fick Birinci Yasası** ve kararlı hâl geçirgenlik bağıntısıdır:

$$J = -D \frac{dC}{dx} \implies \text{İletim Hızı } (\mathrm{TR}) = \frac{P}{\ell} \cdot \Delta p$$

Burada $D$ difüzyon katsayısı, $S$ çözünürlük, $P = D \cdot S$ malzemenin intrinsik **geçirgenlik (permeability)** sabiti, $\ell$ film kalınlığı, $\Delta p$ ise ambalaj içi-dışı kısmi basınç farkıdır. Gıda mühendisliğinde en çok kullanılan iki pratik metrik:
- **OTR** (*Oxygen Transmission Rate*): $\text{cm}^3/(\text{m}^2\cdot\text{gün}\cdot\text{atm})$
- **WVTR** (*Water Vapor Transmission Rate*): $\text{g}/(\text{m}^2\cdot\text{gün})$

### Başlıca Ambalaj Polimerleri ve Bariyer Özellikleri Tablosu

| Malzeme | $\mathrm{O}_2$ Bariyeri | Nem ($\mathrm{H}_2\mathrm{O}$) Bariyeri | Tipik Kullanım | Geri Dönüşüm Notu |
| :--- | :--- | :--- | :--- | :--- |
| **PE (LDPE/HDPE)** | Zayıf | **Çok İyi** | Torba, shrink film, deterjan şişesi | Yüksek (tek tip) |
| **PP (BOPP/CPP)** | Zayıf | **Mükemmel** | Cips, bisküvi, makarna, yoğurt kabı | Yüksek |
| **PET** | İyi | Orta | İçecek şişesi, termoform tepsi | Çok yüksek (şişeden şişeye) |
| **EVOH (katman)** | **Çok İyi** | Zayıf (nemde düşer!) | MAP et/peynir bariyer katmanı | Çok ince tutulursa uyumlu |
| **Alüminyum Folyo** | **Mutlak (~0)** | **Mutlak (~0)** | İlaç blister, kahve, aseptik kutu | Lamineyse ayrıştırma gerekir |

### Oluklu Mukavva Kutu Sıkışma Dayanımı: Basitleştirilmiş McKee Denklemi
Depolama ve palet istiflemede kutunun ezilmeden taşıyabileceği maksimum düşey yük (**BCT — Box Compression Test**), kenar ezilme dayanımı (**ECT**), oluklu mukavva kalınlığı ($h$) ve kutu taban çevresi ($Z = 2(L+W)$) ile şu ampirik bağıntıyla tahmin edilir:

$$\mathrm{BCT} = 5,87 \cdot \mathrm{ECT} \cdot \sqrt{h \cdot Z}$$

Burada $\mathrm{ECT}$ ($\text{kN/m}$), $h$ ($\text{m}$), $Z$ ($\text{m}$) alındığında $\mathrm{BCT}$ birimi $\text{kN}$ olur (pratikte $1\text{ kN} \approx 102\text{ kgf}$).

### Palet İstifleme ve Emniyet Faktörü (Safety Factor - SF)
Gerçek depoda kutular tek bir anda değil; aylarca **yüksek nem (%85 RH'de mukavva dayanımı ~%50 düşer!)**, titreşim, kötü hizalama (*overhang*) ve şok yük altında bekler. Bu nedenle gerekli tasarım BCT değeri:

$$\mathrm{BCT}_{\text{tasarım}} = (n_{\text{sıra}} - 1) \cdot m_{\text{kutu}} \cdot g \cdot \mathrm{SF}$$

denklemiyle hesaplanır ($n_{\text{sıra}}$ toplam üst üste kutu sayısı; $\mathrm{SF}$ genellikle 3,0–5,0 arasındadır).

---

## 3. Kavramsal Ambalaj Tasarım ve Doğrulama Akışı

```mermaid
flowchart LR
    A["Ürün Duyarlılığı (Nem / O2 / Şok)"] --> B["Dağıtım Ortamı & Risk Profili"]
    B --> C["Malzeme, Yapı & Bariyer Seçimi"]
    C --> D["Prototip & ISTA / ECT-BCT Testleri"]
    D --> E["Migrasyon, Raf Ömrü & LCA Analizi"]
    E -->|"Optimizasyon & Seri Üretim"| A
```

---

## 4. Adım Adım Uygulamalı Mühendislik Problemi: İhracat Kolisinin McKee ve İstifleme Hesabı

**Senaryo:** İçinde cam kavanozlu gıda bulunan brüt ağırlığı **$m = 15\text{ kg}$** olan bir oluklu mukavva kutu (boyutlar: $L = 0,40\text{ m}$, $W = 0,30\text{ m}$, $H = 0,25\text{ m}$) depoda **6 sıra** üst üste istiflenecektir. Seçilen BC dalga (çift oluklu) mukavvanın kalınlığı $h = 0,007\text{ m}$ (7 mm) ve kenar ezilme dayanımı $\mathrm{ECT} = 7,0\text{ kN/m}$ olarak verilmiştir. Deniz aşırı nemli sevkiyat için gerekli emniyet faktörü $\mathrm{SF} = 4,0$ alınacaktır.

1. **Adım 1 — Kutu Çevresi ve Laboratuvar BCT Tahmini (McKee):**
   - Kutu taban çevresi: $Z = 2(0,40 + 0,30) = 1,40\text{ m}$.
   - $\sqrt{h \cdot Z} = \sqrt{0,007 \times 1,40} = \sqrt{0,0098} \approx 0,0990\text{ m}$.
   - Teorik BCT:
     $$\mathrm{BCT} = 5,87 \times 7,0 \times 0,0990 \approx \mathbf{4,07\text{ kN}} \quad (\approx 415\text{ kgf})$$
2. **Adım 2 — En Alttaki Kutuya Binen Gerçek ve Tasarım Yükü:**
   - En alttaki kutunun üzerinde **$(6 - 1) = 5$ kutu** vardır.
   - Statik yük: $5 \times 15\text{ kg} \times 9,81\text{ m/s}^2 = 735,75\text{ N} \approx \mathbf{0,736\text{ kN}}$.
   - Emniyet faktörü ($\mathrm{SF} = 4,0$) uygulanmış tasarım BCT ihtiyacı:
     $$\mathrm{BCT}_{\text{tasarım}} = 0,736 \times 4,0 = \mathbf{2,94\text{ kN}}$$
3. **Adım 3 — Uygunluk ve Maliyet Optimizasyon Yorumu:**
   Seçilen kutunun teorik BCT değeri (**4,07 kN**), tasarım ihtiyacının (**2,94 kN**) oldukça üzerindedir (**✓ Güvenli**). Hatta bu sonuç, mühendise yaklaşık %20–25 daha hafif gramajlı veya daha düşük ECT'li bir mukavva ile **kutu başı maliyet ve kâğıt tüketimi optimizasyonu** yapma fırsatı sunar — ancak mutlaka gerçek iklimlendirme odasında (23 °C / %50 RH ve yüksek nem) fiziksel BCT testi ile doğrulanmalıdır!

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “En çevreci ambalaj, en ince ve en az malzeme kullanılan ambalajdır.”** *Eleştiri:* Eğer incelme yüzünden kargo kırılmaları %1'den %5'e çıkarsa veya gıda raf ömrü yarıya inerse, çöpe giden ürünlerin yarattığı karbon ve ekonomik kayıp ambalaj tasarrufunu katbekat aşar.
- **Yanılgı 2: “Kutu paletin kenarından 2–3 cm taşarsa (overhang) sadece görüntü bozulur.”** *Eleştiri:* Oluklu mukavva yükün büyük bölümünü **köşe dikey kenarlarından** taşır. Kutu hizasındaki küçük bir kayma veya taşma kutu sıkışma dayanımını **%30–50 oranında** düşürür.
- **Yanılgı 3: “EVOH çok güçlü bir bariyer olduğundan tek başına nemli ürünlerde kullanılabilir.”** *Eleştiri:* EVOH hidrofiliktir; yüksek bağıl nemde su moleküllerini emerek şişer ve oksijen bariyerini hızla kaybeder. Bu nedenle her zaman PE veya PP gibi nem bariyeri yüksek dış katmanlar arasına sandviç edilir.
- **Yanılgı 4: “Biyobozunur (biodegradable) etiketli her plastik doğada her koşulda haftalar içinde kaybolur.”** *Eleştiri:* PLA gibi birçok biyoplastik yalnızca yüksek sıcaklıklı (≈55–60 °C) **endüstriyel kompost tesislerinde** parçalanır; denizde veya evsel toprakta yıllarca kalabilir.

---

## 6. Öz Değerlendirme Soruları

1. **Gıda ve ilaç ambalajında neden “ürün kaybı + ambalaj etkisi” birlikte LCA (Yaşam Döngüsü Analizi) kapsamında değerlendirilmelidir?** *(İpucu: Ürün üretim ayak izi vs. ambalaj üretim ayak izi.)*
2. **Fick yasasına göre aynı polimer malzemenin film kalınlığını 25 $\mu\text{m}$'den 50 $\mu\text{m}$'ye çıkarmak kararlı hâl oksijen iletim hızını (OTR) nasıl değiştirir?** *(İpucu: $\mathrm{TR} = (P/\ell)\cdot\Delta p$ ters orantısı.)*
3. **$L = 0,50\text{ m}$, $W = 0,40\text{ m}$ tabanlı, $h = 0,004\text{ m}$ kalınlıklı ve $\mathrm{ECT} = 6,0\text{ kN/m}$ değerindeki tek oluklu bir kutunun McKee BCT tahmini yaklaşık kaç kN'dur?** *(İpucu: $Z = 2(L+W)$ ve $\mathrm{BCT} = 5,87\cdot\mathrm{ECT}\cdot\sqrt{hZ}$.)*
4. **Oluklu mukavva kutuların yüksek bağıl nemde (%85 RH) depolanması durumunda emniyet faktörünün ($\mathrm{SF}$) neden büyütülmesi gerektiğini açıklayın.** *(İpucu: Selüloz liflerinin hidrofilik yapısı ve hidrojen bağlarının zayıflaması.)*
5. **Bir cips veya kahve ambalajında neden alüminyum kaplı/bariyerli yapı tercih edildiğini $\mathrm{O}_2$, nem ve ışık hassasiyeti üzerinden tartışın.** *(İpucu: Lipid oksidasyonu, gevreklik kaybı ve foto-oksidasyon.)*

---

## Kaynakça

- **G. L. Robertson** — *Food Packaging: Principles and Practice*: Bariyer kimyası, raf ömrü ve migrasyon kanonu.
- **W. Soroka** — *Fundamentals of Packaging Technology*: Endüstriyel ambalaj tasarımı, oluklu mukavva ve testler.
- **K. L. Yam (Ed.)** — *The Wiley Encyclopedia of Packaging Technology*: Tüm ambalaj süreçleri ve standartları.
- **J. F. Hanlon, R. J. Kelsey & H. E. Forcinio** — *Handbook of Package Engineering*: McKee denklemi, şok/titreşim ve lojistik koruma.
- **ISTA / ASTM / ISO Standartları** — *ISTA 3A/3E*, *ISO 12048 (BCT)*, *EU No 10/2011* ve *Türk Gıda Kodeksi Madde ve Malzemeler Yönetmeliği*.
