[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Google Cloud Professional: İleri Uzmanlık ve Proje Tasarımı
### *Google Cloud Professional · Kademe 03 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Google Cloud Professional** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları (güvenlik uyumluluğu, çoklu bölge RTO/RPO, hibrit bağlantı, FinOps maliyeti ve IaC tekrar üretilebilirliği) altında uçtan uca bir referans bulut mimarisi projesi tasarlamasını sağlar.

İleri düzey **Professional Cloud Architect (PCA)**, **Professional Data Engineer (PDE)** veya **Professional Cloud Security Engineer (PCSE)** seviyesinde beklenen beceri, tekil servis ayarlamak değil; **kurumsal bir *Landing Zone*'dan başlayıp gözlemlenebilirlik, felaket kurtarma ve maliyet yönetişimine kadar** bütüncül bir mühendislik sistemi teslim edebilmektir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Kurumsal Landing Zone & Hibrit Ağ** | `Shared VPC`, `Cloud Interconnect / HA VPN`, `Hierarchical Firewall`, `VPC Service Controls` | Terraform modüllü çok projeli Landing Zone reposu ve ağ topoloji diyagramı |
| **Yüksek Erişilebilir Uygulama Platformu** | `GKE Autopilot/Standard`, `Cloud Run`, `Cloud Armor`, `Cloud Deploy` kanarya yayımı | CI/CD boru hattı, SLO/Error Budget panosu ve yük testi raporu |
| **Gerçek Zamanlı Veri & ML Platformu** | `Pub/Sub`, `Dataflow`, `BigQuery` bölümleme/kümeleme, `Vertex AI` | Uçtan uca akış hattı (*streaming pipeline*), şema ve sorgu maliyet analizi |
| **Güvenlik, Zero-Trust & Uyumluluk** | `CMEK` (Cloud KMS), `Secret Manager`, `VPC-SC` veri sızıntısı önleme, `Security Command Center` | Tehdit modeli, IAM en az ayrıcalık matrisi ve denetim günlüğü mimarisi |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Google Cloud Professional** projelerinde tek boyutlu optimizasyon yerine dört kısıt birlikte dengelenir:

| Boyut | Temel Mimari Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Ölçek** | Ani trafik artışında (*burst*) p95/p99 gecikmesi ve otomatik ölçeklenme SLA'yı karşılıyor mu? | `k6` / `Locust` yük testi, Cloud Monitoring gecikme eğrisi |
| **Güvenilirlik / DR (RTO & RPO)** | Bölgesel kesinti durumunda veri kaybı ve geri dönüş süresi taahhüdü tutturuluyor mu? | Kaos testi / failover tatbikatı, `Cloud Spanner` veya `Cloud SQL` kurtarma provası |
| **FinOps / Maliyet Disiplini** | Kaynaklar `Committed Use Discounts (CUD)`, `Spot VM`, BigQuery slot/partitioning ile optimize mi? | `Cloud Billing` tahmini, BigQuery `dry-run` bayt maliyeti karşılaştırması |
| **Güvenlik / Veri Egemenliği** | Veri belirli bir coğrafi bölgede (`Org Policy: resourceLocations`) kilitli ve şifreli mi? | `Policy Troubleshooter`, `SCC` taraması, `VPC-SC` ihlal simülasyonu |

```mermaid
flowchart LR
    A["İş Gereksinimi & Kısıtlar\n(RTO, RPO, KVKK/GDPR, Bütçe)"] --> B["Mimari Alternatif Analizi\n(Cloud Run vs GKE | HA SQL vs Spanner)"]
    B --> C["Kod Olarak Altyapı\n(Terraform + Shared VPC + VPC-SC)"]
    C --> D["Gözlemlenebilirlik & Güvenlik\n(Cloud Logging, Monitoring, SCC)"]
    D --> E["Yük, Failover & FinOps Testi\n(SLO & Maliyet Doğrulama)"]
    E -->|"Mimari Revizyon (ADR Kaydı)"| A
```

---

## 3. Adım Adım Çalıştırılmış Proje Atölyesi: Çoklu Bölgeli Analitik & API Platformu

**Proje Senaryosu:** Uluslararası bir lojistik firması, Avrupa genelinde 15.000 araçtan saniyede ortalama **3.000 telemetri mesajı** (günde ≈ 259 milyon olay, olay başı ≈ 500 bayt) toplamakta ve aynı anda anlık rota/arıza sorguları sunmaktadır. AB veri egemenliği nedeniyle tüm veriler **yalnızca Avrupa bölgelerinde** (`europe-west3` Frankfurt ve `europe-west1` Belçika) saklanmalıdır.

**Adım 1 — Mimari ve Veri Hacmi Hesabı:**

$$\text{Günlük ham veri} \approx 259{,}2 \times 10^6 \times 500\text{ B} \approx 129{,}6\text{ GB/gün} \approx 3{,}89\text{ TB/ay}$$

- **Alım katmanı:** `Pub/Sub` (küresel mesaj tamponu, bölge kısıtı `messageStoragePolicy` ile yalnızca `europe-west3` ve `europe-west1` içinde tutulur).
- **Akış işleme:** `Dataflow` (otomatik ölçeklenen Apache Beam işleri; geç gelen veriler için *watermark* + pencereleme, bozuk JSON kayıtları için *dead-letter queue* `Pub/Sub` konusu).
- **Analitik depo:** `BigQuery` (`ingestion_date` bazlı **partitioning** + `vehicle_id` ve `region` bazlı **clustering**).

**Adım 2 — BigQuery FinOps Maliyet Kıyaslaması:**
İsteğe bağlı (*on-demand*) fiyatlandırmada (yaklaşık \$6,25/TB taranan veri; aylık ilk 1 TB ücretsiz) bir analist yalnızca **son 7 günü ve tek bir aracı** sorgulamak istediğinde:
- **Bölümsüz (unpartitioned) 1 yıllık tablo** ($12 \times 3{,}89 \approx 46{,}7\text{ TB}$): Tek sorguda **≈ \$292**!
- **Tarih bölümlü + kümelendirilmiş tablo** (7 gün ≈ $0{,}9\text{ TB}$; `vehicle_id` clustering ile çoğu blok atlanır → ≈ $0{,}09\text{ TB}$): Tek sorguda **≈ \$0,56** (%99,8 tasarruf!).

**Adım 3 — Kod Olarak Altyapı (Terraform Örnek Bölümü):**
Bölge kilidi ve *Customer-Managed Encryption Key* (`CMEK`) ilkesi en baştan Terraform ile kodlanır:

```hcl
resource "google_pubsub_topic" "telemetry_eu" {
  name    = "fleet-telemetry-eu"
  project = var.ingest_project_id

  message_storage_policy {
    allowed_persistence_regions = ["europe-west3", "europe-west1"]
  }
  kms_key_name = var.cmek_key_id
}
```

**Adım 4 — Felaket Kurtarma (DR) Karar Matrisi:**
| DR Deseni | Tahmini RTO | Tahmini RPO | Aylık Göreli Maliyet | Uygunluk |
| :--- | :---: | :---: | :---: | :--- |
| **Cold Backup (Cloud Storage)** | Saatler | Saatler | Çok düşük | Arşiv ve uyumluluk kayıtları |
| **Pilot Light / Warm Standby** | 10–30 dk | Dakikalar | Orta | Kurumsal iç uygulamalar |
| **Active-Active (Spanner/Regional)** | Saniyeler | ≈ 0 | Yüksek | Görev kritik müşteri API'leri |

---

## 4. Uygulamalı Proje Geliştirme Aşamaları (14 Hafta)

1. **Kapsam, Kısıt ve ADR Belgesi (Hafta 1–2):** İş problemi, ölçülebilir SLO hedefleri, regülasyon kısıtları (KVKK/GDPR) ve kapsam dışı maddeler netleştirilir. *Architecture Decision Record (ADR)* şablonu başlatılır.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki mimari alternatif (ör. `Cloud Run + Cloud SQL` vs. `GKE Autopilot + Cloud Spanner`) maliyet, gecikme ve operasyon yükü matrisiyle kıyaslanır.
3. **Prototip, Terraform ve Doğrulama (Hafta 6–11):** Modüler Terraform kodu yazılır; yük testi, IAM en az ayrıcalık testi (`Policy Analyzer`) ve kontrollü failover tatbikatı yapılır.
4. **Final Teslim ve Mimari Kurul Savunması (Hafta 12–14):** Diyagramlar, yeniden üretilebilir IaC reposu, FinOps maliyet tablosu ve yönetici özeti jüriye sunulur.

---

## 5. Önerilen İleri Araç Yığını

- **IaC & Otomasyon:** `Terraform`, `Cloud Build`, `Cloud Deploy`, `GitHub Actions`
- **Gözlemlenebilirlik & Test:** `Cloud Monitoring / Trace`, `OpenTelemetry`, `k6` / `Locust`, `gcloud` CLI
- **Tasarım, Not & Sınav Takibi:** `Draw.io` (GCP resmi ikon seti), `Obsidian/Markdown`, `Anki`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"VPC Service Controls (VPC-SC) bir güvenlik duvarının (Firewall) yerini alır" yanılgısı:** Firewall IP/port bazlı ağ erişimini denetler; `VPC-SC` ise yönetilen API servislerinin (`BigQuery`, `Cloud Storage`) etrafına *veri sızıntısı önleme* (*exfiltration barrier*) çevresi çizer. İkisi birlikte kullanılır.
2. **"BigQuery'de `SELECT * LIMIT 100` yazmak maliyeti düşürür" hatası:** BigQuery sütun bazlı (*columnar*) depolama kullanır ve `LIMIT` sorguyu daha ucuz **yapmaz**; taranan sütunların tamamı faturalandırılır. Doğru yöntem yalnızca gerekli sütunları seçmek ve `partition` filtresi eklemektir.
3. **"Active-Active çoklu bölge mimari her proje için zorunludur" yanılgısı:** %99,9 SLO yeterli olan bir iç raporlama aracı için aktif-aktif çoklu bölge kurmak bütçeyi ve karmaşıklığı 2–4 kat artırır.
4. **Otomasyonu sonradan eklemeye çalışmak:** Konsoldan elle tıklayarak (*ClickOps*) kurulan bir ortam denetlenemez ve kriz anında yeniden inşa edilemez; ilk günden Terraform zorunludur.

---

## 7. Öz Değerlendirme Soruları

1. Çalıştırılan projede `Pub/Sub` konusuna `message_storage_policy` eklenmesi AB veri egemenliği (GDPR) açısından neyi garanti eder?
   - *İpucu:* Mesajların yalnızca izin verilen Avrupa bölgelerinde kalıcılaştırılmasını açıklayın.
2. **BigQuery**'de `partitioning` ile `clustering` arasındaki farkı ve ikisinin birlikte nasıl maksimum maliyet tasarrufu sağladığını açıklayın.
   - *İpucu:* Tarih/zaman bazlı kaba bölümleme ile yüksek kardinaliteli sütunlarda (`vehicle_id`) blok içi sıralamayı ayırın.
3. Bir projede `RTO = 15 dakika` ve `RPO = 5 dakika` hedefleniyorsa en uygun DR stratejisi hangisidir? Neden `Cold Backup` bu hedefi tutturamaz?
   - *İpucu:* Altyapı ayağa kaldırma süresi ve yedekleme aralığını (`Warm Standby` vs. `Cold`) kıyaslayın.
4. `VPC Service Controls` ile `Cloud Armor` arasındaki savunma görev farkını tek birer cümleyle belirtin.
   - *İpucu:* İçeriden dışarıya yönetilen API veri sızıntısı vs. dışarıdan içeriye web/DDoS saldırısı.
5. `Shared VPC` mimarisinin çok ekipli kurumsal bir GCP organizasyonunda her projenin kendi bağımsız VPC'sini açmasına göre temel yönetim avantajı nedir?
   - *İpucu:* Merkezi ağ/güvenlik ekibinin IP planlaması, firewall ve hibrit bağlantıları tek noktadan yönetmesi (görev ayrılığı).

---

## Kaynakça

- **Google Cloud** (2024). *Enterprise Foundations Blueprint (Landing Zone)*.
- **Google Cloud** (2024). *BigQuery Best Practices: Controlling Costs & Partitioning/Clustering*.
- **Google Cloud** (2024). *Disaster Recovery Planning Guide & VPC Service Controls Overview*.
- **Yevgeniy Brikman** (2022). *Terraform: Up & Running* (3. baskı). O'Reilly Media.
- **Valliappa Lakshmanan** (2018). *Data Science on the Google Cloud Platform* (2. baskı). O'Reilly Media.
