[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Gemi Makineleri İşletme: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Gemi Makineleri İşletme · Kademe 06 Ders ve Uygulama Modülü*

> *“Denizde makine güvenliği, fırtına çıktığında değil, limandaki son cıvata torku ve son yağ analizi doğru yapıldığında kazanılır.” — **Denizcilik Emniyet İlkesi***

Bu modül, **Gemi Makineleri İşletme** önlisans birikimini IMO/STCW uluslararası denizcilik sözleşmelerine, klas kuruluşu kurallarına, Türk Gemiadamları Mevzuatına ve doğrulanabilir bir vardiya/bakım portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sözleşme / Sertifika | Yetkili Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Makine Vardiya Yeterliliği** | **STCW Kod A-III/1 (Uzakyol/Vardiya Mühendisliği)** | IMO / UAB | 750 kW ve üzeri ana makine gücüne sahip gemilerde makine vardiya zabitliği; 5 yılda bir yenileme. |
| **Üst Yeterlilik Yolu** | **STCW Kod A-III/2 (İkinci Mühendis / Başmühendis)** | IMO / UAB | 3.000 kW ve üzeri gemilerde yönetim düzeyi makine zabitliği (deniz hizmeti + DGS/sınav ile geçiş). |
| **Temel Deniz Güvenliği (BST)** | **STCW A-VI/1 – A-VI/4** | IMO / UAB | Denizde kişisel can kurtarma, yangın önleme/söndürme, temel ilk yardım ve kişisel güvenlik; 5 yıl geçerli. |
| **Çevre ve Emisyon Uyum** | **MARPOL 73/78 Ek I, Ek IV, Ek V ve Ek VI** | IMO / Klas | Sintine yağ ayırıcı (15 ppm OWS), kükürt sınırları (%0,50 küresel / %0,10 ECA), NOx Tier II–III, EEXI/CII. |
| **Emniyet Yönetimi** | **ISM Kod & SOLAS Bölüm II-1 / II-2** | IMO / Bayrak Devleti | Makine dairesi SMS prosedürleri, sabit CO₂/su sisi yangın sistemleri, acil durum jeneratörü testleri. |
| **İş Sağlığı ve LOTO** | **6331 Sayılı İSG Kanunu / ISO 45001 / MLC 2006** | ÇSGB / ILO | Kapalı mahal (enclosed space) giriş izni, sıcak çalışma izni ve enerji izolasyonu (LOTO). |
| **Elektrik & Otomasyon** | **STCW A-III/6 (ETO Temelleri) / IEC 60092** | IMO / IEC | Gemi elektrik tesisatları, jeneratör senkronizasyonu, 440 V/690 V panolar ve yalıtım direnci (Megger). |
| **Kalite & Klas Kuralları** | **IACS Üye Kuralları (TL, DNV, LR, ABS, BV)** | Klas Kuruluşları | 5 yıllık sörvey döngüsü, PMS (Planlı Bakım Sistemi) denetimi ve basınçlı kap testleri. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

Gemiadamları Sınav Merkezi (GASM) ve STCW uygulamalı değerlendirmelerinde başarı, teorik bilgi kadar emniyet disiplini ve arıza teşhis hızına bağlıdır:

1. **Ana Makine, Yardımcı Makineler ve Termodinamik (%35):** İki ve dört zamanlı dizel çevrimler, indikatör diyagramı, enjektör ayarı, kompresörler, kazan/economizer, tatlı su üreteci ve separatör işletimi.
2. **STCW Vardiya, Denizde Emniyet ve Çevre (%25):** 15 ppm OWS alarm doğrulaması, Oil Record Book (ORB Bölüm I) kayıt kuralları, acil durum dümen/jeneratör devreye alma ve ISM uygunsuzluk raporlama.
3. **Gemi Elektrotekniği ve Otomasyon (%20):** Alternatör paralel bağlama, AVR, ana şalter (ACB) koruma röleleri, tank seviye/sıcaklık sensörleri ve PID kontrol döngüleri.
4. **Malzeme, Bakım, İSG ve Denizcilik İngilizcesi (%20):** SMCP terimleri, yatak boşluk (clearance) ve krank mili esneme (deflection) ölçümü, kapalı mahal gaz ölçüm eşikleri (%20,9 O₂, < %1 LEL).

**Geçme ve Yenileme İlkesi:** GASM yeterlik sınavlarında ders bazlı geçme barajı genel olarak %60–%70 aralığındadır. STCW sertifikalarının 5 yılda bir yenilenmesi için son 5 yılda en az 12 ay onaylı deniz hizmeti veya yenileme eğitimi/değerlendirmesi şarttır.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** İki zamanlı ana makinesi MCR = 12.000 kW gücünde olan bir dökme yük gemisi, normal seyirde %85 yükte çalışmaktadır. Özgül yakıt tüketimi (SFOC) = 168 g/kWh’dir. Gemi 5 günlük seferin ilk 3 gününü açık denizde (MARPOL Ek VI küresel kükürt sınırı %0,50 m/m VLSFO), son 2 gününü ise Emisyon Kontrol Bölgesi’nde (ECA sınırı %0,10 m/m MGO) tamamlayacaktır. Günlük/seferlik yakıt tüketimini ve toplam SO₂ emisyonunu hesaplayınız.

**Çözüm:**

1. **Çalışma gücü (P):**
   `P = 12.000 kW × 0,85 = 10.200 kW`
2. **Saatlik ve günlük yakıt tüketimi:**
   - Saatlik: `10.200 kW × 0,168 kg/kWh = 1.713,6 kg/saat = 1,7136 ton/saat`
   - Günlük (24 saat): `1.713,6 × 24 = 41.126,4 kg/gün ≈ 41,13 ton/gün`
3. **Kükürtten SO₂’ye dönüşüm (S = 32 g/mol, SO₂ = 64 g/mol → katsayı 2,0):**
   - Açık deniz (%0,50 S): `41.126,4 × 0,0050 × 2 = 411,26 kg SO₂/gün`
   - ECA (%0,10 S): `41.126,4 × 0,0010 × 2 = 82,25 kg SO₂/gün`
4. **5 günlük sefer toplamları:**
   - Toplam yakıt: `5 × 41,1264 = 205,63 ton` (3 gün VLSFO = 123,38 ton; 2 gün MGO = 82,25 ton)
   - Toplam SO₂: `(3 × 411,264) + (2 × 82,2528) = 1.233,79 + 164,51 = 1.398,30 kg SO₂`

**Uyum Notu:** ECA hattına girmeden önce yakıt değişimi (fuel changeover) tamamlanmalı, makine dairesi jurnalinde ve Bunker Delivery Note (BDN) kayıtlarında geçiş saati, enlem-boylam, tank seviyeleri ve sıcaklık/viskozite değerleri (en az 2 cSt) eksiksiz arşivlenmelidir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **STCW Eğitim Kayıt Defteri (TRB):** Deniz stajındaki tüm A-III/1 görevlerinin zabit onaylı kanıtları.
- [ ] **Ana Makine Deflection & Clearance Raporu:** Krank mili eğilme ve yatak boşluğu ölçüm tabloları.
- [ ] **OWS & Oil Record Book (Part I) Örneği:** 15 ppm kalibrasyon doğrulaması ve doğru kodlu örnek kayıt.
- [ ] **Boru ve Elektrik Şeması Okuma Dosyası:** Sintine, balast, yakıt transfer ve ana pano tek hat şeması yorumu.
- [ ] **Kapalı Mahal & LOTO İzin Seti:** Oksijen/gaz ölçümü, havalandırma ve izolasyon doğrulama formları.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Makine Stajyeri / Yağcı / 4. Mühendis (3.000 kW altı) | Vardiya kayıtları, günlük bakım, yakıt/yağ ölçümü ve STCW BST tamamlama. |
| **Deneyimli (2–5 yıl)** | 3. Mühendis / 2. Mühendis (A-III/1 → A-III/2) | Separatör, yardımcı makine, kazan, jeneratör ve PSC/Klas sörvey hazırlığı. |
| **Lider (5+ yıl)** | Başmühendis / Teknik Enspektör (Superintendent) | Filo bakım bütçesi, havuzlama (dry-dock), ISM iç denetimi ve CII optimizasyonu. |
| **DGS / İleri Kariyer** | Gemi Makineleri İşletme Müh. (Lisans) | DGS ile lisans tamamlama; uzakyol başmühendisliği veya klas sörveyörlüğü. |

---

## 6. Öz Değerlendirme Soruları

1. **MARPOL Ek VI uyarınca Emisyon Kontrol Bölgelerinde (ECA) deniz yakıtı için izin verilen maksimum kükürt oranı nedir?**
   a) %1,50 m/m · b) %0,50 m/m · c) %0,10 m/m · d) %0,05 m/m
