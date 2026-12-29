[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 İleri Siber Güvenlik Uzmanlığı, Sıfır Güven ve Savunma Mimarisi Tasarımı

### *Siber Güvenlik Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“İhlali varsay, her erişimi doğrula ve etki yarıçapını tasarım aşamasında sınırla.”* — **NIST SP 800-207 (Zero Trust Architecture)**

Bu modül, ileri siber güvenlik mühendisliğinde teorik savunma kavramlarını uluslararası standartlara (**NIST SP 800-53 Rev. 5**, **NIST SP 800-207**, **MITRE ATT&CK**, **SLSA**, **ISO/IEC 27001:2022**), ölçülebilir tespit/müdahale metriklerine ve uçtan uca doğrulanabilir bir savunma mimarisi bitirme projesine dönüştürmek üzere hazırlanmıştır.

---

## 1. İleri Uzmanlık İzlekleri (Specialization Tracks)

Kademe 03 öğrencisi, çağdaş tehdit ortamına yanıt verebilmek için aşağıdaki üç uzmanlık alanından birinde derinlemesine sistem tasarımı gerçekleştirir:

1. **Kırmızı–Mavi–Mor Takım Mühendisliği (Offensive & Detection Engineering):** Saldırı simülasyonu, MITRE ATT&CK tabanlı tespit kuralları (Sigma / YARA), bellek içi tehdit avcılığı (threat hunting) ve otomatik olay müdahalesi (SOAR).
2. **Sıfır Güven Mimarisi (Zero Trust) ve Bulut Güvenliği:** SPIFFE/SPIRE ile iş yükü kimliği, hizmet ağı düzeyinde mTLS, politika-olarak-kod (OPA/Rego), yazılım tedarik zinciri güvenliği (SBOM, SLSA, Sigstore) ve Kubernetes sertleştirme.
3. **Çekirdek Gözlemlenebilirliği ve eBPF Tabanlı Çalışma Zamanı Güvenliği:** Linux çekirdeğinde sistem çağrısı (syscall) izleme, eBPF/LSM ile düşük gecikmeli çalışma zamanı politikaları (Cilium/Tetragon), konteyner kaçış tespiti.

<!-- uaos:gorsel -->
![Açık anahtarlı şifreleme](../../../assets/lessons/public_key_cryptography.webp)

> **🔎 Kavram Odağı · Açık anahtarlı şifreleme** — Açık anahtarlı şifreleme, şifre ve deşifre işlemleri için farklı anahtarların kullanıldığı bir şifreleme sistemidir. Haberleşen taraflardan her birinde birer çift anahtar bulunur. Bu anahtar çiftlerini oluşturan anahtarlardan biri gizli anahtar diğeri açık (gizli olmayan) anahtardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/A%C3%A7%C4%B1k_anahtarl%C4%B1_%C5%9Fifreleme)
>
> *Görsel: Chggr · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Public_Key_Cryptography_-_Confodentiality.png)*
<!-- /uaos:gorsel -->

---

## 2. Küresel Savunma Standartları ve Mimari Ödünleşim Matrisi

### Referans Güvenlik Çerçeveleri

| Çerçeve / Standart | Düzenleyici Kurum | Proje Tasarımındaki Doğrudan Karşılığı |
| :--- | :--- | :--- |
| **NIST SP 800-53 Rev. 5** | NIST | Erişim kontrolü (AC), denetim/kayıt (AU), sistem bütünlüğü (SI) ve olay müdahale (IR) kontrol kataloğu. |
| **NIST SP 800-207** | NIST | Sıfır Güven mimarisi bileşenleri: Politika Karar Noktası (PDP/PA/PE) ve Politika Uygulama Noktası (PEP). |
| **MITRE ATT&CK Enterprise** | MITRE | Saldırgan taktik-teknik (TTP) eşlemesi, tespit kapsamı analizi ve mor takım tatbikat senaryoları. |
| **SLSA v1.0 & CycloneDX/SPDX** | OpenSSF / OWASP / LF | Yazılım tedarik zinciri seviyeleri (Level 1–3), imzalı derleme kökeni (provenance) ve SBOM envanteri. |
| **ISO/IEC 27001:2022 & KVKK** | ISO / KVKK Kurumu | Bilgi güvenliği yönetim sistemi (BGYS), risk işleme ve Türkiye kişisel veri koruma uyumu. |
| **OWASP ASVS v4.0 / K8s CIS** | OWASP / CIS | Uygulama doğrulama seviyeleri (L1–L3) ve Kubernetes küme sertleştirme kıyaslama noktaları. |

