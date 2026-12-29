[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Stratejik Hammadde Ekonomisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Stratejik Hammadde Ekonomisi · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Stratejik Hammadde Ekonomisi** disiplinini ayakta tutan iktisadi, jeopolitik ve değerleme aksiyomlarını tanıtır. Kademe 02–04 arasındaki tüm kritik mineral tedarik zincirleri (lityum, kobalt, nikel, bakır, nadir toprak elementleri), fiyat oynaklığı, madencilik proje değerlemesi ve geri dönüşüm (*kentsel madencilik*) dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Hammadde güvenliği tarihsel olarak 20. yüzyılda petrol ve kömür ekseninde şekillenmiş; 1973 petrol krizi enerji tedarikinde yoğunlaşmanın makroekonomik şok gücünü tüm dünyaya göstermiştir. 21. yüzyılda ise enerji dönüşümü (bataryalar, rüzgâr türbinleri, güneş panelleri), yarı iletkenler ve savunma elektroniği, stratejik ağırlığı **fosil yakıtlardan kritik minerallere** kaydırmıştır. Bir elektrikli araç konvansiyonel bir araca kıyasla kat kat daha fazla lityum, bakır, nikel ve nadir toprak elementi gerektirir.

Bir hammaddeyi “stratejik” veya “kritik” yapan iki boyut vardır: **(1) ekonomik ve teknolojik önem** (ikame edilebilirliğin düşüklüğü) ve **(2) tedarik riski** (coğrafi yoğunlaşma, rafinasyon tekeli, ihracat kısıtları, uzun maden açılış süreleri). Bu disiplin; mikroekonomik kıtlık kuramını, proje değerleme matematiğini ve jeopolitik tedarik dayanıklılığını aynı analitik çatıda birleştirir.

---

## 1. Epistemik Çekirdek İlkeler

- **Teşvikler ve Fırsat Maliyeti:** Üretici ülke, madencilik şirketi, rafinasyon merkezi ve alıcı sanayi arasındaki stratejik etkileşimleri, telif/vergi teşviklerini ve ikame tepkilerini birlikte okumak.
- **Denge ve Nakit Akışı Gerçekçiliği:** Madencilik ve rafinasyon projelerini yalnızca kaynak rezerv tonajıyla değil; tenör (*ore grade*), enerji-su maliyeti, çevresel izin süresi ve risk-ayarlı serbest nakit akışıyla (NPV) değerlendirmek.
- **Nedensel Çıkarım ve Döngü Analizi:** Emtia süper-döngülerini kısa vadeli spekülatif oynaklıktan ayırmak; stok, kapasite gecikmesi (*lag*) ve talep esnekliğini ekonometrik olarak modellemek.
- **Çıkarım ve Rafinasyon Ayrımı:** Bir madenin coğrafi olarak yaygın olması tedarik güvenliği anlamına gelmez; küresel darboğaz çoğu zaman madencilikten ziyade **yüksek saflıkta kimyasal rafinasyon ve işleme** aşamasındadır.

<!-- uaos:gorsel -->
![Lityum](../../../assets/lessons/lithium.webp)

> **🔎 Kavram Odağı · Lityum** — Lityum, sembolü Li atom numarası 3 olan kimyasal elementtir. Periyodik tabloda 1. grupta alkali metal olarak bulunur ve yoğunluğu en düşük olan metaldir. Lityum, yüksek reaktifliğinden dolayı doğada saf hâlde bulunmaz. Yumuşak ve gümüşümsü beyaz metaldir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Lityum)
>
> *Görsel: AdvancedTinkering · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Purified_lithium_in_an_ampoule_under_argon,_dark_background.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Net Bugünkü Değer (NPV) ve Madencilik Proje Değerlemesi
Uzun ömürlü (10–25 yıl) maden ve rafinasyon yatırımlarında başlangıç sermaye harcaması ($CAPEX$) ile gelecekteki serbest nakit akışlarının iskonto edilmiş toplamı:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}$$

### Fisher Denklemi ve Hotelling Kuralı
Nominal faiz ($i$), reel faiz ($r$) ve beklenen enflasyon ($\pi^e$) dengesi:

$$1 + i = (1 + r)(1 + \pi^e)$$

Yenilenemeyen bir kaynağın ideal rekabetçi piyasada kaynak rantının (fiyat eksi marjinal çıkarım maliyeti, $P_t - c$) zaman içinde **reel faiz oranı ($r$) kadar** artacağını öngören temel kıtlık yasası **Hotelling Kuralı**dır:

$$\frac{\dot{P}_t - \dot{c}_t}{P_t - c_t} = r$$

