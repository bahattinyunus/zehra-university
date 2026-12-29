[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Tıbbi Dokümantasyon ve Sekreterlik: İleri Uzmanlık ve Proje Tasarımı
### *Tıbbi Dokümantasyon ve Sekreterlik · Kademe 03 Ders ve Uygulama Modülü*

> *“Sağlık kurumlarında kalite bir tesadüf değil; doğru tasarlanmış bilgi mimarisinin, eksiksiz denetimin ve etik kararlılığın ürünüdür.” — **Sağlık Bilgi Yönetimi İlkesi***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Tıbbi Dokümantasyon ve Sekreterlik** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek hastane ve klinik kısıtları altında uçtan uca bir **veri kalitesi, dijital arşiv veya klinik süreç iyileştirme projesi** tasarlamasını sağlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Kademe 03 düzeyinde öğrenci, doğrudan sağlık hizmetlerinin güvenliğine, mali sürdürülebilirliğine ve hukuki uyumluluğuna dokunan dört uzmanlaşma hattından birini seçer:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Ana Standart ve Mevzuat | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- | :--- |
| **Klinik Kodlama ve Gelir Döngüsü (DRG/TİG)** | Eksik ikincil tanı, SGK/SUT kesintileri, ICD-10/ICD-11 geçiş uyumu | WHO ICD-10/11, SUT, Sağlık Bakanlığı TİG rehberi | Vaka bazlı kodlama denetim raporu ve doğruluk skoru |
| **HBYS, Dijital Arşiv ve Birlikte Çalışabilirlik** | Kâğıtsız hastane geçişi, e-İmza süreçleri, HL7 FHIR / e-Nabız veri eşleşmesi | SKS Bilgi Yönetimi, HL7, TS 13298 Elektronik Belge | Uçtan uca dijital arşiv mimarisi ve saklama/imha planı |
| **Hasta Akışı ve Süreç İyileştirme (Yalın Hastane)** | Randevu bekleme süreleri, poliklinik darboğazları, eksik onam/tetkik gecikmesi | SKS Hasta Güvenliği, PUKÖ (PDCA) döngüsü | Değer akış haritası (VSM) ve iyileştirilmiş iş akışı |
| **KVKK, Bilgi Güvenliği ve Sağlık Etiği** | Yetkisiz erişim riski, denetim izi (audit log) incelemesi, veri anonimleştirme | 6698 sayılı KVKK, ISO/IEC 27001, Hasta Hakları Yönetmeliği | Sağlık birimi KVKK uyum kontrol listesi ve risk matrisi |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

Gerçek bir sağlık kurumunda “her veriyi sınırsız topla” veya “tüm erişimleri herkese kapat” gibi tek boyutlu çözümler çalışmaz. Dört boyut arasında dengeli mühendislik ve yönetim ödünleşimi kurulur:

| Boyut | Temel Tasarım Sorusu | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Veri Kalitesi ve Klinik Etki** | Hata, eksik dosya veya bekleme süresi ölçülebilir biçimde düşüyor mu? | Ön/son ölçüm (%), kodlama uyum oranı, süreç süresi |
| **Güvenilirlik ve Kesintisizlik (Risk)** | HBYS kesintisi veya siber olayda kayıt akışı nasıl sürüyor? | FMEA (Hata Türleri ve Etkileri Analizi), kâğıt acil planı |
| **Maliyet, Zaman ve İş Yükü** | Yeni form/kontrol hekim ve sekretere sürdürülemez bürokrasi yüklüyor mu? | İşlem başına saniye/tık sayısı, aylık adam-saat hesabı |
| **Hukuk, Gizlilik ve Etik** | Aydınlatılmış onam, saklama süresi ve “bilmesi gereken” ilkesi korunuyor mu? | KVKK uyumluluk kontrolü, erişim log simülasyonu |

### Risk Öncelik Sayısı (FMEA - RPN) Yaklaşımı
Süreç tasarımında olası dokümantasyon hatalarını önceliklendirmek için şu çarpım kullanılır:

$$\mathrm{RPN} = \text{Şiddet } (S) \times \text{Olasılık } (O) \times \text{Saptanabilirlik } (D)$$

Her parametre 1–10 arasında puanlanır. Örneğin *“yanlış hasta dosyasına patoloji raporu yüklenmesi”* yüksek şiddet ($S = 9$) ve düşük saptanabilirlik ($D = 7$) taşıyorsa olasılık düşük ($O = 3$) olsa bile $\mathrm{RPN} = 189$ çıkar ve en öncelikli tasarım önlemini gerektirir.

---

## 3. Uygulamalı Proje Geliştirme Akışı

```mermaid
flowchart LR
    A["Sorun & Mevcut Durum (As-Is)"] --> B["Kök Neden (Balık Kılçığı / FMEA)"]
    B --> C["Hedef Süreç Tasarımı (To-Be)"]
    C --> D["Pilot Uygulama & PUKÖ Testi"]
    D --> E["KVKK / SKS Doğrulama"]
    E -->|"Final Rapor & Yaygınlaştırma"| A
```

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Seçilen birimde (örneğin Acil Servis, Radyoloji veya Dahiliye Kliniği) mevcut durum (*As-Is*) haritalanır, ölçülebilir KPI hedefleri belirlenir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki iyileştirme senaryosu (örneğin yalnızca personel eğitimi vs. HBYS zorunlu alan kontrolü + hızlı kodlama rehberi) avantaj/maliyet/risk matrisiyle kıyaslanır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Kontrol listeleri, anonimleştirilmiş vaka veri setleri, Excel/Sheets IQC veya hata izleme grafikleri (Pareto / kontrol grafiği) hazırlanarak test edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir tablolar, KVKK değerlendirme eki ve yönetici özeti jüri sunumuna hazır hâle getirilir.

---

## 4. Adım Adım Uygulamalı Proje Atölyesi: SUT Kesintisi ve Eksik Epikriz Azaltma Projesi

**Senaryo:** Bir eğitim ve araştırma hastanesinin Genel Cerrahi Kliniği'nde son 3 ayda ortalama **%6,4 oranında** eksik veya tutarsız taburculuk dosyası nedeniyle geri ödeme kesintisi ve arşiv gecikmesi yaşanmaktadır. Aylık ortalama 600 taburculuk yapılmakta ve kesinti başına ortalama finansal gecikme/kayıp 1.200 TL olarak tahmin edilmektedir.

1. **Adım 1 — Mevcut Kayıp Analizi (Baz Çizgisi):**
   - Aylık sorunlu dosya sayısı: $600 \times 0,064 \approx 38\text{ dosya/ay}$.
   - Aylık tahmini mali risk: $38 \times 1.200\text{ TL} = 45.600\text{ TL/ay}$ (yıllık $\approx 547.200\text{ TL}$).
   - **Pareto Dağılımı (Kök Neden):** 38 dosyanın 19'u (%50) *eksik ikincil tanı/komplikasyon kodu*, 11'i (%29) *eksik e-İmza*, 8'i (%21) *uyumsuz patoloji/epikriz tarihi*.
2. **Adım 2 — Hedeflenen Tasarım (*To-Be* Müdahalesi):**
   - İlk %79'luk payı (Pareto'nun 80/20 kuralı) hedefleyen iki dijital kural tasarlanır: (a) HBYS'de taburculuk öncesi *e-İmza ve tarih tutarlılığı* için otomatik uyarı (hard-stop), (b) en sık görülen 25 cerrahi tanı için tıbbi sekreter ve asistan hekim masaüstü **ICD-10 hızlı kontrol kartı**.
