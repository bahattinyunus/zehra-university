[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Laboratuvar Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Laboratuvar Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Laboratuvar Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Laboratuvar teknolojisinde araştırma metodolojisi ve bitirme projesi, analitik ölçümün yalnızca bir sayı üretmekten ibaret olmadığını; doğruluğun (accuracy), kesinliğin (precision), geri kazanım oranının (spike recovery) ve kalibrasyon eğrisi doğrusallığının ($R^2$) sistematik olarak kanıtlanması gerektiğini öğretir. Spektrofotometri, titrasyon veya kromatografi çalışmalarında kör (blank) düzeltmesi yapılmadan ve kalite kontrol standardı ölçülmeden raporlanan değerler bilimsel olarak geçersizdir.

Özellikle matris etkisi (matrix effect) barındıran su, gıda veya toprak numunelerinde, bilinen miktarda analitin örneğe eklenip geri ölçülmesi (spike recovery) en güçlü doğrulama yöntemidir. Çevre ve gıda laboratuvar standartlarında kabul edilen geri kazanım aralığı genellikle $\%85$–$\%115$ (hassas yöntemlerde $\%90$–$\%110$) bandındadır.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Arıza Modu ve Etkileri (FMEA)** | Sık yaşanan arızaların şiddet, olasılık ve tespit puanlaması. |
| **Ölçüm Sistem Analizi** | Tekrarlanabilir ölçüm ve kumpas/cihaz doğrulama. |
| **Verim ve Duruş Analizi** | MTBF/MTTR metrikleriyle bakım etkinliği hesabı. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Eski ekipmanlara düşük maliyetli IoT sensörleriyle kestirimci bakım eklenmesi**
2. **Enerji verimliliğini artıracak sürücü ve yalıtım iyileştirmeleri**
3. **Güvenlik kritik tesislerde dijital ikiz destekli personel eğitimi**

---

## 3. 14 Haftalık Bitirme Projesi Takvimi

| Faz | Hafta | Ana Kilometre Taşı | Teslimat |
| :--- | :---: | :--- | :--- |
| **I. Keşif & Soru** | 1–3 | Literatür taraması, araştırma boşluğu ve hipotez tanımı | Öneri formu (Proposal) |
| **II. Tasarım & Etik** | 4–5 | Veri/örneklem/araç seçimi ve etik/güvenlik onayı | Yöntem bölümü taslağı |
| **III. Uygulama** | 6–10 | Deney, saha, simülasyon, analiz veya vaka yürütme | Ara rapor ve ham bulgular |
| **IV. Doğrulama** | 11–12 | Hata/duyarlılık analizi, sınırlılıklar ve karşılaştırma | Bulgular & tartışma bölümü |
| **V. Yazım & Savunma** | 13–14 | Redaksiyon, kaynakça denetimi ve jüri sunumu | Nihai tez/rapor & savunma |

---

## 4. Kalite, Tekrarlanabilirlik ve Savunma Kontrol Listesi

- [ ] **Açık Araştırma Sorusu:** Ölçülebilir, daraltılmış ve literatürdeki bir boşluğa bağlanmış soru.
- [ ] **Kanıt ve Veri Bütünlüğü:** Ham veriler, kaynaklar veya hesap adımları bağımsız doğrulamaya hazır.
- [ ] **Sınırlılıkların Bildirimi:** Çalışmanın geçerli olduğu sınırlar ve olası yanlılıklar şeffafça tartışıldı.
- [ ] **Etik ve Atıf Uyumu:** İntihal taraması, gizlilik/KVKK kontrolü ve tutarlı kaynakça biçimi tamamlandı.
- [ ] **Temiz Sunum:** 10–15 dakikalık akıcı savunma sunumu ve olası jüri sorularına yedek ekler hazır.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Spektrofotometrik Analizde Kalibrasyon Eğrisi ve Spike Geri Kazanım Doğrulaması

Atıksu numunesinde kolorimetrik spektrofotometriyle demir ($\text{Fe}$) tayini için hazırlanan 5 noktalı kalibrasyon doğrusunun denklemi $A = 0.082\,C + 0.015$ ($R^2 = 0.9992$, $C$: mg/L) olarak elde edilmiştir. Seyreltilmemiş su numunesinin kör düzeltmesiz absorbansı $A_{\text{num}} = 0.425$ okunmuştur. Yöntemin matris etkisini sınamak için aynı numuneye $C_{\text{spike}} = 5.00\text{ mg/L}$ standart demir eklenmiş ve yeni absorbans $A_{\text{sp}} = 0.827$ ölçülmüştür.

1. **Numune derişimi ($C_{\text{num}}$):**
$$C_{\text{num}} = \frac{0.425 - 0.015}{0.082} = \frac{0.410}{0.082} = 5.00\text{ mg/L}$$

2. **Eklenmiş (spiked) numune derişimi ve geri kazanım yüzdesi:**
$$C_{\text{sp}} = \frac{0.827 - 0.015}{0.082} = \frac{0.812}{0.082} \approx 9.90\text{ mg/L}$$
$$\%\text{Geri Kazanım} = \frac{C_{\text{sp}} - C_{\text{num}}}{C_{\text{spike}}} \times 100 = \frac{9.90 - 5.00}{5.00} \times 100 = \%98.0$$

**Eleştirel Yorum:** $\%98.0$ geri kazanım değeri mükemmel doğruluk sergileyerek bu atıksu matrisinde önemli bir girişim (interference) olmadığını gösterir. Yine de raporlama öncesinde numune derişiminin kalibrasyon çalışma aralığının içinde kaldığı ve ardışık tekrar ölçümlerinde bağıl standart sapmanın ($\%\text{RSD}$) düşük olduğu doğrulanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kalibrasyon Eğrisindeki $R^2 > 0.99$ Değerini Tek Başına Doğruluk Kanıtı Saymak:** Yüksek $R^2$ yalnızca noktaların bir doğru etrafında dizildiğini gösterir; sistematik seyreltme hatası veya matris girişimi varsa sonuç tamamen yanlış olabilir.
2. **Ölçülen Absorbans Kalibrasyon Aralığının Üstündeyse Doğruyu Uzatarak (Ekstrapolasyon) Okumak:** Yüksek derişimde Beer-Lambert yasasından sapma (doğrusallık kaybı) oluşur; numune mutlaka uygun oranda seyreltilip aralık içinde yeniden ölçülmelidir.
3. **Kesinlik (Tekrarlanabilirlik) İle Doğruluğu (Gerçek Değere Yakınlık) Aynı Kavram Sanmak:** Ayarı bozuk bir cihaz art arda aynı yanlış değeri vererek yüksek kesinlik ama çok düşük doğruluk üretebilir.

---

## 7. Öz Değerlendirme Soruları

1. Spiked numunede absorbans 0.827 yerine 0.720 ölçülseydi geri kazanım yüzdesi kabul edilebilir %85–115 aralığında kalır mıydı?
   *İpucu: $(0.720 - 0.015)/0.082$ derişimini bulup $(C_{sp} - 5.00)/5.00 \times 100$ oranını hesaplayın.*
2. Kalibrasyon denklemindeki +0.015 kesişim (intercept) değeri sıfırdan neden farklı çıkabilir?
   *İpucu: Reaktif körü soğurması, küvet kirlenmesi veya optik arka plan sapması nedenlerini açıklayın.*
3. Spektrofotometre küvetinin mat yerine şeffaf yüzeylerinden tutulup parmak izi bırakılması ölçüm değerini nasıl saptırır?
   *İpucu: Işık saçılımı ve ek soğurmanın absorbansı yapay olarak yükselterek derişimi fazla tahmin ettirmesini belirtin.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
