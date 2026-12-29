[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Grafik Tasarımı: Temel Aksiyomlar ve Kuramsal Giriş
### *Grafik Tasarımı · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Grafik Tasarımı** disiplinini yalnızca bir yazılıma ya da görsel süslemeye indirgemeyen; onu algı psikolojisi, göstergebilim, tipografi mühendisliği, renk fiziği ve erişilebilir iletişim ilkeleri üzerine inşa eden temel aksiyomları tanıtır. Kademe 02–04 arasındaki tüm stüdyo, kimlik, yayın, arayüz ve hareketli grafik dersleri bu aksiyomatik zemin üzerinde yükselir. İyi bir grafik tasarımcı, biçimsel bir kararın arkasındaki optik, anlamsal ve teknik gerekçeyi savunabilen kişidir.

---

## 1. Epistemik Çekirdek İlkeler

- **İşlev, Estetik ve Tektonik Bütünlük:** Her görsel karar; okunabilirlik, bilgi hiyerarşisi, kültürel bağlam, üretim ortamı (ofset, serigrafi, ekran, mekânsal yönlendirme) ve duygusal tonla birlikte kurgulanır. Biçim, içeriğin keyfî bir kabuğu değil, anlamın taşıyıcı strüktürüdür.
- **İteratif Eskiz ve Eleştiri Döngüsü:** Tasarım problemi tek bir ilham anında çözülmez. Hızlı eskizler, küçük ölçekli kompozisyon denemeleri (*thumbnail*), dijital maketler ve yapılandırılmış stüdyo kritikleri (*jury*) aracılığıyla varsayımlar sınanır ve görsel gürültü elenir.
- **Algısal Doğruluk ve İnsan Ölçeği:** Tasarımcı, matematiksel olarak eşit olan ile gözün eşit algıladığı arasındaki farkı (**optik denge**) bilmek zorundadır. Ayrıca izleme mesafesi, ekran parlaklığı, renk körlüğü ve düşük görme koşulları tasarımın sonradan eklenen bir yaması değil, başlangıç kısıtıdır.
- **Göstergebilimsel Sorumluluk:** İkonlar, renk kodları ve tipografik seçimler toplumda önceden yerleşmiş kültürel uzlaşıları tetikler. Gösteren (*signifier*) ile gösterilen (*signified*) arasındaki bağ koptuğunda mesaj belirsizleşir veya yanlış okunur.

<!-- uaos:gorsel -->
![Tipografi](../../../assets/lessons/typography.webp)

> **🔎 Kavram Odağı · Tipografi** — Tipografi, (Eski Yunanca: τύπος, týpos, "etki, baskı, şekil, tip" ve -graphy veya -grafie, "yazmak, çizmek") birden fazla anlamı olan bir terimdir: geleneksel anlamıyla yazılı ve basılı malzemenin tasarımını ifade eder. Basın ve yayın literatüründe tipografi, el yazısının aksine, elektronik ve basılı yazı anlamına gelir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Tipografi)
>
> *Görsel: Willi Heidelbach · CC BY 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Metal_movable_type.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Gestalt Algı Yasaları
İnsan görsel sistemi, tuval üzerindeki öğeleri tek tek değil, organize bütünler hâlinde algılar. Bu nedenle grafik kompozisyonda "boşluk" pasif bir arka plan değil, gruplamayı yöneten aktif bir yapı taşıdır:

| Gestalt İlkesi | Görsel Mekanizma | Grafik Tasarımda Uygulama |
| :--- | :--- | :--- |
| **Yakınlık (Proximity)** | Birbirine yakın öğeler tek grup olarak algılanır | Ara başlıkları bağlı olduğu paragrafa, üsttekine göre daha yakın yerleştirmek |
| **Benzerlik (Similarity)** | Aynı renk, boyut veya biçimdeki öğeler ilişkili sayılır | Tüm etkileşimli bağlantılarda veya dipnotlarda tutarlı renk ve ağırlık kullanmak |
| **Süreklilik (Continuity)** | Göz, kesintisiz çizgi ve hizalama eksenlerini izler | İsviçre stili ızgara (*grid*) akış çizgilerini korumak |
| **Tamamlama (Closure)** | Zihin eksik konturları anlamlı bir bütüne tamamlar | Negatif alan (*negative space*) kullanan sade logolar tasarlamak |
| **Şekil-Zemin (Figure-Ground)** | Ön plan nesnesi ile arka plan alanı ayrıştırılır | Poster ve arayüzlerde yüksek hiyerarşik kontrast kurmak |

### Altın Oran ve Modüler Tipografik Ölçek
Uyumlu oran ve ölçek sistemlerinin geometrik temeli, komşu büyüklüklerin sabit bir çarpanla büyümesine dayanır. Altın oran klasik oran sistemlerinin en bilinen örneğidir:

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

Dijital arayüzlerde ve çok sütunlu yayınlarda ise $\varphi$ bazen aşırı sert başlık-gövde sıçramaları üretir. Bu nedenle tipografide modüler ölçek (*modular scale*) genel ifadesiyle tanımlanır:

$$s_n = s_0 \cdot r^n$$

Burada $s_0$ temel gövde puntosu (örneğin `16 px` veya `10 pt`), $r$ ölçek oranı (`1.125` Majör İkili, `1.200` Minör Üçlü, `1.250` Majör Üçlü, `1.333` Tam Dörtlü) ve $n \in \mathbb{Z}$ hiyerarşi basamağıdır.

### Tipografik Oran, Satır Uzunluğu ve Hiyerarşi
Josef Müller-Brockmann'ın İsviçre Tipografi Okulu'nda sistemleştirdiği gibi, modüler ızgaralar rastgele konumlandırmayı değil tekrarlanabilir karar mimarisini sağlar. Okuma ergonomisinde gövde metni için ideal satır uzunluğu genellikle **45–75 karakter** bandındadır; satır yüksekliği (*leading*) gövde boyutunun yaklaşık **1.35–1.55** katı seçilir. Çok uzun satırlar gözün bir sonraki satır başına dönüşünde (*return sweep*) hata üretir; çok dar satırlar ise okuma ritmini keser.

### Vitruvius Üçlüsünün Grafik Tasarıma Uyarlanması
Klasik tasarım kuramındaki sağlamlık (*firmitas*), işlevsellik (*utilitas*) ve estetik (*venustas*) dengesi grafik iletişimde doğrudan üç ölçülebilir boyuta karşılık gelir: üretim/teknik sağlamlık (doğru çözünürlük, renk profili, taşma payı), iletişimsel işlev (anında taranabilirlik ve eylem açıklığı) ve biçimsel yetkinlik (ritim, denge, özgün görsel dil).

### Renk Uzayları ve WCAG Bağıl Parlaklık Kontrastı
Ekranlar ışığı toplayarak renk üreten **RGB** (eklemeli) modelini, baskı sistemleri ışığı emen mürekkeplerle çalışan **CMYK** (çıkarmalı) modelini kullanır; algısal olarak düzgün renk mesafeleri ise **CIE L\*a\*b\*** uzayında ölçülür. Erişilebilirlikte renk kontrastı yalnızca "açık/koyu" sezgisine bırakılmaz; W3C WCAG standardına göre bağıl parlaklıklar ($L_1$ açık renk, $L_2$ koyu renk) üzerinden hesaplanır:

$$CR = \frac{L_1 + 0.05}{L_2 + 0.05}$$

Burada $L \in [0, 1]$ aralığındadır. Normal boyutlu gövde metninde **AA düzeyi** için en az `4.5:1`, büyük metinler ve temel arayüz bileşenleri için en az `3.0:1`, **AAA düzeyi** için ise en az `7.0:1` kontrast oranı zorunludur.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Brief, Hedef Kitle & Bağlam"] --> B["Araştırma & Göstergebilimsel Eskiz"]
    B --> C["Izgara, Tipografi & Renk Sistemi"]
    C --> D["Prototip / Baskı Provası"]
    D --> E["WCAG & Okunabilirlik Testi / Jüri"]
    E --> F["Üretim Paketi & Marka Kılavuzu"]
    F -->|"Kullanıcı Geri Bildirimi"| A
```

---

## 4. Adım Adım Uygulamalı Atölye: Modüler Dergi Sayfası ve WCAG Doğrulaması

Bir kültür-sanat dergisinin dijital-basılı hibrit çift sayfa düzeni için başlangıç tasarım sistemi kuralım:

1. **Temel Gövde ve Oran Seçimi:** Gövde metni `s_0 = 16 px` (basılı karşılığı yaklaşık `9.5–10 pt` editoryal okuma ölçeği), dijital yoğunluk için oran `r = 1.250` (Majör Üçlü) seçilir.
2. **Tipografik Basamakların Hesaplanması:**
   - Dipnot / Künye ($n=-1$): $16 \times 1.25^{-1} = 12.8\text{ px} \rightarrow \text{13 px}$
   - Gövde ($n=0$): $16.0\text{ px}$, satır aralığı $16 \times 1.5 = 24\text{ px}$
   - Ara Başlık ($n=1$): $16 \times 1.25^1 = 20.0\text{ px}$
   - Bölüm Başlığı ($n=2$): $16 \times 1.25^2 = 25.0\text{ px}$
   - Kapak/Makale Başlığı ($n=4$): $16 \times 1.25^4 = 39.06\text{ px} \rightarrow \text{39 px}$
3. **Izgara Geometrisi:** `12` sütunlu ızgara, sütun boşluğu (*gutter*) `24 px` (temel satır ızgarasının tam katı = *baseline grid*). Böylece görseller ve metin kutuları dikey ritimle kenetlenir.
4. **Kontrast Kontrolü:** Kırık beyaz zemin (`#F5F3EE`, $L_1 \approx 0.90$) üzerinde kömür grisi metin (`#2B2B2B`, $L_2 \approx 0.024$) seçilsin:
   $$CR = \frac{0.90 + 0.05}{0.024 + 0.05} = \frac{0.95}{0.074} \approx 12.84:1$$
   Bu oran `7.0:1` AAA sınırını rahatlıkla aşar; ikincil bilgi notunda ise `#6E6A63` ($L \approx 0.145$) seçildiğinde $CR = 0.95 / 0.195 \approx 4.87:1$ ile AA standardı korunur.
