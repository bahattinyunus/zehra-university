[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Grafik Tasarımı: Araştırma Metodolojisi ve Bitirme Projesi
### *Grafik Tasarımı · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Grafik Tasarımı** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Grafik tasarımında araştırma metodolojisi ve bitirme projesi, görsel üretimi salt kişisel estetik beğeni olmaktan çıkarıp algı psikolojisi, tipografik okunabilirlik, erişilebilirlik ve baskı tekniği standartlarıyla temellendirir. Dijital arayüz ve basılı yayın projelerinde iki temel teknik doğruluk sütunu vardır: ekran tasarımlarında WCAG 2.1 renk kontrast oranı uyumluluğu ve ofset/dijital baskıda fiziksel boyut ile piksel çözünürlüğü ($300\text{ DPI}$) eşleşmesi.

Kurumsal kimlik, ambalaj veya bilgilendirme tasarımı (infografik) bitirme çalışmalarında öğrenci, renk ve tipografi kararlarını yalnızca "güzel görünüyor" diyerek değil; bağıl parlaklık oranları, gerçek baskı piksel boyutları ve kullanıcı göz tarama testleriyle savunmak zorundadır. Bu yaklaşım tasarım portfolyosunu hem ajans hem de endüstriyel üretim süreçlerinde güvenilir kılar.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kurumsal Yayın Projesinde WCAG 2.1 Kontrast Oranı ve A3 Baskı Çözünürlük Hesabı

Bir kültür dergisi ve dijital portal bitirme projesinde gövde metni rengi olarak koyu antrasit `#1A1A1A` ($\text{R}=\text{G}=\text{B}=26$), zemin rengi olarak açık kırık beyaz `#F5F5F5` ($\text{R}=\text{G}=\text{B}=245$) seçilmiştir. Ayrıca kapak görseli A3 boyutunda ($29.7\text{ cm} \times 42.0\text{ cm}$) $300\text{ DPI}$ ($1\text{ inç} = 2.54\text{ cm}$) baskıya hazırlanacaktır.

1. **WCAG 2.1 bağıl parlaklık ($L$) ve kontrast oranı:**
Lineer sRGB dönüşümüyle (`s = c/255`):
- `#1A1A1A` ($s = 0.102$): $L_1 \approx \left(\frac{0.102 + 0.055}{1.055}\right)^{2.4} \approx 0.0103$
- `#F5F5F5` ($s = 0.961$): $L_2 \approx \left(\frac{0.961 + 0.055}{1.055}\right)^{2.4} \approx 0.9131$
$$\text{CR} = \frac{L_2 + 0.05}{L_1 + 0.05} = \frac{0.9631}{0.0603} \approx 15.96 : 1$$

2. **A3 kapak görseli minimum piksel boyutu ($300\text{ DPI}$):**
$$\text{Genişlik} = \frac{29.7}{2.54} \times 300 \approx 3508\text{ px}, \qquad \text{Yükseklik} = \frac{42.0}{2.54} \times 300 \approx 4961\text{ px}$$

**Eleştirel Yorum:** $15.96 : 1$ kontrast oranı WCAG AA ($4.5 : 1$) ve AAA ($7.0 : 1$) standartlarını fazlasıyla karşılayarak uzun okumalarda göz yorgunluğunu azaltır. Baskı dosyasına ayrıca her kenardan $3\text{ mm}$ taşma payı (bleed) ve CMYK renk profili kontrolü eklenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Ekran İçin 72 DPI İndirilmiş Bir Görseli Yazılımda 300 DPI'ya Çıkarmanın Kaliteyi Artıracağını Sanmak:** Mevcut pikseli olmayan görseli büyütmek (upsampling) yalnızca bulanıklık ve yapay keskinleştirme yaratır; yüksek çözünürlük en baştan sağlanmalıdır.
2. **Sadece Renk Tonu Farkının (Örn. Kırmızı Üzerine Yeşil) Yeterli Kontrast Verdiğini Varsaymak:** Okunabilirliği belirleyen asıl faktör renk tonu değil *parlaklık* kontrastıdır; ayrıca renk körü kullanıcılar için bilgi yalnızca renkle kodlanmamalıdır.
3. **RGB Dosyasını Dönüştürmeden Matbaaya Göndermenin Aynı Canlı Renkleri Basacağını Düşünmek:** Işık yayarak renk üreten RGB uzayının gamutu kâğıtta mürekkeple oluşan CMYK uzayından geniştir; parlak neon tonlar baskıda matlaşır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı kapak görseli A4 ($21.0 \times 29.7$ cm) boyutunda 300 DPI basılacaksa yaklaşık piksel boyutları ne olur?
   *İpucu: 21.0 ve 29.7 değerlerini 2.54'e bölüp 300 ile çarpın (2480 × 3508 px civarı).*
2. Saf siyah `#000000` yerine `#1A1A1A` ve `#FFFFFF` yerine `#F5F5F5` kullanmanın ekran okuma ergonomisine katkısı nedir?
   *İpucu: Aşırı parlama ve halasyon etkisini azaltırken yüksek kontrast oranını koruma dengesini açıklayın.*
3. Baskı öncesi hazırlıkta 'bleed' (taşma payı) eklenmediğinde giyotin kesim sonrasında hangi görsel hata ortaya çıkar?
   *İpucu: Küçük mekanik kaymalarda sayfa kenarlarında istenmeyen ince beyaz şeritlerin görünmesi sorununu belirtin.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