3. **Adım 3 — Pilot Sonuç ve Yatırım Geri Dönüşü (ROI):**
   - Hedeflenen eksik dosya oranı: %6,4 → **%1,5** (ayda 38 yerine 9 dosya; 29 dosya önlenir).
   - Önlenen aylık finansal risk: $29 \times 1.200\text{ TL} = 34.800\text{ TL/ay}$.
   - Tek seferlik eğitim ve şablon uyarlama maliyeti 20.000 TL ise proje **ilk ay içinde** kendini amorti eder.
4. **Adım 4 — Güvenlik ve Sürdürülebilirlik Denetimi:** Her ay sonu 30 rastgele dosya (yaklaşık %5 örneklem) çift kör kodlama kontrolünden geçirilir. Denetim dosyalarında hasta ad-soyad ve T.C. kimlik bilgileri tamamen **anonimleştirilerek** (`H-001`..`H-030`) yalnızca proje ekibinin şifreli çalışma alanında işlenir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Hata oranını düşürmenin tek yolu personele daha dikkatli olmasını söylemektir.”** *Eleştiri:* İnsan dikkatine dayalı sözlü uyarılar geçicidir. Kalıcı iyileşme, *poka-yoke* (hata önleyici) sistem tasarımıyla — yani HBYS zorunlu alan kuralları, otomatik tarih doğrulama ve açılır liste standartlarıyla — sağlanır.
- **Yanılgı 2: “Excel'de tutulan denetim listeleri hasta adını içerse de içeride kaldığı sürece sorun olmaz.”** *Eleştiri:* Kurum içi kişisel bilgisayarda veya şifresiz bulutta hasta tanımlayıcı veri tutmak ciddi KVKK ve bilgi güvenliği ihlalidir. Analiz ve proje raporları mutlaka anonimleştirilmiş veya sözde-anonim (pseudonymized) veriyle yürütülmelidir.
- **Yanılgı 3: “Her dosya %100 manuel olarak üç kez kontrol edilirse kalite kusursuz olur.”** *Eleştiri:* Aşırı kontrol iş yükünü ve tükenmişliği patlatır, taburculuğu geciktirir. Risk tabanlı örnekleme ve yüksek RPN'li alanlarda otomasyon çok daha sürdürülebilir bir mühendislik yaklaşımıdır.
- **Yanılgı 4: “Yalnızca bilişim birimi HBYS hatalarından sorumludur.”** *Eleştiri:* Yazılımcılar klinik bağlamı ve SUT/ICD ayrıntılarını tek başına bilemez. İş gereksinimini doğru tanımlayan taraf tıbbi dokümantasyon uzmanıdır; disiplinlerarası tasarım şarttır.

