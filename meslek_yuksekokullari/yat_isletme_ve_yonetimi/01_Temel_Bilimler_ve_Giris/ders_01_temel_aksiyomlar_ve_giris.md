[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Yat İşletme ve Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Yat İşletme ve Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“Denizcilikte hata payı karadakinden dar, hazırlığın bedeli ise telafisizdir; iyi bir yat yöneticisi fırtınayı limandayken hesaplar.” — **Denizcilik Emniyeti İlkesi***

Bu modül, **Yat İşletme ve Yönetimi** disiplinini ayakta tutan temel aksiyomları, denizde emniyet ve yasal mevzuatı (SOLAS/MARPOL/COLREG temelleri), hidrostatik denge/stabilite ve yakıt-menzil hesabını, charter/marina işletme ekonomisini ve teknik bakım planlamasını bütüncül olarak tanıtır. Kademe 02–04 arasındaki seyir ve meteoroloji, yat makineleri/elektrik sistemleri, marina yönetimi, yat hukuku/sigortası ve süperyat misafir hizmetleri dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Disiplinin Kapsamı

Yat işletme ve yönetimi; denizcilik teknik güvenliği, konaklama/hizmet kalitesi ve finansal varlık yönetiminin tek gövdede birleştiği disiplinlerarası bir alandır. Üç değişmez aksiyom geçerlidir:

1. **Denizde Can Emniyeti ve Tekne Elverişliliği Aksiyomu:** Hiçbir charter takvimi veya VIP misafir beklentisi, teknenin denize elverişliliğinin (seaworthiness), can kurtarma/yangın ekipmanı kontrolünün ve hava durumu limitlerinin önüne geçemez.
2. **Önleyici Bakım ve Sistem Yedekliliği Aksiyomu:** Denizde arıza çıktığında teknik servis çağırmak mümkün olmayabilir. Ana makine, jeneratör, akü grubu, sintine pompaları ve seyir elektroniği **çalışma saati bazlı periyodik bakım (PMS)** ve yedek parça envanteriyle yönetilir.
3. **Çevre Koruma (Mavi Bayrak / MARPOL) ve Mali Şeffaflık Aksiyomu:** Sintine, gri/siyah su ve katı atıkların denize deşarjı kesinlikle yasaktır; tüm atıklar marina atık alım tesislerine teslim edilir (Mavi Kart takibi). Charter operasyonlarında ise **APA (Advance Provisioning Allowance)** ve tekne bütçesi kuruşu kuruşuna raporlanır.

<!-- uaos:gorsel -->
![Marina](../../../assets/lessons/marina.webp)

> **🔎 Kavram Odağı · Marina** — Marina, küçük teknelerin ve yatların barınabilmeleri için özel bir mendirekle çevrilen veya bir liman içinde ayrılan deniz alanı, yat limanı. Limanlardan farkları modern bir hizmet anlayışı ile burada sunulan imkanların büyük kısmının teknelerin yanına kadar getirmesidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Marina)
>
> *Görsel: Donatas Dabravolskas · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Guarda-corpo_da_Avenida_Portugal_-_Rio_de_Janeiro_-_20220923024517.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Denizcilik Fiziği, Enerji ve İşletme Denklemleri

### Arşimet İlkesi, Deplasman ve Stabilite (GM)
Bir yatın yüzme koşulu, taşırdığı su kütlesinin (deplasman, $\Delta$) tekne toplam ağırlığına eşit olmasıdır:

$$\Delta = \rho_{\text{deniz}} \cdot \nabla$$

Burada $\rho_{\text{deniz}} \approx 1,025\text{ ton/m}^3$ (deniz suyu yoğunluğu), $\nabla$ ise su altı gövde hacmidir ($\text{m}^3$). Yatın enine dengesini belirleyen en kritik parametre **Metasantrik Yükseklik ($\mathrm{GM}$)** olup pozitif ve yeterli olmalıdır; güverte üstü ağır yük eklemek ağırlık merkezini ($G$) yükseltip $\mathrm{GM}$'yi küçülterek alabora riskini artırır.

### Yakıt Tüketimi, Menzil ve “Üçte Bir Kuralı”
Seyir planlamasında güvenli yakıt yönetimi için toplam yakıtın **1/3'ü gidişe, 1/3'ü dönüşe, 1/3'ü ise emniyet rezervine** (ters rüzgâr, akıntı, rota sapması) ayrılır. Seyir süresi ($t$), menzil ($R$) ve güvenli hız ($v$, knot = deniz mili/saat) ilişkisi:

$$t = \frac{D}{v}, \qquad R_{\text{güvenli}} = \frac{V_{\text{yakıt}} \times (1 - r_{\text{rezerv}})}{\dot{q}} \times v$$

Burada $D$ mesafe (NM — deniz mili; $1\text{ NM} = 1.852\text{ m}$), $\dot{q}$ saatlik yakıt tüketimi ($\text{L/saat}$), $r_{\text{rezerv}}$ güvenlik rezervi oranıdır (genellikle 0,20–0,33). *Not:* Deplasman gövdeli yatlarda yakıt tüketimi hızın yaklaşık **küpüyle** ($P \propto v^3$) artar; 10 knot yerine 8 knot seyretmek tüketimi dramatik biçimde düşürür.

### Marina ve Charter Temel İşletme Parametreleri Tablosu

| İşletme Alanı | Temel Gelir / Gider Kalemi | Kritik KPI / Standart | Yasal / Operasyonel Referans |
| :--- | :--- | :--- | :--- |
| **Marina Bağlama (Berthing)** | Boy × En ($\text{m}^2$) veya boy bazlı yıllık/günlük bağlama | Bağlama doluluk % & m² geliri | 2634 sayılı Turizm Teşvik / Marina Yönetmeliği |
| **Yat Charter (Haftalık)** | Haftalık kira + MYBA sözleşmesi + **APA (%25–35)** | Sezon hafta doluluğu & misafir puanı | MYBA / Deniz Turizmi Yönetmeliği |
| **Teknik Bakım & Çekek** | Zehirli boya (antifouling), tutya (anot), motor bakımı | Planlı bakım tamamlama % | Üretici PMS & klas kuruluşu (RINA/Lloyd/TL) |
| **Enerji & Elektrik** | Sahil elektriği (shore power 230/400V) + servis akü bankası | Günlük Ah tüketimi & %50 deşarj sınırı | ISO 13297 / Galvanik izolasyon |

---

## 3. Kavramsal Yat Operasyonu ve Sezon Döngüsü Akışı

```mermaid
flowchart LR
    A["Kışlama, Çekek & PMS Bakım"] --> B["Denize İndirme & Emniyet Denetimi"]
    B --> C["Charter Planlama, Hava & Rota (Üçte Bir)"]
    C --> D["Misafir Kabul, Güvenlik Brifingi & Seyir"]
    D --> E["Turnaround: Temizlik, APA Hesabı & Kontrol"]
    E -->|"Hasar/Arıza Kaydı & Mavi Kart"| A
```

---

## 4. Adım Adım Uygulamalı Hesaplama: Charter Seyrinde Yakıt, Akü ve APA Planlaması

**Senaryo:** 18 metre boyunda çift dizel motorlu bir motoryat, Göcek'ten Kaş'a tek yönde **$D = 60\text{ NM}$** seyir yapacaktır. Yatın ekonomik seyir hızı $v = 10\text{ knot}$, bu hızda çift motor toplam tüketimi $\dot{q} = 80\text{ L/saat}$ ve yakıt deposu kapasitesi **$2.000\text{ L}$**'dir. Ayrıca 1 haftalık charter kirası **25.000 €** olup APA oranı **%30** alınmıştır. Motorin fiyatı 1,40 €/L olarak verilmiştir.

1. **Adım 1 — Seyir Süresi ve Tek Yön Yakıt Tüketimi:**
   - Süre: $t = \frac{60\text{ NM}}{10\text{ knot}} = \mathbf{6\text{ saat}}$.
   - Tek yön yakıt: $6\text{ saat} \times 80\text{ L/saat} = \mathbf{480\text{ L}}$.
   - Gidiş-dönüş (120 NM) toplam yakıt: $480 \times 2 = \mathbf{960\text{ L}}$.
2. **Adım 2 — Güvenli Emniyet Rezervi Kontrolü:**
   - Depoda kalan yakıt: $2.000 - 960 = 1.040\text{ L}$ (%52).
   - Bu, %33'lük (*Üçte Bir Kuralı* = 667 L) emniyet rezervinin rahatça üzerindedir; ayrıca jeneratör tüketimi için (ör. günde 6 saat × 4 L/saat = 24 L/gün × 7 gün = 168 L) yeterli pay vardır.
   - Haftalık toplam motor + jeneratör yakıtı: $960 + 168 = 1.128\text{ L}$.
