[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📊 Antrenman Planlama, GPS Yük İzleme ve Futbol Analitiği

### *Futbol Bilimi · Kademe 02 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi geliştiremezsiniz; ancak her ölçtüğünüz şey de önemli değildir.”* — **Spor Bilimi İlkesi**

Modern futbol bilimi, sezgisel saha gözlemini yüksek frekanslı izleme teknolojileri, egzersiz fizyolojisi ve istatistiksel modelleme ile birleştiren disiplinler arası bir karar destek sistemidir. Bir teknik ekibin hafta içi yükünü doğru planlayabilmesi, maç günü yüksek hızlı koşu kapasitesini zirveye taşırken yumuşak doku sakatlık riskini düşük tutabilmesine bağlıdır. Bu ders modülü; taktik periyodizasyondan GPS tabanlı dış/iç yük metriklerine, küçük alan oyunlarının (*SSG*) fizyolojik kalibrasyonundan beklenen gol (*xG*) ve mekânsal kontrol (*Pitch Control*) modellerine kadar çekirdek kuramı uygulamalı araçlarla bütünleştirir.

---

## 1. Haftalık Çekirdek Müfredat Planı (14 Hafta)

Aşağıdaki 14 haftalık yapı, kuramsal dersleri laboratuvar analizleri ve saha verisi değerlendirmeleriyle eşleştiren tam dönemlik bir müfredat akışı sunar:

| Hafta | Alan | İşlenecek Çekirdek Konular | Uygulama Çıktısı |
| :---: | :--- | :--- | :--- |
| **1–2** | Periyodizasyon | Taktik periyodizasyon (Frade), maç günü (MD-4 … MD+1) yapısı | Haftalık mikro döngü planı |
| **3–4** | Kuvvet & Güç | Squat, Nordic hamstring, pliometri, hız-kuvvet profili | Bireysel kuvvet programı |
| **5–6** | GPS & Yük İzleme | HSR, sprint, ivmelenme/yavaşlama, ACWR, EWMA | Takım yük raporu |
| **7–8** | Küçük Alan Oyunları | Oyuncu sayısı ve alan boyutunun fizyolojik etkisi | SSG yük karşılaştırması |
| **9–10** | Olay Verisi Analitiği | xG modeli, şut haritaları, pas ağları | Lojistik regresyon xG modeli |
| **11–12** | Takip Verisi Analitiği | Pitch control, savunma blok kompaktlığı, EPV | Mekânsal kontrol görselleştirmesi |
| **13–14** | Sakatlık Önleme & Dönüş | Hamstring/ACL risk faktörleri, sahaya dönüş (RTP) protokolü | RTP karar algoritması |

### 1.1 Haftalık Mikro Döngü (MD-6 … MD+1) Yük Dağılımı

Profesyonel futbolda tek maçlık haftalarda antrenman yükü, oyun modelinin gerektirdiği taktik ilkeler ile fizyolojik toparlanma penceresi arasında **yatay dönüşüm** (*horizontal alternation*) ilkesiyle paylaştırılır:

| Gün | Ana Odak | Tipik GPS Mesafe / HSR | İvmelenme / Yavaşlama | Fizyolojik Hedef |
| :---: | :--- | :--- | :--- | :--- |
| **MD+1** | Toparlanma / Telafi | Oynamayan: yüksek; oynayan: düşük | Düşük (rejenerasyon) | Kas hasarını ve yorgunluğu azaltmak |
| **MD+2** | İzin / Mobilite | Dinlenme | — | Glikojen yenileme ve uyku |
| **MD-4** | Kuvvet (Güç / Basınç) | Orta (alan dar, ~4–5 km) | Çok yüksek ($>3\,\mathrm{m/s^2}$) | Patlayıcı kuvvet ve eksantrik frenleme |
| **MD-3** | Dayanıklılık (Geniş Alan) | En yüksek (~7–8 km, HSR yüksek) | Orta | Aerobik kapasite ve geçiş hızı |
| **MD-2** | Hız / Reaksiyon | Orta-düşük (sprint maruziyeti) | Orta (yüksek tepe hız) | Maksimum hız ($>90\%\,V_{\max}$) koruması |
| **MD-1** | Aktivasyon / Duran Top | Düşük (~3–4 km) | Düşük-orta | Nöromusküler tazelik ve taktik netlik |

<!-- uaos:gorsel -->
![Diziliş](../../../assets/lessons/formation_association_football.webp)

> **🔎 Kavram Odağı · Diziliş** — Futbolda diziliş, oyuncuların sahadaki pozisyonlarının ne şekilde olduğunu tanımlayan terim. Takımlar, oyun tarzlarına göre çeşitli dizilişler gerçekleştirmektedirler. Futboldaki dizilişleri tanımlamak için, oyuncuların sahanın boylamasına yer aldıkları pozisyonlar göz önünde bulundurulur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Dizili%C5%9F)
>
> *Görsel: Unknown authorUnknown author · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Leaflet_advert_for_blackburn_rovers_match-1887.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Yapı: Yük Metrikleri, xG Lojistik Modeli ve Pitch Control

