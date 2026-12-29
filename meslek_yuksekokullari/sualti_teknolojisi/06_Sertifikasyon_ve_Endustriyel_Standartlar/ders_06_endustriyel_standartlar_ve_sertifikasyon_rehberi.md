[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sualtı Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sualtı Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Sualtı Teknolojisi** ön lisans birikimini sanayi dalgıçlığı, açık deniz (offshore) platform/boru hattı bakımı, sualtı kaynağı ve kesme, tahribatsız muayene (NDT) ve basınç odası (dekompresyon) işletmeciliği alanlarındaki zorunlu ulusal ve uluslararası yeterliliklerle bütünleştirir. Ticari dalış; hidrostatik basınç, soğuk stres, sınırlı görüş, dekompresyon hastalığı ve yüksek akım risklerini aynı anda barındırdığı için dünyanın en yüksek disiplin ve belgelendirme gerektiren mesleklerinden biridir.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Sanayi Dalgıçlığı** | **Profesyonel Sualtıadamları Yönetmeliği (1. ve 2. Sınıf Dalgıç / Aday Dalgıç / Dalış Amiri)** | UAB Denizcilik Gen. Müd. | Türkiye karasularında ticari dalış yapabilmenin yasal yeterlilik belgesi; yıllık özel sağlık raporu zorunluluğu. |
| **Uluslararası Açık Deniz Dalışı** | **IMCA (D014 / D018) / HSE Commercial Diver / ADCI** | IMCA / HSE / ADCI | Uluslararası offshore petrol-gaz, rüzgâr türbini ve kablo projelerinde geçerli satıhtan ikmalli (Surface Supplied) dalış ve ekipman standartları. |
| **Sualtı Kaynağı & NDT** | **AWS D3.6M / ISO 9712 (UT/MT/VT Sualtı)** | AWS / ISO | Sualtı ıslak ve kuru (hiperbarik) kaynak kalite sınıfları (Sınıf A–B–C) ile sualtı çatlak ve kalınlık ölçümü. |
| **Dekompresyon & Tıp** | **U.S. Navy Diving Manual (Rev. 7) / DMT (Diver Medic)** | US Navy / IMCA | Dekompresyon tabloları, tedavi tabloları (TT5/TT6) ve dalış mahallinde acil hiperbarik ilk yardım. |
| **Denizde Can Güvenliği** | **STCW Temel Eğitimleri / BOSIET (OPITO)** | IMO / OPITO | Yangınla mücadele, denizde kişisel yaşamı sürdürme, helikopter sualtı tahliyesi (HUET) (4 yılda bir yenileme). |
| **Klas Kuruluşu İnceleme** | **IACS / Türk Loydu / DNV Sualtı Sörvey Onayı** | IACS / Klas | Gemi karinası (UWILD), pervane, şaft ve tutya (anot) kontrollerinde yetkili dalış firması ve teknisyen şartı. |
| **İSG & Basınçlı Sistemler** | **6331 Sayılı Kanun / EN 12021 / TS EN 14143** | ÇSGB / CEN | Solunum havası saflık standardı (yağ buharı, $CO$, $CO_2$ limitleri), basınç odası ve kompresör periyodik kontrolleri. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **Dalış Fiziği ve Fizyolojisi (%30):** Boyle, Henry, Dalton ve Arşimet kanunları; barotravma, dekompresyon hastalığı (DCS), nitrojen narkozu, oksijen zehirlenmesi (CNS/OTU) ve $CO$ zehirlenmesi.
2. **Ekipman, Hava İkmali ve EN 12021 (%25):** Satıhtan ikmalli (Kirby Morgan) kask bakımı, umbilikal kontrolü, kompresör hava kalitesi, acil bail-out tüp hesabı ve basınç odası işletimi.
3. **Dalış Operasyonu ve Dekompresyon (%25):** Minimum ekip sayısı (dalgıç + yedek dalgıç + tender + dalış amiri), dekompresyon tablosu okuma, dipten çıkış hızı ve acil durum kurtarma protokolleri.
4. **Sualtı Müdahale, Kaynak ve İSG (%20):** Sualtı kesme/kaynak elektrot güvenliği, kaldırma balonu (lift bag) hesabı, sualtı akım/emme (Delta-P) tehlikeleri ve UWILD raporlama.

---

## 3. Çözümlü Uygulamalı Vaka: Hidrostatik Basınç, Hava Tüketimi ve Kaldırma Balonu Hesabı

**Senaryo:** Bir liman rıhtımında **20 metre** derinlikte sualtı montaj görevi yapan satıhtan ikmalli bir dalgıcın solunum tüketimi ve kaldırılacak çelik parçanın kaldırma balonu ihtiyacı hesaplanmaktadır.
- **Veri:** Deniz suyu yoğunluğu için yaklaşık her 10 metrede $+1\text{ bar}$ artış kabul edilir ($P_{\text{mutlak}} = 1 + \frac{d}{10}\text{ bar}$). Dalgıcın yüzey solunum debisi (RMV) $25\text{ L/dak}$’dır. Kaldırılacak çelik flanşın su içindeki net ağırlığı (batma kuvveti) $W_{\text{su}} = 480\text{ kgf}$’dir. Güvenlik katsayısı olarak $\%25$ ek kaldırma payı uygulanacaktır.

**Çözüm:**
1. **20 m Derinlikte Mutlak Basınç:**
   $$P = 1 + \frac{20}{10} = 3\text{ bar (ATA)}$$
2. **Gerçek Hava Tüketimi (Dipte):**
   $$\dot{V}_{\text{dip}} = \text{RMV} \times P = 25 \times 3 = 75\text{ L/dak}$$
   (Acil durumda dalgıcın 12 L / 200 bar bail-out tüpü varsa 50 bar rezervle kullanabileceği süre: $\frac{12 \times 150}{75} = 24\text{ dakika}$ teorik, ağır eforda güvenlik marjı ile daha kısadır.)
3. **Gerekli Kaldırma Balonu (Lift Bag) Kapasitesi:**
   $$K_{\text{gerekli}} = 480 \times 1,25 = 600\text{ kgf}$$
   Bu nedenle en az $600\text{ kg}$ (veya standart $1.000\text{ kg}$’lık emniyet valfli) kaldırma balonu kullanılmalı ve balonun serbest çıkış (runaway lift) riskine karşı alt tahliye valfi (dump valve) ve halat kontrolü yapılmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Kişisel Dalış Kayıt Defteri (Logbook):** Tarih, derinlik, dip süresi, ekipman, gaz karışımı, görev ve dalış amiri imzalı kayıtlar.
- [ ] **Dalış Öncesi Risk Analizi & JSA Formu:** Akıntı, görüş, Delta-P (emme), gemi trafiği (Alpha bayrağı) ve LOTO/propeller kilitleme kontrol listesi.
- [ ] **UWILD / Gemi Karina Muayene Raporu:** Pervane, dümen, deniz sandığı (sea chest) ve tutya durumunu fotoğraflı/şematik belgeleyen örnek rapor.
- [ ] **Bail-Out & Hava İkmali Hesap Tablosu:** Farklı derinlikler (10–50 m) için hazırlanmış solunum süresi çizelgesi.
- [ ] **Sağlık & Sertifika Dosyası:** Hiperbarik muayene raporu, ilk yardım/oksijen uygulama sertifikası ve EN 12021 hava analiz belgesi.

---

## 5. Sualtı Teknolojisi Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Aday Dalgıç / Tender / 2. Sınıf Dalgıç | Umbilikal tutma, ekipman kontrolü, 18–30 m bakım ve temel görsel inceleme. |
| **Deneyimli (2–5 yıl)** | 1. Sınıf Sanayi Dalgıcı / Sualtı Kaynak & NDT | Derin hava dalışı, sualtı kaynak (AWS D3.6M), boru hattı montajı ve klas sörveyi. |
| **Lider (5+ yıl)** | Dalış Amiri (Dive Supervisor) / DMT | Tüm dalış güvenliği, dekompresyon/acil tedavi yönetimi, risk analizi ve ekip liderliği. |
| **DGS / İleri Kariyer** | ROV Pilot-Teknisyeni / Denizcilik-İnşaat Mühendisi | DGS ile lisans tamamlama; açık deniz enerji projeleri ve insansız sualtı sistemleri yönetimi. |

---

## 6. Öz Değerlendirme Soruları

1. **Profesyonel Sualtıadamları Yönetmeliği** kapsamında **1. Sınıf** ve **2. Sınıf** dalgıç arasındaki yetki ve maksimum çalışma derinliği farklarını araştırıp özetleyiniz.
2. **Delta-P (fark basınç / emme)** tehlikesinin baraj kapakları, gemi deniz sandıkları ve boru ağızlarında nasıl oluştuğunu ve alınması gereken izolasyon tedbirini açıklayınız.
3. **30 metre** derinlikte çalışan ve yüzey solunum hızı **30 L/dak** olan bir dalgıcın gerçek hava tüketimini ve 10 L / 200 bar bail-out tüpüyle (50 bar rezerv bırakarak) teorik kaç dakika nefes alabileceğini hesaplayınız.
4. **IMCA** standartlarında solunum havası saflık testi (**EN 12021**) neden periyodik olarak zorunlu tutulur ve karbonmonoksit ($CO$) zehirlenmesi basınç altında neden daha tehlikelidir?
5. Sualtında **kaldırma balonu (lift bag)** kullanırken aşırı şişirme ve hızlı yükseliş (runaway ascent) riskini önlemek için hangi iki temel güvenlik önlemi uygulanır?

---

## Kaynakça

- T.C. Ulaştırma ve Altyapı Bakanlığı. *Profesyonel Sualtıadamları Yönetmeliği*.
- IMCA (International Marine Contractors Association). *IMCA D014: International Code of Practice for Offshore Diving* ve *IMCA D018: Code of Practice on the Initial and Periodic Examination, Testing and Certification of Diving Plant and Equipment*.
- U.S. Department of the Navy. *U.S. Navy Diving Manual, Revision 7* (SS521-AG-PRO-010).
- AWS. *AWS D3.6M: Underwater Welding Code*.
- CEN. *EN 12021: Respiratory Equipment — Compressed Gases for Breathing Apparatus*.
- OPITO. *BOSIET (Basic Offshore Safety Induction and Emergency Training) Standard*.