---

## 6. Öz Değerlendirme Soruları

1. **Seçeceğiniz bir uzmanlaşma hattında “Mevcut Durum (As-Is)” ile “Hedeflenen Durum (To-Be)” arasında hangi ölçülebilir KPI farkını hedeflersiniz?** *(İpucu: Süre, hata yüzdesi veya maliyet birimi belirtin.)*
2. **FMEA tablosunda *S=10, O=2, D=5* olan bir risk ile *S=4, O=8, D=3* olan bir riskten hangisi önce ele alınmalıdır? RPN ve hasta güvenliği açısından tartışın.** *(İpucu: Önce RPN hesaplayın, sonra yüksek şiddetli risklerin neden kritik olduğunu vurgulayın.)*
3. **Bir hastanede Pareto Analizi (80/20 kuralı) kullanmak sınırlı proje zamanını yönetmeye nasıl yardımcı olur?** *(İpucu: Az sayıda kök nedenin sorunların büyük çoğunluğunu üretmesi.)*
4. **Süreç iyileştirme projesinde “anonimleştirme” ile “sözde-anonimleştirme (pseudonymization)” arasındaki KVKK farkını açıklayın.** *(İpucu: Geri döndürülebilir kod anahtarının varlığı.)*
5. **HBYS kesintisi yaşandığında bir poliklinik veya servis sekreterinin veri kaybını önlemek için işletmesi gereken iş sürekliliği planının üç temel adımını yazın.** *(İpucu: Önceden basılı acil formlar, zaman damgalı kayıt ve sistem açıldığında geriye dönük doğrulamalı aktarım.)*

---

## Kaynakça

- **P. K. Oachs & A. Watters** — *Health Information Management: Concepts, Principles, and Practice*: İleri veri yönetimi, gelir döngüsü ve kalite denetimi.
- **T.C. Sağlık Bakanlığı** — *Sağlıkta Kalite Standartları (SKS)* ve *Bilgi Güvenliği Uyum Rehberi*.
- **WHO** — *ICD-11 Implementation or Transition Guide*: Klinik kodlama dönüşümü ve kalite kontrol metodolojisi.
- **M. Graban** — *Lean Hospitals*: Sağlık kurumlarında değer akışı haritalama, PUKÖ ve hata önleme (*poka-yoke*).
- **T.C. KVKK & ISO/IEC 27001** — *Özel Nitelikli Kişisel Verilerin İşlenmesinde Yeterli Önlemler* ve bilgi güvenliği yönetim sistemi standartları.
