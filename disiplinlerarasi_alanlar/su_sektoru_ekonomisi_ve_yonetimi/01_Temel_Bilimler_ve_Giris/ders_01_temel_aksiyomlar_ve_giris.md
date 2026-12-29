[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Su Sektörü Ekonomisi ve Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Su Sektörü Ekonomisi ve Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Su Sektörü Ekonomisi ve Yönetimi** disiplinini ayakta tutan iktisadi, hidrolojik ve yönetişimsel aksiyomları tanıtır. Kademe 02–04 arasındaki tüm su fiyatlandırması, kayıp-kaçak (NRW) yönetimi, tuzdan arındırma (desalinasyon) fizibilitesi, havza tahsisi ve iklim uyum dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Su hem yaşamın ikamesiz bir **temel insan hakkı** hem de kıt, enerji-yoğun biçimde taşınan ve arıtılan bir **ekonomik kaynaktır**. 1992 **Dublin İlkeleri** suyun sonlu ve kırılgan bir kaynak olduğunu, yönetimin katılımcı yürütülmesini ve tüm rekabetçi kullanımlarında (tarım ~%70, sanayi ~%20, evsel ~%10) ekonomik değer taşıdığını uluslararası düzeyde tescillemiştir. Garrett Hardin'in tanımladığı **ortak malların trajedisi** (ör. aşırı çekilen yeraltı suyu akiferleri) ve Elinor Ostrom'un topluluk temelli havza yönetimi çalışmaları, su sektörünün yalnızca piyasaya ya da yalnızca merkezi bürokrasiye bırakılamayacağını göstermiştir.

İklim değişikliği, kentleşme ve artan enerji maliyetleri karşısında modern su yönetimi; “daha fazla baraj yapma” (arz odaklı) paradigmasından, **kayıp-kaçak azaltma, kademeli tarife, atıksuyun yeniden kullanımı, damla sulama ve sürdürülebilir desalinasyon** odaklı **entegre su kaynakları yönetimine (IWRM)** evrilmektedir.

---

## 1. Epistemik Çekirdek İlkeler

- **Teşvikler ve Fırsat Maliyeti:** Su tahsisini ve tarife politikasını hem çiftçinin/hanehalkının fiyat esnekliğine hem de gelecek kuşakların akifer/havza fırsat maliyetine göre tasarlamak; ücretsiz/aşırı sübvanse suyun israf teşviki yarattığını görmek.
- **Denge, Tam Maliyet Geri Kazanımı ve Sosyal Adalet:** Altyapı yatırımlarını (iletim hattı, arıtma, ters osmoz tesisi) yaşam döngüsü nakit akışıyla (NPV/LCOW) değerlendirirken, temel içme-kullanma hakkını **artan kademeli tarife (IBT)** ile korumak.
- **Nedensel Çıkarım ve Su Muhasebesi:** Fiziki su kaybını (boru patlağı), idari kaybı (sayaç hatası/kayıt dışı) ve iklim kaynaklı kuraklık etkisini ekonometrik ve hidrolojik ölçümle titizlikle ayırmak.
- **Su–Enerji–Gıda Bağı (Nexus):** Her metreküp suyun pompalama, arıtma ve desalinasyon yoluyla enerji tükettiğini; gıda üretiminin ise “sanal su” (*virtual water*) ticaretiyle doğrudan bağlantılı olduğunu hesaba katmak.

<!-- uaos:gorsel -->
![Desalinasyon](../../../assets/lessons/desalination.webp)

> **🔎 Kavram Odağı · Desalinasyon** — Desalinasyon, tuzlu sudaki mineral bileşenleri uzaklaştıran bir işlemdir. Daha genel olarak, tuzdan arındırma, tarım için bir sorun olan toprağın tuzdan arındırılmasında olduğu gibi, hedef bir maddeden tuzların ve minerallerin uzaklaştırılması anlamına gelir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Desalinasyon)
>
> *Görsel: James Grellier · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Reverse_osmosis_desalination_plant.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Net Bugünkü Değer (NPV) ve Seviyelendirilmiş Su Maliyeti (LCOW)
Su altyapı yatırımlarının (baraj, yenileme hattı, ters osmoz desalinasyon) fizibilitesi paranın zaman değeriyle değerlendirilir:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}$$

Bir su kaynağının veya desalinasyon tesisinin metreküp başına toplam yaşam döngüsü maliyeti (**LCOW**):

$$\mathrm{LCOW} = \frac{\sum_{t=0}^{T} (CAPEX_t + OPEX_t) / (1+r)^t}{\sum_{t=0}^{T} Q_t / (1+r)^t} \quad [\text{USD}/\text{m}^3]$$

### Fisher Denklemi ve Doğrusal Regresyon (OLS)
Uzun vadeli su altyapısı tarifelerinin enflasyondan arındırılmış reel getirisi Fisher denklemiyle ($1 + i = (1 + r)(1 + \pi^e)$), fiyatın veya sıcaklığın su talebi üzerindeki etkisi ise ekonometrik regresyonla ($y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$) modellenir.

