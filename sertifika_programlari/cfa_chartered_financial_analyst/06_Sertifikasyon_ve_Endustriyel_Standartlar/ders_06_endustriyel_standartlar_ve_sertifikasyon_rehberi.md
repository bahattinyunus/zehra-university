[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 CFA (Chartered Financial Analyst): Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *CFA (Chartered Financial Analyst) · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **CFA (Chartered Financial Analyst)** müfredatını küresel yatırım etiği ve performans raporlama standartlarıyla (**CFA Institute Code & Standards**, **GIPS**), uluslararası muhasebe/risk çerçeveleriyle (**IFRS/US GAAP**, **Basel III/IV**) ve sınav-odaklı **Level I–III** yetkinlik portfolyosuna dönüştürmek amacıyla hazırlanmıştır. CFA unvanı; **3 sınav seviyesi**, en az **4.000 saatlik (asgari 36 ay) ilgili profesyonel deneyim**, **2–3 referans mektubu** ve **Pratik Beceri Modüllerinin (PSM)** tamamlanmasını gerektirir.

---

## 1. Küresel Standartlar, CFA Sınav Mimarisi ve İlgili Sertifikasyonlar

| Kategori | Standart / Sınav / Modül | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **CFA Level I** | **Yatırım Araçları & Kavram Temelleri** | CFA Institute | 10 konu alanı, 180 çoktan seçmeli soru (2 oturum × 135 dk) + 1 zorunlu PSM modülü. |
| **CFA Level II** | **Varlık Değerleme & Uygulama** | CFA Institute | Vaka setleri (*vignette / item set*), 88 soru + 1 PSM; derin DCF, FSA ve türev değerleme. |
| **CFA Level III** | **Portföy Yönetimi & Kurumsal/Bireysel IPS** | CFA Institute | Yapılandırılmış açık uçlu (*essay*) + vaka seti; Uzmanlık yolu seçimi + 1 PSM. |
| **Etik & Meslek Standardı** | **Code of Ethics & 7 Standards** | CFA Institute | I–VII standartları (bağımsızlık, maddi gizli bilgi yasağı, dürüst sunum, yükümlülükler). |
| **Performans Sunumu** | **GIPS® (Global Investment Performance)** | CFA Institute | Yatırım firmaları için adil temsil ve tam açıklama esaslı tarihsel getiri standardı. |
| **Finansal Raporlama** | **IFRS / US GAAP / TFRS** | IASB / FASB / KGK | Gelir tanıma, kiralama (IFRS 16), konsolidasyon ve finansal araçlar (IFRS 9). |
| **Bankacılık & Risk** | **Basel III/IV · FRM® (GARP)** | BCBS / GARP | Sermaye yeterliliği, likidite oranları (LCR/NSFR) ve kantitatif risk yönetimi. |

---

## 2. CFA Level I / II / III Konu Ağırlıkları ve Sınav Hazırlık Planı

1. **Etik ve Mesleki Standartlar (%15–20 Level I, %10–15 Level II–III):** Tüm seviyelerde sınırda kalan adaylar için belirleyici (*ethics adjustment*) alan; günlük 20 dakikalık vaka tekrarı.
2. **Finansal Tablo Analizi – FSA & Kurumsal İhraççılar (%17–24):** Nakit akışı kalitesi, oran analizi, sermaye yapısı, WACC ve kurumsal yönetişim.
3. **Hisse, Sabit Getirili, Türev ve Alternatif Yatırımlar (%35–45):** DCF/DDM/FCFF, tahvil durasyon/konveksite, opsiyon fiyatlama (BSM/Binom) ve özel sermaye.
4. **Kantitatif Yöntemler, İktisat ve Portföy Yönetimi (%25–35):** Zaman değeri, hipotez testi, regresyon, makro politika, IPS ve risk bütçelemesi (en az 300 saat/seviye çalışma planı).

---

## 3. Çözümlü Uygulamalı Vaka: Tahvil Fiyat Değişimi (Durasyon + Konveksite) ve FCFF

**Bölüm A – Sabit Getirili Menkul Kıymet Risk Hesabı:**
Bir kurumsal tahvilin mevcut fiyatı `1.000 USD`, Modifiye Durasyonu $D_{\text{mod}} = 6{,}20$ ve Konveksitesi $\text{Conv} = 48{,}0$'dır. Piyasa faiz oranı aniden **`+100 baz puan`** ($\Delta y = +0{,}01$) yükselirse tahvil fiyatındaki yaklaşık yüzde değişim nedir?

$$\frac{\Delta P}{P} \approx -D_{\text{mod}}\,\Delta y + \frac{1}{2}\,\text{Conv}\,(\Delta y)^2$$
$$\frac{\Delta P}{P} \approx -(6{,}20)(0{,}01) + \frac{1}{2}(48{,}0)(0{,}01)^2 = -0{,}0620 + 0{,}0024 = \mathbf{-0{,}0596\; (-\%5{,}96)}$$

**Tahmini yeni fiyat:** $1.000 \times (1 - 0{,}0596) = \mathbf{940{,}40\text{ USD}}$. Konveksite düzeltmesi ihmal edilseydi zarar `-6,20%` (`938,00 USD`) olarak abartılı tahmin edilmiş olurdu.

**Bölüm B – Serbest Nakit Akışı (FCFF) Hızlı Hesabı:**
Bir şirketin Vergi Öncesi Faaliyet Kârı ($\text{EBIT}$) `120M USD`, etkin vergi oranı `t = %25`, amortisman ve itfa (`NCC`) `30M USD`, sabit sermaye yatırımı (`FCInv`) `40M USD` ve net işletme sermayesi artışı (`WCInv`) `10M USD` olsun:
$$\text{FCFF} = \text{EBIT}(1 - t) + \text{NCC} - \text{FCInv} - \text{WCInv}$$
$$\text{FCFF} = 120(0{,}75) + 30 - 40 - 10 = 90 + 30 - 50 = \mathbf{70\text{M USD}}$$

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Şirket Değerleme Dosyası (Equity Research Report):** CFA Research Challenge formatında FCFF/DCF, çarpan analizi ve duyarlılık matrisi.
- [ ] **Sabit Getirili Risk Modeli:** Getiri eğrisi şoklarına göre durasyon/konveksite tablosu.
- [ ] **IPS (Investment Policy Statement) Taslağı:** RRTTLLU (*Return, Risk, Time, Taxes, Liquidity, Legal, Unique*) çerçeveli örnek belge.
- [ ] **Etik Vaka Özeti & PSM Sertifikası:** Finansal modelleme veya Python pratik modül çıktısı.
- [ ] **Çalışma Saati & Mock Skor Günlüğü:** Seviye başına minimum 300 saat ve `%70+` deneme ortalaması takibi.

---

## 5. CFA Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4 / L1 Adayı)** | Junior Equity / Credit / Financial Analyst | Finansal veri derleme, oran analizi ve değerleme tablosu bakımı. |
| **Kıdemli (L5 / L2–L3 Geçmiş)** | Senior Research Analyst / Risk Specialist | Bağımsız şirket raporu, tahvil/türev analizi ve yatırım komitesi sunumu. |
| **Lider (L6 / CFA Charterholder)** | Portfolio Manager / VP Corporate Finance | Varlık tahsisi, GIPS uyumlu performans yönetimi ve risk bütçelemesi. |
| **Üst Düzey (L7+)** | CIO / CFO / Managing Director | Kurumsal yatırım stratejisi, sermaye yönetimi ve yönetim kurulu sorumluluğu. |

---

## 6. Öz Değerlendirme Soruları

1. **CFA Institute Etik Standartları Madde II(A) uyarınca 'maddi ve kamuya açıklanmamış bilgi' (*material nonpublic information*) kavramı mozaik teorisi (*mosaic theory*) ile nasıl ayırt edilir?**
2. **FCFF ile FCFE arasındaki temel fark nedir ve borçlanma oranı yüksek/değişken bir şirkette neden genellikle FCFF tercih edilir?**
3. **Faiz oranlarında büyük sıçramalar yaşandığında yalnızca modifiye durasyon kullanmak tahvil fiyatını neden sistematik olarak olduğundan düşük tahmin eder?**
4. **GIPS uyumluluğunda 'composite' (bileşik portföy) oluşturma kuralının seçicilik (*cherry-picking*) önyargısını nasıl engellediğini açıklayınız.**
5. **CFA Level III'te kurumsal ve bireysel yatırımcı IPS dokümanları arasındaki vergi, likidite ve zaman ufku farklarını özetleyiniz.**

---

## Kaynakça

- CFA Institute. (2024). *CFA Program Curriculum (Levels I–III)*.
- CFA Institute. (2024). *Standards of Practice Handbook* (12th ed.).
- CFA Institute. (2020). *Global Investment Performance Standards (GIPS®) for Firms*.
- Pinto, J. E., Henry, E., Robinson, T. R., & Stowe, J. D. (2020). *Equity Asset Valuation* (4th ed.). Wiley.
- Fabozzi, F. J. (2021). *Bond Markets, Analysis, and Strategies* (10th ed.). MIT Press.
