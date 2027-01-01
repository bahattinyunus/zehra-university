[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Asansör Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Asansör Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Asansör Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Asansör teknolojisinde araştırma metodolojisi ve bitirme projesi, EN 81-20/50 güvenlik standartlarının mekanik ve elektriksel hesap ilkelerini saha ölçümleriyle doğrulama esasına dayanır. İnsan taşıyan dikey ulaşım sistemlerinde iki kritik performans ve güvenlik sütunu vardır: tahrik motorunun aşırı ısınmadan hız/yük profilini karşılayabilmesi ve taşıyıcı çelik halatların minimum kopma yüküne göre yeterli güvenlik katsayısını ($S_f$) sağlaması.

Metodolojik olarak sağlam bir ön lisans bitirme projesi; kabin kütlesi, beyan yükü, karşı ağırlık dengeleme oranı (tipik $\%50$), askı sistemi oranı ($1:1$ veya $2:1$) ve tahrik verimini şeffaf biçimde modellemelidir. Ölçüm veya deney düzeneği verilerinin standart sınırlarla kıyaslanması, bakım ve revizyon projelerinde teknik sorumluluğu garanti altına alır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 8 Kişilik Elektrikli Asansörde Tahrik Motoru Gücü ve Halat Güvenlik Katsayısı Hesabı

Bir konut asansöründe boş kabin kütlesi $m_k = 750\text{ kg}$, beyan yükü $Q = 630\text{ kg}$ (8 kişi), beyan hızı $v = 1.6\text{ m/s}$ ve mekanik-tahrik verimi $\eta = 0.72$'dir. Karşı ağırlık standart $\%50$ dengelemeyle $m_{ka} = 750 + 0.5(630) = 1065\text{ kg}$ olarak seçilmiştir. Kabin $1:1$ askıda $4$ adet çelik halatla taşınmakta olup her halatın minimum kopma yükü $\text{MBL} = 52\text{ kN}$'dir.

1. **Dengesiz yük ve gerekli nominal motor gücü:**
$$m_{\text{dengesiz}} = (750 + 630) - 1065 = 315\text{ kg}$$
$$F = m_{\text{dengesiz}} \cdot g = 315 \times 9.81 = 3090.15\text{ N}$$
$$P_{\text{motor}} = \frac{F \cdot v}{\eta} = \frac{3090.15 \times 1.6}{0.72} \approx 6867\text{ W} \approx 6.87\text{ kW}$$

2. **Statik halat güvenlik katsayısı ($S_f$):**
$$T_{\text{statik}} = \frac{(750 + 630) \times 9.81}{1000} \approx 13.54\text{ kN}$$
$$S_f = \frac{4 \times 52}{13.54} = \frac{208}{13.54} \approx 15.36$$

**Eleştirel Yorum:** $S_f = 15.36$ değeri EN 81 standardındaki en az $S_f \ge 12$ güvenlik koşulunu rahatça sağlamaktadır (halat kasnak oranı/eğilme kayıpları tam tahkiki dahil edilmelidir). Motor seçiminde ise ivmelenme torku ve kalkış akımı için nominal $6.87\text{ kW}$'ın üzerinde standart bir sınıf (ör. $7.5\text{ kW}$ veya $11\text{ kW}$) tercih edilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Motor Gücünü Hesaplarken Karşı Ağırlığı İhmal Edip Tüm Kabin+Yükü Kaldırdığını Sanmak:** Karşı ağırlık kabinin tamamını ve yükün yarısını dengelediğinden motor yalnızca dengesiz yarım yük farkını ve sürtünme kayıplarını yener.
2. **2:1 Palanga Askı Sisteminde Halat Gerilmesinin Değişmediğini Varsaymak:** 2:1 askı düzeneğinde yük iki halat koluna bölündüğünden halat statik kuvveti yarıya iner, ancak halat hızı kabin hızının iki katına çıkar.
3. **Yalnızca Yeni Halatın Statik Katsayısına Bakıp Periyodik Yıpranma ve Kasnak Çapını Unutmak:** Çelik halat ömrü ağırlıkla kasnak üzerindeki eğilme yorulmasına bağlıdır; tel kopması ve çap küçülmesi düzenli denetlenmelidir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı asansörde kabin tamamen boşken aşağı yönde hareket durumunda motor kaç kg'lık dengesiz yükü yenerek iner?
   *İpucu: $1065 - 750 = 315$ kg karşı ağırlık fazlasını hesaplayarak rejeneratif frenleme fırsatını yorumlayın.*
2. 4 halat yerine aynı kesitte 3 halat kullanılmış olsaydı statik güvenlik katsayısı EN 81'in ≥12 eşiğini sağlar mıydı?
   *İpucu: $3 \times 52 / 13.54$ işlemini yaparak 12 ile doğrudan karşılaştırın.*
3. Kızıl/yeşil etiket periyodik kontrollerinde fren bloğu ve hız regülatörü testi hangi felaket senaryosunu önler?
   *İpucu: Halat kopması veya aşırı hızlanmada paraşüt (güvenlik tertibatı) mekanizmasının devreye girme zincirini açıklayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
