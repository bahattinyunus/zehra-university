[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Karbon Nötr Bilimi ve Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Karbon Nötr Bilimi ve Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Sağlam bir yapı yalnızca yükü taşımaz; zamanı, depremi ve doğanın dengesini saygıyla karşılar.” — **Mimar Sinan***

Bu modül, **Karbon Nötr Bilimi ve Teknolojisi** disiplinini ayakta tutan temel aksiyomları, kütle-enerji denklikleri ve sera gazı muhasebesi ilkelerini tanıtır. Kademe 02–04 arasındaki tüm yenilenebilir enerji entegrasyonu, karbon yakalama ve depolama (CCUS), yaşam döngüsü analizi (LCA) ve sürdürülebilir altyapı dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Küresel karbon döngüsünün insan kaynaklı fosil yakıt tüketimi, çimento/çelik üretimi ve arazi kullanım değişikliğiyle dengeden çıkması, 19. yüzyıl sonunda Svante Arrhenius'un atmosferik $\text{CO}_2$ artışı ve ışınımsal zorlama hesaplarıyla kuramsallaşmıştır. 1997 Kyoto Protokolü, 2015 **Paris Anlaşması** (küresel ısınmayı $1.5\text{–}2^\circ\text{C}$ ile sınırlama hedefi) ve 2050/2053 net-sıfır taahhütleri ise iklim bilimini doğrudan bir **mühendislik ve ekonomi dönüşümüne** çevirmiştir.

**Karbon nötr (net-sıfır)** olmak, salımların mutlak sıfıra inmesi anlamına gelmez; **önce enerji verimliliği ve karbonsuzlaştırma ile salımların en aza indirilmesini**, ardından azaltılması teknik olarak çok zor olan artık salımların (*hard-to-abate*: havacılık, çimento kalsinasyonu, ağır sanayi) kalıcı ve doğrulanabilir karbon yutakları veya yakalama teknolojileriyle dengelenmesini ifade eder. Bu süreç altyapı dayanıklılığını, hidrolik/zemin kararlılığını (aşırı iklim olaylarına uyum) ve yaşam döngüsü karbon muhasebesini birlikte gerektirir.

---

## 1. Epistemik Çekirdek İlkeler

- **Azaltım Önceliği (Mitigation Hierarchy):** Karbon dengeleme (*offsetting*) hiçbir zaman doğrudan emisyon azaltımının yerine kullanılamaz; sıra daima *kaçın → verimli kullan → elektrifikasyon/temiz kaynak → artık emisyonu kalıcı yakala* biçimindedir.
- **Sürdürülebilir Altyapı ve Yaşam Döngüsü (LCA):** Ürünün veya yapının yalnızca kullanım fazını değil, hammadde çıkarımından (*gömülü karbon*), üretime, taşımaya, işletmeye ve yıkım/geri dönüşüme kadar tüm **beşikten mezara** etkisini hesaplamak.
- **Termodinamik ve Fiziksel Gerçekçilik:** Enerji dönüşüm kayıplarını, karbon yakalamanın parazitik enerji cezasını, malzeme/su ayak izini ve şebeke depolama kısıtlarını eksiksiz raporlamak.
- **Yapısal Dayanıklılık ve İklim Uyumu:** Altyapıyı sel, heyelan, sıcaklık dalgası ve aşırı yüklerde göçmeden görev yapacak süneklik ve saha doğruluğuyla (zemin/hidrolik etüt) tasarlamak.

<!-- uaos:gorsel -->
![Karbon döngüsü](../../../assets/lessons/carbon_cycle.webp)

> **🔎 Kavram Odağı · Karbon döngüsü** — Karbon döngüsü, ekosistemdeki canlıların yapısını oluşturan en önemli elementlerden biri karbondur. Karbon, canlılardaki bütün organik bileşiklerin yapısında bulunur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Karbon_d%C3%B6ng%C3%BCs%C3%BC)
>
> *Görsel: Diagram adapted from U.S. DOE, Biological and Environmental Research… · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Carbon_cycle.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Kaya Özdeşliği (Emisyon Sürükleyicileri)
Bir ekonominin veya bölgenin yıllık toplam $\text{CO}_2$ emisyonunun dört yapısal çarpana ayrıştırılması:

