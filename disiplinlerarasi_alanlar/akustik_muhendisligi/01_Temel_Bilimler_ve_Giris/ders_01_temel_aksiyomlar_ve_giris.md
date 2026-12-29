[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Akustik Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Akustik Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Akustik Mühendisliği** disiplinini ayakta tutan fiziksel aksiyomları, dalga mekaniği yasalarını, psikoakustik temelleri ve mühendislik tasarım ilkelerini tanıtır. Ses, yalnızca kulağa ulaşan öznel bir duyum değil; elastik ortamda basınç ve parçacık hızı dalgalanmaları olarak yayılan, enerji taşıyan ve sınır koşullarına son derece duyarlı bir mekanik olgudur. Kademe 02–04 arasındaki oda akustiği, elektroakustik, gürültü kontrolü ve sayısal akustik modelleme derslerinin tamamı bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Akustik biliminin kökenleri, antik çağda Pisagor'un tel boyu ile perde arasındaki harmonik oranları gözlemlemesine kadar uzansa da modern kuramsal temeller XVII. ve XIX. yüzyıllarda sürekli ortamlar mekaniğinin gelişimiyle atılmıştır. Isaac Newton'un ses hızını izotermal sıkıştırılabilirlikle hesaplama girişimi, Pierre-Simon Laplace'ın sıkışma-seyrelme döngüsünün adyabatik olduğunu göstererek bu hatayı düzeltmesiyle büyük bir doğruluk kazanmıştır. Hermann von Helmholtz'un rezonans ve insan işitme fizyolojisi üzerine çalışmaları ile Lord Rayleigh'nin *The Theory of Sound* adlı başyapıtı, sesin matematiksel çözümlemesini sistemli bir mühendislik diline dönüştürmüştür.

XX. yüzyılın başında Wallace Clement Sabine, Harvard Üniversitesi'ndeki Fogg Sanat Müzesi amfisinin aşırı yankı sorununu çözerken hacim ile eşdeğer soğurma alanı arasındaki deneysel bağıntıyı keşfederek mimari akustiği nicel bir bilime kavuşturmuştur. Günümüzde akustik mühendisliği; konser salonu tasarımından otomobil kabini sessizliğine, tıbbi ultrason görüntülemeden su altı sonarlarına ve aktif gürültü engelleme (ANC) sistemlerine kadar çok geniş bir spektruma yayılmaktadır. Epistemolojik açıdan bu disiplin üç çekirdek ilkeye yaslanır:

- **İlk İlkelerden Sürekli Ortam Modellemesi:** Deneysel başparmak kurallarına (heuristiklere) körü körüne bağlı kalmak yerine kütle korunumu, momentum dengesi (Euler denklemi) ve hal denkleminin doğrusallaştırılmış sınırlarından hareket etmek.
- **Tekrarlanabilir Ölçüm ve Yankısız Doğrulama:** Her kuramsal öngörüyü kalibre edilmiş mikrofonlar, standart test sinyalleri (logaritmik sinüs taraması vb.) ve kontrollü sınır koşullarıyla (yankısız veya yankılı odalar) ölçülebilir belirsizlik aralıkları içinde sınamak.
- **İnsan Odaklılık, Sağlık ve Güvenlik Yönetişimi:** Enerji verimli ve estetik ses ortamlarını yalnızca fiziksel spektruma göre değil, işitme sağlığı sınırları (ISO/WHO maruziyet normları), konuşma anlaşılırlığı (STI) ve çevresel gürültü yönetmelikleriyle birlikte tasarlamak.

<!-- uaos:gorsel -->
![Anechoic chamber](../../../assets/lessons/anechoic_chamber.webp)

> **🔎 Kavram Odağı · Anechoic chamber** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Anechoic_chamber)
>
> *Görsel: Daniel Wong-McSweeney · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:360_anechoic_chamber_salford_university_uk.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Doğrusal akustik kuramı, ortam basıncındaki anlık değişimlerin ($\lvert p \rvert \ll P_0$) statik atmosfer basıncına göre çok küçük olduğu, viskoz ve ısıl kayıpların ihmal edildiği varsayımı altında inşa edilir. Bu koşullar sağlandığında süreklilik denklemi, doğrusallaştırılmış Euler momentum denklemi ve adyabatik hal denkleminin birleştirilmesi üç boyutlu **akustik dalga denklemini** verir:

$$\nabla^2 p - \frac{1}{c^2}\frac{\partial^2 p}{\partial t^2} = 0$$

Burada $p(\mathbf{r}, t)$ akustik basınç sapmasını ($\mathrm{Pa}$), $c = \sqrt{\gamma R T / M}$ ise ortamın ses hızını ($\mathrm{m/s}$) ifade eder. Deniz seviyesinde ve $20\,^\circ\mathrm{C}$ sıcaklıktaki kuru havada $c \approx 343\,\mathrm{m/s}$ değerindedir. Sıcaklığa bağlı değişim, ses dalgalarının açık havada kırılmasının ve kapalı mekanlarda oda kiplerinin kaymasının başlıca nedenidir. Tek bir harmonik bileşen için dalga boyu ($\lambda$), hız ve frekans ($f$) arasında $\lambda = c/f$ ilişkisi bulunur; $20\,\mathrm{Hz}$'de yaklaşık $17.15\,\mathrm{m}$ olan dalga boyu, $20\,\mathrm{kHz}$'de $1.7\,\mathrm{cm}$ düzeyine iner. Akustik mühendisliğinin en temel zorluklarından biri, insan işitme spektrumunun üç mertebe (on oktav) genişliğinde dalga boylarına sahip olmasıdır.

### Karakteristik Empedans ve Logaritmik Düzey Ölçekleri

Bir düzlem dalganın yayıldığı ortamda akustik basınç ile parçacık hızı ($u$) arasındaki oran **özgül akustik empedans** olarak tanımlanır: $Z_0 = \rho_0 c$. Oda sıcaklığında hava için $\rho_0 \approx 1.21\,\mathrm{kg/m^3}$ olduğundan $Z_0 \approx 415\,\mathrm{Rayl}$ ($\mathrm{Pa\cdot s/m}$) iken, su için yaklaşık $1.48\times 10^6\,\mathrm{Rayl}$ düzeyindedir. İki ortam arasındaki empedans uyumsuzluğu büyüdükçe, ses enerjisinin büyük bölümü arayüzden yansır; tıbbi ultrasonda jel kullanılmasının ve hoparlörlerde korna (horn) yapılarının tercih edilmesinin temel nedeni bu empedans eşleştirme gereksinimidir.

İnsan kulağı ses basıncını doğrusal değil yaklaşık logaritmik olarak algılar ve işitme eşiğinden ağrı eşiğine kadar yaklaşık altı mertebelik bir basınç dinamiğini işler. Bu nedenle fiziksel nicelikler desibel ($\mathrm{dB}$) ölçeğine dönüştürülür:

$$L_p = 20 \log_{10}\!\left(\frac{p_{\mathrm{rms}}}{p_{\mathrm{ref}}}\right), \qquad L_I = 10 \log_{10}\!\left(\frac{I}{I_{\mathrm{ref}}}\right)$$

Referans değerleri havada $p_{\mathrm{ref}} = 20\,\mu\mathrm{Pa}$ ve $I_{\mathrm{ref}} = 10^{-12}\,\mathrm{W/m^2}$ olarak standartlaştırılmıştır. Noktasal ve eşyönlü bir kaynaktan serbest alanda (örneğin yukarıdaki görselde gösterilen yankısız odada) yayılan küresel dalgaların şiddeti **ters kare yasasına** ($I = W / (4\pi r^2)$) uyar; bu da kaynağa olan uzaklık her iki katına çıktığında ses basınç düzeyinin yaklaşık $6\,\mathrm{dB}$ azalması anlamına gelir.

### Mimari Akustikte Sabine ve Eyring Yankılanma Yasaları

Kapalı bir hacimde doğrudan sesin yanı sıra duvarlardan, tavandan ve zeminden yansıyan çok sayıda dalga karmaşık bir yankı alanı oluşturur. Bir ses kaynağının kapatılmasından sonra ses enerji yoğunluğunun $60\,\mathrm{dB}$ (enerjinin milyonda birine) düşmesi için geçen süreye **yankılanma süresi** ($T_{60}$) denir. Homojen ve yaygın (difüz) ses alanı varsayımı altında Sabine formülü şu şekildedir:

$$T_{60} = 0.161\,\frac{V}{A}, \qquad A = \sum_{i} S_i \alpha_i$$

Burada $V$ oda hacmini ($\mathrm{m^3}$), $S_i$ yüzey alanını ($\mathrm{m^2}$), $\alpha_i \in [0, 1]$ ise ilgili frekanstaki soğurma katsayısını belirtir. Ortalama soğurma katsayısının $\bar{\alpha} > 0.25$ olduğu yüksek soğurmalı odalarda (örneğin kayıt stüdyolarında) Sabine formülü $T_{60}$ değerini olduğundan büyük tahmin etmeye başlar; bu noktada daha gerçekçi olan Eyring düzeltmesi $T_{60} = \frac{0.161 V}{-S \ln(1 - \bar{\alpha})}$ tercih edilir. Ayrıca düşük frekanslarda dalga boyu oda boyutlarıyla kıyaslanabilir hale geldiğinden difüz alan varsayımı çöker. Geometrik akustik ile dalga/kip (modal) bölgesi arasındaki sınırı **Schroeder frekansı** belirler: $f_S \approx 2000 \sqrt{T_{60}/V}$.

### Temel Fiziksel Nicelikler Karşılaştırması

| Fiziksel Nicelik | Sembol ve Birim | Kuramsal Anlamı | Tipik Ölçek / Değer (Hava, $20\,^\circ\mathrm{C}$) |
| :--- | :--- | :--- | :--- |
| **Akustik Basınç** | $p_{\mathrm{rms}}$ ($\mathrm{Pa}$) | Statik basınç üzerindeki etkin sapma | İşitme eşiği $20\,\mu\mathrm{Pa}$ – ağrı $20\,\mathrm{Pa}$ |
| **Ses Şiddeti** | $I$ ($\mathrm{W/m^2}$) | Birim alandan geçen ortalama akustik güç akısı | $10^{-12}$ – $1\,\mathrm{W/m^2}$ |
| **Özgül Empedans** | $Z_0 = \rho_0 c$ ($\mathrm{Rayl}$) | Ortamın akustik harekete karşı direnci | $\approx 415\,\mathrm{Pa\cdot s/m}$ |
| **Yankılanma Süresi** | $T_{60}$ ($\mathrm{s}$) | Ses düzeyinin $60\,\mathrm{dB}$ sönümlenme süresi | Stüdyo $0.3\,\mathrm{s}$ – konser $2.0\,\mathrm{s}$ |
| **Bilgi / Algı Sınırı** | $H(X)$ / $\mathrm{SNR}$ ($\mathrm{bit}$, $\mathrm{dB}$) | Kanal belirsizliği ve anlaşılırlık eşiği | Konuşma anlaşılırlığı için $\mathrm{SNR} \ge +15\,\mathrm{dB}$ |

---

## 3. Kavramsal Akustik Tasarım Akışı

Bir akustik mühendisi, ham bir mekân veya elektroakustik sistem problemini yalnızca simülasyon yazılımlarına emanet etmez; ilk ilkelerden başlayıp deneysel doğrulamaya uzanan kapalı bir geri bildirim döngüsü izler:

```mermaid
flowchart LR
    A["İlk İlkeler & Spektral Hedef"] --> B["Analitik Model (Dalga / Sabine)"]
    B --> C["Sayısal Simülasyon (FEM / Ray Tracing)"]
    C --> D["Ölçüm & Doğrulama (ISO 3382)"]
    D --> E["Psikoakustik & Güvenlik Onayı"]
    E -->|"Kalibrasyon & Revizyon"| A
```

---

## 4. Adım Adım Çözümlü Uygulama Örneği: Derslik Akustiği Tasarımı

