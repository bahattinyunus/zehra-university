[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Atık Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Atık Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Atık Yönetimi** programını ayakta tutan temel kütle korunumu ve termodinamik yasalarını, döngüsel ekonomi ve atık hiyerarşisi ilkelerini, tehlikeli/tıbbi/evsel atık sınıflandırmasını ve saha güvenliği (İSG) aksiyomlarını inceler. Kademe 02–04 arasındaki geri dönüşüm teknolojileri, düzenli depolama, kompost/biyogaz sistemleri, atık su çamuru ve çevre mevzuatı dersleri bu kuramsal temel üzerine kurulur.

---

## 1. Disiplinin Doğası ve Epistemik Çekirdek İlkeler

Atık yönetimi, yalnızca çöplerin toplanıp şehirden uzaklaştırılması değildir. Doğada hiçbir madde “yok olmaz”; yalnızca biçim ve faz değiştirir. Doğru yönetilmeyen katı, sıvı veya tehlikeli bir atık; yeraltı sularını sızıntı suyuyla kirletir, metan salımıyla iklim değişikliğini hızlandırır, toprağa ağır metal bırakır ve halk sağlığını tehdit eder. Buna karşılık kaynağında doğru ayrıştırılmış bir atık akışı, ikincil ham madde, organik kompost veya yenilenebilir biyogaz enerjisine dönüşerek döngüsel ekonominin en değerli girdisi hâline gelir.

Bu nedenle atık yönetimi teknikeri üç epistemik çekirdek ilkeyi esas alır. İlki **güvenli saha, atölye ve İSG kültürüdür**. Toplama, ayrıştırma, numune alma ve arıtma tesislerinde kesici-delici riskler, kimyasal maruziyet, biyolojik etkenler ve kapalı alan gazları (metan, $\text{H}_2\text{S}$) ciddi tehlike oluşturur; kilitleme-etiketleme (LOTO), gaz ölçümü ve uygun KKD (nitril/delinmez eldiven, FFP2/gaz maskesi, çelik burunlu çizme) zorunludur. İkinci ilke **ölçüm, kütle dengesi ve kök neden analizidir**. Atık akışlarını tahmine değil, tartım, nem, kalori değeri, organik madde ve bileşim analizlerine (atık karakterizasyonu) dayandırmak gerekir. Üçüncü ilke ise **standartlara ve mevzuata uygun yönetimdir**. Tüm kodlama (Atık Yönetimi Yönetmeliği 6 haneli atık kodları), geçici depolama, lisanslı taşıma (MoTAT) ve Sıfır Atık kayıtları eksiksiz biçimde belgelenir.

<!-- uaos:gorsel -->
![Geri dönüşüm](../../../assets/lessons/recycling.webp)

> **🔎 Kavram Odağı · Geri dönüşüm** — Geri dönüşüm terim olarak, kullanım dışı kalan geri dönüştürülebilir atık malzemelerin çeşitli geri dönüşüm yöntemleri ile ham madde olarak tekrar imalat süreçlerine kazandırılmasıdır. Tüketilen maddelerin yeniden geri dönüşüm halkası içine katılabilmesi ile öncelikle ham madde ihtiyacı azalır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Geri_d%C3%B6n%C3%BC%C5%9F%C3%BCm)
>
> *Görsel: Wikimedia Commons · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:RecyclingSymbolGreen.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Atık Yönetimi Aksiyomları

### 2.1 Atık Yönetimi Hiyerarşisi (Öncelik Piramidi)
Avrupa Birliği Çerçeve Direktifi ve Türkiye'nin Atık Yönetimi Yönetmeliği'ne göre en doğru atık yönetimi, **atığın hiç oluşmamasını** sağlamaktır. Öncelik sırası yukarıdan aşağıya şöyledir:
1. **Önleme (Prevention):** Üretim ve tüketim aşamasında atık oluşumunu azaltmak.
2. **Yeniden Kullanım (Reuse):** Ürünü ham maddeye ayırmadan aynı veya benzer amaçla tekrar kullanmak.
3. **Geri Dönüşüm ve Organik Geri Kazanım:** Kâğıt, cam, metal, plastik ve kompostlanabilir atığı yeni ürüne çevirmek.
4. **Enerji Geri Kazanımı:** Geri dönüştürülemeyen kalorifik fraksiyonları (ATY/RDF) veya biyogazı enerjiye dönüştürmek.
5. **Bertaraf (Son Çare):** Sadece diğer tüm seçeneklerden sonra düzenli depolama veya güvenli yakma uygulamak.

