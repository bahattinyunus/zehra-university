[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Lojistik: Temel Aksiyomlar ve Kuramsal Giriş
### *Lojistik · Kademe 01 Ders ve Uygulama Modülü*

> *“Amatörler taktiklerden söz eder; profesyoneller ise lojistikten.” — **Modern harekât ve tedarik zinciri yönetiminin klasik ilkesi***

Lojistik, hammaddenin kaynağından son tüketiciye kadar uzanan tüm fiziksel ürün, bilgi ve finansal akışların en düşük toplam maliyetle ve en yüksek hizmet düzeyiyle planlanması, uygulanması ve denetlenmesi bilimidir. Bir ürünün rafta doğru zamanda bulunması, soğuk zincirin bozulmadan bir aşının hastaneye ulaşması, konteyner limanındaki beklemenin dakikalara indirilmesi ya da tersine lojistikle atığın geri dönüştürülmesi; tamamen lojistik aksiyomların hassas dengesine dayanır. Bu modül, Kademe 02–04 arasındaki depolama, taşımacılık modları, dış ticaret/Incoterms ve envanter yönetimi derslerinin kuramsal temelini oluşturur.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Lojistik bilimi geleneksel olarak **7 Doğru İlkesi** ile özetlenir: doğru ürünün, doğru miktarda, doğru durumda, doğru yerde, doğru zamanda, doğru müşteriye ve doğru maliyetle ulaştırılması. Bu ilke görünürde yalın olsa da pratikte birbirleriyle çelişen hedefleri yönetmeyi zorunlu kılar. Örneğin taşıma maliyetini düşürmek için yavaş denizyolunu seçmek teslim süresini ve stokta bekleyen sermaye maliyetini artırır; stokları sıfıra yakın tutmak (*Just-in-Time*) depo giderini azaltırken tedarik kesintisi karşısında üretim duruşu riskini büyütür. Dolayısıyla lojistiğin gerçek sanatı **toplam maliyet ödünleşimi**dir (*total landed cost trade-off*).

İkinci epistemik sütun **görünürlük, standartlaşma ve izlenebilirlik**tir. Palet ölçüleri (örneğin EUR/EPAL $800 \times 1200\text{ mm}$), konteyner boyutları (20' ve 40' ISO TEU/FEU), barkod/GS1-128 ve RFID etiketleri tüm küresel tedarik zincirinin ortak dilidir. Bilgi akışı fiziksel akıştan hızlı hareket etmediğinde liman tıkanıklığı, yanlış sevkiyat ve envanter körlüğü (*kamçı etkisi / bullwhip effect*) kaçınılmaz hâle gelir.

Üçüncü sütun ise **operasyonel güvenlik ve sürdürülebilirlik**tir. Depo içinde forklift-yaya ayrımı, raf taşıma kapasitesi limitleri, yük sabitleme (*lashing*) kuralları ve tehlikeli madde taşımacılığında ADR/IMDG yönetmelikleri doğrudan insan hayatını ve çevreyi korur. Ayrıca yeşil lojistik çerçevesinde boş dönüşlerin azaltılması, rota optimizasyonu ve intermodal taşımacılık karbon ayak izini düşürmenin temel araçlarıdır.

<!-- uaos:gorsel -->
![Palet](../../../assets/lessons/pallet.webp)

> **🔎 Kavram Odağı · Palet** — Palet, dış ambalajın en önemli parçası olup, paketlenmiş ürünlerin forklift ya da transpalet aracılığı ile kolaylıkla taşınabilmesi için ahşap, plastik, metal veya bunların bileşiminden hazırlanmış malzemelerdir. Genellikle ahşap malzemeden üretilen paletler, daha dayanıklı olması için nervürlü özel çivilerle birleştirilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Palet_%28ambalaj%29)
>
> *Görsel: Dbenbenn · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Wooden_pallet_with_glove.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Ekonomik Sipariş Miktarı (EOQ — Wilson Modeli)

Envanter yönetiminin temel aksiyomu, sipariş verme maliyeti ($S$) ile birim yıllık stok taşıma maliyeti ($H$) arasındaki dengeyi kurmaktır. Yıllık talep $D$ sabit ve teslim süresi deterministik olduğunda toplam yıllık envanter maliyetini en aza indiren optimum sipariş miktarı ($EOQ$):

$$\mathrm{EOQ} = \sqrt{\frac{2 \cdot D \cdot S}{H}}$$

Bu formül; talep değişkenliği yüksekse, miktar iskontosu varsa veya raf ömrü/depo hacmi kısıtlıysa doğrudan uygulanamaz; ek olarak **emniyet stoğu** ve **yeniden sipariş noktası** ($\mathrm{ROP}$) eklenmelidir:

$$\mathrm{ROP} = d \cdot L + SS$$

