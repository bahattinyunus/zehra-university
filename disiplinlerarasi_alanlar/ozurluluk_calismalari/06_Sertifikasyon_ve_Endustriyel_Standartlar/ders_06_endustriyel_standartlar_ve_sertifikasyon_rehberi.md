[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Özürlülük Çalışmaları: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Özürlülük Çalışmaları · Kademe 06 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, **Özürlülük Çalışmaları** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Özürlülük çalışmalarında endüstriyel standartlar ve sertifikasyon çerçevesi, erişilebilirliği bir iyi niyet veya sosyal sorumluluk jesti olmaktan çıkarıp denetlenebilir bir hak ve mühendislik şartnamesi düzeyine taşır. Fiziksel çevrede TS 9111 ve ISO 21542, dijital ekosistemde ise WCAG 2.2 ve EN 301 549 belgeleri tasarımın doğrulanabilir alt sınırlarını tanımlar; kurumsal uyumluluk bu standartların düzenli saha denetimleriyle sınanmasına dayanır.

Tarihsel ve kurumsal evrim açısından Birleşmiş Milletler Engelli Hakları Sözleşmesi (CRPD), tıbbi modelden sosyal ve hak temelli modele geçişin dönüm noktasıdır. Sertifikasyon rehberi, profesyonelin erişilebilirliği yalnızca sonradan eklenen yamalarla değil, "Evrensel Tasarım" ilkesi doğrultusunda en başından ölçülebilir eşiklerle kurgulamasını ve denetim portfolyosunda nesnel kanıtlarla sunmasını hedefler.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: WCAG 2.2 Kontrast Oranı ve Erişilebilir Rampa Eğimi Denetimi

Bir kamu kurumu erişilebilirlik denetiminde hem web portalı metin kontrastı hem de giriş rampası standarda göre kontrol ediliyor.

1. Dijital erişilebilirlik (WCAG 2.2 AA normal metin eşiği $4{,}5{:}1$): açık arka plan bağıl parlaklığı $L_1 = 0{,}80$, mevcut gri metin $L_2 = 0{,}15$ ve koyu lacivert alternatif $L_2' = 0{,}05$ olsun.

$$CR_{\text{mevcut}} = \frac{L_1 + 0{,}05}{L_2 + 0{,}05} = \frac{0{,}85}{0{,}20} = 4{,}25{:}1$$

$$CR_{\text{alternatif}} = \frac{0{,}85}{0{,}05 + 0{,}05} = 8{,}50{:}1$$

Mevcut gri metin $4{,}5{:}1$ alt sınırının gerisinde kalarak AA uygunluğunu kaybeder; koyu lacivert seçim ise AAA düzeyi ($7{,}0{:}1$) eşiğini bile aşar.
2. Fiziksel erişilebilirlik: giriş kot farkı $h = 0{,}60\ \mathrm{m}$ olan bir binada maksimum $\%8$ ($1{:}12{,}5$) eğim standardı uygulanırsa gerekli minimum yatay rampa uzunluğu:

$$L_{\min} = \frac{h}{0{,}08} = \frac{0{,}60}{0{,}08} = 7{,}50\ \mathrm{m}$$

Sahanlık payları eklenmeden yapılan $5\ \mathrm{m}$'lik rampa $\%12$ eğim üretir ve tekerlekli sandalye kullanıcısı için güvensiz, standart dışı kabul edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Sadece Görünüm Denetimi Yeterlidir:** Erişilebilirlik yalnızca rampa veya yüksek kontrast değildir; ekran okuyucu sırası, klavye odak tuzağı ve işaret dili alternatifleri birlikte denetlenmelidir.
2. **WCAG AA Tüm Kullanıcıları Kapsar:** AA düzeyi yasal ve pratik taban çizgisidir; bilişsel erişilebilirlik ve ileri görme güçlükleri ek tasarım ilkeleri gerektirir.
3. **Sertifika Kalıcı Uyum Sağlar:** Yazılım güncellemeleri veya mekânsal tadilatlar erişilebilirliği hızla bozabileceğinden sürekli izleme ve kullanıcı testi şarttır.

---

## 6. Öz Değerlendirme Soruları

1. Büyük punto metinlerde (18 pt ve üzeri) WCAG 2.2 AA minimum kontrast oranı kaçtır?
   *İpucu: Normal metinden farklı olarak $3{,}0{:}1$ eşiği aranır; ancak daha yüksek kontrast okunabilirliği artırır.*
2. Rampa kot farkı $0{,}80\ \mathrm{m}$ olsaydı $\%6$ eğim için kaç metre yatay uzunluk gerekirdi?
   *İpucu: $0{,}80 / 0{,}06 = 13{,}33\ \mathrm{m}$ uzunluk gerekir; bu uzunlukta ara dinlenme sahanlığı da zorunlu hâle gelir.*
3. Denetim raporunda yalnız otomatik test aracı sonucunu kullanmak neden yetersizdir?
   *İpucu: Otomatik tarayıcılar alternatif metnin anlam kalitesi veya mantıklı odak sırası gibi bağlamsal sorunların büyük kısmını kaçırır.*

---

## 7. Özürlülük Çalışmaları Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Klinik Uygulayıcı / Uzman Yardımcısı | Standart bakım protokolleri, kayıt ve ekip koordinasyonu. |
| **Kıdemli (L5)** | Kıdemli Uzman / Klinik Sorumlusu | Karmaşık vaka yönetimi, eğitim ve kalite denetimi. |
| **Lider (L6)** | Birim / Servis Koordinatörü | Multidisipliner süreç tasarımı, kaynak ve risk yönetimi. |
| **Akademik / İleri (L7+)** | Başuzman / Akademisyen / Direktör | Klinik kılavuz geliştirme, araştırma ve politika liderliği. |
