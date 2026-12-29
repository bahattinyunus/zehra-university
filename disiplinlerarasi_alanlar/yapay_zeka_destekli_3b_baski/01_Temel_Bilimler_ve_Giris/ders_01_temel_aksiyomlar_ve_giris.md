[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Yapay Zeka Destekli 3B Baskı: Temel Aksiyomlar ve Kuramsal Giriş
### *Yapay Zeka Destekli 3B Baskı · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Eklemeli imalat (*additive manufacturing*, halk arasında 3B baskı), 1980'lerin başında Charles Hull'un stereolitografiyi (SLA) patentleyip hemen ardından Scott Crump'ın eriyik yığma modellemeyi (FDM/FFF) geliştirmesiyle dijital tasarım dosyalarından doğrudan fiziksel parça üretme çağını başlatmıştır. Talaşlı imalatın malzemeyi keserek eksilten mantığının tersine, katman katman inşa eden bu yaklaşım karmaşık iç kafes yapılarının ve kişiselleştirilmiş geometrilerin üretimine olanak tanımıştır. Ancak üretim süreçlerindeki termal çarpılma, katmanlar arası yapışma zayıflığı, anizotropik mekanik dayanım ve baskı sırasında biriken mikroyapısal kusurlar, uzun yıllar boyunca deneme-yanılma gerektiren pahalı bir kalibrasyon yükü doğurmuştur. **Yapay Zeka Destekli 3B Baskı**, hesaplamalı geometri, ısı-kütle transfer fiziği ve makine öğrenmesini birleştirerek tasarımı üretken biçimde optimize eden (*generative design*), baskı kusurlarını kamera ve termal sensörlerle gerçek zamanlı yakalayan ve süreç parametrelerini kapalı döngü olarak uyarlayan yeni nesil bir disiplin olarak öne çıkmaktadır.

Bu modül, **Yapay Zeka Destekli 3B Baskı** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki ileri topoloji optimizasyonu, bilgisayarla görme tabanlı kusur tespiti ve fizik bilgili sinir ağları (PINN) dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Bu disiplin üç kurucu epistemik ilkeye dayanır. Birincisi **ilk ilkelerden modelleme**dir: bir makine öğrenmesi modeli asla ısı iletimi, polimer reolojisi, viskozite veya katı mekaniği yasalarından kopuk bir "kara kutu" olarak eğitilmemelidir; fiziksel kısıtlarla beslenen hibrit modeller hem daha az veriyle öğrenir hem de eğitim dışı geometrilerde güvenilir genelleme yapar. İkincisi **tekrarlanabilir prototipleme**dir: baskı kalitesine dair her iddia, açık STL/3MF geometrileri, sabitlenmiş dilimleyici (*slicer*) profilleri, ortam sıcaklığı/nem kayıtları ve standart çekme testi (örneğin ASTM D638) metrikleriyle belgelenmelidir. Üçüncüsü **güvenlik, hizalama ve yönetişim**dir: havacılık, biyomedikal implant veya yapısal parça basan otonom sistemlerde yanlış bir yapay zeka önerisi doğrudan fiziksel can güvenliği riski yaratabileceğinden, belirsizlik tahmini, insan onayı ve tahribatsız muayene standartları sürecin baştan ayrılmaz parçası olmalıdır.

<!-- uaos:gorsel -->
![Fused filament fabrication](../../../assets/lessons/fused_filament_fabrication.webp)

> **🔎 Kavram Odağı · Fused filament fabrication** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Fused_filament_fabrication)
>
> *Görsel: John Abella · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Prusa_i3_3D_Printer_-_Reprap_-_Completed.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Yapay zeka destekli eklemeli imalatta hem fiziksel üretim sürecini hem de karar/tahmin algoritmasını birlikte yöneten temel denklemler aşağıdaki gibidir.

### Bilgi Entropisi (Shannon) ve Hata Tespiti Belirsizliği

Baskı sırasında yüksek hızlı kamera görüntülerinden kusur sınıflandırması (örneğin *stringing*, katman kayması, *under-extrusion*, *warping*) yapan bir derin öğrenme modelinin tahmin güveni, sınıf olasılık dağılımı üzerinden Shannon entropisiyle ölçülür:

$$H(X) = -\sum_i p_i \log_2 p_i$$

Düşük entropi ($H \to 0$) modelin tek bir hata sınıfından emin olduğunu gösterirken, yüksek entropi belirsizliği ve eğitim dağılımı dışı (*out-of-distribution*) bir durum olasılığını işaret eder; bu durumda otonom sistemin baskıyı durdurup operatörden onay istemesi güvenlik açısından en doğru politikadır.

### Güç Yasası Ölçeklemesi ve Veri-Performans İlişkisi

Özellikle gerçek zamanlı kusur algılama ve mikroyapı tahmininde, veri/hesaplama bütçesi ($C$) arttıkça doğrulama hatasının ($L$) azalışı genellikle güç yasası davranışı sergiler:

$$L(C) \approx \left(\frac{C_0}{C}\right)^{\alpha}$$

Ancak eklemeli imalatta yüksek kaliteli etiketli deneysel veri toplamak pahalıdır (her hatalı baskı saatler ve filament/metal tozu harcar). Bu nedenle veri setini körü körüne büyütmek yerine sentetik simülasyonlar ve aktif öğrenme (*active learning*) stratejileriyle en bilgilendirici parametre bölgelerini örneklemek ölçeklenme verimliliğini dramatik biçimde artırır.

### Süreç Fiziği: Volümetrik Akış ve Enerji Yoğunluğu

FFF/FDM baskıda nozülün birim zamanda eritip bıraktığı polimer hacmi ($Q_v$), nozül çapı veya hat genişliği ($w$), katman yüksekliği ($h$) ve baskı hızının ($v$) çarpımıyla belirlenir:

$$Q_v = w \cdot h \cdot v \quad (\text{mm}^3/\text{s})$$

Her sıcak ucun (*hotend*) güvenli bir maksimum eritme kapasitesi ($Q_{\max}$) vardır; yapay zeka hız optimizasyoncusu $Q_v > Q_{\max}$ ürettiği anda basınç düşer ve eksik ekstrüzyon (*under-extrusion*) kaçınılmaz olur. Lazerli metal baskıda (LPBF/SLM) ise benzer kritik eşik volümetrik enerji yoğunluğu $E_v = P / (v \cdot h \cdot d)$ ile kontrol edilir.

### Eklemeli İmalat Süreçlerinin ve Yapay Zeka Rollerinin Karşılaştırması

| Baskı Teknolojisi | Temel Malzeme | Tipik Çözünürlük | Başlıca Kusur Modu | Yapay Zekanın En Güçlü Katkısı |
| :--- | :--- | :--- | :--- | :--- |
| **FFF / FDM** | Termoplastik filament (PLA, PETG, PEEK) | 50–300 $\mu$m katman | Çarpılma (*warping*), ipliklenme, katman ayrılması | Kamera ile anlık akış/sıcaklık kapalı döngü ayarı |
| **SLA / DLP** | Fotopolimer reçine | 10–50 $\mu$m katman | Destek kopması, kürlenme büzülmesi | Otomatik destek yerleşimi ve pozlama optimizasyonu |
| **SLS** | Polimer/kompozit toz | 60–120 $\mu$m katman | Termal soğuma gerilmesi, gözeneklilik | Termal harita tahmini ve paketleme optimizasyonu |
| **LPBF / SLM** | Metal tozu (Titanyum, Alüminyum, Inconel) | 20–60 $\mu$m katman | Anahtar deliği (*keyhole*) ve yetersiz ergime gözenekleri | Erime havuzu (*melt pool*) izleme ve mikroyapı tahmini |

### Yarar–Risk Dengesi ve Kapalı Döngü İş Akışı

```mermaid
flowchart LR
    A["İlk İlkeler ve Tasarım Kısıtları"] --> B["Üretken Tasarım ve Dilimleme"]
    B --> C["Sensör Destekli 3B Baskı (Kamera / Termal)"]
    C --> D["Entropi Tabanlı Anlık Kusur Tespiti"]
    D --> E["Kapalı Döngü Parametre Düzeltme / Durdurma"]
    E --> F["Mekanik Doğrulama ve Model Güncelleme"]
    F -->|"Veri Geri Bildirimi"| A
```

