[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Dijital Tiyatro: Temel Aksiyomlar ve Kuramsal Giriş
### *Dijital Tiyatro · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

**Dijital Tiyatro**, canlı sahne sanatlarının en kadim koşulu olan “burada ve şimdi” (*liveness*) deneyimini; projeksiyon haritalama, hareket yakalama (*motion capture*), gerçek zamanlı oyun motorları, uzamsal ses, sensör etkileşimi ve ağ tabanlı telematik performanslarla yeniden kuran disiplinler arası bir sahne ve tasarım alanıdır. Dijital tiyatro yalnızca sahnenin arkasına bir LED ekran yerleştirmek değildir; bedenin, ışığın, algoritmanın ve seyirci algısının birbirini eş zamanlı dönüştürdüğü bütünleşik bir dramaturjik mimari kurmaktır. Bu modül, Kademe 02–04 arasındaki etkileşimli sahne tasarımı, canlı kodlama, VR/AR dramaturjisi ve dijital yönetmenlik derslerinin kuramsal aksiyomlarını ortaya koyar.

---

## 1. Epistemik Çekirdek İlkeler

Dijital tiyatronun birinci çekirdek ilkesi **işlev, estetik ve tektonik bütünlüktür**. Bir sahne sistemindeki her sensör, projektör, mikrofon veya sanal kamera kararı; dramaturjik anlamı, oyuncunun ergonomik hareket özgürlüğünü ve mekânın fiziksel-teknik güvenliğini aynı anda hizmete sokmalıdır. İkinci ilke **iteratif eskiz, prova ve jüri/stüdyo kritiği döngüsüdür**: soyut bir yönetmenlik fikri önce hikâye panosu ve küçük ölçekli makette sınanır, ardından düşük gecikmeli (*low-latency*) prototiplerle sahne üzerinde oyuncular eşliğinde test edilir; çünkü kâğıt üzerinde etkileyici görünen bir görsel efekt, canlı insan bedeniyle karşılaştığında dikkati bölebilir. Üçüncü ilke **sürdürülebilirlik, erişilebilirlik ve insan ölçeğidir**: enerji verimliliği, göz yormayan/epileptik tetikleme içermeyen ışık kontrastı, işitme ve görme erişilebilirliği (canlı üst yazı, sesli betimleme) ve oyuncunun teknolojik yük altında ezilmemesi tasarımın ilk gününden itibaren planlanır.

<!-- uaos:gorsel -->
![Hareket yakalama](../../../assets/lessons/motion_capture.webp)

> **🔎 Kavram Odağı · Hareket yakalama** — Motion capture, motion tracking, mocap veya Türkçesiyle Hareket Yakalama, daha gerçekçi bir 3 boyutlu modelleme için insan, hayvan veya bitkilerin üzerine hareketi sırasında kayıt yapabilme özelliğine sahip cihazların yaptıkları kaydı dijital ortama aktarması işi olarak tanımlanmaktadır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hareket_yakalama)
>
> *Görsel: Raíssa Ruschel · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Body_Motion_Capture.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Canlılık (Liveness), Ara-Medyasallık ve Algısal Gecikme Bütçesi

Steve Dixon ve Philip Auslander arasındaki klasik **canlılık** (*liveness*) tartışması dijital tiyatronun felsefi eksenidir: seyirci için canlılık yalnızca aynı odada soluk almak mıdır, yoksa zamansal eşzamanlılık ve gerçek etkileşim (oyuncunun seyirci girdisine veya sensör geri bildirimine anlık tepki verebilmesi) de canlılığın yeni bir biçimi midir? İkinci temel eksen **ara-medyasallıktır** (*intermediality*): canlı oyuncu ile dijital görüntü yan yana eklemlenmek yerine aralarında *gerilimli bir diyalog* kurduğunda sahnede yeni bir anlam katmanı doğar.

| Sahne Bileşeni | Klasik Tiyatro | Dijital / Ara-Medyal Tiyatro | Temel Tasarım Riski |
| :--- | :--- | :--- | :--- |
| **Mekân** | Sabit dekor, perspektif sahne | Dinamik projeksiyon haritalama, fiziksel + sanal hibrit mekân | Oyuncunun görüntü içinde görsel olarak kaybolması |
| **Beden** | Doğrudan akustik/görsel insan varlığı | Sensör/mocap ile veri üreten beden ve eş zamanlı avatar | Teknik arızada performansın tamamen kilitlenmesi |
| **Zaman** | Doğrusal canlı akış | Canlı + önceden kayıtlı + üretken (*generative*) zaman katmanları | Yüksek gecikme (*latency*) nedeniyle etkileşim duygusunun kopması |
| **Seyirci** | Çoğunlukla sessiz gözlemci | Uzamsal ses, mobil/ağ etkileşimi, VR/AR katılımcısı | Anlamlı katılım yerine yüzeysel “teknoloji demosu” etkisi |

### Altın Oran, Vitruvius Üçlüsü ve WCAG Kontrast İlkesi

