[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Yönetim Bilişim Sistemleri: Temel Aksiyomlar ve Kuramsal Giriş
### *Yönetim Bilişim Sistemleri · Kademe 01 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Yönetim Bilişim Sistemleri (YBS)** disiplinini ayakta tutan temel aksiyomları, sosyoteknik sistem yaklaşımını, ilişkisel veri bütünlüğü ve hizmet güvenilirliği ilkelerini ve BT yatırım değerleme modellerini tanıtır. YBS yalnızca yazılım veya veritabanı mühendisliği değildir; insan, iş süreçleri, kurumsal strateji ve bilgi teknolojisi katmanlarını birbirine entegre ederek ölçülebilir örgütsel değer ve karar kalitesi üreten disiplinlerarası bir köprüdür. Kademe 02–04 arasındaki veritabanı yönetimi, ERP sistemleri, iş zekâsı, sistem analizi ve bilgi güvenliği yönetişimi dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

YBS'nin ilk çekirdek ilkesi, **veri–enformasyon–bilgi–karar dönüşümüdür**. Ham veri tek başına kurumsal değer taşımaz; ancak temiz, yapılandırılmış ve ilişkisel olarak tutarlı bir veritabanı modelinde bağlama kavuştuğunda enformasyona, analiz edildiğinde bilgiye ve yönetsel eyleme dönüştüğünde rekabet avantajına evrilir (*"çöp girerse çöp çıkar / GIGO"* ilkesi).

İkinci ilke, **sosyoteknik uyumdur**. Bir ERP veya CRM projesi teknik olarak kusursuz yazılsa bile, mevcut iş süreçleri sadeleştirilmeden ve kullanıcı eğitimi/teşvik yapısı tasarlanmadan devreye alındığında başarısız olur. Dolayısıyla dış çevre ve stratejik hedeflerle iç BT mimarisinin hizalanması (*IT-business alignment*) başarının ana koşuludur.

Üçüncü ilke, **veri etiği, güvenlik ve şeffaf yönetişimdir**. Kişisel verilerin korunması (KVKK/GDPR), en az ayrıcalık (*least privilege*) ilkesi, denetim izi (*audit trail*) ve algoritmik şeffaflık; modern bilgi sistemlerinin güvenilirlik ve sürdürülebilirlik temelini oluşturur.

<!-- uaos:gorsel -->
![Veritabanı](../../../assets/lessons/database.webp)

> **🔎 Kavram Odağı · Veritabanı** — Veritabanları, yapılandırılmış bilgi veya verilerin depolandığı alanlardır. Bilgi artışıyla birlikte bilgisayarda bilgi depolama ve bilgiye erişim konularında yeni yöntemlere ihtiyaç duyulmuştur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Veritaban%C4%B1)
>
> *Görsel: BernardoSulzbach · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DVD_Rental_Query.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. İlişkisel Normalizasyon ve ACID Bütünlük İlkesi
Kurumsal veritabanlarında tekrarlı kayıtların (*redundancy*) güncelleme, ekleme ve silme anomalilerine yol açmasını önlemek için **normalizasyon** (1NF → 2NF → 3NF) uygulanır. Ayrıca finansal ve operasyonel işlemlerin güvenilirliği dört temel özellik olan **ACID** aksiyomuna dayanır: *Atomicity* (hep ya hiç), *Consistency* (kurallara uyum), *Isolation* (eşzamanlı çakışmasızlık) ve *Durability* (kalıcılık).

### 2.2. Sistem Kullanılabilirliği (SLA) ve Yatırım Getirisi (ROI)
Bir bilgi sisteminin operasyonel güvenilirliği **hizmet düzeyi erişilebilirliği ($A$)** ile ölçülür; burada $\mathrm{MTBF}$ arızalar arası ortalama süreyi, $\mathrm{MTTR}$ ortalama onarım süresini gösterir:

$$A = \frac{\mathrm{MTBF}}{\mathrm{MTBF} + \mathrm{MTTR}}$$

Finansal gerekçelendirme ise BT altyapı/yazılım projelerinin **yatırım getirisi ($\mathrm{ROI}$)**, sabit lisans/sunucu yatırımlarının kullanıcı veya işlem hacmiyle karşılandığı **başabaş noktası ($Q_{\mathrm{BE}}$)** ve dijital ürün/SaaS kanallarında **$\mathrm{LTV}/\mathrm{CAC} \ge 3$** dengesi üzerinden yapılır:

$$\mathrm{ROI} = \frac{\text{Net Getiri} - \text{Maliyet}}{\text{Maliyet}}, \qquad Q_{\mathrm{BE}} = \frac{F}{P - VC}, \qquad \frac{\mathrm{LTV}}{\mathrm{CAC}} \ge 3$$

| Sistem Türü | Temel Örgütsel Düzey | Veri Profili | Başlıca İşlev | Örnek Platform / Teknoloji |
| :--- | :--- | :--- | :--- | :--- |
| **TPS (İşlem İşleme)** | Operasyonel | Gerçek zamanlı, yüksek doğruluklu | Günlük satış, sipariş, bordro ve stok kaydı | POS, bankacılık çekirdeği, sipariş veritabanı |
| **ERP (Kurumsal Kaynak)** | Operasyonel–Taktik | Bütünleşik tek ilişkisel şema | Finans, satın alma, üretim ve İK entegrasyonu | SAP, Odoo, ERPNext |
| **CRM (Müşteri İlişkileri)** | Taktik | Müşteri yaşam döngüsü ve etkileşim | Satış hunisi, destek, tutundurma | Salesforce, HubSpot |
| **BI / DSS (İş Zekâsı)** | Taktik–Stratejik | Tarihsel, toplulaştırılmış (*OLAP / Data Warehouse*) | Pano raporlama, tahminleme ve karar desteği | Power BI, Metabase, SQL |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İş İhtiyacı & Süreç Analizi (BPMN)"] --> B["Veri Modelleme & BT Stratejisi"]
    B --> C["Mimari, Bütçe & Güvenlik Planı"]
    C --> D["Geliştirme, Test & Değişim Yönetimi"]
    D --> E["SLA, Veri Kalitesi & ROI / OKR İzleme"]
    E -->|"Sürekli İyileştirme"| B
