[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Tıbbi Dokümantasyon ve Sekreterlik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Tıbbi Dokümantasyon ve Sekreterlik · Kademe 06 Ders ve Uygulama Modülü*

> *“Sağlıkta mükemmeliyet, her ölçümün, her kaydın ve her sterilizasyon adımının kusursuz tekrarındadır.” — **Florence Nightingale***

Bu modül, **Tıbbi Dokümantasyon ve Sekreterlik** ön lisans birikimini klinik kodlama (ICD-10), sağlık bilişimi ve birlikte çalışabilirlik (HL7/FHIR), hastane bilgi yönetim sistemleri (HBYS), kişisel sağlık verisi güvenliği (KVKK), tıbbi arşivleme ve sağlıkta kalite standartları (SKS/JCI) ekseninde profesyonel sertifikalara dönüştürür. Eksik veya hatalı kodlanmış bir epikriz yalnızca hastane gelirini ve DRG vaka karmasını değil; aynı zamanda hasta güvenliğini, epidemiyolojik istatistikleri ve adli tıp kayıtlarının hukuki geçerliliğini de doğrudan zedeler.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Hastalık ve İşlem Kodlama** | **ICD-10-AM / ICD-11 / ACHI / DRG-TIG** | WHO / SB | Uluslararası tanı sınıflandırması, cerrahi/girişimsel işlem kodları ve Teşhis İlişkili Gruplar (TIG) klinik kodlama sertifikası. |
| **Sağlık Bilişimi & Veri Değişimi** | **HL7 v2 / FHIR / SNOMED CT / LOINC** | HL7 / SNOMED | HBYS, laboratuvar, e-Nabız ve ulusal sağlık sistemleri arasında yapılandırılmış klinik veri iletişimi standartları. |
| **Veri Gizliliği & Bilgi Güvenliği** | **6698 Sayılı KVKK / ISO/IEC 27001 / HIPAA** | KVKK / ISO | Özel nitelikli sağlık verisi güvenliği, e-Nabız erişim izinleri, anonimleştirme ve yetkisiz erişim denetimi. |
| **Sağlıkta Kalite & Akreditasyon** | **SKS (Hastane) / TÜSKA SAS / JCI** | SB / TÜSKA / JCI | Hasta kimlik doğrulama, eksiksiz onam/epikriz kontrolü, kritik değer bildirimi ve tıbbi kayıt kalite denetimi. |
| **Tıbbi Arşiv & Belge Yönetimi** | **ISO 15489 / Yataklı Tedavi Kurumları İşletme Yön.** | ISO / SB | Hasta dosyalarının sınıflandırılması, yasal saklama süreleri, dijitalleştirme ve imha komisyonu tutanakları. |
| **Resmi Yazışma & Adli Kayıt** | **Resmi Yazışma Kuralları Yön. / E-İmza (5070)** | Cumhurbaşkanlığı | Epikriz, adli rapor, sevk kâğıdı ve resmi kurum yazılarının hukuka uygun formatı ve zaman damgalı imza. |
| **İSG & Temel Yaşam Desteği** | **6331 Sayılı Kanun / İlk Yardım (BLS)** | ÇSGB / SB | Poliklinik/acil banko güvenliği, beyaz kod prosedürü ve temel ilk yardım sertifikası (3 yıl). |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **Tıbbi Terminoloji ve ICD-10/11 Kodlama (%30):** Grek-Latin kök/ön ek/son ek bilgisi, ana tanı ve ek tanı (komorbidite/komplikasyon) seçimi, dış neden kodları ve kodlama kuralları.
2. **HBYS, HL7/FHIR ve E-Sağlık (%25):** e-Nabız, MHRS, MEDULA entegrasyonu, laboratuvar-radyoloji sonuç akışı, kimlik doğrulama (en az iki tanımlayıcı) ve veri bütünlüğü.
3. **Tıbbi Arşiv, Mevzuat ve KVKK (%25):** Yasal saklama süreleri (ör. genel hasta dosyalarında en az 20 yıl / özel adli ve radyasyon maruziyet dosyalarında daha uzun süreler), aydınlatılmış onam kontrolü ve gizlilik ihlali bildirimi.
4. **SKS, İletişim ve Kriz Yönetimi (%20):** Zor/agresif hasta ile iletişim, renkli kodlar (Beyaz/Mavi/Pembe), hasta hakları başvuruları ve tıbbi dokümantasyon kalite indikatörleri.

---

## 3. Çözümlü Uygulamalı Vaka: Hasta Dosyası Eksiksizlik Oranı ve ICD-10 Kodlama Doğrulaması

**Senaryo:** Bir eğitim ve araştırma hastanesinde tıbbi dokümantasyon kalite birimi, aylık taburcu dosyalarından rastgele seçilen $n = 250$ yatış dosyasını SKS kayıt bütünlüğü açısından denetlemektedir. Ayrıca tek bir diyabet hastasının taburcu özetinde ana tanı seçimi gözden geçirilmektedir.
- **Veri A (Dosya Denetimi):** 250 dosyadan 218’inde epikriz, aydınlatılmış onam, hekim imzası ve ICD-10 kodları eksiksiz bulunmuştur. Eksik olan 32 dosyada dağılım şöyledir: 14 dosyada onam imzası eksik, 10 dosyada ek tanı kodu girilmemiş, 8 dosyada hekim onayı/tarih eksik.
- **Veri B (Kodlama):** Hasta "Tip 2 diyabetik ayak ülseri" nedeniyle yatırılıp tedavi edilmiştir; ayrıca kronik hipertansiyonu mevcuttur.

**Çözüm:**
1. **Dosya Tamamlanma (Kalite) Oranı:**
   $$\text{Tamamlanma Oranı} = \frac{218}{250} \times 100 = \%87,2$$
   Hedef oran $\ge \%95$ olduğundan, eksik oranının $\%43,75$’ini ($\frac{14}{32}$) oluşturan **aydınlatılmış onam eksiklikleri** öncelikli iyileştirme alanıdır (HBYS’de taburcu öncesi zorunlu kontrol kapısı önerilir).
2. **ICD-10 Kodlama Doğrulaması:**
   - **Ana Tanı (Yatışın esas nedeni):** `E11.5` (İnsüline bağımlı olmayan diabetes mellitus — periferik dolaşım komplikasyonları ile; ülser eşlik ediyorsa ilgili kombinasyon/ek kod kuralı uygulanır).
   - **Ek Tanı (Tedavi/bakımı etkileyen komorbidite):** `I10` (Esansiyel [primer] hipertansiyon).
   Kronik hipertansiyon tek başına ana tanı yapılırsa vaka karması (CMI) ve klinik veri doğruluğu bozulur.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **ICD-10-AM / TIG Kodlama Defteri:** En az 10 farklı anonim vaka için ana tanı, ek tanı ve işlem kodu eşleştirme tablosu.
- [ ] **SKS Tıbbi Kayıt Kontrol Formu:** Epikriz, onam, ameliyat notu, alerji bilgisi ve kimlik tanımlayıcılarını denetleyen şablon.
- [ ] **KVKK & Gizlilik Beyan Dosyası:** Banko, telefon ve e-posta yoluyla bilgi paylaşım kurallarını içeren operasyonel kart.
- [ ] **Tıbbi Arşiv Saklama-İmha Planı:** Poliklinik, yatarak tedavi, adli vaka ve radyoloji kayıtlarının arşivleme ve dijitalleştirme rehberi.
- [ ] **Hızlı Tıbbi Kısaltmalar & Terminoloji Rehberi:** Güvenli kullanım listesi ve JCI/SKS tarafından yasaklanan hatalı kısaltmalar tablosu (ör. `U`, `IU`, `QD`).

---

## 5. Tıbbi Dokümantasyon ve Sekreterlik Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Tıbbi Sekreter / Hasta Kabul / Arşiv Elemanı | Randevu, kabul, HBYS veri girişi, epikriz/rapor yazımı ve arşiv düzeni. |
| **Deneyimli (2–5 yıl)** | Klinik Kodlayıcı (TIG/ICD-10) / Poliklinik Sorumlusu | Tanı-işlem kodlama, DRG doğrulama, istatistik raporlama ve KVKK kontrolü. |
| **Lider (5+ yıl)** | Tıbbi Arşiv Şefi / Sağlık Bilişimi & Kalite Sorumlusu | SKS/JCI dokümantasyon liderliği, e-dönüşüm projeleri ve ekip koordinasyonu. |
| **DGS / İleri Kariyer** | Sağlık Yönetimi / İşletme Lisansı / Sağlık Veri Uzmanı | DGS ile lisans tamamlama; hastane bilgi sistemleri proje yöneticiliği ve veri analitiği. |

---

## 6. Öz Değerlendirme Soruları

1. **ICD-10** kodlamasında **ana tanı** ile **ek tanı** arasındaki ayrımın **DRG/TIG** vaka karması ve sağlık istatistikleri üzerindeki etkisini açıklayınız.
2. **HL7/FHIR** standardı bir hastanenin farklı yazılımları (HBYS, LIS, PACS) ve ulusal **e-Nabız** sistemi arasında hangi sorunu çözer?
3. Telefonda kendisini "hastanın yakını" olarak tanıtan bir kişiye **6698 sayılı KVKK** ve Hasta Hakları Yönetmeliği gereği neden tanı/tahlil sonucu verilemez?
4. **SKS** kapsamında "hata doğurabilen tehlikeli kısaltmaların" (örneğin `U` veya sondaki `.0`) tıbbi dokümantasyonda yasaklanmasının hasta güvenliği gerekçesi nedir?
5. Bir ayda denetlenen 300 taburcu dosyasının 276’sı tam, 24’ü eksiktir. **Kayıt tamlık oranını** hesaplayınız ve $\%95$ hedefine ulaşmak için 2 önlem öneriniz.

---

## Kaynakça

- Dünya Sağlık Örgütü (WHO). *ICD-10 (International Statistical Classification of Diseases and Related Health Problems)* ve *ICD-11*.
- T.C. Sağlık Bakanlığı. *Sağlıkta Kalite Standartları (SKS) — Hastane*, *TİG / Klinik Kodlama Kılavuzları* ve *e-Nabız Entegrasyon Standartları*.
- HL7 International. *HL7 FHIR (Fast Healthcare Interoperability Resources) Specification*.
- T.C. Cumhurbaşkanlığı Mevzuat Bilgi Sistemi. *6698 Sayılı Kişisel Verilerin Korunması Kanunu* ve *5070 Sayılı Elektronik İmza Kanunu*.
- ISO. *ISO 15489-1: Information and Documentation — Records Management* ve *ISO/IEC 27001*.