### Gelir Getirmeyen Su (NRW) Oranı
Şebekeye verilen suyun ne kadarının faturalandırılmadan kaybedildiğini gösteren temel verimlilik metriği:

$$\mathrm{NRW (\%)} = \frac{V_{\text{sistem giriş}} - V_{\text{faturalanan}}}{V_{\text{sistem giriş}}} \times 100\%$$

### Fiyat Esnekliği ve Kademeli Tarife (IBT) Dengesi
Talep fiyat esnekliği $\varepsilon_d = (\%\Delta Q)/(\%\Delta P)$ evsel zorunlu tüketimde düşük ($-0.1$ ile $-0.3$), bahçe sulama/lüks kullanımda daha yüksektir ($-0.5$ ile $-1.0$). Artan kademeli tarife ilk kademede düşük gelirli haneleri korurken üst kademelerde yüksek marjinal fiyatla tasarruf teşvik eder.

| Su Yönetimi Aracı | Temel Ekonomi İlkesi | Tipik Avantaj / Risk | Başlıca Metrik |
| :--- | :--- | :--- | :--- |
| **Kayıp-Kaçak (NRW) Onarımı** | Arzı yeni kaynak yerine kaybı önleyerek artırma | Çoğu zaman en düşük marjinal maliyet; saha izleme ister | NRW (%), $\text{m}^3/\text{km}\cdot\text{gün}$ |
| **Artan Kademeli Tarife (IBT)** | Hak temelli erişim + israfa marjinal fiyat | Sosyal adalet sağlar; çok haneli konutta sapabilir | Maliyet geri kazanım oranı (%) |
| **Ters Osmoz Desalinasyon** | İklimden bağımsız deniz suyu arzı | Yüksek güvenilirlik; enerji ve *brine* (salamura) maliyeti | $\text{kWh}/\text{m}^3$, LCOW |
| **Arıtılmış Atıksu Yeniden Kullanım** | Döngüsel ekonomi ve tatlı su ikamesi | Tarımsal/endüstriyel rahatlama; kalite ve algı yönetimi | Yeniden kullanım payı (%) |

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

## 4. Adım Adım Çözümlü Örnek ve NRW / Desalinasyon Atölyesi

**Problem:** Kıyı şeridindeki bir belediye su idaresi şebekeye yıllık $V_{\text{giriş}} = 40\ \text{milyon m}^3$ su vermekte, ancak yalnızca $V_{\text{fat}} = 24\ \text{milyon m}^3$ suyu faturalandırabilmektedir. Büyüyen talep için idare iki seçeneği kıyaslamaktadır:
- **Seçenek A — Ters Osmoz Desalinasyon Tesisi:** Yıllık $8\ \text{milyon m}^3$ yeni su üretimi; yaklaşık LCOW $= 1.10\ \text{USD/m}^3$ (enerji yoğunluğu $\approx 3.5\ \text{kWh/m}^3$).
- **Seçenek B — Şebeke NRW Rehabilitasyonu:** Kayıp-kaçak oranını mevcut seviyeden **%25**'e indirme; kurtarılan su için hesaplanan seviyelendirilmiş rehabilitasyon maliyeti $= 0.45\ \text{USD/m}^3$.

(a) Mevcut NRW oranını ve kayıp su hacmini bulunuz. (b) Seçenek B ile kurtarılacak su hacmini ve iki seçeneğin yıllık eşdeğer maliyetlerini karşılaştırınız.

**Adım 1 — Mevcut NRW Oranı:**

$$\mathrm{NRW}_{\text{mevcut}} = \frac{40 - 24}{40} \times 100\% = \frac{16}{40} \times 100\% = \mathbf{40.0\%}$$

Yılda $16\ \text{milyon m}^3$ su kayıp-kaçak ve kayıt dışı kullanımda yitirilmektedir.

**Adım 2 — NRW %25'e İndirilirse Kurtarılan Su Hacmi:**
Kayıp oranı %25'e indiğinde yeni faturalanan hacim $V_{\text{yeni}} = 40 \times (1 - 0.25) = 30\ \text{milyon m}^3$ olur. Kurtarılan (ilave faturalanabilir) su miktarı:

$$\Delta V = 30 - 24 = \mathbf{6.0\ \text{milyon m}^3/\text{yıl}}$$

**Adım 3 — Birim Maliyet ve Yıllık Enerji Kıyaslaması:**
- **Seçenek A (Desalinasyon, $6\ \text{M m}^3$ eşdeğeri):** $6 \times 1.10 = 6.60\ \text{M USD/yıl}$ ve yıllık $\approx 21\ \text{GWh}$ elektrik tüketimi (+ salamura deşarjı çevresel maliyeti).
- **Seçenek B (NRW Onarımı, $6\ \text{M m}^3$):** $6 \times 0.45 = \mathbf{2.70\ \text{M USD/yıl}}$.

