[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Podoloji: İleri Uzmanlık ve Proje Tasarımı
### *Podoloji · Kademe 03 Ders ve Uygulama Modülü*

> *“Sağlıkta mükemmeliyet, her ölçümün, her kaydın ve her sterilizasyon adımının kusursuz tekrarındadır.” — **Florence Nightingale***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Podoloji** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Podoloji alanında ileri uzmanlık ve proje tasarımı, yalnızca rutin tırnak ve nasır bakımının ötesinde; yüksek riskli diyabetik ayak değerlendirmesi, plantar basınç dağılımı optimizasyonu (tabanlık/ortez tasarımı) ve periferik arter hastalığı (PAH) taramasına dayanır. Diyabetik hastalarda nöropati (duyu kaybı) ile vasküler yetmezlik birleştiğinde fark edilmeyen küçük bir mekanik sürtünme hızla ülser ve amputasyon zincirine dönüşebilir.

Bu ileri uygulama kademesinde proje tasarımı, el tipi Doppler cihazıyla yapılan Ayak Bileği-Kol İndeksi (Ankle-Brachial Index - ABI) taramasını ve risk tabakalama protokolünü sistematik biçimde kullanmayı gerektirir. Doğru ABI yorumlaması, hangi hastaya güvenle basınç/kompresyon veya debridman uygulanabileceğini ve hangi hastanın gecikmeden damar cerrahisine sevk edilmesi gerektiğini nesnel olarak belirler.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Cihaz & Kalite Uzmanlığı** | Kalibrasyon, günlük IQC ve bakım koordinasyonu | Cihaz kalite kontrol dosyası |
| **Klinik Süreç & Hasta Akışı** | Randevu, hazırlık, triyaj ve çoklu birim koordinasyonu | Süreç iyileştirme kontrol listesi |
| **Enfeksiyon & İş Güvenliği** | Sterilizasyon denetimi, KKD ve radyasyon/biyolojik emniyet | Biyogüvenlik denetim raporu |
| **DGS & Lisans Geçiş Hazırlığı** | İlgili lisans programına dikey geçiş akademik temeli | DGS çalışma ve ders planı |

<!-- uaos:gorsel -->
![Arches of the foot](../../../assets/lessons/arches_of_the_foot.webp)

> **🔎 Kavram Odağı · Arches of the foot** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Arches_of_the_foot)
>
> *Görsel: Mann, William Leake; Folsom, Spencer Augustus (both of the US Navy) · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Foot_care_and_shoe_fitting-Fig5_Cross_section_of_feet_showing_metatarsal_bones_forming_anterior_arch.png)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Podoloji** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen ölçüt ölçülebilir düzeyde karşılanıyor mu? | Kıyaslama, test verisi veya pilot uygulama |
| **Güvenilirlik / Risk** | Kenar durumlar ve olası arıza modları yönetiliyor mu? | Stres testi, FMEA veya duyarlılık analizi |
| **Maliyet / Kaynak** | Zaman, bütçe, enerji veya iş gücü sınırı korunuyor mu? | Bütçe/maliyet tablosu ve alternatif analizi |
| **Etik / Sürdürülebilirlik** | Yasal, çevresel ve toplumsal etki kabul edilebilir mi? | Mevzuat, gizlilik ve yaşam döngüsü kontrolü |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, ölçülebilir başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yaklaşım avantaj/dezavantaj matrisiyle karşılaştırılır ve gerekçeli seçim yapılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan model, analiz, vaka dosyası veya tasarım iterasyonlarla test edilerek revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir dosyalar ve yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Diyabetik Ayak Kliniğinde Bilateral ABI Taraması ve Sevk Önceliklendirmesi

