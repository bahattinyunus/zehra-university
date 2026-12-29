[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Terraform/CDK ile Kod Olarak Altyapı, FinOps ve Kaos Mühendisliği

### *AWS Certified Architect · Kademe 03 Ders ve Uygulama Modülü*

> *“Tekrarlanamayan bir bulut altyapısı teknik borçtur; kaos altında test edilmemiş bir yüksek erişilebilirlik diyagramı ise yalnızca iyi niyettir.”* — **Kaos Mühendisliği İlkesi**

Kurumsal ölçekte bulut mimarlığı, konsol üzerinden birkaç sanal sunucu veya veritabanı açmaktan köklü biçimde farklıdır. Gerçek üretim ortamlarında mimar; onlarca hesabın güvenlik sınırlarını aynı anda yönetmek, tüm altyapıyı sürüm kontrolü altında tekrarlanabilir koda dönüştürmek, beklenmedik bölge (Region) veya erişilebilirlik alanı (AZ) kesintilerine karşı sistemi önceden kırılma noktalarında sınamak ve bulut faturasının ürün büyümesinden hızlı şişmesini engellemek zorundadır. Bu modül; **Kod Olarak Altyapı (IaC)**, **FinOps (Bulut Finansal Yönetimi)**, **Kaos Mühendisliği** ve **yüksek ölçekli olay güdümlü (EDA) sunucusuz mimarileri** tek bir ileri uzmanlık ve bitirme projesi çatısı altında birleştirir.

---

## 1. İleri Uzmanlaşma Odakları

Kurumsal bulut mimarisi dört tamamlayıcı sütun üzerine oturur. Bu sütunlardan yalnızca birine yatırım yapıldığında sistem kırılgan veya sürdürülemez hale gelir: Örneğin kusursuz bir IaC otomasyonu kötü maliyet tasarımıyla birleşirse bütçeyi tüketir; çok ucuz bir mimari ise kaos testinden geçmediği için ilk büyük kesintide hizmet dışı kalır.

| Uzmanlaşma Alanı | Problem Uzayı | Teknoloji Yığını | Beklenen Çıktı |
| :--- | :--- | :--- | :--- |
| **IaC & Multi-Account Governance** | AWS Organizations, Control Tower, SCP ve modüler altyapı | `Terraform / OpenTofu`, `AWS CDK` | Tekrarlanabilir çoklu ortam Landing Zone |
| **Kaos Mühendisliği & Dayanıklılık** | Üretim benzeri ortamda AZ çöküşü, gecikme ve paket kaybı enjeksiyonu | `AWS Fault Injection Service (FIS)`, `Gremlin` | Otomatik GameDay dayanıklılık raporu |
| **FinOps & Maliyet Mimarisi** | Savings Plans, Spot orkestrasyonu, S3 Intelligent-Tiering ve Graviton (ARM64) | `AWS Cost Explorer`, `Compute Optimizer`, `Karpenter` | %35+ maliyet düşüşlü optimizasyon planı |
| **Yüksek Ölçekli Serverless & EDA** | Step Functions orkestrasyonu, Idempotency ve EventBridge Pipes | `Lambda`, `Step Functions`, `DynamoDB` | Hata toleranslı Saga işlem akışı |

<!-- uaos:gorsel -->
![Yük dengeleme](../../../assets/lessons/load_balancing_computing.webp)

> **🔎 Kavram Odağı · Yük dengeleme** — Yük dengeleme; işi, iki ya da daha fazla bilgisayar, işlemci, sabit disk ya da diğer kaynaklar arasında paylaştırma teknolojisidir. Bu teknolojiyi kullanarak en iyi kaynak kullanımı, en yüksek işlem hacmi, en düşük cevap süresi sağlanabilir; oluşabilecek aşırı yüklemeden (overload) kurtulunabilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Y%C3%BCk_dengeleme)
>
> *Görsel: ^demon · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Elasticsearch_Cluster_August_2014.png)*
<!-- /uaos:gorsel -->

---

## 2. Kod Olarak Altyapı (IaC) ve Politika Denetimi

Modern AWS mimarisinde her ortam (`dev`, `staging`, `prod`) tek bir bildirimsel (declarative) şablondan türetilir. `Terraform / OpenTofu` veya `AWS CDK` kullanıldığında altyapı değişikliği bir uygulama kodu değişikliği gibi Pull Request incelemesinden geçer, otomatik güvenlik taramasına girer ve izlenebilir biçimde dağıtılır.