Sahne kompozisyonu, ışık hiyerarşisi ve arayüz/üst yazı tasarımında üç temel biçimsel yasa yol gösterir. **Altın oran ve modüler ölçek**, dekor oranları ile projeksiyon kadrajındaki odak yerleşiminin geometrik zeminidir:

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

**Vitruvius üçlüsü**, her dijital sahne düzeneğinde *sağlamlık* (**firmitas** — güvenli askı/rig, yedekli sinyal hattı, düşük hata payı), *işlevsellik* (**utilitas** — oyuncunun rahat oynaması ve seyircinin net görmesi/duyması) ve *estetik* (**venustas** — şiirsel ve duygusal bütünlük) dengesini şart koşar.

**WCAG parlaklık kontrast ilkesi** ise sahnedeki canlı üst yazı (*surtitles*), ekran arayüzü ve bilgilendirme metinlerinin koyu tiyatro salonunda rahat okunabilmesi için minimum **4.5:1** parlaklık kontrast oranını (büyük başlıklarda 3:1) zorunlu kılar. İki rengin göreli parlaklık değerleri $L_1$ (daha açık) ve $L_2$ (daha koyu) olmak üzere kontrast oranı:

$$C = \frac{L_1 + 0.05}{L_2 + 0.05}$$

Buna ek olarak etkileşimli tiyatroda **gerçek zamanlı gecikme** (sensör örneklemesi + ağ + işlem + projektör yenileme) kritik bir estetik parametredir: toplam hareketten görüntüye gecikme (*motion-to-photon latency*) yaklaşık 20–30 ms altında tutulduğunda oyuncu sanal avatarı kendi bedeninin doğal bir uzantısı olarak algılar; gecikme 80–100 ms üzerine çıktığında ise illüzyon bozulur ve oyunculuk ritmi dağılır.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Dramaturji, Bağlam\n& Araştırma"] --> B["Eskiz, Hikâye Panosu\n& Sensör Şeması"]
    B --> C["Prototip, Maket &\nMocap/Işık Testi"]
    C --> D["Stüdyo Kritiği &\nTeknik Prova (Jüri)"]
    D --> E["Detay, Erişilebilirlik\n& Yedeklilik Planı"]
    E -->|"Canlı Gösterim & Arşiv"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Sahne Üst Yazı Kontrastı ve Gerçek Zamanlı Gecikme Bütçesi

**Senaryo:** Bir dijital tiyatro yapımında oyuncu bileğinde kablosuz IMU sensörü takarak sahne arkasındaki gerçek zamanlı parçacık simülasyonunu kontrol etmektedir. Ayrıca sağ üst bölgede koyu gri bir projeksiyon yüzeyi üzerinde canlı üst yazılar akmaktadır. Tasarım ekibi hem gecikme bütçesini hem de üst yazı okunabilirliğini doğrulamak zorundadır.

**Adım 1 — Hareketten Görüntüye (Motion-to-Photon) Gecikme Bütçesi:**
Toplam uçtan uca gecikme bileşenleri ölçülür:
- Sensör örnekleme + kablosuz aktarım (OSC/Wi-Fi): $6\ \mathrm{ms}$
- Bilgisayar işleme ve parçacık hesaplama: $5\ \mathrm{ms}$
- 60 Hz kare süresi (1 kare $\approx 16.7\ \mathrm{ms}$): ortalama $16.7\ \mathrm{ms}$
- Projektör iç işleme (*input lag*): $18\ \mathrm{ms}$

Toplam gecikme: $L_{\text{top}} = 6 + 5 + 16.7 + 18 = 45.7\ \mathrm{ms}$.

Bu değer, sahne projeksiyonu için kabul edilebilir olsa da hızlı dans hareketlerinde hafif gecikme hissi yaratabilir. Ekip projektörü düşük gecikme moduna alıp ($18 \to 7\ \mathrm{ms}$) sistemi 120 Hz'e ($16.7 \to 8.3\ \mathrm{ms}$) çektiğinde: $L_{\text{yeni}} = 6 + 5 + 8.3 + 7 = 26.3\ \mathrm{ms}$ seviyesine iner; böylece beden-görüntü senkronizasyonu neredeyse kusursuzlaşır.

**Adım 2 — WCAG Üst Yazı Kontrast Doğrulaması:**
Tasarımcı estetik amaçla koyu gri zemin ($L_2 = 0.06$) üzerine orta gri yazı ($L_1 = 0.22$) kullanmayı düşünmektedir:

$$C_1 = \frac{0.22 + 0.05}{0.06 + 0.05} = \frac{0.27}{0.11} \approx 2.45:1$$

$2.45:1 < 4.5:1$ olduğu için bu tercih salonun arka sıralarındaki ve düşük görmeli seyirciler için **başarısızdır**. Yazı rengi kırık beyaza ($L_1 = 0.78$) çekildiğinde:

$$C_2 = \frac{0.78 + 0.05}{0.06 + 0.05} = \frac{0.83}{0.11} \approx 7.55:1$$

$7.55:1$, hem normal metin ($4.5:1$) hem de yüksek erişilebilirlik (AAA: $7.0:1$) standardını fazlasıyla karşılar.