---

## 3. Adım Adım Çözümlü Örnek: Akış Hızı Sınırı ve Sınıflandırıcı Belirsizlik Analizi

Bir FFF 3B yazıcıda standart bir sıcak ucun güvenli maksimum volümetrik akış kapasitesi $Q_{\max} = 15\text{ mm}^3/\text{s}$ olarak ölçülmüştür. Yapay zeka destekli bir dilimleme ajanı, baskı süresini kısaltmak amacıyla hat genişliği $w = 0.45\text{ mm}$ ve katman yüksekliği $h = 0.24\text{ mm}$ olan bir görev için dış duvar hızını $v = 160\text{ mm/s}$ olarak önermektedir. Aynı anda canlı kamera izleme modeli dört sınıf için (Normal, Eksik Ekstrüzyon, İpliklenme, Katman Kayması) şu iki farklı karede olasılık çıktıları üretmiştir:
- Kare 1: $p = [0.91,\ 0.05,\ 0.03,\ 0.01]$
- Kare 2: $p = [0.35,\ 0.30,\ 0.20,\ 0.15]$

**Adım 1 — Önerilen baskı hızının fiziksel sınırını denetleyelim.**
$$Q_v = w \cdot h \cdot v = 0.45 \times 0.24 \times 160 = 17.28\text{ mm}^3/\text{s}$$
Bu değer $Q_{\max} = 15\text{ mm}^3/\text{s}$ sınırını yaklaşık **%15.2** aşmaktadır! Fiziksel kısıt katmanı bu öneriyi doğrudan reddetmeli ve hızı güvenli üst sınıra çekmelidir:
$$v_{\max} = \frac{Q_{\max}}{w \cdot h} = \frac{15}{0.45 \times 0.24} = \frac{15}{0.108} \approx 138.9\text{ mm/s}$$
Uygulamada güvenlik payı (%10) bırakılarak $v \approx 125\text{ mm/s}$ seçilmesi erime kararlılığını korur.

**Adım 2 — İki kamera karesinin Shannon entropisini hesaplayalım.**
Maksimum olası entropi 4 sınıf için $H_{\max} = \log_2(4) = 2.0\text{ bit}$'tir.
- Kare 1 için:
$$H_1 = -(0.91\log_2 0.91 + 0.05\log_2 0.05 + 0.03\log_2 0.03 + 0.01\log_2 0.01)$$
$$H_1 \approx -( -0.1238 - 0.2161 - 0.1518 - 0.0664 ) \approx 0.56\text{ bit}$$
Model yüksek güvenle parçanın "Normal" olduğunu söylemektedir.
- Kare 2 için:
$$H_2 = -(0.35\log_2 0.35 + 0.30\log_2 0.30 + 0.20\log_2 0.20 + 0.15\log_2 0.15)$$
$$H_2 \approx -( -0.5301 - 0.5211 - 0.4644 - 0.4105 ) \approx 1.93\text{ bit}$$
Kare 2'deki entropi $H_{\max} = 2.0\text{ bit}$ sınırına son derece yakındır! Sistem bu kareyi "normal" veya belirli bir arıza olarak otomatik düzeltmeye çalışmak yerine güven eşiği ihlali nedeniyle **insan operatöre uyarı** göndermeli veya kontrollü duraklama yapmalıdır.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Bu alandaki en yaygın yanılgı, **"topoloji optimizasyonu ile üretilen her organik/kafes tasarımın 3B yazıcıda kusursuz ve hafif biçimde basılabileceği"** düşüncesidir. Algoritmalar kütle azaltımını ve maksimum rijitliği mükemmel hesaplayabilir; ancak çıkıntı açıları (*overhang*), destek sökülebilirliği, iç boşluklardaki sıkışmış toz tahliyesi veya katman yönündeki (*Z ekseni*) zayıf çekme dayanımı (anizotropi) kısıtları denkleme dahil edilmezse ortaya yalnızca ekranda etkileyici görünen, üretilemeyen veya hızla kırılan parçalar çıkar.

