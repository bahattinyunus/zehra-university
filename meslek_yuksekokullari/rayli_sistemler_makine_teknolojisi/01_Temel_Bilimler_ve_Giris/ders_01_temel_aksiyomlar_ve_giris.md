[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Raylı Sistemler Makine Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Raylı Sistemler Makine Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler Makine Teknolojisi** disiplinini ayakta tutan temel aksiyomları, tekerlek–ray etkileşiminin mekanik yasalarını, pnömatik-hidrolik fren prensiplerini ve emniyet kritik bakım ilkelerini tanıtmaktadır. Yüksek hızlı trenlerden kent içi tramvay ve metrolara kadar tüm raylı taşıtlar; büyük kütlelerin düşük yuvarlanma direnciyle yüksek hızlarda güvenle hareket ettirilmesi ve öngörülebilir biçimde durdurulması problemine dayanır. Kademe 02–04 arasındaki boji mekaniği, cer motorları, fren sistemleri ve EN standartlı bakım dersleri bu kavramsal zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Raylı sistemlerde makine teknolojisinin ayırt edici özelliği, **yüksek kinetik enerji ile çok düşük sürtünme katsayısının aynı anda yönetilmesi** zorunluluğudur. Çelik tekerleğin çelik ray üzerinde yuvarlanması olağanüstü bir enerji verimliliği sağlar; ancak aynı fiziksel özellik ivmelenme, frenleme ve kurp güvenliği açısından dar bir adezyon penceresi yaratır. Bu nedenle alan üç temel çekirdek ilke üzerine inşa edilir.

İlk ilke **emniyet kritik iş güvenliği ve LOTO (Kilitleme–Etiketleme) kültürüdür**. Depo sahalarında ve bakım atölyelerinde 750 V DC üçüncü raydan 25 kV AC katener hatlarına, 8–10 bar basınçlı hava depolarından onlarca tonluk kriko altındaki bojilere kadar yüksek enerjili tehlike kaynakları mevcuttur. Her müdahale öncesinde enerji izolasyonu, topraklama, basınç boşaltma ve kişisel koruyucu donanım (KKD) kontrolü tartışmasız zorunluluktur.

İkinci ilke **ölçüme dayalı sistematik arıza teşhisi ve kestirimci bakımdır**. Kumpas, mikrometre, tekerlek profil ölçer, titreşim analizörü, ultrasonik muayene cihazı ve multimetre gibi araçlarla elde edilen nicel veriler; "deneme-yanılma" yerine kök neden çözümlemesine zemin hazırlar. Tekerlek aşınması, rulman ısınması veya fren balata boşluğu zamanında yakalanmadığında raydan çıkma (derayman) gibi yıkıcı sonuçlar doğurabilir.

Üçüncü ilke **uluslararası standartlara ve tolerans disiplinlerine bağlılıktır**. Demiryolu araçları EN 15085 (kaynak), EN 13715 (tekerlek profili), UIC kodları ve ISO 9001/IRIS kalite sistemleri altında üretilir ve bakıma alınır. Teknik resme sadakat, tork anahtarı doğrulaması ve izlenebilir bakım formları her parçanın güvenle servise çıkmasının teminatıdır.

<!-- uaos:gorsel -->
![Boji](../../../assets/lessons/bogie.webp)

> **🔎 Kavram Odağı · Boji** — Boji, Demiryolu taşıtlarının bir bileşenidir. Görevi tekerleklerin hareketini sağlamak ve taşıtın geri kalan kısmını taşımaktır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Boji)
>
> *Görsel: Ketamin at German Wikipedia · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Seitenkipper-Ua4201-Drehgestell.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Bir raylı taşıtın hareketi, frenlenmesi ve yardımcı sistemlerinin işletilmesi klasik mekanik, akışkanlar basıncı ve elektrik devre yasalarıyla modellenir.

### 2.1. Adezyon, Traksiyon ve Fren Kuvveti Sınırı

Bir taşıtın tekerlek–ray temas noktasında kaymadan (patinaj veya kızaklama olmadan) iletebileceği maksimum yatay kuvvet, tahrik veya frenlenen aks üzerindeki normal kuvvet ($N = m_a g$) ile adezyon katsayısının ($\mu_a$) çarpımıyla sınırlıdır:

