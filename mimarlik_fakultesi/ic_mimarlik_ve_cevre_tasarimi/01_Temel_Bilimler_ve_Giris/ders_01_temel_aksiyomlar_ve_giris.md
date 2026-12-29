[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 İç Mimarlık ve Çevre Tasarımı: Temel Aksiyomlar ve Kuramsal Giriş
### *İç Mimarlık ve Çevre Tasarımı · Kademe 01 Ders ve Uygulama Modülü*

> *“İç mekân, insanın zamanının yaklaşık yüzde doksanını geçirdiği ikinci kabuktur; ışık, akustik ve doku orada düşünceyi biçimlendirir.” — **Alvar Aalto***

Bu modül, **İç Mimarlık ve Çevre Tasarımı** disiplinini ayakta tutan temel aksiyomları, mekânsal algı ve oran kuramlarını, iç çevre kalitesi (IEQ: aydınlatma, akustik, termal konfor) yasalarını ve evrensel erişilebilirlik ilkelerini tanıtmaktadır. İç mimarlık yalnızca yüzey kaplaması veya mobilya seçimi değil; mevcut bir strüktür kabuğu içinde insan hareketi, psikolojik konfor, yangın güvenliği, yapı fiziği ve kültürel hafızayı bütüncül bir mekânsal kurguya dönüştürme disiplinidir. Kademe 02–04 arasındaki tasarım stüdyoları, aydınlatma/akustik, mobilya tasarımı ve uygulama projeleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

İç mekânın epistemolojisi, **duvarların oluşturduğu geometrik hacim ile kullanıcının deneyimlediği canlı mekân arasındaki ayrım** üzerine kuruludur. Aynı $50\;\text{m}^2$ oda; tavan yüksekliği, pencere yönü, malzeme yutuculuğu ve dolaşım eksenleriyle ferah bir çalışma atölyesine ya da boğucu bir koridora dönüşebilir. Bu dönüşüm üç çekirdek epistemik ilkeyle yönetilir.

Birinci ilke **işlev, estetik, ergonomi ve tektonik bütünlüktür**. Mobilya ve donatı boyutları insan bedeninin hareket zarfına (antropometri), yapısal eklemler ise malzemenin dürüstlüğüne dayanmalıdır. Taşıyıcı elemanlara (kolon, kiriş, perde duvar) müdahale edilemeyeceği gerçeği tasarımın temel strüktürel sınırıdır.

İkinci ilke **iteratif mekân okuma, maket/eskiz ve stüdyo kritiği döngüsüdür**. İki boyutlu planlar tek başına üç boyutlu atmosferi ve ışık düşüşünü yansıtamaz. Kesitler, perspektif eskizler, fiziksel maketler ve dijital ışık/hacim simülasyonları jüri eleştirileriyle olgunlaştırılarak uygulama çizimlerine dönüştürülür.

Üçüncü ilke **sürdürülebilirlik, iç hava/ışık konforu ve erişilebilir insan ölçeğidir**. Düşük uçucu organik bileşenli (VOC) doğal malzemeler, gün ışığının derinliğe dengeli taşınması, akustik yankılanma süresinin kontrolü, yangın kaçış genişlikleri ve engelsiz rampa/kapı ölçüleri tasarımın süsü değil birincil aksiyomlarıdır.

<!-- uaos:gorsel -->
![İç mimarlık](../../../assets/lessons/interior_architecture.webp)

> **🔎 Kavram Odağı · İç mimarlık** — İç mimarlık, bir mimari mekânın içinde, kullanıcılara işlevsel, yapısal ve estetik ölçütlere göre en uygun tasarımı sunmak için çözümler üreten teknik bir meslek dalıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C4%B0%C3%A7_mimarl%C4%B1k)
>
> *Görsel: Charles Rennie Mackintosh · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Charles_Rennie_Mackintosh_-_Music_Room_1901.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

İç mimarlık pratiği, mekânsal oranı tanımlayan klasik kuramların yanında aydınlatma ve oda akustiğini nicelleştiren fiziksel yasalarla çalışır.

