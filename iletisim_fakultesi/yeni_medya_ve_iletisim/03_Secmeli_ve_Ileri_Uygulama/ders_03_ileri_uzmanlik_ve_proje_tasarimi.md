[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔍 OSINT Haber Doğrulama, Ağ Analitiği ve Çoklu-Medya Üretim Projesi

### *Yeni Medya ve İletişim · Kademe 03 Ders ve Uygulama Modülü*

> *“Yapay zekâ çağında gazeteciliğin ve stratejik iletişimin asıl değeri, içerik üretme hızından değil, doğrulama zincirinin şeffaflığından doğar.”* — **Bellingcat Doğrulama İlkesi**

---

## 1. İleri Uzmanlaşma Bağlamı ve Problem Uzayı

Dijital kamusal alanın algoritmik akışlar, otomatikleştirilmiş bot ağları ve üretken yapay zekâ içerikleriyle şekillendiği bir dönemde, yeni medya uzmanının görevi yalnızca ilgi çekici içerik üretmek değildir. Kademe 03, öğrenciyi pasif içerik tüketicisi veya temel muhabir konumundan çıkararak; açık kaynak verilerini çapraz doğrulayan, dijital manipülasyon kampanyalarını ağ bilimi yöntemleriyle tespit eden ve kamu yararına çalışan etkileşimli veri hikâyeleri üreten bir araştırmacı-üretici düzeyine taşır.

Bu aşamada dört temel uzmanlaşma hattı öne çıkar. **Açık kaynak araştırmacılığı (OSINT)**, kriz bölgelerinden, afet alanlarından veya protestolardan gelen görsel ve videoların coğrafi konumunu (*geolocation*), çekim zamanını (*chronolocation*) ve ilk yüklenme zincirini denetlenebilir kanıtlarla ortaya koyar. **Koordineli inorganik davranış (CIB) analizi**, eşzamanlı hashtag saldırılarını, kopya metin dağılımlarını ve yapay etkileşim kümelerini zaman serisi ile graf metrikleri üzerinden çözümler. **İnteraktif veri hikâyeciliği**, kamu verilerini (ulaşım, hava kalitesi, bütçe, eğitim veya deprem kayıtları) erişilebilir, kaydırıldıkça açıklayan (*scrollytelling*) haber dosyalarına dönüştürür. Son olarak **üretken yapay zekâ destekli editoryal iş akışları**, halüsinasyon riskini azaltan kaynaklı üretim (RAG) ve zorunlu insan onayı katmanlarıyla deşifre, çeviri ve özetleme süreçlerini hızlandırır.

| Odak Alanı | Temel Problem Uzayı | Öne Çıkan Yöntem ve Araç Yığını | Beklenen Somut Çıktı |
| :--- | :--- | :--- | :--- |
| **Açık Kaynak Araştırmacılığı (OSINT)** | Kriz ve afet görüntülerinin yer, zaman ve kaynak doğrulaması | `QGIS`, `Sentinel Hub`, `InVID/WeVerify`, `SunCalc`, `ExifTool` | Adım adım ekran görüntülü ve kanıt zincirli doğrulama dosyası |
| **Koordineli İnorganik Davranış** | Bot ağları, astroturfing ve eşzamanlı manipülasyon tespiti | `Python (pandas, NetworkX)`, `Gephi`, zaman serisi korelasyonu | Merkezilik/topluluk analizli ağ raporu ve görselleştirme |
| **İnteraktif Veri Hikâyeciliği** | Karmaşık kamu verisinin okura anlaşılır anlatımı | `D3.js`, `Observable`, `Datawrapper`, `Flourish`, `Tabula` | Yayınlanabilir, mobil uyumlu ve kaynak kodlu özel dosya |
| **Üretken AI Destekli Haber Odası** | Deşifre, arşiv tarama ve çok dilli özetlemede hız-güvenlik dengesi | `RAG`, `Whisper`, editoryal doğrulama ve *AI disclosure* protokolü | İnsan-onaylı, kaynak bağlantılı üretim hattı |

---

## 2. Doğrulama Zinciri ve Ağ Analitiği Temelleri

Açık kaynak doğrulamanın gücü, sonuca değil **sonucun yeniden üretilebilir olmasına** dayanır. Bir görüntü analizinde beş temel sütun birlikte sınanır: *kaynak* (ilk yükleyen hesap kimdir, geçmişi tutarlı mı?), *içerik* (görsel manipülasyon, AI artefaktı veya tersine görsel aramada eski tarihli eşleşme var mı?), *konum* (bina köşeleri, elektrik direkleri, yol açıları ve dağ silüetleri uydu görüntüsüyle çakışıyor mu?), *zaman* (gölge açıları ve boyları, hava durumu arşivleri ve `SunCalc` güneş azimutu iddiayla örtüşüyor mu?) ve *motivasyon* (içeriği yayan aktörün olası çıkar veya kampanya bağlantısı nedir?).

Ağ analitiğinde ise bir tartışma veya kampanyanın organik bir yurttaş tepkisi mi yoksa eşgüdümlü bir manipülasyon mu olduğunu anlamak için graf kuramından yararlanılır. Hesaplar düğüm ($V$), etkileşimler (yanıt, yeniden paylaşım, aynı bağlantıyı paylaşma) kenar ($E$) olarak modellendiğinde, *derece merkeziliği*, *aradalık merkeziliği* ve *topluluk modülaritesi* yapay yoğunlaşmaları görünür kılar. Özellikle bir grubun çok kısa bir zaman penceresi (örneğin 30 saniye) içinde neredeyse birebir aynı metinleri veya bağlantıları paylaşması, tek başına kesin suçlama kanıtı olmasa da derinlemesine inceleme gerektiren güçlü bir anomali sinyalidir.

---

## 3. Açık Kaynak Araç Yığını ve Tekrarlanabilirlik Kültürü

Modern veri gazeteciliği ve OSINT projelerinde ticari kara kutu araçlar yerine şeffaf ve topluluk tarafından denetlenen açık kaynak araçlar önceliklendirilir:

- **Doğrulama ve Coğrafi Konumlama:** `InVID / WeVerify` (anahtar kare çıkarımı ve tersine arama), `ExifTool` (dosya üstverisi inceleme), `SunCalc` (gölge ve güneş açısı hesabı), `QGIS` ve `Sentinel Hub` (uydu katmanları ve zamansal değişim kıyaslaması), `Bellingcat Online Investigation Toolkit`.
- **Veri Temizleme ve Ağ Çözümlemesi:** `Python` (`pandas`, `NetworkX`, `scikit-learn`), `Jupyter Notebook`, `Gephi` (görsel ağ haritalama), `Datasette` (aranabilir veri yayını), `Tabula` (PDF tablo çıkarımı).
- **Görselleştirme ve Çoklu-Medya Yayıncılık:** `Datawrapper`, `Flourish`, `D3.js`, `OBS Studio`, `Audacity / Reaper`.

```mermaid
flowchart LR
    DATA["Kamusal Ham Veri\n(TÜİK, Belediye, Uydu)"] --> CLEAN["Tekrarlanabilir Temizlik\n(Python / Jupyter)"]
    CLEAN --> VIZ["3+ Etkileşimli Grafik\n(Erişilebilir Renk ve Kaynakça)"]
    CLEAN --> FACT["Metodoloji ve Sınırlılıklar\nNotu (Açık Veri Deposu)"]
    VIZ --> PUB["Uzun Biçimli Multimedya\nÖzel Dosya Yayını"]
    FACT --> PUB
```

---

## 4. Adım Adım Vaka Uygulaması: Bir Kriz Görüntüsünün Coğrafi ve Zamansal Doğrulaması

**Senaryo:** *Bir sahil kentinde şiddetli fırtına sırasında büyük bir iskelenin çöktüğünü gösteren 18 saniyelik bir video, 15 Kasım 2025 günü saat 11.00'de “bugün sabah yaşandı” notuyla yayılır. Okurlardan gelen ihbar üzerine doğrulama ekibi göreve başlar.*

**Adım 1 — Anahtar Kare ve Tersine Görsel Arama:** Video `InVID / WeVerify` ile 2 saniyelik anahtar karelere ayrılır. Bu kareler birden fazla arama motorunda tersine görsel aramadan geçirildiğinde, aynı iskelenin farklı bir açıdan çekilmiş karesinin iki yıl önce yabancı bir haber sitesinde yayımlandığı görülür. Ancak açı birebir aynı olmadığından, ekip yalnızca bu eşleşmeyle yetinmez ve doğrulama zincirini tamamlar.

**Adım 2 — Üstveri ve İlk Yüklenme Kontrolü:** Sosyal medya platformları genellikle EXIF üstverisini sildiğinden `ExifTool` sonucunda kamera modeli görünmez; ancak dosya adlandırması ve çözünürlük yeniden sıkıştırma (ekran kaydı izi) videonun orijinal kaynak olmadığını gösterir. İlk yüklenme zaman damgaları tarandığında videonun aslında Kasım 2023 tarihli bir fırtına arşivinde paylaşıldığı tespit edilir.

**Adım 3 — Konum ve Gölge Doğrulaması (Geolocation & Chronolocation):** Videodaki kırmızı-beyaz deniz feneri, arkasındaki eğimli tepe ve iskelenin üçgen destek ayakları `QGIS` ve güncel uydu görüntülerinde eşleştirilerek koordinatlar belirlenir. Fenerin düşen gölge açısı güneş yönünü güneydoğudan değil güneybatıdan göstermektedir; `SunCalc` üzerinden 15 Kasım saat 09.30 simülasyonu çalıştırıldığında gölge yönü videoyla uyuşmaz. Aynı simülasyon öğleden sonra saat 15.10 civarına karşılık gelmektedir. Üstelik 15 Kasım sabahının yerel meteoroloji arşivinde bölgedeki rüzgâr hızı oldukça düşüktür.

**Adım 4 — Kanıt Raporunun Yayını:** Doğrulama ekibi yalnızca “Video sahtedir” demekle kalmaz; ham kareleri, eski haber bağlantısını, uydu eşleştirme işaretlerini, `SunCalc` gölge diyagramını ve meteoroloji tablosunu içeren açık metodoloji notunu yayımlar. Böylece okur sonucu kendi gözüyle denetleyebilir.

---

## 5. Bitirme Projesi ve Değerlendirme Rubriği

Kademe 03 bitirme projesi, öğrencinin toplumsal öneme sahip gerçek bir kamu verisini (kent içi hava kalitesi, toplu taşıma gecikmeleri, eğitim bütçesi dağılımı veya afet toplanma alanı erişilebilirliği) uçtan uca incelemesini gerektirir. Çıktı hem okunabilir bir uzun biçimli multimedya haber dosyası hem de kamuya açık bir metodoloji deposu içermelidir.

Değerlendirmede üç eksen belirleyicidir. **Veri dürüstlüğü** ekseninde yanıltıcı eksen kırpması (sıfırdan başlamayan sütun grafikler), korelasyonun nedensellik gibi sunulması ve seçici zaman aralığı kullanımı kesin hata sayılır. **Şeffaflık** ekseninde ham veri kaynağı, temizleme betiği, eksik gözlem sayısı ve metodolojik sınırlılıklar hakemin denetimine açık paylaşılır. **Anlatı kalitesi** ekseninde ise sayısal bulgular kuru bir rapor olarak bırakılmaz; somut bir insan deneyimi, erişilebilir renk paleti ve tutarlı görsel hiyerarşiyle bütünleştirilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Bu alandaki ilk yaygın yanılgı, **EXIF üstverisinin boş olmasını manipülasyon kanıtı** sanmaktır. Oysa WhatsApp, X, Instagram ve çoğu mesajlaşma/sosyal ağ platformu, gizlilik ve depolama gerekçesiyle yüklenen görsellerin üstverisini otomatik olarak temizler. Dolayısıyla üstveri yokluğu tek başına bir şey kanıtlamaz; yalnızca başka doğrulama katmanlarına geçilmesi gerektiğini bildirir.

İkinci yanılgı, **bir hesap kümesinin aynı anda aynı etiketi kullanmasını kesinlikle “bot ağı”** olarak damgalamaktır. Büyük bir deprem, maç sonucu veya kamuoyu açıklaması anında gerçek insanlar da aynı anda benzer tepkiler verir. Koordineli inorganik davranışı organik kitlesel tepkiden ayıran şey yalnızca eşzamanlılık değil; metin çeşitliliğinin düşüklüğü, yeni açılmış boş profillerin ağırlığı, tekrarlı bağlantı yönlendirmeleri ve insan dışı yayın ritimleridir.

Üçüncü yanılgı, **veri görselleştirmenin her zaman tarafsız** olduğu varsayımıdır. Hangi değişkenin grafiğe alındığı, hangi yılın başlangıç seçildiği ve eksenlerin nasıl ölçeklendiği, tek bir sayıyı bile değiştirmeden izleyicinin algısını tamamen terse çevirebilir. Bu nedenle veri gazetecisinin sorumluluğu, veriyi süslemek değil; belirsizliğini ve bağlamını dürüstçe görünür kılmaktır.

---

## 7. Öz Değerlendirme Soruları

1. Bir kriz videosunu doğrularken *tersine görsel arama*, *geolocation* ve *chronolocation* adımlarından hangisi hangi tür yanlış bilgiyi yakalamada daha etkilidir? *(İpucu: Yeniden bağlamlandırma, yanlış mekân, yanlış tarih/saat.)*
2. Açık kaynak verilerini temizlerken `Excel` içinde elle silme yapmak yerine tekrarlanabilir bir `Python`/`Jupyter` betiği yazmanın editoryal ve hukuki avantajı nedir? *(İpucu: Denetlenebilirlik, hata takibi ve tekzip/düzeltme güvencesi.)*
3. Ağ analizinde *derece merkeziliği* yüksek bir hesapla *aradalık merkeziliği* yüksek bir hesap arasındaki yapısal rol farkını açıklayınız. *(İpucu: Popüler kaynak vs. farklı topluluklar arası köprü.)*
4. Bir belediyenin hava kalitesi verisiyle hazırlanan etkileşimli haberde mutlaka belirtilmesi gereken iki metodolojik sınırlılık örneği yazınız. *(İpucu: İstasyon sayısı/konumu, eksik ölçüm saatleri, dönemsel ortalama.)*
5. Üretken yapay zekâ bir röportaj deşifresini özetlemek için kullanıldığında haber odasında neden *RAG* ve insan onayı zorunludur? *(İpucu: Halüsinasyon, bağlam kaybı ve alıntı sorumluluğu.)*

---

## Kaynakça

- **C. Silverman (Ed.)**, *Verification Handbook for Disinformation and Media Manipulation*, European Journalism Centre.
- **E. Higgins**, *We Are Bellingcat: Global Crime, Online Sleuths, and the Bold Future of News*, Bloomsbury.
- **A. Cairo**, *The Truthful Art: Data, Charts, and Maps for Communication*, New Riders.
- **J. Gray, L. Chambers & L. Bounegru**, *The Data Journalism Handbook*, O'Reilly Media (Açık Erişim).
- **M. E. J. Newman**, *Networks*, Oxford University Press.
- **S. Woolley & P. N. Howard**, *Computational Propaganda*, Oxford University Press.
