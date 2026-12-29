[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Sağlık ve Tıbbi Güvenlik: İleri Uzmanlık ve Proje Tasarımı
### *Sağlık ve Tıbbi Güvenlik · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Sağlık ve Tıbbi Güvenlik** alanında belirli bir uzmanlaşma hattına odaklanarak hasta güvenliği mühendisliği, enfeksiyon kontrolü, ilaç güvenliği ve hastane siber/operasyonel dayanıklılığı kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Sistemik Çerçeve

1999 yılında yayımlanan *To Err Is Human* raporu, sağlık hizmetlerindeki önlenebilir zararların çoğunun bireysel dikkatsizlikten değil, **hatalı tasarlanmış sistemlerden, iletişim kopukluklarından ve savunma katmanlarının eşzamanlı delinmesinden** kaynaklandığını ortaya koymuştur. James Reason'ın **İsviçre Peyniri Modeli (Swiss Cheese Model)**, her güvenlik önleminde (kontrol listesi, barkodlu ilaç doğrulama, akıllı infüzyon pompası, vardiya devir standardı) gizli boşluklar bulunduğunu ve kazaların bu boşlukların hizalanmasıyla oluştuğunu açıklar. Kademe 03 proje tasarımı bu nedenle “suçlu çalışanı” aramak yerine **kök neden analizi (RCA)**, **proaktif risk analizi (HFMEA)** ve **adil güvenlik kültürü (*just culture*)** ile sistem bariyerlerini güçlendirmeyi amaçlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Akut Bakım ve İlaç Güvenliği** | Yüksek riskli ilaçlar, LASA (benzer isimli/görünümlü), pompa hataları | Barkodlu doğrulama ve önleme protokolü |
| **Enfeksiyon Önleme & Biyogüvenlik** | Hastane kaynaklı enfeksiyon (HAI), el hijyeni ve sterilizasyon zinciri | IPC denetim planı ve sürveyans paneli |
| **Cerrahi & Acil Hasta Güvenliği** | Cerrahi kontrol listeleri, yanlış taraf/prosedür önleme ve SBAR devri | Simülasyonlu olay önleme ve RCA dosyası |
| **Klinik Siber & Kalite Güvence** | Tıbbi ağ güvenliği, kesinti planı, ramak kala bildirim ve olay analizi | HFMEA raporu ve iş sürekliliği planı |

---

## 2. Ödünleşim (Trade-Off), Biçimsel Risk Ölçümü ve Doğrulama Çerçevesi

İleri düzey **Sağlık ve Tıbbi Güvenlik** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Güvenlik Etkisi** | Önlenebilir olay hızı (1.000 hasta günü başına) ölçülebilir biçimde düşüyor mu? | PDSA döngüsü, kontrol grafiği ve vaka izlemi |
| **Güvenilirlik / Risk** | Tek hata noktaları ve işten kaçınma (*workaround*) davranışları yönetiliyor mu? | HFMEA, kök neden analizi (RCA) ve saha gözlemi |
| **Maliyet / Kaynak** | Güvenlik bariyeri personel iş yükü ve bütçe içinde uygulanabilir mi? | Maliyet-fayda ve zaman-hareket analizi |
| **Etik / Güvenlik Kültürü** | Cezalandırıcı olmayan ramak kala raporlama ve hasta şeffaflığı sağlanıyor mu? | Güvenlik iklimi anketi ve gizlilik kontrolü |

### Hata Oranı ve Olay İnsidansı Ölçütleri
Tıbbi güvenlik müdahalelerinin etkinliğini karşılaştırmak için standartlaştırılmış oranlar kullanılır:

$$\text{İnsidans Hızı} = \frac{\text{Olay Sayısı}}{\text{Toplam Riskli Hasta-Günü (veya İlaç Uygulaması)}} \times 1\,000$$

Hiyerarşik savunma katmanlarında ($k$ bağımsız bariyer, her birinin başarısızlık olasılığı $p_i$) **eşzamanlı delinme olasılığı**:

$$P_{\text{kaza}} = \prod_{i=1}^{k} p_i$$

*(Not: Ortak neden arızası — ör. aynı anda elektrik kesintisi veya aşırı yorgunluk — bağımsızlık varsayımını bozarak $P_{\text{kaza}}$ değerini hızla yükseltir.)*

---

## 3. Adım Adım İleri Proje ve HFMEA / Bariyer Atölyesi

**Proje Senaryosu:** Bir eğitim hastanesinde yüksek riskli IV ilaç (ör. potasyum klorür veya insülin) hazırlama ve uygulama sürecinde, son 6 ayda $50.000$ ilaç uygulamasında $15$ ciddi ramak kala ve $2$ hasta zararlı olay bildirilmiştir. Güvenlik ekibi **İsviçre Peyniri** savunma zincirini ve **HFMEA** (Sağlık Hizmeti Hata Modu ve Etkileri Analizi) tablosunu kuracaktır.

**Adım 1 — Baz Olay Oranının Hesabı:**
- Toplam kritik sapma (ramak kala + olay): $17 / 50\,000 \times 1\,000 = \mathbf{0.34\ \text{sapma / 1.000 uygulama}}$
- Hasta zararlı olay: $2 / 50\,000 \times 1\,000 = \mathbf{0.04\ \text{olay / 1.000 uygulama}}$

**Adım 2 — Çok Katmanlı Bariyer Olasılık Hesabı:**
Eğer üç bağımsız bariyer kurulursa:
1. Eczane bilgisayarlı doz sınırı kontrolü ($p_1 = 0.05$ hata payı)
2. Barkodlu hasta-ilaç eşleştirme ($p_2 = 0.04$ hata payı)
3. Akıllı pompa yumuşak/sert doz limiti ($p_3 = 0.02$ hata payı)

Teorik bağımsız delinme olasılığı:

$$P_{\text{kaza}} = 0.05 \times 0.04 \times 0.02 = 4.0 \times 10^{-5} = \mathbf{0.04\ \text{hata / 1.000 uygulama (üst sınır öncesi)}}$$

Ancak uygulamada hemşireler yoğunlukta barkodu elle geçerse (*workaround*), $p_2 \approx 0.50$'ye fırlar ve risk **12.5 kat büyür**!

**Adım 3 — Müdahale ve PDSA İyileştirme Döngüsü:**
1. *Zorlayıcı fonksiyon (Forcing function):* Konsantre elektrolitler servis dolaplarından kaldırılıp yalnızca merkezi eczanede hazır seyreltilmiş olarak verilir.
2. *İnsan faktörleri düzeltmesi:* Çalışanların barkod sistemini neden atladığı araştırılır (ör. bozuk okuyucu, ağ kopması) ve teknik engel giderilir.
3. *Ölçüm:* 3 aylık izlemde sapma hızı $0.34 \to \le 0.12 / 1.000$ hedefine çekilir.

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam, Olay Tanımı ve Kısıt Belgesi (Hafta 1–2):** İncelenecek klinik süreç, ölçütler ve hasta güvenliği hedefleri (IPSG/WHO) netleştirilir.
2. **Süreç Akışı ve Alternatif Bariyer İncelemesi (Hafta 3–5):** Zayıf halkalar belirlenir; eğitim/uyarı gibi zayıf bariyerler yerine fiziksel/yazılımsal güçlü bariyerler seçilir.
3. **HFMEA, Pilot Uygulama ve PDSA Doğrulaması (Hafta 6–11):** Küçük bir serviste pilot devreye alım, *workaround* gözlemi ve kontrol grafikleriyle iteratif iyileştirme yapılır.
4. **Final Teslim ve Savunma (Hafta 12–14):** RCA/HFMEA raporu, SOP taslağı ve yönetici özeti jüri değerlendirmesine sunulur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Daha Fazla Uyarı ve Eğitim Hatayı Sıfırlar” Yanılgısı:** İnsan faktörleri hiyerarşisinde eğitim ve hatırlatma en *zayıf* önlemlerdir; yorgunluk ve acil baskıda çökerler. En güçlü önlemler fiziksel tasarım değişikliği ve zorlayıcı fonksiyonlardır (*forcing functions*).
2. **“Ramak Kala Sayısı Arttıysa Hastane Kötüye Gidiyordur” Yanılgısı:** Güvenlik kültürü gelişen kurumlarda bildirim sayısı ilk dönemde *artar*; bu kötüleşme değil, görünmeyen gizli tehlikelerin yüzeye çıkmasıdır.
3. **Bariyerlerin Daima Bağımsız Olduğunu Sanmak:** Ortak neden arızaları (aynı yanlış etiketleme, aynı elektrik kesintisi, sistemik personel eksikliği) tüm peynir dilimlerini aynı anda delebilir.
4. **Siber Güvenliği Yalnızca BT Sorunu Görmek:** Fidye yazılımı saldırısı EHR ve laboratuvar erişimini kestiğinde bu doğrudan bir hasta güvenliği ve acil tıp krizidir; kâğıt tabanlı kesinti tatbikatları zorunludur.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki ilaç güvenliği örneğinde hemşirelerin yoğunluk nedeniyle barkod okutmadan devam etmesi (*workaround*) hangi sistemik nedenden doğar ve nasıl çözülür?
   *İpucu: Cezalandırma yerine kullanılabilirlik, cihaz hızı ve iş yükü analizini açıklayınız.*
2. İsviçre Peyniri Modeli'nde “ortak neden arızası” ($p_1, p_2, p_3$ bağımsızlığının bozulması) hesaplanan kaza riskini nasıl etkiler?
   *İpucu: Çarpım kuralının geçersizleşmesini bir elektrik kesintisi veya yanlış master katalog örneğiyle açıklayınız.*
3. Güvenlik müdahaleleri hiyerarşisinde “çalışanı yeniden eğitmek” ile “konsantre ilacı servisten kaldırmak” arasındaki etkinlik farkı nedir?
   *İpucu: Zayıf (idari) vs. güçlü (tasarım/eliminasyon) kontrol basamaklarını karşılaştırınız.*
4. Bir hastane bilgi yönetim sisteminde SBAR (Durum-Geçmiş-Değerlendirme-Öneri) iletişim standardı hangi tür tıbbi hataları azaltır?
   *İpucu: Vardiya ve bölüm devirlerindeki eksik veya belirsiz bilgi aktarımını inceleyiniz.*
5. Adil güvenlik kültürü (*just culture*) “insan hatası”, “riskli davranış” ve “pervasız ihmal” arasında neden ayrım yapar?
   *İpucu: Teselli/sistem iyileştirme, koçluk ve hesap sorulabilirlik tepkilerini eşleştiriniz.*

---

## 7. Önerilen İleri Araç Yığını

- **Literatür & Kanıt:** `PubMed`, `Cochrane Library`, `GRADEpro`, `Zotero`, `WHO Patient Safety`
- **Veri & Kalite Analizi:** `R (epiR, qicharts2/SPC)`, `Jamovi`, `SPSS`, `REDCap`
- **Klinik Standart & Referans:** `WHO ICD-11`, `JCI/SAS Standartları`, `UpToDate`, `ISMP Kılavuzları`

---

## Kaynakça

- **L. T. Kohn, J. M. Corrigan & M. S. Donaldson (IOM)** — *To Err Is Human: Building a Safer Health System*, National Academies Press.
- **J. Reason** — *Human Error*, Cambridge University Press.
- **C. Vincent** — *Patient Safety*, Wiley-Blackwell.
- **WHO** — *Global Patient Safety Action Plan 2021–2030*.
- **S. Dekker** — *Just Culture: Balancing Safety and Accountability*, CRC Press.
