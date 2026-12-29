[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Bilişim Sistemleri Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Bilişim Sistemleri Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Kurumsal bilişim sistemlerinde mükemmellik; teknoloji yığınını büyütmekte değil, yönetişim, hizmet sürekliliği ve ölçülebilir iş değeri arasındaki mimari dengeyi korumaktadır.”*

Bu modül, **Bilişim Sistemleri Mühendisliği** (kurumsal mimari, ERP/veri ambarı, BT hizmet yönetimi, bilgi güvenliği ve bulut dönüşümü) alanındaki yetkinlikleri küresel COBIT, ITIL, TOGAF, ISO/IEC 27001/20000 ve KVKK/GDPR denetim çerçeveleriyle birleştirir.

---

## 1. Küresel Kurumsal BT Standartları ve Sertifikasyon Matrisi

| Kategori | Standart / Çerçeve / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **BT Yönetişimi** | **COBIT 2019** | ISACA | Kurumsal hedeflerle BT süreçlerinin hizalanması, risk optimizasyonu ve denetim. |
| **BT Hizmet Yönetimi** | **ITIL 4 & ISO/IEC 20000-1** | PeopleCert / ISO | Olay, problem, değişiklik yönetimi ve SLA odaklı hizmet değer sistemi. |
| **Kurumsal Mimari** | **TOGAF 10 (ADM)** | The Open Group | İş, veri, uygulama ve teknoloji mimarilerinin uçtan uca dönüşüm çerçevesi. |
| **Bilgi Güvenliği** | **ISO/IEC 27001:2022 & NIST CSF 2.0** | ISO / NIST | Risk tabanlı BGYS, Ek-A kontrolleri ve sürekli denetim olgunluğu. |
| **BT Denetim Sertifikaları** | **CISA · CISM · CRISC** | ISACA | Bilgi sistemleri denetimi, güvenlik yöneticiliği ve kurumsal BT risk yönetimi. |
| **İş Sürekliliği** | **ISO 22301** | ISO | Felaket kurtarma (DR), RTO/RPO hedefleri ve kriz tatbikatları. |
| **Veri Yönetimi & Gizlilik** | **DAMA-DMBOK · ISO 27701 · KVKK/GDPR** | DAMA / ISO | Ana veri (MDM), veri kalitesi, kişisel veri envanteri ve saklama/imha politikası. |
| **Bulut & Proje Yönetimi** | **AWS SAA / AZ-305 · PMP** | AWS / Microsoft / PMI | Yüksek erişilebilirlikli hibrit mimari, FinOps ve dönüşüm portfolyo yönetimi. |

---

## 2. Sertifikasyon, Denetim ve Kurumsal Mimari Odak Alanları

1. **Kurumsal Mimari ve Entegrasyon (%25):** TOGAF ADM fazları, ERP–CRM–BI–IoT API geçitleri, tek doğruluk kaynağı (SSOT) veri sözlüğü ve teknik borç değerlendirmesi.
2. **Hizmet Seviyesi ve Süreklilik Mühendisliği (%25):** SLA/SLO/SLI hiyerarşisi, hata bütçesi (*error budget*), RTO/RPO analizi ve aktif-aktif / aktif-pasif yedeklilik mimarisi.
3. **Bilgi Güvenliği, Denetim ve Uyum (%30):** ISO 27001 Ek-A kontrolleri, görevler ayrılığı (SoD), rol tabanlı erişim (RBAC), yıllık sızma testi ve KVKK VERBİS uyumluluğu.
4. **FinOps ve BT Değer Yönetimi (%20):** Toplam sahip olma maliyeti (TCO), yatırım getirisi (ROI), bulut kaynak boyutlandırma ve lisans optimizasyonu.

---

## 3. Çözümlü Mühendislik Vakası: Seri/Paralel Sistem Erişilebilirliği ve Kesinti Maliyeti (SLA) Analizi

**Senaryo:** Bir e-ticaret kurumunun kritik sipariş hattı seri bağlı üç alt sistemden oluşmaktadır: API Ağ Geçidi ($A_1 = 0{,}9995$), ERP/Stok Servisi ($A_2 = 0{,}9980$) ve Ödeme Köprüsü ($A_3 = 0{,}9990$). Kurumun müşterilerine taahhüt ettiği yıllık erişilebilirlik hedefi `%99,90` (maksimum **8,76 saat/yıl** kesinti) olup plansız kesintinin ortalama saatlik gelir kaybı `45.000 USD/saat`'tir. Yönetim, darboğaz olan ERP/Stok servisine aktif-aktif yedekleme (ikinci bağımsız düğüm) eklemenin yıllık `120.000 USD` ek maliyetini onaylayıp onaylamama kararı verecektir.

**Çözüm:**

1. **Mevcut Seri Sistem Erişilebilirliği ($A_{\text{mevcut}}$):**
   $$A_{\text{mevcut}} = A_1 \times A_2 \times A_3 = 0{,}9995 \times 0{,}9980 \times 0{,}9990 \approx \mathbf{0{,}99650\ (\%99{,}65)}$$
   - Yıllık beklenen kesinti (8.760 saat/yıl):
     $$D_{\text{mevcut}} = 8\,760 \times (1 - 0{,}99650) = \mathbf{30{,}66\ \text{saat/yıl}}$$
   - SLA hedefi (`8,76 saat/yıl`) ciddi biçimde aşılmaktadır; yıllık beklenen kesinti maliyeti: $30{,}66 \times 45\,000 = \mathbf{1\,379\,700\ \text{USD/yıl}}$.

2. **ERP Servisine Paralel Yedekleme Sonrası ($A_{2,\text{yeni}}$):**
   $$A_{2,\text{yeni}} = 1 - (1 - 0{,}9980)^2 = 1 - 0{,}000004 = \mathbf{0{,}999996}$$
   - Yeni uçtan uca erişilebilirlik:
     $$A_{\text{yeni}} = 0{,}9995 \times 0{,}999996 \times 0{,}9990 \approx \mathbf{0{,}99850\ (\%99{,}85)}$$
   - Yeni yıllık beklenen kesinti: $8\,760 \times (1 - 0{,}99850) = \mathbf{13{,}14\ \text{saat/yıl}}$.
   - Önlenen kesinti süresi: $30{,}66 - 13{,}14 = \mathbf{17{,}52\ \text{saat/yıl}}$.

3. **Finansal ROI ve Mimari Karar:**
   - Yıllık önlenen kayıp: $17{,}52 \times 45\,000 = \mathbf{788\,400\ \text{USD/yıl}}$.
   - Net yıllık kazanç: $788\,400 - 120\,000 = \mathbf{668\,400\ \text{USD/yıl}}$ (ROI ≈ **%557**).
   - **Ancak** `%99,90` SLA hedefine hâlâ ulaşılamamıştır (`%99,85 < %99,90`). Bu nedenle ikinci fazda Ödeme Köprüsüne çoklu sağlayıcı yedekliliği ($A_3 \to 0{,}999999$) eklendiğinde $A_{\text{son}} \approx \mathbf{0{,}99950}$ (**4,4 saat/yıl**) ile SLA hedefi güvenle aşılır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **TOGAF / ArchiMate Kurumsal Mimari Modeli:** İş süreci, veri akışı, uygulama ve altyapı katmanlarının bütünleşik diyagramı.
- [ ] **ISO 27001 Risk Değerlendirme ve SoA (Uygulanabilirlik Bildirgesi):** Varlık envanteri, etki/olasılık skoru ve Ek-A eşleştirmesi.
- [ ] **ITIL 4 Hizmet Kataloğu & ISO 22301 BIA Föyü:** RTO/RPO matrisi, eskale prosedürü ve felaket kurtarma test raporu.
- [ ] **KVKK / DAMA Veri Yönetişimi Envanteri:** Kişisel veri işleme amacı, saklama süresi ve kalite kuralları (KPI'lar).

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Sistem Analisti / BT Uyum Uzmanı | Gereksinim analizi, SLA takibi, erişim gözden geçirme ve süreç dokümantasyonu. |
| **Kıdemli (L5)** | Senior Enterprise / Security Analyst | ISO 27001/ITIL dönüşümü, ERP entegrasyon mimarisi ve risk azaltım yönetimi. |
| **Kurmay (L6)** | Enterprise Architect / BT Denetim Lideri | TOGAF yol haritası, COBIT yönetişimi, CISA/CISM denetimleri ve bütçe sahipliği. |
| **Üst Düzey (L7+)** | CIO / CISO / Dijital Dönüşüm Direktörü | Kurum çapında bilgi stratejisi, siber dayanıklılık ve yönetim kurulu raporlaması. |

---

## 5. Öz-Değerlendirme Soruları

1. COBIT 2019 yönetişim çerçevesinde "Yönetişim" (Governance – EDM) ile "Yönetim" (Management – APO, BAI, DSS, MEA) arasındaki temel sorumluluk ayrımı nedir?
2. ISO 22301 kapsamında bir finans kurumunun çekirdek bankacılık sistemi için belirlediği `RTO = 1 saat` ve `RPO = 5 dakika` hedefleri teknik altyapıda hangi yedekleme mimarisini gerektirir?
3. Yukarıdaki vakada API Ağ Geçidine ($A_1$) ek olarak aktif-aktif yedeklilik eklenip $A_1 = 0{,}999999$ yapıldığında (Ödeme köprüsü tekil $0{,}9990$ kalsa bile) sistem `%99,90` SLA hedefini tutturabilir mi? Hesaplayarak gösteriniz.
4. ISO/IEC 27001:2022 güncellemesiyle öne çıkan tehdit istihbaratı, bulut hizmetleri güvenliği ve veri maskeleme kontrolleri kurumsal denetimde nasıl kanıtlanır?
5. Bir ERP geçiş projesinde "Görevler Ayrılığı" (Segregation of Duties – SoD) ilkesinin ihlali (ör. aynı kullanıcının hem tedarikçi açıp hem ödeme onayı vermesi) neden kritik bir CISA denetim bulgusudur?

---

## Kaynakça

1. ISACA. (2018). *COBIT 2019 Framework: Introduction and Methodology*.
2. AXELOS / PeopleCert. (2019). *ITIL Foundation: ITIL 4 Edition*.
3. The Open Group. (2022). *The TOGAF Standard, 10th Edition*.
4. ISO/IEC. (2022). *ISO/IEC 27001:2022 – Information security management systems*.
5. ISO. (2019). *ISO 22301: Security and resilience – Business continuity management systems*.
6. DAMA International. (2017). *DAMA-DMBOK: Data Management Body of Knowledge* (2nd ed.).
