[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Lojistik: Araştırma Metodolojisi ve Bitirme Projesi
### *Lojistik · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Lojistik** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Lojistik alanında araştırma metodolojisi ve bitirme projesi, gerçek saha verisini sistematik ölçüm, matematiksel modelleme ve operasyonel fizibiliteyle buluşturmayı gerektirir. Depo yerleşimi, stok yenileme, araç rotalama veya tedarikçi performansı gibi konularda geliştirilen bir öneri; ancak geçmiş tüketim verisi, sipariş maliyetleri ve servis düzeyi hedefleri açıkça tanımlanıp mevcut durumla (baseline) karşılaştırıldığında bilimsel değer kazanır.

Bu aşamada metodolojik disiplin üç temele dayanır: (1) ölçüm birimlerinin ve veri toplama döneminin tutarlı olması, (2) model varsayımlarının (sabit talep, sıfır temin gecikmesi gibi) açıkça belgelenmesi ve (3) elde edilen optimum sonucun duyarlılık analiziyle (sensitivity analysis) saha belirsizliklerine karşı test edilmesi. Böylece ön lisans bitirme çalışması soyut bir literatür özeti olmaktan çıkar ve işletmenin hemen uygulayabileceği denetlenebilir bir karar destek raporuna dönüşür.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Bölgesel Dağıtım Deposu İçin EOQ Optimizasyonu ve Maliyet Karşılaştırması

Bir dağıtım deposunda yıllık talebi $D = 12\,000\text{ koli/yıl}$ olan standart bir sarf malzemesi için her siparişin idari ve kabul maliyeti $S = 400\text{ TL}$, bir kolinin yıllık elde tutma (sermaye, alan, sigorta, hasar) maliyeti $H = 24\text{ TL/koli}\cdot\text{yıl}$ olarak ölçülmüştür. Depo yöneticisi alışkanlıkla her seferde $Q_{\text{mev}} = 1000\text{ koli}$ sipariş vermektedir.

1. **Ekonomik Sipariş Miktarı (EOQ):**
$$Q^* = \sqrt{\frac{2DS}{H}} = \sqrt{\frac{2 \times 12\,000 \times 400}{24}} = \sqrt{400\,000} \approx 632\text{ koli}$$
Yıllık optimum sipariş sayısı $N^* = \frac{12\,000}{632.46} \approx 19\text{ sipariş/yıl}$ olur.

2. **Toplam yıllık envanter maliyeti karşılaştırması:**
- Mevcut politika ($Q = 1000$):
$$\text{TC}_{\text{mev}} = \frac{12\,000}{1000}(400) + \frac{1000}{2}(24) = 4800 + 12\,000 = 16\,800\text{ TL/yıl}$$
- Optimum politika ($Q^* \approx 632.46$):
$$\text{TC}^* = \sqrt{2DSH} = \sqrt{2 \times 12\,000 \times 400 \times 24} = 15\,178.93\text{ TL/yıl}$$

**Eleştirel Yorum:** Optimum noktada yıllık sipariş maliyeti ($7589\text{ TL}$) ile elde tutma maliyeti ($7589\text{ TL}$) birbirine eşittir. Sadece sipariş adedini 12'den 19'a ayarlamak yıllık $16\,800 - 15\,179 = 1621\text{ TL}$ tasarruf sağlamakta; palet tam katı (ör. 640 koli) seçilse bile maliyet eğrisi tabanında düzleştiğinden kayıp ihmal edilebilir düzeyde kalmaktadır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Toplam Maliyette Sipariş Adedini Azaltmanın Her Zaman Tasarruf Getirdiğini Sanmak:** Daha seyrek ve büyük siparişler sipariş maliyetini düşürse de ortalama stoğu ve elde tutma maliyetini doğrusal artırarak toplam maliyeti yukarı çeker.
2. **EOQ Formülünü Talep Dalgalanması Olan Ürünlere Güvenlik Stoğu Olmadan Uygulamak:** Klasik EOQ deterministik talep varsayar; belirsiz talep ve temin süresinde stoksuz kalma riskini önlemek için ayrıca güvenlik stoğu ($SS$) eklenmelidir.
3. **Araştırma Bulgularını Yalnızca Tek Bir Kalem Üzerinde Genelleştirmek:** ABC analizi yapmadan yüksek maliyetli A grubu kalemlerle düşük değerli C grubu kalemlere aynı sıkı yenileme politikasını uygulamak iş yükünü gereksiz artırır.

---

## 7. Öz Değerlendirme Soruları

1. Elde tutma maliyeti $H$, depo kirası artışı nedeniyle 24 TL'den 48 TL'ye çıkarsa optimum sipariş miktarı $Q^*$ kaç koli olur?
   *İpucu: Karekök içinde payda iki katına çıktığında $Q^*$'nin $1/\sqrt{2}$ oranında küçüldüğünü kullanın.*
2. Sipariş miktarı tam palet uyumu için 632 yerine 640 koli seçilirse toplam yıllık maliyet ne kadar değişir?
   *İpucu: TC formülünde $Q = 640$ koyup $15\,179\text{ TL}$ ile aradaki farkın küçüklüğünü gözlemleyin.*
3. Bitirme projenizde EOQ modeli için gerekli $H$ parametresini muhasebe kayıtlarından hangi alt kalemleri toplayarak tahmin edersiniz?
   *İpucu: Sermaye maliyeti, depolama alanı kirası, sigorta, fire/eskime ve elleçleme giderlerini düşünün.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