### 2.1 İç ve Dış Yük Dengesi ile EWMA Tabanlı Akut/Kronik Yük Oranı
GPS cihazları ($10$–$25\,\mathrm{Hz}$) sporcunun **dış yükünü** (toplam mesafe, yüksek hızlı koşu `HSR` $>19{,}8\,\mathrm{km/sa}$, sprint $>25{,}2\,\mathrm{km/sa}$, ivmelenme ve yavaşlama sayısı) kaydeder. **İç yük** ise bu uyarana organizmanın verdiği fizyolojik yanıtı ifade eder; en yaygın pratik gösterge oturum algılanan zorluk derecesidir ($\mathrm{sRPE} = \mathrm{RPE}_{1\text{–}10} \times \text{Süre (dk)}$).

Yük artışındaki ani sıçramaları izlemek için klasik kayan ortalama (ACWR) yerine yakın zamana daha fazla ağırlık veren **Üstel Ağırlıklı Hareketli Ortalama (EWMA)** modeli tercih edilir:

$$\mathrm{EWMA}_{\text{bugün}} = \mathrm{Yük}_{\text{bugün}} \cdot \lambda_a + (1 - \lambda_a)\cdot \mathrm{EWMA}_{\text{dün}}, \qquad \lambda_a = \frac{2}{N + 1}$$

Tipik olarak akut pencere $N=7$ gün ($\lambda = 0{,}25$) ve kronik pencere $N=28$ gün ($\lambda \approx 0{,}069$) alınır. Ancak ACWR tek başına bir “sakatlık kâhini” olarak değil, yük sıçramalarını bağlam içinde okumaya yarayan uyarı bayrağı olarak kullanılmalıdır.

### 2.2 Beklenen Gol (xG) Lojistik Regresyonu
Şutun gole dönüşme olasılığı, kaleye uzaklık $d$, kale açısı $\theta$, şut tipi (ayak/kafa), savunma baskısı ve asisti üreten pasın niteliği gibi özelliklerle modellenir:

$$xG = P(\text{Gol} \mid d, \theta) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 d + \beta_2 \theta)}}$$

Kale açısı, şut noktasından iki direğe çizilen doğrular arasındaki açıdır; kale genişliği $7{,}32\,\mathrm{m}$ için açı büyüdükçe xG log-olasılık oranında yükselir. **Pitch Control** modelleri ise optik veya GPS takip verisiyle her $(x,y)$ saha hücresine iki takımdan hangisinin top daha erken ulaşacağını zamana bağlı olasılık alanları halinde hesaplar; **EPV** (*Expected Possession Value*) bu kontrol alanlarını gol olasılığıyla çarparak topsuz koşuların değerini ölçer.

```mermaid
flowchart LR
    GPS["GPS / Takip Verisi\n(10–25 Hz)"] --> LOAD["Fiziksel Yük Metrikleri\n(HSR, Sprint, EWMA)"]
    EVT["Olay Verisi\n(Pas, Şut, Müdahale)"] --> MOD["Analitik Modeller\n(xG, EPV, Pitch Control)"]
    LOAD --> DEC["Teknik Ekip Kararı\n(Kadro, Yük, Taktik)"]
    MOD --> DEC
```

---

## 3. Analitik Laboratuvar: Python ile Geometrik xG Hesabı

Aşağıdaki betik şut konumundan kale açısını hesaplar ve basitleştirilmiş katsayılarla xG tahmin eder:

```python
import math

KALE_GENISLIK = 7.32  # metre

def kale_acisi(x, y):
    # x: kale çizgisine uzaklık, y: kale merkezinden yatay sapma (metre)
    a = math.atan2(KALE_GENISLIK * x, x**2 + y**2 - (KALE_GENISLIK / 2) ** 2)
    return a if a > 0 else a + math.pi

def xg(x, y, b0=-1.20, b_mesafe=-0.11, b_aci=1.60):
    d = math.hypot(x, y)
    z = b0 + b_mesafe * d + b_aci * kale_acisi(x, y)
    return 1 / (1 + math.exp(-z))

for ad, (x, y) in {"Penaltı noktası": (11, 0), "Ceza sahası köşesi": (16.5, 15), "Uzak mesafe": (28, 5)}.items():
    print(f"{ad:20s}: açı={math.degrees(kale_acisi(x, y)):5.1f}°  xG={xg(x, y):.3f}")
```

**Çalıştırma ve Yorumlama Adımları:**
1. **Penaltı noktası $(11, 0)$:** $d = 11{,}0\,\mathrm{m}$, $\theta \approx 36{,}8^\circ$ ($0{,}642\,\mathrm{rad}$) için $z = -1{,}20 - 1{,}21 + 1{,}03 = -1{,}38$ bulunur; bu basitleştirilmiş açık oyun katsayılarıyla $xG \approx 0{,}20$ düzeyindedir. (Gerçek penaltı vuruşlarında kaleci dışı baskı sıfır olduğu için sabit $xG \approx 0{,}76\text{–}0{,}79$ ayrı modellenir!)
2. **Ceza sahası köşesi $(16{,}5, 15)$:** Hem mesafe ($22{,}3\,\mathrm{m}$) hem de yatay sapma arttığından açı daralır ve gol olasılığı belirgin biçimde düşer.
3. **Uzak mesafe $(28, 5)$:** Büyük $d$ değeri log-olasılığı aşağı çeker; bu nedenle modern veri analitiği düşük xG'li uzak şutlar yerine savunma hattı arkasına yapılan dikey paslarla ceza sahası merkezine ulaşmayı önceliklendirir.

---

## 4. Adım Adım Vaka Çalışması: Orta Saha Oyuncusu İçin Haftalık Yük Kararı

**Olgu:** 24 yaşında bir merkez orta saha oyuncusunun bir önceki hafta kronik sRPE yükü (EWMA) $420\,\mathrm{AU/gün}$ olarak ölçülmüştür. Yeni haftanın MD-4 gününde $85$ dakikalık yüksek tempolu küçük alan oyunları ve baskı çalışması sonrası oyuncunun RPE bildirimi $8/10$ olmuş; GPS verisi $680\,\mathrm{m}$ HSR ve $46$ yüksek şiddetli yavaşlama göstermiştir.

1. **Günlük İç Yük Hesabı:** $\mathrm{sRPE} = 8 \times 85 = 680\,\mathrm{AU}$.
2. **Yeni Akut EWMA (önceki gün akut değerinin $450\,\mathrm{AU}$ olduğu varsayılırsa):**
   $$\mathrm{EWMA}_a = 680 \times 0{,}25 + 450 \times 0{,}75 = 170 + 337{,}5 = 507{,}5\,\mathrm{AU}$$
3. **Kronik EWMA Güncellemesi:**
   $$\mathrm{EWMA}_c = 680 \times 0{,}069 + 420 \times 0{,}931 \approx 46{,}9 + 391{,}0 = 437{,}9\,\mathrm{AU}$$
4. **Oran ve Karar:** $\mathrm{ACWR}_{\mathrm{EWMA}} = 507{,}5 / 437{,}9 \approx 1{,}16$. Bu değer tek başına alarm sınırı ($>1{,}50$) değildir; ancak MD-4 günündeki yüksek eksantrik yavaşlama yükü nedeniyle ertesi gün (MD-3) hamstring gerginlik skoru, uyku kalitesi ve adductor sıkıştırma testi (*groin squeeze*) kontrol edilerek gerekirse oyuncunun sprint hacmi bireysel olarak %15 düşürülmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“ACWR $0{,}8$–$1{,}3$ aralığındaysa oyuncu kesinlikle sakatlanmaz.”**  
   *Eleştirel Analiz:* ACWR istatistiksel bir gösterge olup nedensel bir garanti değildir. Oyuncunun uyku borcu, önceki hamstring öyküsü, eksantrik kuvvet yetersizliği ve fikstür sıkışıklığı gibi faktörler eşik altı oranlarda bile yaralanma doğurabilir.
