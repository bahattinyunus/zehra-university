[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Bilgisayar Destekli Tasarım ve Animasyon: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Bilgisayar Destekli Tasarım ve Animasyon · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Bilgisayar Destekli Tasarım ve Animasyon** önlisans programındaki 2D/3D modelleme, teknik resim, render, rigging/animasyon, oyun varlıkları (game assets) ve video post-prodüksiyon birikimini; uluslararası CAD/BIM/CGI standartlarına, yazılım sertifikasyonlarına ve doğrulanabilir bir showreel/portfolyoya dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon / Format | Yetkili Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Teknik Resim ve Tolerans** | **TS EN ISO 128 & ISO 2768** | TSE / ISO | Makine ve mimari çizimlerde görünüş, kesit, tarama, çizgi kalınlığı ve genel geometrik tolerans kuralları. |
| **BIM ve Mimari Veri Standartları** | **ISO 19650 & ISO 16739 (IFC / OpenBIM)** | ISO / buildingSMART | Yapı bilgi modellemesinde ortak veri ortamı (CDE), dosya adlandırma, revizyon kontrolü ve yazılımdan bağımsız model paylaşımı. |
| **CAD / 3D Yazılım Sertifikaları** | **Autodesk Certified User / Professional (AutoCAD, Revit, 3ds Max, Maya)** | Autodesk / Certiport | Küresel ölçekte tanınan uygulamalı proje ve araç hâkimiyeti sertifikaları. |
| **Hareketli Grafik ve Kurgu** | **Adobe Certified Professional (Photoshop, Illustrator, After Effects, Premiere Pro)** | Adobe / Certiport | Görsel kimlik, VFX kompoziting, motion graphics ve video kurgu yetkinliğinin belgelendirilmesi. |
| **Açık 3D Değişim Formatları** | **OpenUSD, glTF 2.0, FBX, Alembic (.abc)** | Pixar/AOUSD / Khronos | Stüdyolar arası sahne, animasyon, PBR materyal ve gerçek zamanlı (Web/Unreal/Unity) varlık aktarım standartları. |
| **Renk ve Video Yayın Normları** | **ACEScg, Rec.709, SMPTE (24/25/30/60 fps)** | AMPAS / ITU / SMPTE | Sinema, TV ve dijital platformlarda tutarlı renk uzayı, gama, kare hızı ve teslim kodek (ProRes, H.264/H.265) standartları. |
| **Telif, Lisans ve Bilgi Güvenliği** | **5846 Sayılı FSEK & ISO/IEC 27001 / TPN** | Kültür Bak. / MPA | Font, müzik, doku (texture) lisans uyumluluğu; VFX/animasyon stüdyolarında gizlilik (NDA) ve Trusted Partner Network (TPN) güvenliği. |
| **İSG ve Ergonomi** | **6331 Sayılı Kanun & Ekranlı Araçlarla Çalışma Yön.** | ÇSGB | Uzun süreli ekran/tablet kullanımında ergonomik oturma, göz dinlendirme, kablo güvenliği ve bilek sağlığı. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Yol Haritası

Mimari görselleştirme ofisleri, animasyon/VFX stüdyoları, oyun geliştirme şirketleri ve mühendislik CAD departmanları için önerilen hazırlık dağılımı:

1. **Teknik Çizim, Topoloji ve Modelleme (%30):** Temiz *quad* topoloji, UV açma (*texel density* tutarlılığı), yüksek-düşük poligon (*high-to-low bake*), parametrik CAD ve ISO 128 ölçülendirme.
2. **Aydınlatma, PBR Materyal ve Render (%25):** Fiziksel tabanlı materyaller (*Albedo, Roughness, Metallic, Normal*), ACES renk yönetimi, gürültü azaltma (*denoising*) ve render optimizasyonu.
3. **Animasyon, Rigging ve Gerçek Zamanlı Motor (%25):** 12 animasyon ilkesi, IK/FK *rig*, *blendshape*, Unreal Engine / Unity sahne aktarma, LOD (Level of Detail) ve kare hızı bütçesi.
4. **Dosya Yönetimi, Lisanslama ve İstemci Teslimi (%20):** İsimlendirme standardı, versiyonlama, font/varlık lisans takibi, müşteri revizyon yönetimi ve video/baskı çıkış ayarları.

---

## 3. Uygulamalı Hesaplama ve Render Teslim Kontrol Listesi

### A. Animasyon Kare Sayısı, Render Süresi ve Depolama Hesabı
**Senaryo:** **25 fps** (PAL) hızında **60 saniyelik** bir mimari tanıtım animasyonu hazırlanmaktadır. Tek bir karenin (Full HD 1920×1080) yerel bir iş istasyonunda ortalama render süresi **45 saniye**dir. **4 düğümlü** (aynı performanslı) bir render kümesi kullanılırsa toplam render süresi kaç saat sürer? Ayrıca sıkıştırılmamış/kayıpsız 16-bit EXR dizisi için kare başına ortalama **18 MB** yer ayrılıyorsa toplam depolama ihtiyacı nedir?

**Çözüm:**
1. **Toplam Kare Sayısı:**
   $$N_{\text{kare}} = 60\text{ sn} \times 25\text{ kare/sn} = \mathbf{1.500\text{ kare}}$$
2. **Tek Makine Toplam Süresi:**
   $$T_1 = 1.500 \times 45\text{ sn} = 67.500\text{ sn} = \dfrac{67.500}{3600} = \mathbf{18,75\text{ saat}}$$
3. **4 Düğümlü Render Kümesi Süresi:**
   $$T_4 = \dfrac{18,75}{4} \approx \mathbf{4,69\text{ saat}}$$ *(yaklaşık 4 saat 41 dakika + sahne yükleme payı)*
4. **EXR Kare Dizisi Depolama İhtiyacı:**
   $$\text{Alan} = 1.500 \times 18\text{ MB} = 27.000\text{ MB} \approx \mathbf{26,4\text{ GiB}}$$ *(en az %25 boş tamponla ~35 GB yer planlanmalıdır.)*

### B. Proje Teslim Öncesi (QC) Kontrol Listesi
- [ ] **Geometri ve Ölçek:** Ters *normal* yok, çift tepe noktası (*overlapping vertices*) temizlendi, birim sistemi (`m` veya `cm`) tüm sahnelerde tutarlı.
- [ ] **Bağlı Dosya ve Yol:** Tüm doku ve dış referans (*XRef*) yolları göreli (*relative*) paketlendi; eksik *texture* uyarısı sıfır.
- [ ] **Lisans Doğrulaması:** Kullanılan font, HDRI, müzik ve hazır modellerin ticari kullanım lisansı kayıtlı.
- [ ] **Çıktı Testi:** Kare dizisi eksik/bozuk kare kontrolünden geçti; teslim kodek (ProRes 422 HQ / H.264), en-boy oranı ve ses seviyesi (−14 LUFS web / −23 LUFS yayın) doğrulandı.

---

## 4. Profesyonel Portfolyo ve Belgelendirme Kontrol Listesi

- [ ] **60–90 Saniyelik Showreel:** En güçlü 4–6 çalışmayı içeren, her çekimde rolünü (modelleme, animasyon, ışık, kompozit) belirten video.
- [ ] **Teknik Breakdown Dosyası:** Wireframe, UV haritası, PBR doku kanalları ve render geçişlerini (*passes: beauty, AO, Z-depth*) gösteren görsel sunum.
- [ ] **ISO 128 Uyumlu CAD Pafta Seti:** Antetli, katmanlı (*layer*) ve ölçülendirilmiş en az 3 teknik çizim.
- [ ] **Asset İsimlendirme ve Klasör Şablonu:** `01_Models`, `02_Textures`, `03_Rigs`, `04_Renders`, `05_Final` yapısını gösteren örnek proje arşivi.

---

## 5. Kariyer Merdiveni ve DGS Geçiş Seçenekleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Junior 3D/CAD Teknikeri, Motion Graphics Designer | Prop modelleme, UV, teknik çizim temizliği ve basit animasyon. |
| **Deneyimli (2–5 yıl)** | 3D Artist, Mimari Görselleştirme Uzmanı, Rigger/Animator | Sahne aydınlatma, karakter animasyonu, oyun içi LOD optimizasyonu ve müşteri revizyonu. |
| **Yönetici (5+ yıl)** | Art Director, CGI/BIM Lead, Pipeline TD | Sanat yönetimi, render farm/pipeline standardizasyonu, kalite kontrol ve ekip liderliği. |
| **DGS / Lisans Geçişi** | Çizgi Film ve Animasyon, Grafik Tasarımı, Görsel İletişim Tasarımı, İç Mimarlık ve Çevre Tasarımı | ÖSYM DGS ile lisans tamamlama (güncel kılavuz esastır). |

---

## 6. Öz Değerlendirme Soruları

1. Oyun motorlarına (Unreal/Unity) aktarılan 3D modellerde neden **glTF 2.0 / FBX** ve **LOD (Level of Detail)** kullanılır?
   - *Yanıt İpucu:* glTF/FBX geometri, UV, rig ve PBR materyalleri standart taşır; LOD ise kameraya uzak nesnelerin poligon sayısını düşürerek gerçek zamanlı FPS performansını korur.
2. **ACEScg** renk uzayının klasik sRGB iş akışına göre avantajı nedir?
   - *Yanıt İpucu:* Daha geniş renk gamı ve doğrusal ışık hesabı sunarak parlak ışık kaynaklarında (patlayan alanlarda) daha gerçekçi ve tutarlı ton geçişleri sağlar.
3. **ISO 19650** standardı mimari/inşaat odaklı CAD ekiplerine ne kazandırır?
   - *Yanıt İpucu:* Ortak Veri Ortamı (CDE), dosya isimlendirme kuralları ve revizyon onay durumları (WIP → Shared → Published) sayesinde ekip içi çakışma ve veri kaybını önler.
4. Video yerine önce **EXR/PNG kare dizisi** olarak render almanın temel nedeni nedir?
   - *Yanıt İpucu:* Elektrik kesintisi veya çökme halinde tüm videoyu baştan render etmek yerine yalnızca kalan karelerden devam edilebilmesi ve yüksek dinamik aralık (HDR) verisinin korunması.
5. **5846 sayılı FSEK** kapsamında portfolyo ve ticari projelerde ücretsiz internet kaynakları kullanılırken ne kontrol edilmelidir?
   - *Yanıt İpucu:* Lisans türü (CC0, CC-BY, ticari kullanım izni, atıf şartı); “kişisel kullanım” lisanslı font veya modeller ticari işte kullanılamaz.

---

## Kaynakça

- TSE / ISO. *TS EN ISO 128 Teknik Resim Genel İlkeleri*, *ISO 19650 (BIM)*, *ISO 16739 (IFC)*.
- Khronos Group & Alliance for OpenUSD. *glTF 2.0 Specification* ve *OpenUSD Documentation*.
- Academy of Motion Picture Arts and Sciences (AMPAS). *ACES Color Encoding System Guidelines*.
- Autodesk & Adobe. *Certified Professional Exam Objectives*.
- T.C. Mevzuat Bilgi Sistemi. *5846 Sayılı Fikir ve Sanat Eserleri Kanunu* ve *Ekranlı Araçlarla Çalışmalarda İSG Önlemleri Hakkında Yönetmelik*.
