[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 İşletme Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *İşletme Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Bu modül, **İşletme Mühendisliği** disiplinini ayakta tutan temel aksiyomları, sosyo-teknik sistem tasarımını, yöneylem araştırması ve stok/akış modellerini, ayrıca finansal-operasyonel karar bütünlüğünü tanıtmaktadır. İşletme mühendisliği; üretim ve hizmet sistemlerini yalnızca teknik makinelerden ibaret görmeyen, teknoloji, insan, sermaye, bilgi ve tedarik zinciri etkileşimlerini tek bir optimize edilebilir mimari olarak ele alan köprü bir mühendislik dalıdır. Kademe 02–04 arasındaki yöneylem araştırması, mühendislik ekonomisi, kurumsal kaynak planlama (ERP), tedarik zinciri yönetimi ve stratejik süreç analitiği dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

İşletme mühendisliğinin epistemolojisi, **her kurumsal kararın hem fiziksel akış (zaman, stok, kapasite) hem de finansal değer (nakit akışı, risk, kârlılık) uzayında eşzamanlı karşılığı olduğu** önermesine dayanır. Bir departmanın kendi KPI'sını parlatırken şirketin genelini zarara sokması ("silo sendromu") bu disiplinin en büyük düşmanıdır. Bu nedenle üç çekirdek epistemik ilke esastır.

İlk ilke **bütünsel sistem düşüncesidir**. Satış tahmini, satın alma lotu, fabrika çevrim süresi ve müşteri teslim performansı ayrık adalar değil, birbirine bağlı geri bildirim halkalarıdır. Sipariş değişkenliğinin tedarik zinciri boyunca geriye doğru büyüyerek patlaması (*Kamçı Etkisi / Bullwhip Effect*) bu sistem etkileşiminin klasik kanıtıdır.

İkinci ilke **veriye dayalı nicel karar vermedir**. Belirsizlik, sezgisel tahminlerle değil; olasılık dağılımları, talep tahmini hata metrikleri (MAPE/RMSE), simülasyon, doğrusal programlama ve istatistiksel süreç kontrolü (SPC) ile nicelleştirilir.

Üçüncü ilke **yalın, ölçeklenebilir ve şoklara dayanıklı akıştır**. Yalınlık yalnızca maliyeti sıfıra indirmek (aşırı kırılgan tek tedarikçili yapı) değildir; israfı (Muda) temizlerken talep sıçramalarına ve lojistik kesintilere karşı güvenli kapasite ve emniyet stoku esnekliğini bilinçli biçimde korumaktır.

<!-- uaos:gorsel -->
![Tedarik zinciri](../../../assets/lessons/supply_chain.webp)

> **🔎 Kavram Odağı · Tedarik zinciri** — Tedarik zinciri ya da lojistik ağı, ürün(ler) ya da hizmet(ler)in tedarikçiden müşteriye doğru hareket(ler)ini kapsayan ve bu süreç içerisindeki örgütler, insanlar, teknoloji, faaliyetler ve kaynaklar sistemlerinin bütününe verilen isimdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Tedarik_zinciri)
>
> *Görsel: FlippyFlink · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Supply_and_demand-stacked4.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

İşletme mühendisliği; süreç akış fiziğini, kuyruk dinamiğini, stok ekonomisini ve kısıtlı kaynak tahsisini dört temel matematiksel bağıntıyla çözümler.

### 2.1. Little Yasası (Stok–Akış–Süre Korunumu)

Herhangi bir kararlı üretim veya hizmet sisteminde sistemdeki ortalama iş/stok sayısı ($\text{WIP}$), ortalama çıkış/geliş hızı ($\text{TH}$) ile ortalama çevrim süresinin ($\text{CT}$) çarpımına eşittir:

$$\text{WIP} = \text{TH} \times \text{CT}$$

Bu yasa olasılık dağılımından bağımsız olarak her kararlı sistemde (banka şubesi, hastane acil servisi, fabrika hattı, yazılım sprint kuyruğu) evrensel olarak geçerlidir.

### 2.2. Kingman Kuyruk Yaklaşımı

Değişkenlik ($c_a, c_s$) ve kapasite kullanım oranı ($\rho$) yükseldikçe kuyrukta bekleme süresi ($W_q$) üstel olarak büyür:

$$W_q \approx \left(\frac{\rho}{1 - \rho}\right)\left(\frac{c_a^2 + c_s^2}{2}\right)\frac{1}{\mu}$$

### 2.3. Ekonomik Sipariş Miktarı (EOQ) ve Doğrusal Optimizasyon

Sipariş maliyeti $S$ ile birim yıllık elde tutma maliyeti $H$ arasındaki optimum stok yenileme noktası:

