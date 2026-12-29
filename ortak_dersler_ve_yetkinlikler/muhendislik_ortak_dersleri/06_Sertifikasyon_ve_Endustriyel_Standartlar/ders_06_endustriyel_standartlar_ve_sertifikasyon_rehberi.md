[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Mühendislik Ortak Dersleri: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Mühendislik Ortak Dersleri · Kademe 06 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Mühendislik Ortak Dersleri** (matematik, fizik, istatistik, algoritma, mühendislik ekonomisi, iş sağlığı-güvenliği ve etik) birikimini uluslararası akreditasyon kriterlerine (**MÜDEK**, **ABET**, **EUR-ACE**), endüstriyel yönetim ve risk standartlarına (**ISO 9001/14001/45001**, **NIST AI RMF**) ve doğrulanabilir bir mühendislik portfolyosuna dönüştürmek için hazırlanmıştır.

---

## 1. Küresel Standartlar ve Mühendislik Akreditasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Program Akreditasyonu** | **MÜDEK (11 Program Çıktısı) & EUR-ACE** | MÜDEK / ENAEE | Türkiye ve Avrupa'da mühendislik diplomalarının mesleki kalite ve eşdeğerlik tescili. |
| **Küresel Akreditasyon** | **ABET (EAC Criteria) / Washington Accord** | ABET / IEA | Uluslararası lisansüstü ve mühendislik ruhsatı (FE/PE) geçiş kapısı. |
| **Kalite / Çevre / İSG** | **ISO 9001 · ISO 14001 · ISO 45001** | ISO | Entegre Yönetim Sistemi: kalite güvence, çevresel yaşam döngüsü ve iş güvenliği. |
| **Risk ve Güvenilirlik** | **IEC 60812 (FMEA) / ISO 31000** | IEC / ISO | Hata türleri ve etkileri analizi; önceliklendirilmiş tasarım riski azaltımı. |
| **Dijital ve AI Yönetişimi** | **NIST AI RMF 1.0 / ISO/IEC 42001** | NIST / ISO | Yapay zekâ tabanlı mühendislik sistemlerinde güvenlik, şeffaflık ve izlenebilirlik. |
| **Ölçüm ve Kalibrasyon** | **ISO/IEC 17025 / SI Birim Sistemi** | ISO / BIPM | Deney laboratuvarı yeterliliği, ölçüm belirsizliği ve izlenebilirlik. |
| **Güvenlik ve Gizlilik** | **ISO/IEC 27001 / OWASP Top 10 LLM** | ISO / OWASP | Siber-fiziksel ve yazılım tabanlı sistemlerde tehdit modelleme ve sertleştirme. |

---

## 2. Mühendislik Temel Sınav (FE / MÜDEK) Hazırlık Planı

1. **Matematik, İstatistik ve Fiziksel İlkeler (%30):** Diferansiyel denklemler, lineer cebir, olasılık-istatistik, ölçüm belirsizliği ve boyut analizi.
2. **Tasarım, Modelleme ve Deney (%25):** Kontrol hacmi/serbest cisim diyagramı, baseline prototip, doğrulama (*verification*) ve geçerleme (*validation*).
3. **Ekonomi, Kalite ve Proje Yönetimi (%25):** NPV, IRR, amortisman, FMEA, istatistiksel süreç kontrolü ve kısıtlar altında optimizasyon.
4. **Etik, İSG ve Sürdürülebilirlik (%20):** TMMOB/IEEE/NSPE etik kodları, ISO 45001 risk matrisi ve çevresel etki değerlendirmesi.

---

## 3. Çözümlü Uygulamalı Vaka: Mühendislik Ekonomisi (NPV) ve FMEA Risk Analizi

**Senaryo:** Bir üretim tesisinde iki otomasyon alternatifi değerlendirilmektedir. İskonto oranı (MARR) `i = %12`, proje ömrü `5 yıl`dır.
- **Alternatif A:** İlk yatırım `I₀ = 500.000 EUR`, yıllık net nakit tasarrufu `A = 160.000 EUR`.
- **Alternatif B:** İlk yatırım `I₀ = 750.000 EUR`, yıllık net nakit tasarrufu `A = 230.000 EUR`.

**Adım 1 – Net Bugünkü Değer (NPV) Hesabı:**
Bugünkü değer seri faktörü $(P/A, 12\%, 5)$:
$$(P/A, 12\%, 5) = \frac{1 - (1{,}12)^{-5}}{0{,}12} \approx \frac{1 - 0{,}56743}{0{,}12} \approx 3{,}6048$$
- $\text{NPV}_A = -500.000 + 160.000 \times 3{,}6048 = -500.000 + 576.768 = \mathbf{+76.768\text{ EUR}}$
- $\text{NPV}_B = -750.000 + 230.000 \times 3{,}6048 = -750.000 + 829.104 = \mathbf{+79.104\text{ EUR}}$

Ekonomik açıdan her iki proje de kabul edilebilir (`NPV > 0`) olmakla birlikte **Alternatif B** yalnızca `2.336 EUR` daha yüksek NPV üretmek için `250.000 EUR` daha fazla sermaye gerektirmektedir. Fayda/maliyet oranına (PI) bakıldığında:
- $\text{PI}_A = 576.768 / 500.000 = \mathbf{1{,}15}$
- $\text{PI}_B = 829.104 / 750.000 = \mathbf{1{,}11}$

**Adım 2 – İSG ve Güvenilirlik Riski (FMEA – RPN = Şiddet × Olasılık × Saptanabilirlik):**
Alternatif B'de yüksek hızlı aktüatör arızasının şiddeti $S = 8$, olasılığı $O = 4$, mevcut sensörle saptanabilirlik puanı $D = 5$ olsun: $\text{RPN}_B = 8 \times 4 \times 5 = \mathbf{160}$ (yüksek risk eşiği `> 100`). Yedekli emniyet sensörü (`15.000 EUR`) eklendiğinde saptanabilirlik $D = 2$'ye iner: $\text{RPN}'_B = 8 \times 4 \times 2 = \mathbf{64}$. Ek maliyet sonrası Alternatif B'nin NPV'si `64.104 EUR`'a gerilediğinden **Alternatif A**, hem sermaye verimliliği hem risk profili açısından tercih edilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Tekrarlanabilir Hesaplama ve Simülasyon Deposu:** Sabit tohum, birim testleri ve boyut doğrulaması içeren kod.
- [ ] **FMEA ve İSG Risk Tablosu:** Şiddet–olasılık–saptanabilirlik puanlamalı önlem planı.
- [ ] **Mühendislik Ekonomisi Karşılaştırma Dosyası:** NPV, IRR, duyarlılık analizi (*tornado* grafiği) ve varsayım listesi.
- [ ] **Teknik Dokümantasyon ve Etik/Güvenlik Kartı:** Standart referansları, işletme sınırları ve yaşam döngüsü notu.

---

## 5. Mühendislik Ortak Dersleri Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Başlangıç (L3–L4)** | Junior / Research Engineer | Deney yürütme, ölçüm belirsizliği analizi ve standartlara uygun dokümantasyon. |
| **Kıdemli (L5)** | Senior Applied / Systems Engineer | Tasarım doğrulama, FMEA liderliği, maliyet ve güvenilirlik optimizasyonu. |
| **Lider (L6)** | Tech Lead / R&D Manager | Disiplinlerarası mimari kararlar, ISO/ABET uyumlu süreç yönetimi. |
| **Öncü (L7+)** | Principal Engineer / CTO | Kurumsal teknik strateji, güvenlik kültürü ve çığır açıcı ürün geliştirme. |

---

## 6. Öz Değerlendirme Soruları

1. **İki mühendislik projesinde NPV mutlak büyüklüğü ile Kârlılık Endeksi (PI) farklı sonuçlar veriyorsa sermaye kısıtı altında hangisi önceliklendirilmelidir?**
2. **MÜDEK/ABET kapsamında 'doğrulama' (*verification*) ve 'geçerleme' (*validation*) kavramları arasındaki farkı bir sensör tasarımı örneğiyle açıklayınız.**
3. **FMEA'da aynı RPN değerine sahip (ör. RPN=120) iki hatadan yüksek şiddetli (`S=10`) olanı neden düşük şiddetli (`S=3`) olana göre öncelikli ele alınmalıdır?**
4. **Mühendislik tasarımında SI birim tutarlılığı ve ölçüm belirsizliğinin raporlanması neden güvenlik ve uluslararası ticaret açısından kritik kabul edilir?**
5. **ISO/IEC 42001 ve NIST AI RMF standartlarının klasik mühendislik kalite sistemlerine (ISO 9001) getirdiği yeni yönetişim gereksinimleri nelerdir?**

---

## Kaynakça

- MÜDEK. *Mühendislik Lisans Programları Değerlendirme Ölçütleri*.
- ABET. *Criteria for Accrediting Engineering Programs (EAC)*.
- Sullivan, W. G., Wicks, E. M., & Koelling, C. P. (2019). *Engineering Economy* (17th ed.). Pearson.
- IEC. (2018). *IEC 60812: Failure modes and effects analysis (FMEA and FMECA)*.
- NIST. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*.
- ISO. (2015–2023). *ISO 9001, ISO 14001, ISO 45001, ISO/IEC 42001*.
