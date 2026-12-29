[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Sağlık Bilimi ve Teknolojisi: İleri Uzmanlık ve Proje Tasarımı
### *Sağlık Bilimi ve Teknolojisi · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Sağlık Bilimi ve Teknolojisi** alanında belirli bir uzmanlaşma hattına odaklanarak klinik iş akışı, birlikte çalışabilirlik (HL7 FHIR), biyoistatistik doğrulama ve hasta güvenliği kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Kavramsal ve Teknoloji Bağlamı

Modern sağlık sistemleri giderek artan kronik hastalık yükü, sağlık iş gücü kısıtları ve veri parçalanmışlığıyla karşı karşıyadır. Elektronik sağlık kayıtları (EHR), giyilebilir sensörler, uzaktan hasta izleme (RPM) ve **klinik karar destek sistemleri (CDSS)** büyük potansiyel taşır; ancak pek çok dijital sağlık projesi klinik iş akışına entegre olamadığı, yanlış alarm ürettiği (*alert fatigue*) veya farklı demografik gruplarda kalibre edilmediği için sahada başarısız olur. Kademe 03 proje tasarımı bu nedenle salt teknoloji geliştirmeyi değil, **kanıta dayalı klinik etkiyi (NNT/ARR), birlikte çalışabilirliği ve gerçek yaşam doğrulamasını** bütünleştiren bir mühendislik ve klinik kalite pratiğidir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Akut ve Yoğun Klinik Bakım** | Kritik hasta izlemi, erken uyarı skorları (NEWS2/sepsis) ve hızlı müdahale | Simülasyonlu acil olgu portföyü ve alarm eşik analizi |
| **Kronik Hastalık ve Uzaktan İzlem** | Uzun dönem yönetim, tedavi uyumu ve fonksiyonel iyileşme | Çok disiplinli uzaktan bakım protokolü |
| **Koruyucu ve Toplum Sağlığı** | Tarama programları, sağlık okuryazarlığı ve epidemiyoloji | Maliyet-etkin toplum müdahale planı |
| **Klinik Kalite ve Sağlık Bilişimi** | HL7 FHIR birlikte çalışabilirliği, CDSS ve hasta güvenliği göstergeleri | Kalite iyileştirme ve doğrulama denetim raporu |

---

## 2. Ödünleşim (Trade-Off), Biyoistatistiksel Ölçütler ve Doğrulama Çerçevesi

İleri düzey **Sağlık Bilimi ve Teknolojisi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Klinik Etki** | Müdahale gerçekten hasta sonucunu (mortalite, yeniden yatış) iyileştiriyor mu? | RKÇ/kohort analizi, ARR, NNT ve kalibrasyon |
| **Güvenilirlik / Risk** | Alarm yorgunluğu, veri eksikliği veya yanlış negatif riski yönetiliyor mu? | Stres testi, FMEA ve alt grup duyarlılık analizi |
| **Maliyet / Kaynak** | Birim hasta maliyeti, hekim zamanı ve entegrasyon yükü sürdürülebilir mi? | Maliyet-etkililik (ICER/QALY) ve alternatif analizi |
| **Etik / Gizlilik** | KVKK/GDPR özel nitelikli sağlık verisi ve algoritmik adalet korunuyor mu? | Etik kurul, şifreleme ve yaşam döngüsü kontrolü |

### Klinik Etki ve Tarama Doğruluğu Formülleri
Bir sağlık teknolojisinin veya önleyici müdahalenin gerçek mutlak faydası **Mutlak Risk Azalması (ARR)** ve **Tedavi Edilmesi Gereken Sayı (NNT)** ile ölçülür:

$$\mathrm{ARR} = \mathrm{CER} - \mathrm{EER}, \qquad \mathrm{NNT} = \frac{1}{\mathrm{ARR}}$$

Burada $\mathrm{CER}$ kontrol grubu olay oranını, $\mathrm{EER}$ ise müdahale grubu olay oranını gösterir. Erken uyarı sistemlerinde ayrıca **Duyarlılık** ($\mathrm{TP}/(\mathrm{TP}+\mathrm{FN})$), **Özgüllük** ($\mathrm{TN}/(\mathrm{TN}+\mathrm{FP})$) ve **Pozitif Öngörü Değeri** ($\mathrm{PPV} = \mathrm{TP}/(\mathrm{TP}+\mathrm{FP})$) birlikte raporlanmalıdır.

---

## 3. Adım Adım İleri Proje Tasarım Atölyesi (Sepsis Erken Uyarı CDSS)

**Proje Senaryosu:** Bir hastane, servis hastalarında erken sepsis tespiti için elektronik kayıtlardan beslenen bir CDSS (karar destek) prototipini değerlendirmektedir. 1.000 hastalık retrospektif doğrulama setinde gerçek sepsis görülme sıklığı (prevalans) %5'tir (50 hasta). Önerilen modelin duyarlılığı %84, özgüllüğü %85 olarak ölçülmüştür. Buna ek olarak önceki bir pilotta sepsis erken protokolü mortaliteyi kontrol grubunda %20'den ($\mathrm{CER}=0.20$) müdahale grubunda %14'e ($\mathrm{EER}=0.14$) düşürmüştür.

**Adım 1 — Karışıklık Matrisi ve Alarm Yorgunluğu Analizi:**
- Gerçek sepsis ($n = 50$): $\text{TP} = 50 \times 0.84 = 42$, $\text{FN} = 8$ (kaçırılan).
- Sepsis olmayan ($n = 950$): $\text{TN} = 950 \times 0.85 \approx 808$, $\text{FP} = 142$ (yanlış alarm).
- Toplam uyarı sayısı: $42 + 142 = 184$.
- **Pozitif Öngörü Değeri (PPV):**
  $$\mathrm{PPV} = \frac{42}{184} \approx 0.228\ (\%22.8)$$

**Adım 2 — Klinik Etki (ARR ve NNT) Hesabı:**

$$\mathrm{ARR} = 0.20 - 0.14 = 0.06\ (\%6.0), \qquad \mathrm{NNT} = \frac{1}{0.06} \approx \mathbf{16.7 \approx 17\ \text{hasta}}$$

Yani zamanında uygulanan protokol sayesinde her 17 gerçek sepsis hastasından **1'inin hayatı kurtarılmaktadır**.

**Adım 3 — Tasarım Kararı ve İş Akışı Entegrasyonu:**
Her 1 doğru alarm için yaklaşık **3.4 yanlış alarm** ($142/42$) üretildiğinden doğrudan “acil ekip çağır” otomasyonu alarm yorgunluğu yaratacaktır. Proje ekibi iki kademeli mimari tasarlar: orta riskli uyarılar hemşire başına düşük gürültülü kontrol listesine (laktat/ateş/tansiyon doğrulama) düşer; yalnızca doğrulanmış yüksek riskli skorlar hekim eskalasyonuna bağlanır.

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam, Klinik Soru (PICO) ve Kısıt Belgesi (Hafta 1–2):** Hedef hasta grubu, müdahale, karşılaştırıcı ve ölçülebilir sonlanımlar netleştirilir.
2. **Veri Mimarisi ve Alternatif İncelemesi (Hafta 3–5):** HL7 FHIR / ICD-11 veri eşlemesi yapılır; en az iki müdahale/model yaklaşımı matrisle karşılaştırılır.
3. **Prototip, Doğrulama ve Sessiz Mod Pilotu (Hafta 6–11):** Sistem karar vermeyen “gölge modda” (*silent shadow deployment*) test edilerek yanlış alarm ve alt grup sapması ölçülür.
4. **Final Teslim ve Savunma (Hafta 12–14):** Klinik doğrulama raporu, yeniden üretilebilir kod/analiz ve yönetici özeti jüriye sunulur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Göreli Risk Azalması (RRR) Mutlak Faydayı Gösterir” Yanılgısı:** %50 göreli azalma çok etkileyici duyulur; ancak baz olay oranı %0.2'den %0.1'e indiyse ARR sadece %0.1 ve NNT = 1000'dir. Kararlarda daima ARR ve NNT birlikte verilmelidir.
2. **“AUC = 0.90 Olan Model Klinikte Kesin İşe Yarar” Yanılgısı:** Düşük prevalanslı hastalıklarda yüksek AUC, çok düşük PPV ve aşırı yanlış alarm anlamına gelebilir. Kalibrasyon ve klinik karar eğrisi (decision curve) analizi şarttır.
3. **Retrospektif Veride Veri Sızıntısı (*Data Leakage*):** Örneğin “antibiyotik reçetesi yazıldı” veya “laktat testi istendi” gibi hekim şüphe sinyalleri modele girerse model hastalığı değil, hekimin zaten fark etmiş olduğu durumu tahmin eder.
4. **İnsan İş Yükünü Hesaba Katmamak:** En doğru sağlık teknolojisi bile yoğun serviste fazladan 5 dakikalık ekran tıklaması gerektiriyorsa terk edilir.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki sepsis CDSS örneğinde modelin özgüllüğü %85'ten %95'e çıkarılırsa (duyarlılık %84 sabit) yanlış alarm sayısı ve PPV nasıl değişir?
   *İpucu: $\text{FP} = 950 \times 0.05 \approx 48$ alarak yeni PPV değerini hesaplayınız.*
2. Bir aşı veya tarama çalışmasında $\mathrm{ARR} = 0.02$ olarak bulunmuşsa NNT değeri kaçtır ve klinik olarak nasıl yorumlanır?
   *İpucu: $1/\mathrm{ARR}$ oranını hesaplayıp sade bir cümleyle ifade ediniz.*
3. Dijital sağlık uygulamalarında HL7 FHIR standardı neden kapalı özel veri şemalarına göre kritik bir birlikte çalışabilirlik avantajı sağlar?
   *İpucu: Hastaneler arası veri paylaşımı, API tabanlı JSON kaynakları ve satıcı bağımlılığını tartışınız.*
4. Bir yapay zeka karar destek aracını canlıya almadan önce “gölge mod” (*shadow deployment*) çalıştırmak hangi riski görünür kılar?
   *İpucu: Gerçek zamanlı veri kalitesi, gecikme ve gerçek alarm yükünü hastaya dokunmadan ölçmeyi açıklayınız.*
5. Klinik veri projelerinde retrospektif testte “antibiyotik emri zamanı” gibi değişkenleri kullanmak neden geçerliliği bozar?
   *İpucu: Gelecekteki bilginin geçmiş tahmine sızmasını (*label/target leakage*) inceleyiniz.*

---

## 7. Önerilen İleri Araç Yığını

- **Literatür & Kanıt:** `PubMed`, `Cochrane Library`, `GRADEpro`, `Zotero`
- **Veri & Biyoistatistik:** `R (epiR, survival, pROC)`, `Python (scikit-learn)`, `Jamovi`, `REDCap`
- **Klinik Referans & Birlikte Çalışabilirlik:** `WHO ICD-11`, `HL7 FHIR`, `UpToDate`, `Anki`

---

## Kaynakça

- **R. H. Fletcher, S. W. Fletcher & G. S. Fletcher** — *Clinical Epidemiology: The Essentials*, Wolters Kluwer.
- **E. J. Topol** — *Deep Medicine: How Artificial Intelligence Can Make Healthcare Human Again*, Basic Books.
- **J. Loscalzo, A. Fauci et al.** — *Harrison's Principles of Internal Medicine*, McGraw Hill.
- **HL7 International** — *FHIR (Fast Healthcare Interoperability Resources) Specification*.
- **WHO** — *Global Strategy on Digital Health & GRADE Handbook*.
