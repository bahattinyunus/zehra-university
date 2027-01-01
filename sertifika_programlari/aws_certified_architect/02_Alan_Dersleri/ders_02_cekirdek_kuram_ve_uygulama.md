[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏗️ Çok Bölgeli Mimari, Veri Katmanları ve Olay-Güdümlü Sistemler

### *AWS Certified Architect · Kademe 02 Ders ve Uygulama Modülü*

> *“Veri katmanı ölçeklenemediğinde uygulama katmanındaki hiçbir yatay ölçekleme darboğazı çözemez.”* — **Martin Kleppmann (uyarlama)**

### Tarihsel ve Kavramsal Çerçeve

Bulut çözüm mimarisi (AWS Certified Solutions Architect), tek sunuculu geleneksel veri merkezlerinden esnek, hata toleranslı ve çok bölgeli (Multi-AZ / Multi-Region) dağıtık altyapılara geçişin endüstriyel standardıdır. Mimari kararlar beş sütun (operasyonel mükemmellik, güvenlik, güvenilirlik, performans verimliliği, maliyet optimizasyonu) ekseninde sürekli ödünleşim gerektirir.

Bu çekirdek modülde her hizmet seçimi yalnızca işlev listesiyle değil; erişilebilirlik hedefi (SLA), veri yerleşimi uyumu, en az ayrıcalık ilkesi (IAM Least Privilege) ve toplam sahip olma maliyeti (TCO) üzerinden değerlendirilir.

---

## 1. Haftalık Çekirdek Müfredat Planı (14 Hafta)

| Hafta | Alan | İşlenecek Çekirdek Servisler & Konular | Mimari / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| **1–2** | Hesaplama & Konteyner | EC2 Nitro, Auto Scaling, ECS Fargate, EKS, Lambda soğuk başlangıç | Karma Fargate + Spot ölçekleme planı |
| **3–4** | Depolama Mimarisi | S3 katmanları, Glacier, S3 Lifecycle, EBS gp3/io2, EFS | S3 yaşam döngüsü ve KMS şifreleme |
| **5–6** | İlişkisel & NoSQL Veritabanı | RDS Multi-AZ, Aurora Global, DynamoDB Partition Key & GSI/LSI | Yüksek okuma/yazma DynamoDB şeması |
| **7–8** | Olay-Güdümlü & Mesajlaşma | SQS (Standard/FIFO), SNS, EventBridge, Kinesis Data Streams | Dead-Letter Queue ile asenkron hat |
| **9–10** | Hibrit Ağ & Bağlantı | Transit Gateway, Site-to-Site VPN, Direct Connect, PrivateLink | Çoklu-hesap (Multi-Account) Transit ağı |
| **11–12** | Güvenlik & Denetim | KMS Envelope Encryption, WAF, GuardDuty, CloudTrail, Config | Çok katmanlı savunma derinliği |
| **13–14** | Felaket Kurtarma & Çok Bölge | Backup & Restore, Pilot Light, Warm Standby, Active-Active (Route 53) | RPO/RTO Markov dayanıklılık analizi |

<!-- uaos:gorsel -->
![Veri merkezi](../../../assets/lessons/data_center.webp)

> **🔎 Kavram Odağı · Veri merkezi** — Veri merkezi (İngilizce: data center), bilgisayar sistemleri ile telekomünikasyon ve veri ambarı sistemleri gibi ek sistemleri barındıran bir tesistir. Sunucu odası veya sistem odası olarak da adlandırılan bu tesisler işletmelere ait sunucu ve veri ambarlarının bulunduğu alanlardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Veri_merkezi)
>
> *Görsel: Swilsonmc · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Utah_Data_Center_Panorama_(cropped).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Yapı: Dayanıklılık, DynamoDB Bölümleme ve Felaket Kurtarma

### 2.1 Felaket Kurtarma (DR) Stratejileri Karşılaştırması
- **Backup & Restore:** En düşük maliyet; RTO/RPO saatler düzeyinde.
- **Pilot Light:** Çekirdek veri (ör. Aurora Global replika) sürekli aktif; uygulama sunucuları kapalı/minimal (RTO ~10–15 dk).
- **Warm Standby:** Küçültülmüş tam çalışma ortamı sürekli ayakta (RTO ~1–5 dk).
- **Multi-Site Active-Active:** İki veya daha fazla bölgede tam kapasite; Route 53 sağlık denetimli yönlendirme (RPO/RTO saniyeler/sıfıra yakın).

