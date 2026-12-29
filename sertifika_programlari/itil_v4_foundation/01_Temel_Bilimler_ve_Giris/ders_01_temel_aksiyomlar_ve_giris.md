[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 ITIL v4 Foundation: Temel Aksiyomlar ve Kuramsal Giriş
### *ITIL v4 Foundation · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **ITIL v4 Foundation** sertifikasyonunun ve modern BT Hizmet Yönetimi (ITSM) pratiğinin temel aksiyomlarını tanıtır. ITIL v3'ün katı süreç listesi yaklaşımından farklı olarak **ITIL v4**; **Hizmet Değer Sistemi (*Service Value System — SVS*)**, **Dört Hizmet Yönetimi Boyutu**, **7 Yol Gösterici İlke (*Guiding Principles*)**, **Hizmet Değer Zinciri (*Service Value Chain — SVC*)** ve değerin tek taraflı "teslim edilmesi" yerine müşteriyle **birlikte yaratılması (*value co-creation*)** aksiyomu üzerine kurulur.

Bir kurumun en gelişmiş bulut veya yapay zekâ altyapısı bile olay (*Incident*), sorun (*Problem*), değişiklik (*Change*) ve hizmet seviyesi (*SLA*) pratikleri olmadan kullanıcıya kesintisiz değer sunamaz. ITIL v4 Foundation sınavı da 40 çoktan seçmeli soruda (geçme barajı **%65 — 26/40**, süre 60 dakika) bu kavramların birbirinden nasıl ayrıldığını ve günlük operasyon senaryolarına nasıl uygulandığını ölçer.

---

## 1. Epistemik Çekirdek İlkeler

- **Değerin Birlikte Yaratılması (Value Co-Creation):** Hizmet sağlayıcı değeri tek başına üretip "kutu içinde" vermez; değer, hizmet sağlayıcı ile hizmet tüketicisinin aktif etkileşimi ve geri bildirimiyle ortaklaşa doğar.
- **Çıktı (Output) ile Sonuç (Outcome) Ayrımı:** Bir yardım masası yazılımının veya yedekleme raporunun üretilmesi **çıktıdır** (*output*); kullanıcının işini kesintisiz sürdürebilmesi veya gelir kaybının önlenmesi **sonuçtur** (*outcome*). Hizmet, müşterinin maliyet ve risklerini üstlenmeden istediği sonuçları kolaylaştırmaktır.
- **Yarar ve Güvence Dengesi (Utility & Warranty):** *Utility* ("amaca uygunluk — *fit for purpose*") hizmetin ne yaptığını; *Warranty* ("kullanıma uygunluk — *fit for use*") ise erişilebilirlik, kapasite, süreklilik ve güvenlik düzeyini ifade eder. İkisinden biri eksikse değer oluşmaz.
- **İyileştirme ve Çeviklik Uyumu:** ITIL v4; Agile, DevOps, Lean ve SRE pratikleriyle çelişmez, onları *SVS* çatısı altında birleştirir.

<!-- uaos:gorsel -->
![Yardım masası](../../../assets/lessons/help_desk.webp)

> **🔎 Kavram Odağı · Yardım masası** — Yardım masası, genellikle elektronik veya bilgisayar sorunları için yardım ve bilgi sağlayan bir bölüm veya kişidir. Yardım masası yazılımı, kurumsal yazılım ve iş yazılımı kullanılır. Büyük yardım masalarında, gelen istekleri yönetmekten sorumlu ekip bulunur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Yard%C4%B1m_masas%C4%B1)
>
> *Görsel: Teaching and Learning with Technology · CC BY 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ITS_Help_Desk.jpg)*
<!-- /uaos:gorsel -->

---

## 2. ITIL v4 Hizmet Değer Sistemi (SVS), 7 İlke ve 4 Boyut

### 2.1 Dört Hizmet Yönetimi Boyutu (*Four Dimensions*)

Tek bir boyuta (örneğin yalnızca yazılıma) odaklanmak kurumsal körlük yaratır. Her hizmet şu dört boyutun dengesiyle tasarlanır:

1. **Kurumlar ve İnsanlar (*Organizations & People*):** Roller, yetkinlikler, kültür ve iletişim hatları.
2. **Bilgi ve Teknoloji (*Information & Technology*):** Veri tabanları, CMDB, otomasyon araçları, bulut altyapısı ve bilgi güvenliği.
3. **Ortaklar ve Tedarikçiler (*Partners & Suppliers*):** Dış kaynak sözleşmeleri, bulut sağlayıcıları ve entegratörler.
4. **Değer Akışları ve Süreçler (*Value Streams & Processes*):** İşlerin talep anından değere dönüşene kadar izlediği adımlar ve entegrasyonlar.

### 2.2 Yedi Yol Gösterici İlke (*Guiding Principles*)

