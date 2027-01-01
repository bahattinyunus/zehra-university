[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Harita ve Kadastro: Araştırma Metodolojisi ve Bitirme Projesi
### *Harita ve Kadastro · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Harita ve Kadastro** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Harita ve kadastro alanında araştırma metodolojisi ve bitirme projesi, yeryüzü ölçümlerinin fiziksel hata kaynaklarını (sistematik, rastgele ve kaba hatalar) jeodezik dengeleme kuramıyla yönetme disiplinine dayanır. GNSS, total station veya insansız hava aracı (İHA) fotogrametrisiyle üretilen koordinat ve model verileri, kontrol noktaları ve yasal kapanma toleranslarıyla doğrulanmadan mühendislik veya mülkiyet altlığı olarak kullanılamaz.

Bu çerçevede öğrenci, ölçüm tekrarlarını tasarlamayı, kapanma hatasını hesaplamayı ve hatayı ölçüm geometrisine uygun biçimde dağıtmayı öğrenir. Ulusal Büyük Ölçekli Harita ve Harita Bilgileri Üretim Yönetmeliği (BÖHHBÜY) standartları, bitirme projesinde hem kalite kontrol sınırı hem de yasal geçerlik ölçütü olarak referans alınır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Beş Köşeli Kapalı Poligonda Açısal Kapanma Hatası ve Dengeleme

Bir kadastro bitirme ölçümünde $n = 5$ köşeli kapalı poligon (traverse) hattının iç açıları total station ile ölçülerek toplamı $\sum \beta_{\text{ölç}} = 540^\circ 01' 15''$ bulunuyor. Yönetmelik gereği maksimum izin verilen açısal kapanma hatası sınırı $f_{\beta,\max} = 1{,}5'\sqrt{n}$ ($90''\sqrt{n}$) olarak kontrol edilecektir.

1. Teorik iç açılar toplamı ve açısal kapanma hatası:

$$\sum \beta_{\text{teorik}} = (n - 2) \times 180^\circ = (5 - 2) \times 180^\circ = 540^\circ 00' 00''$$

$$f_\beta = 540^\circ 01' 15'' - 540^\circ 00' 00'' = +75''\ (+1' 15'')$$

2. İzin verilen maksimum hata sınırı:

$$f_{\beta,\max} = 90''\sqrt{5} \approx 201{,}2''$$

$|f_\beta| = 75'' \le 201{,}2''$ olduğundan ölçü kaba hata içermez ve kabul edilebilir.
3. Köşe başına eşit açısal düzeltme: $\Delta\beta_i = -f_\beta / n = -75'' / 5 = -15''$. Her iç açıdan $15''$ çıkarıldığında düzeltilmiş toplam tam $540^\circ 00' 00''$ değerine kapanır ve ardından semt açılarıyla koordinat (Bowditch) dengelemesine geçilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Küçük Hata = Sıfır Hata Gereksinimi:** Her fiziksel ölçüm rastgele hata içerir; önemli olan hatanın istatistiksel ve yönetmeliksel tolerans bandı içinde kalmasıdır.
2. **Kaba Hata Dengelemeyle Dağıtılır:** Toleransı aşan bir açı veya kenar okuması (örneğin 1 derece okuma yanlışı) dengelemeyle gizlenemez, arazide yeniden ölçülmelidir.
3. **GNSS Her Ortamda Aynı Doğruluğu Verir:** Yüksek binalar ve yoğun ağaç örtüsü çoklu yansıma (multipath) ve uydu geometrisi bozulması (yüksek PDOP) yaratarak santimetre doğruluğunu metreye bozar.

---

## 7. Öz Değerlendirme Soruları

1. Aynı beş köşeli poligonda ölçülen toplam $539^\circ 59' 10''$ olsaydı kapanma hatası ve köşe düzeltmesi ne olurdu?
   *İpucu: $f_\beta = -50''$ bulunur ve her köşeye $+10''$ düzeltme eklenir.*
2. Total station ile iki yüzlü (I. ve II. durum) okuma yapmanın temel amacı nedir?
   *İpucu: Kolimasyon ve yatay eksen eğikliği gibi sistematik alet hatalarını ortalamada yok etmektir.*
3. İHA fotogrametrisinde ortofoto doğruluğunu doğrulamak için denge noktası (GCP) dışında neden bağımsız kontrol noktası (ICP) ayrılır?
   *İpucu: Modelin eğitim noktalarındaki uyumu değil, bağımsız arazi konumlarındaki gerçek doğruluğunu (RMSE) tarafsız ölçmek için ayrılır.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