**Adım 3 — Arıza Modu ve Yedeklilik:**
Canlı gösteri sırasında kablosuz sensör pili biterse veya ağ koparsa sahne asla karanlığa gömülmemelidir. Kumanda masasında *manuel zaman çizelgesi geçişi* (*fallback cue*) hazır tutulur; oyuncu kesintisiz oynamayı sürdürür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Teknoloji ne kadar yüksek bütçeli ve karmaşıksa oyun o kadar yenilikçidir.”** Dramaturjik bir ihtiyaca bağlanmayan pahalı ekipman, sahnedeki insan hikâyesini gölgeleyen pahalı bir *gösteriş efektine* dönüşür. En güçlü dijital tiyatro işleri çoğu zaman tek bir basit kameranın veya mikrofonun şiirsel kullanımıyla kurulur.
- **Yanılgı 2: “Canlı sahnede bilgisayar sistemi bir kez çalıştıysa gösteri gecesi de sorunsuz çalışır.”** Kalabalık seyircinin telefon sinyalleri Wi-Fi spektrumunu boğabilir, sahne sıcaklığı cihazları ısıtabilir; bu nedenle **kablolu bağlantı**, **yedek bilgisayar** ve **manuel geçiş planı** zorunludur.
- **Yanılgı 3: “Projeksiyon her zaman güçlü ışıkla birlikte en iyi sonucu verir.”** Ön/genel sahne ışığının projektör yüzeyine taşması (*light spill*) siyah seviyesini ve kontrastı yok eder. Işık tasarımcısı ile video tasarımcısı prova sürecinin en başından itibaren birlikte çalışmalıdır.
- **Yanılgı 4: “Dijital tiyatro oyuncunun fiziksel varlığını gereksizleştirir.”** Ekranın ve algoritmanın kusursuz tekrarlanabilirliği, insan bedeninin kırılganlığını, nefesini ve hataya açık canlılığını daha da görünür ve dokunaklı kılar.

---

## 6. Uygulama Görevleri ve Öz Değerlendirme Soruları

### Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Dijital Tiyatro* için en az 12 temel kavramı (canlılık, ara-medyasallık, hareket yakalama, gecikme bütçesi, projeksiyon haritalama, WCAG kontrastı, Vitruvius üçlüsü, yedeklilik, dramaturji, erişilebilirlik, vb.) neden-sonuç oklarıyla görselleştirin.
2. **Mekân ve Işık Analizi:** Bir kara kutu (*black box*) tiyatro sahnesinde projektör konumu ile oyuncu gölgesi ve ışık taşması (*spill*) sorunlarını çözen temel yerleşim krokisi çizin.
3. **Hesaplama Problemi:** $L_2 = 0.04$ olan bir sahne arayüzü zemini için 4.5:1 kontrastı sağlayan minimum açık renk parlaklığını ($L_1$) hesaplayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynaklardan seçtiğiniz bir bölümü okuyup 300 kelimelik eleştirel özet hazırlayın.

### Öz Değerlendirme Soruları

1. *Ara-medyal* tiyatro ile arkasına yalnızca dekoratif video oynatılan geleneksel tiyatro arasındaki dramaturjik fark nedir? *(İpucu: Görüntünün pasif arka plan olması ile canlı oyuncuyla etkileşime girmesini ayırın.)*
2. Etkileşimli bir sahnede uçtan uca gecikmenin 25 ms yerine 120 ms olması oyuncunun performansını ve seyirci algısını nasıl etkiler? *(İpucu: Beden-avatar nedensellik hissini ve ritmik senkronizasyonu açıklayın.)*
3. Vitruvius üçlüsündeki *firmitas* (sağlamlık) ilkesi, kablosuz sensörlü bir canlı tiyatro gösterisinde hangi somut mühendislik önlemlerini gerektirir? *(İpucu: Kablolu yedek, fail-safe cue ve prova stres testi.)*
4. Koyu bir sahnede üst yazı tasarlanırken neden saf beyaz yerine kırık beyaz tercih edilirken kontrast oranının hâlâ 4.5:1 üzerinde kalması istenir? *(İpucu: Karanlık adaptasyonunda halasyon/göz kamaşması ile okunabilirlik dengesi.)*
5. Dijital tiyatro tasarımında **erişilebilirlik** kavramı yalnızca tekerlekli sandalye rampasıyla sınırlı mıdır? Üç dijital erişilebilirlik örneği verin. *(İpucu: Canlı üst yazı, fotosensitif flaş uyarısı/önleme ve sesli betimleme.)*

---

## Kaynakça

- Albers, J. (2013). *Interaction of Color* (50th anniversary ed.). Yale University Press.
- Auslander, P. (2008). *Liveness: Performance in a Mediatized Culture* (2nd ed.). Routledge.
- Ching, F. D. K. (2014). *Architecture: Form, Space, and Order* (4th ed.). Wiley.
- Dixon, S. (2007). *Digital Performance: A History of New Media in Theater, Dance, Performance Art, and Installation*. MIT Press.
- Gombrich, E. H. (1995). *The Story of Art* (16th ed.). Phaidon Press.
- Norman, D. A. (2013). *The Design of Everyday Things* (Revised ed.). Basic Books.
