[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sigortacılık ve Risk Yönetimi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sigortacılık ve Risk Yönetimi · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Sigortacılık ve Risk Yönetimi** lisans birikimini; **Solvency II** sermaye yeterliliği ve **IFRS 17** sigorta sözleşmeleri muhasebesi, **SEGEM** ulusal teknik personel yeterlilikleri, **CII / CPCU / Aktüerya (SOA/IAA)** uluslararası sertifikasyonları ile kurumsal risk yönetimi (**ISO 31000 / COSO ERM**) çerçevesine dönüştürür.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

Sigorta, reasürans ve kurumsal risk yönetimi sektörü; yüksek düzenleyici denetim altında aktüeryal doğruluk, ödeme gücü sermayesi ve şeffaf hasar raporlama standartlarına tabidir.

| Kategori | Standart / Sertifikasyon | Yetkili Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Teknik Yetki** | **SEGEM Teknik Personel / Eksper / Aktüerlik** | SEGEM / SEDDK | *5684 sayılı Sigortacılık Kanunu* kapsamında acente/broker teknik personeli, sigorta eksperliği ve resmi aktüerya sicili sınavlarıdır. |
| **Ödeme Gücü & Sermaye** | **Solvency II (Pillar 1–3) & SEDDK Yönetmeliği** | EIOPA / SEDDK | Sigorta ve reasürans şirketlerinde SCR/MCR sermaye yeterliliği, ORSA (Öz Risk ve Ödeme Gücü Değerlendirmesi) ve kamuya açıklama kurallarıdır. |
| **Muhasebe & Raporlama** | **IFRS 17 / TFRS 17 (Sigorta Sözleşmeleri)** | IASB / KGK | Gelecek nakit akışları, iskonto oranı, Risk Düzeltmesi (RA) ve Sözleşmeye Dayalı Hizmet Marjı (CSM) ile küresel karşılaştırılabilir bilanço standardıdır. |
| **Uluslararası Sigorta Lisansı** | **CII (ACII/FCII) & The Institutes (CPCU / ARM)** | CII (İngiltere) / ABD | Underwriting, hasar, reasürans ve kurumsal risk yönetiminde dünya çapında tanınan profesyonel yeterlilik unvanlarıdır. |
| **Aktüerya Sertifikasyonu** | **SOA / CAS / IFoA (IAA Uyumlu)** | SOA / CAS / IFoA | Hayat, sağlık, hayat-dışı fiyatlama, IBNR (gerçekleşmiş fakat raporlanmamış hasar) karşılığı ve stokastik rezerv modellemesidir. |
| **Kurumsal Risk Yönetimi** | **ISO 31000 / COSO ERM** | ISO / COSO | Stratejik, operasyonel, siber ve iklim risklerinin tanımlanması, risk iştahı (risk appetite) ve üçlü savunma hattı yönetimidir. |
| **Katastrofik & Tarım Riski** | **DASK / TARSİM / Katastrof Modelleme (RMS/AIR)** | DASK / TARSİM / SEDDK | Deprem ve tarım sigortalarında zorunlu/devlet destekli havuzlar ve olasılıksal hasar aşım eğrileri (EP curve, 1/200 yıl VaR) modellemesidir. |

---

## 2. Sınav, Teknik Fiyatlama ve Risk Yetkinlik Planı

SEGEM, aktüerya ön sınavları ve CII/ARM sertifikasyonu için önerilen yetkinlik dağılımı:

1. **Sigorta Mevzuatı, Hukuk ve Sözleşme (%25):** 5684 sayılı Kanun, TTK 6. Kitap (Sigorta Hukuku), riziko ihbarı, halefiyet, koasürans ve hasar tespiti.
2. **Aktüerya, Fiyatlama ve Rezerv (%30):** Frekans-şiddet (Poisson/Gamma) dağılımları, saf/brüt prim hesabı, Chain-Ladder ile IBNR ve bileşik oran analizi.
3. **Solvency II, IFRS 17 ve Reasürans (%25):** SCR/MCR modülleri, oransal (Kota-Par / Eksedan) ve oransal olmayan (XL/XOL) reasürans yapısı, CSM itfası.
4. **ERM, Siber ve İklim Riski (%20):** ISO 31000 risk matrisi, VaR/TVaR metrikleri, iş sürekliliği (ISO 22301) ve parametrik sigorta ürünleri.

---

## 3. Çözümlü Uygulama Vakası: Hayat-Dışı Sigorta Şirketinde Bileşik Oran ve Solvency II SCR Stres Testi

**Senaryo:** Bir hayat-dışı sigorta şirketinin yıllık **net kazanılmış primi 200M TL**, **gerçekleşen net hasarları 136M TL** (IBNR değişimi dahil) ve **net komisyon + operasyon giderleri 54M TL**'dir. Şirketin düzenleyici **Uygun Öz Kaynakları (Eligible Own Funds) 112M TL**, **Gerekli Ödeme Gücü Sermayesi (SCR) 80M TL** ve **Asgari Sermaye Gereksinimi (MCR) 25M TL**'dir. Risk komitesi, şiddetli bir sel/dolu felaketinin reasürans saklama payı üzerinden net **24M TL** ek hasar yaratacağı stres senaryosunu test etmektedir.

**Çözüm:**
1. **Teknik Kârlılık (Bileşik Oran / Combined Ratio):**
   - Hasar-Prim Oranı (Loss Ratio): `136 ÷ 200 = %68,0`.
   - Gider Oranı (Expense Ratio): `54 ÷ 200 = %27,0`.
   - **Bileşik Oran (Combined Ratio):** `%68,0 + %27,0 = %95,0`.
   - Teknik kâr: `200 − (136 + 54) = +10M TL` (yani primin **%5,0**'ı yatırım geliri hariç teknik kârdır).
2. **Mevcut Solvency II Ödeme Gücü Oranları:**
   - **SCR Oranı:** `112 ÷ 80 = %140,0` (yasal minimum **%100**; çoğu şirket dahili hedef olarak ≥ %150–170 ister).
   - **MCR Oranı:** `112 ÷ 25 = %448,0` (güçlü tampon).
3. **Katastrofik Stres Senaryosu (Net 24M TL Ek Hasar):**
   - Stres sonrası teknik sonuç: `10 − 24 = −14M TL` zarar; bileşik oran `(136 + 24 + 54) ÷ 200 = %107,0`.
   - Stres sonrası öz kaynak (vergi etkisi hariç muhafazakar): `112 − 24 = 88M TL`.
   - **Stres sonrası SCR Oranı:** `88 ÷ 80 = %110,0`.
   *(Yorum: Şirket %100 yasal sınırının üzerinde kalsa da iç risk iştahı eşiğinin altına inmiştir; katastrof Hasar Fazlası (**Cat-XL**) reasürans limitinin düşürülmesi veya ilave sermaye tamponu planlanması gerekir.)*

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Branş Fiyatlama ve Teknik Kârlılık Modeli:** Kasko/yangın/sağlık branşında frekans, hasar şiddeti, komisyon ve bileşik oran duyarlılık tablosu.
- [ ] **Chain-Ladder IBNR Hesap Dosyası:** Gelişim üçgeni (loss triangle) ile beklenen nihai hasar ve rezerv tahmini.
- [ ] **ISO 31000 Kurumsal Risk Kayıt Defteri (Risk Register):** En az 10 risk için olasılık, etki, kontrol etkinliği, KRI ve risk sahibi matrisi.
- [ ] **Reasürans Programı Özeti:** Kota-par + Eksedan + Cat-XL katman yapısını ve şirket saklama payını gösteren diyagram.

---

## 5. Kariyer Merdiveni ve Öz Değerlendirme

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Underwriting Uzman Yrd. / Hasar Analisti / Broker | Poliçe tekliflendirme, riziko kabul kontrolü, hasar dosya ve SEGEM uyumu. |
| **Kıdemli (L5)** | Aktüer Yrd. / Reasürans veya Risk Uzmanı | Tarife modelleme, IBNR hesabı, IFRS 17 veri doğrulama ve Cat-XL analizi. |
| **Lider (L6)** | Teknik Müdür / Baş Risk Yöneticisi (ERM Lead) | Branş kârlılığı, ORSA raporlama, SEDDK/Solvency II uyumu ve portföy yönetimi. |
| **Üst Düzey (L7+)** | CRO / Baş Aktüer / Genel Müdür Yardımcısı | Kurumsal sermaye tahsisi, iklim-siber ürün stratejisi ve küresel reasürans liderliği. |

### Öz Değerlendirme Soruları
1. **IFRS 17** standardında tanımlanan **Sözleşmeye Dayalı Hizmet Marjı (CSM)** kavramı sigorta şirketlerinin kâr açıklama zamanlamasını önceki standarda göre nasıl değiştirir?
2. Solvency II çerçevesinde SCR'nin 1 yıllık **%99,5 VaR** (200 yılda bir gerçekleşen kayıp) düzeyinde kalibre edilmesinin sigortalı koruması açısından anlamı nedir?
3. Oransal (Kota-Par) reasürans ile oransal olmayan (**Cat-XL**) reasürans arasındaki risk transfer farkını bir deprem/sel felaketi örneğiyle açıklayınız.
4. Verilen stres vakasında katastrofik ek hasar net **24M TL** yerine **36M TL** olsaydı yeni SCR oranı ve bileşik oran kaç olurdu? Şirketin alması gereken acil aksiyonu belirtiniz.

---

## Kaynakça
- EIOPA / European Union. *Directive 2009/138/EC (Solvency II)* & *Delegated Regulation (EU) 2015/35*.
- IASB / KGK. *IFRS 17 / TFRS 17 Insurance Contracts*.
- Resmî Gazete (2007). *5684 sayılı Sigortacılık Kanunu* & SEDDK ikincil düzenlemeleri.
- ISO 31000 (2018). *Risk management — Guidelines*.
- Rejda, G. E., & McNamara, M. J. (2020). *Principles of Risk Management and Insurance* (14th ed.). Pearson.
