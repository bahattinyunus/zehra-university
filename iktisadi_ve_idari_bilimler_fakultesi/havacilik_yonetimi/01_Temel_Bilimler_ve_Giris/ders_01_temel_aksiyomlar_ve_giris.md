[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Havacılık Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Havacılık Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Havacılık Yönetimi** disiplinini ayakta tutan temel aksiyomları, emniyet kültürü ilkelerini, havayolu ve havalimanı ekonomisi metriklerini ve kapasite yönetimi modellerini tanıtır. Havacılık; yüksek sermaye yoğunluğu, düşük kâr marjı, sıkı uluslararası düzenlemeler (**ICAO**, **EASA**, **SHGM**) ve sıfır toleranslı emniyet gereksinimi altında dakikalarla yarışan karmaşık bir ağ sistemidir. Kademe 02–04 arasındaki hava trafik yönetimi, havayolu pazarlaması, gelir yönetimi, filo planlama ve emniyet yönetim sistemi (SMS) dersleri bu aksiyomatik zemin üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

Havacılık yönetiminin tartışılamaz ilk aksiyomu, **uçuş emniyetinin (*safety*) tüm ticari hedeflerin üzerinde yer almasıdır**. Bu alanda *emniyet* (kaza ve istem dışı tehlikelerin yönetimi) ile *güvenlik* (*security*, yasa dışı müdahalelere karşı koruma) birbirinden ayrı ancak eşgüdümlü iki sütun oluşturur. Değer üretimi, yolcuyu ve kargoyu zamanında, konforlu ve öngörülebilir biçimde taşırken emniyet marjından ödün vermemektir.

İkinci ilke, **stratejik ağ uyumu ve bozulabilir kapasite yönetimidir**. Havayolu koltuğu, uçak kalktığı anda değeri sıfıra inen bozulabilir bir hizmet ürünüdür. Bu nedenle geleneksel (*hub-and-spoke*) ve noktadan noktaya (*point-to-point*) iş modelleri dış çevre dinamikleriyle (slot kısıtları, yakıt şokları, jeopolitik hava sahası kapanışları) iç yetkinlikleri hassas biçimde eşleştirmek zorundadır.

Üçüncü ilke, **adil kültür (*just culture*), şeffaf yönetişim ve sürdürülebilir havacılıktır**. Havacılıkta hataların gizlenmesi kazaların en büyük öncülüdür; bu yüzden kasıtsız insan hatalarının cezalandırılmak yerine raporlanıp sistemin iyileştirildiği açık bir raporlama kültürü esastır. Ayrıca sürdürülebilir havacılık yakıtları (SAF) ve rota optimizasyonuyla karbon yoğunluğunun azaltılması sektörün geleceğini belirleyen stratejik zorunluluktur.

<!-- uaos:gorsel -->
![Hava trafik kontrol](../../../assets/lessons/air_traffic_control.webp)

> **🔎 Kavram Odağı · Hava trafik kontrol** — Hava trafik kontrol hizmeti (ATC), hava araçlarının manevra sahasında, apronda veya uçuşun herhangi bir safhasında birbirleriyle ve manialarla çarpışmalarını önlemek; emniyetli, verimli ve düzenli hava trafik akışını sağlamak amacıyla verilen hava trafik hizmeti (ATS) türü. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hava_trafik_kontrol)
>
> *Görsel: Yatrik Sheth · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:New-MIAL-ATC-Tower.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Kapasite ve Doluluk Oranı (ASK, RPK ve Load Factor)
Havayolu operasyonlarının evrensel ölçü dili iki temel kilometre göstergesine dayanır. **Arz Edilen Koltuk Kilometre ($\mathrm{ASK}$)**, sunulan toplam koltuk sayısının uçuş mesafesiyle çarpımıdır; **Ücretli Yolcu Kilometre ($\mathrm{RPK}$)** ise fiilen taşınan yolcu sayısının mesafeyle çarpımını verir. Bu iki değerin oranı **doluluk oranını (*Load Factor*, $LF$)** tanımlar:

$$LF = \frac{\mathrm{RPK}}{\mathrm{ASK}} \times 100\%$$

### 2.2. Birim Maliyet (CASK), Birim Gelir (RASK) ve Başabaş Doluluk Oranı
Bir uçuşun finansal sürdürülebilirliği, koltuk kilometre başına gelir (**$\mathrm{RASK}$**) ile koltuk kilometre başına maliyet (**$\mathrm{CASK}$**) arasındaki farkla ölçülür. Sabit uçuş maliyetlerinin ($F$: ekip, kiralama, iniş/konma, hava sahası ve yakıtın temel bölümü) yolcu başına bilet fiyatı ($P$) ile yolcu başına değişken maliyet ($VC$: ikram, rezervasyon komisyonu, bagaj elleçleme) arasındaki katkı payıyla karşılandığı yolcu sayısı **başabaş noktası**dır:

$$Q_{\mathrm{BE}} = \frac{F}{P - VC}$$

### 2.3. Birim Ekonomi (LTV/CAC) ve Yatırım Getirisi (ROI)
Sadakat programları ve kurumsal uçuş anlaşmalarında sürdürülebilir büyüme $\mathrm{LTV}/\mathrm{CAC} \ge 3$ ölçütüyle izlenirken, yeni uçak alımı veya rota açılış kararlarında **yatırım getirisi ($\mathrm{ROI}$)** temel sermaye verimliliği göstergesidir:

$$\frac{\mathrm{LTV}}{\mathrm{CAC}} \ge 3, \qquad \mathrm{ROI} = \frac{\text{Net Getiri} - \text{Maliyet}}{\text{Maliyet}}$$

| Boyut | Geleneksel Taşıyıcı (FSC / Hub-and-Spoke) | Düşük Maliyetli Taşıyıcı (LCC / Point-to-Point) |
| :--- | :--- | :--- |
| **Ağ Mimarisi** | Ana merkez (*hub*) üzerinden bağlantılı uçuşlar | İki nokta arası doğrudan, aktarmasız uçuşlar |
| **Filo Stratejisi** | Çoklu uçak tipi (kısa, orta ve uzun menzil) | Tek tip dar gövde filo (düşük bakım & eğitim maliyeti) |
| **Dönüş Süresi (*Turnaround*)** | Genellikle 45 – 90 dakika (bağlantı beklemesi) | Genellikle 25 – 35 dakika (yüksek günlük uçak kullanımı) |
| **Gelir Modeli** | Paketlenmiş bilet (bagaj, koltuk, ikram dâhil) | Ayrıştırılmış temel ücret + yan gelirler (*ancillary*) |
| **Havalimanı Tercihi** | Merkezi, yüksek slot maliyetli ana meydanlar | Genellikle ikincil, düşük ücretli ve hızlı meydanlar |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Pazar, Slot & Hava Sahası Analizi"] --> B["Ağ Tasarımı & İş Modeli (FSC/LCC)"]
    B --> C["Filo, Ekip Planlama & Bütçe"]
    C --> D["ATC, Yer Hizmetleri & Uçuş Operasyonu"]
    D --> E["SMS, OTP (Zamanında Kalkış) & CASK/RASK"]
    E -->|"Rota & Fiyat Uyarlama"| B
