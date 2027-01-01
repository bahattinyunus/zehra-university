[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Maden Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Maden Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Maden Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Madencilik sektöründe kaynak ve rezerv raporlaması, yüksek sermaye riski ve kamu güvenliği nedeniyle uluslararası kodlara sıkı biçimde bağlanmıştır. Avustralasya kaynaklı JORC, Kanada merkezli NI 43-101 ve Türkiye'de Ulusal Maden Kaynak ve Rezerv Raporlama Komisyonu (UMREK) standartları; şeffaflık, önemlilik ve yetkin kişi (Competent Person) sorumluluğu ilkeleri üzerine kuruludur.

Sadece jeolojik kaynak kestirimi finansal yatırım kararı için yeterli değildir; madencilik, metalürjik kazanım, çevresel izin, piyasa fiyatı ve sosyal lisans gibi değiştirici etkenler (modifying factors) uygulandığında kaynak rezerve dönüşür. Bu kurumsal çerçeve, abartılı tenör açıklamalarının önüne geçerek uluslararası finansman ve borsa denetimlerinde güvenilirlik sağlar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Teknik Resim / Tolerans** | **ISO 1101 / ASME Y14.5** | ISO / ASME | Geometrik boyutlandırma ve toleranslandırma standardı. |
| **Basınçlı Kaplar** | **ASME BPVC / PED 2014/68/EU** | ASME / AB | Basınçlı sistem tasarım, test ve belgelendirme. |
| **Kalite Yönetimi** | **ISO 9001 / IATF 16949** | ISO / IATF | Genel ve otomotiv üretim kalite standardı. |
| **Makine Emniyeti** | **ISO 12100 / 2006/42/EC** | ISO / AB | Risk değerlendirme ve güvenli makine tasarımı. |
| **Kaynaklı İmalat** | **ISO 3834 / EN 1090** | ISO / CEN | Metalik yapı ve kaynak kalite yeterlilikleri. |
| **Enerji / Termal** | **ASHRAE 90.1 / ISO 50001** | ASHRAE / ISO | Isıl sistem verimliliği ve enerji yönetimi. |

---

## 2. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Statik, Dinamik ve Mukavemet (%30):** Denge, gerilme analizi, yorulma ve burkulma.
2. **Termodinamik ve Isı Transferi (%25):** Çevrim analizi, ısı değiştiriciler ve verimlilik.
3. **Akışkanlar Mekaniği (%20):** Basınç kayıpları, pompa/türbin seçimi ve akış rejimleri.
4. **Tasarım, Malzeme ve İmalat (%25):** GD&T, makine elemanları, DfMA ve emniyet standartları.

---

## 3. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Parametrik 3B CAD Montajı:** Tam tanımlı teknik resimler ve tolerans yığın (stack-up) analizi.
- [ ] **FEA / CFD Doğrulama Raporu:** Ağ yakınsama çalışması ve güvenlik katsayısı özeti.
- [ ] **Termal / Akış Hesap Notları:** Tekrarlanabilir Python/MATLAB boyutlandırma defteri.
- [ ] **Üretim Planı & Malzeme Dosyası:** Maliyet, işlenebilirlik ve çevresel etki karşılaştırması.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Altın Madeninde UMREK/JORC Değiştirici Etkenleri ile Başabaş Tenör Hesabı

Bir açık ocak altın projesinde uzun dönem altın fiyatı $P = 2400\text{ USD/ons}$ ($1\text{ ons} = 31{,}1035\text{ g} \implies 77{,}16\text{ USD/g}$) olarak varsayılmıştır. Madencilik ve zenginleştirme toplam işletme maliyeti $C = 38{,}0\text{ USD/t}$, rafinasyon ve satış gideri $R = 1{,}50\text{ USD/g}$ ve metalürjik kazanım oranı $r = 0{,}88$ olsun. İşletme giderini tam karşılayan başabaş (cut-off) tenör:

$$g_c = \frac{C}{(P - R) \cdot r} = \frac{38{,}0}{(77{,}16 - 1{,}50) \times 0{,}88} = \frac{38{,}0}{66{,}58} \approx 0{,}571\text{ g/t}$$

Kazı sırasında $\%10$ atık kaya seyreltmesi (dilution) beklendiğinde ocakta seçilmesi gereken eşdeğer yerinde (in-situ) tenör:

$$g_{\text{in-situ}} = \frac{0{,}571}{1 - 0{,}10} \approx 0{,}634\text{ g/t}$$

Emtia fiyatının $\%15$ gerilemesi halinde başabaş tenör yükseleceğinden, yetkin kişi raporunda tek bir rezerv rakamı yerine fiyat ve kazanım duyarlılık tablosu yer almalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Mümkün (Inferred) kaynağı doğrudan ekonomik rezerve eklemek:** Uluslararası kodlara göre mümkün kaynakta jeolojik süreklilik güveni düşüktür; fizibilite çalışmasında doğrudan kanıtlanmış/muhtemel rezerve dönüştürülemez.
2. **Başabaş tenörü yalnızca maden ocağındaki laboratuvar analiz fiyatına göre belirlemek:** Metalürjik kazanım kaybı, seyreltme, rafinasyon gideri ve kapatma maliyeti dışlanırsa kârlı sanılan bloklar gerçekte zarar üretir.
3. **İSG ve şev stabilitesini sadece üretim aşaması konusu sanmak:** Jeoteknik güvenli şev açısı atık-cevher oranını (stripping ratio) doğrudan değiştirdiğinden rezerv sınıflandırmasının asli girdisidir.

---

## 6. Öz Değerlendirme Soruları

1. Altın fiyatı %15 düşerek $2040\text{ USD/ons}$ seviyesine inerse başabaş tenör yaklaşık hangi değere çıkar?
   *İpucu: Yeni gram fiyatı ($2040/31{,}1035 \approx 65{,}59\text{ USD/g}$) ile paydadaki $(P - R)r$ terimini yeniden hesaplayarak cevher tonajı riskini yorumlayın.*
2. Bir UMREK raporunda 'yetkin kişi' unvanı hangi mesleki yükümlülükleri beraberinde getirir?
   *İpucu: İlgili cevher tipinde asgari deneyim, mesleki etik kodlara bağlılık, çıkar çatışması beyanı ve raporun içeriğine yönelik kişisel yasal sorumluluk gerektirir.*
3. QA/QC kapsamında sondaj numunelerinin arasına kör (blank) ve standart referans (CRM) eklenmesinin amacı nedir?
   *İpucu: Kör numuneler laboratuvar bulaşmasını (kontaminasyon), CRM numuneleri ise analiz doğruluğunu ve sistematik sapmayı denetler.*

---

## 7. Maden Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