Burada $d$ ortalama günlük talep, $L$ tedarik süresi (gün) ve $SS$ talep belirsizliğini karşılayan emniyet stoğudur.

### Hacimsel Ağırlık (Desi / Chargeable Weight) İlkesi

Taşımacılıkta araçlar hem ağırlık hem de hacimle sınırlıdır. Pamuk gibi hafif ama çok yer kaplayan yüklerin adil fiyatlandırılması için gerçek brüt ağırlık ile hacimsel ağırlık karşılaştırılır ve **büyük olan** ücretlendirilir:

$$W_{\text{hacimsel (hava)}} = \frac{L \cdot W \cdot H\ (\text{cm})}{6.000}\ [\text{kg}], \qquad \text{Kurye / Desi} = \frac{L \cdot W \cdot H\ (\text{cm})}{3.000}$$

### Little Yasası (Süreç Akışı ve Depo İçerideki Yük)

Kararlı bir depo veya terminal sisteminde sistemdeki ortalama birim sayısı ($L$), ortalama varış/çıkış hızı ($\lambda$) ile bir birimin sistemde geçirdiği ortalama sürenin ($W$) çarpımına eşittir:

$$L = \lambda \cdot W$$

### Başlıca Taşımacılık Modlarının Karşılaştırması

| Mod | Birim Maliyet | Hız | Kapasite & Esneklik | Karbon Yoğunluğu (g/ton-km) |
| :--- | :--- | :--- | :--- | :--- |
| **Denizyolu** | En Düşük | En Yavaş | Çok yüksek kapasite, liman bağımlı | En Düşük |
| **Demiryolu** | Düşük | Orta | Yüksek hacim, sabit hat | Çok Düşük |
| **Karayolu** | Orta–Yüksek | Hızlı (kısa/orta) | Kapıdan kapıya en esnek mod | Orta–Yüksek |
| **Havayolu** | En Yüksek | En Hızlı | Acil, hafif ve yüksek değerli yük | En Yüksek |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Modern bir depo ve dağıtım merkezinde fiziksel akış, siparişin WMS (Depo Yönetim Sistemi) üzerinden alınmasından mal kabul, adresleme, toplama, paketleme, yükleme ve teslim teyidine (POD) kadar kesintisiz bir veri döngüsüyle izlenir.

```mermaid
flowchart LR
    A["Sipariş / Talep ve Tedarik Planlama"] --> B["Mal Kabul, Kalite Kontrol ve Barkodlama"]
    B --> C["Adresli Depolama (ABC / FEFO / FIFO)"]
    C --> D["Sipariş Toplama, Paketleme ve Hacim Kontrolü"]
    D --> E["Rota Planlama, Yük Sabitleme ve Sevkiyat"]
    E -->|"POD, KPI ve Tersine Lojistik"| A
```

Bu mimaride **FIFO** (*ilk giren ilk çıkar*) genel ürünlerde stok yaşlanmasını önlerken, gıda ve ilaçta **FEFO** (*son kullanma tarihi en yakın olan ilk çıkar*) zorunludur. Ayrıca **ABC analizi**yle yüksek cirolu/hızlı dönen ürünlerin (*A grubu*) sevkiyat kapısına en yakın alanlara yerleştirilmesi depo içi yürüme süresini çarpıcı biçimde azaltır.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: EOQ, Yeniden Sipariş Noktası ve Havayolu Ücretlendirilebilir Ağırlık Hesabı

Bir yedek parça dağıtım merkezi bir üründen yılda $D = 12.000$ adet satmaktadır (yıl = $300$ iş günü). Her siparişin idari/lojistik açılış maliyeti $S = 400\text{ TL}$, bir adet ürünün yıllık stokta tutma maliyeti $H = 24\text{ TL/adet-yıl}$'dır. Tedarik süresi $L = 5$ gün ve hedeflenen emniyet stoğu $SS = 100$ adettir. Ayrıca acil bir ihracat kolisinin ölçüleri $60\text{ cm} \times 50\text{ cm} \times 40\text{ cm}$, gerçek brüt ağırlığı $16\text{ kg}$ olarak ölçülmüştür.

**Adım 1 — Ekonomik Sipariş Miktarı (EOQ):**
$$\mathrm{EOQ} = \sqrt{\frac{2 \times 12.000 \times 400}{24}} = \sqrt{\frac{9.600.000}{24}} = \sqrt{400.000} \approx 632\text{ adet}$$
Yıllık yaklaşık sipariş sayısı ise $12.000 / 632 \approx 19$ sipariştir.

**Adım 2 — Yeniden Sipariş Noktasının (ROP) Belirlenmesi:**
Günlük ortalama talep $d = 12.000 / 300 = 40\text{ adet/gün}$.
$$\mathrm{ROP} = (40 \times 5) + 100 = 300\text{ adet}$$
Yani depo envanteri $300$ adede düştüğü an yeni bir $632$ adetlik sipariş tetiklenmelidir.