**Problem:** Boyutları $10\,\mathrm{m} \times 8\,\mathrm{m} \times 5\,\mathrm{m}$ olan bir üniversite seminer salonunun $500\,\mathrm{Hz}$ bandındaki yankılanma süresi ($T_{60}$) değerlendirilmekte ve konuşma anlaşılırlığı için hedef $T_{60} = 0.65\,\mathrm{s}$ olarak belirlenmektedir. Mevcut yüzeylerin $500\,\mathrm{Hz}$ soğurma katsayıları şu şekildedir:
- Zemin (sert parke, $80\,\mathrm{m^2}$): $\alpha = 0.06$
- Tavan (boyalı beton, $80\,\mathrm{m^2}$): $\alpha = 0.02$
- Yan ve arka duvarlar (alçı sıva + cam, $180\,\mathrm{m^2}$): ortalama $\alpha = 0.04$
- Oturma ve donatı (sabit sıralar, eşdeğer ek soğurma): $A_{\mathrm{mob}} = 12\,\mathrm{m^2}$ Sabin

**Adım 1 — Hacim ve Mevcut Eşdeğer Soğurma Alanının Hesabı:**
Oda hacmi $V = 10 \times 8 \times 5 = 400\,\mathrm{m^3}$ ve toplam yüzey alanı $S = 2(10\cdot 8 + 10\cdot 5 + 8\cdot 5) = 340\,\mathrm{m^2}$'dir. Mevcut eşdeğer soğurma alanı:
$$A_0 = (80 \times 0.06) + (80 \times 0.02) + (180 \times 0.04) + 12 = 4.8 + 1.6 + 7.2 + 12 = 25.6\,\mathrm{m^2\ Sabin}$$

**Adım 2 — Mevcut Yankılanma Süresi ve Schroeder Frekansı:**
Ortalama soğurma katsayısı $\bar{\alpha}_0 = 25.6 / 340 \approx 0.075$ olup $0.25$'in oldukça altındadır; bu nedenle Sabine formülü güvenilir bir ilk yaklaşım sunar:
$$T_{60,0} = 0.161 \times \frac{400}{25.6} \approx 2.52\,\mathrm{s}$$
Bu değer konuşma için aşırı uzundur; önceki heceler sonraki heceleri maskeleyerek anlaşılırlığı hızla düşürür. Schroeder frekansı ise $f_S = 2000\sqrt{2.52 / 400} \approx 159\,\mathrm{Hz}$ bulunur; bu frekansın altında ayrı ayrı oda kipleri baskın olacaktır.

**Adım 3 — Gerekli Ek Soğurmanın ve Panel Alanının Belirlenmesi:**
Hedef $T_{60,\mathrm{hedef}} = 0.65\,\mathrm{s}$ için gereken toplam eşdeğer soğurma:
$$A_{\mathrm{hedef}} = 0.161 \times \frac{400}{0.65} \approx 99.1\,\mathrm{m^2\ Sabin}$$
Eklenmesi gereken soğurma miktarı $\Delta A = 99.1 - 25.6 = 73.5\,\mathrm{m^2}$ Sabin'dir. Eğer tavandaki boyalı beton yüzey ($\alpha_{\mathrm{eski}} = 0.02$) yerine $500\,\mathrm{Hz}$'de $\alpha_{\mathrm{yeni}} = 0.85$ değerine sahip asma akustik paneller yerleştirilirse, panel başına net kazanç $\Delta \alpha = 0.85 - 0.02 = 0.83$ olur. Bu durumda gereken toplam panel alanı:
$$S_{\mathrm{panel}} = \frac{73.5}{0.83} \approx 88.6\,\mathrm{m^2}$$

