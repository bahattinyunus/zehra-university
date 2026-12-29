[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Google Cloud Professional: Temel Aksiyomlar ve Kuramsal Giriş
### *Google Cloud Professional · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Google Cloud Professional Cloud Architect (PCA)** ve ilişkili mühendislik sertifikalarının üzerine kurulduğu temel aksiyomları tanıtır. Google Cloud Platform'u (GCP) diğer bulut sağlayıcılardan ayıran çekirdek tasarım kararları — **küresel VPC ağ modeli**, **kaynak hiyerarşisi ve IAM kalıtımı**, **GKE/Kubernetes orkestrasyonu**, **Cloud Spanner/BigQuery veri katmanı** ve **Site Reliability Engineering (SRE)** güvenilirlik matematiği — bu dersin omurgasını oluşturur.

Google Cloud mimari sorularının ve üretim sistemlerinin temel ölçütü **Google Cloud Architecture Framework**'ün altı sütunudur: *Operational Excellence, Security/Privacy/Compliance, Reliability, Cost Optimization, Performance Optimization* ve *Sustainability*. Doğru mimar, en pahalı servisi seçen değil; iş gereksinimini (RTO, RPO, gecikme, uyum, maliyet) en yalın yönetilen servisle karşılayan kişidir.

---

## 1. Epistemik Çekirdek İlkeler

- **Kaynak Hiyerarşisi ve Miras (Inheritance):** GCP'de kaynaklar katı bir ağaç yapısında düzenlenir: `Organization → Folders → Projects → Resources`. Üst düğümde verilen IAM izni **aşağıya doğru otomatik miras alınır** (yalnızca eklemelidir; alt düzeyde üstteki bir `Allow` kaldırılamaz!). Kısıtlamalar ise **Organization Policy Constraints** ile uygulanır.
- **Küresel VPC (Global VPC) Soyutlaması:** AWS'nin bölgesel VPC yapısının aksine GCP'de **VPC küreseldir**, **alt ağlar (*subnets*) bölgeseldir**. Aynı VPC içindeki farklı kıtalardaki alt ağlar (ör. `europe-west3` ve `us-central1`) ek VPN veya peering kurmadan Google'ın özel küresel omurgası üzerinden haberleşir.
- **SRE Tabanlı Güvenilirlik (SLI / SLO / Error Budget):** "Sıfır kesinti" imkânsız ve verimsizdir. Ölçülebilir *Service Level Indicator (SLI)* tanımlanır, hedef *Service Level Objective (SLO)* belirlenir ve kalan *hata bütçesi (1 − SLO)* yeni sürüm çıkarma hızı ile istikrar arasındaki mühendislik freni olarak kullanılır.
- **Blueprint ve Hands-On Disiplini:** Sınavdaki vaka çalışmaları (`Case Studies`: *EHR Healthcare, Mountkirk Games, Helicopter Racing League, TerramEarth*) mimari kararların gerçek iş kısıtlarına bağlanmasını test eder.

<!-- uaos:gorsel -->
![Kubernetes](../../../assets/lessons/kubernetes.webp)

> **🔎 Kavram Odağı · Kubernetes** — Kubernetes (/ˌk(j)uːbərˈnɛtɪs, -ˈneɪtɪs, -ˈneɪtiːz, -ˈnɛtiːz/, genellikle K8s olarak yazılır) yazılım dağıtımını, ölçeklendirmeyi ve yönetimini otomatikleştirmek için açık kaynaklı bir yerleştirme düzenleme sistemidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kubernetes)
>
> *Görsel: Khtan66 · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kubernetes.png)*
<!-- /uaos:gorsel -->

---

## 2. GCP Temel Servis Eşleme ve Kaynak Mimarisi

| Katman / İhtiyaç | Yönetilen GCP Servisi | Tipik Kullanım / Seçim Gerekçesi |
| :--- | :--- | :--- |
| **Sunucusuz Konteyner** | **Cloud Run** | HTTP/olay tabanlı mikroservisler, sıfıra ölçeklenme (*scale-to-zero*), düşük operasyon yükü |
| **Kurumsal Orkestrasyon** | **GKE (Standard / Autopilot)** | Karmaşık mikroservis ağı, durum bilgili (*stateful*) yükler, ince ayarlı pod kontrolü |
| **İlişkisel SQL (Küresel)** | **Cloud Spanner** | Küresel ölçekte güçlü tutarlılık (*external consistency*), **%99,999** çoklu bölge SLA |
| **İlişkisel SQL (Bölgesel)** | **Cloud SQL / AlloyDB** | Standart PostgreSQL/MySQL uyumu; daha düşük maliyetli yüksek performans |
| **Analitik Veri Ambarı** | **BigQuery** | Sunucusuz petabayt ölçekli SQL analitiği, ayrık depolama–hesaplama mimarisi |
| **Mesajlaşma & Akış** | **Pub/Sub + Dataflow** | Küresel olay alımı ve Apache Beam tabanlı gerçek zamanlı/toplu veri işleme |

