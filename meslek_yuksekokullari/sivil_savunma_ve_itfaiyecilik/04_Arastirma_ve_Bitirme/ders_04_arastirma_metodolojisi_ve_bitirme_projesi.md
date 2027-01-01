[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Sivil Savunma ve İtfaiyecilik: Araştırma Metodolojisi ve Bitirme Projesi
### *Sivil Savunma ve İtfaiyecilik · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Sivil Savunma ve İtfaiyecilik** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Sivil savunma ve itfaiyecilik bitirme araştırmaları; müdahale süreleri, yangın yükü analizi, solunum cihazı (SCBA) hava yönetimi ve tahliye simülasyonları gibi doğrudan insan hayatına dokunan operasyonel verileri disiplinli biçimde değerlendirir. Acil durum yönetiminde teorik katalog değerleri ile duman, yüksek ısı ve stres altındaki gerçek saha değerleri arasında belirgin sapmalar oluşur.

Bu nedenle bilimsel yöntem; tatbikat kronometrajlarını, tekrarlı personel performans ölçümlerini ve standart güvenlik rezervlerini (alarm basıncı, kaçış süresi) birlikte hesaba katmayı gerektirir. Araştırma çıktıları, itfaiye istasyon yerleşimi, vardiya ekipmanı planlaması veya afet toplanma alanı yeterliliğine yönelik denetlenebilir karar ölçütleri sunmalıdır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: SCBA Temiz Hava Solunum Cihazında Güvenli Çalışma ve Alarm Süresi Hesabı

Bir müdahale ekibinin kullandığı kompozit SCBA tüpünün hacmi $V = 6{,}8\text{ L}$, tam dolum basıncı $P_1 = 300\text{ bar}$ ve düşük hava uyarı alarm basıncı $P_{\text{alarm}} = 55\text{ bar}$ olarak verilmiştir. Toplam hava miktarı $6{,}8 \times 300 = 2040\text{ L}$ görünse de alarm öncesinde kullanılabilir net hava:

$$V_{\text{kullanılabilir}} = V(P_1 - P_{\text{alarm}}) = 6{,}8 \times (300 - 55) = 1666\text{ L}$$

Ağır yangın söndürme ve arama-kurtarma temposunda ortalama solunum tüketimi $\dot{V} = 60\text{ L/dk}$ olduğunda alarma kadar geçen güvenli çalışma süresi:

$$t_{\text{çalışma}} = \frac{1666}{60} \approx 27{,}8\text{ dk}$$

Rezerv hava ($6{,}8 \times 55 = 374\text{ L}$) yalnızca $6{,}2\text{ dk}$ tahliye süresi tanır; panik veya ağır yük altında tüketim $80\text{ L/dk}$'ya fırlarsa bu süre $4{,}7\text{ dk}$'ya iner ve alarm beklenmeden çıkış kuralı hayati önem taşır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tüp kataloğundaki '45 dakikalık tüp' ifadesini ağır yangın içi çalışma süresi sanmak:** Katalog değerleri genellikle $30$–$40\text{ L/dk}$ sakin test tüketimine dayanır; stres ve ısıda tüketim iki katına çıkıp süreyi yarıya indirir.
2. **Müdahale süresini yalnızca itfaiye aracının yoldaki sürüş süresiyle ölçmek:** Gerçek toplam müdahale süresi ihbar/dağıtım, hazırlık, intikal, hortum serme ve su uygulama sürelerinin toplamından oluşur.
3. **Afet toplanma alanının yeterliliğini yalnızca açık arsa alanına göre belirlemek:** Erişim yollarının yıkıntı riski, içme suyu/enerji altyapısı, eğim ve mevsimsel koşullar incelenmeden alan güvenli kabul edilemez.

---

## 7. Öz Değerlendirme Soruları

1. Aynı $300\text{ bar}$ tüpte personel deneyimsizlik nedeniyle $\dot{V} = 75\text{ L/dk}$ hava tüketirse alarm öncesi çalışma süresi kaça iner?
   *İpucu: $1666 / 75 \approx 22{,}2\text{ dk}$ olur; kondisyon ve kontrollü nefes eğitiminin operasyonel süreyi nasıl uzattığını tartışın.*
2. Kapalı alan yangınında 'flashover' (tüm odayı ani sarma) riskini öngörmede hangi gözlemsel göstergeler kayıt altına alınır?
   *İpucu: Hızlı yükselen tavan sıcaklığı, yoğunlaşıp alçalan nötr düzlem, koyu dumanın alevlenmesi (rollover) ve pencerelerde yüksek ısı ışınımı başlıca belirtilerdir.*
3. Tahliye tatbikatı araştırmasında tek bir duyurulu tatbikat sonucu neden gerçek acil durum süresini iyimser gösterir?
   *İpucu: Önceden haberdar edilen katılımcılarda algılama ve karar gecikmesi (pre-movement time) gerçek panik/belirsizlik anına göre çok daha kısadır.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