**Adım 4 — Mühendislik Yorumu ve Birim Kontrolü:**
Tavanın tamamı $80\,\mathrm{m^2}$ olduğundan tüm tavan kaplansa bile $80 \times 0.83 = 66.4\,\mathrm{m^2}$ ek soğurma sağlanır; kalan $7.1\,\mathrm{m^2}$ Sabinlik açık ise arka duvara monte edilecek $9\,\mathrm{m^2}$'lik yankı önleyici panellerle ($\alpha \approx 0.85$) kapatılabilir. Son durumda ortalama soğurma katsayısı $\bar{\alpha} = 99.1/340 \approx 0.29$ düzeyine ulaştığından, doğrulama aşamasında Eyring formülü çalıştırıldığında $T_{60,\mathrm{Eyring}} = \frac{0.161 \times 400}{-340 \ln(1 - 0.29)} \approx 0.55\,\mathrm{s}$ elde edilir. Yani yüksek soğurmalı hedefte Sabine'in muhafazakâr (biraz yüksek) tahmini göz önüne alınarak panel alanının yaklaşık $\%10$–$15$ azaltılması hem bütçeyi korur hem de mekânın "aşırı ölü" (boğuk) hissedilmesini önler. Birim kontrolünde $0.161$ sabiti ($\mathrm{s/m}$) ile $V/A$ ($\mathrm{m^3/m^2} = \mathrm{m}$) çarpımı doğrudan saniye ($\mathrm{s}$) vermektedir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Akustik sünger hem yalıtım hem soğurma sağlar"
Öğrencilerin ve uygulayıcıların en sık düştüğü hata, gözenekli soğurucu malzemeleri (melamin sünger, piramit köpük) ses yalıtım (izolasyon) malzemesi sanmaktır. **Soğurma**, oda içindeki yansıyan enerjiyi ısıl enerjiye çevirip $T_{60}$ süresini kısaltır; **yalıtım** (iletim kaybı, TL) ise duvarın kütle yasasına ($TL \propto 20\log_{10}(m f)$) ve çift cidarlı yapıdaki kütle-yay-kütle rezonansına dayanarak sesin komşu hacme geçmesini engeller. İnce ve hafif bir sünger, yüksek frekanslı çınlamayı bastırsa da düşük frekanslı komşu gürültüsünü neredeyse hiç durduramaz.

### Yanılgı 2: "İki adet 60 dB'lik kaynak yan yana gelirse 120 dB oluşur"
Desibel ölçeği logaritmik olduğundan düzeyler aritmetik olarak toplanamaz. Birbirleriyle ilişkisiz (inkoherent) ve eşit şiddetli iki kaynak aynı anda çalıştığında akustik enerji iki katına çıkar; bu da $10\log_{10}(2) \approx 3.01\,\mathrm{dB}$ artış demektir. Dolayısıyla iki $60\,\mathrm{dB}$ kaynak toplamda yaklaşık $63\,\mathrm{dB}$ üretir. Sadece tamamen eş fazlı (koherent) kaynaklarda basınçlar ikiye katlanarak $+6\,\mathrm{dB}$ tepe artışı (ve zıt faz noktalarında sönümleme) yaratır.

### Yanılgı 3: "Sabine formülü her oda geometrisinde ve her frekansta geçerlidir"
Sabine bağıntısı, enerjinin odaya homojen dağıldığı (difüz alan), soğurmanın duvarlara dengeli yayıldığı ve oda boyutlarının dalga boyundan çok büyük olduğu varsayımlarına dayanır. Uzun koridorlar, alçak tavanlı ofisler, tek duvarı tamamen soğurucu kaplanmış odalar veya Schroeder frekansının altındaki bas bölgesi bu varsayımları ihlal eder. Bu durumlarda analitik formüle güvenmek yerine ışın izleme (ray tracing) veya sonlu elemanlar yöntemi (FEM) gerekir.

### Yanılgı 4: "Ölçülen düz frekans yanıtı (dB) her zaman en iyi işitsel kaliteyi verir"
İnsan kulağının frekans duyarlılığı sabit değildir; eşit gürlük eğrileri (ISO 226) düşük ve çok yüksek frekanslarda kulağın orta frekanslara ($2$–$5\,\mathrm{kHz}$) göre belirgin biçimde daha az duyarlı olduğunu gösterir. Bu yüzden mutlak ses basıncını gösteren $\mathrm{dBZ}$ (ağırlıksız) yerine orta-düşük düzeylerde insan kulağını yaklaşık modelleyen $\mathrm{dBA}$ ağırlıklandırması kullanılır; ancak yüksek enerjili düşük frekanslı gürültülerde $\mathrm{dBA}$ riski düşük gösterebileceğinden $\mathrm{dBC}$ ve oktav bant spektrumu birlikte raporlanmalıdır.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Akustik Mühendisliği* için basınç, parçacık hızı, empedans, yansıma, soğurma, kırınım, $T_{60}$, Schroeder frekansı, $\mathrm{dBA}$, ters kare yasası, kütle yasası ve STI dâhil en az 12 kavramı neden-sonuç oklarıyla tek sayfada ilişkilendirin.
2. **İlk İlkeler Çözümlemesi:** Yukarıdaki örnekte verilen sınıfın en uzun ($10\,\mathrm{m}$) ve en kısa ($5\,\mathrm{m}$) eksenleri boyunca ilk üç eksenel oda kipinin frekanslarını ($f_n = n c / 2L$) hesaplayıp Schroeder frekansıyla karşılaştırın.
3. **Başlangıç Problemi:** Serbest alanda $1\,\mathrm{m}$ uzaklıkta $90\,\mathrm{dB}$ üreten bir endüstriyel pompadan $8\,\mathrm{m}$ uzaklıktaki ses basınç düzeyini ve bu kaynağın yanına özdeş ikinci bir pompa eklendiğinde oluşacak toplam düzeyi adım adım hesaplayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynaklardan birinin dalga denklemi veya oda akustiği bölümünü okuyup 300 kelimelik eleştirel bir özet çıkarın; varsayımların kırıldığı gerçek dünya durumlarını vurgulayın.