$$F_{\max} = \mu_a \cdot N = \mu_a \cdot m_a \cdot g$$

Kuru rayda $\mu_a \approx 0{,}25\text{–}0{,}35$ düzeyindeyken yağmurlu, yaprak kaplı veya buzlu rayda bu değer $0{,}05$'in altına düşebilir. Bu nedenle modern bojilerde kumlama sistemleri ve kayma önleyici (WSP — Wheel Slide Protection) algoritmaları kritik güvenlik bileşenleridir.

### 2.2. Pascal Basınç İlkesi ve Pnömatik/Hidrolik Frenleme

Basınçlı hava veya hidrolik yağın kapalı devre içinde her yöne aynı şiddette iletilmesi, küçük bir kontrol kuvvetiyle devasa frenleme kuvveti üretilmesini sağlar:

$$\frac{F_1}{A_1} = \frac{F_2}{A_2} \implies F_2 = P \cdot A_2$$

Disk fren silindirinde etkin basınç $P$ ve piston kesit alanı $A_2$ üzerinden fren kuvveti üretilir; acil fren durumunda ise raylı sistemlerin değişmez **arıza-güvenli (fail-safe)** aksiyomu gereği ana kondüvit hattındaki basınç düşürülerek yaylı park veya fren sistemleri otomatik olarak devreye girer.

### 2.3. Ohm Yasası, Elektriksel Güç ve Durma Mesafesi

Yardımcı besleme ve cer devrelerinin arıza teşhisinde temel bağıntı $V = I \cdot R$ ve $P = V \cdot I$ yasalarıdır. Taşıtın frenleme sırasındaki kinetik enerjisinin ($E_k = \frac{1}{2} m v^2$) balata/disklerde ısıya dönüştürülmesi ise durma mesafesini ($s$) belirler (sabit ivme $a$ varsayımı altında):

$$s = \frac{v^2}{2a}$$

Tüm atölye ve hat müdahaleleri ayrıca **5-Adım Arıza Teşhisi** (güvenliği sağla → belirtiyi gözle → ölç → onar → yükte test et) disipliniyle yürütülür.

| Sistem / Yasa | Matematiksel İfade | Tipik Demiryolu Değeri | Kritik Sınır / Güvenlik Koşulu |
| :--- | :--- | :--- | :--- |
| Adezyon Sınırı | $F_{\max} = \mu_a m g$ | Kuru ray $\mu_a \approx 0{,}30$ | Islak/yapraklı rayda $\mu_a < 0{,}08$ |
| Pnömatik Basınç | $F = P \cdot A$ | Ana hat $5\text{ bar}$ (UIC) | Basınç kaybında otomatik acil fren |
| Elektriksel Güç | $V = IR,\; P = VI$ | $24\text{–}110\text{ V DC}$ kumanda | Kısa devre, izolasyon zayıflaması |
| Durma Mesafesi | $s = v^2 / (2a)$ | $a \approx 0{,}9\text{–}1{,}3\;\text{m/s}^2$ | Kızaklama ve tekerlek düzlük riski |
| Tekerlek–Ray Aralığı | Standart hat açıklığı | $1\,435\;\text{mm}$ | Bunden/flanş aşınma toleransları |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Raylı sistem araçlarının bakımında iş emri açılmasından aracın hatta verilmesine kadar izlenen süreç, izlenebilirlik ve 5S disipliniyle kapanan bir döngüdür. Boji revizyonu, aks rulman ölçümü, fren testi ve pantograf ayarları her zaman onaylı teknik dokümanlara göre kayıt altına alınır.

```mermaid
flowchart LR
    A["İş Emri & İSG / LOTO"] --> B["Şematik & Görsel Muayene"]
    B --> C["Kumpas / Multimetre / Profil Ölçümü"]
    C --> D["Bakım, Torklu Montaj & Kalibrasyon"]
    D --> E["Statik Fren & Fonksiyon Testi"]
    E --> F["5S Temizlik & Servise Teslim"]
    E -->|"Tolerans Dışı Bulgu"| C
```

