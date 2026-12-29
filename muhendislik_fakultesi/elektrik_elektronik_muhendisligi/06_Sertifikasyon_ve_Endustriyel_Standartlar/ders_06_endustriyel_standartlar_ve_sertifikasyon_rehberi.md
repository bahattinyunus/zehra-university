[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Elektrik-Elektronik Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Elektrik-Elektronik Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir elektrik veya elektronik tasarımının tamamlandığı an simülasyonun bittiği an değil; güvenlik, elektromanyetik uyumluluk ve standart test odasından onay aldığı andır.”*

Bu modül, **Elektrik-Elektronik Mühendisliği** (güç sistemleri, analog/sayısal elektronik, kontrol, gömülü sistemler ve elektromanyetik uyumluluk) birikimini küresel IEC, IEEE, IPC, CISPR standartlarına ve ulusal yetki/imza belgelerine dönüştürür.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Alçak Gerilim Tesisatı** | **IEC 60364 · TS HD 60364 · EM İç Tesisler Yön.** | IEC / TSE / ETKB | Topraklama, aşırı akım/kaçak akım koruması, kablo kesiti ve seçicilik. |
| **Yüksek Gerilim & Şebeke** | **IEC 60071 · IEC 61850 · IEEE 1547** | IEC / IEEE | Yalıtım koordinasyonu, trafo otomasyonu ve dağıtık üretim bağlantısı. |
| **EMC / EMI Uyumluluğu** | **CISPR 32 / EN 55032 · IEC 61000-4 Serisi** | IEC / CENELEC | Yayılan/iletilen emisyon sınırları ve ESD/EFT/Surge bağışıklık testleri. |
| **Ürün Güvenliği & CE** | **LVD 2014/35/EU · IEC 62368-1 · UL 62368-1** | AB / IEC / UL | Elektrik çarpması, yangın, yalıtım boşlukları ve termal güvenlik onayı. |
| **Fonksiyonel Güvenlik** | **IEC 61508 (SIL 1–4) · ISO 26262** | IEC / ISO | Emniyet kritik donanım/yazılım güvenilirlik ve arıza oranları (FIT/PFH). |
| **PCB Tasarım & Üretim** | **IPC-2221 · IPC-A-610 (Sınıf 1–3)** | IPC | Bakır iz genişliği, yüksek gerilim açıklığı ve lehim kabul kriterleri. |
| **Güç Kalitesi & Harmonikler** | **IEEE 519 · IEC 61000-3-2 / EN 50160** | IEEE / IEC | Toplam harmonik bozulma (THD), gerilim çökmesi ve fliker sınırları. |
| **Ulusal Mesleki Yetki** | **EMO SMM / YG İşletme Sorumluluğu · FE/PE** | TMMOB / NCEES | Proje imza yetkisi, yüksek gerilim işletme sorumluluğu ve profesyonel lisans. |

---

## 2. Sertifikasyon, Test ve Uyum Doğrulama Odak Alanları

1. **Tesisat, Topraklama ve Seçicilik (%25):** TT/TN/IT şebeke tipleri, kısa devre ($I_{k3}/I_{k1}$) hesabı, sigorta/şalter $I^2t$ koordinasyonu ve 30 mA / 300 mA RCD koruması.
2. **Güç Kalitesi ve Dönüştürücü Verimi (%25):** IEEE 519 THD sınırları, kompanzasyon (reaktif güç kontrolü) ve IEC 60034-30 motor verim sınıfları (IE3/IE4).
3. **PCB, Termal ve CE/EMC Ön Uyum (%30):** Yüksek hızlı dönüş yolu (*return path*), ortak mod bobini, TVS/varistör koruması, yankısız oda (SAC) emisyon taraması ve IEC 62368-1 açıklık mesafesi.
4. **Fonksiyonel Güvenlik ve Ölçüm İzlenebilirliği (%20):** FMEDA, watchdog/yedeklilik, kalibrasyon (ISO/IEC 17025) ve CE teknik dosyası.

---

## 3. Çözümlü Mühendislik Vakası: Üç Fazlı Alçak Gerilim Kablo Kesiti, Gerilim Düşümü ve IEC 60364 Kontrolü

**Senaryo:** 400 V (hatlar arası), 50 Hz üç fazlı bir şebekeden beslenen endüstriyel motor yükünün aktif gücü $P = 45\ \text{kW}$, güç katsayısı $\cos\varphi = 0{,}85$, verimi $\eta = 0{,}93$'tür. Pano ile motor arasındaki mesafe $L = 65\ \text{m}$ olup bakır iletkenli ($\gamma = 56\ \text{m/}(\Omega\cdot\text{mm}^2)$) XLPE kablo kullanılacaktır. Elektrik İç Tesisleri Yönetmeliği / IEC 60364 uyarınca besleme hattında izin verilen maksimum gerilim düşümü `%e ≤ %3` olarak sınırlandırılmıştır. (Reaktans ihmal edilen ilk kesit belirleme ve standart kablo seçimi.)

**Çözüm:**

1. **Nominal Hat Akımı ($I_B$):**
   $$I_B = \frac{P}{\sqrt{3} \cdot U_L \cdot \cos\varphi \cdot \eta} = \frac{45\,000}{1{,}732 \times 400 \times 0{,}85 \times 0{,}93} = \frac{45\,000}{547{,}66} \approx \mathbf{82{,}2\ \text{A}}$$
   - Standart termik-manyetik şalter seçimi: $I_n = \mathbf{100\ \text{A}}$ ($I_B \le I_n \le I_z$).

2. **%3 Gerilim Düşümü Kriterine Göre Minimum Kesit ($S_{\min}$):**
   $$\%e = \frac{100 \cdot L \cdot P_{\text{giriş}}}{\gamma \cdot S \cdot U_L^2} \quad \text{veya} \quad \Delta U = \sqrt{3} \cdot I_B \cdot \frac{L}{\gamma \cdot S} \cdot \cos\varphi$$
   - Elektrik giriş gücü: $P_{\text{giriş}} = \frac{45\,000}{0{,}93} \approx 48\,387\ \text{W}$.
   - İzin verilen maksimum $\Delta U = 0{,}03 \times 400 = 12\ \text{V}$.
   $$S_{\min} = \frac{\sqrt{3} \cdot 82{,}2 \cdot 65 \cdot 0{,}85}{56 \times 12} = \frac{7\,866{,}4}{672} \approx \mathbf{11{,}7\ \text{mm}^2}$$

3. **Akım Taşıma Kapasitesi ve Kısa Devre Kontrolü:**
   - Yalnızca gerilim düşümüyle `16 mm²` yeterli görünse de **100 A koruma şalteri** için tipik 3×XLPE kablo (C kurulum metodu, 30 °C) akım taşıma kapasitelerinde (`16 mm² ≈ 87–96 A`, `25 mm² ≈ 119–127 A`, `35 mm² ≈ 148–158 A`) $I_n \le I_z$ şartını sağlamak için **$S = 25\ \text{mm}^2$** bakır kablo seçilir.
   - `25 mm²` ile gerçekleşen gerilim düşümü: $\%e = 3\% \times \frac{11{,}7}{25} \approx \mathbf{\%1{,}40}$ (sınırın oldukça altında; motor kalkış anında da %5'i aşmayacaktır).

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **IEC 60364 / EMO Uyumlu Tek Hat Şeması:** Kısa devre, seçicilik, kablo kesiti ve gerilim düşümü hesap föyü.
- [ ] **IPC-2221 / EMC Uyumlu 4+ Katmanlı PCB Projesi:** Şematik, DRC, Gerber, BOM ve dönüş yolu/izolasyon notu.
- [ ] **Ön Uyum EMC & Güvenlik Test Planı:** CISPR 32 frekans taraması, IEC 61000-4-2 ESD ve termal kamera ölçümü.
- [ ] **CE Teknik Dosya Özeti:** LVD/EMC direktif eşleştirmesi, risk değerlendirmesi ve uygunluk beyanı (DoC) şablonu.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Donanım / Elektrik Proje / Test Müh. | Şematik/CAD çizimi, saha ölçümü, test otomasyonu ve devreye alma. |
| **Kıdemli (L5)** | Senior Hardware / Power / EMC Eng. | Güç katmanı, EMC uyumluluk, trafo/şebeke koruması ve üretim aktarımı. |
| **Kurmay (L6)** | Staff Systems Architect / Başmühendis | Çok disiplinli uyumluluk, SIL/ASIL güvenliği ve teknik denetim liderliği. |
| **Başmimar (L7+)** | Principal / CTO / Teknik Direktör | Kurumsal ürün platformları, enerji şebekesi vizyonu ve Ar-Ge yönetimi. |

---

## 5. Öz-Değerlendirme Soruları

1. Alçak gerilim tesisatlarında TT ve TN-S topraklama sistemleri arasındaki temel fark nedir ve 30 mA RCD (kaçak akım rölesi) neden özellikle TT şebekelerde hayat kurtarıcıdır?
2. Yukarıdaki mühendislik vakasında mesafe 65 m yerine 160 m olsaydı %3 gerilim düşümünü sağlamak için gereken minimum kesit kaç $\text{mm}^2$ olurdu ve hangi standart kesit seçilirdi?
3. CISPR 32 kapsamında bir cihazın "Sınıf A" (endüstriyel/ticari) yerine "Sınıf B" (konut) ortamında satılabilmesi neden daha sıkı emisyon limitleri gerektirir?
4. IEC 61508 kapsamında SIL 2 ile SIL 3 arasındaki güvenilirlik ve donanım arıza toleransı (HFT) farkı nedir?
5. Bir sanayi tesisinde değişken hızlı sürücüler (VFD) yoğun kullanıldığında IEEE 519 harmonik sınırlarını aşmamak için hangi filtre/doğrultucu çözümleri uygulanır?

---

## Kaynakça

1. IEC. (2018). *IEC 60364 Series: Low-voltage electrical installations*.
2. IEC / CISPR. (2015). *CISPR 32: Electromagnetic compatibility of multimedia equipment – Emission requirements*.
3. IEC. (2018). *IEC 62368-1: Audio/video, information and communication technology equipment – Safety requirements*.
4. IEEE. (2022). *IEEE Std 519-2022: Standard for Harmonic Control in Electric Power Systems*.
5. IPC. *IPC-2221: Generic Standard on Printed Board Design* & *IPC-A-610*.
6. T.C. Enerji ve Tabii Kaynaklar Bakanlığı. *Elektrik İç Tesisleri Yönetmeliği* ve *Elektrik Tesislerinde Topraklamalar Yönetmeliği*.
