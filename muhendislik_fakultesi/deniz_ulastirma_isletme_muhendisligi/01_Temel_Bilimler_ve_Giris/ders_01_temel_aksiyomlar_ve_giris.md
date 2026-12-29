[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Deniz Ulaştırma İşletme Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Deniz Ulaştırma İşletme Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Bu modül, **Deniz Ulaştırma İşletme Mühendisliği** disiplinini ayakta tutan temel aksiyomları, gemi işletmeciliği ve liman kuyruk modellerini, seyir ve denge (stabilite) ilkelerini ve küresel deniz ticareti optimizasyonunu tanıtmaktadır. Dünya ticaret hacminin yaklaşık $\%80\text{–}90$'ı deniz yoluyla taşınmaktadır; dolayısıyla tek bir konteyner gemisinin gecikmesi, limandaki rıhtım beklemesi veya yakıt tüketimindeki birkaç yüzdelik sapma küresel tedarik zincirinde milyonlarca dolarlık dalgalanma yaratır. Kademe 02–04 arasındaki seyir, gemi stabilitesi, denizcilik hukuku, liman/filo yönetimi ve yöneylem araştırması dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Deniz ulaştırma işletme mühendisliğinin epistemolojisi, **emniyetli deniz seyrüseferi ile ekonomik filo/liman optimizasyonunu tek bir sistemde birleştirmektir**. Bir kaptan ya da filo yöneticisi yalnızca en kısa rotayı çizmez; hava-deniz durumu, yakıt tüketiminin hızla kübik artışı, yükleme stabilitesi, IMO emisyon sınırları (MARPOL), liman slotları ve mürettebat emniyeti arasında eşzamanlı karar verir. Bu görev üç çekirdek epistemik ilkeyle yönetilir.

İlk ilke **bütünsel sistem düşüncesi ve tedarik zinciri eşgüdümüdür**. Bir gemiyi hızlandırıp yakıt yakarak limana erken ulaştırmak, eğer rıhtım doluysa ve gemi demir sahasında bekleyecekse ("sail fast, then wait") yerel bir alt-optimizasyondur; toplam maliyet, karbon salımı ve liman tıkanıklığı büyür.

İkinci ilke **veriye ve olasılığa dayalı karar vermedir**. Denizdeki dalga rejimi, rüzgâr, fırtına gecikmeleri, kanal geçiş süreleri ve navlun piyasası deterministik değildir. Bu belirsizlikler olasılık dağılımları, kuyruk kuramı, simülasyon ve optimizasyon modelleriyle nicelleştirilir.

Üçüncü ilke **yalın, dayanıklı ve uluslararası kurallara (IMO/SOLAS/STCW/MARPOL) tam uyumlu akıştır**. Liman operasyonlarında bekleme ve boş konteyner dolaşımı gibi israflar (Muda) azaltılırken, jeopolitik veya iklim şoklarına karşı rota ve kapasite esnekliği korunur; köprü üstünde ise insan faktörü hatalarını önleyen çift doğrulama ve BRM (Bridge Resource Management) kültürü esastır.

<!-- uaos:gorsel -->
![Köprü üstü](../../../assets/lessons/bridge_nautical.webp)

> **🔎 Kavram Odağı · Köprü üstü** — Köprü üstü, geminin sevk ve idaresinin yapıldığı mahaldir. Seyir, haberleşme ekipmanlarının bulunduğu, üst yapının en üst kısmında bulunur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/K%C3%B6pr%C3%BC_%C3%BCst%C3%BC)
>
> *Görsel: Yanjipy · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bridge_of_Cargo_Ship_in_Port_Everglades.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

Deniz ulaştırma işletmeciliği; liman/rıhtım kuyruk davranışını, gemi yakıt/hız ekonomisini, enine dengeyi (stabilite) ve filo atama kararlarını açıklayan temel matematiksel bağıntılara dayanır.

