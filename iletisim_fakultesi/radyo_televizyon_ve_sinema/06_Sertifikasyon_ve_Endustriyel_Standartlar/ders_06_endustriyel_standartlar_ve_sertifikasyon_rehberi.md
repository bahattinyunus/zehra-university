[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Radyo Televizyon ve Sinema: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Radyo Televizyon ve Sinema · Kademe 06 Ders ve Uygulama Modülü*

> *“Ortam, mesajın ta kendisidir; teknolojinin biçimi toplumsal algıyı yeniden kurar.” — **Marshall McLuhan***

Bu modül, **Radyo Televizyon ve Sinema** akademik birikimini ulusal/uluslararası yayın ve sinema teslim standartlarına (**EBU R128**, **ITU-R BT.709/BT.2020**, **DCP/DCI**), telif ve müzik lisanslama kurallarına (**5846 sayılı FSEK**), yayın denetim mevzuatına (**6112 sayılı RTÜK Kanunu**), erişilebilirlik standartlarına (**WCAG 2.2**) ve teknik kalite kontrol (**QC**) onaylı bir yapım portfolyosuna dönüştürmek üzere tasarlanmıştır.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Yayın Ses Yüksekliği** | **EBU R128** | EBU | Televizyon/radyo yayında `-23.0 LUFS` entegre ses yüksekliği ve `-1.0 dBTP` tepe |
| **Renk Uzayı & Yayın** | **ITU-R BT.709 / BT.2020** | ITU | HD (Rec.709) ve UHD/HDR (Rec.2020 / PQ-HLG) renk doğruluğu |
| **Sinema Dağıtımı** | **DCI / DCP (Digital Cinema Package)** | DCI / SMPTE | `2K/4K` JPEG 2000 sıkıştırma, `XYZ` renk uzayı ve `24 fps` gösterim paketi |
| **Zaman Kodu & Senkron** | **SMPTE Timecode** | SMPTE | Çok kameralı kurgu, ses senkronu ve yayın akış doğrulaması |
| **Yayın & Telif Hukuku** | **6112 Sayılı Kanun / FSEK (5846)** | RTÜK / TBMM | Yayın ilkeleri, akıllı işaretler, senkronizasyon (*sync*) ve mekanik müzik lisansı |
| **Erişilebilirlik** | **WCAG 2.2 / Altyazı & Sesli Betimleme** | W3C / EBU | İşitme engelli kapalı altyazı (*CC*) ve görme engelli sesli betimleme (*AD*) |

---

## 2. Temel Yayın ve Sinema Teslim Parametrelerinin Karşılaştırması

| Teslim Hedefi | Hedef Ses Yüksekliği | Maks. Gerçek Tepe | Renk Uzayı | Kare Hızı / Çözünürlük |
| :--- | :---: | :---: | :---: | :---: |
| **Televizyon / EBU R128** | `-23.0 LUFS` (±0.5) | `-1.0 dBTP` | Rec.709 (SDR) | `25 fps` / `1920×1080` |
| **Podcast / Stereo Web** | `-16.0 LUFS` | `-1.0 dBTP` | — | `48 kHz / 24-bit WAV` |
| **YouTube / Dijital Video** | `-14.0 LUFS` | `-1.0 dBTP` | Rec.709 / sRGB | `24 / 25 / 30 fps` |
| **Sinema (DCP)** | Kalibre `-20 dBFS` referans | Oda SPL (85 dBC) | `12-bit XYZ` | `24 fps` / `2048×1080` (`2K`) |

*(Not: EBU R128'de sesin dinamik açıklığını tanımlayan **LRA** — Loudness Range — genellikle belgesel ve drama yapımlarında `7–15 LU`, haber bültenlerinde daha dar `4–7 LU` bandında tutulur.)*

---

## 3. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Sinema/Yayın Kuramı ve Mevzuat (%25):** Görsel anlatı dili, RTÜK koruyucu semboller, FSEK eser sahipliği, *clearance* (izin) ve müzik lisansları.
2. **Senaryo, Yapım Tasarımı ve Bütçe (%25):** Çekim senaryosu, *shot list*, çağrı kâğıdı (*call sheet*), sigorta ve telif zinciri (*chain of title*).
3. **Görüntü, Ses ve Post-Prodüksiyon (%25):** Kamera sensörü/log profilleri, üç nokta ışık, diyalog temizliği, EBU R128 miks ve Rec.709 renk düzenleme.
4. **QC, Dağıtım ve Erişilebilirlik (%25):** DCP oluşturma, altyazı okuma hızı (`≤ 17 karakter/sn`), sesli betimleme ve festival/platform teknik teslim şartnamesi.

```mermaid
flowchart LR
    A["Senaryo & Chain of Title (FSEK)"] --> B["Çekim: Log Profil & 24-bit Ses"]
    B --> C["Kurgu & SMPTE Senkron"]
    C --> D["Renk (Rec.709/XYZ) & Ses (-23 LUFS)"]
    D --> E["QC Denetimi, Altyazı & DCP Paket"]
    E -->|"Yayın & Festival Teslimi"| A
```

---

## 4. Adım Adım Uygulamalı Vaka: Kısa Belgesel Post-Prodüksiyon QC ve Teslimi

`18` dakikalık bir kısa belgeselin hem ulusal TV kanalı hem de uluslararası film festivali için final teslim paketini hazırlayalım:

1. **Telif ve İzin Denetimi (*Chain of Title*):** Röportaj verilen `5` kişinin yazılı muvafakatnamesi (*release form*), kullanılan arşiv görüntülerinin lisans belgesi ve özgün müzik bestecisinin senkronizasyon (*sync*) sözleşmesi tek bir klasörde arşivlenir. Eksik tek bir izin festival veya yayın reddinin en yaygın nedenidir.
2. **Ses Miksi ve Ölçümü:** Diyalog, ortam sesi (*ambience*) ve müzik ayrı kanallara (*stems: M&E — Music & Effects*) ayrılır ki yabancı ülkelerde dublaj/çeviri mümkün olsun. TV master çıktısı ölçüm cihazında **`-23.1 LUFS` entegre**, **`-1.3 dBTP` gerçek tepe** ve **`LRA = 10.2 LU`** ile **EBU R128** testini geçer.
3. **Renk ve Güvenli Alanlar:** DaVinci Resolve üzerinde kamera Log görüntüsü `Rec.709 Gamma 2.4` profiline dönüştürülür; yasal yayın sinyali sınırları (*broadcast legal range*) denetlenir ve alt yazıların *title-safe* alanı içinde kaldığı doğrulanır.
4. **Altyazı Standardı:** `.srt` kapalı altyazı dosyasında her satır en fazla `42` karakter, en fazla `2` satır ve saniyede ortalama `15–17` karakter okuma hızında senkronize edilir.
5. **Arşiv ve DCP:** Sıkıştırılmamış master (`ProRes 422 HQ` veya `DNxHR`), `M&E` ses kanalları ve `2K Flat` (1998×1080) **DCP** paketi sinema salonunda oynatılarak siyah kare, ölü piksel ve dudak senkronu (*A/V sync*) kontrolünden geçirilir.

---

## 5. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Festival / Yayın Onaylı Kısa Film veya Belgesel:** Renk/ses QC geçmiş ve erişilebilir altyazılı master.
- [ ] **Teknik QC ve Ses Ölçüm Raporu:** `-23 LUFS` / `-1 dBTP` ekran görüntüsü ve kare hızı/kodek beyanı.
- [ ] **Telif ve İzin (*Clearance*) Dosyası:** Örnek muvafakatname, müzik/stok lisans kaydı ve *cue sheet*.
- [ ] **Showreel (2–3 dk):** En güçlü sinematografi, kurgu veya ses tasarımı kesitlerinden oluşan odaklı seçki.

---

## 6. Radyo Televizyon ve Sinema Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Yapım Asistanı / Kurgu Operatörü / Kamera Asistanı | Set akışı, medya yönetimi (DIT), kaba kurgu ve teknik destek. |
| **Kıdemli (L5)** | Yönetmen / Görüntü Yönetmeni / Ses Tasarımcısı | Görsel-işitsel dil, miks/renk standardı ve ekip koordinasyonu. |
| **Lider (L6)** | Yapımcı / Post-Prodüksiyon Süpervizörü / Yayın Müd. | Bütçe, *chain of title*, QC onayı ve dağıtım stratejisi. |
| **Üst Düzey (L7+)** | Genel Yayın Yönetmeni / İdari Yapımcı | Kanal/stüdyo içerik politikası, finansman ve küresel satış. |

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Kulakta yüksek duyulan ses her zaman iyi mikslenmiş demektir":** Aşırı sıkıştırılmış (*compressed*) yüksek ses yorucudur ve EBU R128 yayın sisteminde otomatik olarak kısıldığında arka plan gürültüsü patlar. Önemli olan tepe değil **entegre algılanan ses yüksekliği (LUFS)** ve diyalog anlaşılırlığıdır.
- **"Müzik kütüphanesinde '10 saniye kuralı' vardır, kısa kesit telifsizdir":** Hukuken böyle bir "10 saniye" istisnası yoktur. FSEK kapsamında tanınabilir her telifli müzik kesiti yazılı lisans (*sync + master*) gerektirir.
- **"HD dosyayı doğrudan sinema projektörüne MP4 olarak göndermek yeterlidir":** Çoğu profesyonel sinema salonu yalnızca şifresiz/şifreli **DCP** paketini kabul eder; `MP4` gönderimi kare atlama, renk kayması ve ses kanal uyumsuzluğu doğurur.
- **"Showreel ne kadar uzun olursa o kadar etkileyicidir":** Yapımcılar ve yönetmenler çoğu zaman ilk `30` saniyede karar verir; `2` dakikalık kusursuz bir seçki, `8` dakikalık ortalama bir kolajdan çok daha güçlüdür.

---

## 8. Öz Değerlendirme Soruları

1. **Bir TV belgeselinde `dBFS` tepe seviyesi ile `LUFS` entegre ses yüksekliği ölçümü arasındaki temel fark nedir?** *(İpucu: Anlık elektrik sinyali tavanı ile insan kulağının zaman içinde algıladığı ses yüksekliğini kıyaslayın.)*
2. **Yurt dışı satışı planlanan bir filmde neden final miks dışında ayrı *M&E (Music & Effects)* ses kanalı üretmek zorunludur?** *(İpucu: Yabancı dilde dublaj yapılırken arka plan atmosferi ve müziğin korunması gereksinimini açıklayın.)*
3. **Dijital sinema paketinde (*DCP*) neden `Rec.709` yerine `12-bit XYZ` renk uzayı ve `JPEG 2000` kullanılır?** *(İpucu: Geniş renk gamı, kayıpsıza yakın kare bazlı sıkıştırma ve projektör standardını belirtin.)*
4. **Altyazıda okuma hızının saniyede `25` karaktere çıkması izleyici deneyimini nasıl bozar?** *(İpucu: Görsel sahneyi takip etme ile metin okuma arasındaki bilişsel çakışmayı tartışın.)*
5. **FSEK kapsamında bir belgeselde yer alan müzik eseri için *besteci* ile *plak şirketi* izinlerinin ayrı ayrı gerekmesinin sebebi nedir?** *(İpucu: Eserin beste hakkı (*publishing/sync*) ile mevcut ses kaydı hakkı (*master*) ayrımına dikkat edin.)*

---

## Kaynakça

- **EBU** — *EBU Recommendation R128: Loudness Normalisation and Permitted Maximum Level of Audio Signals*.
- **DCI** — *Digital Cinema System Specification*: Sinema DCP teknik mimarisi ve renk standartları.
- **ITU-R** — *Recommendation BT.709 & BT.2020*: HD ve UHD yayın renk uzayı parametreleri.
- **A. Van Hurkman** — *Color Correction Handbook* (Peachpit): Renk düzenleme ve yayın yasal sınırları.
- **W. Murch** — *In the Blink of an Eye* (Silman-James Press): Kurgu teorisi ve ritim klasiği.
- **T.C. Mevzuatı** — *6112 Sayılı RTÜK Kanunu ve 5846 Sayılı Fikir ve Sanat Eserleri Kanunu (FSEK)*.