---

## 4. Adım Adım Çözümlü Örnek: Tekerlek–Ray Frenleme Kuvveti, Disk Basıncı ve Durma Mesafesi

**Vaka Tanımı:** Kuru ray üzerinde ($\mu_a = 0{,}25$) $v = 108\;\text{km/saat}$ hızla seyreden bir kent içi raylı taşıtın toplam yüklü kütlesi $m = 40\;\text{ton} = 40\,000\;\text{kg}$ ve taşıt üzerinde toplam $8$ adet özdeş fren silindiri bulunmaktadır. Her bir fren silindirinin piston çapı $d = 200\;\text{mm}$ ($0{,}20\;\text{m}$), fren kaldıraç oranı $1{,}0$ ve fren diski-balata etkin sürtünme katsayısı ile mekanik aktarım verimi eşdeğer olarak toplam sistemde $F_{\text{fren}}$ üretmektedir. (a) Kaymadan elde edilebilecek maksimum frenleme kuvvetini ve yavaşlama ivmesini bulunuz. (b) Bu kuvvete ulaşmak için gereken eşdeğer fren silindiri toplam kuvvetini ve $P = 3{,}8\;\text{bar}$ basınçta tek bir silindirin ürettiği normal kuvveti hesaplayınız. (c) $a = 1{,}2\;\text{m/s}^2$ sabit yavaşlama varsayımıyla frenleme mesafesini ve ısıya dönüşen kinetik enerjiyi bulunuz ($g = 9{,}81\;\text{m/s}^2$).

**Adım 1 — Hız Dönüşümü ve Maksimum Adezyon Kuvveti:**
$$v = \frac{108}{3{,}6} = 30\;\text{m/s}$$
$$F_{\max} = \mu_a \cdot m \cdot g = 0{,}25 \times 40\,000 \times 9{,}81 = 98\,100\;\text{N} = 98{,}1\;\text{kN}$$
Kaymadan ulaşılabilecek kuramsal üst yavaşlama ivmesi $a_{\max} = \mu_a g = 0{,}25 \times 9{,}81 \approx 2{,}45\;\text{m/s}^2$ olur (konfor ve yolcu güvenliği nedeniyle servis freninde genellikle $1{,}0\text{–}1{,}3\;\text{m/s}^2$ tercih edilir).

**Adım 2 — Pascal İlkesiyle Tek Silindir Kuvveti:** Piston kesit alanı:
$$A = \frac{\pi d^2}{4} = \frac{\pi \times (0{,}20)^2}{4} \approx 0{,}03142\;\text{m}^2$$
$P = 3{,}8\;\text{bar} = 3{,}8 \times 10^5\;\text{Pa}$ uygulandığında tek silindir kuvveti:
$$F_{\text{sil}} = P \cdot A = 380\,000 \times 0{,}03142 \approx 11\,940\;\text{N} \approx 11{,}94\;\text{kN}$$
Sekiz silindirin toplam normal kuvveti $8 \times 11{,}94 = 95{,}52\;\text{kN}$ olup balata sürtünme katsayısı ($\mu_b \approx 0{,}35$) ve efektif disk/tekerlek yarıçap oranı üzerinden yatay fren kuvvetine çevrilir.

**Adım 3 — Durma Mesafesi ve Isıya Dönüşen Enerji:**
$$s = \frac{v^2}{2a} = \frac{30^2}{2 \times 1{,}2} = \frac{900}{2{,}4} = 375\;\text{m}$$
$$E_k = \frac{1}{2} m v^2 = \frac{1}{2} \times 40\,000 \times 30^2 = 18\,000\,000\;\text{J} = 18\;\text{MJ}$$