$$Q^* = \sqrt{\frac{2 D S}{H}}$$

Birden fazla ürün, makine saati, bütçe ve talep kısıtı altındaki kâr maksimizasyonu veya maliyet minimizasyonu ise **Doğrusal Optimizasyon** kanonik biçiminde kurulur:

$$\min_{\mathbf{x}} \mathbf{c}^\top \mathbf{x} \quad \text{s.t. } A\mathbf{x} \ge \mathbf{b},\; \mathbf{x} \ge 0$$

Bu temellerin yanında yatırım değerlendirmelerinde **Net Bugünkü Değer** ($\text{NPV} = \sum_{t=0}^n CF_t / (1+r)^t$), operasyonel kararların sermaye maliyetiyle uyumunu doğrular.

| Yasa / Model | Matematiksel İfade | İşletme / Yönetim Uygulaması | Kritik Varsayım / Sınır |
| :--- | :--- | :--- | :--- |
| Little Yasası | $\text{WIP} = \text{TH} \times \text{CT}$ | Hat içi stok ve teslim süresi teşhisi | Sistem kararlı (giriş = çıkış) olmalı |
| Kingman Kuyruk | $W_q \approx \frac{\rho}{1-\rho}\frac{c_a^2+c_s^2}{2}\frac{1}{\mu}$ | Çağrı merkezi, üretim ve lojistik | $\rho < 1$ ve tek sunuculu yaklaşım |
| EOQ Modeli | $Q^* = \sqrt{2DS/H}$ | Hammadde ve ticari stok optimizasyonu | Sabit talep ve anlık teslim |
| Doğrusal Programlama | $\min \mathbf{c}^\top \mathbf{x},\; A\mathbf{x} \ge \mathbf{b}$ | Üretim karması ve tedarik ağı | Doğrusal maliyet ve kısıtlar |
| NPV Analizi | $\sum CF_t / (1+r)^t$ | Teknoloji/tesis yatırım kararı | İskonto oranı ($r$) tahmini |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Veriye dayalı bir işletme mühendisliği iyileştirme projesi, süreç haritalama ve istatistiksel teşhisten optimizasyon, pilot DMAIC uygulaması ve sürekli KPI izlemeye uzanan kapalı bir döngüdür.