### Güvenlik Mimarisi Ödünleşim (Trade-off) Matrisi

| Mimari Yaklaşım | Koruma Derinliği | İşlem / Gecikme Maliyeti | Operasyonel Karmaşıklık | En Uygun Senaryo |
| :--- | :---: | :---: | :---: | :--- |
| **Çevre Güvenliği (Perimeter Firewall)** | Düşük (yanal harekete açık) | Çok Düşük | Düşük | Eski monolitik iç ağlar için temel ilk katman |
| **Sıfır Güven + mTLS (Service Mesh)** | Yüksek | Orta (el sıkışma/proxy) | Yüksek | Mikroservisler, çoklu bulut ve kritik finans sistemleri |
| **eBPF Çalışma Zamanı Koruması** | Çok Yüksek (çekirdek düzeyi) | Çok Düşük (<%2 CPU) | Orta–Yüksek | Kubernetes kümeleri, konteyner kaçış ve rootkit tespiti |
| **Donanım İzolasyonu (MicroVM / Confidential Computing)** | Çok Yüksek | Orta–Yüksek | Yüksek | Çok kiracılı (multi-tenant) güvenilmeyen kod çalıştırma |
| **Uygulama İçi RASP / WAF** | Orta | Düşük–Orta | Düşük–Orta | Hızlı yama öncesi geçici sanal yama (virtual patching) |

---

## 3. Uçtan Uca Bitirme Projesi (Capstone) Mimarisi

Bitirme projesi, gerçekçi bir kurumsal mikroservis ortamını tehdit modelleme, sertleştirme, tespit ve doğrulama döngüsüyle uçtan uca güvence altına alır:

```mermaid
flowchart TD
    TM["1. STRIDE Tehdit Modeli & Varlık Envanteri"] --> ZT["2. Sıfır Güven & mTLS / OPA Politikaları"]
    ZT --> EBPF["3. eBPF Çalışma Zamanı İzleme & Sigma Kuralları"]
    EBPF --> PURPLE["4. Mor Takım Saldırı Simülasyonu (ATT&CK)"]
    PURPLE --> METRIC["5. Tespit Kapsamı (MTTD/MTTR) & Kapanış Raporu"]
```

### Zorunlu Proje Çıktıları
- **Biçimsel Tehdit Modeli:** Veri akış diyagramı (DFD), STRIDE matrisi ve NIST SP 800-53 kontrollerine eşlenmiş önceliklendirilmiş risk azaltım planı.
- **Kod Olarak Güvenlik (Security-as-Code):** Terraform/Helm/OPA politikaları, CI hattında SAST/SCA/SBOM (CycloneDX) denetimi ve Sigstore/Cosign imaj imzalama.
- **Tespit ve Doğrulama Paketi:** En az 5 MITRE ATT&CK tekniği için tekrarlanabilir mor takım testi, üretilen telemetri kayıtları ve yanlış pozitif oranı analizi.

---

## 4. Çözümlü Mühendislik Vakası: Bir Kubernetes Mikroservisinde ATT&CK Kapsam ve MTTD/MTTR Analizi

**Senaryo:** Bir finans mikroservis kümesinde 4 kritik saldırı zinciri adımı mor takım testiyle simüle edilmiştir:
1. `T1190` (Genel erişime açık uygulamada zafiyet istismarı)
2. `T1611` (Konteynerden ana makineye kaçış girişimi)
3. `T1552.007` (Konteyner API / bulut metadata kimlik bilgisi hırsızlığı)
4. `T1046` (Küme içi yanal ağ taraması)

Uygulama öncesi yalnızca çevre güvenlik duvarı ve standart uygulama günlükleri varken 4 tekniğin yalnızca 1'i (`T1190`) 48 dakikada tespit edilebilmişti. Sertleştirme sonrasında **eBPF/Tetragon + Cilium L7 ağ politikası + mTLS/SPIFFE + Sigma/SIEM** devreye alınarak test tekrarlanmıştır:

| ATT&CK Tekniği | Önleyici Kontrol (NIST 800-53) | Tespit Kaynağı | Yeni Tespit Süresi (TTD) | Yeni Yanıt Süresi (TTR) |
| :--- | :--- | :--- | :---: | :---: |
| `T1190` | SI-10, WAF + SAST/DAST | WAF + API Gateway log | 1,5 dk | 4 dk (otomatik blok) |
| `T1611` | AC-6, Seccomp/Drop Capabilities | eBPF/Tetragon syscall | 0,4 dk | 1 dk (pod izolasyon) |
| `T1552.007` | IA-2, IMDSv2 + Kısa Ömürlü SPIFFE | Cilium DNS/HTTP flow | 0,8 dk | 2 dk (token iptal) |
| `T1046` | SC-7, Zero Trust Default-Deny | Ağ akış telemetrisi | 1,3 dk | 3 dk (ağ karantina) |

