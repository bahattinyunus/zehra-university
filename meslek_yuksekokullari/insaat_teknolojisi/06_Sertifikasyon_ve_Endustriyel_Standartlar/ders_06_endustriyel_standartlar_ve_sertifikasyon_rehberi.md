[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 İnşaat Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *İnşaat Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Depreme dayanıklı bir yapı, yalnızca hesap raporunda değil; şantiyede alınan doğru beton numunesinde, doğru etriye kancasında ve kusursuz kür uygulamasında ayakta kalır.” — **Yapı Teknolojisi İlkesi***

Bu modül, **İnşaat Teknolojisi** önlisans birikimini Türk yapı yönetmeliklerine (TS 500, TBDY 2018), beton ve malzeme standartlarına (TS EN 206), MYK şantiye yeterliliklerine ve doğrulanabilir bir uygulama portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Betonarme Tasarım** | **TS 500** | TSE | Betonarme yapıların tasarım ve yapım kuralları, paspayı, kenetlenme ve etriye sıklaştırma. |
| **Deprem Yönetmeliği** | **TBDY 2018 (Türkiye Bina Deprem Yönetmeliği)** | AFAD / ÇŞİDB | Deprem yer hareketi düzeyleri, süneklik düzeyi yüksek eleman detayları ve beton sınıfı alt sınırı (C25+). |
| **Taze/Sertleşmiş Beton** | **TS EN 206 & TS EN 12350 / 12390** | TSE | Beton sınıfları (C25/30, C30/37), çökme (slump) sınıfı, numune alma ve küp/silindir basınç dayanımı testi. |
| **Yapı Çeliği / Donatı** | **TS 708 (B420C / B500C)** | TSE | Nervürlü donatı çeliklerinin akma, çekme ve uzama şartları ile çekme/eğme deneyi. |
| **Yapı Denetimi & EBİS** | **4708 Sayılı Yapı Denetimi Kanunu / EBİS** | ÇŞİDB | Çipli beton numune takibi (Elektronik Beton İzleme Sistemi), kalıp/donatı tutanağı ve şantiye kontrolü. |
| **Mesleki Yeterlilik** | **MYK İnşaat İşçiliği / Kalıpçı / Demirci / Laboratuvar** | MYK | Tehlikeli ve çok tehlikeli işlerde zorunlu uygulamalı yeterlilik belgesi; 5 yıl geçerli. |
| **İSG & Yüksekte Çalışma** | **6331 Sayılı Kanun / Yapı İşlerinde İSG Yön. / ISO 45001** | ÇSGB / ISO | İskele uygunluğu, yaşam hattı, kenar koruma, kazı güvenliği ve LOTO. |
| **Kalite & Enerji** | **ISO 9001 / TS 825 (Binalarda Isı Yalıtım)** | ISO / TSE | Şantiye kalite kontrol planı (ITP) ve ısı yalıtım/mantolama kuralları. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

MYK şantiye/laboratuvar yeterlilikleri, yapı denetim saha mülakatları ve kamu (ÇŞİDB, KGM, DSİ, TOKİ) teknik değerlendirmeleri dört temel bileşene odaklanır:

1. **Yapı Malzemeleri ve Beton Teknolojisi (%30):** Kıvam/slump (S1–S5), hava içeriği, kür süresi (28 gün), su/çimento oranı ve TS EN 206 dayanım uygunluk değerlendirmesi.
2. **Proje Okuma, Metraj ve Hakediş (%25):** Kalıp planı, donatı icmali, poz numaraları (ÇŞİDB Birim Fiyat), yaklaşık maliyet ve yeşil defter.
3. **Uygulama Kalite Kontrolü (%25):** Kalıp şakülü, paspayı takozu, 135° deprem etriye kancası, soğuk derz önleme ve vibrasyon tekniği.
4. **İSG, Yapı Denetim ve Mevzuat (%20):** EBİS numune alma prosedürü, iskele etiket kontrolü, kazı iksası ve yapı ruhsatı süreçleri.

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Bir konut projesinin 3. kat kolonlarına **C30/37** sınıfı hazır beton dökülmüştür. TS EN 206 ve EBİS kurallarına göre alınan 150 mm’lik küp numunelerin 28 günlük basınç kırımı sonuçları (kN cinsinden) şöyledir: `895 kN`, `860 kN`, `875 kN` ve `795 kN`. (Küp alanı: `A = 150 × 150 = 22.500 mm²`).
Gerilmeleri (MPa = N/mm²) hesaplayıp TS EN 206 uygunluk ölçütlerini (`f_cm ≥ f_ck + 4` veya sürekli üretimde ortalama ve bireysel en düşük `f_ci ≥ f_ck − 4`) kontrol ediniz. C30/37 için küp karakteristik dayanımı `f_ck,cube = 37 MPa`’dır.

**Çözüm:**

1. **Bireysel basınç dayanımları (`σ = F / A`):**
   - `895.000 / 22.500 = 39,78 MPa`
   - `860.000 / 22.500 = 38,22 MPa`
   - `875.000 / 22.500 = 38,89 MPa`
   - `795.000 / 22.500 = 35,33 MPa`
2. **Ortalama dayanım (`f_cm`):**
   - `(39,78 + 38,22 + 38,89 + 35,33) / 4 = 152,22 / 4 = 38,06 MPa`
3. **TS EN 206 uygunluk denetimi (`f_ck,cube = 37 MPa`):**
   - **Bireysel alt sınır:** `f_ci ≥ 37 − 4 = 33,0 MPa`. En düşük numune `35,33 MPa ≥ 33,0 MPa` → **Sağlar.**
   - **Grup ortalaması (ilk üretim için `f_ck + 4 = 41,0 MPa`; sürekli üretim için tipik `f_ck + 1` veya `f_ck + 2` aralığı değerlendirilir):** İlk üretim kontrol kuralına göre `38,06 MPa < 41,0 MPa` olduğundan **uyarı / yeniden değerlendirme** gerekir.

**Şantiye Kararı:** Sonuçlar statik proje müellifi ve yapı denetim kuruluşuna bildirilir; gerekirse TS EN 13791 kapsamında tahribatsız deney (Schmidt çekici/ultrason) veya karot numunesi ile yerinde dayanım doğrulanır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Kalıp & Donatı Kontrol Tutanağı:** TBDY 2018’e göre etriye aralığı, paspayı, bindirme boyu ve kanca açısı doğrulama formu.
- [ ] **Metraj ve Yeşil Defter Örneği:** 1 kat kolon-kiriş-döşeme için beton (m³), kalıp (m²) ve donatı (kg) hesabı.
- [ ] **Beton Numune ve Kür Kaydı:** Sıcaklık, slump, irsaliye saati ve EBİS barkod takip tablosu.
- [ ] **CAD Detay Okuma Paketi:** Temel–kolon birleşim ve su/ısı yalıtım kesit çizimi.
- [ ] **İSG İskele ve Kazı Kontrol Listesi:** Günlük şantiye güvenlik doğrulama raporu.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | İnşaat Teknikeri / Saha Kontrol Elemanı | Numune/slump kontrolü, donatı-kalıp ölçümü, metraj ve günlük şantiye raporu. |
| **Deneyimli (2–5 yıl)** | Kıdemli Saha Teknikeri / Metraj-Hakediş Uzmanı | Taşeron koordinasyonu, hakediş/yeşil defter, ITP takibi ve MYK/İSG uyumu. |
| **Lider (5+ yıl)** | Kaba/İnce İşler Şefi / Şantiye Sorumlusu | İş programı, maliyet kontrolü, yapı denetim onayları ve kabul süreçleri. |
| **DGS / İleri Kariyer** | İnşaat Mühendisi / Yapı Denetim Mühendisi | DGS ile lisans tamamlama; şantiye şefliği, statik veya proje yönetimi uzmanlığı. |

---

## 6. Öz Değerlendirme Soruları

1. **C30/37 beton sınıfı gösteriminde “30” ve “37” sayıları sırasıyla hangi değerleri ifade eder?**
   a) Çökme ve sıcaklık · b) 28 günlük karakteristik silindir ve küp basınç dayanımı (MPa) · c) Çimento ve su oranı · d) Maksimum agrega çapı
