[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Tıbbi Dokümantasyon ve Sekreterlik: Temel Aksiyomlar ve Kuramsal Giriş
### *Tıbbi Dokümantasyon ve Sekreterlik · Kademe 01 Ders ve Uygulama Modülü*

> *“Kayıt altına alınmamış bir klinik işlem, bilimsel ve hukuki açıdan hiç yapılmamış sayılır; doğru belgeleme hasta güvenliğinin hafızasıdır.” — **Sağlık Bilgi Yönetimi İlkesi***

Bu modül, **Tıbbi Dokümantasyon ve Sekreterlik** disiplinini ayakta tutan temel aksiyomları, sağlık bilgi sistemleri (HBYS/EHR) mimarisini, uluslararası hastalık sınıflama standartlarını (ICD-10/ICD-11), veri kalitesi boyutlarını ve hasta mahremiyeti/KVKK hukukunu bütüncül bir ders kitabı derinliğiyle tanıtır. Kademe 02–04 arasındaki tıbbi terminoloji, klinik kodlama, tıbbi arşivleme ve sağlık istatistiği derslerinin tamamı bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Disiplinin Kapsamı

Tıbbi dokümantasyon ve sekreterlik, hastanın kuruma ilk başvurusundan taburculuğuna ve yıllar sonraki arşiv erişimine kadar uzanan **klinik, idari ve hukuki bilgi akışının** güvencesidir. Alanda üç değişmez aksiyom geçerlidir:

1. **Veri Bütünlüğü ve Çift Kimlik Doğrulama Aksiyomu:** Sağlık kayıtlarında “küçük” bir yazım hatası veya iki benzer isimli hastanın dosyasının karışması ölümcül ilaç, cerrahi veya tanı hatalarına yol açabilir. Her işlemde en az **iki farklı kimlik belirteci** (Ad-Soyad + Doğum Tarihi / T.C. Kimlik No / Protokol No) doğrulanır.
2. **Standartlaştırma ve Birlikte Çalışabilirlik Aksiyomu:** Serbest metinle tutulan dağınık notlar ne epidemiyolojik araştırmalarda ne de geri ödeme sistemlerinde (SUT/DRG) güvenle kullanılabilir. **ICD-10/ICD-11**, **SNOMED CT**, **LOINC** ve **HL7 FHIR** gibi uluslararası standartlar bilginin aynı anlamla taşınmasını sağlar.
3. **Mahremiyet, KVKK ve Tıbbi Gizlilik Aksiyomu:** Sağlık verileri 6698 sayılı KVKK uyarınca *“özel nitelikli kişisel veri”* sınıfındadır. Veriye yalnızca görevi gereği yetkili kişiler (“bilmesi gereken” ilkesi) erişebilir; tüm erişimler denetim izi (audit log) ile kayıt altında tutulur.

<!-- uaos:gorsel -->
![Hastane](../../../assets/lessons/hospital.webp)

> **🔎 Kavram Odağı · Hastane** — Hastane ya da sayrılarevi, hasta ve yaralılara acil sağlık hizmetlerini ayakta veya yatarak veren tıp merkezi ve sağlık kurumu. Devlet hastaneleri, özel sağlık kuruluşları, vakıf hastaneleri ve üniversite hastaneleri gibi çok çeşitli sağlık kuruluşu işletme türleri vardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Hastane)
>
> *Görsel: H501zalc · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hospital-de-Bellvitge.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Veri Kalitesi, Klinik Kodlama ve Arşiv Standartları

### Klinik Veri Kalitesinin Altı Temel Boyutu (AHIMA Çerçevesi)
| Boyut | Temel Soru | Kötü Uygulama Riski |
| :--- | :--- | :--- |
| **Doğruluk (Accuracy)** | Kayıt klinik gerçeği ve hekim değerlendirmesini tam yansıtıyor mu? | Yanlış tanı/tedavi, malpraktis |
| **Eksiksizlik (Completeness)** | Zorunlu alanlar (epikriz, onam, ICD kodu, hekim imzası) dolu mu? | SGK kesintisi, eksik hasta öyküsü |
| **Tutarlılık (Consistency)** | Patoloji raporu, epikriz ve faturalanan işlem birbiriyle örtüşüyor mu? | Denetim uyuşmazlığı, reddedilen fatura |
| **Zamanlılık (Timeliness)** | Kayıt işlem anında veya yasal süresi içinde sisteme girildi mi? | Gecikmiş kritik uyarı, vardiya kaybı |
| **Erişilebilirlik (Accessibility)** | Yetkili personel doğru dosyaya saniyeler içinde ulaşabiliyor mu? | Acil durumda zaman kaybı |
| **Gizlilik ve Güvenlik (Security)** | Yetkisiz erişim, silme ve veri sızıntısına karşı korunuyor mu? | KVKK cezası, hasta güven kaybı |

