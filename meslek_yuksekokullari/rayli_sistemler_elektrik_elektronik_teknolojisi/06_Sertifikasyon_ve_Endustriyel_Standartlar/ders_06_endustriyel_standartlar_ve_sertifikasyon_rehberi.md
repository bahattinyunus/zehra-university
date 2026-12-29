[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Raylı Sistemler Elektrik Elektronik Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Raylı Sistemler Elektrik Elektronik Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler Elektrik Elektronik Teknolojisi** ön lisans birikimini demiryolu sinyalizasyonu, katener/cer gücü, araç içi elektronik ve emniyet kritik sistemlerde küresel geçerliliğe sahip standartlara, ulusal yeterliliklere ve doğrulanabilir bir saha portfolyosuna dönüştürmek üzere hazırlanmıştır. Raylı sistemlerde elektrik-elektronik arızaları doğrudan yolcu güvenliğini ve hat kapasitesini etkilediği için tüm tasarım, montaj, test ve bakım süreçleri CENELEC normları ile Avrupa Birliği Demiryolu Ajansı (ERA) Karşılıklı İşletilebilirlik Teknik Şartnameleri (TSI) çerçevesinde yürütülür.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **RAMS & Emniyet Yaşam Döngüsü** | **EN 50126 / IEC 62278** | CENELEC / IEC | Güvenilirlik, kullanılabilirlik, bakım yapılabilirlik ve emniyet (RAMS) yönetimi; V-modeli yaşam döngüsü. |
| **Emniyet Kritik Yazılım** | **EN 50128 / EN 50716** | CENELEC | Sinyalizasyon ve araç kontrol yazılımlarında SIL-0’dan SIL-4’e kadar doğrulama ve belgelendirme. |
| **Elektronik Sistem Emniyeti** | **EN 50129** | CENELEC | Demiryolu sinyalizasyonunda emniyet onay dosyası (Safety Case) ve arıza-güvenli (fail-safe) donanım mimarisi. |
| **Sinyalizasyon & ERTMS** | **ERA TSI CCS / ETCS Seviye 1–2–3** | ERA / UAB DGM | Avrupa tren kontrol sistemi (Eurobalise, RBC, GSM-R/FRMCS) uyumluluğu ve hat-araç arayüz testleri. |
| **Kablolama & EMC** | **EN 50155 / EN 50121-3-2** | CENELEC | Araç üstü elektronik donanım çevre koşulları (sıcaklık, titreşim, şok) ve elektromanyetik uyumluluk. |
| **Kuvvetli Akım & Cer Gücü** | **EN 50122-1 / EKAT Belgesi** | CENELEC / TEİAŞ | 25 kV AC / 1.500 V DC / 750 V DC cer hatlarında topraklama, kaçak akım ve yüksek gerilim çalışma yetkisi. |
| **Kalite & Ulusal Yeterlilik** | **ISO/TS 22163 (IRIS) / MYK** | UNIFE / MYK | Demiryolu sektörüne özgü kalite yönetim sistemi; Sinyalizasyon Bakım Elemanı (Seviye 4–5) belgesi (5 yılda bir yenileme). |
| **İSG & LOTO** | **6331 Sayılı Kanun / ISO 45001** | ÇSGB / ISO | Yüksek gerilim kesme, kilitleme-etiketleme (LOTO) ve ray hattı çalışma emniyeti. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **RAMS, SIL Kavramı ve Mevzuat (%25):** EN 50126–50128–50129 ilişkisi, tehlike kaydı (Hazard Log), ERA TSI CCS ve 6331 sayılı Kanun kapsamında hat üstü çalışma izinleri (Track Access Permit).
2. **Cer Gücü ve Katener Sistemleri (%25):** 25 kV AC 50 Hz trafo merkezleri, nötr bölge geçişleri, pantograf-katener etkileşimi, geri dönüş akımı ve kaçak akım koruması (EN 50122-1).
3. **Sinyalizasyon ve Araç Elektroniği (%30):** Ray devresi (track circuit), aks sayıcı (axle counter), anklaşman (interlocking), ETCS baliz telgrafı okuma, TCMS veri yolu (MVB/WTB/Ethernet) ve EN 50155 gerilim dalgalanma sınırları.
4. **Ölçüm, EMC ve Arıza Teşhisi (%20):** İzolasyon direnci (Megger) ölçümü, topraklama geçiş direnci testi, harmonik analizi ve kök neden raporu (8D/5-Neden).

---

## 3. Çözümlü Uygulamalı Vaka: RAMS Kullanılabilirlik ve 25 kV Cer Gerilimi Kontrolü

**Senaryo:** TCDD ana hattında görev yapan bir ETCS Seviye 2 araç üstü ünitesinin (EVC) ve hat boyu besleme devresinin bakım teknisyeni tarafından yıllık performans doğrulaması yapılmaktadır.
- **Veri A (RAMS):** Bir yıl içinde toplam 8.760 saatlik işletme penceresinde EVC ünitesinde 2 adet donanım kaynaklı arıza kaydedilmiş, ortalama onarım süresi (MTTR) her seferinde 4 saat olarak ölçülmüştür.
- **Veri B (Besleme):** 25 kV AC (nominal 25.000 V) katener hattının uç noktasında yük altında gerilim 21.800 V olarak ölçülmüştür. EN 50163 standardına göre 25 kV AC sistemlerde sürekli işletme alt sınırı $U_{\min 1} = 19.000\text{ V}$ ve en düşük kalıcı olmayan sınır $U_{\min 2} = 17.500\text{ V}$ değeridir.

**Çözüm:**
1. **Ortalama Arızalar Arası Süre (MTBF):**
   $$\text{MTBF} = \frac{T_{\text{çalışma}}}{n} = \frac{8.760 - (2 \times 4)}{2} = \frac{8.752}{2} = 4.376\text{ saat}$$
2. **İçsel Kullanılabilirlik ($A_i$):**
   $$A_i = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}} = \frac{4.376}{4.376 + 4} = 0,999087 \approx \%99,91$$
   Bu oran, sinyalizasyon kritik ekipmanı için tipik $\%99,9$ hedef eşiğini karşılamaktadır.