```

Bu yaşam döngüsünün en çok ihmal edilen adımı **değişim yönetimidir (*change management*)**. Yeni sistemin veri şeması hazır olsa dahi çalışanlar eski Excel tablolarını paralel olarak kullanmaya devam ederse "tek gerçek kaynak" (*single source of truth*) ilkesi çöker.

---

## 4. Adım Adım Çözümlü Örnek ve Vaka Analizi

**Problem:** Orta ölçekli bir perakende zinciri, dağınık Excel tablolarını bırakıp merkezi bir ERP ve iş zekâsı (BI) sistemine geçmeyi planlamaktadır. Yıllık lisans, bulut sunucu, danışmanlık ve personel eğitimi dahil toplam ilk yıl maliyeti $C = 1.200.000\text{ TL}$'dir. Yeni sistemin ilk yılda sağlayacağı ölçülebilir brüt faydalar; hatalı stok siparişlerinin önlenmesi ($650.000\text{ TL}$), manuel raporlama işçilik tasarrufu ($550.000\text{ TL}$) ve hızlanan tahsilattan kaynaklı finansman kazancı ($400.000\text{ TL}$) olarak öngörülmektedir. Ayrıca sistemin kritik satış modülü için yıllık toplam planlanmamış kesinti süresi $\mathrm{SLA} = \%99.9$ hedeflenmektedir. (a) İlk yıl net faydasını ve $\mathrm{ROI}$'yi hesaplayın. (b) `%99.9` erişilebilirlik hedefinin bir yılda izin verdiği maksimum toplam kesinti süresini (saat ve dakika) bulun. (c) Sabit yıllık bakım maliyeti $F = 360.000\text{ TL}$ ve raporlama otomasyonundan mağaza başı yıllık net katkı $P - VC = 18.000\text{ TL}$ ise başabaş mağaza sayısını belirleyin.

**Çözüm:**

1. **İlk yıl ROI hesabı:**
   - Toplam ölçülebilir brüt getiri: $650.000 + 550.000 + 400.000 = 1.600.000\text{ TL}$.
   - Net getiri: $1.600.000 - 1.200.000 = 400.000\text{ TL}$.
   - Yatırım getirisi:
     $$\mathrm{ROI} = \frac{1.600.000 - 1.200.000}{1.200.000} = \frac{400.000}{1.200.000} \approx +0.333 \;\;(\%33.3)$$
   İlk yılda bile yüksek danışmanlık/kurulum bedelini karşılayıp +%33.3 getiri üretmektedir.

2. **SLA %99.9 maksimum kesinti bütçesi:** Bir yıl $365 \times 24 = 8.760\text{ saat}$ olduğundan izin verilen azami kesinti oranı $1 - 0.999 = 0.001$:
   $$\text{Maksimum Kesinti} = 8.760 \times 0.001 = 8.76\text{ saat} \approx 8\text{ saat } 46\text{ dakika/yıl}$$
   Bu eşik, tüm mağazaların yıllık kesinti toplamının 9 saatin altında tutulmasını, yani otomatik yedekleme (*failover*) ve izleme alarmlarının zorunlu olduğunu gösterir.

3. **Başabaş mağaza sayısı:**
   $$Q_{\mathrm{BE}} = \frac{360.000}{18.000} = 20\text{ mağaza}$$
   Zincirin en az 20 mağazalık bir ölçeğe sahip olması yıllık sabit bakım giderini amorti etmek için yeterlidir.

4. **Birim doğrulaması:** Tüm tutarlar TL/yıl, zaman birimi saat/yıl olarak tutarlıdır; $\mathrm{ROI}$ boyutsuz oran, $Q_{\mathrm{BE}}$ doğrudan mağaza sayısını verir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

YBS projelerinde en yıkıcı yanılgı, **"kötü bir iş sürecini yazılıma aktarmanın verimlilik sağlayacağını" sanmaktır**. Bilgisayarlı bir karmaşa yalnızca daha hızlı bir karmaşa üretir; otomasyondan önce süreç mutlaka sadeleştirilmeli ve gereksiz onay adımları elenmelidir.

İkinci yanılgı, **tüm kurumsal verileri tek bir dev Excel dosyasında veya normalleştirilmemiş tabloda tutmanın "pratik" olduğu düşüncesidir**. Veri tekrarı arttıkça bir müşterinin adresi bir tabloda güncellenip diğerinde eski kalır (*güncelleme anomalisi*) ve yönetici panoları çelişkili sayılar üretmeye başlar.

Üçüncü eleştirel nokta, **toplam sahip olma maliyetini (TCO) yalnızca ilk yazılım lisans fiyatıyla ölçmektir**. Oysa eğitim, veri temizleme/taşıma (*migration*), entegrasyon, siber güvenlik denetimleri ve yıllık bakım çoğu zaman toplam maliyetin büyük bölümünü oluşturur.

---

## 6. Öz Değerlendirme Soruları

1. **Bir müşteri-sipariş veritabanında müşteri adresini her sipariş satırında tekrarlamak yerine ayrı bir `Müşteriler` tablosunda tutmak (normalizasyon) hangi üç anomaliyi önler?** *(İpucu: Güncelleme, ekleme ve silme anomalilerini örnekleyin.)*
2. **ACID ilkelerinden "Atomicity" (atomiklik) bir banka havalesi işleminde sistem elektrik kesintisi yaşadığında neyi garanti eder?** *(İpucu: Bir hesaptan düşülüp diğerine geçmeme riskini irdeleyin.)*
3. **SLA erişilebilirlik hedefi `%99.9` yerine `%99.99`'a ("dört dokuz") çıkarıldığında yıllık izin verilen kesinti süresi nasıl değişir?** *(İpucu: $8.760 \times 0.0001$ hesabıyla yaklaşık 52.6 dakika eşiğini doğrulayın.)*
4. **Kişisel verilerin yoğun işlendiği bir CRM projesinde "en az ayrıcalık" (*least privilege*) ilkesi neden hem güvenlik hem de yasal uyum gereğidir?** *(İpucu: İç kaynaklı sızıntı riskini ve KVKK/GDPR sorumluluğunu tartışın.)*
5. **Çözümlü örnekteki ERP yatırımında ilk yıl $\mathrm{ROI} = +\%33.3$ çıkarken, çalışan direnci nedeniyle veri giriş hataları %20 artarsa hangi varsayım bozulur?** *(İpucu: Stok tasarrufu ve manuel raporlama faydalarının gerçekleşme olasılığını değerlendirin.)*

---

## Kaynakça

- **K. C. Laudon & J. P. Laudon** — *Management Information Systems: Managing the Digital Firm*: YBS'nin kanonik temel ders kitabı.
- **R. Elmasri & S. B. Navathe** — *Fundamentals of Database Systems*: İlişkisel model, SQL ve normalizasyon klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve bilgi teknolojisi hizalaması.
- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve karar kalitesi.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation*: Dijital iş modeli tasarımı ve yenilik.
