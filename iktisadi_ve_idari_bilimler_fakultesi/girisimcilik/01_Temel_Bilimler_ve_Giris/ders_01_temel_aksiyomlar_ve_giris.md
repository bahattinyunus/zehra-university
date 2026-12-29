[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Girişimcilik: Temel Aksiyomlar ve Kuramsal Giriş
### *Girişimcilik · Kademe 01 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Girişimcilik** disiplinini ayakta tutan temel aksiyomları, belirsizlik altında karar alma ilkelerini, birim ekonomi yasalarını ve iş modeli tasarımı çerçevesini tanıtır. Girişimcilik yalnızca yeni bir şirket kurma eylemi değildir; yüksek belirsizlik koşullarında henüz doğrulanmamış bir müşteri problemini hızlı deneylerle test ederek tekrarlanabilir ve ölçeklenebilir bir değer üretim motoruna dönüştürme disiplinidir. Kademe 02–04 arasındaki yalın girişim, ürün yönetimi, risk sermayesi, finansal modelleme ve büyüme stratejileri dersleri bu temel üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

Girişimciliğin ilk çekirdek ilkesi, **çözüm değil problem önceliğidir**. Bir girişimin en yüksek maliyetli hatası teknik olarak kusursuz ama kimsenin ödemeye razı olmadığı bir ürün inşa etmektir. Bu nedenle Steve Blank ve Eric Ries'in vurguladığı gibi iş planı bir kesinlik belgesi değil, sahada test edilmesi gereken bir hipotezler dizisidir. Asgari Uygulanabilir Ürün (**MVP**), en az kaynak harcayarak en yüksek doğrulanmış öğrenmeyi üretmek için tasarlanır.

İkinci ilke, **stratejik uyum ve savunulabilir rekabet avantajıdır**. Pazar boşluğunu yakalamak tek başına yeterli değildir; büyük oyuncuların taklit hızı karşısında girişimin ağ etkileri, geçiş maliyetleri, özgün veri birikimi veya marka güveni gibi sürdürülebilir farklılaşma mekanizmaları geliştirmesi gerekir.

Üçüncü ilke, **etik liderlik, nakit disiplini ve şeffaf yönetişimdir**. Erken aşama girişimlerde hızlı büyüme baskısı çoğu zaman çalışan tükenmişliğine, aşırı yakım hızına veya yanıltıcı metrik sunumuna (*gösteriş metrikleri / vanity metrics*) yol açar. Kurucuların yatırımcılara, çalışanlara ve müşterilere karşı şeffaf hesap verebilirlik kurması uzun ömürlü değer üretiminin temel şartıdır.

<!-- uaos:gorsel -->
![Girişim şirketi](../../../assets/lessons/startup_company.webp)

> **🔎 Kavram Odağı · Girişim şirketi** — Girişim (startup veya girişim şirketi) bir pazar ihtiyacını giderme amacı taşıyan yenilikçi bir ürün, süreç veya servis sunan, genel olarak yeni kurulmuş ve hızlı büyüme gösteren bir müessesedir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Giri%C5%9Fim_%C5%9Firketi)
>
> *Görsel: AN kabushiki · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Nick_Barua_at_Rwanda_Startup_Company_Pitch_Event_in_KOBE.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Birim Ekonomi Dengesi: LTV, CAC ve Geri Ödeme Süresi
Bir girişim modelinin ölçeklenmeden önce tek bir müşteri düzeyinde değer üretip üretmediği **birim ekonomi** ile sınanır. Aylık abonelik (*SaaS*) gibi tekrarlı gelir modellerinde müşteri yaşam boyu değeri ($\mathrm{LTV}$), aylık ortalama gelir ($\mathrm{ARPU}$), brüt kâr marjı ($m$) ve aylık müşteri kayıp oranı (*churn*, $c$) üzerinden yaklaşık olarak hesaplanır:

$$\mathrm{LTV} = \frac{\mathrm{ARPU} \cdot m}{c}, \qquad \frac{\mathrm{LTV}}{\mathrm{CAC}} \ge 3$$

Müşteri edinme maliyetinin ($\mathrm{CAC}$) brüt katkı payıyla geri kazanıldığı ay sayısı ise **CAC geri ödeme süresi**dir ($\mathrm{CAC} / (\mathrm{ARPU} \cdot m)$); sağlıklı erken aşama girişimlerde bu sürenin 12 ayın altında tutulması nakit ihtiyacını hafifletir.

### 2.2. Başabaş Noktası, Yatırım Getirisi (ROI) ve Pist Süresi (Runway)
Sabit işletme giderlerinin ($F$) birim katkı payıyla karşılandığı satış hacmi **başabaş noktası**nı, sermaye kullanım etkinliği **yatırım getirisini ($\mathrm{ROI}$)**, bankadaki nakdin aylık net yakım hızına (*net burn rate*) bölünmesi ise şirketin hayatta kalma ufkunu (**pist süresi / *runway***) verir:

