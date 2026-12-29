[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Avcılık ve Yaban Hayatı: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Avcılık ve Yaban Hayatı · Kademe 06 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, **Avcılık ve Yaban Hayatı** önlisans programındaki yaban hayatı ekolojisi, popülasyon envanteri, avlak yönetimi, koruma biyolojisi ve doğa turizmi birikimini; ulusal kanunlara, uluslararası doğa koruma sözleşmelerine, teknik sertifikasyonlara ve doğrulanabilir bir saha portfolyosuna dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sözleşme / Mevzuat | Yetkili Kurum | Kapsam ve Koruma / Mesleki Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Avcılık Mevzuatı** | **4915 Sayılı Kara Avcılığı Kanunu & MAK Kararları** | Tarım ve Orman Bak. / DKMP | Merkez Av Komisyonu (MAK) tarafından belirlenen av sezonları, av limitleri, koruma altındaki türler, yasak avlanma araçları ve idari yaptırımlar. |
| **Korunan Alanlar** | **2873 Sayılı Milli Parklar Kanunu & Yaban Hayatı Geliştirme Sahaları** | DKMP | Milli park, tabiat parkı, tabiatı koruma alanı ve yaban hayatı geliştirme sahalarının (YHGS) planlama ve yönetim standartları. |
| **Uluslararası Tür Ticareti** | **CITES Sözleşmesi (Ek I, II, III)** | UNEP / CITES | Nesli tehlike altındaki yabani hayvan ve bitki türlerinin uluslararası ticaretinin izlenmesi, izin belgesi ve gümrük denetimi. |
| **Avrupa Yaban Hayatı** | **Bern Sözleşmesi & Ramsar Sözleşmesi** | Avrupa Konseyi / Ramsar | Avrupa’nın doğal yaşam ortamlarının, göçmen kuşların ve uluslararası öneme sahip sulak alanların korunması. |
| **Tehdit Sınıflandırması** | **IUCN Kırmızı Liste Kategorileri** | IUCN | Türlerin küresel yok olma riskine göre standart değerlendirme: **CR** (Kritik), **EN** (Tehlikede), **VU** (Hassas), **NT** (Tehdide Yakın), **LC** (Asgari Endişe). |
| **Avcılık Belgesi ve Dijital Takip** | **Avcılık Eğitim Belgesi, AVBİS & Avcılık Belgesi** | DKMP / MEB | Avlak yönetim bilgi sistemi (**AVBİS**) üzerinden kota rezervasyonu, yasal avlanma izni ve silah güvenliği kuralları. |
| **Sürdürülebilir Orman ve Biyoçeşitlilik** | **FSC / PEFC & ISO 14001** | FSC / PEFC / ISO | Yüksek koruma değerli ormanlar (HCVF), habitat koridorları ve yaban hayatı izleme şartlarını içeren sertifikasyonlar. |
| **Yaban Hayatı Sağlığı** | **WOAH Yaban Hayatı Hastalık Bildirimi** | WOAH / TOB | Kuş gribi, kuduz, Afrika domuz vebası ve bruselloz gibi zoonotik/ekolojik hastalıkların biyogüvenlik ve sürveyans takibi. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Yol Haritası

Doğa Koruma ve Milli Parklar (DKMP) taşra teşkilatı, belediye hayvanat bahçeleri, rehabilite merkezleri, örnek avlak işletmeleri ve çevre danışmanlık (ÇED) firmaları için hazırlık dağılımı:

1. **Mevzuat, Sözleşmeler ve Etik Avcılık (%25):** 4915 sayılı Kanun, MAK kararları, CITES Ek listeleri, Bern/Ramsar yükümlülükleri ve kaçak avcılıkla mücadelede tutanak düzeni.
2. **Popülasyon Dinamiği ve Envanter Yöntemleri (%30):** Hat boyu sayım (line transect), nokta sayım, fotokapan (camera trap) kurulum ve veri analizi, yakala-işaretle-bırak (Lincoln-Petersen), yaş/cinsiyet oranı ve taşıma kapasitesi.
3. **Habitat Yönetimi ve CBS/GIS (%25):** QGIS ile habitat haritalama, GPS iz kaydı, NDVI bitki örtüsü analizi, su/besin koridoru planlama ve yangın/iklim stresi izleme.
4. **Saha Güvenliği, Silah Emniyeti ve İlk Yardım (%20):** Yaban hayvanı rehabilitasyonu, zoonotik riskler, ERC/doğa ilk yardımı, telsiz/uydu iletişimi ve arazi navigasyonu.

---

## 3. Uygulamalı Hesaplama ve Saha Envanter Kontrol Listesi

### A. Lincoln-Petersen Yakala-İşaretle-Bırak Popülasyon Tahmini
**Senaryo:** Bir yaban hayatı geliştirme sahasında küçük memeli/balık/kuş popülasyonunu tahmin etmek için ilk saha çalışmasında **$M = 40$** birey yakalanıp işaretlenmiş ve doğal ortamına bırakılmıştır. İki hafta sonra yapılan ikinci yakalamada **$C = 50$** birey yakalanmış ve bunların **$R = 8$** tanesinin işaretli olduğu görülmüştür. Tahmini toplam popülasyon büyüklüğünü ($N$) ve standart hatayı hesaplayınız.

**Çözüm:**
1. **Lincoln-Petersen Formülü:**
   $$N = \dfrac{M \times C}{R} = \dfrac{40 \times 50}{8} = \dfrac{2000}{8} = \mathbf{250\text{ birey}}$$
2. **Chapman Düzeltmesi (küçük örneklem sapmasını azaltmak için):**
   $$N_c = \dfrac{(M+1)(C+1)}{R+1} - 1 = \dfrac{41 \times 51}{9} - 1 = \dfrac{2091}{9} - 1 \approx \mathbf{231\text{ birey}}$$
3. **Ekoloji Yorumu:** Yöntem; **kapalı popülasyon** (doğum/ölüm/göç yok), işaretlerin kaybolmaması ve işaretli-işaretsiz bireylerin eşit yakalanma olasılığı varsayımlarına dayanır. Eğer sahanın taşıma kapasitesi 300 bireyse popülasyon sağlıklı büyüme bölgesindedir; aşırı avlanmadan kaçınılmalıdır.

### B. Fotokapan (Camera Trap) Kurulum ve Saha Kontrol Listesi
- [ ] **Koordinat ve Meta Veri:** WGS84 / UTM koordinatı, rakım, bakı, habitat tipi ve kamera kimlik numarası kayıtlı.
- [ ] **Açı ve Yükseklik:** Hedef türe göre yerden ~40–60 cm (orta memeliler) veya ~80–120 cm (büyük memeliler) yükseklikte; doğrudan doğu-batı güneş ışığı almayan yön.
- [ ] **İz ve Kalıntı:** Önündeki ot/dal temizliği yapıldı (sahte tetikleme önlendi); tarih-saat damgası aktif.
- [ ] **Zoonoz / Biyogüvenlik:** Yaralı veya ölü yaban hayvanına çıplak elle temas edilmedi; şüpheli vakalar DKMP ve veteriner birimlere bildirildi.

---

## 4. Profesyonel Portfolyo ve Belgelendirme Kontrol Listesi

- [ ] **Tür Envanter ve Gözlem Günlüğü:** En az 15 yerel tür için taksonomi, IUCN statüsü, habitat tercihi ve fotoğraf/iz kayıtları.
- [ ] **CBS / QGIS Habitat Haritası:** Bir YHGS veya sulak alan için fotokapan noktaları ve tampon bölgeleri gösteren harita.
- [ ] **Sürdürülebilir Kota / Taşıma Kapasitesi Raporu:** Yıllık üreme hızı ve popülasyon sayımına dayalı örnek yönetim planı.
- [ ] **ÇED Biyoçeşitlilik Kontrol Föyü:** Hassas türler, üreme dönemleri ve azaltıcı önlem önerileri.
- [ ] **Sertifika Takvimi:** Avcılık belgesi (varsa), temel ilk yardım, QGIS/CBS sertifikası ve KPSS P93 planı.

---

## 5. Kariyer Merdiveni ve DGS Geçiş Seçenekleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Yaban Hayatı Teknikeri, Saha Gözlemcisi, Doğa Koruma Elemanı | Tür sayımı, fotokapan bakımı, rehabilitasyon desteği ve ziyaretçi bilgilendirme. |
| **Deneyimli (2–5 yıl)** | Avlak / YHGS Teknik Sorumlusu, Biyoçeşitlilik Saha Uzmanı | Envanter raporu, AVBİS kota takibi, ÇED veri toplama ve kaçak avcılık denetim desteği. |
| **Yönetici (5+ yıl)** | Koruma Alanı Operasyon Şefi, Doğa Turizmi Koordinatörü | Yıllık yönetim planı, ekip koordinasyonu, paydaş/köy iş birlikleri ve proje bütçesi. |
| **DGS / Lisans Geçişi** | Yaban Hayatı Ekolojisi ve Yönetimi, Orman Mühendisliği, Biyoloji | ÖSYM DGS ile lisans tamamlama (güncel kılavuz esastır). |

---

## 6. Öz Değerlendirme Soruları

1. **CITES Sözleşmesi Ek-I** listesinde yer alan bir türün uluslararası ticaretine ilişkin temel kural nedir?
   - *Yanıt İpucu:* Ek-I türleri yok olma tehlikesi en yüksek olanlardır; bilimsel veya özel istisnai amaçlar dışında ticari uluslararası ticareti tamamen yasaktır.
2. Lincoln-Petersen popülasyon tahmini yönteminde **Chapman düzeltmesi** neden kullanılır?
   - *Yanıt İpucu:* Özellikle yeniden yakalanan işaretli birey sayısı ($R$) düşük olduğunda klasik formülün aşırı yüksek tahmin yapmasını ve sıfıra bölme hatasını azaltmak için.
3. **IUCN Kırmızı Liste**’de `CR`, `EN` ve `VU` kısaltmaları neyi ifade eder?
   - *Yanıt İpucu:* CR = Kritik Tehlikede (*Critically Endangered*), EN = Tehlikede (*Endangered*), VU = Hassas/Duyarlı (*Vulnerable*).
4. **MAK (Merkez Av Komisyonu)** kararlarının yaban hayatı yönetimindeki temel işlevi nedir?
   - *Yanıt İpucu:* Her av yılı için av dönemlerini, günlük av limitlerini, avlanmasına izin verilen/yasaklanan türleri ve yasak av usullerini belirleyerek sürdürülebilirliği güvence altına almak.
5. Saha çalışmalarında ölü bir yaban kuşu veya tilkiyle karşılaşıldığında hangi temel biyogüvenlik kuralı uygulanır?
   - *Yanıt İpucu:* Kuş gribi ve kuduz gibi zoonotik risklere karşı eldivensiz/korumasız temas edilmez; koordinat ve fotoğraf alınıp yetkili DKMP ve il/ilçe tarım-veteriner birimlerine bildirilir.

---

## Kaynakça

- T.C. Mevzuat Bilgi Sistemi. *4915 Sayılı Kara Avcılığı Kanunu* ve *2873 Sayılı Milli Parklar Kanunu*.
- T.C. Tarım ve Orman Bakanlığı — Doğa Koruma ve Milli Parklar Genel Müdürlüğü (DKMP). *Merkez Av Komisyonu (MAK) Kararları* ve *AVBİS Rehberi*.
- CITES Secretariat. *Convention on International Trade in Endangered Species of Wild Fauna and Flora*.
- IUCN. *IUCN Red List Categories and Criteria (Version 3.1)*.
- Ramsar Convention & Council of Europe. *Bern Convention on the Conservation of European Wildlife and Natural Habitats*.
- WOAH. *Wildlife Health Framework*.
