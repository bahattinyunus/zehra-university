[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Gemi İnşaatı: Araştırma Metodolojisi ve Bitirme Projesi
### *Gemi İnşaatı · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Gemi İnşaatı** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Gemi inşaatı araştırmaları ve bitirme projeleri, Arşimet hidrostatik prensibini çelik konstrüksiyon, stabilite ve yükleme emniyetiyle birleştiren uygulamalı bir deniz mühendisliği disiplinidir. Bir geminin su üstünde güvenli biçimde yüzebilmesi ve yükleme sırasında liman derinlik sınırlarını aşmaması için su hattı alanı ($A_w$), bir santimetre batma tonajı (TPC) ve draft değişimi ($\Delta T$) gibi hidrostatik katsayıların kusursuz hesaplanması gerekir.

Bitirme çalışmasında kullanılan gemi planları ve hidrostatik tablolar deniz suyu yoğunluğu ($\rho = 1.025\text{ t/m}^3$) ile tatlı su yoğunluğu ($1.000\text{ t/m}^3$) arasındaki farkı kesin olarak ayırt etmelidir. Aksi hâlde nehir limanında yapılan hatalı bir yükleme hesabı, geminin açık denize veya sığ kanala girdiğinde emniyet payını kaybetmesine yol açabilir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kıyı Yük Gemisinde Su Hattı Alanı, TPC ve Yükleme Draft Değişimi Hesabı

Su hattı boyu $L = 80.0\text{ m}$, genişliği $B = 14.0\text{ m}$ ve su hattı dolgunluk katsayısı $C_w = 0.78$ olan bir kıyı yük gemisi $\rho = 1.025\text{ ton/m}^3$ yoğunluklu deniz suyunda yüzmektedir. Limanda geminin ağırlık merkezi boylamasına uygun konumda olacak biçimde $W = 180\text{ ton}$ ek kargo yüklenecektir.

1. **Su hattı alanı ($A_w$):**
$$A_w = L \times B \times C_w = 80.0 \times 14.0 \times 0.78 = 873.6\text{ m}^2$$

2. **Bir santimetre batma tonajı (TPC):**
$$\text{TPC} = \frac{A_w \times \rho}{100} = \frac{873.6 \times 1.025}{100} \approx 8.954\text{ ton/cm}$$

3. **Yükleme sonrası ortalama draft artışı ($\Delta T$):**
$$\Delta T = \frac{W}{\text{TPC}} = \frac{180}{8.954} \approx 20.10\text{ cm}\ (0.201\text{ m})$$

**Eleştirel Yorum:** Gemi yaklaşık $20.1\text{ cm}$ daha derine batacaktır. Hesaplanan TPC yalnızca küçük draft değişimlerinde su hattı alanının sabit olduğu varsayımıyla geçerlidir; büyük yüklemelerde hidrostatik eğrilerden güncel $A_w(T)$ okunmalı ve ayrıca kargonun geminin ağırlık merkezini ($KG$) yükselterek enine stabiliteyi ($GM$) azaltmadığı doğrulanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Su Hattı Alanını Dikdörtgen (L × B) Olarak Alıp $C_w$ Katsayısını Unutmak:** Gemi baş ve kıç formları narin olduğundan gerçek su hattı alanı dikdörtgenin yalnızca %70–85'i kadardır; $C_w$ ihmal edilirse draft değişimi olduğundan küçük bulunur.
2. **Tatlı Su ve Deniz Suyu Yoğunluklarını Eşit Kabul Etmek:** Aynı ağırlıktaki gemi tatlı suda (%2.5 daha düşük yoğunluk) daha fazla batar; bu nedenle Plimsoll yükleme hattında F (Fresh) ve S (Summer) işaretleri ayrıdır.
3. **Yalnızca Draft Sınırına Uymanın Stabilite Güvenliği İçin Yeterli Olduğunu Sanmak:** Güverteye yüklenen ağır kargo draftı çok artırmasa da ağırlık merkezini yükselterek metasantr yüksekliğini ($GM$) tehlikeli biçimde küçültebilir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı gemi tatlı su nehrinde ($\rho = 1.000\text{ t/m}^3$) 180 ton kargo yükleseydi yeni TPC ve draft artışı kaç olurdu?
   *İpucu: $873.6 \times 1.000 / 100 = 8.736$ t/cm değerini kullanarak 180 / 8.736 işlemini yapın.*
2. Geminin su hattı dolgunluk katsayısı $C_w$ 0.78'den 0.85'e (daha dolgun bir şilep formu) çıkarsa aynı yükte draft artışı azalır mı?
   *İpucu: Su hattı alanı ve TPC büyüdüğünden aynı yükün daha az batma yaratacağını doğrulayın.*
3. Kargo yüklenirken tanklarda serbest yüzey etkisi (free surface effect) neden enine stabiliteyi olumsuz etkiler?
   *İpucu: Kısmen dolu tanklarda sıvının yatmayla aynı tarafa kayarak efektif ağırlık merkezini yükseltmesi üzerinden açıklayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
