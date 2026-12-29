[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Lojistik Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Lojistik Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Lojistik Yönetimi** disiplinini ayakta tutan temel aksiyomları, stok ve taşıma optimizasyonu yasalarını, toplam maliyet yaklaşımını ve hizmet düzeyi ödünleşimlerini tanıtır. Lojistik; ham madde kaynağından son tüketiciye kadar mal, bilgi ve tersine iade akışlarının doğru ürün, doğru miktar, doğru koşul, doğru yer, doğru zaman, doğru müşteri ve doğru maliyetle (*7 Doğru İlkesi*) yönetilmesidir. Kademe 02–04 arasındaki depolama sistemleri, ulaştırma yönetimi, envanter kontrolü, tedarik zinciri analitiği ve yeşil lojistik dersleri bu aksiyomatik temel üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Lojistiğin ilk ilkesi, **parçalı değil toplam maliyet (*total landed cost*) optimizasyonudur**. Taşıma birimi yalnızca navlun faturasını küçültmek için yavaş deniz yoluna geçtiğinde, depoda artan emniyet stoku ve sermaye maliyeti toplamda şirketi zarara uğratabilir. Bu nedenle gerçek değer üretimi, taşıma, depolama, envanter elde tutma ve sipariş karşılama kalemlerinin birlikte dengelenmesiyle sağlanır.

İkinci ilke, **çeviklik, görünürlük ve stratejik ağ uyumudur**. Küresel krizler ve talep dalgalanmaları, yalnızca en düşük maliyetli (*lean*) tedarik zincirlerinin şoklara karşı kırılgan olduğunu göstermiştir. İşletmeler artık maliyet verimliliği ile esneklik ve dayanıklılığı (*resilience*) aynı anda tasarlamak durumundadır.

Üçüncü ilke, **etik operasyon, iş güvenliği ve düşük karbonlu (yeşil) lojistiktir**. Rota birleştirme, boş dönüşlerin (*empty miles*) azaltılması, depo enerji verimliliği ve adil sürücü/çalışan çalışma koşulları sürdürülebilir lojistik yönetişiminin vazgeçilmez bileşenleridir.

<!-- uaos:gorsel -->
![Depo](../../../assets/lessons/warehouse.webp)

> **🔎 Kavram Odağı · Depo** — Depo ya da ambar, Ticari değeri olan mal ve ürünlerin muhafazası amacıyla yapılmış özel yapılardır. Mamul mal üreticileri, ticari işletmeler, ithalat ve ihracat firmaları, toptan satıcılar, perakendeciler, nakliye firmaları gibi pek çok sektör tarafından kullanılmakta olan depolar, daha çok şehirlerin endüstriyel bölgelerinde… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Depo)
>
> *Görsel: Tomwsulcer · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Warehouse_in_New_Jersey_where_trucks_deliver_granite_slabs.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Ekonomik Sipariş Miktarı (EOQ) Yasası
Sabit talep hızı ($D$, adet/yıl), sipariş başına sabit hazırlık/taşıma maliyeti ($S$) ve birim başına yıllık stok elde tutma maliyeti ($H$) altında toplam envanter maliyetini en aza indiren ideal sipariş büyüklüğü **Wilson EOQ formülü** ile bulunur:

$$\mathrm{EOQ} = Q^* = \sqrt{\frac{2 D S}{H}}$$

Bu dengede yıllık sipariş verme maliyeti ile yıllık stok elde tutma maliyeti birbirine tam eşitlenir; yani optimal sipariş noktası bir maliyet ödünleşiminin geometrik denge noktasıdır.

### 2.2. Başabaş Noktası, Birim Ekonomi ve Yatırım Getirisi (ROI)
Üçüncü parti lojistik (**3PL**) veya depo işletmeciliğinde sabit kira/otomasyon giderlerinin ($F$) palet veya gönderi başı katkı payıyla karşılandığı hacim **başabaş noktası**nı, otomasyon/WMS yatırımlarının başarısı ise **yatırım getirisini ($\mathrm{ROI}$)** verir. Kurumsal müşteri portföyünde $\mathrm{LTV}/\mathrm{CAC} \ge 3$ eşiği gözetilir:

$$Q_{\mathrm{BE}} = \frac{F}{P - VC}, \qquad \mathrm{ROI} = \frac{\text{Net Getiri} - \text{Maliyet}}{\text{Maliyet}}, \qquad \frac{\mathrm{LTV}}{\mathrm{CAC}} \ge 3$$