**Politika Kararı:** Önce NRW rehabilitasyonu uygulanarak metreküp başına **$0.65\ \text{USD}$ daha ucuza** ve ek enerji/salamura yükü olmadan $6\ \text{M m}^3$ su kazanılır. Desalinasyon yalnızca verimlilik ve yeniden kullanım tükendikten sonra kalan kritik açık için tamamlayıcı kaynak olarak planlanmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Su Çok Ucuz Olmalı ki Fakirler Mağdur Olmasın” Yanılgısı:** Genel ve aşırı sübvanse düşük su fiyatı en çok büyük bahçeli zengin haneleri ve verimsiz tarımı ödüllendirir; gelir yetersizliğinden bakım yapamayan idare şebekeyi çürütür. Doğru araç genel ucuzluk değil, **ilk kademesi sübvanse edilen IBT ve hedefli sosyal destektir**.
2. **“Desalinasyon Sonsuz ve Sorunsuz Su Sağlar” Yanılgısı:** Ters osmoz ciddi elektrik tüketir ($\sim 3\text{–}4\ \text{kWh/m}^3$), yüksek karbon ayak izi bırakabilir ve yoğun tuzlu atık (*brine*) deniz ekosistemini baskılar.
3. **Sanal Su Ticaretinin Görmezden Gelinmesi:** Kurak bir bölgenin yüksek su tüketen ihraç ürünlerine (ör. sulu yem, bazı lif/tarım ürünleri) aşırı odaklanması, fiilen yerel akiferlerin dışarıya ihraç edilmesi demektir.
4. **Sadece Arıza Sonrası Müdahale (Reaktif Bakım):** Akustik sızıntı dinleme, basınç yönetimi (DMA bölgelendirmesi) ve akıllı sayaç olmadan NRW sürdürülebilir biçimde düşürülemez.

---

## 6. Öz Değerlendirme Soruları

1. Bir kentte ortalama su talebinin fiyat esnekliği $\varepsilon_d = -0.25$ ise su fiyatına yapılan %20'lik reel artış talep hacmini yaklaşık yüzde kaç azaltır?
   *İpucu: $\%\Delta Q = \varepsilon_d \cdot \%\Delta P$ ilişkisini kullanınız.*
2. Yukarıdaki belediye örneğinde NRW %40'tan %20'ye indirilseydi yıllık kaç milyon $\text{m}^3$ su kurtarılırdı?
   *İpucu: $40 \times (0.40 - 0.20)$ farkını hesaplayınız.*
3. Elinor Ostrom'un çalışmalarına göre, bir yeraltı suyu akiferinde “ortak malların trajedisini” önlemek için hangi iki yönetişim ilkesi kritiktir?
   *İpucu: Açık sınırlar/kullanıcı izleme ve yerel olarak kabul edilen kademeli yaptırımları açıklayınız.*
4. Bir belediyenin su tarifelerinde enflasyon %40 iken nominal tarife yalnızca %15 artırılırsa altyapı yatırım kapasitesi Fisher denklemi ışığında nasıl etkilenir?
   *İpucu: Reel tarife değişimini $(1.15/1.40 - 1)$ olarak hesaplayınız.*
5. Su kıtlığı yaşayan bir kıyı kentinde desalinasyon tesisi neden yenilenebilir enerji ve enerji geri kazanım cihazlarıyla (*ERD*) eşleştirilir?
   *İpucu: OPEX içindeki elektrik payı ve karbon yoğunluğunu değerlendiriniz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Su Sektörü Ekonomisi ve Yönetimi* için en az 12 temel kavramı (Dublin ilkeleri, IWRM, NRW, IBT, LCOW, NPV, desalinasyon, sanal su, ortak malların trajedisi, DMA, fiyat esnekliği, su-enerji-gıda bağı) neden-sonuç oklarıyla görselleştirin.
2. **Maliyet Sıralaması:** Yerel bir belediye için NRW azaltma, atıksu geri kazanımı, yağmur suyu hasadı ve desalinasyon seçeneklerini tahmini $\text{USD/m}^3$ aralığına göre sıralayıp gerekçelendirin.
3. **Fisher / Tarife Hesabı:** Reel enflasyon %25, hedef reel yatırım getirisi %6 ise gereken nominal tarife artış oranını tam Fisher formülüyle bulun.
4. **Eleştirel Literatür Özeti:** BM Dünya Su Gelişim Raporu özeti veya E. Ostrom'un *Governing the Commons* eserinin ilgili bölümünden 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **G. N. Mankiw** — *Principles of Economics*, Cengage.
- **R. A. Brealey, S. C. Myers & F. Allen** — *Principles of Corporate Finance*, McGraw Hill.
- **J. M. Wooldridge** — *Introductory Econometrics*, Cengage.
- **J. C. Hull** — *Options, Futures, and Other Derivatives*, Pearson.
- **E. Ostrom** — *Governing the Commons*, Cambridge University Press.
- **A. Dinar, A. Pochat & J. Albiac-Murillo** — *Water Pricing Experiences and Innovations*, Springer.
