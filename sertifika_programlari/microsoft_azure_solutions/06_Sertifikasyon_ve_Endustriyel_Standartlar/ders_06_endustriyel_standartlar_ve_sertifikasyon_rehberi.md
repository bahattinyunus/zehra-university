[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Microsoft Azure Solutions: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Microsoft Azure Solutions · Kademe 06 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Microsoft Azure Solutions Architect Expert (AZ-305)** sertifikasyon yolunu (önkoşul: **AZ-104 Azure Administrator Associate**) kurumsal bulut yönetişimi ve mimari standartlarına (**Microsoft Cloud Adoption Framework – CAF**, **Azure Well-Architected Framework**, **ISO/IEC 27001/27017/27018**, **FinOps**) bağlayarak doğrulanabilir bir bulut mimarisi portfolyosuna dönüştürmek için hazırlanmıştır. Role-based Azure Associate/Expert sertifikaları **1 yıl geçerlidir** ve Microsoft Learn üzerinden ücretsiz çevrimiçi değerlendirmeyle yenilenir.

---

## 1. Microsoft Azure Sertifikasyon Yolu ve Standartlar Matrisi

| Kategori | Sertifika / Çerçeve | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Temel Seviye** | **AZ-900 (Azure Fundamentals)** | Microsoft | Bulut kavramları (IaaS/PaaS/SaaS), çekirdek hizmetler, güvenlik ve maliyet temelleri. |
| **Yönetim Önkoşulu** | **AZ-104 (Azure Administrator Associate)** | Microsoft | Entra ID, sanal ağlar (VNet), depolama, VM/AKS, yedekleme ve izleme operasyonları. |
| **Mimari Uzmanlık** | **AZ-305 (Solutions Architect Expert)** | Microsoft | Kimlik/yönetişim, veri depolama, iş sürekliliği (BCDR) ve hibrit/bulut altyapı tasarımı. |
| **Tasarım Kalitesi** | **Azure Well-Architected Framework (WAF)** | Microsoft | 5 sütun: Güvenilirlik, Güvenlik, Maliyet Optimizasyonu, Operasyonel Mükemmeliyet, Performans. |
| **Kurumsal Yönetişim** | **Cloud Adoption Framework (CAF)** | Microsoft | Azure Landing Zones, Management Groups, Policy, RBAC ve FinOps bütçe disiplini. |
| **Altyapı Kodlaması** | **Bicep / Terraform (IaC)** | Microsoft / HashiCorp | Tekrarlanabilir, sürüm denetimli ve sapmasız (*drift-free*) kaynak dağıtımı. |
| **Güvenlik & Uyum** | **ISO/IEC 27001 · 27017 · SOC 2 · KVKK** | ISO / AICPA | Bulut güvenlik kontrolleri, veri yerleşimi (*data residency*) ve sorumluluk paylaşım modeli. |

---

## 2. AZ-305 Resmi Sınav Alanları ve Hazırlık Planı

1. **Design Infrastructure Solutions (%30–35):** Compute seçimi (VM, App Service, Container Apps, AKS, Functions), VNet hub-spoke topolojisi, Private Link, Front Door, WAF ve hibrit (VPN/ExpressRoute) ağlar.
2. **Design Identity, Governance, and Monitoring Solutions (%25–30):** Microsoft Entra ID, Conditional Access, PIM, Management Groups, Azure Policy, Blueprints/IaC, Monitor, Log Analytics ve Sentinel.
3. **Design Data Storage Solutions (%20–25):** Azure SQL / MI / PostgreSQL, Cosmos DB tutarlılık düzeyleri, Storage Tiers (Hot/Cool/Cold/Archive) ve veri analitiği (Synapse/Fabric).
4. **Design Business Continuity Solutions (%15–20):** RTO/RPO eşleştirmesi, Azure Backup, Site Recovery (ASR), Availability Zones ve çok bölgeli aktif-aktif / aktif-pasif mimari.

---

## 3. Çözümlü Uygulamalı Vaka: Bileşik SLA ve FinOps Maliyet Optimizasyonu

**Senaryo:** Bir finans uygulaması şu bileşenleri seri zincir hâlinde kullanmaktadır (tek bölge, varsayılan erişilebilirlikler):
- Azure Application Gateway (WAF v2): **`%99,95`**
- Azure App Service (Premium v3, tek bölge): **`%99,95`**
- Azure SQL Database (Genel Amaçlı, Zone Redundant olmayan tek bölge): **`%99,99`**

**Adım 1 – Bileşik (Seri) SLA Hesabı:**
$$\text{SLA}_{\text{seri}} = 0{,}9995 \times 0{,}9995 \times 0{,}9999 \approx 0{,}9989002 \quad (\mathbf{\%99{,}89})$$
**Yıllık tahmini maksimum kesinti:** $(1 - 0{,}9989) \times 8.760\text{ saat} \approx \mathbf{9{,}6\text{ saat/yıl}}$ *(~48 dk/ay)*.

**Adım 2 – İş Gereksinimi `%99,99` SLA ve RPO ≤ 5 dk Olursa Mimari Güncelleme:**
- İki bağımsız bölgede (ör. *West Europe* + *North Europe*) **aktif-pasif** kurulum ve önünde **Azure Front Door (`%99,99`)** kullanılır; SQL tarafında **Active Geo-Replication / Auto-Failover Group** yapılandırılır.
- İki bağımsız `%99,89` bölgenin paralel erişilebilirliği (yönlendirme katmanı hariç):
$$1 - (1 - 0{,}9989)^2 = 1 - (0{,}0011)^2 = 1 - 0{,}00000121 \approx \mathbf{\%99{,}9998}$$
- Front Door (`%99,99`) ile seri bağlandığında toplam mimari erişilebilirlik **`%99,99`** hedefini güvenle karşılar (`≤ 52,6 dk/yıl` kesinti bütçesi).

**Adım 3 – FinOps Maliyet Optimizasyonu Örneği:**
- 7/24 çalışan üretim App Service / VM iş yükü aylık Pay-As-You-Go `4.000 USD` tutmaktadır.
- 3 yıllık **Azure Savings Plan / Reserved Instances** (`%50` indirim varsayımı) ve **Azure Hybrid Benefit** (`%15` ek lisans tasarrufu) uygulandığında aylık maliyet yaklaşık `1.400–2.000 USD` bandına geriler. Geliştirme ortamlarının mesai dışı otomatik kapatılması ise ek `%60+` tasarruf sağlar.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Azure Landing Zone Diyagramı:** Hub-spoke VNet, Firewall, Private Endpoints, Bastion ve Management Group hiyerarşisi.
- [ ] **Bicep / Terraform IaC Deposu:** Tek komutla dağıtılıp silinebilen örnek üretim şablonu ve CI/CD (GitHub Actions / Azure DevOps) boru hattı.
- [ ] **WAF Mimari Değerlendirme Raporu:** 5 sütuna göre boşluk analizi ve bileşik SLA/RTO/RPO tablosu.
- [ ] **FinOps Maliyet Tahmini:** Azure Pricing Calculator çıktısı + Reserved Instance karşılaştırması.
- [ ] **Sertifika Yenileme Takvimi:** Yıllık Microsoft Learn yenileme tarihleri ve takip eden uzmanlık (SC-100 / AZ-400) planı.

---

## 5. Microsoft Azure Solutions Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (AZ-900)** | Cloud Support / Junior Admin | Portal/CLI temel işlemleri, etiketleme, RBAC ve bütçe uyarıları. |
| **Profesyonel (AZ-104)** | Azure Cloud Administrator / Engineer | VNet, AKS/App Service, yedekleme, izleme ve günlük operasyon. |
| **Uzman (AZ-305)** | Azure Solutions Architect | Kurumsal mimari kararları, BCDR, güvenlik/uyum ve maliyet tasarımı. |
| **Üst Düzey (AZ-305 + SC-100/AZ-400)** | Principal Cloud Architect / Head of Platform | Çoklu bulut stratejisi, Landing Zone standartları ve FinOps yönetişimi. |

---

## 6. Öz Değerlendirme Soruları

1. **İki adet `%99,9` SLA'lı servisi seri bağladığınızda bileşik SLA neden yükselmek yerine `%99,8` civarına düşer? Paralel (aktif-aktif) mimari bu hesabı nasıl değiştirir?**
2. **Azure'da `LRS`, `ZRS`, `GRS` ve `GZRS` depolama yedeklilik seçeneklerini maliyet, bölgesel felaket dayanıklılığı ve veri yerleşimi açısından karşılaştırınız.**
3. **RBAC yetkilendirmesi ile Azure Policy arasındaki fark nedir? İkisi birlikte kurumsal yönetişimi (*governance*) nasıl tamamlar?**
4. **RTO (Kurtarma Süresi Hedefi) = 15 dakika ve RPO (Kurtarma Noktası Hedefi) = 1 dakika olan bir veritabanı için yalnızca günlük yedekleme neden yetersiz kalır?**
5. **Private Endpoint kullanmak Service Endpoint'e kıyasla ağ güvenliği ve veri sızdırmazlığı (*exfiltration protection*) açısından hangi ek avantajı sunar?**

---

## Kaynakça

- Microsoft. (2024). *Exam AZ-305: Designing Microsoft Azure Infrastructure Solutions Study Guide*. Microsoft Learn.
- Microsoft. (2024). *Azure Well-Architected Framework (WAF) & Cloud Adoption Framework (CAF)*. Microsoft Learn.
- Microsoft. (2024). *Service Level Agreements (SLA) for Online Services*.
- FinOps Foundation. *FinOps Framework – Cloud Financial Management*.
- ISO/IEC. *ISO/IEC 27017 (Cloud Security Controls) & ISO/IEC 27018 (PII in Public Clouds)*.