| İlke | Temel Anlamı | Günlük Operasyon Örneği |
| :--- | :--- | :--- |
| **Değere odaklan (*Focus on value*)** | Her karar müşteri/iş değerine doğrudan bağlanmalıdır | Kullanılmayan 40 rapor ekranını kaldırmak |
| **Olduğun yerden başla (*Start where you are*)** | Çalışan şeyi çöpe atma; önce mevcut durumu ölç ve incele | Sıfırdan ITSM aracı almadan önce mevcut akışı ölçmek |
| **Geri bildirimle aşamalı ilerle** | Dev "big-bang" projeler yerine küçük döngülerle teslim et | Yeni portalı önce tek departmanda pilot açmak |
| **İş birliği yap ve görünürlüğü artır** | Siloları kır, paydaşları karara erken dâhil et | Değişiklik öncesi Geliştirme, Ağ ve Güvenliği aynı masaya almak |
| **Bütüncül düşün ve çalış** | Tek bir ekibin lokal optimizasyonu tüm sistemi bozmasın | Dağıtım hızını artırırken izleme ve geri alma planını eklemek |
| **Basit ve pratik tut** | Değer üretmeyen bürokrasiyi ve aşırı karmaşıklığı ele | Standart düşük riskli talepleri tek tıkla onaylamak |
| **Optimize et ve otomatikleştir** | Önce süreci sadeleştir, sonra otomasyona bağla | Şifre sıfırlamayı self-servis otomasyona devretmek |

### 2.3 Hizmet Değer Zinciri (SVC) Akışı

```mermaid
flowchart LR
    DEM["Fırsat / Talep\n(Opportunity / Demand)"] --> PLN["Plan\n(Planlama)"]
    DEM --> ENG["Engage\n(Paydaş Etkileşimi)"]
    ENG --> DTR["Design & Transition\n(Tasarım & Geçiş)"]
    ENG --> OBT["Obtain / Build\n(Edin / Geliştir)"]
    DTR --> DEL["Deliver & Support\n(Sunum & Destek)"]
    OBT --> DEL
    DEL --> VAL["Değer\n(Value Co-Creation)"]
    PLN -.-> IMP["Improve\n(Sürekli İyileştirme)"]
    IMP -.-> DEL
```

---

## 3. Çekirdek ITIL v4 Pratikleri ve Erişilebilirlik Matematiği

ITIL v4'te 34 pratik bulunur; Foundation sınavında en ağır pay **7 çekirdek pratiğe** (*Incident, Problem, Change Enablement, Service Desk, Service Request, Service Level Management, Continual Improvement*) aittir.

| Pratik | Temel Amaç | Tipik Yanılgı / Ayırt Edici Nokta |
| :--- | :--- | :--- |
| **Olay Yönetimi (*Incident*)** | Normal hizmeti **mümkün olan en hızlı** şekilde geri getirmek | Kök neden araştırmaz; gerekirse geçici çözüm (*workaround*) uygular |
| **Sorun Yönetimi (*Problem*)** | Bir veya daha fazla olayın **kök nedenini** bulup tekrarını önlemek | *Known Error* (bilinen hata) kaydı üretir; çözüm değişikliğe gider |
| **Değişiklik Etkinleştirme (*Change*)** | Riskleri değerlendirip değişiklikleri yetkilendirmek (Standart/Normal/Acil) | *Standard*: önceden onaylı düşük risk; *Emergency*: acil kurul onaylı |
| **Hizmet İsteği (*Service Request*)** | Önceden tanımlı, düşük riskli kullanıcı talebini (yetki, şifre) karşılamak | Arıza değildir; SLA yerine genellikle talep akışıyla otomasyona alınır |
| **Hizmet Masası (*Service Desk*)** | Empati ve çok kanallı iletişimle **tek iletişim noktası (SPOC)** olmak | Sadece teknik bilet açan ekip değil, değer/deneyim köprüsüdür |

### Hizmet Güvencesi (Warranty) İçin Paralel Erişilebilirlik

Yedekli hizmet bileşenlerinin (ör. çift kimlik doğrulama sunucusu) erişilebilirliği:

$$A_{\text{paralel}} = 1 - \prod_i (1 - A_i)$$

Örneğin her biri %98 erişilebilirliğe sahip iki bağımsız kimlik doğrulama düğümü paralel çalıştığında toplam erişilebilirlik $1 - (0{,}02)^2 = 0{,}9996$ (**%99,96**) olur.

---

## 4. Adım Adım Çalıştırılmış Vaka: Tekrarlayan ERP Yavaşlama Krizi

**Senaryo:** Kurumsal bir üretim firmasında her Pazartesi saat 09:00–09:45 arasında ERP sipariş ekranı donmakta ve çalışanlar 45 dakika boyunca fatura kesememektedir.

**Adım 1 — Hizmet Masası (*Service Desk*) & Olay Yönetimi (*Incident*):**
İlk telefon düştüğünde destek ekibi olayı **P1 / Yüksek Öncelikli Incident** olarak açar. Hedef kök neden bulmak değil iş akışını hızla kurtarmaktır: Önbellek temizliği ve uygulama servisinin yeniden başlatılması (*workaround*) ile sistem **12 dakikada** normale döner.