### GCP Kaynak Hiyerarşisi ve Küresel Trafik Akışı

```mermaid
flowchart TB
    ORG["Organization Node\n(Org Policies & IAM Roots)"] --> FLD["Folders\n(Prod / Staging / Compliance)"]
    FLD --> PRJ["Project\n(Billing, APIs, Quotas, VPC)"]
    PRJ --> GLB["Global External HTTPS Load Balancer\n(Anycast IP + Cloud Armor)"]
    GLB --> GKE["GKE Regional Cluster\n(Zone-a, Zone-b, Zone-c)"]
    GKE --> DATA["Cloud Spanner / Cloud SQL HA\n& Cloud Storage (Bucket)"]
    GKE -.->|"Workload Identity\n(JSON Key Yok!)"| IAM["IAM Service Account"]
```

---

## 3. Temel Yasalar: Erişilebilirlik, Hata Bütçesi ve Kubernetes Güvenilirliği

### 3.1 Seri–Paralel Erişilebilirlik Matematiği

Bağımsız paralel bileşenlerde (ör. 3 farklı bölgede aktif `GKE` düğüm havuzu) toplam erişilebilirlik:

$$A_{\text{paralel}} = 1 - \prod_{i=1}^{k} (1 - A_i)$$

Seri zincirde (ör. Yük Dengeleyici → Uygulama → Veritabanı) ise $A_{\text{seri}} = \prod A_i$ olur; dolayısıyla mimari tasarım en zayıf seri halkayı güçlendirmeye odaklanır.

### 3.2 SRE Hata Bütçesi (Error Budget) Denklemi

30 günlük (≈ $43.200$ dakika) bir pencerede hedeflenen SLO'ya göre izin verilen maksimum kesinti süresi:

$$\text{İzin Verilen Kesinti} = 43.200\text{ dk} \times (1 - SLO)$$

| SLO Hedefi | İzin Verilen Aylık Kesinti (30 gün) | İzin Verilen Yıllık Kesinti (365 gün) | Tipik Mimari Karşılığı |
| :---: | :---: | :---: | :--- |
| **%99,0 ("İki Dokuz")** | 7 sa 12 dk | 3 gün 15 sa 36 dk | Dahili araçlar, geliştirme ortamı |
| **%99,9 ("Üç Dokuz")** | 43,2 dk | 8 sa 45 dk | Tek bölgeli standart üretim uygulaması |
| **%99,95** | 21,6 dk | 4 sa 23 dk | Bölgesel yüksek erişilebilir (`Cloud SQL HA`, `GKE Regional`) |
| **%99,99 ("Dört Dokuz")** | 4,32 dk | 52,6 dk | Çoklu bölge aktif-aktif, kritik e-ticaret/finans |
| **%99,999 ("Beş Dokuz")** | 25,9 sn | 5,26 dk | Küresel **Cloud Spanner Multi-Region** + Anycast LB |

---

## 4. Adım Adım Çözümlü Uygulama: GKE / Cloud Run Mimari Seçimi ve Hata Bütçesi Hesabı

**Senaryo:** Bir sağlık teknolojisi girişimi, Avrupa ve Kuzey Amerika'dan gelen anlık API isteklerini karşılayacak ve hasta randevu kayıtlarında güçlü tutarlılık (*strong consistency*) ile **%99,99** aylık SLO hedefleyecek bir sistem kuracaktır.

**Adım 1 — İşlem Katmanı Kararı (GKE vs. Cloud Run):**
Uygulama durumsuz (*stateless*) HTTP konteynerlerinden oluşuyorsa **Cloud Run** operasyonel yükü ve boşta bekleme maliyetini en aza indirir. Özel Kubernetes operatörleri, gRPC mesh veya GPU zamanlama gerekiyorsa **GKE Autopilot (Regional)** seçilir.

**Adım 2 — Küresel Ağ ve Kimlik Doğrulama:**
- Tek bir **Global External HTTPS Load Balancer** (Anycast IP) kullanıcıları en yakın Google uç noktasına (*PoP*) yönlendirir; önüne **Cloud Armor** (WAF / DDoS) eklenir.
- Konteynerlerin `Cloud Storage` veya `BigQuery`'ye erişimi için **JSON Service Account Key indirilmez**; kısa ömürlü token kullanan **Workload Identity Federation** etkinleştirilir.

**Adım 3 — Aylık Hata Bütçesi ve Yayım Politikası:**
30 günlük pencerede **%99,99** SLO için toplam hata bütçesi:

$$B = 43.200 \times (1 - 0{,}9999) = 4{,}32\text{ dk} \approx 259\text{ saniye}$$

Eğer hatalı bir dağıtım nedeniyle bu ay **3,5 dakika** kesinti yaşandıysa bütçenin **%81'i tükenmiştir**; kalan bütçe yalnızca 49 saniye olduğu için ekip yeni özellik sürümlerini durdurur (*release freeze*) ve yalnızca güvenilirlik/geri alma (*rollback*) iyileştirmelerine odaklanır.

**Adım 4 — Veritabanı Seçimi:**
Her iki kıtada düşük gecikmeli güçlü ACID tutarlılığı istendiği için tek bölgeli `Cloud SQL` yerine çoklu bölge **Cloud Spanner** seçilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"VPC ağı GCP'de de her bölge için ayrı kurulmak zorundadır" yanılgısı:** AWS deneyimiyle gelen mühendisler sıkça bu hataya düşer. GCP'de **VPC küreseldir**; bölgesel olan alt ağlardır (*subnets*). Tek VPC'ye hem Frankfurt hem Iowa alt ağları eklenebilir.
2. **"Alt projedeki bir IAM politikasıyla üst klasörden gelen `Allow` iznini iptal edebilirim" hatası:** GCP IAM'de izinler aşağıya doğru **yalnızca birleşerek (additive union)** iner; üstte verilen geniş bir `Owner`/`Editor` yetkisi alt projede kaldırılamaz. Bu yüzden geniş yetkiler daima en dar düğüme (proje/kaynak) verilir.
3. **"Service Account için indirilen JSON anahtarı güvenli bir standarttır" yanılgısı:** Uzun ömürlü JSON anahtarları sızma riski taşır; üretim ortamında **Workload Identity** ve kısa ömürlü belirteçler (STS / impersonation) esastır.
4. **"Her proje mutlaka GKE üzerinde çalışmalıdır" hatası:** Küçük/orta ölçekli durumsuz servislerde GKE kontrol düzlemi, yükseltme ve düğüm ayarı gereksiz karmaşıklık yaratır; **Cloud Run** daha düşük toplam sahip olma maliyeti (TCO) sunar.

---

## 6. Öz Değerlendirme Soruları

1. GCP kaynak hiyerarşisinde bir kullanıcıya `Folder` düzeyinde `roles/storage.admin` yetkisi verildiğinde, aynı klasörün altındaki bir `Project` içinde bu yetkiyi engellemek mümkün müdür? Neden?
   - *İpucu:* IAM miras (*inheritance*) ve **Deny Policy / Organization Policy** mekanizmalarını ayırın.
2. Bir uygulama için **%99,9** ve **%99,99** aylık SLO hedefleri arasındaki izin verilen kesinti süresi farkı (30 günde) kaç dakikadır?
   - *İpucu:* `43,2 dk` ve `4,32 dk` değerlerini karşılaştırın.
3. **Cloud Spanner** ile **BigQuery** servislerini kullanım amaçları (OLTP vs. OLAP) ve gecikme/tutarlılık özellikleri açısından karşılaştırın.
   - *İpucu:* İşlemsel uygulama verisi vs. analitik veri ambarı ayrımını vurgulayın.
4. Neden üretim ortamındaki bir GKE podunun dış API'ye veya Cloud Storage'a bağlanırken JSON anahtar dosyası yerine **Workload Identity** kullanması önerilir?
   - *İpucu:* Anahtar sızıntısı, manuel rotasyon yükü ve en az ayrıcalık ilkesini açıklayın.
5. `Custom Mode VPC` ile `Auto Mode VPC` arasındaki temel fark nedir ve kurumsal üretimde neden daima `Custom Mode` tercih edilir?
   - *İpucu:* IP CIDR çakışması (VPN/Interconnect/Peering) kontrolü ve yalnızca ihtiyaç duyulan bölgelerde alt ağ açma disiplinini belirtin.

---

## Kaynakça

- **Google Cloud** (2024). *Google Cloud Architecture Framework & Official Documentation*.
- **Betsy Beyer, Chris Jones, Jennifer Petoff & Niall Richard Murphy** (2016). *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly Media.
- **Dan Sullivan** (2022). *Official Google Cloud Certified Professional Cloud Architect Study Guide* (2. baskı). Sybex.
- **Brendan Burns, Joe Beda, Kelsey Hightower & Lachlan Evenson** (2022). *Kubernetes: Up and Running* (3. baskı). O'Reilly Media.
- **Google Cloud** (2024). *IAM Overview, VPC Network Overview & Cloud Spanner Multi-Region Architecture*.
