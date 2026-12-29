[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Microsoft Azure Solutions: İleri Uzmanlık ve Proje Tasarımı
### *Microsoft Azure Solutions · Kademe 03 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Microsoft Azure Solutions** temel ve çekirdek kuramını (**Kademe 00–02**) tamamlayan öğrencinin **AZ-305 / Cloud Adoption Framework (CAF)** seviyesinde gerçek kurumsal kısıtlar altında uçtan uca bir Azure referans mimarisi projesi tasarlamasını sağlar. Amaç tek tek kaynak açmak değil; **Enterprise-Scale Azure Landing Zone**, **Hub-Spoke hibrit ağ**, **sıfır güven kimlik yönetişimi**, **iş sürekliliği/DR** ve **FinOps maliyet optimizasyonu** bileşenlerini tutarlı bir Bicep/Terraform çözümünde birleştirmektir.

İleri düzey Azure mimarlığında her karar açık bir ödünleşim (*trade-off*) gerektirir: Örneğin **Azure Firewall** merkezileşmiş inceleme ve tehdit zekâsı sağlarken ek maliyet ve yönlendirme gecikmesi getirir; **Azure SQL Hyperscale** devasa ölçek sunarken `Managed Instance` gibi tam SQL Server Agent uyumluluğunu sağlamaz. Kademe 03 projesinde her mimari seçim gerekçelendirilir ve ölçülebilir testlerle doğrulanır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Azure Landing Zone & Hub-Spoke Ağ** | `Management Groups`, `Azure Firewall`, `ExpressRoute/VPN`, `Private DNS Resolver`, `UDR` | Bicep/Terraform modüllü kurumsal Landing Zone reposu |
| **Bulut Yerel Uygulamalar (AKS / ACA)** | `AKS` (Azure CNI, Workload Identity), `Azure Container Apps`, `Front Door`, `GitOps` | Multi-AZ AKS mimarisi, Helm/Argo CD boru hattı ve yük testi raporu |
| **Kurumsal Veri & Analitik Platformu** | `Azure Data Factory`, `ADLS Gen2`, `Databricks / Microsoft Fabric`, `Purview` | Medallion (*Bronze/Silver/Gold*) veri gölü mimarisi ve maliyet/sorgu analizi |
| **Güvenlik, Kimlik & İş Sürekliliği** | `Entra ID PIM`, `Microsoft Defender for Cloud`, `Sentinel`, `Azure Site Recovery (ASR)` | Zero-Trust güvenlik dosyası, KQL tespit kuralları ve DR failover raporu |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Microsoft Azure Solutions** projelerinde dört temel kısıt aynı anda yönetilir:

| Boyut | Temel Mimari Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Ölçek** | Zirve trafik ve veri patlamalarında sistem otomatik ölçeklenip p99 hedefini koruyor mu? | `Azure Load Testing`, `Application Insights` dağıtık izleme (trace) |
| **Güvenilirlik / DR (RTO & RPO)** | Birincil bölge tamamen erişilemez olduğunda `ASR` / `Geo-Failover` süresinde dönülüyor mu? | Planlı bölge devri tatbikatı, `Azure Chaos Studio` arıza enjeksiyonu |
| **FinOps / Maliyet Yönetimi** | `Azure Reservations`, `Savings Plans`, `Azure Hybrid Benefit` ve doğru depolama katmanları kullanılıyor mu? | `Azure Pricing Calculator`, `Cost Management` bütçe uyarıları ve atıl kaynak raporu |
| **Güvenlik / Yönetişim** | Tüm abonelikler `MCSB` (Microsoft Cloud Security Benchmark) ve veri egemenliği politikalarına uyuyor mu? | `Azure Policy` uyumluluk puanı (%), `Defender for Cloud` Secure Score |

```mermaid
flowchart LR
    ONP["Şirket İçi Veri Merkezi\n(ExpressRoute + Yedek VPN)"] --> HUB["Hub VNet (Connectivity Sub.)\n(Azure Firewall + Private DNS)"]
    HUB --> SP1["Spoke 1: Üretim (AKS / App)\n(NSG + Managed Identity)"]
    HUB --> SP2["Spoke 2: Veri Platformu\n(ADLS Gen2 + Synapse/Fabric)"]
    SP1 -.->|"Private Link + VNet Peering"| SP2
    MGT["Management Sub.\n(Log Analytics + Sentinel + Backup)"] --> HUB
    MGT --> SP1
```

---

## 3. Adım Adım Çalıştırılmış Tasarım Atölyesi: Hub-Spoke Geçiş ve FinOps Optimizasyonu

**Proje Senaryosu:** Perakende sektöründe faaliyet gösteren bir şirket, şirket içi veri merkezindeki 60 sanal sunuculuk ERP/e-ticaret ekosistemini Azure'a (`westeurope` birincil, `northeurope` DR) taşıyacaktır. Kurumsal güvenlik politikası gereği tüm dışa giden (egress) internet trafiği tek bir merkezî güvenlik duvarından denetlenmeli ve geliştirme ortamları üretim verisine ağ düzeyinde ulaşamamalıdır.

**Adım 1 — Abonelik ve Hub-Spoke Ağ Tasarımı:**
- **Abonelik İzolasyonu (CAF):** `Identity`, `Management`, `Connectivity` (platform abonelikleri) ve `App-Prod`, `App-NonProd` (iş yükü abonelikleri) ayrılır.
- **IP Planlaması (Çakışma Önleme):**
  - Şirket içi ağ: `172.16.0.0/16`
  - Hub VNet: `10.0.0.0/16` (`AzureFirewallSubnet /26`, `GatewaySubnet /27`, `Inbound/Outbound DNS /28`)
  - Spoke Prod VNet: `10.10.0.0/16`
  - Spoke Non-Prod VNet: `10.20.0.0/16`
- **Trafik Zorlama (Forced Tunneling):** Spoke alt ağlarına eklenen **User Defined Route (UDR)** ile `0.0.0.0/0` varsayılan yolu doğrudan `Hub` içindeki **Azure Firewall** özel IP'sine yönlendirilir. Spoke'lar birbirleriyle doğrudan peered **edilmez**; Prod ↔ Non-Prod ayrımı garanti edilir.

**Adım 2 — Bicep ile Tekrar Üretilebilir UDR Şablonu:**

```bicep
resource prodRouteTable 'Microsoft.Network/routeTables@2023-09-01' = {
  name: 'rt-spoke-prod-to-fw'
  location: location
  properties: {
    disableBgpRoutePropagation: true
    routes: [
      {
        name: 'default-egress-via-firewall'
        properties: {
          addressPrefix: '0.0.0.0/0'
          nextHopType: 'VirtualAppliance'
          nextHopIpAddress: hubFirewallPrivateIp
        }
      }
    ]
  }
}
```

**Adım 3 — FinOps Maliyet Karşılaştırması (3 Yıllık IaaS vs. Hibrit + Rezervasyon):**
60 adet `D4s_v5` (4 vCPU, 16 GB RAM) Windows sunucunun aylık tahmini hesaplama maliyeti (temsili karşılaştırma):
- **Kullandıkça Öde (Pay-As-You-Go, Windows lisans dâhil):** `60 × ~$275/ay ≈ $16.500/ay` (`$594.000 / 3 yıl`).
- **3 Yıllık Rezervasyon + Azure Hybrid Benefit (mevcut SA lisansıyla) + Non-Prod otomatik kapatma (gece/hafta sonu):** Yaklaşık **%55–62 tasarruf** → `~$6.600/ay` (`~$237.600 / 3 yıl`). Yalnızca mimari ve lisans planlamasıyla 3 yılda **~$356.000** tasarruf sağlanır!

**Adım 4 — DR ve Gözlemlenebilirlik:**
- VM'ler için **Azure Site Recovery (ASR)** (`westeurope → northeurope`), `RTO < 1 saat`, `RPO < 15 dk`.
- Tüm güvenlik duvarı, Entra ID ve VM günlükleri tek bir merkezi `Log Analytics Workspace` + `Microsoft Sentinel` çalışma alanına akar.

---

## 4. Uygulamalı Proje Geliştirme Aşamaları (14 Hafta)

1. **Kapsam, Gereksinim ve CAF Hizalaması (Hafta 1–2):** İş hedefleri, mevzuat, RTO/RPO, envanter bağımlılıkları ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Mimari İncelemesi (Hafta 3–5):** En az iki yaklaşım (ör. *Lift-and-Shift IaaS* vs. *App Service/AKS Replatform*, veya *Azure SQL MI* vs. *Azure SQL DB*) puanlı matrisle kıyaslanır.
3. **Bicep/Terraform Prototip ve Doğrulama (Hafta 6–11):** Hub-Spoke, Private Endpoint, Policy ve izleme kodu yazılır; yük testi, UDR yönlendirme testi ve DR geçiş provası yapılır.
4. **Final Teslim ve Mimari Savunma (Hafta 12–14):** Mimari diyagramlar, IaC reposu, FinOps maliyet raporu ve 1 sayfalık yönetici özeti jüriye sunulur.

---

## 5. Önerilen İleri Araç Yığını

- **IaC & Dağıtım:** `Bicep`, `Terraform (azurerm)`, `Azure DevOps / GitHub Actions`
- **Gözlemlenebilirlik & Maliyet:** `Azure Monitor / Log Analytics (KQL)`, `Azure Advisor`, `Azure Pricing Calculator`, `Azure Load Testing`
- **Tasarım & Not:** `Draw.io` (Azure resmi ikonları), `Obsidian/Markdown`, `Anki`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"VNet Peering geçişli (transitive) çalışır" yanılgısı:** Spoke-1 ↔ Hub ve Hub ↔ Spoke-2 peering yapıldığında Spoke-1 otomatik olarak Spoke-2'yi **göremez**! Geçişli yönlendirme için **Azure Firewall / NVA + UDR** veya **Azure Virtual WAN** gerekir.
2. **"Tüm mikroservisleri tek bir dev AKS kümesine toplamak her zaman daha ucuzdur" hatası:** Düşük trafikli web API'leri ve olay işleyicileri için **Azure Container Apps** veya **Azure Functions** operasyonel bakım ve boşta bekleme maliyetini önemli ölçüde azaltır.
3. **"Log Analytics'e her logu sınırsızca göndermek güvenliği artırır" yanılgısı:** Filtrelenmemiş gürültülü loglar yüksek GB alım maliyeti doğurur ve SOC ekibinin gerçek alarmı görmesini zorlaştırır; *Data Collection Rules (DCR)* ile ayrıştırma ve uygun saklama katmanı (*Basic/Archive logs*) şarttır.
4. **DR planını hiç test etmemek:** Test edilmemiş bir `ASR` veya yedekleme planı felaket anında eksik DNS kaydı veya bozuk bağlantı dizisi yüzünden çalışmayabilir; yılda en az 1–2 kez yalıtılmış **Test Failover** zorunludur.

---

## 7. Öz Değerlendirme Soruları

1. Hub-Spoke topolojisinde `Spoke-1` ve `Spoke-2` arasında peering olmadığında trafik hangi iki mekanizma üzerinden güvenli biçimde geçirilir?
   - *İpucu:* Spoke alt ağlarındaki `UDR (Route Table)` ile Hub içindeki `Azure Firewall` / NVA yönlendirmesini açıklayın.
2. **Microsoft Azure**'da `ExpressRoute` bağlantısı kullanan bir şirket neden sıklıkla yedek olarak `Site-to-Site VPN` de kurar?
   - *İpucu:* Fiziksel devre/sağlayıcı arızasına karşı bağımsız yol yedekliliği ve maliyet-etkin aktif/pasif failover.
3. Bir projede **Azure Hybrid Benefit** ve **3-Year Reserved Instances** birlikte kullanıldığında neden IaaS maliyeti keskin biçimde düşer?
   - *İpucu:* Yazılım lisansı bileşeni (Windows/SQL SA) ile taahhütlü işlem kapasitesi indiriminin birleşimini açıklayın.
4. **Private Endpoint** kullanıldığında neden **`Private DNS Zone`** entegrasyonu (`privatelink.blob.core.windows.net` vb.) zorunludur?
   - *İpucu:* İstemci uygulamanın servis FQDN adını genel IP yerine VNet içindeki özel IP adresine çözmesi gerektiğini belirtin.
5. Geliştirme (Non-Prod) ve üretim (Prod) iş yüklerini tek bir abonelikte `Resource Group` ile ayırmak yerine **ayrı aboneliklere** bölmek hangi yönetim avantajlarını sağlar?
   - *İpucu:* API kota sınırları, faturalama izolasyonu, RBAC/Policy etki alanı (*blast radius*) ve güvenlik sınırlarını karşılaştırın.

---

## Kaynakça

- **Microsoft Learn** (2024). *Cloud Adoption Framework for Azure — Enterprise-Scale Landing Zone*.
- **Microsoft Learn** (2024). *Hub-Spoke Network Topology in Azure & Azure Firewall Architecture*.
- **Microsoft Learn** (2024). *Azure Well-Architected Framework & FinOps Cost Optimization*.
- **Yevgeniy Brikman** (2022). *Terraform: Up & Running* (3. baskı). O'Reilly Media.
- **Johnny Chips & Microsoft Azure MVPs** (2023). *Azure Bicep and Landing Zones in Practice*.