### 2.1. Altın Oran, Modüler Ölçek ve Vitruvius Üçlüsü

Plan ve cephe düzenlemelerinde görsel denge için altın oran ($\varphi = (1+\sqrt{5})/2 \approx 1{,}618$) ve insan ölçeğini temel alan modüler ızgaralar kullanılır. Ayrıca **Vitruvius Üçlüsü** (*firmitas* — taşıyıcı ve malzeme sağlamlığı, *utilitas* — dolaşım ve işlev ergonomisi, *venustas* — ışık, renk ve mekân şiirselliği) her iç mekân projesinin üçlü doğrulama ölçütüdür.

### 2.2. Aydınlık Düzeyi (Lümen Yöntemi)

Bir mekânın çalışma düzleminde hedeflenen ortalama aydınlık düzeyi ($E$, $\text{lux} = \text{lm/m}^2$), toplam armatür ışık akısı ($N \cdot \Phi_l$), kullanım katsayısı ($CU$), bakım katsayısı ($MF$) ve oda alanı ($A$) ile belirlenir:

$$E = \frac{N \cdot \Phi_l \cdot CU \cdot MF}{A}$$

Yönlendirme levhaları ve iç mekân bilgi grafiklerinde ise **WCAG kontrast ilkesi** ($\ge 4{,}5:1$) yaşlılar ve az görenler dahil tüm kullanıcılar için okunabilirlik sınırıdır.

### 2.3. Sabine Yankılanma Süresi (Oda Akustiği)

Kapalı bir mekânda ses kaynağının susmasından sonra ses basıncı düzeyinin $60\;\text{dB}$ düşmesi için geçen süre ($RT_{60}$, $\text{sn}$), oda hacmi ($V$, $\text{m}^3$) ve toplam eşdeğer ses yutma alanına ($A_{\text{yut}} = \sum S_i \alpha_i$) bağlıdır:

$$RT_{60} \approx \frac{0{,}161 \cdot V}{\sum S_i \alpha_i}$$

Çıplak beton ve cam yüzeyler düşük yutma katsayısına ($\alpha \approx 0{,}02\text{–}0{,}05$) sahip olduğundan yankılanma süresini uzatır ve konuşma anlaşılırlığını bozar; akustik paneller, halı ve delikli ahşap tavanlar $RT_{60}$'ı ideal aralığa çeker.

| Yasa / Standart | Matematiksel / Normatif İfade | Tipik İç Mekân Referansı | Konfor / Güvenlik Etkisi |
| :--- | :--- | :--- | :--- |
| Altın Oran ($\varphi$) | $(1+\sqrt{5})/2 \approx 1{,}618$ | Bölme, mobilya, duvar oranı | Görsel ritim ve mekânsal dinginlik |
| Aydınlık Düzeyi ($E$) | $(N \Phi_l CU MF)/A$ | Ofis/çalışma: $300\text{–}500\;\text{lux}$ | Göz yorgunluğu ve hata riski |
| Sabine Akustiği | $RT_{60} = 0{,}161 V / \sum S_i \alpha_i$ | Derslik/ofis: $0{,}5\text{–}0{,}8\;\text{sn}$ | Konuşma netliği ve stres düzeyi |
| Erişilebilirlik | TS 9111 / Evrensel tasarım | Kapı net $\ge 90\;\text{cm}$, dönüş $\varnothing 150\;\text{cm}$ | Tekerlekli sandalye manevra güvenliği |
| WCAG Kontrast | $\ge 4{,}5:1$ parlaklık oranı | Yönlendirme ve oda tabelaları | Düşük görüşlü kullanıcı erişimi |

---

## 3. Kavramsal ve Operasyonel İş Akışı

İç mimarlık projesi mevcut yapının rölöve ve teknik tespitinden başlayıp şantiye uygulaması ve kullanım sonrası değerlendirmeye (POE) kadar uzanan çok disiplinli bir süreçtir.

