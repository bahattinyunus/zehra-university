[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Sağlık Yönetimi: İleri Uzmanlık ve Proje Tasarımı
### *Sağlık Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Sağlık Yönetimi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Sağlık yönetiminde ileri uzmanlık ve proje tasarımı, hastane operasyonlarının yüksek belirsizlikli ve etik açıdan duyarlı doğasını analitik karar araçlarıyla yönetmeye odaklanır. Hasta akışı, hekim iş gücü, yatak tahsisi ve tıbbi malzeme bütçesi gibi kararlar birbirinden bağımsız optimizasyon problemleri değildir; bir birimde kapasite daraltıldığında maliyet düşer gibi görünse de acil serviste kuyruklar, ertelemeler ve klinik risk artar.

Bu düzeyde tasarım doğrulama çerçevesi, finansal sürdürülebilirlik ile klinik erişilebilirlik arasındaki ödünleşimleri açıkça sayısallaştırır. Kuyruk kuramı, simülasyon ve kapasite stres testleri sayesinde öğrenci yalnızca geçmiş mali tabloları yorumlayan değil, randevu çizelgeleme ve kaynak planlaması için doğrulanabilir sistem mimarisi kuran bir sağlık yöneticisi perspektifi kazanır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Akut ve Yoğun Klinik Bakım** | Kritik hasta izlemi, erken uyarı skorları ve hızlı müdahale | Simülasyonlu acil olgu portföyü |
| **Kronik Hastalık ve Rehabilitasyon** | Uzun dönem yönetim, uyum izlemi ve fonksiyonel iyileşme | Çok disiplinli bakım protokolü |
| **Koruyucu ve Toplum Sağlığı** | Tarama programları, sağlık okuryazarlığı ve epidemiyoloji | Toplum müdahale planı |
| **Klinik Kalite ve Sağlık Bilişimi** | Hasta güvenliği göstergeleri, elektronik kayıt ve karar destek | Kalite iyileştirme denetimi |

<!-- uaos:gorsel -->
![Electronic health record](../../../assets/lessons/electronic_health_record.webp)

> **🔎 Kavram Odağı · Electronic health record** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Electronic_health_record)
>
> *Görsel: Wikimedia Commons · GPL · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Electronic_medical_record.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Sağlık Yönetimi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Poliklinik Randevu Akışında M/M/1 Kuyruk Modeli ve Kapasite Ödünleşimi

Bir eğitim hastanesinin polikliniğine ortalama $\lambda = 18$ hasta/saat geliş hızı gözlemleniyor ve mevcut tek hatlı hizmet kapasitesi $\mu_1 = 20$ hasta/saat düzeyindedir. Yönetim, ek hemşire ve kayıt desteğiyle kapasiteyi $\mu_2 = 24$ hasta/saat seviyesine yükseltmenin bekleme süresine etkisini inceliyor (kararlı durum M/M/1 varsayımı).

1. Mevcut durum ($\mu_1 = 20$): doluluk $\rho_1 = \lambda/\mu_1 = 18/20 = 0{,}90$.

$$L_{q,1} = \frac{\rho_1^2}{1-\rho_1} = \frac{0{,}81}{0{,}10} = 8{,}10\ \text{hasta},\quad W_{q,1} = \frac{L_{q,1}}{\lambda} = \frac{8{,}10}{18} = 0{,}45\ \mathrm{sa} = 27{,}0\ \mathrm{dk}$$

2. Kapasite artışı sonrası ($\mu_2 = 24$): doluluk $\rho_2 = 18/24 = 0{,}75$.

$$L_{q,2} = \frac{0{,}75^2}{1-0{,}75} = \frac{0{,}5625}{0{,}25} = 2{,}25\ \text{hasta},\quad W_{q,2} = \frac{2{,}25}{18} = 0{,}125\ \mathrm{sa} = 7{,}5\ \mathrm{dk}$$

Kapasite yalnızca $\%20$ artırılmış olmasına karşın ortalama kuyruk bekleme süresi $27{,}0\ \mathrm{dk}$'dan $7{,}5\ \mathrm{dk}$'ya düşerek $\%72{,}2$ oranında azalmıştır. Bu doğrusal olmayan davranış, yüksek dolulukta ($\rho \ge 0{,}85$) çalışmanın maliyet tasarrufundan çok tıkanıklık ve hasta memnuniyetsizliği ürettiğini gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **%100 Doluluk Verimlidir Sanısı:** Hizmet sistemlerinde doluluk %100'e yaklaştıkça rastgele geliş dalgalanmaları nedeniyle bekleme süresi teorik olarak sonsuza gider.
2. **Ortalamalara Bakarak Planlama:** Yalnızca günlük ortalama hasta sayısını eşitlemek, sabah yoğun saatlerindeki kuyruk patlamalarını gizler.
3. **Kapasite-Bekleme Doğrusaldır:** Hizmet hızını %20 artırmanın beklemeyi de %20 azaltacağı sanılır; oysa $(1-\rho)$ paydası nedeniyle düşüş çok daha büyüktür.

---

## 6. Öz Değerlendirme Soruları

1. Geliş hızı değişmeden kapasite $\mu = 19$ hasta/saate gerilerse ortalama bekleme süresi ($W_q$) kaç dakika olur?
   *İpucu: $\rho = 18/19 \approx 0{,}9474$, $L_q = \rho^2/(1-\rho) \approx 17{,}05$ hasta ve $W_q \approx 56{,}8\ \mathrm{dk}$'ya fırlar.*
2. Poliklinikte randevulu gelişler rastgele gelişlere göre neden daha düşük $W_q$ üretir?
   *İpucu: Gelişler arası süre varyansının düşmesi (Poisson yerine düzenli aralık) kuyruk oluşumunu belirgin biçimde azaltır.*
3. Maliyet-etkinlik raporunda kapasite yatırımının geri dönüşü yalnız bütçe kalemiyle mi ölçülmelidir?
   *İpucu: Hayır; ertelenen muayeneler, acil servis taşması ve klinik komplikasyon maliyetleri de dahil edilmelidir.*

---

## 7. Önerilen İleri Araç Yığını

- **Literatür & Kanıt:** `PubMed`, `Cochrane Library`, `GRADEpro`, `Zotero`
- **Veri & Biyoistatistik:** `R (epiR, survival)`, `Jamovi`, `SPSS`, `REDCap`
- **Klinik Referans & Eğitim:** `WHO ICD-11`, `UpToDate`, `Anki`, `3D Organon/BioDigital`