### Uluslararası Hastalık Sınıflaması: ICD-10 ve ICD-11 Yapısı
Dünya Sağlık Örgütü (DSÖ/WHO) tarafından geliştirilen **ICD (International Classification of Diseases)** kodları, hastalık, yaralanma ve ölüm nedenlerini ortak alfasayısal dile çevirir:
- **ICD-10 Örneği:** `E11.9` → `E` (Endokrin, beslenme ve metabolik hastalıklar), `11` (Tip 2 diyabetes mellitus), `.9` (Komplikasyonsuz).
- **ICD-11 Gelişimi:** Dijital ortamlar için yeniden tasarlanmıştır; **post-koordinasyon** (kök koda ek özellik/uzantı kodu bağlama) ve daha ayrıntılı klinik ifade kapasitesi sunar. Türkiye'de **HBYS** ve **e-Nabız** ekosisteminde tanı kodları geri ödeme (SUT), halk sağlığı istatistikleri ve Teşhis İlişkili Gruplar (**TİG / DRG**) hesaplamalarının temel girdisidir.

### Hastane İstatistiksel Kalite Göstergeleri
Tıbbi dokümantasyon uzmanı aşağıdaki temel performans oranlarını izler:

$$\text{Yatak İşgal Oranı (\%)} = \frac{\text{Toplam Yatılan Gün Sayısı}}{\text{Mevcut Yatak Sayısı} \times \text{Dönem Gün Sayısı}} \times 100$$

$$\text{Eksik Dosya Oranı (\%)} = \frac{\text{Eksik İmzalı / Kodsuz Taburcu Dosya Sayısı}}{\text{Toplam Taburcu Dosya Sayısı}} \times 100$$

$$\text{Ortalama Kalış Süresi (Gün)} = \frac{\text{Toplam Yatılan Gün Sayısı}}{\text{Taburcu + Ölen Hasta Sayısı}}$$

---

## 3. Kavramsal Hasta Kayıt ve Dokümantasyon Yaşam Döngüsü

```mermaid
flowchart LR
    A["Kabul & Çift Kimlik Doğrulama"] --> B["Aydınlatılmış Onam & Protokol Açma"]
    B --> C["Klinik Süreç & HBYS Veri Girişi"]
    C --> D["Taburculuk, Epikriz & ICD Kodlama"]
    D --> E["Kalite Denetimi & SUT/TİG Bildirimi"]
    E -->|"KVKK & Saklama Süresi"| F["Arşivleme & Kontrollü İmha"]
```

---

## 4. Adım Adım Uygulamalı Örnek Vaka: Taburculuk Dosyası Kalite ve Kodlama Denetimi

**Senaryo:** 120 yataklı bir hastanenin Dahiliye Kliniği'nde Nisan ayı (30 gün) boyunca toplam **2.880 hasta yatış günü** ve **480 taburculuk** gerçekleşmiştir. Tıbbi sekreterlik birimi, ay sonunda yaptığı kalite taramasında 36 taburcu dosyasında hekim imzası veya ikincil tanı kodunun eksik olduğunu tespit etmiştir. Ayrıca bir hastanın epikrizinde şu ifade yer almaktadır: *“Tip 2 diyabetli hasta, diyabetik böbrek yetmezliği (nefropati) nedeniyle yatırıldı; eşlik eden esansiyel hipertansiyon mevcut.”*

1. **Adım 1 — Hastane Performans Göstergelerinin Hesaplanması:**
   - Yatak İşgal Oranı:
     $$\frac{2880}{120 \times 30} \times 100 = \frac{2880}{3600} \times 100 = \%80,0$$
   - Ortalama Kalış Süresi:
     $$\frac{2880}{480} = 6,0\text{ gün}$$
   - Eksik Dosya Oranı:
     $$\frac{36}{480} \times 100 = \%7,5$$
   *Yorum:* %80 yatak işgal oranı verimli bir düzeye işaret eder; ancak Sağlıkta Kalite Standartları (SKS) hedefi açısından **%7,5 eksik dosya oranı yüksektir** ve geri ödeme reddi/hukuki risk doğurur (hedef genellikle <%2).
2. **Adım 2 — Örnek Epikrizin Doğru ICD-10 Kodlaması:**
   - **Ana Tanı:** Tip 2 diyabetes mellitus, renal (böbrek) komplikasyonlarla → `E11.2` *(yalnızca `E11.9` seçilirse komplikasyon bilgisi kaybolur ve TİG ağırlığı düşer!)*.
   - **Ek (İkincil) Tanı:** Esansiyel (primer) hipertansiyon → `I10`.