### 2.2 Kütlenin Korunumu ve Tesis Kütle Dengesi
Bir ayırma, kompostlama veya geri dönüşüm tesisine giren toplam atık kütlesi, çıkan ürünlere, yan ürünlere, nem/gaz kaybına ve bakiye atığa eşit olmak zorundadır:

$$\sum m_{\text{giren}} = \sum m_{\text{geri kazanılan}} + \sum m_{\text{gaz/nem kaybı}} + \sum m_{\text{bakiye}}$$

Bu yasa sayesinde tesisin **gerçek geri kazanım oranı** nesnel olarak ölçülür:

$$\eta_{\text{gk}} = \frac{m_{\text{geri kazanılan}}}{m_{\text{giren}}} \times 100$$

### 2.3 Kompostlamada Karbon-Azot (C/N) Oranı ve Nem Dengesi
Organik atıkların aerobik (oksijenli) biçimde stabil komposta dönüşmesinde mikroorganizmalar enerji için karbona (C), hücre sentezi için azota (N) ihtiyaç duyar. İdeal başlangıç **C/N oranı 25:1 ile 30:1**, ideal nem oranı ise **%50–60** aralığındadır. Azot fazla olursa amonyak kokusu yayılır; karbon fazla olursa bozunma yavaşlar.

| Atık Sınıfı | Örnek Materyaller | Tipik Atık / Konteyner Rengi | Temel Yönetim ve Güvenlik Kuralı |
| :--- | :--- | :--- | :--- |
| **Geri Dönüştürülebilir Ambalaj** | Kâğıt/karton, plastik, cam, metal | Mavi / Sarı / Yeşil / Gri (Sıfır Atık) | Kuru ve temiz biçimde **kaynağında ayrı biriktirme** |
| **Organik / Biyobozunur Atık** | Gıda artıkları, park-bahçe budama atığı | Kahverengi | Kompost veya anaerobik çürütme (biyogaz) hattı |
| **Tıbbi / Enfeksiyöz Atık** | Kesici-delici iğneler, kanlı materyal | Kırmızı torba / Sarı delinmez kutu | Evsel atığa asla karıştırılmaz; sterilizasyon/yakma |
| **Tehlikeli Endüstriyel Atık** | Atık yağ, solvent, ağır metalli çamur, pil | Özel sızdırmaz etiketli varil | MoTAT bildirimi, sızdırmaz tava, lisanslı bertaraf |

---

## 3. Kavramsal Atık Yönetimi ve Sıfır Atık Akışı

```mermaid
flowchart LR
    A["Kaynakta Oluşum ve Karakterizasyon"] --> B["Ayrı Biriktirme ve Kodlama"]
    B --> C["Tartım, Örnek Alma ve İSG Kontrolü"]
    C --> D["Mekanik / Biyolojik İşleme veya Geri Dönüşüm"]
    D --> E["Kalite Testi, Ürün veya Güvenli Bertaraf"]
    E -->|"Kütle Dengesi ve Kayıt"| A
```

---

## 4. Adım Adım Çözümlü Uygulama: Kütle Dengesi ve Kompost C/N Hesabı

**Problem A (Tesis Kütle Dengesi ve Verim):** *Bir belediye mekanik ayırma tesisine günde $m_{\text{giren}} = 120\text{ ton}$ karışık kentsel atık gelmektedir. Çıkışta $18\text{ ton}$ kâğıt-karton, $12\text{ ton}$ plastik, $6\text{ ton}$ metal ve $4\text{ ton}$ cam ayrılmaktadır; ayrıca işleme sırasında buharlaşma/nem kaybı $5\text{ ton}$ olarak ölçülmektedir. Kalan bakiye atık miktarını ve tesisin malzeme geri kazanım oranını ($\eta_{\text{gk}}$) hesaplayınız.*

**Çözüm:**
1. Geri kazanılan toplam malzeme kütlesi:
   $$m_{\text{geri kazanılan}} = 18 + 12 + 6 + 4 = 40\text{ ton/gün}$$
2. Kütlenin korunumu denkleminden bakiye atık:
   $$m_{\text{bakiye}} = 120 - (40 + 5) = 75\text{ ton/gün}$$
3. Geri kazanım oranı:
   $$\eta_{\text{gk}} = \frac{40}{120} \times 100 \approx \%33.3$$
4. **Değerlendirme:** Karışık toplanan atıkta kirlilik nedeniyle verim sınırlıdır. Aynı belediye **kaynağında ayrı toplama** uyguladığında ıslak organik fraksiyonun kâğıdı kirletmesi önlenir ve hem kâğıt kalitesi hem de geri kazanım oranı ciddi ölçüde artar.