```

Bu akışta **yerde bekleme süresi (*turnaround time*)** en kritik operasyonel kaldıraçtır. Uçak yalnızca havadayken gelir üretir; yerdeki her gecikme hem günlük blok saat kullanımını düşürür hem de zincirleme ekip ve slot cezalarına (*rotasyon etkisi*) yol açar.

---

## 4. Adım Adım Çözümlü Örnek ve Vaka Analizi

**Problem:** Bir havayolu şirketi, 180 koltuklu dar gövdeli bir uçakla mesafesi $d = 1.000\text{ km}$ olan bir rotada tek yön uçuş gerçekleştirmektedir. Bu uçuşta sabit uçuş maliyeti (yakıt, ekip, havalimanı ve uçak kiralama payı) $F = 16.000\text{ EUR}$'dur. Yolcu başına değişken maliyet (ikram, bilet dağıtım, yolcu başı vergi/elleçleme) $VC = 20\text{ EUR}$ ve ortalama net bilet fiyatı (yan gelirler dâhil) $P = 120\text{ EUR}$ olarak ölçülmüştür. Uçuşa 144 ücretli yolcu binmiştir. (a) $\mathrm{ASK}$, $\mathrm{RPK}$ ve doluluk oranını ($LF$) hesaplayın. (b) Başabaş yolcu sayısını ve başabaş doluluk oranını ($BELF$) bulun. (c) Bu uçuşun toplam kârını ve uçuş başına $\mathrm{RASK}$, $\mathrm{CASK}$ değerlerini (sent/km) yorumlayın.

**Çözüm:**

1. **Kapasite ve doluluk göstergeleri:**
   - $\mathrm{ASK} = 180 \times 1.000 = 180.000\text{ koltuk-km}$.
   - $\mathrm{RPK} = 144 \times 1.000 = 144.000\text{ yolcu-km}$.
   - $LF = \frac{144.000}{180.000} \times 100\% = \%80.0$.

2. **Başabaş yolcu sayısı ve $BELF$:** Yolcu başına katkı payı $P - VC = 120 - 20 = 100\text{ EUR}$:
   $$Q_{\mathrm{BE}} = \frac{16.000}{100} = 160\text{ yolcu}$$
   $$BELF = \frac{160}{180} \times 100\% \approx \%88.9$$
   Uçak %80 dolu olmasına rağmen, mevcut ortalama bilet fiyatıyla başabaş noktasının 16 yolcu gerisinde kalmıştır!

3. **Uçuş sonucu, $\mathrm{RASK}$ ve $\mathrm{CASK}$:**
   - Toplam gelir: $144 \times 120 = 17.280\text{ EUR}$.
   - Toplam maliyet: $16.000 + (144 \times 20) = 18.880\text{ EUR}$.
   - Uçuş kâr/zararı: $17.280 - 18.880 = -1.600\text{ EUR}$ (zarar).
   - $\mathrm{RASK} = \frac{17.280}{180.000} = 0.096\text{ EUR} = 9.60\text{ eurosent/koltuk-km}$.
   - $\mathrm{CASK} = \frac{18.880}{180.000} \approx 0.1049\text{ EUR} = 10.49\text{ eurosent/koltuk-km}$.

4. **Stratejik yorum ve birim doğrulaması:** $\mathrm{RASK} < \mathrm{CASK}$ olduğu için %80 gibi yüksek görünen bir doluluk oranı bile kârlılığı garanti etmemiştir. Yönetimin önünde üç temel kaldıraç vardır: dinamik fiyatlama ve yan gelirlerle ortalama geliri (*yield*) en az 131.11 EUR üzerine taşımak, dönüş süresini kısaltıp günlük uçuş sayısını artırarak birim sabit maliyeti ($\mathrm{CASK}$) düşürmek veya rotadaki koltuk kapasitesini daha küçük bir uçağa kaydırmak.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Havacılıkta en yaygın yanılgı, **yüksek doluluk oranının ($LF$) her zaman yüksek kârlılık anlamına geldiği sanrısıdır**. Yukarıdaki örnekte görüldüğü üzere, maliyetleri karşılamayan indirimli biletlerle %90 doldurulmuş bir uçuş zarar edebilir; asıl hedef doluluk oranı ile birim getiri (*yield*) çarpımını ($\mathrm{RASK} = LF \times \text{Yield}$) maksimize etmektir.

İkinci yanılgı, **emniyet (*safety*) ile güvenlik (*security*) kavramlarının eş anlamlı kullanılmasıdır**. Emniyet; meteoroloji, teknik arıza, bakım hatası veya pilot yorgunluğu gibi kasıtsız risklere karşı koruma sağlarken, güvenlik; sabotaj, hava korsanlığı veya siber saldırı gibi kasıtlı tehditlere karşı alınan önlemleri kapsar.

Üçüncü eleştirel nokta, **zamanında kalkış performansının (OTP) her zaman emniyetle çatıştığı düşüncesidir**. Gerçekte iyi planlanmış yer hizmetleri, önleyici bakım ve standartlaştırılmış kontrol listeleri hem gecikmeleri azaltır hem de operasyonel stresi düşürerek emniyeti güçlendirir.

---

## 6. Öz Değerlendirme Soruları

1. **Çözümlü örnekteki uçuşta bilet fiyatı sabit kalmak yerine ortalama 135 EUR'ya çıkarılsaydı başabaş doluluk oranı ($BELF$) kaç olurdu?** *(İpucu: Yeni katkı payı $135 - 20 = 115\text{ EUR}$ üzerinden $Q_{\mathrm{BE}}$ ve $LF$'yi yeniden hesaplayın.)*
2. **Düşük maliyetli havayolları (LCC) neden tek tip dar gövde filo tercih eder?** *(İpucu: Pilot tip yetkisi, yedek parça stoku ve bakım esnekliği avantajlarını açıklayın.)*
3. **Bir uçuşta hava trafik kontrol (ATC) kaynaklı 30 dakikalık yer gecikmesinin tüm günlük ağ üzerindeki "rotasyon etkisi" nedir?** *(İpucu: Aynı uçağın gün içindeki sonraki bacaklarını ve bağlantı yolcularını irdeleyin.)*
4. **Havacılıkta "adil kültür" (*just culture*) neden kaza önleme sistemlerinin belkemiğidir?** *(İpucu: Kasıtsız hatayı raporlayan çalışanın korunmasıyla ağır ihmalin ayrımını tartışın.)*
5. **Yakıt maliyetlerinin toplam havayolu giderlerindeki yüksek payı dikkate alındığında, yakıt koruma (*hedging*) ve rota optimizasyonu hangi riskleri azaltır?** *(İpucu: Nakit akışı oynaklığı ve karbon emisyon yükümlülüklerini değerlendirin.)*

---

## Kaynakça

- **R. Doganis** — *Flying Off Course: Airline Economics and Marketing*: Havayolu ekonomisinin klasik ders kitabı.
- **P. Belobaba, A. Odoni & C. Barnhart** — *The Global Airline Industry*: Ağ, gelir yönetimi, filo ve ATC sistemleri.
- **ICAO** — *Annex 19: Safety Management*: Uluslararası emniyet yönetim sistemi (SMS) standardı.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation*: İş modeli tasarımı ve yenilik.
