[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Harita ve Kadastro: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Harita ve Kadastro · Kademe 06 Ders ve Uygulama Modülü*

> *“Mülkiyet güvencesi ve mühendislik yapılarının doğruluğu, arazideki her açı, her baz uzunluğu ve her datum dönüşümünün milimetrik titizliğine dayanır.” — **Geodezi ve Kadastro İlkesi***

Bu modül, **Harita ve Kadastro** önlisans birikimini Türkiye Ulusal Datum standartlarına, BÖHHBÜY teknik kurallarına, kadastro mevzuatına, İHA/GNSS uygulamalarına ve doğrulanabilir bir ölçme portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Harita Üretim Standardı** | **BÖHHBÜY (Büyük Ölçekli Harita ve Harita Bilgileri Üretim Yönetmeliği)** | Harita Genel Müd. / TKGM | Jeodezik ağ, poligon, nirengi, detay ölçümü, ITRF96/TUREF ve doğruluk toleransları. |
| **Referans Çerçevesi** | **TUREF / ITRF96 (2005.0 Epoğu) & TUSAGA-Aktif (CORS-TR)** | TKGM / HGM | Türkiye’nin resmi 3B koordinat ve gerçek zamanlı kinematik (RTK) düzeltme ağı. |
| **Kadastro ve Mülkiyet** | **3402 Sayılı Kadastro Kanunu / 5368 Sayılı LİHKAB** | TKGM | Sınır tespiti, aplikasyon, cins değişikliği, birleştirme ve lisanslı harita bürosu süreçleri. |
| **İHA / Fotogrametri** | **SHGM İHA-0 / İHA-1 Pilotluk Sertifikası (SHT-İHA)** | SHGM | İnsansız hava aracı ile ortofoto, sayısal yükseklik modeli (SYM/DSM) ve hacim hesabı. |
| **CBS / Mekânsal Veri** | **ISO 19115 / INSPIRE / TUCBS** | ISO / ÇŞİDB | Ulusal coğrafi veri metaveri, projeksiyon ve katman birlikte çalışabilirliği. |
| **Mesleki Yeterlilik** | **MYK Harita Teknikeri / Arazi Ölçüm Elemanı** | MYK | Total Station, nivo ve GNSS cihazı ile saha ölçümü ve ofis dengeleme yeterliliği. |
| **Kalite & İSG** | **ISO 9001 / 6331 Sayılı Kanun / ISO 45001** | ISO / ÇSGB | Şantiye, yol kenarı ve yüksek gerilim hatları yakınında reflektörlü güvenli çalışma. |
| **Cihaz Kalibrasyonu** | **ISO 17123 (Optik / GNSS / Nivo Saha Testleri)** | ISO / TSE | Total Station ve nivo aletlerinde sistematik hata kontrolü ve doğrulama. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

Kamu (TKGM, KGM, DSİ, belediyeler) teknik alımları ve özel sektör/LİHKAB uygulamalı yeterliklerinde dört çekirdek alan belirleyicidir:

1. **Jeodezik Ölçüm, Poligon ve Nivelman (%30):** Dayalı/kapalı poligon hesapları, açı ve koordinat kapanış hataları, geometrik/trigonometrik nivelman ve prizmatik aplikasyon.
2. **GNSS, TUSAGA-Aktif ve Datum Dönüşümleri (%25):** 3° ve 6° dilim (TM/UTM) merkez meridyeni seçimi, ölçek faktörü, ED50–ITRF96 dönüşümü ve jeoit ondülasyonu (TG-20).
3. **Mevzuat, Kadastro ve İmar Uygulamaları (%25):** 3194 Sayılı İmar Kanunu (18. madde/DOP), 3402/22-a yenileme, tescile konu harita düzeni ve parsel alan hesabı.
4. **CAD / CBS ve İHA Fotogrametrisi (%20):** Netcad/AutoCAD Civil 3D, QGIS/ArcGIS veri tabanı, poligon/sayısallaştırma doğrulaması ve GCP (yer kontrol noktası) dağıtımı.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** 5 kenarlı (n = 5) **kapalı bir poligon** ağında ölçülen iç açıların toplamı `Σβ = 539° 58' 40"` olarak bulunmuştur. Toplam çevre uzunluğu `ΣS = 680,00 m`’dir. Koordinat farklarının cebirsel toplamları `f_y = +0,036 m` ve `f_x = -0,048 m` olarak elde edilmiştir.
BÖHHBÜY kapsamında açı kapanış hatasını ve doğrusal (çizgisel) kapanış hatasını hesaplayıp ölçümün izin verilen sınırlar içinde olup olmadığını kontrol ediniz (Açı sınır değeri `f_β,max = 1,5' × √n`, doğrusal sınır oranı 1/5.000 varsayılsın).

**Çözüm:**

1. **İç açı teorik toplamı ve açı kapanış hatası (`f_β`):**
   - Teorik toplam: `(n − 2) × 180° = (5 − 2) × 180° = 540° 00' 00"`
   - `f_β = 539° 58' 40" − 540° 00' 00" = −01' 20" = −80"`
   - İzin verilen sınır: `f_β,max = 1,5' × √5 = 90" × 2,236 ≈ ±201"` (|80"| ≤ 201" → **Kabul edilir**).
   - Her köşeye eklenecek düzeltme: `+80" / 5 = +16"`.
2. **Doğrusal kapanış hatası (`f_s`) ve bağıl hata:**
   - `f_s = √(f_y² + f_x²) = √(0,036² + (−0,048)²) = √(0,001296 + 0,002304) = √0,0036 = 0,060 m` (6,0 cm).
   - Bağıl hata oranı: `f_s / ΣS = 0,060 / 680 = 1 / 11.333`.
   - 1/11.333 < 1/5.000 olduğundan poligon **kabul sınırları içindedir**.

**Ofis İşlemi:** Düzeltme dağıtımında her kenara kendi uzunluğuyla orantılı olarak `Δy_i = −(f_y / ΣS) × S_i` ve `Δx_i = −(f_x / ΣS) × S_i` düzeltmeleri uygulanır ve kesin koordinatlar kaydedilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Poligon ve Nivelman Dengeleme Defteri:** Saha ham verisi, hata denetimi ve düzeltilmiş koordinat çizelgesi.
- [ ] **Aplikasyon ve İmar Krokisi:** 3° TM ITRF96 koordinatlı, lejant ve ölçek çubuğu eksiksiz 2 CAD çizimi.
- [ ] **GNSS RTK Ölçüm Raporu:** PDOP, sabit (Fixed) çözüm, anten yüksekliği ve TUSAGA-Aktif oturum özeti.
- [ ] **CBS Katman ve Metaveri Dosyası:** QGIS/ArcGIS projesi + TUCBS/ISO 19115 uyumlu öznitelik tablosu.
- [ ] **İHA Ortofoto/Hacim Çalışması:** Yer kontrol noktası (GCP) RMS hata raporu içeren kazı-dolgu analizi.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Harita Teknikeri / Topograf | Total Station, nivo ve GNSS saha ölçümü, temel CAD çizimi ve aplikasyon desteği. |
| **Deneyimli (2–5 yıl)** | Kıdemli Topograf / CBS Operatörü | Şantiye kübaj hesabı, poligon ağı kurma, İHA uçuş/işleme (SHGM sertifikalı). |
| **Lider (5+ yıl)** | Ölçme Şefi / LİHKAB Teknik Sorumlusu | Büyük altyapı ölçme ekibi yönetimi, BÖHHBÜY kontrolü ve kurum onay dosyaları. |
| **DGS / İleri Kariyer** | Harita / Geomatik Mühendisi | DGS ile lisans tamamlama; HKMO kaydı ve LİHKAB sınav hakkı. |

---

## 6. Öz Değerlendirme Soruları

1. **Türkiye’de güncel büyük ölçekli harita üretiminde ve kadastro çalışmalarında resmi olarak kullanılan koordinat referans sistemi hangisidir?**
   a) NAD83 · b) TUREF / ITRF96 (2005.0) · c) WGS72 · d) OSGB36
