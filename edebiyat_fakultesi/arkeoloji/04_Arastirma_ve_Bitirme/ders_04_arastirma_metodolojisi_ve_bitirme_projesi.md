[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Arkeoloji: Araştırma Metodolojisi ve Bitirme Projesi
### *Arkeoloji · Kademe 04 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Arkeoloji** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Arkeoloji alanında araştırma metodolojisi ve bitirme projesi, maddi kültür kalıntılarının yalnızca tipolojik betimlemesinden çıkıp tabakalanma (stratigrafi), kontekst bütünlüğü ve arkeometrik tarihleme yöntemleriyle bilimsel kanıt üretmeye dayanır. Kazıda kontekstini (buluntu katmanı ve eşlik eden eser ilişkisi) kaybeden bir obje, müze estetiği taşısa bile bilimsel veri değerinin büyük kısmını yitirir.

Mutlak tarihleme yöntemleri arasında radyokarbon ($^{14}\text{C}$) yöntemi, organik buluntuların (kömürleşmiş tohum, ahşap, kemik) tarihlendirilmesinde temel araçtır. Bitirme tezi aşamasında araştırmacı, yalnızca ham radyokarbon yaşını ($BP$) hesaplamakla kalmamalı; atmosferik $^{14}\text{C}$ dalgalanmalarını düzelten kalibrasyon eğrilerinin (IntCal), eski ahşap etkisinin (old-wood effect) ve kontaminasyon riskinin sonuçları yüzlerce yıl kaydırabileceğini eleştirel biçimde değerlendirmelidir.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Tematik ve Söylem Analizi** | Metin/mülakat kayıtlarının sistematik kodlanması. |
| **Arşiv ve Belge İncelemesi** | Birincil metinlerin paleografik/tarihsel eleştirisi. |
| **İlişkisel ve Deneysel Analiz** | SPSS/R/Jamovi ile korelasyon, regresyon ve faktör analizi. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Dijital platformların toplumsal bellek, kimlik ve ruh sağlığı üzerindeki etkileri**
2. **Büyük ölçekli arşivlerin yapay zeka ve doğal dil işlemeyle etik sayısallaştırılması**
3. **Hızlı kentleşme ve iklim krizinde kültürel mirasın korunması**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tunç Çağı Yerleşimi Kömür Örneğinde Radyokarbon ($^{14}\text{C}$) Yaş Hesabı

Bir höyük kazısının taban tabakasından alınan kömürleşmiş tahıl örneğinin laboratuvar ölçümünde, modern standart örneğe kıyasla kalan $^{14}\text{C}$ oranı $N(t)/N_0 = 0.62$ ($\%62$) olarak bulunmuştur. $^{14}\text{C}$ izotopunun gerçek fiziksel yarı ömrü $t_{1/2} = 5730\text{ yıl}$ (Cambridge yarı ömrü) kabul edilsin.

1. **Üstel radyoaktif bozunma yasası:**
$$\frac{N(t)}{N_0} = e^{-\lambda t} = 2^{-t / t_{1/2}}$$
Her iki tarafın doğal logaritması alınarak yaş $t$ çekilir:
$$t = -t_{1/2} \cdot \frac{\ln(N(t)/N_0)}{\ln(2)}$$

2. **Sayısal hesaplama:**
$$t = -5730 \times \frac{\ln(0.62)}{\ln(2)} = -5730 \times \frac{-0.4780}{0.6931} \approx 3952\text{ yıl}$$

**Eleştirel Yorum:** Kısa ömürlü bir tahıl örneği olması nedeniyle "eski ahşap etkisi" dışlanmıştır ve yaklaşık $3952$ yıl önceye işaret eden bu sonuç Erken/Orta Tunç Çağı geçişiyle uyumludur. Bununla birlikte laboratuvarların geleneksel olarak $5568$ yıllık Libby yarı ömrüyle ham $BP$ raporladığı unutulmamalı; takvim yılı ($\text{MÖ/MS}$) elde etmek için mutlaka IntCal kalibrasyonu ve laboratuvar hata payı ($\pm \sigma$) kullanılmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Ham Radyokarbon (BP) Yaşını Doğrudan Takvim Yılından Çıkararak MÖ Tarihi Bulmak:** Geçmişteki atmosferik $^{14}\text{C}$ üretimi sabit olmadığından ham BP yaşı gerçek takvim yılıyla birebir örtüşmez; mutlaka kalibrasyon (cal BC/AD) yapılmalıdır.
2. **Yangın Tabakasındaki Kalın Bir Ahşap Kirişin Tarihinin Yapının Yıkım Yılını Verdiğini Sanmak:** Kirişin iç halkaları ağaç kesilmeden yüzlerce yıl önce ölmüş olabilir (old-wood effect); tahıl tanesi veya ince dal gibi kısa ömürlü örnekler çok daha güvenilirdir.
3. **Arkeolojik Katmandaki En Eski Sikke veya Seramiğin Tabakanın Kesin Tarihini Belirlediğini Düşünmek:** Bir tabakanın tarihini daima içindeki en *yeni* güvenilir buluntu (terminus post quem) sınırlar; eski eserler sonraki tabakalara karışabilir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı kömür örneğinde Libby'nin 5568 yıllık yarı ömrü kullanılsaydı hesaplanan ham yaş yaklaşık kaç yıl çıkardı?
   *İpucu: $3952 \times (5568 / 5730)$ oranıyla aradaki yaklaşık 112 yıllık farkı bulun.*
2. Kalan $^{14}\text{C}$ oranı %25 ölçülmüş olsaydı logaritma yapmadan örneğin kaç yıllık olduğunu nasıl söylersiniz?
   *İpucu: %25'in $(1/2)^2$ yani tam iki yarı ömür ($2 \times 5730$) olduğunu doğrudan kullanın.*
3. 50 000 yıldan daha eski Paleolitik tabakalarda radyokarbon yöntemi neden güvenilirliğini yitirir?
   *İpucu: 8–9 yarı ömür sonrasında kalan izotop miktarının ölçüm cihazı arka plan gürültüsünün altına düşmesi üzerinden yanıtlayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **J. W. Creswell & J. D. Creswell** — *Research Design*: Nitel, nicel ve karma araştırma metodolojisi.
- **İbn-i Haldun** — *Mukaddime*: Tarih, toplum ve medeniyet analizinin klasiği.
- **E. H. Carr** — *What Is History?*: Tarih yazımı ve kaynak eleştirisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