Durum dosyası (state) yönetimi kritik bir mimari karardır. Uzak durum backend'i olarak şifreli ve sürümlendirmeli bir `S3` kovası ile eşzamanlı çakışmayı önleyen bir `DynamoDB` kilit tablosu (veya Terraform/OpenTofu native lock) zorunludur. Çok hesaplı bir organizasyonda **Landing Zone** yapısı, güvenlik kayıtlarını merkezi bir *Log Archive* hesabında toplar, kimlik yönetimini *IAM Identity Center* ile merkezîleştirir ve *Service Control Policies (SCP)* aracılığıyla kök hesap erişimi, şifresiz S3 kovası oluşturma veya yetkisiz bölgelere kaynak açma gibi tehlikeli eylemleri en üst seviyede engeller.

Politika-as-Code katmanında `Checkov`, `tfsec` ve `OPA (Open Policy Agent)` araçları CI/CD hattına yerleştirilerek güvenlik açıkları daha bulut ortamına uygulanmadan (“shift-left”) yakalanır. Örneğin bir geliştirici `iam:Action = "*"` veya genel erişime açık güvenlik grubu (`0.0.0.0/0` → `22`) tanımlarsa derleme hattı doğrudan başarısız olur.

### Açık Kaynak ve Bulut Araç Yığını
- **IaC & Politika-as-Code:** `Terraform / OpenTofu`, `AWS CDK (Python/TypeScript)`, `Checkov`, `tfsec`, `OPA`
- **Gözlemlenebilirlik:** `CloudWatch`, `AWS X-Ray`, `OpenTelemetry`, `Prometheus + Grafana`
- **Yerel Emülasyon:** `LocalStack` (Offline S3, SQS, DynamoDB, Lambda geliştirme testi)

---

## 3. Dayanıklılık Matematiği, Kaos Mühendisliği ve FinOps Çerçevesi

Bir bulut sisteminin erişilebilirliği, bağımlılık zincirinin topolojisine bağlıdır. Seri bağlı $n$ bileşenin her birinin erişilebilirliği $A_i$ ise sistemin toplam erişilebilirliği çarpımsaldır:

$$A_{\text{seri}} = \prod_{i=1}^{n} A_i$$

Örneğin üç kritik servisin her biri $\%99.9$ erişilebilirliğe sahipse seri mimaride toplam erişilebilirlik yalnızca $0.999^3 \approx \%99.70$ olur (yılda yaklaşık 26 saat kesinti). Buna karşılık aynı işlevi birbirinden bağımsız iki bölgede paralel (Active-Active) çalıştırdığımızda paralel erişilebilirlik:

$$A_{\text{paralel}} = 1 - \prod_{j=1}^{m} (1 - A_j)$$