```mermaid
flowchart LR
    A["Veri Toplama & Değer Akış Haritası (VSM)"] --> B["İstatistiksel Teşhis & Talep Tahmini"]
    B --> C["Optimizasyon (LP/MILP) & Simülasyon"]
    C --> D["Pilot İyileştirme (DMAIC / Yalın)"]
    D --> E["KPI / OEE / NPV & SPC İzleme"]
    E --> F["Standartlaştırma & Sürekli İyileştirme"]
    E -->|"Varyasyon / Sapma Artışı"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Little Yasası, EOQ ve İşletme Yatırımında Nakit Akışı Analizi

**Vaka Tanımı:** Bir dağıtım ve hafif montaj işletmesinin sipariş karşılama hattında haftalık ortalama çıktı $\text{TH} = 250\;\text{sipariş/hafta}$ olup sistemde bekleyen ve işlenen toplam ortalama iş sayısı $\text{WIP} = 1\,000\;\text{sipariş}$ olarak ölçülmüştür. İşletmenin ana ambalaj setinde yıllık talep $D = 12\,500\;\text{set/yıl}$, sipariş verme maliyeti $S = 640\;\text{TL/sipariş}$ ve yıllık birim elde tutma maliyeti $H = 25\;\text{TL/set/yıl}$'dır. İşletme ayrıca $I_0 = 500\,000\;\text{TL}$ tutarında bir barkod/otomasyon yatırımını değerlendirmekte; bu yatırımın $3$ yıl boyunca yılda net $CF = 240\,000\;\text{TL}$ nakit tasarrufu sağlaması beklenmektedir (iskonto oranı $r = \%15$).

**Adım 1 — Little Yasası ile Çevrim Süresi Analizi:**
$$\text{CT} = \frac{\text{WIP}}{\text{TH}} = \frac{1\,000}{250} = 4{,}0\;\text{hafta}$$
Eğer yönetim çıktı hızını düşürmeden teslim süresini $4{,}0$ haftadan $1{,}5$ haftaya çekmek istiyorsa sistemdeki $\text{WIP}$ stoku $250 \times 1{,}5 = 375$ siparişe indirilmelidir (eski siparişlerin hızlı eritilmesi veya *pull/kanban* limiti kurulması gerekir).

**Adım 2 — EOQ ve Yıllık Stok Maliyeti:**
$$Q^* = \sqrt{\frac{2 \times 12\,500 \times 640}{25}} = \sqrt{\frac{16\,000\,000}{25}} = \sqrt{640\,000} = 800\;\text{set/sipariş}$$
Yıllık sipariş sayısı $12\,500 / 800 = 15{,}625\;\text{sipariş/yıl}$ ve yıllık minimum toplam sipariş+tutma maliyeti:
$$TC^* = (15{,}625 \times 640) + (400 \times 25) = 10\,000 + 10\,000 = 20\,000\;\text{TL/yıl}$$

**Adım 3 — Otomasyon Yatırımı NPV Değerlendirmesi:**
$$\text{NPV} = -500\,000 + \frac{240\,000}{1{,}15} + \frac{240\,000}{1{,}15^2} + \frac{240\,000}{1{,}15^3}$$
$$\text{NPV} \approx -500\,000 + 208\,696 + 181\,475 + 157\,804 = +47\,975\;\text{TL}$$

**Yorum:** $\text{NPV} > 0$ olduğu için yatırım sermaye maliyeti ($\%15$) üzerinde net değer üretmektedir; ancak iskonto oranı $\%22$'ye çıkarsa NPV negatife döneceğinden duyarlılık analizi (sensitivity analysis) mutlaka yönetime sunulmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İşletme mühendisliğinde en sık görülen yanılgı, **"satın almada birim fiyatı düşürmek için mümkün olan en büyük partiyi (lot) almanın her zaman kârlı olduğu"** düşüncesidir. Aşırı büyük lotlar depo kirası, sermaye maliyeti, fire, demode olma riski ve Little Yasası üzerinden artan çevrim süresi yaratarak toplam işletme kârını eritir.

İkinci yanılgı, **"sistemdeki her makine veya çalışanın $\%100$ meşgul olmasının maksimum verimlilik anlamına geldiği"** varsayımıdır. Kingman denklemi $\%100$ doluluğun bekleme süresini sonsuza ittiğini kanıtlar; ayrıca darboğaz olmayan bir istasyonu gereksiz çalıştırmak sadece ara stok (WIP) yığar. Üçüncü yanılgı ise **"ortalama verilere güvenerek kapasite planlamaktır"** (*ortalamaların kusuru / flaw of averages*): talep varyansı yüksekse ortalama talebe eşit kurulan kapasite, talebin yarısında yetersiz kalarak müşteri kaybına yol açar.

---

## 6. Öz Değerlendirme Soruları

1. Bir üretim hattında çıktı hızı ($\text{TH}$) sabitken ara stok ($\text{WIP}$) yarıya indirilirse Little Yasası’na göre ortalama çevrim süresi ($\text{CT}$) nasıl değişir?  
   *İpucu:* $\text{CT} = \text{WIP}/\text{TH}$ bağıntısındaki doğrusal ilişkiyi açıklayın.
2. Kamçı etkisi (Bullwhip Effect) tedarik zincirinde son müşteriden üreticiye doğru giderken talep değişkenliğini nasıl etkiler ve bunu azaltmanın bir yolu nedir?  
   *İpucu:* Bilgi paylaşımı, nokta-satış (POS) verisi ve küçük sık siparişleri tartışın.
3. EOQ modelinde gerçek sipariş miktarı $Q^*$ yerine iki katı ($2Q^*$) seçilirse sipariş maliyeti ve elde tutma maliyeti arasındaki denge nasıl bozulur?  
   *İpucu:* Biri yarıya inerken diğerinin iki katına çıktığını ve toplam maliyet eğrisinin yayvan yapısını yorumlayın.
4. Bir projede nominal kâr pozitif olmasına rağmen NPV'nin negatif çıkması ne anlama gelir?  
   *İpucu:* Paranın zaman değerini ve fırsat/sermaye maliyetini ($r$) kullanın.
5. Yerel alt-optimizasyon (silo sendromu) sorununa bir üretim veya hizmet işletmesinden somut bir örnek veriniz.  
   *İpucu:* Satışın yüksek indirimli taahhütleri ile üretim/lojistik kapasite veya maliyet çatışmasını örneklendirin.

---

## Kaynakça

1. Hopp, W. J., & Spearman, M. L. (2011). *Factory Physics* (3rd ed.). Waveland Press.
2. Winston, W. L. (2004). *Operations Research: Applications and Algorithms* (4th ed.). Brooks/Cole.
3. Chopra, S. (2019). *Supply Chain Management: Strategy, Planning, and Operation* (7th ed.). Pearson.
4. Montgomery, D. C. (2019). *Introduction to Statistical Quality Control* (8th ed.). Wiley.
5. Blank, L., & Tarquin, A. (2018). *Engineering Economy* (8th ed.). McGraw-Hill.