```mermaid
flowchart LR
    A["Rölöve, Bağlam & Kullanıcı Programı"] --> B["Konsept, Eskiz & Bölgeleme (Zoning)"]
    B --> C["Maket, 3B Görselleştirme & Aydınlatma/Akustik"]
    C --> D["Stüdyo Kritiği & Revizyon"]
    D --> E["Uygulama Projesi, Detay & Malzeme Paftası"]
    E --> F["Şantiye Kontrol & Kullanım Sonrası İzlem"]
    D -->|"İşlev / Konfor Eksikliği"| B
```

---

## 4. Adım Adım Çözümlü Örnek: $120\;\text{m}^2$ Tasarım Stüdyosu İçin Aydınlatma ve Akustik Hesabı

**Vaka Tanımı:** Net taban alanı $A = 120\;\text{m}^2$ ($12\;\text{m} \times 10\;\text{m}$) ve tavan yüksekliği $H = 3{,}5\;\text{m}$ olan bir üniversite/mimarlık çalışma odası için iki fiziksel tasarım hesabı yapılmaktadır. (a) Hedeflenen ortalama çalışma düzlemi aydınlık düzeyi $E = 500\;\text{lux}$, seçilen LED armatürün ışık akısı $\Phi_l = 4\,000\;\text{lm}$, kullanım katsayısı $CU = 0{,}65$ ve bakım katsayısı $MF = 0{,}80$ ise kaç adet armatür gerekir? (b) Mekânın tüm yüzeylerinin toplam yutma alanı çıplak hâlde $\sum S_i \alpha_i = 32\;\text{m}^2\text{ Sabin}$ olarak hesaplandıysa $RT_{60}$ süresi nedir ve hedef $0{,}7\;\text{sn}$'ye inmek için en az kaç $\text{m}^2$ ek eşdeğer yutma alanı gerekir?

**Adım 1 — Aydınlatma Armatür Sayısı Hesabı:**
$$N = \frac{E \cdot A}{\Phi_l \cdot CU \cdot MF} = \frac{500 \times 120}{4\,000 \times 0{,}65 \times 0{,}80} = \frac{60\,000}{2\,080} \approx 28{,}85$$
Tavan ızgarasında simetrik ve homojen bir dağılım sağlamak için sayı $N = 30$ armatür ($5 \times 6$ dizilim) olarak belirlenir. Gerçek aydınlık düzeyi $E = (30 \times 2\,080)/120 = 520\;\text{lux}$ olur.

**Adım 2 — Mevcut Yankılanma Süresi ($RT_{60}$):** Oda hacmi $V = 120 \times 3{,}5 = 420\;\text{m}^3$:
$$RT_{60,\text{mevcut}} = \frac{0{,}161 \times 420}{32} = \frac{67{,}62}{32} \approx 2{,}11\;\text{sn}$$
Bu süre bir kilise veya spor salonuna yakındır; çalışma ortamında ciddi uğultu ve konsantrasyon kaybı yaratır.

**Adım 3 — Hedef $0{,}7\;\text{sn}$ İçin Gerekli Yutma Alanı:**
$$A_{\text{hedef}} = \frac{0{,}161 \times 420}{0{,}7} = \frac{67{,}62}{0{,}7} = 96{,}6\;\text{m}^2\text{ Sabin}$$
$$\Delta A = 96{,}6 - 32 = 64{,}6\;\text{m}^2\text{ Sabin ek yutuculuk gerekir.}$$
Tavana $\alpha \approx 0{,}80$ yutuculuğunda yaklaşık $81\;\text{m}^2$ akustik taşyünü/baffle panel eklendiğinde $81 \times 0{,}80 \approx 64{,}8\;\text{m}^2\text{ Sabin}$ kazanılır ve oda konuşma/odaklanma açısından mükemmel akustik düzeye ulaşır.

