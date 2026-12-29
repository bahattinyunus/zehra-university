[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Finansal Teknolojiler (FinTech): Temel Aksiyomlar ve Kuramsal Giriş
### *Finansal Teknolojiler (FinTech) · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Finansal Teknolojiler (FinTech)** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ödeme sistemleri, açık bankacılık mimarileri, kredi skorlama modelleri, düzenleyici teknoloji (RegTech) ve dijital finans dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Finans sektörü tarih boyunca bilgi işleme teknolojilerinin en erken benimseyenlerinden biri olmuştur. 1860'lardaki transatlantik telgraf kablosu küresel sermaye piyasalarının ilk gerçek zamanlı bağını kurmuş; 1950'lerde kredi kartları, 1967'de ilk ATM, 1973'te SWIFT mesajlaşma ağı ve 1990'larda çevrimiçi bankacılık bu dönüşümü (literatürde *FinTech 1.0* ve *FinTech 2.0*) hızlandırmıştır. 2008 küresel finansal krizi sonrasında banka güveninin sarsılması, akıllı telefon penetrasyonunun patlaması, bulut bilişim ve açık API düzenlemeleri (ör. AB PSD2 ve Türkiye'de Açık Bankacılık) ise *FinTech 3.0* dönemini başlatarak finansal değer zincirinin ödemeler, kredi, sigorta, varlık yönetimi ve mutabakat halkalarını **ayrıştırıp (unbundling)** yeniden kurgulamıştır.

FinTech yalnızca şık bir mobil arayüz geliştirmek değildir; özünde **işlem maliyetlerini, bilgi asimetrisini ve mutabakat gecikmesini** düşürürken likidite, kredi, operasyonel ve siber riskleri dengeleme bilimidir. Bu nedenle bir FinTech sisteminin başarısı, kullanıcı büyümesi kadar **birim ekonomisi, sermaye yeterliliği, dolandırıcılık kontrolü ve düzenleyici uyum (KYC/AML/PCI-DSS)** disiplinlerinin sağlamlığına bağlıdır.

---

## 1. Epistemik Çekirdek İlkeler

- **Teşvikler ve Fırsat Maliyeti:** Her ürün ve fiyatlama kararını vazgeçilen en iyi alternatif, ağ dışsallıkları ve aktörlerin (kullanıcı, üye işyeri, dolandırıcı, düzenleyici) tepkisel teşvikleriyle analiz etmek.
- **Denge ve Nakit Akışı Gerçekçiliği:** Defter kârı veya brüt işlem hacminden (GMV) ziyade risk-ayarlı net gelir, serbest nakit akışı, takas/teminat gereksinimi ve bilanço dayanıklılığını esas almak.
- **Nedensel Çıkarım ve Model Doğrulama Disiplini:** Kredi skoru, kampanya etkisi ve dolandırıcılık kurallarında korelasyonu nedensellikten ayırmak; zaman dışı (*out-of-time*) testlerle model sapmasını denetlemek.
- **Güven, Defter Bütünlüğü ve Uyum:** Her para hareketini çift taraflı muhasebe defteri (*double-entry ledger*), değişmez denetim izi ve güçlü kimlik doğrulama ilkeleriyle güvenceye almak.

<!-- uaos:gorsel -->
![Mobil ödeme](../../../assets/lessons/mobile_payment.webp)

> **🔎 Kavram Odağı · Mobil ödeme** — Mobil ödeme (Mobil para, mobil para transferi ve mobil cüzdan olarak da bilinir) mobil bankacılık'da en yaygın ödeme şekilleri'nden biridir. Genel olarak finansal düzenlemeler altında işletilir. Dijital cüzdanın ana sınıfı olarak mobil cihazdan veya bir mobil cihaz aracılığıyla gerçekleştirilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Mobil_%C3%B6deme)
>
> *Görsel: World Bank (2021) – with minor processing by Our World in Data · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mobile_money_account_usage,_World,_2022_(cropped).svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Net Bugünkü Değer (NPV) ve Birim Ekonomisi
Paranın zaman değerini yansıtan temel yatırım ölçütü NPV'dir:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}$$

Dijital finans platformlarında müşteri yaşam boyu değeri ($\mathrm{LTV}$) ile müşteri edinme maliyeti ($\mathrm{CAC}$) arasındaki sürdürülebilirlik ilişkisi ise katkı payı marjı ($m$), aylık elde tutma oranı ($1-c$) ve iskonto oranı ($r$) üzerinden değerlendirilir:

$$\mathrm{LTV} = \frac{\text{ARPU} \cdot m}{c + r}, \qquad \text{Sağlıklı Eşitlik: } \frac{\mathrm{LTV}}{\mathrm{CAC}} \ge 3$$

### Fisher Denklemi
Nominal faiz ($i$), reel faiz ($r$) ve beklenen enflasyon ($\pi^e$) arasındaki temel denge ilişkisi:

$$1 + i = (1 + r)(1 + \pi^e) \implies r \approx i - \pi^e \text{ (düşük enflasyonda)}$$

Yüksek enflasyonlu ekonomilerde yaklaşık fark yerine tam çarpımsal Fisher denklemi kullanılmak zorundadır; aksi halde kredi fiyatlaması ve getiri projeksiyonları ciddi sistematik hata üretir.

### Doğrusal Regresyon (OLS) ve Risk Fiyatlama
Kredi riski ve fiyatlama duyarlılığı gibi ampirik ilişkiler ekonometrik olarak modellenir:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

Kredi portföyünde bir kredinin **Beklenen Kaybı (EL)** ise temerrüt olasılığı ($\mathrm{PD}$), temerrüt halinde kayıp oranı ($\mathrm{LGD}$) ve temerrüt anındaki maruziyet ($\mathrm{EAD}$) çarpımıdır:

$$\mathrm{EL} = \mathrm{PD} \times \mathrm{LGD} \times \mathrm{EAD}$$

| FinTech Dikey Alanı | Çözülen Temel Piyasa Sürtünmesi | Kritik Başarı Metriği | Ana Düzenleyici Çerçeve |
| :--- | :--- | :--- | :--- |
| **Dijital Ödemeler & Cüzdan** | Yüksek komisyon, yavaş takas, finansal dışlanma | Take rate, yetkilendirme oranı, chargeback | PCI-DSS, PSD2, ulusal ödeme mevzuatı |
| **Dijital Kredi (Lending)** | Bilgi asimetrisi ve yavaş kredi değerlendirmesi | PD, NPLS/NPL oranı, risk-ayarlı net faiz marjı | Bankacılık/kredi yasası, açık rıza |
| **RegTech & AML/KYC** | Uyum maliyeti ve yanlış pozitif uyarı yükü | Duyarlılık (recall), yanlış alarm oranı | FATF, MASAK/AML, KVKK/GDPR |
| **WealthTech & Robo-Danışman** | Yüksek danışmanlık alt limiti ve insan yanlılığı | Sharpe oranı, ücret oranı, varlık büyümesi | Sermaye piyasası lisansı, uygunluk testi |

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

## 4. Adım Adım Çözümlü Örnek ve Birim Ekonomisi Atölyesi

**Problem:** Yeni bir mobil ödeme ve mikro-kredi platformu, bir kullanıcıyı edinmek için $\mathrm{CAC} = 450\ \text{TL}$ harcamaktadır. Kullanıcı başına aylık ortalama brüt gelir (ödemelerden alınan net komisyon + kredi faiz geliri) $\text{ARPU} = 180\ \text{TL}$, değişken maliyet oranı (işlem/SMS/bulut/fonlama maliyeti) %40 ($m = 0.60$), aylık müşteri kayıp oranı $c = 0.05$ (%5) ve aylık iskonto oranı $r = 0.03$ (%3) olarak gözlemlenmiştir. Ayrıca ortalama $10.000\ \text{TL}$'lik mikro-kredide $\mathrm{PD} = 0.04$ ve $\mathrm{LGD} = 0.65$'tir. (a) Kredi başına beklenen kaybı (EL) bulunuz. (b) Yalnızca ödeme katkısı üzerinden LTV ve LTV/CAC oranını hesaplayınız. (c) Yıllık nominal faizin $i = \%45$, beklenen enflasyonun $\pi^e = \%30$ olduğu ortamda tam reel faizi ($r_{\text{reel}}$) bulunuz.

**Adım 1 — Beklenen Kredi Kaybının Hesabı:**

$$\mathrm{EL} = \mathrm{PD} \times \mathrm{LGD} \times \mathrm{EAD} = 0.04 \times 0.65 \times 10\,000 = 260\ \text{TL}$$

Bu tutar, kredi fiyatlamasında risk primi olarak asgari %2.6'lık bir marjın ($\mathrm{EL}/\mathrm{EAD}$) karşılanması gerektiğini gösterir.

**Adım 2 — Müşteri Yaşam Boyu Değeri (LTV) ve Geri Ödeme Süresi:**

$$\mathrm{LTV} = \frac{180 \times 0.60}{0.05 + 0.03} = \frac{108}{0.08} = 1\,350\ \text{TL}$$

$$\frac{\mathrm{LTV}}{\mathrm{CAC}} = \frac{1\,350}{450} = 3.0$$

Aylık katkı payı $108\ \text{TL}$ olduğundan **CAC geri ödeme süresi** $450 / 108 \approx 4.17\ \text{ay}$ olarak bulunur.

**Adım 3 — Tam Fisher Denklemiyle Reel Faiz:**

$$r_{\text{reel}} = \frac{1 + i}{1 + \pi^e} - 1 = \frac{1.45}{1.30} - 1 \approx 0.1154\ (\%11.54)$$