```mermaid
flowchart LR
    R53["Route 53\n(Latency + Health Check)"] --> R1["Bölge 1: eu-central-1\nALB -> ECS -> Aurora Primary"]
    R53 --> R2["Bölge 2: eu-west-1\nALB -> ECS -> Aurora Read/Write"]
    R1 <-->|"Global Replication\n(Aurora / DynamoDB Global Tables / S3 CRR)"| R2
```

---

## 3. Mimari Maliyet ve Güvenilirlik Laboratuvarı: Python ile DR Stratejisi ve SLA Modellemesi

Aşağıdaki Python betiği; farklı çoklu-AZ / çoklu-bölge mimarilerinin bileşik kullanılabilirliğini ve yıllık beklenen kesinti süresini (*downtime*) dakika cinsinden hesaplar:

```python
def yillik_kesinti_dakika(erisebilirlik: float) -> float:
    return (1.0 - erisebilirlik) * 365 * 24 * 60

def paralel_sla(tekil_sla: float, kopya_sayisi: int) -> float:
    return 1.0 - (1.0 - tekil_sla) ** kopya_sayisi

tek_az = 0.999          # Tekil AZ bileşen (%99.9)
iki_az = paralel_sla(tek_az, 2)
iki_bolge = paralel_sla(0.9999, 2)

for ad, sla in [
    ("Tek AZ (Standart)", tek_az),
    ("Çift AZ (Aktif-Aktif)", iki_az),
    ("Çift Bölge (Multi-Region)", iki_bolge),
]:
    dk = yillik_kesinti_dakika(sla)
    print(f"{ad:28s}: SLA=%{sla*100:.6f} | Yıllık Kesinti ≈ {dk:.2f} dk")
```

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Çok Katmanlı Web Uygulamasında Seri Erişilebilirlik (SLA) ve Maliyet Analizi

**Problem:** Bir e-ticaret platformu üç seri bileşenden oluşmaktadır: Yük Dengeleyici (ALB, SLA $\%99.99$), iki ayrı erişilebilirlik alanına (AZ) dağıtılmış uygulama katmanı (tek AZ SLA $\%99.90$) ve çoklu AZ veritabanı (RDS Multi-AZ, SLA $\%99.95$).

**Adım 1 — Uygulama Katmanı Paralel Erişilebilirliği:**
$$A_{\text{uyg}} = 1 - (1 - 0.9990)^2 = 1 - 10^{-6} = 0.999999\ (\%99.9999)$$

**Adım 2 — Uçtan Uca Seri Erişilebilirlik:**
$$A_{\text{toplam}} = 0.9999 \times 0.999999 \times 0.9995 \approx 0.9994\ (\%99.94)$$

**Yorum:** Yıllık ($8\,760\ \text{saat}$) beklenebilir plan dışı kesinti $8\,760 \times 0.0006 \approx 5.26\ \text{saat}$'tir. Sistem tek bir AZ'de bırakılsaydı erişilebilirlik $\%99.84$'e (yılda $\sim 14\ \text{saat}$ kesinti) düşerdi.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Sadece Yedekli Sunucu Kurmak = Yüksek Erişilebilirlik:** Veritabanı veya NAT Gateway tek bir erişilebilirlik alanında kalırsa tüm mimari tek arıza noktasına (SPOF) sahiptir.
2. **S3 Depolamasını Her Zaman Ucuz Sanma:** Büyük hacimli sık erişilen verilerde yanlış depolama sınıfı ve bölgeler arası çıkış (egress) ücretleri maliyeti katlar.
3. **Güvenlik Grubu Yerine Geniş İzinli IAM:** Ağ kısıtlaması (VPC/SG) kimlik bazlı yetkilendirmenin (IAM) yerini tutmaz; savunma derinliği her iki katmanı gerektirir.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki seri mimaride erişilebilirliği en çok artırmak için ilk olarak hangi bileşen iyileştirilmelidir?
   *İpucu: En düşük bireysel SLA değerine sahip darboğazı tespit ediniz.*
2. RTO ve RPO kavramları arasındaki farkı bir veritabanı felaket kurtarma senaryosunda açıklayınız.
   *İpucu: Kurtarma süresi ile kabul edilebilir veri kaybı ayrımını yapınız.*
3. Uygulama sunucularından özel alt ağdaki RDS veritabanına bağlanırken IAM yerine hangi ek katman mutlaka sınırlandırılmalıdır?
   *İpucu: Security Group kaynak-hedef kuralını düşününüz.*

---

## 7. Kanonik Kaynaklar

- **AWS Architecture Center**, *Disaster Recovery of Workloads on AWS* (Whitepaper).
- **Alex DeBrie**, *The DynamoDB Book* — Tek tablo (*Single-Table*) tasarımı ve erişim örüntüleri.
- **Martin Kleppmann**, *Designing Data-Intensive Applications* (O'Reilly).