$$Q_{\mathrm{BE}} = \frac{F}{P - VC}, \qquad \mathrm{ROI} = \frac{\text{Net Getiri} - \text{Maliyet}}{\text{Maliyet}}, \qquad \text{Runway} = \frac{\text{Mevcut Nakit}}{\text{Aylık Net Yakım}}$$

| Pazar / Yaklaşım Boyutu | Geleneksel İşletme Planı | Yalın Girişim (Lean Startup) |
| :--- | :--- | :--- |
| **Temel Varsayım** | Pazar ve müşteri ihtiyacı önceden bilinebilir | Belirsizlik yüksektir; varsayımlar sahada test edilir |
| **Planlama Belgesi** | 30–50 sayfalık statik 5 yıllık iş planı | Dinamik İş Modeli Kanvası ve hipotez kartları |
| **Ürün Geliştirme** | Uzun süreli gizli geliştirme, tam kapsamlı lansman | Hızlı MVP iterasyonları (*Yap–Ölç–Öğren* döngüsü) |
| **Başarısızlık Yönetimi** | Sapma hata sayılır ve bütçe kesintisi doğurur | Doğrulanmış öğrenmeyle *pivot* (yön değişimi) veya *devam* |
| **Temel Başarı Ölçütü** | Gelir projeksiyonuna uyum | Müşteri tutundurma (*retention*) ve birim ekonomi ($\mathrm{LTV}/\mathrm{CAC}$) |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Problem Keşfi & Müşteri Görüşmeleri"] --> B["Değer Önerisi & İş Modeli Kanvası"]
    B --> C["MVP Prototipi & İlk Kaynak Planı"]
    C --> D["Pilot Pazar Testi & Satış Deneyleri"]
    D --> E["Birim Ekonomi, Churn & OKR Analizi"]
    E -->|"Pivot veya Ölçekleme"| B