Yaklaşık fark ($45\% - 30\% = 15\%$) kullanılsaydı reel faiz **3.46 puan fazla** tahmin edilecekti. Yüksek enflasyon koşullarında yaklaşık formül bilanço yanılgısı üretir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **GMV / İşlem Hacmi = Değer Üretimi Yanılgısı:** Sübvansiyonlu nakit iadeleri (*cashback*) ile şişirilmiş işlem hacmi, pozitif birim ekonomisi yoksa her işlemde şirketi zarara sürükler. Net katkı payı ve kohort tutma eğrisi asıl göstergedir.
2. **“FinTech Teknoloji Şirketi Olduğu İçin Düzenlemeden Muaftır” Yanılgısı:** *“Aynı işlev, aynı risk, aynı düzenleme”* ilkesi uyarınca mevduat toplama, ödeme aracılığı ve kredi kullandırma gibi faaliyetler teknoloji biçiminden bağımsız olarak lisans, sermaye ve denetime tabidir.
3. **Çift Taraflı Defter Yerine Basit Bakiye Sütunu Kullanmak:** Eşzamanlı işlemlerde yarış koşulları (*race condition*), tekrarlanan istekler ve ters ibraz (*chargeback*) durumunda basit `balance` güncellemesi sessiz para yaratma/yok etme hatalarına yol açar. İdempotency anahtarı ve değişmez çift taraflı defter zorunludur.
4. **Döngü Dışı Riskleri Görmezden Gelmek:** Düşük faiz ve bol likidite döneminde eğitilen kredi risk modelleri, makroekonomik sıkılaşma dönemlerinde $\mathrm{PD}$ sıçramalarını öngörmekte başarısız olur; stres testi vazgeçilmezdir.

---

## 6. Öz Değerlendirme Soruları

1. Bir ödeme kuruluşunda aylık müşteri kayıp oranı ($c$) %5'ten %8'e yükselirse yukarıdaki örnekte LTV nasıl değişir?
   *İpucu: Paydadaki $(c + r)$ toplamını $0.11$ alarak yeniden hesaplayınız.*
2. Yüksek enflasyon ortamında neden yaklaşık Fisher formülü ($i - \pi^e$) yerine $(1+i)/(1+\pi^e) - 1$ kullanılmalıdır?
   *İpucu: $\pi^e \cdot r$ çapraz teriminin büyüklüğünü karşılaştırınız.*
3. Bir API tabanlı ödeme işleminde `idempotency key` (eşetkililik anahtarı) kullanılmazsa ağ zaman aşımı sırasında hangi finansal hata oluşur?
   *İpucu: İstemcinin aynı ödeme isteğini yeniden göndermesinin doğuracağı mükerrer çekimi açıklayınız.*
4. Bir kredi skorlama modelinde “reddedilen başvuruların” geri ödeme performansının gözlemlenememesi hangi istatistiksel yanlılığı yaratır?
   *İpucu: *Reject inference* / seçim yanlılığını tanımlayınız.*
5. NPV analizinde iki farklı FinTech projesinden biri daha kısa geri ödeme süresine, diğeri daha yüksek NPV'ye sahipse finansal kuram neden NPV'yi üstün ölçüt sayar?
   *İpucu: Geri ödeme süresinin eşik sonrası nakit akışlarını ve paranın zaman değerini ihmal etmesini inceleyiniz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Finansal Teknolojiler (FinTech)* için en az 12 temel kavramı (NPV, Fisher denklemi, LTV/CAC, PD/LGD/EAD, çift taraflı defter, idempotency, PCI-DSS, PSD2, KYC/AML, chargeback, take rate, açık bankacılık) neden-sonuç oklarıyla görselleştirin.
2. **Stres Testi Tablosu:** Yukarıdaki mikro-kredi örneğinde makroekonomik şok nedeniyle $\mathrm{PD}$ %4'ten %9'a çıkarsa $\mathrm{EL}$ ve gerekli risk primi nasıl değişir? Tablo halinde hesaplayın.
3. **İş Akışı İncelemesi:** Bir kartlı veya anlık ödeme (FAST vb.) işleminin yetkilendirme, takas ve mutabakat adımlarını aktörleriyle birlikte çizin.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinin ilgili bölümünü okuyup 300 kelimelik yapılandırılmış özet çıkarın.

---

## Kaynakça

- **G. N. Mankiw** — *Principles of Economics*, Cengage.
- **R. A. Brealey, S. C. Myers & F. Allen** — *Principles of Corporate Finance*, McGraw Hill.
- **J. M. Wooldridge** — *Introductory Econometrics: A Modern Approach*, Cengage.
- **J. C. Hull** — *Options, Futures, and Other Derivatives*, Pearson.
- **M. Kleppmann** — *Designing Data-Intensive Applications* (dağıtık defter ve idempotency temelleri), O'Reilly.
- **BIS (Bank for International Settlements)** — *Big tech in finance / Fintech and market structure* Yıllık Raporları.