**Problem B (Organik Karışım C/N Dengeleme):** *Bir bahçeden elde edilen kuru yaprakların C/N oranı 60:1, mutfak sebze atıklarının C/N oranı 15:1'dir. İdeal kompost başlangıcı (30:1) için her 1 birim kuru yaprağa kabaca kaç birim mutfak atığı karıştırılmalıdır?*
Basit ağırlıklı ortalama denklemiyle (eşit kütleli nem-azot varsayımı altında yaklaşım):
$$\frac{60(1) + 15(x)}{1 + x} = 30 \implies 60 + 15x = 30 + 30x \implies 15x = 30 \implies x = 2$$
Yani yaklaşık **1 kısım kuru yaprağa 2 kısım yaş mutfak atığı** eklemek dengeli bir başlangıç karışımı verir (hassas tasarımda her materyalin kuru madde ve gerçek azot yüzdesi laboratuvar analiziyle kullanılır).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İlk büyük yanılgı, **“plastiklerin hepsi geri dönüştürülür, yeter ki mavi kutuya atalım”** inancıdır. Gerçekte yağlı gıda kutuları, kirlenmiş poşetler ve çok katmanlı kompozit ambalajlar mekanik geri dönüşüm hattını tıkayabilir ve tüm partinin reddedilmesine (*wish-cycling* — temenni kaynaklı yanlış ayrıştırma) yol açabilir. Geri dönüşümün başarısı kutunun varlığından çok **temiz ve doğru ayrıştırmaya** bağlıdır.

İkinci yanılgı, **yakma (enerji geri kazanımı) ile geri dönüşümün eşdeğer** olduğunu sanmaktır. Bir plastik veya kâğıdı yakmak onu yalnızca bir kez enerjiye çevirir ve yeni ham madde üretimini engellemez; oysa atık hiyerarşisinde önleme, yeniden kullanım ve geri dönüşüm daima enerji geri kazanımından üstündür.

Üçüncü yanılgı ise **tehlikeli atıkları “seyreltirsek zararsız olur”** düşüncesidir. Ağır metaller, atık yağlar veya solventler suyla seyreltildiğinde zehirlilikleri yok olmaz; aksine daha geniş bir ekosisteme ve yeraltı su kaynağına dağılır. Doğru yöntem kaynağında tecrit ve lisanslı bertaraftır.

---

## 6. Öz Değerlendirme Soruları

1. Atık yönetimi hiyerarşisinde neden *önleme* ve *yeniden kullanım*, *geri dönüşüm*ün üzerinde yer alır? *(İpucu: Enerji, su ve taşıma maliyeti ile malzeme kaybı.)*
2. Bir ayırma tesisine giren $80\text{ ton}$ atıktan $22\text{ ton}$ geri dönüştürülebilir malzeme elde ediliyor ve $6\text{ ton}$ nem kaybı oluyorsa bakiye atık ve geri kazanım oranı kaçtır? *(İpucu: Kütle dengesi.)*
3. *Wish-cycling* (temenni kaynaklı yanlış ayrıştırma) bir geri dönüşüm tesisinin ürün kalitesini ve ekonomisini nasıl bozar? *(İpucu: Kontaminasyon, parti reddi, ayıklama maliyeti.)*
4. Kompost yığınında C/N oranı 10:1'e düştüğünde hangi koku ve süreç problemi beklenir; bunu dengelemek için hangi malzeme eklenmelidir? *(İpucu: Amonyak gazı; kuru yaprak/talaş gibi karbon kaynağı.)*
5. Tıbbi kesici-delici atıkların evsel atık torbasına karıştırılmasının doğuracağı iki ciddi İSG ve halk sağlığı riskini açıklayınız. *(İpucu: Yaralanma ve kan yoluyla bulaşan enfeksiyon.)*

---

## Kaynakça

- **T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı**, *Atık Yönetimi Yönetmeliği*, *Sıfır Atık Yönetmeliği* ve *Tıbbi Atıkların Kontrolü Yönetmeliği*.
- **G. Tchobanoglous & F. Kreith**, *Handbook of Solid Waste Management*, McGraw-Hill.
- **P. A. Vesilind, W. A. Worrell & D. R. Reinhart**, *Solid Waste Engineering*, Cengage Learning.
- **E. Epstein**, *Industrial Composting: Environmental Engineering and Facilities Management*, CRC Press.
- **TSE / MEB Modülleri**, *Teknik Resim, Ölçme Bilgisi ve Çevre/İSG Uygulamaları*.
- **M. Braungart & W. McDonough**, *Cradle to Cradle: Remaking the Way We Make Things*, North Point Press.