---

## 7. Öz Değerlendirme Soruları

1. **Doğrusal akustik dalga denklemi hangi temel fiziksel varsayımlar altında geçerlidir ve çok yüksek basınç düzeylerinde ($\ge 140\,\mathrm{dB}$) hangi olgu baskın hale gelir?**  
   *İpucu:* Küçük genlikli adyabatik sıkışma-seyrelme ve viskozite ihmalini düşünün; yüksek genlikte doğrusal olmayan dalga dikleşmesi ve şok dalgaları oluşur.
2. **Hava ile su arasındaki yüksek özgül akustik empedans farkı, sesin arayüzden iletimini nasıl etkiler?**  
   *İpucu:* Dik gelişte yansıma katsayısı $R = \left(\frac{Z_2 - Z_1}{Z_2 + Z_1}\right)^2$ bağıntısını kullanarak enerjinin neredeyse tamamının (%99.9'a yakınının) yansıdığını doğrulayın.
3. **Aynı hacme sahip iki odadan birinin ortalama soğurma katsayısı $0.08$, diğerinin $0.45$ ise hangi durumda Sabine ve Eyring formülleri birbirinden belirgin biçimde sapar?**  
   *İpucu:* $\bar{\alpha} \to 1$ sınırında Sabine sonlu bir $T_{60}$ verirken Eyring'deki $-\ln(1-\bar{\alpha})$ terimi sıfıra yaklaşır.
4. **İki özdeş ve ilişkisiz akustik kaynağın $8\,\mathrm{m}$'de yarattığı düzey $72\,\mathrm{dB}$ ise tek bir kaynağın aynı noktadaki düzeyi kaç desibeldir?**  
   *İpucu:* İlişkisiz iki eşit kaynağın enerjisi toplamın yarısıdır; $10\log_{10}(2) \approx 3\,\mathrm{dB}$ çıkarma yapın.
5. **Bir gürültü ölçümünde yalnızca $\mathrm{dBA}$ değeri raporlamak neden özellikle düşük frekanslı endüstriyel makine analizinde yanıltıcı olabilir?**  
   *İpucu:* A-ağırlık filtresi $63\,\mathrm{Hz}$ ve altındaki enerjiyi çok güçlü bastırır; bu yüzden $\mathrm{dBC}$ veya $1/3$ oktav spektrumu gerekir.

---

## Kaynakça

- **L. E. Kinsler, A. R. Frey, A. B. Coppens & J. V. Sanders** — *Fundamentals of Acoustics* (4. Baskı, Wiley): Dalga denklemi, empedans ve ışıma kuramının standart referansı.
- **H. Kuttruff** — *Room Acoustics* (6. Baskı, CRC Press): Kapalı hacimlerde kip analizi, yankılanma modelleri ve difüz alan kuramı.
- **L. L. Beranek & T. J. Mellow** — *Acoustics: Sound Fields, Transducers and Vibration* (2. Baskı, Academic Press): Elektroakustik, dönüştürücüler ve ölçüm metodolojisi.
- **F. A. Everest & K. C. Pohlmann** — *Master Handbook of Acoustics* (7. Baskı, McGraw-Hill): Uygulamalı oda akustiği, soğurucu ve yalıtım tasarımı.
- **ISO 3382-1 & ISO 3382-2** — *Acoustics — Measurement of room acoustic parameters*: Performans salonları ve sıradan odalarda deneysel ölçüm standartları.
