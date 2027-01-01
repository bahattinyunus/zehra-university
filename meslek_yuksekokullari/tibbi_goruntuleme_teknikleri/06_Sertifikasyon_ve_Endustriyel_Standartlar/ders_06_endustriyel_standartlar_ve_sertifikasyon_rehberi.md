[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Tıbbi Görüntüleme Teknikleri: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Tıbbi Görüntüleme Teknikleri · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, **Tıbbi Görüntüleme Teknikleri** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Tıbbi görüntüleme tekniklerinde mesleki standartlar ve sertifikasyon, hem hasta güvenliğini hem de sağlık çalışanının iyonlaştırıcı radyasyon maruziyetini koruyan yasal zorunluluklardır. Uluslararası Radyolojik Korunma Komisyonu (ICRP) ilkeleri, IEC cihaz güvenliği standartları ve Türkiye'de Nükleer Düzenleme Kurumu (NDK) yönetmelikleri; gerekçelendirme, optimizasyon (ALARA) ve doz sınırları olmak üzere üç temel sütun üzerine oturur.

Görüntüleme teknikerinin yetkinliği yalnızca cihaz çekim protokollerini çalıştırmakla sınırlı değildir; kalite kontrol (QC) fantom testleri, kişisel dozimetre takibi, kolimasyon disiplini ve DICOM/PACS veri güvenliği denetimlerini eksiksiz yürütebilmek gerekir. Bu kurumsal çerçeve, düşük dozda yüksek tanısal görüntü kalitesini garanti altına alarak hem tekrar çekimleri hem de gereksiz kümülatif dozu önler.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Hasta Güvenliği & Kalite** | **JCI / SAS (Sağlıkta Akreditasyon)** | JCI / TÜSKA | Hastane ve klinik kalite güvenlik standartları. |
| **Hastalık Sınıflandırma** | **ICD-11 / ICF** | WHO | Uluslararası tanı ve işlevsellik kodlama sistemleri. |
| **Temel/İleri Yaşam Desteği** | **BLS / ACLS / ERC** | AHA / ERC | Resüsitasyon ve acil kardiyopulmoner müdahale. |
| **Enfeksiyon Kontrolü** | **WHO 5 Moments / CDC** | WHO / CDC | El hijyeni ve hastane enfeksiyonlarını önleme. |
| **Araştırma Etiği** | **Helsinki Bildirgesi / GCP** | WMA / ICH | İnsan gönüllüleri içeren araştırmalarda etik ilkeler. |
| **Veri Gizliliği** | **KVKK / HIPAA / HL7 FHIR** | KVKK / HL7 | Sağlık verilerinin güvenliği ve birlikte çalışabilirliği. |

---

## 2. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Temel Sağlık & Patofizyoloji (%25):** Anatomi, fizyoloji ve hastalık mekanizmaları.
2. **Klinik Değerlendirme ve Protokol (%30):** Vital izlem, ayırıcı tanı ve vaka yönetimi.
3. **Güvenlik, Farmakoloji ve Hijyen (%25):** İlaç güvenliği, asepsi ve acil müdahale.
4. **Etik, İletişim ve Kanıt (%20):** Aydınlatılmış onam, SOAP kayıt ve kanıta dayalı karar.

---

## 3. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Yapılandırılmış SOAP Vaka Dosyaları:** Kimliksizleştirilmiş değerlendirme ve bakım planı örnekleri.
- [ ] **Klinik Beceri (OSCE) Kontrol Listesi:** Asepsi, vital izlem ve iletişim yeterlilik kanıtı.
- [ ] **Kanıt Sentezi / Literatür Özeti:** En az 5 güncel makalelik klinik uygulama analizi.
- [ ] **Hasta Eğitim Materyali:** Anlaşılır, görsel ve güvenli bilgilendirme broşürü.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Ters Kare Yasası ve Kurşun Eşdeğerli Zırhlama ile Radyasyon Doz Azaltımı

Bir floroskopi ünitesinde tüp/hasta kaynaklı saçılan radyasyon doz hızı $d_1 = 1{,}0\text{ m}$ mesafede $\dot{D}_1 = 40\text{ }\mu\text{Sv/sa}$ olarak ölçülmüştür. Tekniker mesafesini $d_2 = 2{,}0\text{ m}$'ye çıkardığında ters kare yasasına göre:

$$\dot{D}_2 = \dot{D}_1 \left(\frac{d_1}{d_2}\right)^2 = 40 \times \left(\frac{1{,}0}{2{,}0}\right)^2 = 10\text{ }\mu\text{Sv/sa}$$

Ardından ilgili enerji bandında yarı değer kalınlığı $\text{HVL} = 0{,}125\text{ mm Pb}$ olan bir sistemde $t = 0{,}50\text{ mm Pb}$ kurşun eşdeğerli koruyucu önlük ($n = 0{,}50 / 0{,}125 = 4\text{ HVL}$) kullanıldığında kalan doz hızı:

$$\dot{D}_3 = \frac{\dot{D}_2}{2^n} = \frac{10}{2^4} = \frac{10}{16} = 0{,}625\text{ }\mu\text{Sv/sa}$$

Yılda $1000\text{ saat}$ bu konumda çalışıldığı varsayılırsa yıllık doz $625\text{ }\mu\text{Sv} = 0{,}625\text{ mSv}$ olur ve bu değer mesleki yıllık sınır olan $20\text{ mSv}$'nin yalnızca $\%3{,}1$'ine karşılık gelir; ancak tiroit koruyucu ve lens güvenliği ayrıca korunmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kurşun önlüğü birincil (primer) X-ışını demetinde tam kalkan sanmak:** Koruyucu önlükler ikincil/saçılan radyasyon için tasarlanmıştır; birincil demette zayıflatma yetersiz kalır ve uzuvlar asla primer alana sokulmamalıdır.
2. **Mesafeyi iki katına çıkarmanın dozu yalnızca yarıya indirdiğini düşünmek:** Nokta kaynak yaklaşımında mesafenin iki katı doz hızını dörtte bire düşürür; mesafe ALARA'nın en hızlı ve maliyetsiz aracıdır.
3. **Dijital radyografide yüksek mAs kullanımının her zaman daha iyi tanı verdiğini varsaymak:** Aşırı doz dijital dedektörde görüntü parlaklığını bozmadan gizlenebildiğinden ("doz kayması") maruziyet indeksi (EI) mutlaka izlenmelidir.

---

## 6. Öz Değerlendirme Soruları

1. Kurşun önlüklerin yılda en az bir kez floroskopi/radyografi ile çatlak kontrolüne alınma nedeni nedir?
   *İpucu: Katlama veya yanlış asma sonucu oluşan iç çatlaklar dışarıdan görünmez; zırhlama bütünlüğünün bozulması lokal yüksek doz maruziyeti yaratır.*
2. Birincil mesafeyi $1\text{ m}$'den $3\text{ m}$'ye çıkarmak saçılan doz hızını kaçta kaçına düşürür?
   *İpucu: $(1/3)^2 = 1/9$ oranına düşerek doz hızını yaklaşık $4{,}44\text{ }\mu\text{Sv/sa}$ seviyesine indirir.*
3. Kişisel TLD veya OSL dozimetrenin kurşun önlük içinde mi dışında mı takılması gerekir?
   *İpucu: Kurumsal protokole göre genellikle önlük altında göğüs hizasında ana dozimetre, yüksek dozlu girişimsel işlemde ise önlük dışında ek yaka dozimetresi kullanılır.*

---

## 7. Tıbbi Görüntüleme Teknikleri Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Klinik Uygulayıcı / Uzman Yardımcısı | Standart bakım protokolleri, kayıt ve ekip koordinasyonu. |
| **Kıdemli (L5)** | Kıdemli Uzman / Klinik Sorumlusu | Karmaşık vaka yönetimi, eğitim ve kalite denetimi. |
| **Lider (L6)** | Birim / Servis Koordinatörü | Multidisipliner süreç tasarımı, kaynak ve risk yönetimi. |
| **Akademik / İleri (L7+)** | Başuzman / Akademisyen / Direktör | Klinik kılavuz geliştirme, araştırma ve politika liderliği. |
