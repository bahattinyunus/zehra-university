[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Artırılmış Gerçeklik Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Artırılmış Gerçeklik Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Başarılı bir uzamsal arayüz, sanal pikselleri gerçek dünyaya bir santimetre değil, bir miliradyan ve yirmi milisaniye hassasiyetiyle bağlar.”*

Bu modül, **Artırılmış Gerçeklik (AR/MR/XR) Mühendisliği** alanında geliştirilen başlık (HMD), dalga kılavuzu (waveguide) optiği, 6-DoF izleme (SLAM), uzamsal ses ve 3B sahne akışı sistemlerinin açık endüstri standartları, insan faktörleri/ergonomi limitleri ve gizlilik yönetişimi çerçevesinde doğrulanmasını kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **XR Çalışma Zamanı API** | **OpenXR 1.0 / 1.1** | Khronos Group | Donanımdan bağımsız AR/VR başlık, kontrolcü, el ve göz izleme uygulama arayüzü. |
| **3B İçerik ve Sahne** | **glTF 2.0 / OpenUSD** | Khronos / AOUSD | Gerçek zamanlı PBR malzeme aktarımı ve endüstriyel dijital ikiz sahne birleştirme standardı. |
| **XR Taksonomi & Terimler** | **IEEE 2048 Serisi** | IEEE | Sanal ve artırılmış gerçeklik için sınıflandırma, tanımlayıcılar ve ortam güvenlik ölçütleri. |
| **Web Tabanlı AR/XR** | **W3C WebXR Device API** | W3C | Tarayıcı tabanlı 6-DoF izleme, hit-test ve uzamsal çapa (anchor) standardı. |
| **İnsan Faktörleri / Ergonomi** | **ISO 9241-303 / ISO/IEC TR 18523** | ISO | Görsel ergonomi, başlık ağırlık dengesi, göz yorgunluğu ve siber tutma (cybersickness) azaltımı. |
| **Optik ve Lazer Güvenliği** | **IEC 62471 / IEC 60825-1** | IEC | Yakın-göz ekranları (NIR/IR göz izleme LED'leri ve lazer tarayıcılar) fotobiyolojik ve Sınıf 1 lazer güvenliği. |
| **Görüntü Kalitesi / Kalibrasyon** | **ISO 12233 / SID IDMS** | ISO / SID | Optik geçirme (OST) ve video geçirme (VST) ekranlarda MTF, parlaklık (`nit`), görüş alanı (FoV) ve açısal çözünürlük (PPD). |
| **Veri Gizliliği ve Biyometri** | **KVKK / GDPR & IEEE 7000** | Ulusal / AB / IEEE | Sürekli ortam kamerası, yüz/göz izleme ve uzamsal haritalama (mesh) verilerinin minimizasyonu ve on-device işlenmesi. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Endüstriyel AR/MR sistemlerinde kabul testleri aşağıdaki nicel eşiklerle ölçülür:

1. **Hareketten Foton'a Gecikme (Motion-to-Photon Latency):** Kullanıcının baş hareketi ile güncellenmiş görüntünün göze ulaşması arasındaki toplam süre **≤ 20 ms** olmalıdır (siber tutmayı önlemek ve gerçek dünya çapa kararlılığı için ideal `< 12–15 ms`).
2. **Açısal Çözünürlük (PPD — *Pixels Per Degree*):** Metin okunabilirliği için minimum `20–25 PPD`, insan gözü keskinlik eşiğine (`20/20` görme) yaklaşmak için `≥ 60 PPD` hedeflenir.
3. **Verjans-Akomodasyon Çatışması (VAC):** Tek odak düzlemli optiklerde konfor bölgesi yaklaşık **±0.25 ile ±0.30 diyoptri** (Percival konfor bölgesi) içinde tutulmalı; kritik UI öğeleri `0.75–2.0 m` derinliğe yerleştirilmelidir.
4. **HMD Güvenliği (IEC 62471 / IEC 60825-1):** Göz izleme için kullanılan `850/940 nm` kızılötesi aydınlatıcılar sürekli maruziyette **Muaf Grup (Exempt Group)** veya **Risk Grubu 1** sınırında belgelenmelidir.

---

## 3. Çözümlü Mühendislik Vakası: AR Başlık Gecikme Bütçesi ve PPD Hesabı

**Senaryo:** Bir endüstriyel bakım AR başlığında göz başına panel çözünürlüğü `1920 × 1920 piksel`, yatay görüş alanı (HFoV) `50°`, yenileme hızı `90 Hz` ve sensör-işleme hattı ölçümleri şu şekildedir: IMU örnekleme ve filtreleme `1.2 ms`, 6-DoF SLAM poz kestirimi `4.8 ms`, sahne render `7.5 ms`, ekran tarama ve görüntüleme `3.2 ms`. Ayrıca `0.50°` açısal yer değiştirme yaratan ani bir baş dönüş hızında (`100°/s`) gecikmeye bağlı görüntü kaymasını ve sistemin PPD değerini hesaplayınız.

**Çözüm:**
1. **Açısal çözünürlük (PPD):**
   $$\text{PPD} = \frac{1920\text{ piksel}}{50^\circ} = 38{,}4\text{ piksel/derece}$$
   *Değerlendirme:* `38.4 PPD`, endüstriyel teknik şemalar ve `10–12 pt` eşdeğeri sanal metinlerin okunması için **yeterlidir** (temel alt eşik olan `25 PPD` üzerindedir).
2. **Toplam Motion-to-Photon (MTP) gecikmesi:**
   $$t_{\text{MTP}} = t_{\text{IMU}} + t_{\text{SLAM}} + t_{\text{render}} + t_{\text{display}} = 1{,}2 + 4{,}8 + 7{,}5 + 3{,}2 = 16{,}7\text{ ms}$$
   *Değerlendirme:* `16.7 ms ≤ 20 ms` sınırını sağlar. (`90 Hz` çerçeve süresi `11.11 ms` olduğundan, zaman bükme / Asynchronous Reprojection devrede tutularak etkili gecikme `< 10 ms` seviyesine indirilebilir.)
3. **Kestirimsiz (reprojection olmadan) açısal kayma (`100°/s` baş dönüşünde):**
   $$\Delta \theta = 100^\circ/\text{s} \times 0{,}0167\text{ s} = 1{,}67^\circ \approx 1{,}67 \times 38{,}4 = 64\text{ piksel kayma}$$
   Bu büyüklükte kayma sanal etiketin gerçek cıvatadan kopuk görünmesine yol açar; dolayısıyla **ATW (Asynchronous Timewarp)** ve yüksek hızlı (`≥ 500 Hz`) IMU poz öngörüsü zorunlu kabul edilir.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **OpenXR, 3B Grafik ve Optik Temelleri (%30):** Stereoskopik render, shader, PBR/glTF 2.0, dalga kılavuzu ve PPD.
2. **Uzamsal İzleme ve Sensör Füzyonu (%25):** VIO/SLAM, IMU-kamera kalibrasyonu, zaman senkronizasyonu ve çapa kararlılığı.
3. **İnsan Faktörleri ve Ergonomi (%25):** MTP gecikmesi, VAC sınırları, ISO 9241-303 ve erişilebilirlik.
4. **Optik Güvenlik, Gizlilik ve Test (%20):** IEC 62471/60825-1, GDPR/KVKK biyometrik veri minimizasyonu ve IEEE 2048.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **OpenXR Çapraz Platform Prototipi:** Tek kod tabanıyla en az iki farklı XR çalışma zamanında çalışan uygulama.
- [ ] **MTP ve Kare Süresi Profil Raporu:** `90/120 Hz` hedefinde p95/p99 frame time ve reprojection analizi.
- [ ] **Optik & Ergonomi Doğrulama Föyü:** PPD hesabı, VAC derinlik haritası ve IEC 62471 bileşen kontrolü.
- [ ] **Gizlilik Etki Değerlendirmesi (DPIA):** Kamera/göz izleme verilerinin cihaz üstünde işlendiğini belgeleyen veri akış şeması.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | XR / AR Yazılım veya Test Mühendisi | OpenXR entegrasyonu, glTF/OpenUSD sahne optimizasyonu ve kare süresi testi. |
| **Kıdemli (L5)** | Senior Spatial Computing / CV Engineer | VIO/SLAM iyileştirme, kalibrasyon, optik-mekanik hizalama ve güvenlik testleri. |
| **Kurmay (L6)** | Lead XR Systems Architect | Endüstriyel dijital ikiz mimarisi, düşük gecikmeli bulut render ve gizlilik uyumu. |
| **Başmimar (L7+)** | Principal XR / Optical Architect | Yeni nesil hafif AR gözlük, mikroLED/dalga kılavuzu ve platform standart liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. OpenXR standardı, XR ekosistemindeki geliştirme parçalanmasını (fragmentation) hangi soyutlama katmanlarıyla çözer?
2. Bir AR başlığında `MTP` gecikmesi `16 ms` iken `ATW` (Asynchronous Timewarp) tekniğinin dönme hareketini düzeltip öteleme hareketinde neden yetersiz kaldığını açıklayınız.
3. Optik geçirmeli (OST) AR ile video geçirmeli (VST) MR başlıkların IEC 62471, güvenlik (görüş kaybı riski) ve gerçek-sanal parlaklık kontrastı açısından farklarını karşılaştırınız.
4. `glTF 2.0` ile `OpenUSD` formatlarını endüstriyel CAD/dijital ikiz boru hattındaki rolleri bakımından ayırt ediniz.
5. Sürekli ortam haritası (spatial mesh) ve göz izleme verisi toplayan kurumsal bir AR sisteminde GDPR/KVKK uyumu için hangi teknik önlemler alınmalıdır?

---

## Kaynakça

1. Khronos Group (2024). *OpenXR Specification 1.1* & *glTF 2.0 Specification*.
2. Alliance for OpenUSD (AOUSD). *OpenUSD Core Specification*.
3. IEEE (2019–2021). *IEEE 2048 Series: Virtual Reality and Augmented Reality Standards*.
4. W3C (2024). *WebXR Device API & Augmented Reality Module*.
5. IEC (2006 / 2014). *IEC 62471: Photobiological Safety of Lamps and Lamp Systems* & *IEC 60825-1: Safety of Laser Products*.
6. ISO (2011). *ISO 9241-303: Ergonomics of Human-System Interaction — Requirements for Electronic Visual Displays*.