formülüyle sıçrar. Her biri $\%99.9$ erişilebilir iki bağımsız bölgenin teorik paralel erişilebilirliği $1 - (0.001)^2 = \%99.9999$ düzeyine yaklaşır; pratikte ise DNS geçişi (`Route 53`), küresel veri tutarlılığı ve ortak yapılandırma hataları (correlated failures) gerçek tavanı belirler. İşte **Kaos Mühendisliği** bu gizli ortak bağımlılıkları üretimde müşteri fark etmeden önce ortaya çıkarmak için kontrollü deneyler yürütür: (1) *kararlı durum hipotezi* tanımlanır (ör. p99 gecikmesi $< 200\text{ ms}$, hata oranı $< \%0.5$), (2) *arıza enjekte edilir* (bir AZ'deki ağ erişiminin kesilmesi veya DynamoDB gecikmesinin artırılması), (3) *patlama yarıçapı (blast radius)* sınırlandırılır ve (4) otomatik geri alma (*stop condition*) ile gözlemlenen davranış hipotezle karşılaştırılır.

**FinOps** tarafında ise temel metrik ham aylık fatura değil, **birim maliyettir (Unit Economics)**:

$$\text{Birim Maliyet} = \frac{\text{Toplam Aylık Bulut Harcaması}}{\text{İşlenen Başarılı İşlem veya Aktif Müşteri Sayısı}}$$

Graviton (ARM64) işlemcilere geçiş, gereksiz `NAT Gateway` veri işleme ücretlerini `VPC Endpoint` (Gateway/Interface) ile ortadan kaldırma, `S3 Intelligent-Tiering` ile soğuk veriyi otomatik ucuz katmana taşıma ve kararlı taban yükü `Compute Savings Plans` ile kapatırken dalgalı yükü `Spot Instance` + `Karpenter` ile karşılama en yüksek getirili kaldıraçlardır.

---

## 4. Bitirme Projesi: Multi-Region Active-Active Sunucusuz API ve Kaos Test Hattı

Öğrenci; tamamen kod olarak tanımlanmış (`Terraform` veya `AWS CDK`), iki bölge arasında çalışan, idempotent ve otomatik arıza enjeksiyonuyla sınanmış bir mimari kurar:

```mermaid
flowchart LR
    IAC["Terraform / AWS CDK\n(Checkov Güvenlik Taraması)"] --> DEPLOY["Multi-Region Stack\n(API GW + Lambda + DynamoDB Global)"]
    DEPLOY --> OBS["OpenTelemetry + CloudWatch\n(SLI/SLO Alarmları)"]
    DEPLOY --> FIS["AWS Fault Injection Service\n(Bölge/AZ Arıza Simülasyonu)"]
    FIS --> VERIFY["Otomatik RPO/RTO Doğrulama\n(Failover < 30s & 0 Veri Kaybı)"]
```

### Adım Adım Çözümlü Mimari Vaka: Maliyet ve Dayanıklılık Optimizasyonu
**Senaryo:** Günde 40 milyon API çağrısı alan tek bölgeli (single-region) bir e-ticaret sipariş servisi, `x86` tabanlı sürekli çalışan kapsayıcılar ve yüksek hacimli `NAT Gateway` trafiği nedeniyle ayda \$18.400 harcamaktadır. Geçen çeyrekteki bir AZ arızasında 47 dakika kesinti yaşanmış ve yinelenen istemci istekleri nedeniyle 114 mükerrer sipariş oluşmuştur.

**Adım 1 — Idempotency Katmanı:** İstemcinin gönderdiği `Idempotency-Key` başlığı `DynamoDB` üzerinde koşullu yazma (`ConditionExpression: attribute_not_exists(pk)`) ile denetlenir. İlk istek tamamlanana kadar kayıt `IN_PROGRESS` durumunda tutulur; ağ kopması sonucu aynı anahtar tekrar gelirse yeni sipariş oluşturulmadan ilk yanıt döndürülür. Böylece mükerrer sipariş oranı sıfıra iner.

**Adım 2 — Çok Bölgeli Aktif-Aktif Geçiş ve RTO Doğrulaması:** `Route 53` sağlık kontrollü yönlendirmesi (gecikme tabanlı routing + health check) ile `eu-central-1` ve `eu-west-1` bölgeleri aynı anda aktif edilir. Veri katmanı `DynamoDB Global Tables` ile çift yönlü replike edilir. `AWS FIS` ile birincil bölgedeki Lambda uç noktası kasıtlı olarak hata döndürür hale getirildiğinde, 20–30 saniye içinde DNS sağlık kontrolü trafiği sağlıklı bölgeye kaydırır ve hedef $\text{RTO} < 30\text{ s}$ doğrulanır.

**Adım 3 — FinOps Tasarruf Hesabı:** S3 ve DynamoDB trafiği özel `VPC Gateway Endpoint`'lere yönlendirildiğinde aylık \$3.200 tutarındaki NAT Gateway işleme faturası sıfırlanır. Kalan işlem yükünün Graviton3 (ARM64) `Lambda` ve uygun `Savings Plans` profiline taşınmasıyla işlem maliyeti yaklaşık %34 düşer (yaklaşık \$4.100 tasarruf). Toplam aylık fatura \$18.400'dan yaklaşık \$11.100'a inerek **%39.7 maliyet düşüşü** sağlanırken, erişilebilirlik hedefi `%99.9`’dan `%99.99+` seviyesine yükselir.

### Değerlendirme Rubriği
1. **Güvenlik Taraması:** `Checkov` / `tfsec` taramasında sıfır kritik bulgu (KMS şifreleme açık, S3 Public Access Block etkin, wildcard `*` IAM politikası yok).
2. **Idempotency & Saga:** Yinelenen API çağrılarında DynamoDB koşullu yazma (*ConditionExpression*) ile çift kayıt oluşmamalıdır.
3. **Maliyet Farkındalığı:** Graviton2/3 ARM64 kullanımı ve gereksiz NAT Gateway trafiğinin endpoint'lerle elimine edilmesi.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Multi-Region Active-Active Her Uygulama İçin Zorunludur” Yanılgısı:** Çift bölgeli aktif-aktif veritabanı replikasyonu yazma çakışmaları (conflict resolution), ağ çıkış ücretleri (cross-region data transfer) ve işletim karmaşıklığı doğurur. Birçok iş yükü için *Warm Standby* veya *Pilot Light* mimarisi çok daha rasyonel bir maliyet-dayanıklılık dengesi sunar.
2. **“Terraform Kodu Yazınca Ortamlar Otomatik Güvenlidir” İnanışı:** IaC yalnızca yanlış yapılandırmaları daha hızlı ve tutarlı biçimde çoğaltabilir. Otomatik politika doğrulaması (`Checkov`/`OPA`) ve en az ayrıcalık ilkesi uygulanmadan IaC güvenlik garantisi vermez.
3. **“Sunucusuz (Serverless) Mimaride FinOps Gerekmez” Düşüncesi:** Kontrolsüz sonsuz `Lambda` tetikleme döngüleri (S3 → Lambda → S3), yanlış bellek ayarı veya verimsiz `DynamoDB` tarama sorguları (`Scan`), klasik sanal sunuculardan daha hızlı fatura patlamasına yol açabilir.
4. **“Kaos Mühendisliği Üretimde Rastgele Sunucu Kapatmaktır” Yanılgısı:** Disiplinli kaos mühendisliği asla rastgele yıkım değildir; açık hipotez, sınırlandırılmış etki alanı, tam gözlemlenebilirlik ve anlık durdurma mekanizmalarıyla yürütülen bilimsel deneydir.

---

## 6. Öz Değerlendirme Soruları

1. Üç servisin seri bağlı olduğu bir API yolunda her bir servis `%99.95` erişilebilirliğe sahipse, toplam seri erişilebilirliği hesaplayınız ve bu sonucun yıllık izin verilen kesinti süresine (dakika olarak) karşılığını yorumlayınız.
   *İpucu: $0.9995^3$ değerini hesaplayıp $1 - A$ oranını $525.600$ dakika ile çarpın.*
2. İki bölgeli bir `DynamoDB Global Tables` tasarımında “son yazan kazanır” (last-writer-wins) çakışma çözümü hangi iş senaryolarında kabul edilemez veri kaybına yol açar?
   *İpucu: Bakiye düşme, stok rezervasyonu ve finansal defter (ledger) işlemlerini düşünün.*
3. `NAT Gateway` veri işleme maliyetlerinin hızla yükseldiği bir VPC mimarisinde hangi iki AWS endpoint türü maliyeti ve gecikmeyi sıfıra yakın düzeye indirir?
   *İpucu: S3 ve DynamoDB için ücretsiz olan Gateway Endpoint yapısını diğer servislerden ayırın.*
4. Bir `Step Functions` Saga akışında ödeme alındıktan sonra kargo rezervasyonu başarısız olursa, sistemin tutarlılığını korumak için hangi tasarım kalıbı uygulanmalıdır?
   *İpucu: Telafi edici işlemler (compensating transactions) mantığını açıklayın.*
5. `Checkov` veya `OPA` denetiminin CI/CD hattında neden “dağıtımdan sonra tarama” yaklaşımına göre çok daha üstün olduğunu iki mimari gerekçeyle açıklayınız.
   *İpucu: Patlama yarıçapının önlenmesi ve teknik borcun birikmeden engellenmesi üzerine odaklanın.*

---

## Kaynakça

- Amazon Web Services (2024). *AWS Well-Architected Framework* (Reliability, Security, Cost Optimization Pillars). AWS Documentation.
- Beyer, B., Jones, C., Petoff, J. & Murphy, N. R. (2016). *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly Media.
- Brikman, Y. (2022). *Terraform: Up & Running* (3. baskı). O'Reilly Media.
- Rosenthal, C. & Jones, N. (2020). *Chaos Engineering: System Resiliency in Practice*. O'Reilly Media.
- Storment, J. R. & Fuller, M. (2023). *Cloud FinOps* (2. baskı). O'Reilly Media.
