[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔐 VPC Ağ Mimarisi, IAM Güvenlik Aksiyomları ve Dağıtık Güvenilirlik

### *AWS Certified Architect · Kademe 01 Ders ve Uygulama Modülü*

> *“Bulutta güvenlik, çevre duvarı örmekle değil; her kimliğin, her paketin ve her API çağrısının en az ayrıcalıkla doğrulanmasıyla kurulur.”* — **AWS Zero-Trust İlkesi**

---

## 🎯 Modülün Amacı

Kademe 01; **AWS Certified Solutions Architect (SAA-C03 / SAP-C02)** sınavlarının ve gerçek üretim mimarilerinin temel taşlarını aksiyomatik biçimde kurar: `VPC` ağ topolojisi (CIDR, alt ağlar, yönlendirme tabloları, Security Group vs. NACL, VPC Endpoint), **IAM politika değerlendirme cebiri**, **Paylaşılan Sorumluluk Modeli** ve çoklu Erişilebilirlik Alanı (Multi-AZ) yüksek erişilebilirlik matematiği bu dersin çekirdeğini oluşturur.

AWS Well-Architected Framework'ün altı sütunu (*Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability*) bir mimari sorusunu çözerken hangi ödünleşimin (*trade-off*) tercih edileceğini belirler. Sertifikasyon başarısı servis isimlerini ezberlemekten değil, bu aksiyomları kısıtlar altında birleştirebilmekten doğar.

<!-- uaos:gorsel -->
![Amazon Web Services](../../../assets/lessons/amazon_web_services.webp)

> **🔎 Kavram Odağı · Amazon Web Services** — Amazon Web Services (AWS), Amazon'un isteğe bağlı bulut bilişim platformları ve uygulama programlama arayüzleri sağlayan bir yan kuruluşudur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Amazon_Web_Services)
>
> *Görsel: Amazon.com, Inc. and Koto · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Amazon_Web_Services_2025.svg)*
<!-- /uaos:gorsel -->

---

## ⚖️ Bulut Mimarisi Aksiyomları

### 1. IAM Politika Değerlendirme Mantığı (En Az Ayrıcalık Cebiri)

Bir AWS API isteğinin (ör. `s3:GetObject`) izin kararı deterministik bir sıralamadan geçer. Varsayılan karar daima **örtük red (*implicit deny*)** durumundadır:

$$\text{İzin} = \left(\bigvee_{p \in \text{Allow}} p\right) \;\land\; \neg \left(\bigvee_{d \in \text{Deny}} d\right) \;\land\; \text{SCP}_{\text{Org}} \;\land\; \text{PermissionBoundary}$$

Herhangi bir katmanda (kimlik politikası, kaynak politikası, SCP, oturum politikası veya *Permission Boundary*) tek bir **açık `Deny` (explicit deny)** bulunması, diğer tüm `Allow` ifadelerini mutlak olarak geçersiz kılar. Hesaplar arası erişimde (*cross-account*) ise hem çağıran rolün kimlik politikasında hem hedef kaynağın (ör. S3 bucket / KMS anahtarı) kaynak politikasında `Allow` bulunmalıdır.

### 2. Durum Bilgili (Stateful) vs. Durumsuz (Stateless) Ağ Güvenliği

| Özellik | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Uygulama Katmanı** | Sanal ağ arayüzü (`ENI` / EC2 / RDS / ALB) | Alt ağ (`Subnet`) sınırı |
| **Durum Takibi** | **Durum bilgili (*Stateful*):** İzin verilen gelen trafiğin dönüşü otomatik geçer | **Durumsuz (*Stateless*):** Gelen ve giden kurallar (ephemeral portlar `1024–65535` dâhil) ayrı yazılır |
| **Kural Türleri** | Yalnızca `Allow` kuralı tanımlanır | Hem `Allow` hem açık `Deny` (belirli IP engelleme) tanımlanır |
| **Değerlendirme Sırası** | Tüm kurallar birlikte değerlendirilir | En düşük kural numarasından başlanarak ilk eşleşen uygulanır |
| **Varsayılan Davranış** | Inbound kapalı, Outbound tümüne açık | Varsayılan NACL tümüne açık; özel NACL tümüne kapalı (`*` Deny) |

### 3. Çoklu AZ Güvenli 3-Katmanlı VPC Referans Topolojisi