2. **İHA ile üretilecek yüksek hassasiyetli bir ortofoto projesinde mutlak konum doğruluğunu sağlamak için araziye yerleştirilen ve GNSS ile ölçülen noktalara ne ad verilir?**
   a) Aplikasyon kazığı · b) Yer Kontrol Noktası (GCP) · c) Repere direği · d) Prizma ofseti
3. **1/1.000 ölçekli bir haritada 0,2 mm’lik çizim hassasiyeti arazide kaç cm’ye karşılık gelir?**
   a) 2 cm · b) 10 cm · c) 20 cm · d) 200 cm
4. **3402 Sayılı Kadastro Kanunu ve 5368 Sayılı Kanun kapsamında tescile tabi olmayan aplikasyon ve sınır tespiti işlemlerini yürütmeye yetkili özel bürolar hangileridir?**
   a) YMM · b) LİHKAB (Lisanslı Harita Kadastro Mühendislik Bürosu) · c) OSGB · d) SPK
5. **Yukarıdaki poligonda 6 kenar olsaydı iç açıların teorik toplamı kaç derece olurdu?**

**Yanıt Anahtarı:** 1-b · 2-b · 3-c (`0,2 mm × 1000 = 200 mm = 20 cm`) · 4-b · 5- `(6 − 2) × 180° = 720°`.

---

## Kaynakça

- *Büyük Ölçekli Harita ve Harita Bilgileri Üretim Yönetmeliği (BÖHHBÜY)*, T.C. Cumhurbaşkanlığı / HGM.
- 3402 Sayılı *Kadastro Kanunu*, 3194 Sayılı *İmar Kanunu* ve 5368 Sayılı *LİHKAB Kanunu*.
- TKGM, *TUSAGA-Aktif (CORS-TR) Kullanım Esasları* ve *TUCBS Standartları*.
- SHGM, *İnsansız Hava Aracı Sistemleri Talimatı (SHT-İHA)*.
- ISO 17123 Serisi: *Optics and optical instruments — Field procedures for testing geodetic and surveying instruments*.