2. **“xG takımların gerçek hücum kalitesini tek başına ölçer.”**  
   *Eleştirel Analiz:* xG yalnızca **şutla sonuçlanan** aksiyonları sayar. Kaleciyle karşı karşıya kalınan ancak kontrol hatasıyla şuta dönüşmeyen pozisyonlar veya iyi kurulmuş baskı döngüleri xG tablosunda görünmez; bu nedenle *Non-Shot xG*, *xT (Expected Threat)* ve *OBV/EPV* ile birlikte okunmalıdır.
3. **“Küçük alan oyunlarında (ör. 4v4) maçın maksimum hızına ulaşılır.”**  
   *Eleştirel Analiz:* Dar alanlar yüksek ivmelenme ve kalp atım hızı sağlar; ancak $30\text{–}40\,\mathrm{m}$ kesintisiz koşu koridoru sunmadığı için maksimum sprint maruziyetini ($\ge 90\%\,V_{\max}$) üretmez. Hamstring koruyucu hız dozunun ayrı lineer sprint bloklarıyla tamamlanması şarttır.

---

## 6. Öz Değerlendirme Soruları

1. **Taktik periyodizasyonda MD-4 ile MD-3 günlerinin fizyolojik ve mekânsal farkını açıklayın.**  
   *İpucu: Alan genişliği, ivmelenme/yavaşlama baskınlığı ile HSR/aerobik dayanıklılık odağını karşılaştırın.*
2. **Bir oyuncunun dış yükü (GPS mesafesi) sabit kaldığı hâlde iç yükü (sRPE) %30 artıyorsa bu durum hangi olası nedenlere işaret edebilir?**  
   *İpucu: Yorgunluk birikimi, hastalık/dehidrasyon, uyku eksikliği, zemin ağırlaşması veya psikolojik stresi değerlendirin.*
3. **Lojistik regresyon xG modelinde kale genişliği ve şut açısı dışındaki hangi üç değişken modelin ayırt ediciliğini (AUC) en fazla iyileştirir?**  
   *İpucu: Vücut bölümü (ayak/kafa), kaleci konumu ve savunma baskısı gibi bağlamsal değişkenleri düşünün.*
4. **Sürekli sadece 4v4 küçük alan oyunları oynatan bir antrenörün takımı sezon ortasında hangi fiziksel açıkla karşılaşır?**  
   *İpucu: Yüksek hızlı koşu (HSR) ve tepe sprint hızı uyarısının eksikliğini, hamstring hazırlığıyla bağlayın.*
5. **Yukarıdaki Python kodunda kale açısı neden `math.atan2` ile hesaplanmakta ve negatif açı çıkarsa neden `math.pi` eklenmektedir?**  
   *İpucu: Oyuncu kale çizgisine çok yakınken ($x^2 + y^2 < (7{,}32/2)^2$) paydanın negatif olmasıyla açı geniş açı ($>90^\circ$) olur.*

---

## Kaynakça

- Carling, C., Reilly, T., & Williams, A. M. (2009). *Performance Assessment for Field Sports*. Routledge.
- Delgado-Bordonau, A., & Mendez-Villanueva, A. (2012). Tactical periodization: Mourinho's best-kept secret? *Soccer Journal*, 57(3), 29–34.
- Impellizzeri, F. M., et al. (2020). Training load and its role in injury prevention, Part I & II. *Journal of Orthopaedic & Sports Physical Therapy*, 50(10), 577–584.
- Spearman, W. (2018). Beyond expected goals. *MIT Sloan Sports Analytics Conference*.
- Smith, R. (2022). *Expected Goals: The Story of How Data Conquered Football*. Mudlark.
- Williams, S., West, S., Cross, M. J., & Stokes, K. A. (2017). Better way to determine the acute:chronic workload ratio? *British Journal of Sports Medicine*, 51(3), 209–210.