### 2.1. Kingman Kuyruk Yaklaşımı (Liman ve Rıhtım Beklemesi)

Bir konteyner terminalinde veya boğaz geçişinde rıhtım kullanım oranı ($\rho$) ve gemi geliş/elleçleme değişkenliği ($c_a, c_s$) yükseldikçe ortalama bekleme süresi ($W_q$) doğrusal değil **hiperbolik olarak fırlar**:

$$W_q \approx \left(\frac{\rho}{1 - \rho}\right)\left(\frac{c_a^2 + c_s^2}{2}\right)\frac{1}{\mu}$$

Bu denklem, $\%95$ rıhtım doluluğunu "verimlilik" sanmanın neden felaketle sonuçlandığını açıklar; kullanım oranı $\%85$'ten $\%95$'e çıktığında bekleme terimi $\rho/(1-\rho)$ değer olarak $5{,}67$'den $19{,}0$'a (üç kattan fazla!) sıçrar.

### 2.2. Ekonomik Sipariş Miktarı (EOQ) ve Doğrusal Optimizasyon

Bunkering (yakıt ikmali), yedek parça veya terminal stok yönetiminde sipariş maliyeti ($S$) ile elde tutma maliyeti ($H$) arasındaki dengeyi kuran klasik bağıntı:

$$Q^* = \sqrt{\frac{2 D S}{H}}$$

Rota, konteyner boş dengeleme ve filo tahsis kararları ise genel **Doğrusal Programlama** kanonik biçimiyle çözülür:

$$\min_{\mathbf{x}} \mathbf{c}^\top \mathbf{x} \quad \text{s.t. } A\mathbf{x} \ge \mathbf{b},\; \mathbf{x} \ge 0$$

### 2.3. Denizde Yürütme Gücü (Kübik Yasa) ve Metasantrik Yükseklik ($GM$)

Bir geminin seyirde ihtiyaç duyduğu ana makine gücü ($P$) ve günlük yakıt tüketimi, normal hız bandında seyir hızının yaklaşık **üçüncü kuvvetiyle** orantılıdır ($P \propto V^3$); bu yüzden yavaş seyir (slow steaming) yakıt ve $\text{CO}_2$ salımında dramatik tasarruf sağlar. Ayrıca geminin devrilmeden doğrulabilmesinin temel güvenlik ölçütü olan enine başlangıç stabilitesi, **metasantr yüksekliği** ($GM = KM - KG > 0$) ile garanti altına alınır.

| Yasa / Model | Matematiksel İfade | Denizcilik Uygulaması | Kritik Sınır / Bozulma |
| :--- | :--- | :--- | :--- |
| Kingman Kuyruk | $W_q \approx \frac{\rho}{1-\rho}\frac{c_a^2+c_s^2}{2}\frac{1}{\mu}$ | Rıhtım/boğaz gemi beklemesi | $\rho \to 1$ iken sonsuz kuyruk |
| EOQ Modeli | $Q^* = \sqrt{2DS/H}$ | Yedek parça ve yakıt ikmal lotu | Talep şoku ve fiyat dalgalanması |
| Doğrusal Optimizasyon | $\min \mathbf{c}^\top \mathbf{x},\; A\mathbf{x}\ge\mathbf{b}$ | Filo tahsisi ve boş konteyner ağı | Kesikli/tamsayı gemi kararları (MILP) |
| Kübik Hız Yasası | $P_2 / P_1 \approx (V_2 / V_1)^3$ | Slow steaming ve CII karbon uyumu | Çok düşük devirde makine limiti |
| Başlangıç Stabilitesi | $GM = KM - KG$ | Yükleme planı ve SOLAS güvenliği | $GM \le 0$ durumunda alabora riski |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Deniz taşımacılığında bir seferin planlanmasından kapanışına kadar olan süreç, köprü üstü seyir güvenliği ile kara tabanlı filo optimizasyonunun sürekli veri alışverişiyle kapanır.