3. **Adım 3 — Düzeltici Faaliyet (SKS / DÖF):** Eksik 36 dosya, taburculuktan sonra hekim imzası ve eksik ek tanıların tamamlanması için HBYS üzerinde elektronik uyarı ile ilgili hekimlere yönlendirilir; gelecek ay için *“eksik zorunlu alanla taburculuk onaylanamaz”* (hard-stop) doğrulama kuralı devreye alınır.
4. **Adım 4 — Arşiv ve Gizlilik Kontrolü:** Tamamlanan dosya elektronik imza ile kilitlenir; fiziksel ek belgeler (varsa ıslak imzalı aydınlatılmış onam formları) kronolojik/protokol sırasıyla kilitli, yangına ve neme dayanıklı arşiv odasına aktarılır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Tıbbi sekreterin tek görevi randevu vermek ve yazı yazmaktır.”** *Eleştiri:* Modern sağlık sisteminde tıbbi dokümantasyon uzmanı; veri kalitesi denetçisi, klinik kodlayıcı, KVKK uygulayıcısı ve hekim-hasta-yönetim arasındaki bilgi köprüsüdür.
- **Yanılgı 2: “Kısaltma kullanmak hız kazandırır, zararı yoktur.”** *Eleştiri:* Standart dışı kısaltmalar (örneğin `MS` = multipl skleroz mu, mitral stenoz mu, morfin sülfat mı?) ölümcül klinik hatalara yol açar. SKS gereği yalnızca kurumun onayladığı güvenli kısaltma listesi kullanılabilir.
- **Yanılgı 3: “Aynı birimdeki tüm çalışanlar bütün hastaların e-Nabız ve HBYS kayıtlarını görebilir.”** *Eleştiri:* Bu, KVKK ve Hasta Hakları Yönetmeliği'ne açıkça aykırıdır. Şifre paylaşımı veya tedavi ilişkisi olmayan bir hastanın dosyasına bakmak disiplin suçu ve hukuki yaptırım doğurur.
- **Yanılgı 4: “Kâğıt veya dijital kayıttaki bir hata daksille/silme ile tamamen yok edilebilir.”** *Eleştiri:* Sağlık kaydı hukuki belgedir. Kâğıtta tek çizgi çekilerek tarih/imza ile düzeltilir; dijital HBYS'de ise **değişiklik izi (version history/audit trail)** korunarak *düzeltme/ek kayıt (addendum)* yapılır.

---

## 6. Öz Değerlendirme Soruları

1. **Sağlık verilerinin 6698 sayılı KVKK kapsamında “özel nitelikli kişisel veri” sayılması tıbbi sekreterin günlük iş akışında hangi üç somut kuralı zorunlu kılar?** *(İpucu: Ekran kilitleme, şifre paylaşmama, “bilmesi gereken” erişimi ve anonimleştirme.)*
2. **100 yataklı bir hastanede 30 günlük bir ayda 2.250 yatış günü gerçekleştiyse yatak işgal oranı yüzde kaçtır?** *(İpucu: $2250 / (100 \times 30) \times 100$.)*
3. **Komplikasyonlu diyabet vakasında `E11.9` yerine spesifik alt kod (`E11.2`) kullanmak hem halk sağlığı istatistiği hem de hastane finansmanı (SUT/TİG) açısından neyi değiştirir?** *(İpucu: Doğru hastalık yükü ve gerçek kaynak kullanımı yansıması.)*
4. **Klinik dokümantasyonda “doğruluk” ile “tutarlılık” boyutları arasındaki farkı bir epikriz örneğiyle açıklayın.** *(İpucu: Tek bir verinin gerçeğe uygunluğu vs. patoloji-epikriz-fatura uyumu.)*
5. **Bir hastanın taburculuk dosyasında hata fark edildiğinde dijital HBYS ortamında kayıt nasıl düzeltilmelidir?** *(İpucu: Silme/üzerine yazma değil, denetim izli ek kayıt/addendum.)*

---

## Kaynakça

- **M. A. LaTour, K. M. Eichenwald Maki & P. K. Oachs** — *Health Information Management: Concepts, Principles, and Practice (AHIMA)*: Sağlık bilgi yönetiminin temel başvuru kitabı.
- **WHO** — *ICD-10 ve ICD-11 Reference Guide*: Uluslararası hastalık sınıflaması ve kodlama kuralları.
- **T.C. Sağlık Bakanlığı** — *Sağlıkta Kalite Standartları (SKS - Hastane)* ve *Tıbbi Arşiv Mevzuatı*: Ulusal kalite ve dokümantasyon rehberi.
- **T.C. Mevzuatı** — *6698 Sayılı Kişisel Verilerin Korunması Kanunu (KVKK)* ve *Hasta Hakları Yönetmeliği*.
- **T.C. Sağlık Bakanlığı (Halk Sağlığı / Sağlık İstatistikleri)** — *e-Nabız, SUT ve TİG (DRG) Uygulama Rehberleri*.
