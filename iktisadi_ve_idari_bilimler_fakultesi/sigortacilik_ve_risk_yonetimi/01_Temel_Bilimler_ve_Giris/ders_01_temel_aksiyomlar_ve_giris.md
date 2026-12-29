[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Sigortacılık ve Risk Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Sigortacılık ve Risk Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Sigortacılık ve Risk Yönetimi** disiplinini risk-belirsizlik ayrımı, risk havuzlama, asimetrik bilgi sorunları, kurumsal risk yönetimi (**ERM**) ve sigorta teknik kârlılık mekanizmaları üzerinden temellendiren temel aksiyomları tanıtır. Frank Knight'ın çizdiği çerçeveden modern **ISO 31000** ve **Solvency II** dünyasına uzanan bu ilkeler, Kademe 02–04 arasındaki tüm branş, hasar yönetimi ve reasürans derslerinin temelini oluşturur.

---

## 1. Epistemik Çekirdek İlkeler

- **Risk ve Belirsizlik Ayrımı:** Olasılık dağılımı tarihsel veya kuramsal olarak tahmin edilebilen sapma *risk*, dağılımı bilinmeyen köklü bilinmezlik ise *belirsizliktir*. Sigorta yalnızca belirli koşulları sağlayan sigortalanabilir riskleri fiyatlar.
- **Bilgi Asimetrisi ve Teşvik Tasarımı:** Poliçe öncesinde *ters seçim* (*adverse selection*), poliçe sonrasında ise *ahlaki tehlike* (*moral hazard*) oluşur. Muafiyet (*deductible*), müşterek sigorta (*coinsurance*) ve risk temelli fiyatlama teşvikleri hizalar.
- **Teknik ve Mali Denge Gerçekçiliği:** Bir sigorta kurumunun sürdürülebilirliği yalnızca prim büyümesine değil, **bileşik oran** (*combined ratio*) disiplinine, rezerv yeterliliğine ve yatırım gelirlerinin risk-ayarlı getirisine dayanır.
- **Nedensel Çıkarım ve Korelasyon Riski:** Doğal afetler, siber saldırılar ve ekonomik krizler gibi eşzamanlı hasar yaratan korelasyonlu olaylarda risk havuzu yetersiz kalır; reasürans ve sermaye planlaması zorunludur.

<!-- uaos:gorsel -->
![Lloyd's of London](../../../assets/lessons/lloyd_s_of_london.webp)

> **🔎 Kavram Odağı · Lloyd's of London** — Lloyd of London, genellikle kısaca Lloyd olarak bilinen bir Londra merkezli sigorta ve reasürans şirketi. Sektördeki çoğu rakiplerinin aksine bir sigorta şirketi değildir; Lloyd's, Lloyd's Act 1871 ve müteakip Parlamento Kararları ile yönetilen kurumsal bir organdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Lloyd%27s_of_London)
>
> *Görsel: Lloyd's of London · CC BY 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lloyd%27s_insurance_exterior_at_night.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Risk Yönetimi Yanıt Stratejileri Matrisi

| Olasılık / Etki | Düşük Etki | Yüksek Etki |
| :--- | :--- | :--- |
| **Yüksek Olasılık** | **Önleme / Elde Tutma** (bakım, bütçe karşılığı) | **Kaçınma** (faaliyetten çıkma, yeniden tasarım) |
| **Düşük Olasılık** | **Kabul / Elde Tutma** (sınırlı muafiyet) | **Transfer** (sigorta, reasürans, türev hedge) |

### Sigorta Teknik Kârlılık Oranları
Sigortacılık operasyonunun temel sağlığını ölçen üç oran:

$$\text{Hasar/Prim Oranı (LR)} = \frac{\text{Gerçekleşen Hasar}}{\text{Kazanılmış Prim}}, \qquad \text{Gider Oranı (ER)} = \frac{\text{Faaliyet ve Komisyon Gideri}}{\text{Yazılan Prim}}$$

$$\text{Bileşik Oran (CR)} = \mathrm{LR} + \mathrm{ER}$$

$\mathrm{CR} < \%100$ ise şirket saf *sigortacılık tekniğinden* (underwriting) kâr elde eder; $\mathrm{CR} > \%100$ ise yatırım geliri olmadan teknik zarar oluşur.

### Paranın Zaman Değeri, Fisher ve Regresyon Araçları
Uzun kuyruklu hasar tazminatlarının ve reasürans nakit akışlarının bugünkü değeri **NPV** ile hesaplanır; enflasyonun hasar maliyetine geçişi **Fisher denklemi** ile ayrıştırılır ve hasar sıklığı/şiddeti belirleyicileri **doğrusal regresyon** temelli modellerle analiz edilir:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}, \qquad 1 + i = (1 + r)(1 + \pi^e), \qquad y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

### Sigortalanabilir Riskin Temel Özellikleri
1. Çok sayıda bağımsız ve benzer maruziyet biriminin bulunması (Büyük Sayılar Yasası).
2. Kaybın tesadüfi ve sigortalı tarafından kasıtsız olması.
3. Hasarın zaman, yer ve tutar açısından kesin ve ölçülebilir olması.
4. Katastrofik (aynı anda tüm havuzu vuran) etkinin sınırlı veya reasüre edilebilir olması.
5. Ekonomik olarak ödenebilir prim üretmesi.

### Hasar Yönetimi ve Reasürans Katmanları
Sigortacılık yalnızca poliçe satışı (*underwriting*) değildir; söz verildiği anda hızlı, adil ve suistimalden arındırılmış hasar ödemesi kurumun itibar sermayesidir. Büyük tekil riskler ve afet yoğunlaşmaları ise **bölüşmeli (*proportional / quota-share*)** ve **bölüşmesiz (*non-proportional / excess-of-loss*)** reasürans anlaşmalarıyla küresel sermaye piyasalarına devredilir; böylece yerel bir şirketin tek bir deprem veya büyük fabrika yangınıyla ödeme gücünü yitirmesi engellenir.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Risk Tanımlama (ISO 31000)"] --> B["Sıklık & Şiddet Ölçümü"]
    B --> C["Risk Yanıtı: Azalt / Tut / Devret"]
    C --> D["Poliçe, Muafiyet & Reasürans"]
    D --> E["Hasar Yönetimi & Bileşik Oran"]
    E -->|"Risk Kayıt Defteri Güncelleme"| A
```

---

## 4. Adım Adım Çalışılmış Vaka: Muafiyet, Koasürans ve Bileşik Oran Analizi

Bir ticari depo yangın poliçesinde bina sigorta bedeli `10.000.000 TL`, poliçede `100.000 TL` sabit muafiyet (*deductible*) ve sigortalının muafiyet sonrası kalan hasarın `%10`'una katılacağı bir müşterek sigorta (*coinsurance / katılım payı*) hükmü olsun. Depoda `1.500.000 TL` tutarında kısmi yangın hasarı meydana gelmiştir.

1. **Muafiyet Sonrası Tutar:**
   $$1\,500\,000 - 100\,000 = 1\,400\,000\text{ TL}$$
2. **Sigortalının Katılım Payı (`%10`):**
   $$1\,400\,000 \times 0.10 = 140\,000\text{ TL}$$
   Toplam sigortalı yükü: $100\,000 + 140\,000 = 240\,000\text{ TL}$.
3. **Sigorta Şirketinin Ödeyeceği Tazminat:**
   $$1\,400\,000 \times 0.90 = 1\,260\,000\text{ TL}$$
   *(Not: Eğer eksik sigorta — gerçek değer `12.500.000 TL` iken `10.000.000 TL` teminat — olsaydı, tazminat ayrıca nispi olarak `10 / 12.5 = 0.80` katsayısıyla çarpılırdı.)*
4. **Portföy Düzeyinde Bileşik Oran Kontrolü:** Şirketin ilgili branşta kazanılmış primi `50.000.000 TL`, gerçekleşen hasarı `34.000.000 TL`, komisyon ve işletme gideri `17.500.000 TL` olsun:
   $$\mathrm{LR} = \frac{34}{50} = \%68.0, \qquad \mathrm{ER} = \frac{17.5}{50} = \%35.0 \implies \mathrm{CR} = \%103.0$$
   Teknik zarar `%3.0` (`1.5 milyon TL`) düzeyindedir; şirketin kârlı kalabilmesi için ya hasar öncesi risk seçimi/fiyatlama sıkılaştırılmalı ya da finansal yatırım getirisi bu açığı güvenli biçimde aşmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Risk her zaman olumsuz bir tehdittir":** ISO 31000 ve modern finans kuramı riski *hedefler üzerindeki belirsizliğin etkisi* olarak tanımlar; aşağı yönlü kayıp kadar yukarı yönlü fırsatları da içerir.
- **"Sigorta tüm riski ortadan kaldırır":** Hayır. Sigorta hasarın *gerçekleşme olasılığını* fiziksel olarak yok etmez; yalnızca finansal sonucunu sigorta şirketine devreder. Üstelik itibar kaybı, müşteri göçü ve operasyon kesintisinin dolaylı etkileri her zaman tam telafi edilemez.
- **"Bileşik oran `%102` ise şirket mutlaka zarar etmiştir":** Nakit bazlı yatırım getirisi yüksek faiz ortamlarında `%3`–`%10` teknik zararı telafi edebilir (*cash-flow underwriting*). Ancak bu strateji, faizler hızla düştüğünde veya enflasyon hasarları sıçrattığında büyük bilanço riski yaratır.
- **"Eksik sigorta sadece küçük bir prim tasarrufudur":** Kısmi hasarda bile sigortacı *nispi kural* uyguladığından, sigorta bedelini piyasa değerinin altında göstermek hasar anında ciddi açık doğurur.

---

## 6. Öz Değerlendirme Soruları

1. **Ahlaki tehlike (*moral hazard*) ile sigorta suistimali (*fraud*) arasındaki temel davranışsal ve hukuki fark nedir?** *(İpucu: Dikkatsizlik/önlem azaltma ile kasıtlı zarar üretme ayrımına bakın.)*
2. **Bir işletmenin yıllık sabit maliyetindeki küçük ve sık tekrarlanan arıza giderlerini sigortalamak neden genellikle ekonomik değildir?** *(İpucu: Sigorta şirketinin gider yüklemesi ve yüksek sıklık-düşük şiddet matrisini düşünün.)*
3. **Verilen yangın vakasında gerçek bina değeri `12.500.000 TL` iken `10.000.000 TL` üzerinden poliçe düzenlenmişse eksik sigorta katsayısı ne olur?** *(İpucu: Sigorta bedelinin gerçek değere oranını kontrol edin.)*
4. **Siber saldırılar ve iklim bağlantılı seller, klasik "sigortalanabilir risk" ölçütlerinden hangisini en çok zorlar?** *(İpucu: Risklerin bağımsızlığı ve tarihsel veri yeterliliği üzerine düşünün.)*
5. **ISO 31000 çerçevesinde risk yönetiminde *üst yönetimin sahiplenmesi* neden sadece teknik bir risk mühendisi istihdam etmekten daha belirleyicidir?** *(İpucu: Risk iştahı, kurum kültürü ve teşvik uyumu boyutlarını ele alın.)*

---

## Kaynakça

- **G. E. Rejda & M. J. McNamara** — *Principles of Risk Management and Insurance* (Pearson): Sigortacılık ve risk transferinin temel kitabı.
- **S. E. Harrington & G. R. Niehaus** — *Risk Management and Insurance* (McGraw-Hill): Kurumsal risk ve sigorta iktisadı.
- **M. Rothschild & J. Stiglitz** — *"Equilibrium in Competitive Insurance Markets"* (*QJE*, 1976): Asimetrik bilgi ve ters seçimin kurucu makalesi.
- **ISO** — *ISO 31000:2018 — Risk Management Guidelines*: Kurumsal risk yönetimi uluslararası standardı.
- **J. C. Hull** — *Risk Management and Financial Institutions* (Wiley): Finansal riskler, türevler ve sermaye çerçevesi.
