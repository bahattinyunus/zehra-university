[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Nükleer Tıp Teknikleri: İleri Uzmanlık ve Proje Tasarımı
### *Nükleer Tıp Teknikleri · Kademe 03 Ders ve Uygulama Modülü*

> *“Sağlıkta mükemmeliyet, her ölçümün, her kaydın ve her sterilizasyon adımının kusursuz tekrarındadır.” — **Florence Nightingale***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Nükleer Tıp Teknikleri** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Nükleer Tıp Teknikleri, radyoaktif izotopların (radyofarmasötiklerin) fizyolojik yolaklarda birikimini gama kamera, SPECT ve PET sistemleriyle görüntüleyerek hastalığın anatomisinden önce metabolik işlevini görünür kılar. Teknesyum-99m ($\text{Tc-99m}$), $140\,\text{keV}$ gama fotonu ve $T_p = 6{,}01\,\text{saat}$ fiziksel yarılanma ömrüyle görüntü kalitesini ve hasta dozunu en iyi dengeleyen klinik radyonükliddir.

Kademe 03 ileri uzmanlık ve proje tasarımı, doz hazırlama odasındaki zamanlamayı yalnızca fiziksel bozunmaya değil; ajanın vücuttan böbrek veya karaciğer yoluyla atıldığı biyolojik yarılanma ömrüne ($T_b$) de bağlar. Etkin yarılanma ömrü ($T_e$) ve soğuk kit aktivite kaybı hesaplanmadan yapılan geç enjeksiyonlar, düşük sayım istatistiği yüzünden tekrar çekim ve gereksiz hasta radyasyonuna yol açar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Cihaz & Kalite Uzmanlığı** | Kalibrasyon, günlük IQC ve bakım koordinasyonu | Cihaz kalite kontrol dosyası |
| **Klinik Süreç & Hasta Akışı** | Randevu, hazırlık, triyaj ve çoklu birim koordinasyonu | Süreç iyileştirme kontrol listesi |
| **Enfeksiyon & İş Güvenliği** | Sterilizasyon denetimi, KKD ve radyasyon/biyolojik emniyet | Biyogüvenlik denetim raporu |
| **DGS & Lisans Geçiş Hazırlığı** | İlgili lisans programına dikey geçiş akademik temeli | DGS çalışma ve ders planı |

<!-- uaos:gorsel -->
![PET–CT](../../../assets/lessons/pet_ct.webp)

> **🔎 Kavram Odağı · PET–CT** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/PET%E2%80%93CT)
>
> *Görsel: Mco44 · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Viewer_medecine_nucleaire_keosys.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Nükleer Tıp Teknikleri** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tc-99m Etkin Yarılanma Ömrü ve Doz Kalibrasyon Bozunma Hesabı

Bir kemik sintigrafisi protokolünde fiziksel yarılanma ömrü $T_p = 6{,}01\,\text{saat}$ olan $\text{Tc-99m}$ işaretli ajanın hastadan biyolojik atılım yarılanma ömrü $T_b = 12{,}0\,\text{saat}$ olarak verilmektedir. Sabah $08{:}00$'de çekilen enjektörün aktivitesi $A_0 = 800\,\text{MBq}$'dur; ancak hasta geciktiği için enjeksiyon $11{:}00$'de ($\Delta t = 3{,}0\,\text{saat}$ sonra) yapılmıştır.

1. **Etkin yarılanma ömrü ($T_e$):**
$$\frac{1}{T_e} = \frac{1}{T_p} + \frac{1}{T_b} \implies T_e = \frac{T_p \cdot T_b}{T_p + T_b} = \frac{6{,}01 \times 12{,}0}{6{,}01 + 12{,}0} = \frac{72{,}12}{18{,}01} \approx 4{,}004\,\text{saat}$$
2. **Enjeksiyon anında kalan aktivite ($A(3)$):**
$$A(3) = A_0 \left(\frac{1}{2}\right)^{\Delta t / T_p} = 800 \times (0{,}5)^{3{,}0 / 6{,}01} \approx 800 \times 0{,}7075 \approx 566{,}0\,\text{MBq}$$
3. **Klinik yorum:** $3$ saatlik bekleme aktiviteyi yaklaşık $\%29{,}25$ düşürmüştür. Hastaya yeterli tanısal sayım ulaşmıyorsa çekim süresi uzatılmalıdır. Ayrıca $T_e \approx 4{,}0\,\text{saat}$, her zaman hem $T_p$'den hem de $T_b$'den küçüktür; bu da toplam radyasyon yükünü sınırlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Etkin Yarılanma Ömrü Fiziksel ve Biyolojik Ömürlerin Ortalamasıdır:** Paralel bozunma süreçleri toplam hızı artırdığından $T_e$ ters toplam kuralıyla bulunur ve her zaman ikisinden de kısadır.
2. **Geciken Doz İçin Enjektörün Sabahki Değeri Kaydedilir:** Hasta dozimetrisi ve görüntüleme sayımı için enjeksiyon saatindeki bozunmuş aktivite mutlaka yeniden hesaplanmalıdır.
3. **PET/CT ve SPECT Aynı Radyofarmasötik Mekanizmasını Kullanır:** SPECT tek gama fotonu ($\text{Tc-99m}$) ölçerken PET pozitron annihilasyonundan doğan eşzamanlı iki $511\,\text{keV}$ fotonunu algılar.

---

## 6. Öz Değerlendirme Soruları

1. Eğer hasta idrarla atılımı hızlandırmak için bol su içerse ve $T_b$ 12 saatten 6 saate düşerse yeni $T_e$ kaç saat olur?
   *İpucu: $\frac{6{,}01 \times 6}{6{,}01 + 6}$ değerini hesaplayarak hidrasyonun hasta dozuna etkisini açıklayın.*
2. Enjeksiyon 6 saat gecikirse $800\,\text{MBq}$ başlangıç aktivitesinin yaklaşık kaç $\text{MBq}$'su kalır?
   *İpucu: $\Delta t \approx T_p$ olduğu için aktivitenin yarıya ineceğini doğrulayın.*
3. Neden hasta bekleme alanında kalın kurşun zırhlamanın yanında zaman ve mesafe kuralı tekniker dozu açısından birincil önlemdir?
   *İpucu: Yüksek enerjili gama fotonlarında mesafeyi ikiye katlamanın dozu dörtte bire düşürmesini ve pratik iş akışını karşılaştırın.*

---

## 7. Önerilen İleri Araç Yığını

- **Kayıt & Eğitim:** `Anki`, `WHO ICD-11 Tarayıcı`, `HBYS Eğitim Demoları`
- **Güvenlik & Kalite:** `SKS Kontrol Listeleri`, `Excel/Sheets (IQC grafikleri)`
- **Dokümantasyon:** `Google Docs/LibreOffice`, `Markdown`