**Yorum:** Araç tek bir acil duruşta $18\;\text{MJ}$ mekanik enerjiyi birkaç saniye içinde ısı enerjisine dönüştürmektedir. Islak veya yapraklı rayda $\mu_a$ değeri $0{,}08$'e gerilerse $a_{\max} = 0{,}78\;\text{m/s}^2$ olur ve durma mesafesi $375\;\text{m}$'den yaklaşık $577\;\text{m}$'ye çıkar. Bu hesap, neden raylı sistemlerde sinyal blok uzunluklarının ve fren bakım toleranslarının en kötü hava koşuluna göre boyutlandırıldığını açıkça gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Yaygın kavram yanılgılarından ilki, "fren balatasına ne kadar fazla hava basıncı verilirse tren o kadar çabuk durur" inancıdır. Oysa frenleme kuvveti tekerlek–ray arasındaki adezyon sınırını ($\mu_a N$) aştığı anda tekerlekler kilitlenir; statik yuvarlanma sürtünmesi dinamik kayma sürtünmesine dönüştüğünden fren mesafesi **uzar** ve tekerlek yuvarlanma dairesinde kalıcı düzlük (flat spot) oluşur.

İkinci yanılgı, demiryolu ana fren hattında hava basıncının artmasının freni sıktığını sanmaktır. UIC tipi klasik otomatik havalı fren sistemlerinde normal işletimde hat basınçla doludur ($5\;\text{bar}$); hattaki basıncın **düşürülmesi** veya vagon bağlantısının kopması freni otomatik olarak devreye sokar. Bu ters mantık, "arıza hâlinde en güvenli duruma geçme" aksiyomunun klasik mühendislik uygulamasıdır. Üçüncü yanılgı ise "konik tekerlek profilinin yalnızca aşınmayı azaltmak için yapıldığı" düşüncesidir; gerçekte koniklik, bir aks setinin kurp (viraj) içinde dış ve iç raylardaki yol farkını mekanik olarak dengeleyerek diferansiyelsiz dönüş yapmasını sağlar.

---

## 6. Öz Değerlendirme Soruları

1. Aynı toplam kütleye sahip bir trende ıslak yapraklar nedeniyle $\mu_a$ değeri $0{,}30$'dan $0{,}10$'a düşerse maksimum kaymasız frenleme kuvveti nasıl değişir?  
   *İpucu:* $F_{\max} = \mu_a m g$ bağıntısında doğrusal oranı kurun.
2. Pnömatik fren sisteminin arıza-güvenli (fail-safe) çalışmasını basınç düşüşü senaryosu üzerinden açıklayınız.  
   *İpucu:* Hortum patladığında veya tren ayrıldığında kontrol valfinin nasıl tepki verdiğini tartışın.
3. Bir yardımcı $110\text{ V DC}$ aydınlatma ve kumanda hattında $R = 22\;\Omega$ eşdeğer yük bağlıysa akımı ve çekilen gücü hesaplayınız.  
   *İpucu:* $I = V/R$ ve $P = V \cdot I$ bağıntılarını kullanın.
4. Tekerlek yüzeyinde kızaklama kaynaklı bir düzlük (flat spot) oluşması ray ve aks rulmanları açısından hangi ikincil hasarları tetikler?  
   *İpucu:* Her turda oluşan darbe yüklerini ve titreşim frekansını değerlendirin.
5. Atölyede boji üzerindeki bir elektrikli sensöre veya fren hattına müdahale öncesi uygulanması gereken zorunlu LOTO adımlarını sıralayınız.  
   *İpucu:* Enerji kaynağı tespiti, kesme, kilitleme-etiketleme, birikmiş basınç boşaltma ve doğrulama adımlarını kapsayın.

---

## Kaynakça

1. Iwnicki, S., Spiryagin, M., Cole, C., & McSweeney, T. (2019). *Handbook of Railway Vehicle Dynamics* (2nd ed.). CRC Press.
2. Boylestad, R. L. (2016). *Introductory Circuit Analysis* (13th ed.). Pearson.
3. Esveld, C. (2001). *Modern Railway Track* (2nd ed.). MRT-Productions.
4. EN 13715 & UIC 540–547 Standartları. *Railway Applications — Wheelsets, Bogies and Braking Requirements*.
5. T.C. Millî Eğitim Bakanlığı. *Raylı Sistemler Teknolojisi Alanı — Teknik Resim, Ölçme ve Fren Sistemleri Modülleri*.