### 2.3. Taşıma Modlarının Ödünleşim Matrisi
Ulaştırma kararı verilirken yalnızca navlun ücreti değil; transit hızı, zamanlama güvenilirliği, karbon salımı ve erişilebilirlik birlikte değerlendirilir:

| Taşıma Modu | Hız | Birim Maliyet (ton-km) | Güvenilirlik / Esneklik | Karbon Ayak İzi | Tipik Yük Profili |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Karayolu** | Orta–Yüksek | Orta–Yüksek | Çok yüksek (kapıdan kapıya) | Yüksek | Kısa/orta mesafe, dağıtım ve son kilometre |
| **Denizyolu** | Düşük | Çok düşük | Orta (hava/liman tıkanıklığı) | Çok düşük | Kıtalararası dökme ve yüksek hacimli konteyner |
| **Demiryolu** | Orta | Düşük | Yüksek (sabit hat) | Çok düşük | Uzun kara mesafeli ağır ve toplu yük |
| **Havayolu** | Çok yüksek | Çok yüksek | Yüksek | Çok yüksek | Acil, bozulabilir, yüksek değerli elektronik/ilaç |
| **İntermodal** | Orta | Düşük–Orta | Yüksek (tek konteynerde geçiş) | Düşük | Liman-iç bölge arası uzun menzilli dengeli akış |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Talep Tahmini & Ağ Tasarımı"] --> B["Tedarik, Mod Seçimi & Stok Stratejisi"]
    B --> C["Depo Kapasitesi, WMS & Ekip Planı"]
    C --> D["Mal Kabul, Toplama, Taşıma & Tersine Akış"]
    D --> E["OTIF, Stok Devir & Hasarsızlık KPI"]
    E -->|"Rota & EOQ Uyarlama"| B
