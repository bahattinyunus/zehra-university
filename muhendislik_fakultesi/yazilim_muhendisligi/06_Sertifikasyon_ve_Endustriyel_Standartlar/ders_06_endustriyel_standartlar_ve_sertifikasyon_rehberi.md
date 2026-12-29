[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Endüstriyel Standartlar, Kalite Güvencesi ve Sertifikasyon Rehberi
### *Yazılım Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi yönetemezsiniz; ancak yalnızca kolay ölçülebilir olanı yönetirseniz asıl önemli olanı bozarsınız.”* — **W. Edwards Deming** (uyarlama)

Bu modül, yazılım mühendisliği birikimini uluslararası gereksinim, kalite ve emniyet standartlarına (**ISO/IEC/IEEE 29148**, **ISO/IEC 25010**, **ISO/IEC/IEEE 12207**, **DO-178C**), küresel sertifikasyon programlarına (**ISTQB**, **iSAQB**, **AWS/CNCF**, **OWASP ASVS**) ve yüksek performanslı mühendislik organizasyonlarının teslimat metriklerine (**DORA**, **SRE SLI/SLO**) dönüştürür.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Gereksinim Mühendisliği** | **ISO/IEC/IEEE 29148** | ISO / IEC / IEEE | Paydaş/sistem gereksinimi yazımı, doğrulanabilirlik ve uçtan uca izlenebilirlik standardı. |
| **Yazılım Kalite Modeli** | **ISO/IEC 25010 (SQuaRE)** | ISO / IEC | İşlevsel uygunluk, güvenilirlik, güvenlik, sürdürülebilirlik ve taşınabilirlik kalite nitelikleri. |
| **Yaşam Döngüsü Süreçleri** | **ISO/IEC/IEEE 12207** | ISO / IEC / IEEE | Yazılım geliştirme, bakım, doğrulama ve yapılandırma yönetimi için küresel süreç standardı. |
| **Emniyet-Kritik Yazılım** | **DO-178C / IEC 61508 / ISO 26262** | RTCA / IEC / ISO | Havacılık (DAL A–E), endüstriyel otomasyon ve otomotivde fonksiyonel emniyet ve izlenebilirlik. |
| **Yazılım Mimarisi** | **iSAQB CPSA-F / CPSA-A** | iSAQB | Mimari tasarım, kalite gereksinimleri, dokümantasyon (arc42/C4) ve teknik borç yönetimi. |
| **Test ve Kalite Güvencesi** | **ISTQB CTFL / CTAL-TA** | ISTQB | Risk tabanlı test tasarımı, kara/beyaz kutu teknikleri, test otomasyonu ve kalite yönetimi. |
| **Bulut & DevOps Teslimat** | **AWS DevOps Engineer / CKA** | AWS / CNCF | Sürekli teslimat hatları, kod olarak altyapı, gözlemlenebilirlik ve Kubernetes operasyonları. |
| **Uygulama Güvenliği** | **OWASP ASVS & CSSLP** | OWASP / ISC2 | Güvenli yazılım geliştirme yaşam döngüsü (SSDLC), tehdit modelleme ve zafiyet doğrulama. |
| **Mühendislik Metrikleri** | **DORA & SRE SLI/SLO/Error Budget** | Google / DORA | Dağıtım sıklığı, değişiklik teslim süresi, değişiklik hata oranı ve ortalama kurtarma süresi. |

---

## 2. Örnek Sertifikasyon Sınav Planı (iSAQB CPSA-F + ISTQB CTFL Odaklı)

1. **Mimari Kavramlar ve Kalite Nitelikleri (%30):** İşlevsel olmayan gereksinimlerin (NFR) senaryolaştırılması, ISO/IEC 25010 ödünleşim analizi, ISO/IEC/IEEE 29148 gereksinim kalitesi ve arc42/C4 dokümantasyon standartları.
2. **Tasarım, Ayrıştırma ve Evrim (%25):** Alan güdümlü sınırlar, bağımlılık yönetimi, çapraz kesen ilgiler (logging, auth, caching) ve mimari uygunluk fonksiyonları (fitness functions).
3. **Test Stratejisi ve Doğrulama (%25):** Eşdeğerlik sınıfları, sınır değer analizi, karar tabloları, sözleşme ve özellik tabanlı test tasarımı.
4. **Güvenli Teslimat ve Operasyonel Olgunluk (%20):** OWASP ASVS doğrulama seviyeleri, SBOM/SLSA tedarik zinciri bütünlüğü, DORA metrikleri ve suçlamasız (blameless) olay analizi.

### DORA Performans Sınıfları Referansı

| Metrik | Elit (Elite) | Yüksek (High) | Düşük (Low) |
| :--- | :--- | :--- | :--- |
| **Dağıtım Sıklığı** | İsteğe bağlı (günde birden çok) | Haftada 1 – Ayda 1 | 6 ayda 1'den seyrek |
| **Değişiklik Teslim Süresi** | 1 saatten az | 1 gün – 1 hafta | 1 ay – 6 ay |
| **Değişiklik Hata Oranı (CFR)** | %0–5 | %5–15 | %40+ |
| **Ortalama Kurtarma (MTTR)** | 1 saatten az | 1 günden az | 1 hafta – 1 ay |

---

## 3. Çözümlü Mühendislik Vakası: SRE Hata Bütçesi (Error Budget) ve Yayın Dondurma Kararı

**Senaryo:** Bir ödeme API servisi için aylık erişilebilirlik (başarılı HTTP isteği oranı) **SLO = %99,95** olarak tanımlanmıştır. Servis 30 günlük dönemde toplam `N = 20.000.000` istek almıştır. İlk 18 günde meydana gelen bir veritabanı bağlantı havuzu hatası ve hatalı yapılandırma dağıtımı sonucu toplam `8.400` başarısız (5xx) istek oluşmuştur.

**Çözüm ve SRE Yönetişim Kararı:**

1. **Aylık Toplam Hata Bütçesi (İzin Verilen Başarısız İstek):**
   - `Hata Oranı İzni = 1 − 0,9995 = 0,0005` (`%0,05`)
   - `Bütçe_istek = 20.000.000 × 0,0005 = 10.000 başarısız istek`
   - (Zaman karşılığı: `30 gün × 24 saat × 60 dk × 0,0005 = 21,6 dakika/ay`)
2. **Tüketilen ve Kalan Hata Bütçesi (18. Gün Sonu):**
   - `Tüketilen = 8.400 / 10.000 = %84,0`
   - `Kalan = 10.000 − 8.400 = 1.600 başarısız istek` (`%16,0`)
3. **Yanma Hızı (Burn Rate) Değerlendirmesi:**
   - Sürenin `%60`'ı (`18/30`) geçtiği hâlde bütçenin **`%84`'ü** tüketilmiştir. Bu hızla (`8.400 / 18 = 466,7 hata/gün`) kalan 12 günde `5.600` hata daha oluşacak ve dönem sonunda toplam `14.000` hata ile **SLO ihlal edilecektir (`%99,93`)**.
4. **Mühendislik Kararı:** SRE ilkesine göre yüksek riskli yeni özellik dağıtımları geçici olarak **dondurulmalı (feature freeze)**; sprint kapasitesi bağlantı havuzu otomatik ölçekleme, canary/progressive rollout, otomatik rollback kapıları ve ISO/IEC 25010 güvenilirlik testlerine yönlendirilmelidir.

---

## 4. Üretim Kalitesi (Production-Grade) Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Portfolyo Kontrol Listesi
- [ ] **arc42 + ADR Mimari Dosyası:** Bir sistemin bağlamını, yapı taşlarını, çalışma zamanı senaryolarını ve en az 5 mimari kararını içeren eksiksiz teknik dokümantasyon.
- [ ] **DORA ve SLO Ölçüm Panosu:** Gerçek bir CI/CD boru hattından dağıtım sıklığı, değişiklik hata oranı ve hata bütçesi tüketimini hesaplayan otomatik pano.
- [ ] **Tehdit Modeli ve OWASP ASVS Denetimi:** STRIDE metodolojisiyle hazırlanmış tehdit modeli ve SAST/DAST/SCA taramalarının CI kapısına entegrasyonu.
- [ ] **Sözleşme ve Kaos Testi Paketi:** Servisler arası geriye dönük uyumluluğu doğrulayan sözleşme testleri ve bağımlılık arızasında zarif bozulma (graceful degradation) raporu.
- [ ] **İzlenebilirlik Matrisi (Traceability Matrix):** Gereksinim → Tasarım/ADR → Kod → Otomatik Test bağlantısını gösteren denetime hazır kayıt (ISO/IEC/IEEE 29148 uyumlu).

### Yazılım Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **L3–L4 (Giriş / Orta)** | Yazılım Mühendisi (SWE I/II) | Özellik geliştirme, temiz kod, kapsamlı test yazımı, kod inceleme ve küçük teknik tasarımlar. |
| **L5 (Kıdemli — Senior)** | Senior Software Engineer | Servis/modül mimarisi sahipliği, teknik tasarım dokümanları (RFC), kalite standartları ve mentorluk. |
| **L6 (Staff / Architect)** | Staff SWE / Solutions Architect | Çoklu takım sınırlarında mimari uyum, evrimsel geçiş yol haritaları ve organizasyonel teknik strateji. |
| **L7+ (Principal / VP Eng)** | Principal Engineer / Chief Architect | Şirket çapında platform vizyonu, emniyet/uyumluluk yönetişimi ve uzun vadeli mühendislik kültürü. |

---

## 5. Öz-Değerlendirme Soruları

1. ISO/IEC/IEEE 29148 standardına göre "Sistem hızlı olmalıdır" ifadesi neden geçerli bir gereksinim değildir? Test edilebilir biçimde yeniden yazınız.
2. ISO/IEC 25010 kalite modelinde *güvenlik* ile *kullanılabilirlik* ve *sürdürülebilirlik* ile *performans verimliliği* arasındaki tipik bir mimari ödünleşim örneği veriniz.
3. ISTQB kara kutu test tekniklerinden *sınır değer analizi*, basit *eşdeğerlik sınıfı bölümlemesinin* kaçırdığı hangi tipik kodlama hatasını yakalar?
4. DORA metriklerinden "Dağıtım Sıklığı" yüksek olmasına rağmen "Değişiklik Hata Oranı" da yüksekse bu ekibin CI/CD hattında hangi eksikliği gösterir?
5. Bir SLO hedefini `%99,9`'dan `%99,99`'a çıkarmak aylık izin verilen kesinti süresini ve altyapı mimari maliyetini nasıl değiştirir?

---

## Kaynakça

- **ISO/IEC/IEEE.** *ISO/IEC/IEEE 29148* (Gereksinim Mühendisliği), *ISO/IEC 25010* (SQuaRE Kalite Modeli) ve *ISO/IEC/IEEE 12207* (Yaşam Döngüsü).
- **ISTQB.** *Certified Tester Foundation Level (CTFL) v4.0 Syllabus*.
- **iSAQB.** *CPSA-F Curriculum — Certified Professional for Software Architecture*.
- **Beyer, B. ve ark.** *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly.
- **Forsgren, N., Humble, J. & Kim, G.** *Accelerate: The Science of Lean Software and DevOps*. IT Revolution.
- **OWASP.** *Application Security Verification Standard (ASVS)*.