**Adım 2 — Sorun Yönetimi (*Problem*):**
Aynı belirti üç hafta üst üste tekrar ettiği için **Problem kaydı** açılır. İzleme günlükleri incelendiğinde kök nedenin *Pazartesi 08:50'de çalışan haftalık büyük raporlama işinin veritabanı kilidine (table lock) yol açması* olduğu bulunur. Kök neden ve geçici çözüm *Known Error Database (KEDB)* içine yazılır.

**Adım 3 — Değişiklik Etkinleştirme (*Change Enablement*):**
Kalıcı çözüm (raporlama işini salt okunur replika veritabanına yönlendirmek ve gece 02:00'ye almak) önceden onaylı olmadığı için **Normal Change** olarak açılır; etki analizi, test kanıtı ve geri alma planı (*rollback plan*) Change Authority onayına sunulur.

**Adım 4 — Hizmet Seviyesi ve Sürekli İyileştirme (*SLM & Continual Improvement*):**
Eski SLA "sunucu %99,9 ayakta" (*karpuz etkisi / watermelon effect*) gösterdiği için yeşil yanıyordu; oysa kullanıcılar fiilen çalışamıyordu. Yeni iş odaklı SLA **"Pazartesi zirve saatinde sipariş yanıt süresi < 2 sn"** olarak güncellenir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"Olay Yönetimi ile Sorun Yönetimi aynı şeyin farklı aşamalarıdır" yanılgısı:** Amaçları zıttır: Incident **hızla ayağa kaldırmayı**, Problem ise **kalıcı olarak kök nedeni ortadan kaldırmayı** hedefler.
2. **"Acil Değişiklik (Emergency Change) test ve onay gerektirmeyen serbest geçiştir" hatası:** Acil değişikliklerde test ve belgeleme mümkün olan ölçüde yapılır; yalnızca zaman darlığı nedeniyle hızlandırılmış bir *Emergency Change Authority (ECAB)* onayı kullanılır.
3. **"Bütün teknik metrikler yeşilse hizmet kalitesi iyidir (Watermelon Effect)" yanılgısı:** Dışı yeşil (CPU/uptime iyi) ama içi kırmızı (kullanıcı ödeme alamıyor) olan metrikler değer ölçmez; *outcome* odaklı SLA şarttır.
4. **"Optimize et ve otomatikleştir ilkesi her şeyi hemen robotize etmek demektir" hatası:** Karmaşık ve bozuk bir süreci otomatikleştirmek, **hatayı daha hızlı üretmekten** başka bir işe yaramaz; önce sadeleştir (*optimize*), sonra otomatikleştir.

---

## 6. Öz Değerlendirme Soruları

1. Bir e-ticaret sitesinin 24 saat kesintisiz çalışması (*availability*) ve güvenli şifreleme kullanması ITIL v4'te **Utility** mi yoksa **Warranty** kavramına mı girer?
   - *İpucu:* "Amaca uygunluk (*ne yaptığı*)" ile "kullanıma uygunluk (*ne kadar güvenilir olduğu*)" ayrımını kullanın.
2. ITIL v4 **7 Yol Gösterici İlke** içinden, yeni bir ITSM yazılımı almadan önce mevcut süreçleri ve verileri ölçmeyi öneren ilke hangisidir?
   - *İpucu:* *Start where you are* (Olduğun yerden başla) ilkesini açıklayın.
3. Bir kullanıcının yeni bir laptop veya standart bir yazılım lisansı talep etmesi neden *Incident* değil *Service Request* olarak sınıflandırılır?
   - *İpucu:* Planlanmamış kesinti/kalite düşüşü ile önceden tanımlı normal hizmet talebi arasındaki farkı belirtin.
4. **Karpuz Etkisi (*Watermelon Effect*)** kavramını Hizmet Seviyesi Yönetimi (*SLM*) bağlamında bir örnekle açıklayın.
   - *İpucu:* Teknik SLA göstergeleri yeşilken iş biriminin yaşadığı gerçek deneyim kaybını vurgulayın.
5. `Standard Change`, `Normal Change` ve `Emergency Change` arasındaki yetkilendirme ve risk değerlendirme farklarını özetleyin.
   - *İpucu:* Önceden onaylı tekrarlı işlem, her seferinde değerlendirilen değişiklik ve acil/yüksek öncelikli müdahale ayrımını yapın.

---

## Kaynakça

- **AXELOS / PeopleCert** (2019). *ITIL Foundation: ITIL 4 Edition*. TSO (The Stationery Office).
- **Claire Agutter** (2019). *ITIL 4 Essentials: Your Essential Guide for the ITIL 4 Foundation Exam*. IT Governance Publishing.
- **Betsy Beyer et al.** (2016). *Site Reliability Engineering*. O'Reilly Media.
- **Gene Kim, Jez Humble, Patrick Debois & John Willis** (2021). *The DevOps Handbook* (2. baskı). IT Revolution Press.
- **ISO/IEC** (2018). *ISO/IEC 20000-1: Information Technology — Service Management*.