3. **EN 50163 Gerilim Düşümü Kontrolü:**
   $$\Delta U = \frac{25.000 - 21.800}{25.000} \times 100 = \%12,8$$
   Ölçülen 21.800 V değeri $U_{\min 1} = 19.000\text{ V}$ sınırının üzerinde olduğundan hat işletmeye uygundur; ancak yük artışı planlanıyorsa nötr bölge veya oto-trafo (AT) besleme mesafesi yeniden etüt edilmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Sinyalizasyon Tek Hat & Anklaşman Şeması:** Makas, ray devresi, aks sayıcı ve baliz yerleşimi etiketlenmiş en az 2 örnek çizim.
- [ ] **EN 50155 / EMC Test Kontrol Föyü:** Besleme gerilimi kesintisi, izolasyon direnci ve titreşim görsel kontrol formu.
- [ ] **LOTO & Yüksek Gerilim Çalışma İzin Dosyası:** Topraklama çubuğu takma-sökme sırası ve iletişim protokolü.
- [ ] **MTBF/MTTR Arıza Analiz Tablosu:** Son 12 aylık arıza kaydından üretilmiş güvenilirlik özeti ve aksiyon planı.
- [ ] **EKAT / MYK Başvuru Takip Dosyası:** Staj ve saha saatlerini doğrulayan imzalı deneyim çizelgesi.

---

## 5. Raylı Sistemler Elektrik Elektronik Teknolojisi Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Sinyalizasyon / Cer Gücü Teknikeri | Periyodik bakım, kablo uçlama, baliz kontrolü ve iş emri kapatma. |
| **Deneyimli (2–5 yıl)** | Kıdemli Test ve Devreye Alma Teknikeri | SAT/FAT testleri, anklaşman arıza teşhisi, TCMS yazılım yükleme. |
| **Lider (5+ yıl)** | Sinyalizasyon / Elektrifikasyon Bakım Şefi | Emniyet kritik iş izinleri, IRIS denetim hazırlığı, yedek parça ve ekip yönetimi. |
| **DGS / İleri Kariyer** | Elektrik-Elektronik Mühendisi / RAMS Uzmanı | DGS ile mühendisliğe geçiş; Safety Case incelemesi ve SIL değerlendirme koordinasyonu. |

---

## 6. Öz Değerlendirme Soruları

1. **EN 50126, EN 50128 ve EN 50129** standartlarının bir demiryolu sinyalizasyon projesindeki birbirini tamamlayan rollerini kısaca açıklayınız.
2. **SIL-4** seviyesindeki bir donanım ile **SIL-0** seviyesindeki bir yolcu bilgilendirme ekranı arasındaki doğrulama ve arıza-güvenli (fail-safe) tasarım farkları nelerdir?
3. Bir metro deposunda 750 V DC üçüncü ray hattına bakım amacıyla girilmeden önce **EKAT ve LOTO** kapsamında hangi beş temel güvenlik adımı uygulanmalıdır?
4. Yıllık 8.000 saatlik çalışma süresinde 5 arıza yaşayan ve her arızası ortalama 6 saatte giderilen bir aks sayıcı kartının **MTBF ve içsel kullanılabilirlik** değerlerini hesaplayınız.
5. **EN 50163** standardı açısından $U_{\min 1}$ ve $U_{\min 2}$ eşiklerinin işletme kararlarına etkisini değerlendiriniz.

---

## Kaynakça

- CENELEC. (2017). *EN 50126-1: Railway Applications — The Specification and Demonstration of Reliability, Availability, Maintainability and Safety (RAMS)*. Brussels: European Committee for Electrotechnical Standardization.
- CENELEC. (2011/2020). *EN 50128: Railway Applications — Communication, Signalling and Processing Systems — Software for Railway Control and Protection Systems* ve *EN 50129: Safety Related Electronic Systems for Signalling*.
- CENELEC. (2014). *EN 50163: Railway Applications — Supply Voltages of Traction Systems*.
- CENELEC. (2021). *EN 50122-1: Railway Applications — Fixed Installations — Electrical Safety, Earthing and the Return Circuit*.
- Avrupa Birliği Demiryolu Ajansı (ERA). *Technical Specification for Interoperability relating to the Control-Command and Signalling Subsystems (TSI CCS)*.
- Mesleki Yeterlilik Kurumu (MYK). *Demiryolu Ulaştırması ve Sinyalizasyon Ulusal Yeterlilikleri*. Ankara: MYK.
- T.C. Çalışma ve Sosyal Güvenlik Bakanlığı. *6331 Sayılı İş Sağlığı ve Güvenliği Kanunu*.