2. **Sintine yağ ayırıcı (OWS) sisteminde açık denizde yasal tahliye üst sınırı ve devre dışı kalma durumunda yapılması gereken ilk işlem hangisidir?**
   a) 50 ppm, alarmı kapatmak · b) 15 ppm, üç yollu vanayı sintine tankına çevirip kayda geçmek · c) 5 ppm, denize bypass etmek · d) 100 ppm, pompaya hız vermek
3. **Kapalı mahal (enclosed space) girişi öncesi minimum güvenli oksijen (O₂) yüzdesi ve maksimum yanıcı gaz (LEL) sınırı aşağıdakilerden hangisidir?**
   a) %18 O₂ ve %10 LEL · b) %20,9 O₂ ve < %1 LEL · c) %19,5 O₂ ve %5 LEL · d) %25 O₂ ve %2 LEL
4. **Dört veya iki zamanlı bir ana makinede krank mili yatak hizalamasını doğrulamak için hangi ölçüm yöntemi kullanılır?**
   a) Megger testi · b) Krank mili deflection (esneme) ölçümü · c) Kükürt titrasyonu · d) Termal kamera ile egzoz ölçümü
5. **Yukarıdaki vakada gemi hızını düşürerek makine yükünü %85’ten %65’e çekerse (SFOC sabit varsayılırsa) günlük yakıt tüketimi yaklaşık kaç tona iner?**

**Yanıt Anahtarı:** 1-c · 2-b · 3-b · 4-b · 5- `12.000 × 0,65 × 0,168 × 24 = 31.449,6 kg/gün ≈ 31,45 ton/gün`.

---

## Kaynakça

- IMO, *STCW Convention and Code (Including 2010 Manila Amendments)*, International Maritime Organization.
- IMO, *MARPOL 73/78 Consolidated Edition (Annex I–VI)* ve *ISM Code*.
- T.C. Ulaştırma ve Altyapı Bakanlığı, *Gemiadamları ve Kılavuz Kaptanlar Yönetmeliği*.
- Türk Loydu (TL), *Gemi Sınıflandırma ve Yapım Kuralları – Makineler ve Elektrik Tesisatı*.
- 6331 Sayılı *İş Sağlığı ve Güvenliği Kanunu* ve *ILO Denizcilik Çalışma Sözleşmesi (MLC 2006)*.
