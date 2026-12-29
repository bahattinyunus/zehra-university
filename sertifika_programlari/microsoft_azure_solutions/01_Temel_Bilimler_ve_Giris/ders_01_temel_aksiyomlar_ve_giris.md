[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Microsoft Azure Solutions: Temel Aksiyomlar ve Kuramsal Giriş
### *Microsoft Azure Solutions · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Microsoft Azure Administrator (AZ-104)** ve **Azure Solutions Architect Expert (AZ-305)** sertifikasyonlarının temel aksiyomlarını tanıtır. Azure'un yönetim ve yönetişim hiyerarşisi (**Management Groups → Subscriptions → Resource Groups → Resources**), **Microsoft Entra ID** tabanlı kimlik ve **RBAC** değerlendirme modeli, **VNet** ağ güvenliği (**NSG, ASG, Private Endpoint**), depolama yedeklilik katmanları (**LRS/ZRS/GRS/GZRS**) ve yüksek erişilebilirlik/SLA matematiği bu dersin çekirdeğini oluşturur.

Azure mimarisi **Microsoft Azure Well-Architected Framework**'ün beş sütunu üzerinde değerlendirilir: *Reliability, Security, Cost Optimization, Operational Excellence* ve *Performance Efficiency*. Sınavlarda ve gerçek kurumsal projelerde doğru cevap, en fazla özellik barındıran servis değil; kimlik, maliyet, ağ izolasyonu ve SLA kısıtlarını en sade mimaride karşılayan çözümdür.

---

## 1. Epistemik Çekirdek İlkeler

- **Dört Katmanlı Yönetim Hiyerarşisi ve Kalıtım:** Azure'da **RBAC rolleri** ve **Azure Policy** tanımları `Management Group → Subscription → Resource Group → Resource` yönünde aşağı doğru miras alınır. Ayrıca **Resource Locks** (*CanNotDelete / ReadOnly*) en güçlü RBAC `Owner` rolüne sahip kişinin bile yanlışlıkla silme yapmasını engeller!
- **RBAC ile Azure Policy Ayrımı:** **RBAC** *"Kim hangi kaynağa hangi eylemi yapabilir?"* sorusunu (kullanıcı/uygulama yetkisi) yanıtlarken; **Azure Policy** *"Bir kaynak hangi kurallara uymak zorundadır?"* (ör. yalnızca `westeurope` bölgesinde VM açılabilir, etiket zorunludur) sorusunu denetler.
- **Kimlik Tabanlı Çevre (Microsoft Entra ID):** Geleneksel ağ duvarlarının yerini kimlik doğrulama, **Koşullu Erişim (*Conditional Access*)**, MFA, **PIM (*Privileged Identity Management*)** ve uygulamalar için **Managed Identity** alır.
- **Erişilebilirlik Alanları (Availability Zones) vs. Hata/Güncelleme Alanları:** Azure'da **Availability Sets** tek veri merkezi içinde raf/güç arızasına (FD/UD) karşı korurken; **Availability Zones** aynı bölge içinde bağımsız güç, soğutma ve ağa sahip fiziksel veri merkezleri arasında koruma sağlar.

<!-- uaos:gorsel -->
![Sanallaştırma](../../../assets/lessons/virtualization.webp)

> **🔎 Kavram Odağı · Sanallaştırma** — Sanallaştırma (İngilizce: Virtualization) bilgisayar kaynaklarının (İngilizce: resource) kullanıcılardan soyutlanması işlemine verilen isimdir. Bunu yapmak için kullanılan metodlar bilgisayar kaynaklarının paylaştırılmasını veya birleştirilmesini sağlar. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sanalla%C5%9Ft%C4%B1rma_%28bili%C5%9Fim%29)
>
> *Görsel: Software: The OpenIndiana Project, KDE developers, MATE developers,… · CDDL · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:QEMU_6.2_screenshot.png)*
<!-- /uaos:gorsel -->

---

## 2. Azure Depolama Yedekliliği ve Ağ Güvenlik Karşılaştırması

### 2.1 Azure Storage Yedeklilik Seçenekleri

