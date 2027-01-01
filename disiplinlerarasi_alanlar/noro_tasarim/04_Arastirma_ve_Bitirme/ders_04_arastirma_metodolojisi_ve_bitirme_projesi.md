[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Nöro-Tasarım: Araştırma Metodolojisi ve Bitirme Projesi
### *Nöro-Tasarım · Kademe 04 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Nöro-Tasarım** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Nöro-tasarım alanında araştırma metodolojisi ve bitirme projesi, EEG, göz izleme veya deri iletkenliği gibi fizyolojik ölçümleri deneysel tasarım ilkeleriyle birleştirerek yüksek tekrarlanabilirlikli kullanıcı araştırmaları üretmeyi hedefler. Nörofizyolojik sinyaller yüksek gürültü ve bireyler arası varyans içerdiğinden, kontrolsüz ortamlarda alınan birkaç deneme verisi yanıltıcı örüntüler ve aşırı uyum (false positive) üretebilir.

Bu nedenle bitirme çalışması öncesinde ön kayıt (pre-registration), artefakt eleme kriteri, deneme (trial) sayısı güç hesabı ve çoklu karşılaştırma düzeltmesi açıkça tanımlanmalıdır. Etik kurul onayı ve katılımcı nöro-veri mahremiyeti (nöro-etik), tasarım laboratuvarının bilimsel meşruiyetinin ayrılmaz koşuludur.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Sistematik Ablasyon Deneyleri** | Hipotezin hangi bileşenden kaynaklandığını izole etme. |
| **Kırmızı Takım (Red-Teaming)** | Adversarial senaryolarla başarısızlık modlarını keşfetme. |
| **Çoğaltma Çalışması (Replication)** | Önde gelen makalelerin bulgularını bağımsız kodla doğrulama. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Düşük veri ve enerjiyle yüksek genelleme başarımı sağlayan verimli mimariler**
2. **Karmaşık çoklu ajan sistemlerinde güvenilirlik ve hata birikiminin kontrolü**
3. **Sınır teknolojilerin küresel erişim, etik ve güvenlik dengesi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: EEG/ERP Deneyinde Sinyal-Gürültü Oranı (SNR) ve Deneme Sayısı Planı

Bir arayüz dikkat tepkisi (P300 ERP bileşeni) bitirme deneyinde tek bir uyaran denemesindeki sinyal-gürültü oranının $\mathrm{SNR}_1 = 0{,}25$ olduğu biliniyor. Güvenilir dalga formu ölçümü için ortalanmış sinyalde en az $\mathrm{SNR}_{\text{hedef}} = 2{,}0$ hedefleniyor ve göz kırpma/kas hareketi nedeniyle denemelerin $\%20$'sinin eleneceği öngörülüyor.

1. Ortalama alma yasası ($\mathrm{SNR}_N = \mathrm{SNR}_1 \sqrt{N}$):

$$\sqrt{N} = \frac{\mathrm{SNR}_{\text{hedef}}}{\mathrm{SNR}_1} = \frac{2{,}0}{0{,}25} = 8 \implies N_{\text{temiz}} = 8^2 = 64\ \text{temiz deneme}$$

2. $\%20$ artefakt kaybı düzeltmesiyle katılımcı başına uygulanması gereken toplam deneme sayısı:

$$N_{\text{toplam}} = \frac{64}{1 - 0{,}20} = \frac{64}{0{,}80} = 80\ \text{deneme}$$

Her deneme arası ortalama $3\ \mathrm{s}$ sürdüğünde tek koşul yaklaşık $4{,}0\ \mathrm{dk}$ alır. Deneyi gereksiz uzatmak yorgunluk ve alışma (habituation) üreteceğinden koşul sayısı dikkatle sınırlandırılmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tek Denemeyle Kesin Beyin Tepkisi Okunur:** Spontan beyin aktivitesi uyaran kaynaklı küçük ERP genliklerini bastırır; zaman kilitli ortalamaya ihtiyaç vardır.
2. **Gürültüyü Azaltmak İçin Denemeyi 2 Katına Çıkarmak SNR'yi 2 Katlar:** SNR yalnızca $\sqrt{N}$ ile büyür; 2 kat iyileşme için 4 kat temiz deneme gerekir.
3. **Beyinde Aktifleşme = Olumlu Beğeni:** Aynı kortikal bölgedeki artış dikkati, kaygıyı veya bilişsel çabayı gösterebilir (ters çıkarım hatası).

---

## 7. Öz Değerlendirme Soruları

1. Hedef $\mathrm{SNR}$ değerini $2{,}0$ yerine $3{,}0$'e çıkarmak gerekirse temiz deneme sayısı ($N_{\text{temiz}}$) kaça yükselir?
   *İpucu: $\sqrt{N} = 3{,}0 / 0{,}25 = 12$ olacağından $N_{\text{temiz}} = 144$ denemeye yükselir.*
2. Koşulların sunum sırasının tüm katılımcılarda aynı olması hangi deneysel yanlılığı doğurur?
   *İpucu: Öğrenme, yorgunluk ve sıra etkisi (order effect) doğurur; dengeleme (counterbalancing) uygulanmalıdır.*
3. EEG sinyalinde $50\ \mathrm{Hz}$ şebeke gürültüsü ile göz kırpma artefaktı hangi standart yöntemlerle ayrıştırılır?
   *İpucu: Çentik (notch) filtre ve bağımsız bileşen analizi (ICA) birlikte uygulanır.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