### Herfindahl–Hirschman Yoğunlaşma Endeksi (HHI)
Bir kritik mineralin üretim veya rafinasyonundaki coğrafi/kurumsal tekel riskini ölçmek için ülkelerin yüzde piyasa paylarının ($s_i$) kareler toplamı kullanılır:

$$\mathrm{HHI} = \sum_{i=1}^{N} s_i^2 \quad (0 < \mathrm{HHI} \le 10\,000)$$

Genel uygulama eşikleri: $\mathrm{HHI} < 1\,500$ rekabetçi/dağıtık, $1\,500\text{–}2\,500$ orta yoğunlaşma, **$> 2\,500$ yüksek yoğunlaşma (kritik tedarik riski)**.

### Doğrusal Regresyon (OLS) ve Talep Esnekliği
Fiyat ve GSYİH/üretim değişkenlerinin talep üzerindeki ampirik etkisi ekonometrik olarak tahmin edilir:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

| Stratejik Mineral | Ana Kullanım Alanı | Tipik Darboğaz Aşaması | İkame / Geri Dönüşüm Zorluğu |
| :--- | :--- | :--- | :--- |
| **Lityum (Li)** | EV bataryaları, şebeke depolama | Kimyasal rafinasyon (LiOH / $\text{Li}_2\text{CO}_3$) | Düşük kısa vadeli ikame; geri dönüşüm hızla gelişiyor |
| **Bakır (Cu)** | Elektrifikasyon, şebeke, motorlar | Düşen maden tenörü, uzun izin süresi | Alüminyum kısmi ikame; yüksek geri dönüşüm |
| **Kobalt (Co)** | Yüksek enerji yoğunluklu katotlar | Madencilik yoğunlaşması ve ESG riski | LFP katotlarla kimyasal ikame mümkün |
| **Nadir Toprak (REE)** | Kalıcı mıknatıslar (NdFeB), savunma | Ayrıştırma ve çevre yükü yüksek rafinasyon | Yüksek performans kaybı olmadan ikamesi zor |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Ekonomik / Finansal Soru"] --> B["Kuramsal Model & Veri"]
    B --> C["Tablo / Ekonometrik Analiz"]
    C --> D["Senaryo & Duyarlılık Testi"]
    D --> E["Risk-Ayarlı Karar Önerisi"]
    E -->|"Performans İzleme"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Tedarik Riski / NPV Atölyesi

**Problem:** İki parçalı bir stratejik hammadde değerlendirmesi yapınız:
1. Bir kritik mineralin küresel **rafinasyon** pazar payları: Ülke A %68, Ülke B %14, Ülke C %8, Ülke D %5 ve diğer 5 küçük ülke %1'er paya sahiptir. Piyasanın **HHI** yoğunlaşma endeksini hesaplayıp risk düzeyini sınıflandırınız.
2. Bir lityum geri dönüşüm tesisi için başlangıç yatırımı $CF_0 = -100\ \text{milyon USD}$ olup sonraki 3 yıl boyunca sırasıyla $CF_1 = +45$, $CF_2 = +50$ ve $CF_3 = +45\ \text{milyon USD}$ nakit akışı beklenmektedir. Reel iskonto oranı $r = \%12$ iken projenin **NPV** değerini hesaplayınız.

**Adım 1 — HHI Yoğunlaşma Endeksi Hesabı:**

$$\mathrm{HHI} = 68^2 + 14^2 + 8^2 + 5^2 + 5 \times (1^2) = 4\,624 + 196 + 64 + 25 + 5 = \mathbf{4\,914}$$

$\mathrm{HHI} = 4\,914 \gg 2\,500$ olduğundan pazar **aşırı yoğunlaşmış ve yüksek jeopolitik riskli** sınıftadır. Tek bir ülkedeki ihracat kotası veya lojistik kesinti küresel fiyat şokuna yol açabilir.

**Adım 2 — Geri Dönüşüm Tesisi NPV Hesabı:**
- $t=0$: $-100.00\ \text{M USD}$
- $t=1$: $45 / (1.12)^1 = 40.18\ \text{M USD}$
- $t=2$: $50 / (1.12)^2 = 50 / 1.2544 \approx 39.86\ \text{M USD}$
- $t=3$: $45 / (1.12)^3 = 45 / 1.4049 \approx 32.03\ \text{M USD}$

$$\mathrm{NPV} = -100.00 + 40.18 + 39.86 + 32.03 = \mathbf{+12.07\ \text{milyon USD}}$$