```

Operasyonel başarının ana göstergelerinden biri **OTIF (*On-Time In-Full*)** yani siparişin hem zamanında hem de eksiksiz ve hasarsız teslim edilme oranıdır. Müşteri deneyimi çoğu zaman ortalama teslimat süresinden çok teslimat süresindeki **varyansın (belirsizliğin)** düşürülmesine duyarlıdır.

---

## 4. Adım Adım Çözümlü Örnek ve Vaka Analizi

**Problem:** Bir endüstriyel dağıtım merkezi, yıllık talebi $D = 12.000\text{ adet}$ olan bir yedek parçayı tedarik etmektedir. Her sipariş verildiğinde sabit nakliye, kabul ve evrak maliyeti $S = 250\text{ TL}$'dir. Bir adet parçanın yıllık depo elde tutma maliyeti (sigorta, kira, sermaye maliyeti dâhil) $H = 15\text{ TL/adet-yıl}$ olarak ölçülmüştür. Depo yönetimi aynı zamanda aylık sabit maliyeti $F = 180.000\text{ TL}$ olan yeni bir mikro-dağıtım hücresinin palet başı gelirini $P = 220\text{ TL}$ ve değişken elleçleme maliyetini $VC = 100\text{ TL}$ olarak öngörmektedir. (a) Optimal sipariş miktarını ($\mathrm{EOQ}$), yıllık sipariş sayısını ve toplam yıllık envanter maliyetini hesaplayın. (b) Mikro-dağıtım hücresinin aylık başabaş palet hacmini bulun.

**Çözüm:**

1. **Optimal sipariş miktarı ($\mathrm{EOQ}$):**
   $$Q^* = \sqrt{\frac{2 \cdot 12.000 \cdot 250}{15}} = \sqrt{\frac{6.000.000}{15}} = \sqrt{400.000} \approx 632.5 \approx 633\text{ adet}$$

2. **Yıllık sipariş sayısı ve toplam envanter maliyeti:**
   - Yıllık sipariş sayısı: $D / Q^* = 12.000 / 633 \approx 18.96 \approx 19\text{ sipariş/yıl}$ (yaklaşık her 19 günde bir).
   - Yıllık sipariş maliyeti: $(12.000 / 632.5) \times 250 \approx 4.743\text{ TL/yıl}$.
   - Yıllık elde tutma maliyeti: $(632.5 / 2) \times 15 \approx 4.744\text{ TL/yıl}$.
   - Toplam optimal yıllık envanter maliyeti: $4.743 + 4.744 \approx 9.487\text{ TL/yıl}$.
   Dikkat edilirse iki maliyet kalemi denge noktasında birbirine eşitlenmiştir!

3. **Depo hücresi başabaş palet hacmi:**
   $$Q_{\mathrm{BE}} = \frac{F}{P - VC} = \frac{180.000}{220 - 100} = \frac{180.000}{120} = 1.500\text{ palet/ay}$$
   Bu deponun kârlılığa geçmesi için ayda en az 1.500 palet hareketi (günde yaklaşık 50 palet) yönetmesi gerekir.

4. **Birim doğrulaması:** $\mathrm{EOQ}$ kök içinde $(\text{adet/yıl} \times \text{TL}) / (\text{TL/adet-yıl}) = \text{adet}^2$ boyutunu verdiğinden sonuç doğrudan adet çıkmıştır. Başabaş denkleminde $\text{TL/ay} \div \text{TL/palet} = \text{palet/ay}$ olarak tutarlıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Lojistikte en yaygın yanılgı, **"en düşük stok düzeyinin her zaman en iyi yönetim olduğu" inancıdır**. Yalın (*Just-in-Time*) yaklaşım stok israfını azaltır; ancak tedarik süresi oynaklığı yüksekse sıfır emniyet stoku en küçük gecikmede tüm üretim hattının durmasına (*stoksuzluk maliyeti*) yol açar. Optimum düzey sıfır stok değil, riskle dengelenmiş stoktur.

İkinci yanılgı, **kamçı etkisi (*bullwhip effect*) olgusunu yalnızca müşterilerin kararsızlığına bağlamaktır**. Gerçekte son tüketici talebindeki küçük bir dalgalanma; toplu sipariş verme, fiyat promosyonları, teslim süresi gecikmeleri ve bilgi paylaşımı eksikliği nedeniyle tedarikçiye doğru katlanarak büyür. Çözüm, daha büyük depo değil zincir boyunca şeffaf veri paylaşımıdır.

Üçüncü eleştirel nokta, **EOQ formülünün gerçek dünyadaki tüm kısıtları kapsadığı varsayımıdır**. Klasik EOQ; sabit talep, sıfır miktar indirimi, sonsuz depo kapasitesi ve anında teslim varsayar. Raf ömrü kısa ürünlerde, hacimsel iskontolarda veya mevsimsel zirvelerde formül yalnızca başlangıç referansı olarak alınmalı, ek kısıtlarla uyarlanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. **EOQ formülünde yıllık sipariş verme maliyeti ($S$) yazılım otomasyonuyla dörtte birine indirilirse optimal sipariş miktarı nasıl değişir?** *(İpucu: Karekök içindeki $S$ katsayısının etkisini hesaplayıp stok düzeyine etkisini yorumlayın.)*
2. **Toplam lojistik maliyet yaklaşımına göre yüksek değerli bir çip sevkiyatında pahalı olan havayolu taşımacılığı nasıl denizyolundan daha kârlı çıkabilir?** *(İpucu: Transit sırasındaki sermaye maliyeti, emniyet stoku ve eskime riskini hesaba katın.)*
3. **Kamçı etkisinin (*bullwhip effect*) oluşumunda bilgi eksikliği ve toplu sipariş uygulamalarının rolü nedir?** *(İpucu: Perakendeci, toptancı ve üretici arasındaki sipariş varyans büyümesini açıklayın.)*
4. **OTIF metriğinde bir siparişin "zamanında ama eksik" teslim edilmesi neden %50 başarı yerine tam başarısızlık (0) olarak kaydedilir?** *(İpucu: Müşterinin üretim veya raf hazırlama süreci açısından iki koşulun çarpım etkisini tartışın.)*
5. **Tersine lojistik (iade, onarım ve geri dönüşüm akışları) neden modern e-ticaret şirketleri için yalnızca bir maliyet merkezi değil aynı zamanda rekabet avantajı olabilir?** *(İpucu: Müşteri güveni, yeniden satış hızı ve döngüsel ekonomi etkisini değerlendirin.)*

---

## Kaynakça

- **M. Christopher** — *Logistics & Supply Chain Management*: Stratejik lojistik ve tedarik zinciri rekabeti klasiği.
- **S. Chopra & P. Meindl** — *Supply Chain Management: Strategy, Planning, and Operation*: Nicel ağ, stok ve taşıma optimizasyonu ders kitabı.
- **R. H. Ballou** — *Business Logistics / Supply Chain Management*: Toplam maliyet yaklaşımı ve operasyonel planlama.
- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation*: İş modeli tasarımı ve yenilik.
