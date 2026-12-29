[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Six Sigma (Green / Black Belt): Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Six Sigma (Green / Black Belt) · Kademe 06 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Lean Six Sigma (Green Belt & Black Belt)** metodolojisini küresel kalite ve süreç iyileştirme standartlarına (**ASQ CSSGB/CSSBB**, **IASSC**, **ISO 13053-1/2**, **ISO 9001:2015**), istatistiksel süreç kontrolüne ve doğrulanabilir bir **DMAIC** proje portfolyosuna dönüştürmek için hazırlanmıştır. Six Sigma'nın temel felsefesi; kusurları denetimle yakalamak değil, **süreç varyasyonunu ($Y = f(X)$) veriyle azaltarak milyon fırsatta en fazla 3,4 hata (DPMO)** düzeyine yaklaşmaktır.

---

## 1. Küresel Standartlar ve Lean Six Sigma Sertifikasyon Matrisi

| Kategori | Sertifika / Standart | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Green Belt** | **CSSGB / ICGB (LSSGB)** | ASQ / IASSC | ASQ: 3 yıl iş deneyimi, 100 soruluk sınav (4 saat); DMAIC projelerini yarı zamanlı yönetir. |
| **Black Belt** | **CSSBB / ICBB (LSSBB)** | ASQ / IASSC | ASQ: 2 tamamlanmış proje veya 1 proje + 3 yıl deneyim; ileri DOE, regresyon ve değişim liderliği. |
| **Uluslararası Standart** | **ISO 13053-1 & ISO 13053-2** | ISO | Altı Sigma için resmi DMAIC metodolojisi, roller ve istatistiksel araçlar standardı. |
| **Kalite Yönetimi** | **ISO 9001:2015 · IATF 16949** | ISO / IATF | Süreç yaklaşımı, sürekli iyileştirme ve otomotiv/üretim kalite güvencesi. |
| **Yalın Üretim (Lean)** | **8 İsraf (DOWNTIME) & VSM** | Toyota / TPS | Değer akışı haritalama, Kanban, SMED, Poka-Yoke ve 5S araçları. |
| **Ölçüm Güvenilirliği** | **MSA (Gage R&R)** | AIAG | Ölçüm sistemi kaynaklı varyasyonun (`%Study Var < %10` ideal) doğrulanması. |
| **Yeni Tasarım** | **DMADV / DFSS (Design for Six Sigma)** | Six Sigma | Yeni ürün/süreçlerde en baştan yüksek yeterlilik ve sağlam tasarım (Taguchi). |

---

## 2. DMAIC Çerçevesi ve Sınav Hazırlık Planı

1. **Define – Tanımla (%15–20):** Project Charter, SIPOC, VOC → CTQ ağacı, paydaş analizi ve finansal iş gerekçesi.
2. **Measure – Ölç (%20–25):** Veri toplama planı, MSA (Gage R&R), normallik kontrolü, DPMO ve süreç yeterlilik analizi ($C_p, C_{pk}$).
3. **Analyze – Analiz Et (%20–25):** Kök neden (Ishikawa, 5 Neden, Pareto), hipotez testleri (*t-test*, ANOVA, Ki-kare), korelasyon ve regresyon.
4. **Improve & Control – İyileştir ve Kontrol Et (%30–40):** FMEA, DOE (Deney Tasarımı), pilot uygulama, Poka-Yoke, SPC kontrol kartları ($\bar{X}$-$R$, $p$, $c$) ve kontrol planı.

---

## 3. Çözümlü Uygulamalı Vaka: DPMO, Sigma Seviyesi ve Süreç Yeterliliği ($C_p, C_{pk}$)

**Bölüm A – Hata Oranı ve DPMO Hesabı:**
Bir faturalama sürecinde **2.500 fatura** incelenmiş; her faturada **4 kritik hata fırsatı** (tutar, vergi no, vade, adres) tanımlanmıştır. Toplam **48 hata** tespit edilmiştir:
- **Toplam Fırsat Sayısı:** $2.500 \times 4 = 10.000$
- **DPO (Fırsat Başına Hata):** $48 / 10.000 = 0{,}0048$
- **DPMO (Milyon Fırsatta Hata):** $0{,}0048 \times 1.000.000 = \mathbf{4.800\text{ DPMO}}$
- **Verim (Yield):** $1 - 0{,}0048 = \%99{,}52$. *(Klasik `1,5σ` kayması dahil referans tabloda yaklaşık **`4,1 Sigma`** seviyesine karşılık gelir.)*

**Bölüm B – Süreç Yeterlilik İndeksi ($C_p$ ve $C_{pk}$):**
Bir mil parçasının spesifikasyon sınırları **USL = 50,15 mm**, **LSL = 49,85 mm**'dir. Üretimden alınan örneklemde ortalama **$\mu = 50{,}04\text{ mm}$** ve standart sapma **$\sigma = 0{,}03\text{ mm}$** ölçülmüştür:

$$C_p = \frac{\text{USL} - \text{LSL}}{6\sigma} = \frac{50{,}15 - 49{,}85}{6 \times 0{,}03} = \frac{0{,}30}{0{,}18} = \mathbf{1{,}67}$$

$$C_{pk} = \min\!\left(\frac{\text{USL} - \mu}{3\sigma},\; \frac{\mu - \text{LSL}}{3\sigma}\right) = \min\!\left(\frac{0{,}11}{0{,}09},\; \frac{0{,}19}{0{,}09}\right) = \min(1{,}22,\; 2{,}11) = \mathbf{1{,}22}$$

**Mühendislik Yorumu:** $C_p = 1{,}67$ sürecin *yayılım açısından çok yetenekli* olduğunu gösterir. Ancak $C_{pk} = 1{,}22 < 1{,}33$ (yaygın endüstri eşiği) olması, ortalamanın hedef `50,00 mm` yerine **`+0,04 mm` sağa kaydığını** kanıtlar. Yalnızca takım ofsetini merkezleyerek ($50{,}04 \to 50{,}00$) ekstra makine yatırımı olmadan $C_{pk}$ doğrudan **`1,67`**'ye çıkarılır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Tamamlanmış DMAIC Proje Dosyası (A3 / Sunum):** Finansal olarak doğrulanmış (*hard/soft savings*) gerçek veya vaka projesi.
- [ ] **İstatistiksel Analiz Çıktısı (Minitab / Python / R):** Gage R&R, hipotez testi, $C_p/C_{pk}$ ve kontrol kartları.
- [ ] **SIPOC & VSM (Değer Akışı Haritası):** Mevcut ve gelecek durum (*current/future state*) kurgusu.
- [ ] **Kontrol Planı & SOP:** İyileştirme sonrası sürdürülebilirliği güvenceleyen yanıt planı.

---

## 5. Six Sigma Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Yellow Belt** | Süreç Ekibi Üyesi | Veri toplama, temel israf tanımlama ve lokal Kaizen katılımı. |
| **Green Belt** | Quality / Process Engineer (GB) | Kendi iş alanında yarı zamanlı DMAIC projeleri yürütme ve SPC izleme. |
| **Black Belt** | Continuous Improvement Lead (BB) | Çapraz fonksiyonel büyük projeler, DOE, değişim yönetimi ve GB koçluğu. |
| **Master Black Belt** | Operational Excellence Director (MBB) | Şirket çapı LSS stratejisi, eğitim programı ve yıllık tasarruf portföyü. |

---

## 6. Öz Değerlendirme Soruları

1. **$C_p = 1{,}80$ ve $C_{pk} = 0{,}85$ olan bir süreçte ilk olarak varyasyon mu azaltılmalı, yoksa ortalama mı merkezlenmelidir? Gerekçelendiriniz.**
2. **Ölçüm Sistemi Analizinde (Gage R&R) toplam varyasyonun `%40`'ı ölçüm cihazından kaynaklanıyorsa neden doğrudan hipotez testi veya iyileştirme aşamasına geçilmemelidir?**
3. **SPC kontrol kartında tüm noktalar spesifikasyon sınırları (LSL/USL) içinde olduğu hâlde üst kontrol sınırının (UCL) dışında bir nokta varsa bu durum ne anlama gelir?**
4. **DPMO hesabında `1,5σ` kayma varsayımı neden uzun dönemli süreç performansını kısa dönemli ölçümden ayırmak için kullanılır?**
5. **DMAIC ile DMADV (DFSS) arasındaki temel seçim kriteri nedir? Hangi durumda mevcut süreci iyileştirmek yerine sıfırdan tasarlamak gerekir?**

---

## Kaynakça

- ASQ. (2022). *Certified Six Sigma Green Belt & Black Belt Body of Knowledge (BoK)*.
- ISO. (2011). *ISO 13053-1 & 13053-2: Quantitative methods in process improvement – Six Sigma*.
- Montgomery, D. C. (2019). *Introduction to Statistical Quality Control* (8th ed.). Wiley.
- George, M. L., Rowlands, D., Price, M., & Maxey, J. (2005). *The Lean Six Sigma Pocket Toolbook*. McGraw Hill.
- AIAG. (2010). *Measurement Systems Analysis (MSA) Reference Manual* (4th ed.).
