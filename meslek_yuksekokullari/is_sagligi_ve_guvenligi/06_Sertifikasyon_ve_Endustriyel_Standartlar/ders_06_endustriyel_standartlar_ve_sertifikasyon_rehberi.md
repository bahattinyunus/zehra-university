[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 İş Sağlığı ve Güvenliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *İş Sağlığı ve Güvenliği · Kademe 06 Ders ve Uygulama Modülü*

> *“İş kazalarının önlenmesi bir şans meselesi değil; mevzuata uygun risk değerlendirmesi, mühendislik kontrolleri ve kesintisiz saha gözetiminin ürünüdür.” — **İSG Önleme İlkesi***

Bu modül, **İş Sağlığı ve Güvenliği** önlisans birikimini 6331 Sayılı Kanun yükümlülüklerine, ISO 45001 yönetim sistemine, C Sınıfı İş Güvenliği Uzmanlığı sınav mimarisine ve doğrulanabilir bir denetim/risk portfolyosuna dönüştürmek üzere hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam, Geçerlilik ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ana Yasal Çerçeve** | **6331 Sayılı İş Sağlığı ve Güvenliği Kanunu** | ÇSGB / İSGGM | Risk değerlendirmesi, acil durum planı, eğitim, sağlık gözetimi ve çalışan temsilcisi görevleri. |
| **Uzmanlık Sertifikası** | **C Sınıfı İş Güvenliği Uzmanlığı (İSG-KATİP)** | ÇSGB / ÖSYM | Az tehlikeli sınıfta doğrudan görev (geçiş düzenlemeleri hariç); vize yenileme 5 yılda bir. |
| **İSG Yönetim Sistemi** | **ISO 45001:2018** | ISO / TSE | PUKÖ döngüsü, çalışan katılımı, tehlike tanımlama, düzeltici faaliyet ve iç tetkik standardı. |
| **Uluslararası İSG** | **NEBOSH IGC / IOSH Managing Safely** | NEBOSH / IOSH | Çok uluslu şirketler ve şantiyelerde küresel geçerliliğe sahip uygulamalı güvenlik sertifikası. |
| **Kimyasal Güvenlik** | **KKDİK & SEA Yönetmeliği (GHS/CLP)** | ÇŞİDB / AB | Güvenlik Bilgi Formu (GBF/SDS – 16 bölüm), piktogramlar, H/P ifadeleri ve depolama uyumu. |
| **Fiziksel Etmenler** | **Gürültü, Titreşim, Toz ve Termal Konfor Yön.** | ÇSGB / TÜRKAK | En düşük/en yüksek eylem değerleri ve sınır değerlerin akredite (ISO 17025) ölçümü. |
| **Yangın & Acil Durum** | **Binaların Yangından Korunması Hakkında Yön.** | İçişleri / ÇŞİDB | Yangın yükü, kaçış mesafeleri, söndürme sınıfları (A/B/C/D/F) ve tatbikat kayıtları. |
| **Elektrik & Kaldırma** | **İş Ekipmanlarının Kullanımında Sağlık ve Güv. Yön. (EN 60204-1 / TS EN 1495)** | ÇSGB / TSE | Basınçlı kaplar, vinçler, forklift, iskele ve topraklama periyodik kontrol esasları. |

---

## 2. Sınav, Akreditasyon ve Yetkinlik Hazırlık Mimarisi

ÖSYM tarafından düzenlenen C Sınıfı İSG Uzmanlığı sınavı (50 soru, 75 dakika, **70/100 barajı = 35 doğru**) beş temel konu grubunu ölçer:

1. **Hukuk ve Temel İSG Mevzuatı (%25):** 6331 Sayılı Kanun, 4857 Sayılı İş Kanunu, SGK iş kazası bildirimi (3 iş günü) ve tehlike sınıfı belirleme.
2. **Risk Değerlendirmesi ve Yönetim Sistemleri (%25):** Kontrol hiyerarşisi (Eliminasyon → İkame → Mühendislik → İdari → KKD), 5×5 L-Tipi Matris, Fine-Kinney ve FMEA.
3. **Teknik Konular ve İş Hijyeni (%25):** Kapalı alan, yüksekte çalışma, kazı güvenliği, elektrikte koruma/LOTO, basınçlı kaplar ve ortam ölçümleri.
4. **Kimyasal, Biyolojik, Ergonomik ve Psikososyal Riskler (%15):** SDS okuma, mesleki maruziyet sınırları (TWA/STEL), elle taşıma ve ekranlı araçlar.
5. **Acil Durumlar, Yangın ve Meslek Hastalıkları (%10):** Ekiplerin kurulması (tehlike sınıfına göre 30/40/50 çalışanda 1 kişi), tahliye planı ve kök neden analizi (5 Neden / Balık Kılçığı).

---

## 3. Çözümlü Uygulamalı Vaka ve Hesaplama

**Senaryo:** Bir metal imalat atölyesinde iki değerlendirme yapılmaktadır:
- **(a) Fine-Kinney Risk Analizi:** Koruyucusuz giyotin makas kullanımı için Olasılık `O = 6` (oldukça mümkün), Frekans `F = 6` (her gün sürekli) ve Şiddet `Ş = 40` (ciddi yaralanma / uzuv kaybı) olarak belirlenmiştir.
- **(b) Gürültü Maruziyeti:** Bir operatör 8 saatlik vardiyada ölçülen gürültü düzeyinin **91 dB(A)** olduğu pres hattında kulak koruyucusuz çalışmaktadır. Günlük maruziyet sınır değeri **L_EX,8h = 87 dB(A)** (en yüksek eylem değeri 85 dB(A), en düşük eylem değeri 80 dB(A)) için izin verilen korunmasız maksimum süreyi (3 dB değişim kuralı ile) hesaplayınız.

**Çözüm:**

**(a) Fine-Kinney Risk Skoru:**
- `R = O × F × Ş = 6 × 6 × 40 = 1.440`
- Sınıflandırma: `R > 400` → **Tolerans Gösterilemez Risk (Çok Yüksek)**. İş derhal durdurulmalı, makineye ışık perdesi/çift el kumanda ve sabit koruyucu (mühendislik önlemi) takılmalıdır.

**(b) Gürültü Maruziyet Süresi (3 dB Kuralı):**
Her +3 dB artış ses enerjisini 2 katına çıkarır ve izin verilen süreyi yarıya indirir:
- 85 dB(A) (en yüksek eylem) referans: 8 saat
- 88 dB(A): 4 saat
- 91 dB(A): **2 saat**
- Sınır değer `L_EX,8h = 87 dB(A)` esas alınırsa: `T = 8 / 2^((91 − 87)/3) = 8 / 2^(1,333) = 8 / 2,52 ≈ 3,17 saat` (3 saat 10 dakika).

**Uygulama Kararı:** 91 dB(A) > 85 dB(A) olduğundan kulak koruyucu kullanımı zorunludur, işaretleme yapılır, ses yalıtımlı kabin planlanır ve periyodik odyometri takibi uygulanır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Risk Değerlendirmesi Dosyası:** Bir örnek atölye veya ofis için 15 tehlikelik Fine-Kinney + düzeltici faaliyet planı.
- [ ] **Acil Durum Eylem Planı (ADEP):** Kroki, toplanma bölgesi, ekip listesi ve tatbikat tutanağı şablonu.
- [ ] **İSG Eğitim ve Zimmet Seti:** Yıllık eğitim planı, işe giriş eğitim katılım formu ve EN belgeli KKD zimmet tutanağı.
- [ ] **Ramak Kala & Kaza Kök Neden Raporu:** 5 Neden / Balık Kılçığı diyagramı içeren 2 örnek inceleme.
- [ ] **Periyodik Kontrol Takip Matrisi:** Vinç, kompresör, elektrik panosu ve yangın tüpü kontrol tarih çizelgesi.

---

## 5. Kariyer Merdiveni ve DGS / İleri Sertifikasyon Yol Haritası

| Seviye | Unvan Örnekleri | Sorumluluk ve Sertifikasyon Hedefi |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | İSG Teknikeri / C Sınıfı İGU | Saha gözetimi, eğitim kayıtları, İSG-KATİP takibi ve acil durum tatbikatı. |
| **Deneyimli (2–5 yıl)** | Kıdemli İGU / OSGB Uzmanı | Çoklu işletme risk analizi, ISO 45001 iç tetkiki ve periyodik kontrol koordinasyonu. |
| **Lider (5+ yıl)** | İSG Yöneticisi / B Sınıfı İGU (yüksek lisans/süre) | Kurumsal emniyet kültürü, yüklenici yönetimi, kaza soruşturma ve üst yönetim raporu. |
| **DGS / İleri Kariyer** | İSG Lisans / Acil Yardım ve Afet Yön. | DGS ile lisans tamamlama; ardından B/A sınıfı uzmanlık ve NEBOSH IGC. |

---

## 6. Öz Değerlendirme Soruları

1. **6331 Sayılı Kanun’a göre iş kazaları meydana geldikten sonra SGK’ya en geç kaç iş günü içinde bildirilmelidir?**
   a) 1 iş günü · b) 3 iş günü · c) 7 iş günü · d) 15 iş günü
