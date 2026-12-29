[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Müzik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Müzik · Kademe 06 Ders ve Uygulama Modülü*

> *“Müzik, sesin sessizlikle ölçüldüğü; hem duygunun hem de fiziğin kesin kurallarına dayanan en soyut mimaridir.” — **Igor Stravinsky***

Çağdaş müzik endüstrisi; konservatuvar/performans yeterliliğinden dijital ses yüksekliği (loudness) normalizasyonuna, uzamsal ses miksajından uluslararası telif ve icracı komşu hakları yönetimine kadar çok katmanlı teknik standartlarla işler. Bu modül, **Müzik** disiplinindeki icracı, besteci, aranjör ve ses mühendislerini **ABRSM / Trinity / LCM**, **AES / EBU R128 / ITU-R BS.1770**, **MIDI 2.0**, **ISRC/ISWC/DDEX**, **ISO 3382**, **Dante** ve **5846 sayılı FSEK** normlarıyla buluşturur.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Yürütücü Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **İcra & Kuram Sertifikasyonu** | **ABRSM / Trinity College London / LCM (Grade 1–8 & Diploma)** | ABRSM / TCL / UWL | Enstrüman, şan, müzik teorisi ve pedagojide (ARSM, DipABRSM, LTCL, FRSM) uluslararası geçerli yeterlilik sınavları. |
| **Ses Yüksekliği & Yayın** | **ITU-R BS.1770-4 / EBU R128 / AES TD1008** | ITU / EBU / AES | Yayın standardı **-23 LUFS (±1 LU)**, streaming platformları (**-14 LUFS** Spotify/YouTube, **-16 LUFS** Apple Music) ve **-1.0 dBTP** True Peak sınırı. |
| **Müzik Veri & Kimliklendirme** | **ISRC / ISWC / IPI / DDEX (ERN)** | IFPI / CISAC / DDEX | Eser (ISWC), ses kaydı (ISRC) ve hak sahibi (IPI) evrensel kodları ile dijital dağıtıcılara standart metadata aktarımı. |
| **Dijital Protokoller & Ağ** | **MIDI 2.0 / AES67 / Audinate Dante Certification** | MIDI Assoc. / AES / Audinate | Yüksek çözünürlüklü 32-bit ifade kontrolü, çift yönlü cihaz iletişimi ve düşük gecikmeli (< 1 ms) stüdyo/sahne ağ sesi. |
| **Salon Akustiği & Dinleme** | **ISO 3382-1 / ITU-R BS.1116-3 / EBU Tech 3276** | ISO / ITU / EBU | Konser salonu yankılanma süresi (senfonik ~1.8–2.2 sn), kontrol odası frekans tepkisi ve erken yansıma standartları. |
| **Dijital Yazılım & Master** | **Avid Pro Tools Certified / Apple Logic / Dolby Atmos Certified** | Avid / Apple / Dolby | Kayıt, düzenleme, miksaj ve 7.1.4 nesne tabanlı (object-based) uzamsal ses teslim standartları. |
| **Arşivleme & Kalıcılık** | **IASA-TC 04 / BWF (Broadcast Wave Format) / DDP** | IASA / EBU | Kayıpsız **96 kHz / 24-bit** arşiv kaydı ve CD/üretim master doğrulama protokolleri (checksum dahil). |
| **Telif & Komşu Haklar** | **5846 sayılı FSEK / MESAM / MSG / MÜ-YAP / MÜYORBİR** | TBMM / Meslek Birlikleri | Besteci, söz yazarı, yapımcı ve icracı telif hakları, mekanik/temsil/yayın lisansları ve örnekleme (sample clearance). |

---

## 2. Sertifikasyon ve Ses-İcra Yeterlilik Sınav Hazırlık Planı

1. **İcra, İşitme ve Nota Okuma (%25):** Armoni, solfej, deşifre (sight-reading), ritmik/makamsal doğruluk ve üslup bilgisi (Barok, Klasik, Romantik, Çağdaş, Türk Müziği).
2. **Kayıt, Miksaj ve Mastering Standartları (%25):** Kazanç yapısı (gain staging), faz tutarlılığı (mono uyumluluğu), dinamik aralık (LRA), LUFS/True Peak ölçümü ve stereo/Dolby Atmos teslim formatları.
3. **Müzik Endüstrisi Hukuku ve Metadata (%25):** *Master* hakkı ile *Publishing (eser)* hakkı ayrımı, **ISRC/ISWC/UPC** kodlama, split sheet (eser pay sözleşmesi) ve senkronizasyon (sync) lisanslama.
4. **Akustik ve İşitme Sağlığı (%25):** **WHO/OSHA gürültü maruziyeti** sınırları (85 dB(A) 8 saat; kulak içi monitör/IEM koruması), sahne monitör düzeni ve **ISO 3382** salon analizi.

---

## 3. Çözümlü Stüdyo Vaka Senaryosu: Dijital Platform Yayını, Sample Krizi ve Loudness Reddi

**Senaryo:** Bağımsız bir plak şirketi, bir sanatçının 8 şarkılık albümünü küresel streaming platformlarına ve bir ulusal televizyon reklamına teslim edecektir. Yayın öncesi üç kritik problem tespit edilir: (1) Parçalar **-6.5 LUFS** ve **+1.2 dBTP** olarak aşırı sıkıştırıldığı (over-compressed) için TV yayın kontrolünden reddedilmiş ve streaming kodlamasında (AAC/Opus) bozulma (intersample clipping) oluşmuştur, (2) Albümün 3. parçasında 1974 tarihli bir kayıttan izinsiz 4 saniyelik yaylı döngüsü (sample) kullanılmıştır, (3) Split sheet ve **ISRC** kodları oluşturulmadığı için dağıtıcı albümü askıya almıştır.

**Adım Adım Çözüm:**
1. **Çift Master Teslim Stratejisi (EBU R128 / AES TD1008):** Parçaların dinamik aralığı korunarak **streaming master** için `-14 LUFS` (integrated) ve maksimum **`-1.0 dBTP`** True Peak; **TV/yayın master** için **`-23 LUFS (±0.5 LU)`** ve **`-2.0 dBTP`** hedefleriyle ayrı **24-bit / 48 kHz WAV** (ve arşiv için 96 kHz) çıktılar üretilir. Mono uyumluluk korelasyon metresiyle (+0.5 üzeri) doğrulanır.
2. **Sample Clearance ve Telif Güvenliği (5846 sayılı FSEK):** İzinsiz 4 saniyelik ses örneğinin hem *master* hem de *publishing* hak sahipleriyle temas kurulamayacak kadar dar zaman olduğundan, ilgili motif **sıfırdan stüdyoda orijinal bestelenmiş bir yaylı partisyonuyla** yeniden kaydedilir (Interpolation veya özgün kompozisyon). Bu sayede telif ihlali ve gelir dondurma riski ortadan kaldırılır.
3. **Metadata ve Kodlama (ISRC / ISWC / DDEX):** IFPI kayıtlı üretici ön ekiyle 8 şarkının her birine benzersiz **ISRC** kodu atanır; besteci/söz yazarı payları **split sheet** ile imzalanarak **MESAM/MSG** bildirimine hazırlanır; icracı listesi **MÜYORBİR** kaydı için işlenir ve albüme **UPC/EAN** atanarak **DDEX** uyumlu paket yüklenir.

**Sonuç:** Albüm tüm streaming platformlarında sıfır kayıplı dinamik dengeyle ve TV yayınında tam **EBU R128** onayıyla aynı gün yayına girer.

---

## 4. Profesyonel Müzisyen ve Prodüktör Portfolyo Kontrol Listesi

- [ ] **İcra / Yapım Demo Dosyası:** Farklı dinamik ve türlerde 4–6 seçilmiş kayıt (kayıpsız WAV + streaming önizleme).
- [ ] **Teknik Miks/Master Raporu:** LUFS, LRA, True Peak ve bit derinliği/örnekleme hızı ekran görüntüleri.
- [ ] **Eser Pay ve Telif Dosyası:** İmzalı split sheet, ISRC/ISWC takip tablosu ve örnek senkronizasyon lisans şablonu.
- [ ] **Stage Plot ve Input List:** Canlı performans için kanal listesi, mikrofon/DI seçimi ve IEM/monitör yönlendirme şeması.

---

## 5. Müzik Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Endüstriyel Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Session Musician / Assistant Engineer / Music Tutor | Enstrüman icrası, stüdyo kurulumu, kayıt düzenleme ve ABRSM/temel kuram eğitimi. |
| **Kıdemli (L5)** | Producer / Mixing-Mastering Engineer / Composer | EBU R128/Dolby Atmos teslimleri, orkestrasyon, FOH canlı ses miksajı ve ISRC takibi. |
| **Lider (L6)** | Music Director / Chief Mastering Engineer / A&R Lead | Albüm ve film müziği sanat yönetimi, meslek birlikleri/telif yönetimi ve akustik proje danışmanlığı. |
| **Üst Düzey (L7+)** | Conservatory Professor / Label Executive / Maestro | Uluslararası orkestra/festival direktörlüğü, katalog hak yönetimi ve küresel endüstri standartları. |

---

## 6. Öz Değerlendirme Soruları

1. **-14 LUFS** streaming normalizasyonu uygulayan bir platformda **-6.5 LUFS** seviyesinde aşırı sıkıştırılmış bir master yüklemek ses algısı ve *intersample peak* açısından hangi kayıplara yol açar?
2. Müzik endüstrisinde **Master hakkı** (yapımcı/plak şirketi) ile **Publishing hakkı** (besteci/söz yazarı) arasındaki fark nedir; bir reklam filminde senkronizasyon (sync) için neden her iki izin de gerekir?
3. **ISRC**, **ISWC** ve **IPI** kodları küresel telif toplama zincirinde hangi varlıkları tekil olarak tanımlar?
4. **ITU-R BS.1770-4 / EBU R128** standardı ile geleneksel **VU / Peak** metre ölçümleri arasındaki temel fark nedir?
5. Bir başka sanatçının kaydından alınan kısa bir ses döngüsünü (*sample*) izin almadan kullanmak **5846 sayılı FSEK** kapsamında hangi iki ayrı hak türünü ihlal eder?

---

## Kaynakça

- European Broadcasting Union (EBU). *R 128: Loudness Normalisation and Permitted Maximum Level of Audio Signals* & *Tech 3276*.
- ITU. *ITU-R BS.1770-4: Algorithms to Measure Audio Programme Loudness and True-Peak Audio Level*.
- Audio Engineering Society (AES). *AES TD1008: Recommendations for Loudness of Internet Audio Streaming and On-Demand Distribution*.
- Katz, B. (2015). *Mastering Audio: The Art and the Science* (3rd ed.). Focal Press.
- Passman, D. S. (2019). *All You Need to Know About the Music Business* (10th ed.). Simon & Schuster.
- 5846 sayılı Fikir ve Sanat Eserleri Kanunu (FSEK), Bağlantılı/Komşu Haklar ve Meslek Birlikleri.