**Adım 3 — Hava Kargoda Ücretlendirilebilir Ağırlık (Chargeable Weight):**
$$W_{\text{hacimsel}} = \frac{60 \times 50 \times 40}{6.000} = \frac{120.000}{6.000} = 20.0\text{ kg}$$
Gerçek ağırlık $16.0\text{ kg}$ olmasına karşın hacimsel ağırlık $20.0\text{ kg}$ daha büyük olduğundan taşıyıcı faturalandırmayı **$20.0\text{ kg}$** üzerinden yapacaktır. Bu nedenle ambalaj içindeki gereksiz hava boşluklarını küçültmek doğrudan navlun maliyetini düşürür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Lojistik ve Maliyet Gerçeği | Operasyonel Risk |
| :--- | :--- | :--- |
| *“En ucuz navlun teklifi daima en ekonomik lojistik çözümdür.”* | Gecikme, hasar, yüksek stok bağlama maliyeti ve liman demuraj giderleri toplam maliyeti katlayabilir. | Görünmeyen maliyetlerle kârlılığın erimesi. |
| *“Yüksek stok tutmak her zaman müşteri memnuniyetini artırır.”* | Aşırı stok işletme sermayesini kilitler, raf ömrü kaybı ve depo sıkışıklığı yaratır. | Nakit akışı krizi ve ölü envanter (*dead stock*). |
| *“Kamyona sığabildiği kadar yüklemek verimlidir.”* | Dingil ağırlık sınırları ve ağırlık merkezi dengesizliği devrilme riski ve ağır trafik cezaları doğurur. | Ölümlü kaza ve yükün tamamen kaybedilmesi. |
| *“Bilgi paylaşımını sınırlamak tedarik zincirinde güç kazandırır.”* | Paylaşılmayan gerçek satış verisi üreticinin talebi yanlış tahmin etmesine (*kamçı etkisi*) yol açar. | Aşırı üretim dalgalanmaları ve stok tükenmesi. |

Eleştirel bir bakış açısıyla, son yıllardaki küresel tedarik krizleri aşırı yalın ve tek tedarikçili modellerin kırılganlığını göstermiştir. Modern lojistik stratejisi yalnızca maliyet en aza indirmeye değil, **dirençlilik (*resilience*)** ve alternatif rota/tedarikçi esnekliğine de yatırım yapmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Lojistikte “toplam maliyet ödünleşimi” kavramını havayolu ve denizyolu taşıması üzerinden somut bir örnekle açıklayın.  
   *İpucu:* Navlun bedeli ile stokta bekleme/eskime ve kaybettiğiniz satış maliyetini kıyaslayın.
2. Yıllık talebi $8.000$ adet, sipariş maliyeti $250\text{ TL}$ ve yıllık birim taşıma maliyeti $16\text{ TL}$ olan bir ürünün $\mathrm{EOQ}$ değerini hesaplayın.  
   *İpucu:* $\sqrt{2DS/H}$ bağıntısını kullanın.
3. Gıda ve ilaç depolarında neden FIFO yerine FEFO kuralı zorunlu tutulur?  
   *İpucu:* Farklı üretim partilerinin aynı anda farklı son kullanma tarihleriyle depoya girebilmesini düşünün.
4. Küresel tedarik zincirinde **kamçı etkisi (*bullwhip effect*)** nedir ve hangi bilgi paylaşım adımı bu etkiyi azaltır?  
   *İpucu:* Perakendeciden üreticiye doğru sipariş dalgalanmasının büyümesini ve POS verisi paylaşımını inceleyin.
5. $100 \times 60 \times 50\text{ cm}$ ölçülerinde ve $45\text{ kg}$ gerçek ağırlığındaki bir gönderinin hava kargo (6000 bölenli) ücretlendirilebilir ağırlığı kaç $\text{kg}$'dır?  
   *İpucu:* Hacimsel ağırlığı bulup $45\text{ kg}$ ile karşılaştırın.

---

## Kaynakça

- **Chopra, S.** — *Supply Chain Management: Strategy, Planning, and Operation*: Envanter, kamçı etkisi ve ağ tasarımı kanonu.
- **Ballou, R. H.** — *Business Logistics / Supply Chain Management*: EOQ, ROP, depo ve taşımacılık ekonomisi.
- **Christopher, M.** — *Logistics & Supply Chain Management*: Dirençlilik, çeviklik ve toplam maliyet yaklaşımı.
- **ICC (Milletlerarası Ticaret Odası)** — *Incoterms 2020*: Uluslararası teslim şekilleri, risk ve maliyet devri.
- **UN/ADR** — *Tehlikeli Malların Karayolu ile Uluslararası Taşımacılığına İlişkin Anlaşma*: Güvenlik ve etiketleme kuralları.