2. **TBDY 2018’e göre depreme dayanıklı betonarme binalarda etriye kanca açıları en az kaç derece olmalıdır?**
   a) 45° · b) 90° · c) 135° · d) 180°
3. **Hazır beton numunelerinin çip takılarak laboratuvara izlenebilir biçimde taşınmasını sağlayan sistem hangisidir?**
   a) ASOS · b) EBİS (Elektronik Beton İzleme Sistemi) · c) İYS · d) TUCBS
4. **TS 708’e göre B420C sınıfı nervürlü donatı çeliğinde “420” değeri neyi ifade eder?**
   a) Birim ağırlık · b) Karakteristik akma dayanımı (MPa) · c) Paspayı · d) Boy uzunluğu
5. **10 adet 30 × 60 cm kesitli ve 3,00 m yüksekliğindeki kolon için toplam kaç m³ beton gerekir?**

**Yanıt Anahtarı:** 1-b · 2-c · 3-b · 4-b · 5- `10 × (0,30 × 0,60 × 3,00) = 10 × 0,54 = 5,40 m³`.

---

## Kaynakça

- TSE, *TS 500: Betonarme Yapıların Tasarım ve Yapım Kuralları*.
- AFAD / ÇŞİDB, *Türkiye Bina Deprem Yönetmeliği (TBDY 2018)*.
- TSE, *TS EN 206: Beton — Özellik, Performans, İmalat ve Uygunluk* ve *TS 708: Çelik — Betonarme İçin*.
- 4708 Sayılı *Yapı Denetimi Hakkında Kanun* ve *Elektronik Beton İzleme Sistemi (EBİS) Tebliği*.
- *Yapı İşlerinde İş Sağlığı ve Güvenliği Yönetmeliği* ve *TS 825*.
