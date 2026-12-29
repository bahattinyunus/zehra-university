[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Mekatronik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Mekatronik · Kademe 06 Ders ve Uygulama Modülü*

> *“Mekatronik bir hattın kesintisiz çalışması; mekaniğin hassasiyetine, elektriğin güvenliğine ve PLC yazılımının arıza-emniyetli (fail-safe) kurgusuna eşzamanlı bağlıdır.” — **Endüstriyel Otomasyon İlkesi***

Bu modül, **Mekatronik** önlisans birikimini PLC/IEC 61131-3 programlama standartlarına, makine emniyeti ve elektrik yönetmeliklerine (EN ISO 13849-1, EN 60204-1), robotik/pnömatik otomasyona ve doğrulanabilir bir bakım/devreye alma portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **PLC Programlama** | **IEC 61131-3** | IEC | LD, FBD, ST, IL ve SFC standart PLC dilleri; veri tipleri ve modüler fonksiyon blokları (FB/FC). |
| **Makine Elektrik Güvenliği** | **TS EN 60204-1** | IEC / TSE | Pano kablolaması, koruma iletkeni (PE), acil stop (NC kontak), renk kodları ve yalıtım testleri. |
| **Fonksiyonel Makine Emniyeti** | **TS EN ISO 13849-1 (PLa–PLe)** | ISO / TSE | Güvenlik röleleri, ışık perdeleri, acil durdurma devrelerinde performans seviyesi tasarımı. |
| **Endüstriyel Robot Güvenliği** | **TS EN ISO 10218-1/2 & ISO/TS 15066** | ISO | Robot hücre koruma çiti, emniyetli hız, cobot kuvvet/basınç sınırları ve öğretici (teach) modu. |
| **Hız Kontrol & Sürücüler** | **IEC 61800 / CE Makine Emniyeti Yön.** | IEC / AB | AC frekans invertörleri (VFD), servo sistemler, EMC filtreleme ve CE uygunluk dosyası. |
| **Üretici Sertifikasyonları** | **Siemens SITRAIN (TIA Portal) / Festo Didactic** | Siemens / Festo | S7-1200/1500, Profinet/Modbus, HMI, elektropnömatik ve elektrohidrolik uygulama belgeleri. |
| **Mesleki Yeterlilik** | **MYK Mekatronik / Endüstriyel Otomasyon** | MYK | Sensör kalibrasyonu, arıza bulma, pano toplama ve devreye alma uygulamalı belgesi. |
| **İSG & LOTO** | **6331 Sayılı Kanun / ISO 45001** | ÇSGB / ISO | Elektrik, pnömatik (artık basınç tahliyesi) ve hidrolik enerji izolasyonu (Kilitleme–Etiketleme). |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

Festo/Siemens sertifika sınavları ve otomotiv/üretim tesisleri bakım teknikeri alımlarında ölçülen dört temel eksen:

1. **PLC, HMI ve Endüstriyel Haberleşme (%30):** Mühürleme, zamanlayıcı (TON/TOF), sayıcı (CTU), analog ölçekleme (NORM_X/SCALE_X), PROFINET/Modbus-RTU topolojisi ve çevrimiçi izleme.
2. **Elektrik Panosu ve Makine Emniyeti (%25):** 24 V DC kumanda – 400 V AC güç devresi ayrımı, termik-manyetik koruma, kontaktör/röle seçimi ve acil stop (çift kanal NC) mantığı.
3. **Pnömatik, Hidrolik ve Mekanik Aktüatörler (%25):** 5/2 ve 5/3 yön kontrol valfleri, hız kontrol (kısıcı) valfler, silindir kuvvet hesabı, step/servo motor enkoder geri bildirimi.
4. **Arıza Teşhisi ve Bakım Yönetimi (%20):** Multimetre ile süreklilik/gerilim/akım ölçümü, osiloskop temelleri, kök neden analizi, MTBF/MTTR ve LOTO.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Otomatik bir paketleme hattında iki tasarım doğrulaması yapılacaktır:
- **(a) Analog Sensör Ölçekleme:** **0–10 bar** ölçüm aralığına sahip bir basınç transmitteri **4–20 mA** çıkış vermektedir. PLC’nin analog giriş kartı **12,0 mA** okuduğunda ekranda gösterilmesi gereken gerçek basınç değerini hesaplayınız.
- **(b) Pnömatik Silindir Kuvveti:** Piston çapı **D = 50 mm** olan çift etkili bir pnömatik silindir **P = 6 bar (0,6 N/mm²)** etkin basınçta çalışmaktadır. Sürtünme ve kaçak kayıplarını kapsayan verim katsayısı **η = 0,85** ise itme (ileri) kuvvetini hesaplayınız.

**Çözüm:**

**(a) Lineer 4–20 mA Ölçekleme:**
- Formül: `Basınç = ((I − I_min) / (I_max − I_min)) × (P_max − P_min) + P_min`
- `Basınç = ((12 − 4) / (20 − 4)) × (10 − 0) = (8 / 16) × 10 = 5,0 bar`
- *(Ters kontrol: 0 mA okunursa açık devre/kablo kopması arızası verilir; canlı sıfır 4 mA’nın avantajı budur!)*

**(b) Pnömatik İtme Kuvveti:**
- Piston alanı: `A = π × D² / 4 = 3,1416 × 50² / 4 = 1.963,5 mm²`
- Teorik kuvvet: `F_teorik = P × A = 0,6 N/mm² × 1.963,5 mm² = 1.178,1 N`
- Etkin itme kuvveti: `F_etkin = F_teorik × η = 1.178,1 × 0,85 = 1.001,4 N ≈ 1,00 kN` (yaklaşık 102 kgf).

**Emniyet Notu:** Geri dönüş (çekme) kuvvetinde mil kesit alanı çıkarılmalıdır; ayrıca bakım öncesi 3/2 manuel tahliye valfiyle hat havası boşaltılıp LOTO kilidi takılmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **PLC & HMI Otomasyon Projesi:** Yıldız-üçgen veya konveyör ayırma uygulaması için yorum satırlı Ladder/ST kodu ve I/O adres listesi.
- [ ] **Elektrik & Pnömatik Şema Seti:** EPLAN/FluidSIM benzeri çizilmiş 24 V DC kumanda, güç ve 5/2 valf devre şeması.
- [ ] **Analog Ölçekleme & Sensör Seçim Föyü:** Endüktif/kapasitif/optik/ultrasonik sensör karşılaştırması ve NPN/PNP bağlantı şeması.
- [ ] **Arıza Giderme Raporları (5 vaka):** Belirti, ölçüm noktası, multimetre değeri, kök neden ve çözüm adımı.
- [ ] **LOTO & Emniyet Doğrulama Kartı:** Elektrik + basınçlı hava izolasyonu kontrol listesi.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Mekatronik Bakım Teknikeri / Pano Montaj | Periyodik bakım, sensör değişimi, kablo etiketleme ve temel PLC izleme. |
| **Deneyimli (2–5 yıl)** | Otomasyon Teknikeri / Devreye Alma | VFD/servo parametre ayarı, TIA Portal arıza çözümü ve robot hücre bakımı. |
| **Lider (5+ yıl)** | Bakım Şefi / Hat Otomasyon Sorumlusu | OEE iyileştirme, yedek parça kritiklik analizi, ISO 13849 ve ekip yönetimi. |
| **DGS / İleri Kariyer** | Mekatronik / Elektrik-Elektronik Müh. | DGS ile lisans tamamlama; SCADA/IIoT veya fonksiyonel emniyet uzmanlığı. |

---

## 6. Öz Değerlendirme Soruları

1. **Endüstriyel sensörlerde 0–20 mA yerine 4–20 mA çıkış standardının tercih edilmesinin en önemli nedeni nedir?**
   a) Daha az akım çekmesi · b) Kablo kopması/sensör arızasının (0 mA) gerçek sıfır ölçümünden (4 mA) ayırt edilebilmesi · c) AC çalışması · d) Ekran gerektirmemesi