İkinci kritik yanılgı, **bir printer modelinde yüksek doğrulukla çalışan kusur tespit yapay zekasının farklı filament rengi, farklı ışık açısı veya farklı yazıcı kamerasında aynı başarıyı göstereceğini sanmaktır** (alan kayması — *domain shift*). Üçüncü yaygın hata ise **3B baskının her zaman geleneksel enjeksiyon kalıplamadan ucuz olduğunu varsaymaktır**; eklemeli imalat düşük hacimli, karmaşık ve kişiselleştirilmiş üretimde eşsizdir, ancak on binlerce özdeş parçada enjeksiyon kalıplama birim maliyet ve hız açısından hâlen baskındır.

---

## 5. Öz Değerlendirme Soruları

1. Fizik bilgili kısıtlar (örneğin maksimum volümetrik akış $Q_{\max}$ veya ısı iletim denklemi) salt veri odaklı bir yapay zeka modeline göre neden daha güvenli üretim parametreleri üretir? (*İpucu: Eğitim verisi dışındaki uç noktalarda fiziksel ihlallerin engellenmesini açıklayın.*)
2. Yukarıdaki örnekte katman yüksekliği $h = 0.24\text{ mm}$ yerine daha ince olan $h = 0.12\text{ mm}$ seçilirse $Q_{\max} = 15\text{ mm}^3/\text{s}$ sınırını aşmayan maksimum baskı hızı kaç mm/s olur? (*İpucu: $v_{\max} = Q_{\max} / (w \cdot h)$ oranını yeniden hesaplayın.*)
3. Canlı baskı izleme sisteminde yüksek sınıf entropisi ($H \to H_{\max}$) gözlemlendiğinde otomatik parametre değiştirmek yerine uyarı/duraklatma politikası izlemek neden yarar–risk dengesi açısından üstündür? (*İpucu: Yanlış müdahalenin parçayı kurtarılamaz hâle getirme riskini düşünün.*)
4. FFF baskı parçalarında X-Y düzlemi ile Z ekseni arasındaki dayanım farkı (anizotropi), üretken tasarım algoritmasını nasıl etkilemelidir? (*İpucu: Yük yönü ile katman birleşme yüzeyleri arasındaki ilişkiyi belirtin.*)
5. Farklı filament renkleri ve ortam aydınlatmaları altında çalışan bir kusur tespit modelinde "alan kayması" (*domain shift*) sorununu azaltmak için hangi veri ve doğrulama stratejileri kullanılabilir? (*İpucu: Veri artırma, çoklu yazıcı testi ve normalizasyonu değerlendirin.*)

---

## Kaynakça

- **Gibson, I., Rosen, D., Stucker, B., & Khorasani, M.** (2021). *Additive Manufacturing Technologies* (3rd ed.). Springer. (Eklemeli imalat süreçlerinin kapsamlı fiziksel ve mühendislik temeli.)
- **Goodfellow, I., Bengio, Y., & Courville, A.** (2016). *Deep Learning*. MIT Press. (Derin öğrenme, evrişimli görüntü işleme ve belirsizlik temelleri.)
- **MacKay, D. J. C.** (2003). *Information Theory, Inference, and Learning Algorithms*. Cambridge University Press. (Shannon entropisi, aktif öğrenme ve olasılıksal çıkarım.)
- **Goh, G. D., Sing, S. L., & Yeong, W. Y.** (2021). A review on machine learning in 3D printing: applications, potential, and challenges. *Artificial Intelligence Review*, 54, 63–94. (3B baskıda yapay zeka uygulamaları ve kısıtları.)
- **Raissi, M., Perdikaris, P., & Karniadakis, G. E.** (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics*, 378, 686–707. (Fizik bilgili yapay zeka yaklaşımı.)
- **Russell, S., & Norvig, P.** (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson. (Arama, planlama ve güvenli otonom karar mekanizmaları.)