Kronik diyabet öyküsü olan bir danışanın bilateral el tipi Doppler ölçümünde her iki koldan alınan en yüksek brakiyal sistolik basınç $P_{\text{kol}} = 130\text{ mmHg}$ olarak ölçülmüştür. Sağ ayak bileğinde ölçülen en yüksek sistolik basınç $P_{\text{sağ}} = 104\text{ mmHg}$, sol ayak bileğinde ise $P_{\text{sol}} = 68\text{ mmHg}$ bulunmuştur.

1. **Sağ ve sol ABI değerleri:**
$$\text{ABI}_{\text{sağ}} = \frac{104}{130} = 0.80$$
$$\text{ABI}_{\text{sol}} = \frac{68}{130} \approx 0.52$$

2. **Klinik sınıflandırma:**
- Sağ bacak ($0.80$): Hafif periferik arter hastalığı bandı ($0.70$–$0.89$); koruyucu takip ve risk faktörü kontrolü gerekir.
- Sol bacak ($0.52$): Orta dereceli periferik arter hastalığı ($0.40$–$0.69$); ciddi iskemi riski nedeniyle agresif debridman ve sıkı kompresyon kontrendikedir.

**Eleştirel Yorum:** Sol ayaktaki $\text{ABI} = 0.52$ bulgusu acil vasküler değerlendirme ve hekim sevki gerektirir. Ayrıca uzun süreli diyabetiklerde damar duvarı kireçlenmesi (Mönckeberg sklerozu) basıncı yapay olarak şişirip $\text{ABI} > 1.30$ üretebileceğinden şüpheli vakalarda ayak başparmak-kol indeksi (TBI) tamamlayıcı olarak ölçülmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **ABI > 1.30 Değerini 'Mükemmel Kan Dolaşımı' Olarak Yorumlamak:** Sıkıştırılamayan kireçlenmiş arterler yüksek ama yanıltıcı basınç üretir; bu durumda gerçek perfüzyon bozukluğu gizlenebilir ve TBI ölçümü şarttır.
2. **Ayak Bileğinde Nabız Hissedilmiyor Diye Hemen Yoğun Debridman ve Sıcak Uygulama Yapmak:** İskemik ve nöropatik ayakta sıcak uygulama yanık oluşturur, agresif kesim ise iyileşmeyen nekrotik ülser başlatabilir.
3. **Diyabetik Ayak Yara Önlemede Sadece Yara Çıktıktan Sonra Müdahalenin Yeterli Olduğunu Sanmak:** 10 g monofilament duyu testi, uygun ortez/ayakkabı ve günlük öz-muayene eğitimi diyabetik ülserlerin büyük bölümünü oluşmadan engeller.

---

## 6. Öz Değerlendirme Soruları

1. Sağ ayak bileği basıncı 104 mmHg yerine 140 mmHg ve brakiyal basınç 130 mmHg olsaydı ABI kaç çıkardı ve nasıl yorumlanırdı?
   *İpucu: $140 / 130 \approx 1.08$ değerinin normal (1.00–1.30) aralıkta yer aldığını doğrulayın.*
2. Diyabetik bir hastada ABI = 0.52 iken neden yüksek basınçlı kompresyon çorabı önerilmesi tehlikelidir?
   *İpucu: Dışarıdan uygulanan basıncın zaten düşük olan arteriyel kan akımını daha da keserek doku nekrozu riskini artırmasını açıklayın.*
3. Bir podoloji kliniğinde sterilizasyon ve yük azaltma (offloading) protokollerinin birlikte yönetilmesi neden iyileşme oranını belirler?
   *İpucu: Enfeksiyon kontrolü ile plantar tepe basıncının düşürülmesinin yara iyileşmesindeki tamamlayıcı rolünü özetleyin.*

---

## 7. Önerilen İleri Araç Yığını

- **Kayıt & Eğitim:** `Anki`, `WHO ICD-11 Tarayıcı`, `HBYS Eğitim Demoları`
- **Güvenlik & Kalite:** `SKS Kontrol Listeleri`, `Excel/Sheets (IQC grafikleri)`
- **Dokümantasyon:** `Google Docs/LibreOffice`, `Markdown`