5. **Üretim Doğrulaması:** Basılı kopya için `300 ppi`, `CMYK` (ör. FOGRA39 profili), `3 mm` taşma payı (*bleed*) ve vektörel tipografi çıkışı; ekran sürümü için `sRGB` profili ve değişken font (*variable font*) optimizasyonu tanımlanır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Altın oran evrensel güzellik garantisidir":** Yanılgıdır. Görsel tasarımda hiyerarşi, boşluk dengesi ve tipografik kontrast, körü körüne `1.618` uygulamaktan çok daha belirleyicidir. Birçok ikonik İsviçre afişi kare ($\sqrt{2}$ DIN oranları) veya basit rasyonel ızgaralarla (`1:2`, `3:4`) kurulmuştur.
- **"Daha fazla efekt ve renk daha zengin tasarım demektir":** Aşırı görsel uyaran, şekil-zemin ayrımını yıkarak bilişsel yükü artırır. Etkili tasarım eklemekten çok hiyerarşiyi bozan fazlalığı çıkarmakla ilgilidir.
- **"Matematiksel ortalama her zaman optik olarak ortadadır":** Yanlıştır. Üçgen bir oyun (*play*) simgesi veya `"O"`, `"A"` gibi eğrisel ve sivri harfler, geometrik merkezlerine konduğunda göz tarafından kaymış gibi algılanır; tasarımcı **optik aşma (*overshoot*)** ve ağırlık merkezi düzeltmesi yapmak zorundadır.
- **"RGB dosya doğrudan baskıya gönderilebilir":** Ekran gamı (RGB), CMYK baskı gamından daha geniş parlak mavi ve yeşiller içerir. Profil dönüşümü ve yumuşak prova (*soft proofing*) yapılmadan alınan baskılarda renklerin sönükleşmesi kaçınılmazdır.

---

## 6. Öz Değerlendirme Soruları

1. **Yakınlık ve benzerlik yasaları bir bilgi kartında çelişirse hangisi öncelikli olarak gruplama kararını baskılar? Örnekle tartışın.** *(İpucu: Gestalt hiyerarşisinde mekânsal yakınlık çoğu zaman renk benzerliğinden daha güçlü ön-gruplama üretir.)*
2. **Modüler tipografik ölçekte `r = 1.618` yerine `r = 1.200` kullanmanın hangi içerik türlerinde avantaj sağladığını açıklayın.** *(İpucu: Veri yoğun tablolar ve mobil arayüzler ile tek sayfalık sergi afişlerini karşılaştırın.)*
3. **Beyaz zemin ($L_1 = 1.0$) üzerinde `#8A8A8A` ($L_2 \approx 0.25$) renkli gövde metni WCAG AA kriterini karşılar mı? Hesaplayın.** *(İpucu: $CR = (1.05)/(0.30)$ oranını `4.5:1` eşiğiyle kıyaslayın.)*
4. **Basılı bir dergi kapağındaki "O" harfi ile "H" harfinin aynı matematiksel yüksekliğe sahip olmasının neden görsel hata yarattığını açıklayın.** *(İpucu: Harfin yatay teğet noktasının optik alanına ve *overshoot* kavramına değinin.)*
5. **Bir hastane yönlendirme sisteminde yalnızca kırmızı-yeşil renk ayrımına dayanmak neden tasarım hatasıdır? Alternatif çok katmanlı kodlama önerin.** *(İpucu: Renk körlüğü, biçim/ikon farkı ve kontrast oranını birlikte ele alın.)*

---

## Kaynakça

- **J. Müller-Brockmann** — *Grid Systems in Graphic Design / Raster Systeme für die visuelle Gestaltung* (Niggli Verlag): Modüler ızgara ve İsviçre tipografisinin temel kanonu.
- **R. Bringhurst** — *The Elements of Typographic Style* (Hartley & Marks): Mikro-tipografi, oran, ritim ve okuma ergonomisi.
- **J. Albers** — *Interaction of Color* (Yale University Press): Göreli renk algısı ve etkileşim çalışmaları.
- **E. Lupton** — *Thinking with Type* (Princeton Architectural Press): Tipografik hiyerarşi ve çağdaş görsel düzenleme.
- **D. Norman** — *The Design of Everyday Things* (Basic Books): İnsan merkezli tasarım, gösterge ve kavramsal modeller.
- **W3C** — *Web Content Accessibility Guidelines (WCAG) 2.2*: Kontrast ve erişilebilir arayüz standartları.