```mermaid
flowchart TB
    INET["İnternet / Edge\n(Route 53 + CloudFront + WAF)"] --> IGW["Internet Gateway"]
    IGW --> PUB["Public Subnets (AZ-a & AZ-b)\nALB + NAT Gateway"]
    PUB --> APP["Private App Subnets (AZ-a & AZ-b)\nECS Fargate / EC2 ASG"]
    APP --> DB["Isolated Data Subnets (AZ-a & AZ-b)\nAmazon Aurora Multi-AZ / ElastiCache"]
    APP -.->|"VPC Gateway / Interface Endpoint\n(İnternete Çıkmadan)"| S3["Amazon S3 & KMS & Secrets Manager"]
```

### 4. Bileşik Erişilebilirlik (SLA) Matematiği

AWS üzerinde çok katmanlı bir web uygulamasının seri ve paralel erişilebilirliği şu formüllerle kestirilir:

$$A_{\text{seri}} = \prod_{i=1}^{n} A_i, \qquad A_{\text{paralel}} = 1 - \prod_{i=1}^{k} (1 - A_i)$$

Örneğin tek bir EC2 örneğinin SLA'sı %99,5 ($0{,}995$) ise iki farklı AZ'de aktif-aktif çalışan iki örneğin birlikte erişilebilirliği $1 - (0{,}005)^2 = 0{,}999975$ (**%99,9975**) olur. Ancak bu iki örnek tek bir AZ içindeki tek bir veritabanına bağımlıysa toplam sistem o tekil hata noktasının (*Single Point of Failure — SPOF*) SLA'sıyla sınırlanır.

---

## 🔬 Çözümlü Mimari Uygulama: CIDR Alt Ağ Planlama, Maliyet ve SLA Hesabı

**Senaryo:** Kurumsal bir e-ticaret uygulaması için `eu-central-1` (Frankfurt) bölgesinde `10.20.0.0/16` ($65.536$ IP) bloğuna sahip bir VPC açılmıştır. Uygulama 3 Erişilebilirlik Alanında (`a/b/c`) *Public*, *Private-App* ve *Isolated-Data* katmanlarına ayrılacaktır.

**Adım 1 — Alt Ağ Tasarımı ve Rezerve IP Kuralı:**
AWS her alt ağda **5 IP adresini rezerve eder**: `.0` (ağ adresi), `.1` (VPC yönlendiricisi), `.2` (Amazon DNS), `.3` (gelecek kullanım) ve son adres `.255` (yayın). Dolayısıyla her `/24` alt ağda $2^8 - 5 = 251$ kullanılabilir IP vardır.
- **Public (AZ a/b/c):** `10.20.0.0/24`, `10.20.1.0/24`, `10.20.2.0/24` (ALB, NAT Gateway)
- **Private App (AZ a/b/c):** `10.20.10.0/24`, `10.20.11.0/24`, `10.20.12.0/24` (ECS Fargate / EC2 ASG)
- **Isolated Data (AZ a/b/c):** `10.20.20.0/24`, `10.20.21.0/24`, `10.20.22.0/24` (Aurora PostgreSQL Multi-AZ, ElastiCache)

Büyük `/16` bloğun kalan kısmı gelecekteki EKS pod IP genişlemeleri (`VPC CNI`) ve alt ağ büyütme ihtiyaçları için boş bırakılır.

**Adım 2 — NAT Gateway Maliyet ve Güvenlik İyileştirmesi:**
Private App katmanındaki mikroservisler her gün **10 TB** veriyi Amazon S3'ten okuyorsa ve bu trafik NAT Gateway üzerinden geçerse (Frankfurt'ta tipik veri işleme ücreti ≈ \$0,052/GB):

$$\text{Aylık (30 gün) gereksiz NAT işleme maliyeti} \approx 30 \times 10.240\text{ GB} \times \$0{,}052 \approx \$15.974$$

Çözüm: VPC yönlendirme tablosuna ücretsiz **Gateway VPC Endpoint (S3 & DynamoDB)** eklenir. Trafik AWS özel omurgasından çıkmadan doğrudan S3'e ulaşır; **\$15.974/ay tasarruf** sağlanır ve S3 bucket politikasına `aws:SourceVpce` koşulu eklenerek güvenlik katılaştırılır.

**Adım 3 — Uçtan Uca SLA Hesabı:**
ALB (%99,99), 2 AZ'de çalışan uygulama kümesi (%99,9975) ve Aurora Multi-AZ (%99,99) seri zincirinde:

$$A_{\text{toplam}} = 0{,}9999 \times 0{,}999975 \times 0{,}9999 \approx 0{,}999775 \quad (\%99{,}9775 \implies \text{yılda } \approx 1{,}97\text{ saat})$$

---

## 🧭 Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"Security Group'a `Deny` kuralı ekleyerek kötü amaçlı bir IP'yi engelleyebilirim" yanılgısı:** Security Group yalnızca `Allow` kuralı destekler; belirli bir IP veya CIDR bloğunu acilen engellemek için **NACL** veya uygulama katmanında **AWS WAF** kullanılır.
2. **"NAT Gateway tüm AZ'ler için tek bir tane kurulsa yeterlidir" hatası:** Tek AZ'de kurulu NAT Gateway maliyet tasarrufu sağlar ancak o AZ çökerse diğer AZ'lerdeki özel alt ağlar dışarı çıkamaz (SPOF) ve AZ'ler arası veri transfer ücreti (*cross-AZ transfer*) oluşur. Üretimde her AZ'ye kendi NAT Gateway'i kurulur.
3. **"Kısa bir IAM `Allow` politikası her zaman erişim sağlar" yanılgısı:** Organizasyon düzeyindeki **SCP (Service Control Policy)** veya rol üzerindeki **Permission Boundary** izin vermiyorsa ya da kaynak politikasında açık `Deny` varsa istek reddedilir.
4. **"S3 ve RDS şifrelemesini AWS otomatik olarak yönettiği için verim tamamen bana kapalıdır" hatası:** Paylaşılan Sorumluluk Modeli'nde AWS "bulutun güvenliğinden" (*security OF the cloud*), müşteri ise IAM anahtar rotasyonu, şifreleme seçimi, bucket erişim politikaları ve işletim sistemi yamalarından (*security IN the cloud*) sorumludur.

---

## ✅ Öz Değerlendirme Soruları

1. Bir IAM kullanıcısının hem `AdministratorAccess` politikasına hem de `s3:DeleteBucket` için açık `Deny` içeren bir politikaya sahip olması durumunda sonuç ne olur?
   - *İpucu:* IAM değerlendirme cebirindeki açık `Deny` önceliğini belirtin.
2. Özel alt ağdaki (`Private Subnet`) bir EC2 örneğinin **Amazon S3** ve **AWS Secrets Manager** servislerine internete çıkmadan erişmesi için sırasıyla hangi VPC Endpoint türleri seçilmelidir?
   - *İpucu:* Yalnızca S3 ve DynamoDB için *Gateway Endpoint*; diğer AWS servisleri için *PrivateLink / Interface Endpoint* ayrımını hatırlayın.
3. Bir `/26` alt ağında toplam kaç IP adresi bulunur ve AWS bu alt ağda kaç IP'yi kullanılabilir bırakır?
   - *İpucu:* $2^{32-26} = 64$ toplam IP'den rezerve edilen 5 IP'yi çıkarın.
4. Security Group'ta yalnızca `443` portu inbound açıkken, dış istemciye dönen yanıt paketleri için neden ayrıca outbound `1024–65535` açılması gerekmez; ancak NACL'de neden gerekir?
   - *İpucu:* *Stateful* (durum bilgili) ve *Stateless* (durumsuz) paket inceleme farkını açıklayın.
5. Tek bölgede (*Single-Region*) Multi-AZ mimari hangi felaket senaryolarına karşı korur, hangilerine karşı korumaz?
   - *İpucu:* Veri merkezi/enerji/ağ arızası ile bölgesel afet veya yanlışlıkla küresel IAM/veri silme arasındaki farkı değerlendirin.

---

## Kaynakça

- **AWS** (2024). *AWS Well-Architected Framework & Amazon VPC User Guide*. Amazon Web Services Documentation.
- **AWS** (2024). *IAM Policy Evaluation Logic & Security Best Practices Whitepaper*.
- **Amazon Builders' Library** (2020). *Avoiding Fallback in Distributed Systems* & *Static Stability Using Availability Zones*.
- **Adrian Cantrill & Ben Piper** (2023). *AWS Certified Solutions Architect Study Guide (SAA-C03)*. Sybex.
- **Martin Kleppmann** (2017). *Designing Data-Intensive Applications*. O'Reilly Media.