3. **Adım 3 — APA Bütçe Kontrolü:**
   - Toplanan APA: $25.000 \times 0,30 = \mathbf{7.500\text{ €}}$.
   - Tahmini yakıt gideri: $1.128\text{ L} \times 1,40\text{ €/L} \approx \mathbf{1.579\text{ €}}$.
   - Kalan APA payı (kumanya, marina bağlama, transitlog/liman harçları, su/elektrik): $7.500 - 1.579 = \mathbf{5.921\text{ €}}$.
   *Etik Kural:* APA bir kâr kalemi değil, misafir adına harcanan avanstır; tüm fiş/faturalar kaptan tarafından eksiksiz dosyalanır ve artan tutar charter sonunda misafire iade edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Hızı 10 knot'tan 14 knot'a çıkarmak sadece %40 daha fazla yakıt yakar.”** *Eleştiri:* Su direnci ve gereken güç hızın küpüyle yaklaşık orantılıdır: $(14/10)^3 \approx 2,74$ kat güç! Hız artışı saatte yakıtı katlayarak artırır ve menzili sertçe kısaltır.
- **Yanılgı 2: “Mavi Bayraklı marinada bağlıyken tanklar dolarsa gece açıkta sessizce boşaltılabilir.”** *Eleştiri:* Bu hem ağır deniz çevresi suçu (yüksek para cezası ve Mavi Kart iptali) hem de bölge ekosistemine telafisiz zarardır. Tüm atıklar lisanslı atık alım noktalarına verilmelidir.
- **Yanılgı 3: “Tutya (kurbanlık anot) aşınmıyorsa çok kaliteli olduğu için değişimine gerek yoktur.”** *Eleştiri:* Anot aşınmıyorsa ya yanlış alaşım (tatlı su vs. deniz suyu) seçilmiştir ya da gövde bağlantısında elektriksel kopukluk vardır; bu durumda **pervane, şaft veya saildrive** galvanik korozyonla yenir!
- **Yanılgı 4: “Kurşun-asit / AGM servis aküsünü %10'a kadar boşaltmak kapasiteyi daha verimli kullanır.”** *Eleştiri:* Geleneksel derin döngü aküler düzenli olarak %50'nin altına indirilirse ömürleri dramatik biçimde kısalır; enerji hesabı her zaman **kullanılabilir kapasite (%50)** üzerinden yapılmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. **Yat işletmeciliğinde yakıt planlamasındaki “Üçte Bir Kuralı” neyi ifade eder ve neden karadaki bir otomobil planlamasından daha katıdır?** *(İpucu: Ters rüzgâr/akıntı, deniz durumu ve yolda istasyon bulunmaması.)*
2. **80 NM mesafeyi 8 knot hızla ve saatte 50 L yakıt tüketerek kat edecek bir yat için tek yön süre ve gidiş-dönüş yakıt ihtiyacı nedir?** *(İpucu: $t = D/v$, gidiş-dönüş için 2 ile çarpın.)*
3. **20.000 € haftalık kiralamada %25 APA alındıysa ve tüm giderler fişle 4.100 € tuttuysa charter sonunda kaptanın yapması gereken işlem nedir?** *(İpucu: APA emanet avanstır; farkı raporla iade edin.)*
4. **Kışlama bakımında anot (tutya) değişimi ve sahil elektriğinde galvanik izolatör kullanımının gövde korumadaki rolünü açıklayın.** *(İpucu: Galvanik korozyon ve kaçak akımlar.)*
5. **Deplasman gövdeli bir yatın seyir hızını %20 düşürmesinin yaklaşık güç/yakıt tüketimine etkisi nasıl yorumlanır?** *(İpucu: Küp yasası — $0,8^3 \approx 0,51$.)*

---

## Kaynakça

- **T. Dedekam** — *Seamanship & Navigation / Yacht Handling*: Seyir emniyeti, demirleme ve hava durumu yönetimi.
- **N. Calder** — *Boatowner’s Mechanical and Electrical Manual*: Yat makineleri, elektrik, akü ve korozyon biliminin klasiği.
- **A. Rawson & E. Tupper** — *Basic Ship Theory*: Hidrostatik denge, deplasman ve stabilite temelleri.
- **IMO** — *COLREG (Denizde Çatışmayı Önleme)* ve *MARPOL (Deniz Kirliliğini Önleme)* Sözleşmeleri.
- **MYBA & T.C. Deniz Turizmi Yönetmeliği**: Charter sözleşmeleri, APA şeffaflığı ve marina işletme esasları.