$$F = P \cdot \left(\frac{G}{P}\right) \cdot \left(\frac{E}{G}\right) \cdot \left(\frac{F}{E}\right)$$

Burada $P$ nüfusu, $G/P$ kişi başı GSYİH'yi (refah), $E/G$ enerji yoğunluğunu (verimlilik) ve $F/E$ enerjinin karbon yoğunluğunu (yakıt karması/temiz enerji payı) gösterir.

### Kapsam 1–2–3 Sera Gazı Denkliği ve Emisyon Faktörü
GHG Protocol ve ISO 14064 standardına göre kurumsal/endüstriyel karbon ayak izi, aktivite verisi ($AD_i$) ile ilgili küresel ısınma potansiyeline ($\mathrm{GWP}_{100}$) göre $\text{CO}_2\text{e}$ cinsine çevrilmiş emisyon faktörünün ($EF_i$) çarpım toplamıdır:

$$E_{\text{toplam}} = \sum_i AD_i \cdot EF_i \quad [\text{kg }\text{CO}_2\text{e}\text{ veya }\text{t }\text{CO}_2\text{e}]$$

- **Kapsam 1:** Doğrudan salımlar (fırınlar, kazanlar, şirket araçları, kimyasal süreçler).
- **Kapsam 2:** Satın alınan elektrik, buhar, ısıtma ve soğutmadan kaynaklanan dolaylı salımlar.
- **Kapsam 3:** Değer zinciri (gömülü karbonlu hammadde, tedarik, lojistik, ürün kullanım ve atık sonu).

### Karbon Bütçesi ve Kalıcı Net-Sıfır Dengesi
Net-sıfır durumu, belirli bir zaman ufkunda brüt salımlar ($E_{\text{brüt}}$) ile doğal ve teknolojik kalıcı uzaklaştırmaların ($R_{\text{kalıcı}}$) dengesidir:

$$E_{\text{net}} = E_{\text{brüt}} - R_{\text{kalıcı}} \le 0$$