**Adım 3 — Stratejik Yorum:**
Proje finansal olarak pozitiftir ($\mathrm{NPV} > 0$). Ancak hammadde fiyatları yüksek oynaklık gösterdiğinden, yalnızca tek baz fiyat varsayımıyla yatırım onaylanmamalı; %20 fiyat düşüşü ve uzun vadeli alım garantisi (*offtake*) senaryoları test edilmelidir. Ayrıca yerel geri dönüşüm, yüksek HHI riskine karşı **stratejik sigorta primi** sağlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Rezervler Bitecek” (Mutlak Tükenme) Yanılgısı:** Ekonomik anlamda madenler nadiren fiziksel olarak sıfırlanır. Fiyat yükseldikçe daha düşük tenörlü yataklar, derin sahalar, ikame teknolojiler ve geri dönüşüm devreye girer (*dinamik rezerv kavramı*).
2. **“Yüksek Fiyat Her Zaman Daha İyi Yatırım Getirisi Sağlar” Yanılgısı:** *Yüksek fiyatın ilacı yüksek fiyattır* — talep tahribatı ve kimyasal ikame (ör. yüksek kobalt fiyatının LFP bataryalara geçişi hızlandırması) birkaç yıl içinde arz fazlası yaratabilir.
3. **Madencilik Payı = Rafinasyon Payı Yanılgısı:** Bir ülke küresel cevher üretiminin %50'sine sahip olsa da işleme tesisleri başka ülkedeyse tedarik zinciri bağımlılığı devam eder.
4. **Sadece Maliyet Tablosuna Bakmak (ESG Körlüğü):** Çevre, su kullanımı, iş güvenliği ve yerel topluluk izni (*social license to operate*) ihmal edildiğinde projeler ruhsat iptali veya boykot riskiyle durur.

---

## 6. Öz Değerlendirme Soruları

1. Ülke A'nın pazar payı %68'den %40'a inip bu %28'lik pay Ülke B (%28), C (%20) ve D (%12) arasında dağılırsa HHI değeri nasıl değişir?
   *İpucu: $40^2 + 28^2 + 20^2 + 12^2$ toplamını hesaplayıp ilk durumla karşılaştırınız.*
2. Hotelling kuralının gerçek dünyada çoğu emtia fiyatında uzun dönemli tekdüze artış üretmemesinin iki temel nedeni nedir?
   *İpucu: Yeni rezerv keşifleri ve çıkarım/ikame teknolojilerindeki gelişmeleri açıklayınız.*
3. Yukarıdaki geri dönüşüm projesi NPV analizinde risk primi artıp iskonto oranı $r = \%18$ olsaydı proje hâlâ kabul edilir miydi?
   *İpucu: Her yılın nakit akışını $(1.18)^t$ ile bölerek yeniden toplayınız.*
4. Bir pil üreticisinin hammadde fiyat şoklarına karşı kullanabileceği iki finansal veya operasyonel korunma (*hedging*) stratejisi nedir?
   *İpucu: Uzun vadeli *offtake* sözleşmeleri, vadeli işlemler ve kimyasal esneklikten yararlanınız.*
5. “Kentsel madencilik” (elektronik atık ve ömrünü tamamlamış batarya geri dönüşümü) neden stratejik bağımlılığı tek başına ilk yılda sıfırlayamaz?
   *İpucu: Hızlı büyüyen talep ile ürünlerin 8–15 yıllık kullanım ömrü arasındaki zaman gecikmesini tartışınız.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Stratejik Hammadde Ekonomisi* için en az 12 temel kavramı (kritik mineral, HHI, Hotelling kuralı, NPV, tenör, rafinasyon darboğazı, offtake, ikame, kentsel madencilik, ESG, emtia döngüsü, dinamik rezerv) neden-sonuç oklarıyla görselleştirin.
2. **HHI Karşılaştırması:** Kendi seçeceğiniz iki kritik mineral için (ör. lityum vs. bakır veya nadir topraklar) güncel veya temsili ülke paylarıyla HHI hesaplayın.
3. **Duyarlılık Testi:** Yukarıdaki NPV örneğinde nakit akışlarının her yıl %15 düştüğü olumsuz senaryoyu hesaplayıp başabaş noktasını yorumlayın.
4. **Eleştirel Literatür Özeti:** IEA *Global Critical Minerals Outlook* raporunun yönetici özetinden veya kaynakçadaki eserlerden 300 kelimelik eleştirel özet çıkarın.

---

## Kaynakça

- **G. N. Mankiw** — *Principles of Economics*, Cengage.
- **R. A. Brealey, S. C. Myers & F. Allen** — *Principles of Corporate Finance*, McGraw Hill.
- **J. M. Wooldridge** — *Introductory Econometrics*, Cengage.
- **J. C. Hull** — *Options, Futures, and Other Derivatives*, Pearson.
- **H. Hotelling** — *The Economics of Exhaustible Resources*, Journal of Political Economy (1931).
- **IEA (International Energy Agency)** — *Global Critical Minerals Outlook*.