**Sayısal İyileşme Değerlendirmesi:**
- **ATT&CK Tespit Kapsamı:** `%25 (1/4)` → **`%100 (4/4)`**
- **Ortalama Tespit Süresi (MTTD):** `(1,5 + 0,4 + 0,8 + 1,3) / 4 = 1,0 dakika` (önceki `48 dk` değerine göre **%97,9 iyileşme**)
- **Ortalama Müdahale/Sınırlama Süresi (MTTR):** `(4 + 1 + 2 + 3) / 4 = 2,5 dakika`
- **Mühendislik Kararı:** En kritik kazanım, önleme başarısız olsa bile `T1611` ve `T1552.007` gibi yanal hareket/yetki yükseltme adımlarının **dakika altında** yakalanıp pod düzeyinde otomatik sınırlandırılmasıdır. Yanlış pozitif oranını düşürmek için Sigma kuralları 14 günlük normal trafik taban çizgisiyle (baseline) ayarlanmalıdır.

---

## 5. Bitirme Projesi Değerlendirme Rubriği ve Öz-Değerlendirme Soruları

### Değerlendirme Rubriği

| Değerlendirme Ölçütü | Ağırlık | Mükemmel (90–100) | Geliştirilmeli (<60) |
| :--- | :---: | :--- | :--- |
| **Tehdit Modelleme ve Risk Analizi** | %20 | Kapsamlı DFD, gerçekçi saldırgan modeli, NIST eşlemesi | Yüzeysel veya genel geçer risk listesi |
| **Mimari Sertleştirme ve En Az Yetki** | %25 | Doğrulanmış mTLS/IAM/ağ politikaları, tekrarlanabilir IaC | Manuel ve belgelenmemiş yapılandırma |
| **Tespit Mühendisliği ve Gözlemlenebilirlik** | %25 | Düşük gürültülü kurallar, ATT&CK eşlemesi, kanıtlı alarmlar | Yalnızca varsayılan günlük toplama |
| **Saldırı Simülasyonu ve Doğrulama** | %15 | Kontrollü mor takım testleri, ölçülmüş MTTD/MTTR | Savunma kontrollerinin test edilmemesi |
| **Teknik Rapor ve Olay Playbook'u** | %15 | Uygulanabilir müdahale kılavuzu ve mimari karar kayıtları | Eksik veya belirsiz belgeleme |

### Öz-Değerlendirme Soruları
1. NIST SP 800-207 Sıfır Güven mimarisinde Politika Karar Noktası (PDP) ile Politika Uygulama Noktası (PEP) arasındaki ayrım neden ihlal yarıçapını sınırlar?
2. Bir Kubernetes kümesinde konteyner kaçışı (`T1611`) tespitinde klasik ajan tabanlı kullanıcı alanı (userspace) izleme yerine eBPF/LSM kullanılmasının performans ve güvenlik avantajı nedir?
3. SLSA tedarik zinciri güvenliğinde yalnızca SBOM üretmek neden yeterli değildir; kriptografik imaj imzalama ve derleme kökeni (provenance) hangi saldırıyı önler?
4. Mor takım testlerinde MTTD değerinin çok düşük olmasına rağmen yanlış pozitif (false positive) oranı yüksekse SOC operasyonları bu durumdan nasıl etkilenir?
5. Bir web mikroservisinde mTLS etkinleştirildiğinde hangi saldırı sınıfları engellenir, hangileri (ör. uygulama katmanı SQLi/IDOR) ayrıca ele alınmalıdır?

---

## Kaynakça

- **NIST.** *SP 800-207: Zero Trust Architecture* ve *SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations*.
- **MITRE.** *ATT&CK Enterprise Matrix* (Tactics, Techniques, and Procedures).
- **OpenSSF.** *SLSA (Supply-chain Levels for Software Artifacts) v1.0* ve *Sigstore* dokümantasyonu.
- **OWASP.** *Application Security Verification Standard (ASVS) v4.0.3*.
- **ISO/IEC.** *ISO/IEC 27001:2022: Information security, cybersecurity and privacy protection*.
- **Shostack, A.** *Threat Modeling: Designing for Security*. Wiley.
