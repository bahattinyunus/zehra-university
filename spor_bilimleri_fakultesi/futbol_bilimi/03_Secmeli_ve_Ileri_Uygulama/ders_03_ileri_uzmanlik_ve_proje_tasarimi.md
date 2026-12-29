[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🎯 Taktik Veri Bilimi, Oyuncu Scouting ve Performans Departmanı Projesi

### *Futbol Bilimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Veri, scout'un gözünün yerini almaz; ona nereye bakması gerektiğini söyler.”* — **Modern Recruitment İlkesi**

Günümüz profesyonel futbol kulüplerinde sportif kararlar — transfer stratejisi, maç önü rakip analizi, kadro yaş eğrisi yönetimi ve sakatlık önleme — artık ayrı odalarda çalışan uzmanların kopuk gözlemlerine bırakılmamaktadır. Modern bir **Performans ve Futbol Zekâsı Departmanı**, olay (event) ve takip (tracking) verilerini taktik video analiziyle birleştirir, oyuncu değerlemesini bağlam düzeltmeleriyle yürütür ve fizyolojik risk izlemini doğrudan antrenman kararlarına bağlar. Bu modül, **veri tabanlı scouting**, **taktik takip analitiği**, **kuvvet-kondisyon ölçüm bilimi** ve **video analizini** uçtan uca bir bitirme projesi mimarisinde bütünleştirir.

---

## 1. İleri Uzmanlaşma Odakları

Kulüp düzeyinde veri biliminin başarısı yalnızca karmaşık modeller kurmaya değil, bu modellerin teknik direktörün 3 dakikalık devre arası veya haftalık toplantısında anlayabileceği **eyleme dönük futbol diline** çevrilmesine bağlıdır.

| Uzmanlaşma Alanı | Problem Uzayı | Araç Seti | Beklenen Çıktı |
| :--- | :--- | :--- | :--- |
| **Veri Tabanlı Scouting** | Lig kalitesi düzeltmeli oyuncu benzerlik ve değer analizi | `Python`, `pandas`, `scikit-learn`, `mplsoccer` | Transfer kısa listesi raporu |
| **Taktik Takip Analitiği** | Pres tetikleyicileri, blok kompaktlığı ve hat arası mesafeler | `kloppy`, `Metrica/SkillCorner` örnek veri | Taktik görselleştirme paneli |
| **Kuvvet & Kondisyon** | Hamstring ve ACL sakatlık önleme programları | `Force plate`, `NordBord`, `VALD` | Önleme protokolü ve izlem verisi |
| **Video Analiz** | Maç kodlama, klip montajı ve oyuncu geri bildirimi | `Hudl Sportscode`, `LongoMatch`, `Kinovea` | Rakip analiz sunumu |

<!-- uaos:gorsel -->
![FIFA Dünya Kupası](../../../assets/lessons/fifa_world_cup.webp)

> **🔎 Kavram Odağı · FIFA Dünya Kupası** — FIFA Dünya Kupası, uluslararası alanda futboldan sorumlu en üst düzey yönetim organı olan Uluslararası Futbol Federasyonları Birliği (FIFA) üyesi ülkelerin erkek millî takımlarının katılabildiği uluslararası futbol turnuvasıdır. İlk kez düzenlendiği 1930'daki turnuvadan beri, II. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/FIFA_D%C3%BCnya_Kupas%C4%B1)
>
> *Görsel: Djuradj Vujcic · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:FIFA_World_Cup_Trophy_photo_by_Djuradj_Vujcic.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Modern Futbol Analitiğinin Matematiksel Araç Kutusu

Geleneksel istatistikler (gol, asist, pas yüzdesi) yüksek rastlantısallık ve bağlam körlüğü içerir. Kademe 03’te üç temel analitik soyutlama kullanılır:

1. **Beklenen Gol (xG) ve Şut Sonrası xG (PSxG):** Bir şutun gol olma olasılığını mesafe, açı, vücut bölümü, savunmacı baskısı ve pas türüne göre tahmin eder. İyi kalibre edilmiş bir lojistik regresyon veya gradyan artırma modeli, bir şut için:

$$P(\text{Gol} \mid \mathbf{x}) = \sigma(\mathbf{w}^\top \mathbf{x} + b) = \frac{1}{1 + e^{-(\mathbf{w}^\top \mathbf{x} + b)}}$$

olasılığını üretir. Sezon boyunca bir takımın attığı golden ziyade ürettiği **xG farkı ($\text{xGD} = \text{xG} - \text{xGA}$)**, gelecekteki puan performansını mevcut sıralamadan çok daha tutarlı öngörür.

2. **Eylem Değeri (VAEP / xT — Expected Threat):** Sadece şutları değil, topu tehlikeli bölgelere taşıyan her pası ve driplingi ödüllendirir. Bir eylemin değeri $V(a_i)$, o eylem sonrasında takımın gol atma olasılığındaki artış ile gol yeme olasılığındaki değişimin farkıdır:

$$\mathrm{VAEP}(a_i) = \Delta P_{\text{gol}}(S_i) - \Delta P_{\text{yenen}}(S_i)$$

Böylece gol ve asist sayısı düşük olan ancak rakibin ilk baskı hattını dikey pasla kıran bir 6 numara, geleneksel istatistiklerde görünmezken VAEP ve **progresif pas** metrikleriyle hak ettiği değeri kazanır.

3. **Pres Yoğunluğu (PPDA — Passes Allowed Per Defensive Action):** Rakibin savunma ve orta saha bölgesinde (kendi kalesinden itibaren sahanın ilk %60'ında) izin verilen pas sayısının, yapılan savunma aksiyonu (top kapma, pas arası, faul) sayısına oranıdır. Düşük PPDA ($< 8.5$) yüksek ve agresif ön alan baskısını; yüksek PPDA ($> 13$) ise derin/orta blokta beklemeyi işaret eder.

4. **Topa Sahip Olma Düzeltmesi ve Z-Skoru Normalizasyonu:** Farklı oyun tarzlarındaki oyuncuları adil kıyaslamak için savunma aksiyonları takımın topa sahip olmadığı süreye göre ayarlanır (*PAdj — Possession Adjusted*). Ardından aynı pozisyondaki en az 900 dakika oynamış havuz içinde her metrik 90 dakikaya (`per-90`) normalize edilip persentil sıralamasına dönüştürülür.

### Açık Kaynak Araç Yığını
- **Futbol Verisi:** `StatsBomb Open Data`, `kloppy`, `socceraction (VAEP)`, `mplsoccer`
- **Video & Biyomekanik:** `Kinovea`, `LongoMatch`, `OpenPose`
- **Analiz:** `Python (pandas, NumPy, scikit-learn)`, `R (tidyverse)`

---

## 3. Bitirme Projesi: Rakip Analiz ve Oyuncu Değerleme Raporu

Öğrenci; açık veri (`StatsBomb Open Data`) kullanarak bir takımın oyun modelini çözümler ve belirli bir pozisyon için veri destekli transfer önerisi sunar:

```mermaid
flowchart LR
    DATA["StatsBomb Açık Olay Verisi"] --> CLEAN["Veri Hazırlama\n(kloppy / pandas)"]
    CLEAN --> TAC["Taktik Profil\n(Pas Ağı, PPDA, xG Akışı)"]
    CLEAN --> SC["Oyuncu Metrikleri\n(per-90, Persentil Radar)"]
    TAC & SC --> REP["Teknik Direktöre Sunum\n(Video Klip + Grafik)"]
```

### Adım Adım Çözümlü Proje Vakası: Sol İç / 8 Numara Transfer Kısa Listesi
**Senaryo:** Bütçesi 6 milyon € ile sınırlı, yüksek pres oynayan ve ligde ortalama %58 topa sahip olan bir takım, sezon sonunda ayrılacak **sol iç (box-to-box / #8)** oyuncusunun yerini doldurmak istemektedir.

**Adım 1 — Oyun Modeli Gereksinimlerinin Çevrilmesi:** Teknik direktörün “topu kaptıktan sonra hızlı öne bakan ve üçüncü bölgeye sızabilen oyuncu” talebi dört ölçülebilir metriğe çevrilir: *Progresif Pas per-90*, *Topla İlerleme (Progressive Carries) per-90*, *Baskı Altında Pas Başarı Farkı*, *Karşı Pres Top Kazanma (OP-PPDA katkısı)*.

**Adım 2 — Havuz Filtreleme ve Bağlam Düzeltmesi:** Hedef liglerden **en az 900 dakika** oynamış ve 21–25 yaş aralığındaki 184 orta saha filtrelenir. *PAdj* düzeltmesi uygulandıktan sonra her oyuncu, takımın oyun tarzıyla uyumu ölçmek için **kosinüs benzerliği** veya ağırlıklı z-skoru uzaklığıyla mevcut oyuncuyla ve ideal rol vektörüyle karşılaştırılır.

**Adım 3 — İstatistiksel İllüzyonun Elenmesi (Lig Gücü ve Şans Düzeltmesi):** Örneğin A oyuncusunun 90 dakika başına 0.35 golü vardır; ancak xG değeri yalnızca 0.14’tür ve şutlarının çoğu ceza sahası dışından şanslı yön değiştirmelerdir. Bu oyuncunun yüksek gol sayısı sürdürülebilir değildir. B oyuncusunun gol katkısı daha düşük (0.12) olsa da hem xG+xA üretimi istikrarlı (0.38) hem de üçüncü bölgeye giriş paslarında **92. persentildedir**.

**Adım 4 — Video Doğrulaması ve Sağlık Taraması:** Kısa listeye kalan son 3 aday için en az 5’er tam maç video kesiti izlenir: (a) oyuncu top yokken vücut açısını doğru ayarlıyor mu (*scanning*)?, (b) geçiş savunmasında geri koşu hızı yeterli mi?, (c) kuvvet ve sakatlık geçmişi (ör. son 2 sezondaki hamstring nüks sayısı) kulübün yüksek pres hacmine dayanır mı? Veri ve video örtüştüğünde teknik heyete tek sayfalık yönetici özeti + 4 dakikalık klip paketi sunulur.

### Değerlendirme Rubriği
1. **Metodolojik Doğruluk:** Metrikler 90 dakikaya normalize edilmeli ve minimum süre eşiği (ör. 900 dk) uygulanmalıdır.
2. **Görselleştirme:** Şut haritası, pas ağı ve oyuncu radar grafikleri açık ve doğru ölçeklenmiş olmalıdır.
3. **Futbol Bağlamı:** Sayısal bulgular video kliplerle doğrulanmalı ve taktik dille anlatılmalıdır.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Küçük Örneklemdeki Per-90 Sayıları Güvenilirdir” Tuzağı:** Yalnızca 150 dakika oynamış bir yedek oyuncunun 1 şanslı asisti onu 90 dakika başına 0.60 asist ile dünya lideri gibi gösterir. Minimum dakika eşiği (ör. 900–1200 dk) ve güven aralığı hesabı zorunludur.
2. **“Pas Yüzdesi Yüksek Orta Saha = En İyi Orta Saha” Hatası:** Yalnızca yan ve geri pas yapan bir oyuncu %94 isabet yakalarken, savunma çizgisini delen riskli dikey pasları deneyen elit bir oyun kurucu %82’de kalabilir. Bu yüzden **beklenen pas (xP)** veya *pas değer katkısı* kullanılmalıdır.
3. **“Taktik Analiz Sadece Sayılardan İbaret Bir Tablodur” Yanılgısı:** Olay verisi (event data), topla buluşmayan 21 oyuncunun koşusunu ve açtığı boşluğu görmez. İzleme verisi (tracking) veya video olmadan topun etrafındaki **off-the-ball** değeri eksik kalır.
4. **“Aynı Lig Dışındaki Rakamlar Doğrudan Kıyaslanır” İnanışı:** Düşük seviye bir ligde dominasyon kuran forvetin xG ortalaması, daha yoğun pres ve atletizme sahip bir üst ligde doğrudan aynı düzeyde taşınmaz; lig kalitesi katsayısı uygulanmalıdır.

---

## 5. Öz Değerlendirme Soruları

1. Oyuncu scouting modelinde neden minimum süre eşiği (ör. 900 dk) uygulanması istatistiksel bir zorunluluktur?
   *İpucu: Küçük örneklem varyansı ve aykırı değerlerin `per-90` metriklerini nasıl şişirdiğini açıklayın.*
2. Bir orta saha oyuncusunun performansını değerlendirirken ham gol+asist sayısı yerine `VAEP` veya `xG+xA` kullanmanın iki temel avantajı nedir?
   *İpucu: Bitiricilik şansı ve hücumun erken kurulum aşamasındaki katkının görünürlüğünü karşılaştırın.*
3. `PPDA` değeri 6.8 olan bir takım ile 14.5 olan bir takım arasındaki temel savunma felsefesi farkını yorumlayınız; hangi durumlarda yüksek PPDA bilinçli ve başarılı bir tercih olabilir?
   *İpucu: Skor avantajını koruma, rakibin geçiş hızını kesme ve kompakt orta/derin blok stratejisini düşünün.*
4. Savunma aksiyonlarında (top kapma, müdahale, pas arası) neden *PAdj* (topa sahip olma düzeltmesi) gereklidir?
   *İpucu: %70 topa sahip olan bir takımın oyuncusu ile %35 topa sahip olan bir takımın oyuncusunun savunma fırsat sayısını kıyaslayın.*
5. Veri bilimi ekibinin belirlediği en yüksek skorlu transfer adayının video analizinde hangi üç taktik veya biyomekanik kusur, transfer kararını veto ettirebilir?
   *İpucu: Topsuz *scanning*, geçiş savunması ve sakatlık geçmişi/oyun modeli uyumsuzluğunu değerlendirin.*

---

## Kaynakça

- Decroos, T., Bransen, L., Van Haaren, J. & Davis, J. (2019). Actions speak louder than goals: Valuing player actions in soccer. *KDD '19*, 1851–1861.
- Kuper, S. & Szymanski, S. (2018). *Soccernomics*. Nation Books.
- Sumpter, D. (2016). *Soccermatics: Mathematical Adventures in the Beautiful Game*. Bloomsbury Sigma.
- Tipping, M. & Caley, M. (2020). *Expected Goals and Shot-Based Modeling* (Open Analytics Literature).
- Wilson, J. (2018). *Inverting the Pyramid: The History of Soccer Tactics*. Bold Type Books.