```mermaid
flowchart LR
    A["Yük / Navlun Talebi & Liman Verisi"] --> B["Rota, Stabilite (GM) & Yakıt Tahmini"]
    B --> C["Filo / Slot Optimizasyonu (MILP)"]
    C --> D["Emniyetli Sefer (BRM / ECDIS / AIS)"]
    D --> E["Liman Elleçleme & KPI / CII İzleme"]
    E --> F["Performans Analizi & Sürekli İyileştirme"]
    D -->|"Fırtına / Liman Tıkanıklığı"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Liman Beklemesi (Kingman) ve Slow Steaming Yakıt Analizi

**Vaka Tanımı:** Bir konteyner terminalinde tek bir rıhtım eşdeğeri hizmet hattı için ortalama hizmet hızı $\mu = 1{,}0\;\text{gemi/gün}$'dür. Geliş ve servis değişkenlik katsayıları $c_a = 1{,}0$ ve $c_s = 0{,}6$ olarak ölçülmüştür. (a) Yoğun sezonda rıhtım doluluğu $\rho_1 = 0{,}70$'ten $\rho_2 = 0{,}90$'a çıkarsa ortalama gemi bekleme süresi ($W_q$) ne kadar değişir? (b) Bu limana $d = 2\,400\;\text{deniz mili (NM)}$ uzaktan gelen bir geminin normal hızı $V_1 = 20\;\text{knot}$ ve bu hızda günlük yakıt tüketimi $F_1 = 80\;\text{ton/gün}$'dür. Liman bekleyişinden kaçınmak için gemi hızını $V_2 = 16\;\text{knot}$ düzeyine düşürürse sefer süresi, günlük tüketim ve **toplam sefer yakıt tüketimi** nasıl değişir?

**Adım 1 — Kingman Bekleme Süresi Karşılaştırması:**
Değişkenlik çarpanı $\frac{c_a^2 + c_s^2}{2} = \frac{1{,}0 + 0{,}36}{2} = 0{,}68$ sabit olmak üzere:
- $\rho_1 = 0{,}70$ için:
  $$W_{q1} \approx \left(\frac{0{,}70}{0{,}30}\right) \times 0{,}68 \times 1{,}0 \approx 1{,}59\;\text{gün}$$
- $\rho_2 = 0{,}90$ için:
  $$W_{q2} \approx \left(\frac{0{,}90}{0{,}10}\right) \times 0{,}68 \times 1{,}0 \approx 6{,}12\;\text{gün}$$
Rıhtım kullanımındaki yalnızca $20$ puanlık artış, ortalama bekleme süresini yaklaşık **$3{,}85$ katına** çıkarmıştır!

**Adım 2 — Slow Steaming Sefer Süresi ve Günlük Tüketim:**
- $V_1 = 20\;\text{knot}$: $t_1 = \frac{2\,400}{20 \times 24} = 5{,}00\;\text{gün}$, toplam yakıt $Y_1 = 5{,}00 \times 80 = 400\;\text{ton}$.
- $V_2 = 16\;\text{knot}$: $t_2 = \frac{2\,400}{16 \times 24} = 6{,}25\;\text{gün}$ ($+1{,}25$ gün). Kübik yasa gereği yeni günlük tüketim:
  $$F_2 = F_1 \left(\frac{V_2}{V_1}\right)^3 = 80 \times \left(\frac{16}{20}\right)^3 = 80 \times 0{,}512 = 40{,}96\;\text{ton/gün}$$

**Adım 3 — Toplam Sefer Yakıtı ve Karbon Tasarrufu:**
$$Y_2 = 6{,}25 \times 40{,}96 = 256\;\text{ton}$$
$$\Delta Y = 400 - 256 = 144\;\text{ton yakıt tasarrufu } (\%36{,}0\text{ azalma!})$$

**Yorum:** Gemi zaten limanda $1{,}59\text{–}6{,}12$ gün bekleyecekse $20\;\text{knot}$ ile acele edip $144\;\text{ton}$ fazla yakıt yakmak (yaklaşık $450\;\text{ton }\text{CO}_2$) saf israftır. *Just-In-Time (Tam Zamanında) Varış* koordinasyonu hem maliyeti hem emisyonu dramatik biçimde düşürür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Denizcilik ve lojistikte en tehlikeli yanılgılardan biri, **"liman veya filo kullanım oranını $\%100$'e yaklaştırmanın maksimum kârlılık getirdiği"** inancıdır. Kingman denkleminin gösterdiği üzere rastgelelik içeren hiçbir sistemde $\%95+$ doluluk sürdürülebilir değildir; patlayan bekleme süreleri demoraj (starya/sürastarya) cezalarına ve tedarik zinciri kopuşlarına yol açar.

İkinci yanılgı, **"gemi hızı $\%20$ düşerse toplam yakıtın da $\%20$ düşeceği"** doğrusal sezgisidir. Oysa hidrodinamik direnç nedeniyle günlük güç hızın küpüyle, toplam sefer yakıtı ise sefer mesafesi sabitken hızın **karesiyle** ($Y \propto V^2$) orantılıdır: $(0{,}8)^2 = 0{,}64 \implies \%36$ tasarruf! Üçüncü yanılgı ise stabilite analizinde "yükü ne kadar ağır yaparsam gemi o kadar sabit olur" düşüncesidir; aşırı yüksek $GM$ (katı gemi / stiff ship) keskin ve sert yalpa hareketleri doğurarak yük kayması ve yapısal yorulmaya neden olur.

---

## 6. Öz Değerlendirme Soruları

1. Kingman yaklaşımında bir limanın rıhtım doluluğunu değiştirmeden ortalama bekleme süresini azaltmak için hangi değişkenler iyileştirilebilir?  
   *İpucu:* Gemi varış ($c_a$) ve vinç elleçleme ($c_s$) değişkenliklerini (slot rezervasyonu, otomasyon) yorumlayın.
2. Kübik yasaya göre seyir mesafesi sabitken hızı yarıya düşürmek toplam sefer yakıt tüketimini teorik olarak nasıl değiştirir?  
   *İpucu:* Günlük yakıtın $1/8$'e inerken sefer süresinin $2$ katına çıktığını birleştirin.
3. Bir gemide ağırlık merkezinin ($KG$) yüklemenin üst güverteye yığılması sonucu metasantrın ($KM$) üzerine çıkması ne anlama gelir?  
   *İpucu:* $GM = KM - KG < 0$ durumunun doğuracağı tehlikeyi açıklayın.
4. "Sail fast, then wait" (hızlı git, sonra demirde bekle) pratiği neden hem ekonomik hem de çevresel bir alt-optimizasyondur?  
   *İpucu:* Bütünsel sistem düşüncesi ve IMO CII emisyon göstergesiyle ilişkilendirin.
5. EOQ modelinin $Q^* = \sqrt{2DS/H}$ varsayımlarından hangisi mevsimsel navlun ve talep dalgalanmalarında bozulur?  
   *İpucu:* Sabit/bilinen talep hızı ($D$) ve anlık ikmal varsayımlarını sorgulayın.

---

## Kaynakça

1. Stopford, M. (2009). *Maritime Economics* (3rd ed.). Routledge.
2. Winston, W. L. (2004). *Operations Research: Applications and Algorithms* (4th ed.). Brooks/Cole.
3. Hopp, W. J., & Spearman, M. L. (2011). *Factory Physics* (3rd ed.). Waveland Press.
4. Chopra, S. (2019). *Supply Chain Management: Strategy, Planning, and Operation* (7th ed.). Pearson.
5. IMO. *SOLAS, MARPOL (Annex VI — EEXI/CII) and STCW International Conventions*.
