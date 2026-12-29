[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Akustik Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Akustik Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Sessizliğin mühendisliği; mekanın geometrisini, malzemenin gözenek fiziğini ve insan işitme algısını aynı desibel bütçesinde dengelemektir.”*

Bu modül, **Akustik Mühendisliği** alanında mimari akustik, çevresel gürültü haritalama, yapı içi ses yalıtımı, elektroakustik ve endüstriyel titreşim/gürültü kontrolü projelerinin tabi olduğu uluslararası ve ulusal standartları, ölçüm sınıflarını ve mesleki sertifikasyon yol haritasını sunar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Oda Akustiği Ölçümü** | **ISO 3382-1 / -2 / -3** | ISO | Konser salonları (`-1`), sıradan odalar (`-2`) ve açık ofislerde (`-3`) çınlama süresi (`T60`), `C80`, `D50` ve `STI` ölçümleri. |
| **Çevresel Gürültü** | **ISO 1996-1 / -2 & AB 2002/49/EC** | ISO / AB | Çevresel gürültü tanımlama, ölçme ve stratejik gürültü haritalama (`L_den`, `L_night`). |
| **Yapı İçi Ses Yalıtımı** | **ISO 16283 & ISO 717-1 / -2** | ISO | Hava doğuşlu (`R'_w`, `D_nT,w`) ve darbe sesi (`L'_nT,w`) saha ölçümü ve tek sayı değerlendirme. |
| **Ses Yutuculuk** | **ISO 354 / ISO 11654** | ISO | Çınlama odasında yutuculuk katsayısı (`α_s`) ölçümü ve `A–E` sınıfı ağırlıklı yutuculuk (`α_w`). |
| **Ses Ölçer Kalibrasyonu** | **IEC 61672-1 (Sınıf 1 / Sınıf 2)** | IEC | Elektroakustik ses seviyesi ölçer performans, frekans ağırlıklandırma (`A, C, Z`) ve tolerans şartları. |
| **Konuşma Anlaşılırlığı** | **IEC 60268-16 (STI)** | IEC | Acil anons ve genel seslendirme sistemlerinde Konuşma İletim İndeksi (`0–1`) ölçümü. |
| **İş Sağlığı ve Gürültü** | **ISO 9612 & OSHA / ÇSGB Yönetmeliği** | ISO / ÇSGB | İşyeri günlük gürültü maruziyeti (`L_EX,8h`: 80/85/87 dB(A) eylem ve sınır değerleri). |
| **Ulusal Mevzuat / Uzmanlık** | **Binaların Gürültüye Karşı Korunması (TR) / INCE** | ÇŞİDB / INCE | Türkiye A–F akustik performans sınıfı (akustik rapor uzmanlığı) ve uluslararası gürültü kontrol sertifikası. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Akustik mühendisliği saha raporları yasal geçerlilik taşımak için aşağıdaki ölçüm ve sınır ilkelerini sağlar:

1. **Çevresel Gürültü Göstergeleri (ISO 1996 / AB END):** Günlük ortalama gürültü göstergesi `L_den` (gündüz–akşam–gece), akşam (`19:00–23:00`) periyoduna **+5 dB**, gece (`23:00–07:00`) periyoduna ise uyku bozulması cezası olarak **+10 dB** eklenerek logaritmik enerji ortalamasıyla hesaplanır.
2. **Yasal Ölçüm Enstrümantasyonu:** Mimari ve çevresel resmi ölçümlerde **IEC 61672-1 Sınıf 1** hassasiyetinde ses seviyesi ölçer ve **IEC 60942 Sınıf 1** akustik kalibratör kullanılır; ölçüm öncesi/sonrası kalibrasyon sapması `≤ ±0.5 dB` olmalıdır.
3. **Bina Akustik Sınıflandırması (TR BGKKHY / ISO 717):** Konutlar arası bölme duvarlarda yeni binalarda minimum C sınıfı hedeflenir (ör. hava doğuşlu `D_nT,w ≥ 52 dB`, darbe sesi `L'_nT,w ≤ 54 dB`).
4. **Konuşma İletim İndeksi (IEC 60268-16):** Acil durum sesli tahliye (PAVA) sistemlerinde minimum kabul eşiği genellikle `STI ≥ 0.50` (iyi anlaşılırlık için `≥ 0.60`) olarak şart koşulur.

---

## 3. Çözümlü Mühendislik Vakası: Konferans Salonu Çınlama Süresi (`T60`) ve `L_den` Hesabı

**Senaryo:** Hacmi $V = 1200\text{ m}^3$ olan bir konferans salonunda `500 Hz` oktav bandında toplam mevcut eşdeğer ses yutma alanı $A_0 = 85\text{ m}^2$ (Sabin) olarak ölçülmüştür. ISO 3382-2 uyarınca konuşma odaklı ideal çınlama süresi `T60 = 0.80 s` hedeflenmektedir. Gerekli ilave eşdeğer yutma alanını (`ΔA`) **Sabine** denklemiyle bulunuz. Ayrıca aynı binanın dış cephesinde ölçülen `L_day = 60 dB(A)`, `L_evening = 56 dB(A)` ve `L_night = 50 dB(A)` değerleri için **ISO 1996-1 `L_den`** seviyesini hesaplayınız.

**Çözüm:**
1. **Mevcut ve hedef çınlama süresi (Sabine denklemi, 20°C):**
   $$T_{60} = \frac{0{,}161 \cdot V}{A}$$
   Mevcut durumda:
   $$T_{60,\text{mevcut}} = \frac{0{,}161 \times 1200}{85} = 2{,}27\text{ s}$$
   `0.80 s` hedefi için gereken toplam yutma alanı:
   $$A_{\text{hedef}} = \frac{0{,}161 \times 1200}{0{,}80} = 241{,}5\text{ m}^2 \implies \Delta A = 241{,}5 - 85 = 156{,}5\text{ m}^2\text{ Sabin}$$
   *Mühendislik yorumu:* ISO 11654 Sınıf A (`α_w = 0.90`) bir tavan/duvar paneli seçilirse yaklaşık $156{,}5 / 0{,}90 \approx 174\text{ m}^2$ kaplama alanı yeterlidir. (Yutma oranı `ᾱ > 0.3` çıktığında Eyring formülüyle doğrulama yapılmalıdır.)
2. **Gündüz-Akşam-Gece Gürültü Göstergesi (`L_den`):**
   $$L_{\text{den}} = 10 \log_{10}\left[\frac{1}{24}\left(12 \cdot 10^{60/10} + 4 \cdot 10^{(56+5)/10} + 8 \cdot 10^{(50+10)/10}\right)\right]$$
   İç terimler: $12 \times 10^6 = 1{,}2 \times 10^7$, $4 \times 10^{6{,}1} \approx 5{,}036 \times 10^6$, $8 \times 10^6 = 8{,}0 \times 10^6$.
   Toplam / 24 = $2{,}5036 \times 10^7 / 24 \approx 1{,}043 \times 10^6$:
   $$L_{\text{den}} = 10 \log_{10}(1{,}043 \times 10^6) \approx 60{,}2\text{ dB(A)}$$

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Uzmanlık Ağırlıkları (D1–D4 Akustik Uzmanlığı / INCE):**
1. **Temel Akustik ve Desibel Matematiği (%25):** Dalga denklemi, oktav bantları, logaritmik toplama ve dB(A/C).
2. **Mimari Akustik ve Yalıtım (%30):** ISO 3382, ISO 16283, ISO 717, Sabine/Eyring ve yutucu tasarımı.
3. **Çevresel ve Endüstriyel Gürültü (%25):** ISO 1996, ISO 9612, gürültü bariyerleri ve titreşim yalıtımı.
4. **Ölçüm, Simülasyon ve Mevzuat (%20):** IEC 61672, ray-tracing yazılımları (ODEON/CATT) ve STI doğrulama.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **ISO 3382 Ölçüm & Simülasyon Dosyası:** `T30`, `EDT`, `C50/C80` ve `STI` öncesi/sonrası karşılaştırması.
- [ ] **Bina Akustik Performans Raporu:** Kat planı, kesit detayları ve `D_nT,w` / `L'_nT,w` hesap föyleri.
- [ ] **Çevresel Gürültü Haritası:** `L_den` / `L_night` izofon eğrileri ve bariyer optimizasyonu.
- [ ] **İşyeri Gürültü Dozimetri Raporu:** ISO 9612 görev tabanlı `L_EX,8h` ve kişisel koruyucu (SNR/HML) hesabı.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Akustik Test / Saha Mühendisi | ISO 16283 ve ISO 1996 ölçümleri, veri işleme ve kalibrasyon takibi. |
| **Kıdemli (L5)** | Senior Acoustic Consultant | Mimari akustik simülasyonu, yasal akustik rapor imzası ve yalıtım detaylandırma. |
| **Kurmay (L6)** | Lead NVH / Environmental Acoustics Architect | Otomotiv/havacılık NVH veya kent ölçekli gürültü eylem planı liderliği. |
| **Başmimar (L7+)** | Principal Acoustician / Partner | Uluslararası konser salonu, metro ve büyük altyapı projelerinde baş danışmanlık. |

---

## 6. Öz Değerlendirme Soruları

1. Sabine denklemi hangi ortalama yutuculuk katsayısı (`ᾱ`) sınırından sonra anlamlı hata vermeye başlar ve yerine hangi denklem tercih edilir?
2. `R_w` (laboratuvar) ile `D_nT,w` (saha) göstergeleri arasındaki farkı yan yol (flanking) iletimi açısından açıklayınız.
3. IEC 61672-1 Sınıf 1 ve Sınıf 2 ses seviyesi ölçerlerin frekans ağırlıklandırma tolerans farkları hangi uygulamalarda belirleyicidir?
4. `L_den` hesabında gece periyoduna `+10 dB` ceza eklenmesinin istatistiksel ve fizyolojik nedenini açıklayınız.
5. Açık ofislerde ISO 3382-3 kapsamında ölçülen `D_2,S` ve `r_D` (dikkat dağıtma mesafesi) parametreleri neyi ifade eder?

---

## Kaynakça

1. ISO (2009–2012). *ISO 3382-1 / -2 / -3: Acoustics — Measurement of Room Acoustic Parameters*.
2. ISO (2016–2017). *ISO 1996-1 / -2: Acoustics — Description, Measurement and Assessment of Environmental Noise*.
3. ISO (2014–2020). *ISO 16283 Series* & *ISO 717-1 / -2: Rating of Sound Insulation in Buildings and of Building Elements*.
4. IEC (2013). *IEC 61672-1: Electroacoustics — Sound Level Meters — Part 1: Specifications*.
5. IEC (2020). *IEC 60268-16: Sound System Equipment — Objective Rating of Speech Intelligibility by Speech Transmission Index*.
6. T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı. *Binaların Gürültüye Karşı Korunması Hakkında Yönetmelik*.