### Sürdürülebilir Altyapı Bağlantısında Zemin ve Hidrolik Dayanıklılık
Aşırı yağış ve yeraltı suyu değişimlerinin altyapı güvenliğine etkisini değerlendirmede Terzaghi efektif gerilme ilkesi ($\sigma' = \sigma - u$) ve açık kanal taşkın tasarımında Manning bağıntısı ($V = \frac{1}{n}R_h^{2/3}S_0^{1/2}$) iklim uyumu hesaplarının temelini oluşturur.

| Teknoloji / Kaldıraç | Azaltım Mekanizması | Tipik Zorluk / Sınır | Ana Ölçüm Metriği |
| :--- | :--- | :--- | :--- |
| **Enerji Verimliliği** | Talep düşürme ($E/G$ azaltımı) | Geri tepme etkisi (*rebound*) | $\text{kWh}/\text{birim ürün}$ |
| **Yenilenebilir Elektrifikasyon** | Şebeke karbon yoğunluğunu ($F/E$) düşürme | Kesiklilik, depolama ve iletim | $\text{g CO}_2\text{e}/\text{kWh}$ |
| **Düşük Karbonlu Malzeme** | Klinker/çelik ikamesi (gömülü karbon) | Standart onayı, mekanik dayanım | $\text{kg CO}_2\text{e}/\text{kg}$ |
| **CCUS / Kalıcı Uzaklaştırma** | Artık $\text{CO}_2$'yi yakalayıp jeolojik depolama | Enerji cezası, sızıntı izleme, maliyet | $\text{USD}/\text{t CO}_2$ (LCOC) |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Sınır Tanımı & Envanter (Kapsam 1-2-3)"] --> B["Enerji, Kütle & Gömülü Karbon Modeli"]
    B --> C["Verimlilik & Elektrifikasyon Tasarımı"]
    C --> D["Malzeme İkamesi & CCUS Değerlendirmesi"]
    D --> E["LCA Doğrulama & İklim Uyum Kontrolü"]
    E -->|"MRV İzleme & İyileştirme"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Karbon Muhasebesi Atölyesi

**Problem:** Orta ölçekli bir yapı elemanları ve beton üretim tesisi, yıllık olarak aşağıdaki aktivite verilerini kaydetmiştir:
- Doğalgaz tüketimi (kürleme fırını, Kapsam 1): $500.000\ \text{m}^3/\text{yıl}$ (emisyon faktörü: $EF_{\text{gaz}} = 2.02\ \text{kg CO}_2\text{e}/\text{m}^3$).
- Şebeke elektriği (Kapsam 2): $2.500\ \text{MWh}/\text{yıl}$ ($EF_{\text{şeb}} = 0.44\ \text{t CO}_2\text{e}/\text{MWh}$).
- Çimento (CEM I Portland, Kapsam 3): $10.000\ \text{ton}/\text{yıl}$ ($EF_{\text{cemI}} = 0.86\ \text{t CO}_2\text{e}/\text{t}$).

Tesis yönetimi iki adımlı bir karbonsuzlaştırma planı değerlendirmektedir: (1) Çatı tipi güneş enerjisiyle elektriğin %60'ını karşılamak ($EF_{\text{PV}} \approx 0.04\ \text{t CO}_2\text{e}/\text{MWh}$ yaşam döngüsü), (2) Çimentonun yarısını uçucu kül/cüruf katkılı düşük karbonlu çimentoyla ($EF_{\text{dusuk}} = 0.52\ \text{t CO}_2\text{e}/\text{t}$) değiştirmek. Mevcut yıllık ayak izini ve dönüşüm sonrası azaltım yüzdesini hesaplayınız.

**Adım 1 — Baz Yıl (Mevcut) Salımların Hesabı:**
- Kapsam 1 (Doğalgaz): $500\,000 \times 2.02 = 1\,010\,000\ \text{kg} = \mathbf{1\,010\ \text{t CO}_2\text{e}}$
- Kapsam 2 (Elektrik): $2\,500 \times 0.44 = \mathbf{1\,100\ \text{t CO}_2\text{e}}$
- Kapsam 3 (Çimento): $10\,000 \times 0.86 = \mathbf{8\,600\ \text{t CO}_2\text{e}}$
- **Toplam baz yıl:** $1\,010 + 1\,100 + 8\,600 = \mathbf{10\,710\ \text{t CO}_2\text{e}/\text{yıl}}$

Dikkat edilirse toplam ayak izinin **%80.3'ü doğrudan Kapsam 3 (çimento gömülü karbonu)** kaynaklıdır.

**Adım 2 — Önlemler Sonrası Yeni Salımlar:**
- Kapsam 1 (değişmedi): $1\,010\ \text{t CO}_2\text{e}$
- Kapsam 2 (yeni): $(1\,000 \times 0.44) + (1\,500 \times 0.04) = 440 + 60 = 500\ \text{t CO}_2\text{e}$ (azaltım: $600\ \text{t}$)
- Kapsam 3 (yeni): $(5\,000 \times 0.86) + (5\,000 \times 0.52) = 4\,300 + 2\,600 = 6\,900\ \text{t CO}_2\text{e}$ (azaltım: $1\,700\ \text{t}$)
- **Yeni toplam:** $1\,010 + 500 + 6\,900 = \mathbf{8\,410\ \text{t CO}_2\text{e}/\text{yıl}}$

**Adım 3 — Azaltım Oranı ve Stratejik Yorum:**
Toplam azaltım $10\,710 - 8\,410 = 2\,300\ \text{t CO}_2\text{e}/\text{yıl}$ olup **%21.5** düşüş sağlar. Ancak yalnızca çatı güneş enerjisine odaklanılsaydı toplam etki sadece %5.6 olurdu. Bu hesap, ağır sanayi ve inşaat zincirinde **Kapsam 3 malzeme dönüşümünün ve ısı pompası/CCUS çözümlerinin** neden vazgeçilmez olduğunu somutlaştırır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Kapsam 1–2 Sıfırlanınca Şirket Karbon Nötrdür” Yanılgısı:** Üretim ve inşaat gibi sektörlerde emisyonların %70–90'ı Kapsam 3'te gizlenir. Kapsam 3 hariç bırakılarak yapılan beyanlar yeşil aklamaya (*greenwashing*) zemin hazırlar.
2. **“Ağaç Dikmek Fosil Yakıt Salımını Eşdeğer Biçimde İptal Eder” Yanılgısı:** Fosil karbon yeraltında milyonlarca yıl kalıcıdır; oysa orman biyokütlesi yangın, kuraklık ve zararlı nedeniyle geri salım (*reversal*) riski taşır. Kalıcılık (permanence) ve ekliilik (*additionality*) ayrımı zorunludur.
3. **Sadece Kullanım Fazı Verimliliğine Bakmak:** Örneğin erken hurdaya çıkarılan yüksek verimli bir ekipman, üretimindeki yüksek gömülü karbon nedeniyle yaşam döngüsü bazında daha zararlı olabilir.
4. **Maliyet-Etkinlik Sıralamasını (MACC) İhmal Etmek:** Marjinal Azaltım Maliyet Eğrisi (MACC) kullanılmadan pahalı bir yakalama teknolojisine erken yatırım yapmak, aynı bütçeyle çok daha fazla ton $\text{CO}_2$ önleyecek yalıtım/verimlilik projelerini geciktirir.

---

## 6. Öz Değerlendirme Soruları

1. Kaya özdeşliğinde nüfus ve kişi başı refah sabit tutulmasa da toplam emisyonun düşmesi için hangi iki terimin yıllık düşüş hızı toplamı büyüme hızını aşmalıdır?
   *İpucu: Logaritmik türev alarak yaklaşık büyüme hızı toplamını yazınız.*
2. Yukarıdaki tesis örneğinde çimento katkısı %50 yerine %75 düşük karbonlu çimentoya çıkarılırsa yıllık ilave azaltım kaç ton $\text{CO}_2\text{e}$ olur?
   *İpucu: $2\,500 \times (0.86 - 0.52)$ farkını hesaplayınız.*
3. “Karbon sızıntısı” (*carbon leakage*) nedir ve sınırda karbon düzenleme mekanizması (CBAM) bu sorunu nasıl hedefler?
   *İpucu: Üretimin yüksek karbon fiyatlı ülkeden düşük düzenlemeli ülkeye kaymasını açıklayınız.*
4. Bir CCUS tesisinde yakalanan karbon miktarı ile *net azaltılan* karbon miktarı neden birbirine eşit değildir?
   *İpucu: Yakalama, sıkıştırma ve taşıma sırasındaki enerji/yakıt tüketimini hesaba katınız.*
5. Yenilenebilir enerji payının %80 üzerine çıktığı elektrik şebekelerinde neden tek başına panel/türbin eklemek yetersiz kalır?
   *İpucu: Kesiklilik, enerji depolama, şebeke ataleti ve mevsimsel açık sorunlarını inceleyiniz.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Karbon Nötr Bilimi ve Teknolojisi* için en az 12 temel kavramı (Kaya özdeşliği, Kapsam 1-2-3, gömülü karbon, LCA, MACC, CCUS, $\mathrm{GWP}_{100}$, kalıcılık, CBAM, yeşil aklama, karbon bütçesi, MRV) neden-sonuç oklarıyla görselleştirin.
2. **Kişisel / Kampüs Envanteri:** Küçük bir laboratuvar veya ofis için elektrik, doğalgaz ve ulaşım verilerini varsayarak yıllık $\text{t CO}_2\text{e}$ hesabı yapın ve en yüksek 3 azaltım önceliğini sıralayın.
3. **Kaya Duyarlılık Analizi:** Bir ülkenin enerji yoğunluğu yıllık %2 ve karbon yoğunluğu %3 düşerken GSYİH %3 büyüyorsa toplam emisyonun yaklaşık yıllık değişimini bulun.
4. **Eleştirel Literatür Özeti:** IPCC AR6 Özet Raporu veya kaynakçadaki temel bir eserin ilgili bölümünden 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **IPCC** — *AR6 Climate Change 2023: Synthesis Report*, IPCC.
- **WRI & WBCSD** — *The Greenhouse Gas Protocol: A Corporate Accounting and Reporting Standard*.
- **ISO 14064-1 / ISO 14040** — *Sera Gazı Envanterleri ve Yaşam Döngüsü Değerlendirmesi Standartları*.
- **D. MacKay** — *Sustainable Energy — without the hot air*, UIT Cambridge.
- **R. C. Hibbeler** — *Structural Analysis*, Pearson.
- **Metcalf & Eddy** — *Wastewater Engineering: Treatment and Resource Recovery*, McGraw Hill.