2. **TS EN 60204-1’e göre güvenlik devresindeki acil durdurma (Emergency Stop) butonunda hangi kontak tipi kullanılmalıdır?**
   a) Normalde Açık (NO) · b) Normalde Kapalı (NC – pozitif açmalı) · c) Yalnızca optik sensör · d) Kapasitif kontak
3. **IEC 61131-3 standardında tanımlı programlama dillerinden hangisi yüksek seviye metin tabanlı (Pascal benzeri) bir dildir?**
   a) LD · b) FBD · c) ST (Structured Text) · d) SFC
4. **Pnömatik sistemde çift etkili bir silindirin itme kuvveti ile çekme kuvveti kıyaslandığında hangisi doğrudur?**
   a) Çekme her zaman büyüktür · b) Eşittirler · c) İtme kuvveti piston mil kesitinden dolayı çekmeden büyüktür · d) Basınçtan bağımsızdır
5. **4–20 mA çıkışlı 0–200 °C sıcaklık sensörü 8 mA üretiyorsa ölçülen sıcaklık kaç °C’dir?**

**Yanıt Anahtarı:** 1-b · 2-b · 3-c · 4-c · 5- `((8 − 4) / (20 − 4)) × 200 = (4/16) × 200 = 50 °C`.

---

## Kaynakça

- IEC, *IEC 61131-3: Programmable controllers — Programming languages*.
- TSE, *TS EN 60204-1: Makinalarda Güvenlik — Makinaların Elektrik Donanımı*.
- TSE, *TS EN ISO 13849-1: Kumanda Sistemlerinin Güvenlikle İlgili Bölümleri*.
- TSE, *TS EN ISO 10218-1/2: Robotlar ve Robotik Cihazlar — Güvenlik Gereksinimleri*.
- Festo Didactic & Siemens SITRAIN, *Endüstriyel Otomasyon ve PLC Eğitim Dokümanları*.
