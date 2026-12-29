[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Coğrafya: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Coğrafya · Kademe 06 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Coğrafya** akademik birikimini küresel ölçekte geçerli coğrafi bilgi standartlarına, uzaktan algılama ve mekânsal veri altyapısı direktiflerine, afet/çevre etik kurallarına, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır. İklim değişikliği uyumu, akıllı şehirler, yenilenebilir enerji yer seçimi, tarımsal izleme, afet risk azaltma ve tedarik zinciri optimizasyonu gibi yüksek büyümeli alanlar; coğrafyacılardan bölgesel ve beşerî yorum gücünü **ISO 19115/19157, OGC servis standartları, INSPIRE/TUCBS uyumu ve GISP/QGIS/PostGIS yetkinlikleriyle** birleştirmelerini bekler.

---

## 1. Tarihsel ve Kurumsal Çerçeve: Klasik Kartografyadan Ulusal Mekânsal Veri Altyapılarına

Batlamyus'tan Pîrî Reis ve Kâtip Çelebi'ye, Alexander von Humboldt'un bütüncül doğa gözleminden 20. yüzyılın nicel devrimine kadar coğrafya, mekânsal veriyi üretme ve yorumlama bilimi olmuştur. 1960'larda Roger Tomlinson'un ilk Coğrafi Bilgi Sistemini (CBS) geliştirmesi ve 1972'de *Landsat* uydularının fırlatılmasıyla disiplin hızla sayısal ve küresel ölçeğe taşındı.

Günümüzde mekânsal verinin farklı kurumlar arasında kayıpsız paylaşılması **Open Geospatial Consortium (OGC)** ve **ISO/TC 211** teknik komitesinin tanımladığı standartlarla sağlanır. Avrupa Birliği'nin **INSPIRE Direktifi** ve Türkiye'nin **Türkiye Ulusal Coğrafi Bilgi Sistemi (TUCBS)** altyapısı, hem kamu kurumlarının hem de özel sektör danışmanlarının aynı koordinat referans sistemi, veri kalitesi ve metaveri şemasında çalışmasını zorunlu kılar.

---

## 2. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Mekânsal Metaveri** | **ISO 19115 / ISO 19139** | ISO/TC 211 | Coğrafi veri setlerinin köken, çözünürlük, projeksiyon ve lisans metaverisi. |
| **Coğrafi Veri Kalitesi** | **ISO 19157** | ISO/TC 211 | Konumsal doğruluk, topolojik tutarlılık, eksiksizlik ve zamansal doğruluk ölçütleri. |
| **Birlikte Çalışabilirlik** | **OGC (WMS, WFS, WCS, GeoPackage, GeoJSON)** | OGC | Farklı CBS yazılımları arasında vektör/raster veri ve web harita paylaşımı. |
| **Ulusal/Bölgesel Altyapı** | **INSPIRE (AB) / TUCBS (Türkiye)** | AB / ÇŞİDB | Kamu ve özel sektör için uyumlu coğrafi veri temaları ve paylaşım servisleri. |
| **Mesleki Sertifikasyon** | **GISP / Esri Technical Cert. / ASPRS** | GISCI / Esri / ASPRS | Uluslararası CBS ve uzaktan algılama/fotogrametri uzmanlık belgelendirmesi. |
| **Etik, Miras & Gizlilik** | **UNESCO / KVKK / GDPR / APA 7** | UNESCO / KVKK / APA | Hassas konum verisi (tür, kültür varlığı, hane halkı) koruma ve akademik atıf. |

### Kritik Koordinat Referans Sistemleri (CRS) ve Projeksiyon Karşılaştırması

| Sistem / Kod | Tür | Özellik | Tipik Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **WGS 84 (`EPSG:4326`)** | Coğrafi (enlem/boylam, derece) | Küresel GPS standardı; mesafe/alan ölçümünde doğrudan kullanılmaz | Veri depolama, GPS, GeoJSON paylaşımı |
| **Web Mercator (`EPSG:3857`)** | Projeksiyonlu (metre) | Açı korur ancak kutuplara doğru alanı aşırı büyütür | Web harita altlıkları (görselleştirme amaçlı) |
| **TUREF / TM30 vb. (`EPSG:5254`)** | Projeksiyonlu (ITRF96 bazlı, metre) | Türkiye'de düşük bozulmalı resmi mühendislik ve kadastro sistemi | TUCBS, imar, altyapı ve hassas alan hesabı |
| **Equal Earth (`EPSG:8857`)** | Eşit alan projeksiyonu | Kıta/ülke alan oranlarını doğru korur | Küresel tematik haritalar (iklim, nüfus, biyom) |

---

## 3. Adım Adım Standart Uyum ve CBS Portfolyo Yol Haritası (6–10 Ay)

Akademik coğrafya bilgisini **şehir planlama, iklim risk analizi, tarımsal uzaktan algılama veya GIS mühendisliği** portfolyosuna dönüştürmek için 4 aşamalı yol haritası:

1. **Aşama 1 — CRS, Topoloji ve Veri Kalitesi Temeli (Ay 1–2):** `QGIS` üzerinde katman birleştirme öncesinde tüm verilerin doğru CRS'e (**TUREF / UTM** vb.) dönüştürülmesi ve topoloji hatalarının (üst üste binme, boşluk, kendini kesme) **ISO 19157** ölçütleriyle temizlenip raporlanması belgelenir.
2. **Aşama 2 — Uzaktan Algılama ve Açık Uydu Verisi (Ay 3–5):** AB **Copernicus / Sentinel-2** çok bantlı görüntüleri veya **Landsat** zaman serisi indirilerek bitki örtüsü (**NDVI**), su (**NDWI**) veya kentsel ısı adası (**LST**) değişim analizi üretilir; atmosferik düzeltme ve bulut maskeleme adımları kaydedilir.
3. **Aşama 3 — Açık Standartlı Veritabanı ve OGC Yayını (Ay 6–8):** *Shapefile* kısıtlarından (2 GB sınırı, 10 karakterli sütun adı, CRS belirsizliği) çıkılarak veriler **GeoPackage (`.gpkg`)** veya **PostGIS** ortamına taşınır. Her katman için **ISO 19115** uyumlu metaveri dosyası hazırlanır ve mümkünse `GeoServer` ile **WMS/WFS** servis demosu kurulur.
4. **Aşama 4 — Kartografik Etik ve GISP/Sektör Başvurusu (Ay 9–10):** Renk körlüğü dostu paletler (*ColorBrewer/Viridis*), doğru sınıflama yöntemi (*Jenks / Quantile*) ve hassas verilerin (ör. endemik tür koordinatı veya hane konumu) bulanıklaştırılması uygulanarak karar vericilere yönelik 1 sayfalık yönetici haritası + teknik rapor tamamlanır.

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuramsal Okullar ve Coğrafi Kavramlar (%30):** Fiziki ve beşerî coğrafya süreçleri, mekânsal otokorelasyon, ölçek ve projeksiyon kuramı.
2. **Mekânsal Veri ve Uzaktan Algılama (%25):** CRS dönüşümleri, raster/vektör analizi, spektral indeksler ve örnekleme.
3. **Analiz, Kalite Kontrol ve Yorumlama (%25):** ISO 19157 doğruluk matrisi, kappa katsayısı, çok kriterli karar analizi (AHP/WLC).
4. **Etik, Mevzuat ve Akademik Yazım (%20):** INSPIRE/TUCBS, KVKK konum gizliliği, UNESCO koruma alanları ve APA/Chicago atıf düzeni.

---

## 5. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Açıklamalı Bibliyografya:** En az 15 birincil/ikincil mekânsal araştırma ve standart kaynağının eleştirel sentezi.
- [ ] **ISO 19115 Metaverili GeoPackage:** Temizlenmiş topolojiye ve açık CRS tanımına sahip proje verisi.
- [ ] **Uzaktan Algılama Zaman Serisi Raporu:** Sentinel/Landsat tabanlı değişim haritası ve doğruluk (*confusion matrix*) değerlendirmesi.
- [ ] **Etkileşimli veya Baskıya Hazır Harita:** `QGIS` / `Leaflet` / `Kepler.gl` çıktısı (lejant, ölçek, kuzey oku, projeksiyon ve kaynakça tam).
- [ ] **Akademik / Teknik Makale Taslağı:** APA 7/Chicago 17 uyumlu araştırma raporu.

---

## 6. Coğrafya Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | GIS Uzman Yrd. / Uzaktan Algılama Analisti / Araştırma Uzmanı | Veri sayısallaştırma, uydu görüntüsü işleme, harita üretimi ve saha GPS desteği. |
| **Kıdemli (L5)** | Kıdemli CBS Uzmanı / Çevre & İklim Risk Analisti | PostGIS/Python otomasyonu, AHP yer seçimi, ISO 19157 kalite denetimi. |
| **Lider (L6)** | Mekânsal Veri Müdürü / TUCBS–INSPIRE Koordinatörü | Kurumsal CBS mimarisi, hibe/proje yönetimi ve disiplinler arası ekip liderliği. |
| **Akademik (L7+)** | Öğretim Üyesi / Afet ve Bölge Planlama Başdanışmanı | Kuramsal katkı, monograf, ulusal strateji ve iklim uyum danışmanlığı. |

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1 — “`EPSG:4326` (WGS 84 enlem-boylam) veya Web Mercator üzerinde doğrudan alan/tampon hesaplanabilir.”** Derece birimli koordinatta oluşturulan tampon (*buffer*) eliptik bozulmaya yol açar; Web Mercator ise ekvatordan uzaklaştıkça alanı $1/\cos^2(\phi)$ oranında şişirir. Mesafe ve alan hesapları mutlaka uygun metrik projeksiyonda (UTM/TUREF/eşit alan) yapılmalıdır.
- **Yanılgı 2 — “Shapefile hâlâ en iyi profesyonel veri paylaşım formatıdır.”** 1990'lardan kalan *Shapefile*; çok parçalı dosya yapısı, UTF-8 karakter sorunları, 2 GB sınırı ve 10 karakterli öznitelik adı kısıtı nedeniyle yerini açık **OGC GeoPackage (`.gpkg`)** ve **PostGIS** standartlarına bırakmaktadır.
- **Yanılgı 3 — “İyi görünen bir harita otomatik olarak doğru bilgi taşır.”** Yanlış sınıflama aralığı, yanıltıcı renk paleti veya **Modifiable Areal Unit Problem (MAUP)** (sınırların değiştirilmesiyle istatistiksel sonucun tamamen tersine dönmesi) okuyucuyu sistematik biçimde yanıltabilir.
- **Yanılgı 4 — “Saha anketi verilerinin tam GPS koordinatını yayımlamak açık bilimdir.”** Katılımcı evlerinin veya nesli tehlike altındaki türlerin kesin koordinatlarının paylaşılması **KVKK/GDPR** ve doğa koruma etiğini ihlal eder; *geomasking* (nokta kaydırma) veya idari sınır düzeyi kümeleme uygulanmalıdır.

---

## 8. Öz Değerlendirme Soruları

1. **Projeksiyon ve Alan Hatası:** 60° kuzey enleminde Web Mercator (`EPSG:3857`) ile hesaplanan bir orman alanının gerçek değerden neden yaklaşık **4 kat** büyük göründüğünü açıklayınız. *(İpucu: $\cos(60^\circ) = 0.5$ ve alan ölçek faktörü $1/\cos^2(\phi)$ ilişkisini kullanın.)*
2. **GeoPackage vs. Shapefile:** Çok dilli Türkçe öznitelik adları ve 5 milyon nokta içeren bir veri setini teslim ederken neden **OGC GeoPackage** seçilmelidir? *(İpucu: Dosya boyutu, tek dosya taşınabilirliği ve UTF-8 desteğini karşılaştırın.)*
3. **MAUP ve Mekânsal Yorum:** Bir ilin işsizlik veya suç oranını mahalle bazında değil ilçe bazında haritalamanın karar vericide yaratabileceği yorum farkını tartışınız. *(İpucu: Ekolojik yanılgı ve ölçek etkisini açıklayın.)*
4. **Sınıflandırma ve Doğruluk:** Uydu görüntüsüyle ürettiğiniz arazi örtüsü haritasında yalnızca toplam doğruluğun (%90) yanı sıra neden kullanıcı/üretici doğruluğu (*hata matrisi*) raporlamalısınız? *(İpucu: Azınlık sınıfının — ör. küçük sulak alan — tamamen gözden kaçması riskini değerlendirin.)*
5. **ISO 19115 ve Yeniden Kullanılabilirlik:** Bir iklim riski analizinde metaverisi eksik bir taşkın katmanı neden hukuki ve mühendislik sorumluluk doğurabilir? *(İpucu: Veri üretim tarihi, ölçek doğruluğu ve belirsizlik bilgisinin eksikliğini vurgulayın.)*

---

## Kaynakça

- International Organization for Standardization (ISO). *ISO 19115-1:2014 Geographic Information — Metadata*; *ISO 19157-1:2023 Geographic Information — Data Quality*.
- Open Geospatial Consortium (OGC). *GeoPackage Encoding Standard*; *WMS/WFS Implementation Specifications*.
- Longley, P. A., Goodchild, M. F., Maguire, D. J., & Rhind, D. W. (2015). *Geographic Information Science and Systems* (4th ed.). Wiley.
- Monmonier, M. (2018). *How to Lie with Maps* (3rd ed.). University of Chicago Press.
- T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı. *Türkiye Ulusal Coğrafi Bilgi Sistemi (TUCBS) Standartları*.
- Avrupa Birliği (2007). *INSPIRE Directive (2007/2/EC)*.