2. **Çalışanların Gürültü ile İlgili Risklerden Korunmalarına Dair Yönetmelik’te günlük gürültü maruziyet sınır değeri kaç dB(A)’dır?**
   a) 80 dB(A) · b) 85 dB(A) · c) 87 dB(A) · d) 95 dB(A)
3. **Tehlike kontrol hiyerarşisinde en etkili ve ilk başvurulması gereken önlem basamağı hangisidir?**
   a) Kişisel Koruyucu Donanım (KKD) · b) İdari önlemler · c) Eliminasyon (ortadan kaldırma) · d) Uyarı levhası
4. **Fine-Kinney yönteminde elde edilen risk skoru R = 280 hangi risk sınıfına girer?**
   a) Önemsiz (<20) · b) Olası risk (20–70) · c) Önemli/Esaslı risk (200–400) · d) Tolerans gösterilemez (>400)
5. **Çok tehlikeli sınıfta yer alan 120 çalışanlı bir işyerinde yangınla mücadele, arama-kurtarma ve tahliye ekiplerinin her birinde en az kaç destek elemanı görevlendirilmelidir?**

**Yanıt Anahtarı:** 1-b · 2-c · 3-c · 4-c · 5- Çok tehlikeli sınıfta her 30 çalışana 1 kişi olduğundan `120 / 30 = 4` kişi/ekip (ilkyardım ekibi ise her 10 çalışana 1 kişi → 12 kişi).

---

## Kaynakça

- 6331 Sayılı *İş Sağlığı ve Güvenliği Kanunu* ve ilgili ikincil yönetmelikler (İSGGM).
- *İş Sağlığı ve Güvenliği Risk Değerlendirmesi Yönetmeliği* ve *İşyerlerinde Acil Durumlar Hakkında Yönetmelik*.
- *Çalışanların Gürültü ile İlgili Risklerden Korunmalarına Dair Yönetmelik*.
- ISO 45001:2018: *Occupational health and safety management systems — Requirements*.
- Kinney, G. F. & Wiruth, A. D., *Practical Risk Analysis for Safety Management*.