**Yorum:** Yalnızca görsel şıklık uğruna tüm yüzeyi cam, mermer ve brüt beton bırakmak fizik yasaları gereği $RT_{60}$'ı iki saniyenin üstüne taşır; hesaplı akustik ve aydınlatma entegrasyonu iç mimarlık estetiğini işlevsel bir mühendislik kalitesine yükseltir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Yaygın yanılgılardan biri, **"iç mimarlığın yalnızca dekorasyon, renk ve mobilya seçimiyle sınırlı olduğu"** düşüncesidir. Dekorasyon mevcut mekânın yüzeysel giydirilmesidir; iç mimarlık ise mekân organizasyonunu, elektrik/mekanik/yangın tesisat koordinasyonunu, yapı fiziğini, erişilebilirliği ve özel imalat detaylarını (kesit/birleşim) üreten teknik bir tasarım mesleğidir.

İkinci yanılgı, **"küçük bir odayı tamamen bembeyaz yapmanın her zaman en doğru çözüm olduğu"** kalıbıdır. Yüksek yansıtmalı beyaz yüzeyler dar ve karanlık odalarda aydınlatma verimini artırır; ancak aşırı parlak ve yönsüz ışık kamaşmaya (glare) ve derinlik kaybına neden olur. Doku, mat yüzey, kontrollü vurgu ışığı ve kontrast hiyerarşisi mekân algısını çok daha sağlıklı kılar. Üçüncü yanılgı ise "taşıyıcı olmayan ama akustik/yangın sınıfı olan duvarları keyfîce yıkmaktır"; yangın zonlaması ve kaçış koridoru genişliği hiçbir estetik gerekçeyle ihlal edilemez.

---

## 6. Öz Değerlendirme Soruları

1. Sabine formülüne göre aynı yutma alanına sahip iki odadan tavanı daha yüksek (hacmi daha büyük) olanın $RT_{60}$ süresi nasıl değişir?  
   *İpucu:* $V$ hacminin pay kısmındaki doğrusal etkisini açıklayın.
2. Çalışma odasında aydınlatma armatürü sayısını belirlerken bakım katsayısı ($MF$) neden $1{,}0$ yerine tipik olarak $0{,}7\text{–}0{,}8$ alınır?  
   *İpucu:* Lamba lümen kaybı ve yüzey/armatür tozlanmasını hesaba katın.
3. Bir iç mekânda tekerlekli sandalye kullanıcısının $360^\circ$ rahat dönebilmesi için minimum serbest dairesel çap yaklaşık kaç santimetre olmalıdır?  
   *İpucu:* TS 9111 erişilebilirlik standardındaki manevra dairesi ölçüsünü ($\varnothing 150\;\text{cm}$) hatırlayın.
4. Parlak ve kaygan cilalı bir zemin malzemesi hastane veya yaşlı bakım mekânlarında hangi iki riski aynı anda büyütür?  
   *İpucu:* Düşme/sürtünme güvenliği ile ışık kamaşması (glare) etkilerini birlikte değerlendirin.
5. Mevcut bir binada iç mimarlık uygulaması yapılırken kolon veya perde duvarda tesisat deliği açmadan önce neden inşaat mühendisi onayı zorunludur?  
   *İpucu:* Vitruvius’un *firmitas* (sağlamlık) ilkesi ile deprem güvenliğini ilişkilendirin.

---

## Kaynakça

1. Ching, F. D. K., & Binggeli, C. (2018). *Interior Design Illustrated* (4th ed.). Wiley.
2. Neufert, E., & Neufert, P. (2012). *Architects' Data* (4th ed.). Wiley-Blackwell.
3. Albers, J. (2013). *Interaction of Color* (50th Anniversary ed.). Yale University Press.
4. Norman, D. (2013). *The Design of Everyday Things*. Basic Books.
5. TSE. *TS 9111 — Özürlüler ve Hareket Kısıtlılığı Bulunan Kişiler İçin Binalarda Ulaşılabilirlik Gerekleri*; ve *Binaların Yangından Korunması Hakkında Yönetmelik*.