| Yedeklilik | Kopya Sayısı ve Konumu | Koruduğu Arıza Türü | Yaklaşık Dayanıklılık (Durability) |
| :--- | :--- | :--- | :---: |
| **LRS** (*Locally Redundant*) | 3 kopya — tek veri merkezi | Disk ve sunucu rafı arızası | **11 dokuz** (`%99,999999999`) |
| **ZRS** (*Zone-Redundant*) | 3 kopya — 3 ayrı Availability Zone | Tüm veri merkezi / bina arızası | **12 dokuz** |
| **GRS** (*Geo-Redundant*) | 3 kopya birincil + 3 kopya eşleştirilmiş bölge (*paired region*) | Bölgesel afet (asenkron çoğaltma) | **16 dokuz** |
| **GZRS / RA-GZRS** | Birincilde ZRS (3 AZ) + ikincilde LRS (3 kopya) | Hem bina hem bölge felaketi (+ RA'da ikincilden okuma) | **16 dokuz** |

### 2.2 Hizmet Uç Noktası (*Service Endpoint*) vs. Özel Uç Nokta (*Private Endpoint*)

- **Service Endpoint:** Trafiği Azure omurgasında tutar ancak hedef servis (ör. Azure Storage / SQL) **genel (public) IP adresini** kullanmaya devam eder; kurum içi VPN üzerinden doğrudan erişilemez.
- **Private Endpoint (Azure Private Link):** İlgili PaaS servisine VNet alt ağınızdan **özel bir IP adresi** atar; genel ağ erişimi tamamen kapatılabilir ve şirket içi ağdan ExpressRoute/VPN ile özel olarak erişilebilir.

### Azure Yönetim ve Güvenlik Mimarisi

```mermaid
flowchart TB
    TEN["Microsoft Entra ID Tenant\n(Conditional Access, MFA, PIM)"] --> MG["Management Group\n(Azure Policy & Guardrails)"]
    MG --> SUB["Subscription\n(Faturalama, Kota, RBAC Sınırı)"]
    SUB --> RG["Resource Group\n(Yaşam Döngüsü & Resource Lock)"]
    RG --> VNET["Azure VNet\n(NSG + ASG + Azure Firewall)"]
    VNET --> APP["App Service / AKS / VMSS\n(Managed Identity)"]
    APP -.->|"Private Endpoint\n(Public Access Kapalı)"| PAAS["Azure SQL / Storage (ZRS/GZRS)\n& Key Vault"]
```

---

## 3. Temel Yasalar: Bileşik SLA Matematiği

Azure'da paralel bağımsız bileşenlerin erişilebilirliği $A_{\text{paralel}} = 1 - \prod (1 - A_i)$ ile, seri bağımlı bileşenlerin erişilebilirliği ise $A_{\text{seri}} = \prod A_i$ ile hesaplanır.

| Azure Kaynağı / Konfigürasyonu | Tipik Resmi SLA |
| :--- | :---: |
| **Tekil Azure VM (Premium SSD / Ultra Disk)** | **%99,9** |
| **Availability Set (2+ VM)** | **%99,95** |
| **Availability Zones (2+ VM farklı AZ'lerde)** | **%99,99** |
| **Azure SQL Database (Zone-Redundant / Business Critical)** | **%99,995** |
| **Azure App Service / Application Gateway** | **%99,95** |

---

## 4. Adım Adım Çözümlü Mimari Uygulama: Bileşik SLA ve Ağ Segmentasyonu Hesabı

**Senaryo:** Kurumsal bir fatura platformu Azure `westeurope` bölgesinde şu üç seri katmandan oluşmaktadır:
1. Ön yüz: **Azure Application Gateway (WAF v2)** — SLA `%99,95`
2. Uygulama katmanı: **Availability Zones** içinde çalışan 2 adet Linux VM (Premium SSD) — SLA `%99,99`
3. Veritabanı katmanı: **Azure SQL Database (Standard, tek bölge)** — SLA `%99,99`

**Adım 1 — Bileşik SLA Hesabı (Seri Zincir):**

$$A_{\text{bileşik}} = 0{,}9995 \times 0{,}9999 \times 0{,}9999 \approx 0{,}999300 \quad (\%99{,}93)$$

30 günlük bir ayda (`43.200 dk`) izin verilen ortalama toplam kesinti:

$$43.200 \times (1 - 0{,}9993) = 30{,}24\text{ dakika/ay}$$

**Adım 2 — İş Birimi %99,99 İstediğinde Darboğaz Teşhisi:**
Toplam SLA'yı %99,93'e çeken en zayıf halka tekil **Application Gateway (%99,95)** katmanıdır (tek başına `0,05%` hata payı yer!). Ayrıca iki VM'i tek bölgeye koymak yerine küresel aktif-aktif **Azure Front Door (%99,99)** + iki bölgede (`westeurope` ve `northeurope`) **App Service / AKS** + **SQL Auto-Failover Group** mimarisine geçilirse her iki bölgenin paralel erişilebilirliği:

$$A_{\text{bölgesel çift}} = 1 - (1 - 0{,}9993)^2 = 1 - 4{,}9 \times 10^{-7} \approx 0{,}9999995$$

Bu yapı, ön katmandaki `Azure Front Door` (%99,99) SLA'sı ile birleştirildiğinde uçtan uca hedefi (**%99,99 ≈ 4,32 dk/ay**) rahatlıkla karşılar.

**Adım 3 — Ağ ve Kimlik Sertleştirme:**
- Uygulama katmanı `Key Vault`'taki bağlantı dizelerini **Managed Identity** ile alır (kod içinde şifre/secret tutulmaz).
- `Azure SQL` üzerinde genel erişim kapatılır ve `Private Endpoint` ile yalnızca uygulama alt ağının erişimine izin verilir.
- Üretim `Resource Group`'una `CanNotDelete` kilidi konur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"Azure `Owner` rolüm varsa kilitli bir kaynağı silebilirim" yanılgısı:** `CanNotDelete` *Resource Lock*, `Owner` yetkisini bile durdurur; kaynağın silinebilmesi için önce kilidin kaldırılması (`Microsoft.Authorization/locks/delete`) gerekir.
2. **"Azure RBAC ile bölge kısıtlaması (yalnızca AB içinde VM açılsın) yapılabilir" hatası:** RBAC eylem ve kaynak kapsamını denetler; yapılandırma ve coğrafi kısıtlar **Azure Policy** ile uygulanır.
3. **"Bölge yedekli (`ZRS`) depolama bölgesel afetten korur" yanılgısı:** `ZRS` aynı bölge içindeki 3 veri merkezini (AZ) kapsar; tüm bölgeyi etkileyen büyük bir afet senaryosunda **GRS / GZRS** gerekir.
4. **"Service Endpoint kurduğumda PaaS kaynağına artık şirket içi VPN'den de erişebilirim" hatası:** *Service Endpoint* yalnızca Azure VNet içindeki alt ağlardan gelen trafiği tanır; on-premises hibrit özel erişim için **Private Endpoint** zorunludur.

---

## 6. Öz Değerlendirme Soruları

1. **RBAC**, **Azure Policy** ve **Resource Lock** arasındaki farkları tek birer örnekle açıklayın.
   - *İpucu:* "Kim ne yapabilir?", "Hangi standartlar zorunlu?" ve "Yanlışlıkla silmeyi kim engeller?" sorularını yanıtlayın.
2. Bir uygulama `%99,95` SLA'lı bir yük dengeleyici, `%99,9` SLA'lı tek bir VM ve `%99,99` SLA'lı bir veritabanından (seri) oluşuyorsa bileşik SLA yaklaşık kaçtır?
   - *İpucu:* $0{,}9995 \times 0{,}999 \times 0{,}9999$ çarpımını yapın ve en zayıf halkayı işaret edin.
3. `Availability Set` ile `Availability Zone` arasındaki fiziksel arıza izolasyonu farkı nedir?
   - *İpucu:* Tek veri merkezi içinde raf/güç ayrımı vs. birbirinden bağımsız fiziksel binalar ayrımını yapın.
4. `GRS` ile `RA-GRS` arasındaki temel fark nedir ve okuma ağırlıklı felaket kurtarma senaryosunda neden `RA-GRS` tercih edilir?
   - *İpucu:* Eşleştirilmiş ikincil bölgeden felaket gerçekleşmeden de salt okunur (*read-access*) erişim imkânını açıklayın.
5. Uygulamanın `Azure Key Vault` içinden sertifika/sır okurken istemci gizli anahtarı (*client secret*) yerine **Managed Identity** kullanmasının güvenlik avantajı nedir?
   - *İpucu:* Kodda sır saklama riskinin kalkması ve Entra ID'nin anahtar rotasyonunu otomatik yönetmesi.

---

## Kaynakça

- **Microsoft Learn** (2024). *Azure Architecture Center & Microsoft Azure Well-Architected Framework*.
- **Microsoft Learn** (2024). *AZ-104: Microsoft Azure Administrator* & *AZ-305: Designing Microsoft Azure Infrastructure Solutions*.
- **Microsoft** (2024). *Azure Service Level Agreements (SLA) Summary & Cloud Adoption Framework (CAF)*.
- **Ben Piper & Ed Liberman** (2023). *Microsoft Azure Solutions Architect Expert (AZ-305) Study Guide*. Sybex.
- **Martin Kleppmann** (2017). *Designing Data-Intensive Applications*. O'Reilly Media.