```

Bu akışta en kritik eşik **ürün-pazar uyumu (*product-market fit*)** noktasıdır. Henüz bu eşiğe ulaşmamış bir girişime agresif reklam bütçesi ve satış ekibi eklemek, kârlı büyümeyi değil daha hızlı nakit tükenişini hızlandırır.

---

## 4. Adım Adım Çözümlü Örnek ve Vaka Analizi

**Problem:** KOBİ'lere bulut tabanlı ön muhasebe yazılımı sunan erken aşama bir girişimin mevcut metrikleri şöyledir: $\mathrm{ARPU} = 500\text{ TL/ay}$, brüt kâr marjı $m = \%80$, aylık müşteri kayıp oranı $c = \%4$ ($0.04$), müşteri edinme maliyeti $\mathrm{CAC} = 2.500\text{ TL}$. Şirketin aylık sabit gideri $F = 320.000\text{ TL}$, değişken müşteri destek/sunucu maliyeti $VC = 100\text{ TL/ay}$ olup bankadaki nakdi $2.400.000\text{ TL}$'dir ve şu anda 400 aktif abonesi vardır. (a) $\mathrm{LTV}$, $\mathrm{LTV}/\mathrm{CAC}$ oranı ve CAC geri ödeme süresini hesaplayın. (b) Başabaş abone sayısını bulun. (c) Mevcut abone sayısıyla aylık net yakım hızını ve pist süresini (*runway*) hesaplayıp stratejik karar önerin.

**Çözüm:**

1. **Birim ekonomi analizi:** Aylık müşteri başına brüt katkı $\mathrm{ARPU} \cdot m = 500 \times 0.80 = 400\text{ TL/ay}$ (aynı zamanda $P - VC = 500 - 100 = 400\text{ TL/ay}$).
   $$\mathrm{LTV} = \frac{400}{0.04} = 10.000\text{ TL}$$
   $$\frac{\mathrm{LTV}}{\mathrm{CAC}} = \frac{10.000}{2.500} = 4.0 \ge 3$$
   $$\text{CAC Geri Ödeme Süresi} = \frac{2.500}{400} = 6.25\text{ ay}$$
   Birim ekonomi oldukça sağlıklıdır: her müşteri edinme yatırımını 6.25 ayda amorti etmekte ve ömrü boyunca edinme maliyetinin 4 katı brüt katkı üretmektedir.

2. **Başabaş abone sayısı:**
   $$Q_{\mathrm{BE}} = \frac{320.000}{500 - 100} = \frac{320.000}{400} = 800\text{ aktif abone}$$
   Şirketin 400 aktif abonesi bulunduğundan başabaş noktasına ulaşmak için net 400 yeni aboneye daha ihtiyacı vardır.

3. **Aylık net yakım hızı ve pist süresi (runway):**
   - Aylık brüt katkı: $400 \times 400 = 160.000\text{ TL/ay}$.
   - Sabit gider ($320.000\text{ TL}$) düşüldüğünde aylık net işletme yakımı: $320.000 - 160.000 = 160.000\text{ TL/ay}$.
   - Pist süresi (yeni pazarlama genişlemesi hariç sabit durumda):
     $$\text{Runway} = \frac{2.400.000}{160.000} = 15\text{ ay}$$

4. **Stratejik yorum ve birim doğrulaması:** Tüm para değerleri TL ve zaman birimleri ay cinsinden tutarlıdır. $\mathrm{LTV}/\mathrm{CAC} = 4.0$ ve geri ödeme süresi 6.25 ay olduğundan girişim **kontrollü büyüme yatırımına hazırdır**; 15 aylık nakit pisti, 400 net yeni abone kazanıp başabaş noktasına ulaşmak için makul bir operasyon alanı sunmaktadır. Ancak yeni müşteri kazanımına harcanacak $\mathrm{CAC}$ nakit çıkışı (*upfront cash*) da pist hesabına ayrıca eklenmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Girişimcilikte en tehlikeli yanılgı, **toplam kayıtlı kullanıcı veya uygulama indirme sayısını başarı ölçütü (*gösteriş metriği*) sanmaktır**. Bir ürünü merak edip bir kez açan ama bir hafta sonra dönmeyen kullanıcılar gelir üretmez; asıl belirleyici metrik, kohort bazlı **tutundurma (*retention*)** ve organik tavsiye oranıdır.

İkinci yanılgı, **büyük bir toplam pazarın (TAM) yalnızca %1'ini almanın kolay olacağı varsayımıdır**. "10 milyar dolarlık pazarın %1'i 100 milyon dolar eder" söylemi yatırım sunumlarında sıkça görülür ancak analitik olarak boşluktur. Gerçekçi büyüme planı, aşağıdan yukarıya (*bottom-up*) hesaplanmış erişilebilir hedef pazar (**SAM/SOM**), birim satış döngüsü ve gerçekçi dönüşüm oranlarına dayanmalıdır.

Üçüncü eleştirel nokta, **$\mathrm{LTV}/\mathrm{CAC}$ oranının erken aşamada tek başına sabit ve kesin bir doğruluk taşıdığı sanrısıdır**. Yalnızca 3 aylık geçmiş verisi olan bir girişimde aylık kayıp oranı ($c$) henüz olgunlaşmadığı için $\mathrm{LTV}$ tahmini aşırı iyimser çıkabilir; bu yüzden brüt marj ve gerçek nakit geri ödeme süresi mutlaka paralel izlenmelidir.

---

## 6. Öz Değerlendirme Soruları

1. **Bir girişimin brüt kâr marjı %40 olsaydı yukarıdaki çözümlü örnekteki $\mathrm{LTV}$ ve başabaş abone sayısı nasıl değişirdi?** *(İpucu: Katkı payındaki düşüşün hem payı hem de $Q_{\mathrm{BE}}$ paydasını nasıl etkilediğini hesaplayın.)*
2. **Aylık müşteri kayıp oranı (*churn*) neden büyümeye çalışan bir abonelik girişiminin "delik kova" problemi olarak adlandırılır?** *(İpucu: Abone tabanı büyüdükçe aynı yüzde kaybın mutlak müşteri sayısındaki artışını düşünün.)*
3. **Asgari Uygulanabilir Ürün (MVP) ile yarım bırakılmış/kalitesiz ürün arasındaki fark nedir?** *(İpucu: Doğrulanmış öğrenme hedefini ve kullanıcı güvenini karşılaştırın.)*
4. **Hangi koşullar altında yüksek $\mathrm{LTV}/\mathrm{CAC}$ oranına sahip (örneğin 8:1) bir girişim aslında "yetersiz büyüme" riski taşıyor olabilir?** *(İpucu: Pazarlama kanallarına yeterince yatırım yapılmadığında rakiplerin pazar payını kapma hızını tartışın.)*
5. **Kâr eden bir girişimin nakit sıkışıklığı nedeniyle batması nasıl mümkün olabilir?** *(İpucu: Uzun tahsilat vadeleri, peşin CAC harcaması ve çalışma sermayesi ihtiyacını açıklayın.)*

---

## Kaynakça

- **E. Ries** — *The Lean Startup*: Hipotez odaklı deney ve doğrulanmış öğrenme metodolojisi.
- **S. Blank & B. Dorf** — *The Startup Owner's Manual*: Müşteri geliştirme (*customer development*) rehberi.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation*: İş modeli tasarımı ve kanvas metodolojisi.
- **P. Thiel & B. Masters** — *Zero to One*: Rekabet üstünlüğü, tekel dinamiği ve yenilikçi değer üretimi.
- **P. Drucker** — *Innovation and Entrepreneurship*: Sistematik yenilik ve girişimci yönetim klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
