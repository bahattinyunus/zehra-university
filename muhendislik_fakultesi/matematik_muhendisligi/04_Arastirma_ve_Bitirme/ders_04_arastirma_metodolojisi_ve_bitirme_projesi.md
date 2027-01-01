[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Matematik Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Matematik Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Bu modül, **Matematik Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Matematik mühendisliğinde bitirme projesi, soyut teorik modellerin hesaplamalı verimlilik, yakınsama garantisi ve gerçek dünya verileriyle test edildiği sıkı bir araştırma sürecidir. İster kısmi diferansiyel denklemlerin sayısal çözümü, ister olasılıksal modelleme veya optimizasyon algoritmaları üzerinde çalışılsın; bir yöntemin yalnızca çalışıyor görünmesi yeterli değildir, kararlılık, tutarlılık ve hata mertebesi analizleriyle kanıtlanması gerekir.

Lax eşdeğerlik teoremi gereğince doğrusal başlangıç değer problemlerinde tutarlılık ve kararlılık birlikte yakınsamayı temin eder. Bu nedenle araştırma raporu; kullanılan algoritmanın asimptotik karmaşıklığını, ağ bağımsızlığı (grid independence) sınamasını ve uç koşullardaki duyarlılığını açık biçimde belgelemeli; tekrarlanabilir kod ve sabit rastgelelik tohumu (seed) ile desteklenmelidir.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Matematiksel Programlama** | Büyük ölçekli MILP/MINLP modellerin ayrıştırma ve dal-sınır yöntemleriyle çözümü. |
| **Simülasyon–Optimizasyon Hibritleri** | Belirsizlik altında dayanıklı (robust) politika arama. |
| **Süreç Madenciliği ve Saha Gözlemi** | ERP/MES olay günlüklerinden darboğaz ve sapma keşfi. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Jeopolitik ve iklim şokları altında maliyet-dayanıklılık dengeli tedarik zinciri tasarımı**
2. **Gerçek zamanlı sipariş/üretim akışında pekiştirmeli öğrenme destekli çizelgeleme**
3. **İnsan-robot işbirliği hücrelerinde ergonomi ve verimlilik eş-optimizasyonu**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 1B Isı Denklemi FTCS Şemasında Kararlılık Sınırı ve Hata Büyümesi Analizi

Bir boyutlu ısı denklemi $\frac{\partial u}{\partial t} = \alpha \frac{\partial^2 u}{\partial x^2}$ için $\alpha = 0{,}01\text{ m}^2/\text{s}$, çubuk uzunluğu $L = 1{,}0\text{ m}$ ve uzaysal adım $\Delta x = 0{,}05\text{ m}$ ($N = 20$) seçilmiştir. Açık (FTCS) sonlu farklar şemasında von Neumann kararlılık şartı:

$$r = \frac{\alpha \Delta t}{\Delta x^2} \le \frac{1}{2} \implies \Delta t_{\max} = \frac{0{,}05^2}{2 \times 0{,}01} = 0{,}125\text{ s}$$

Eğer araştırmacı hız kazanmak amacıyla $\Delta t = 0{,}20\text{ s}$ seçerse $r = \frac{0{,}01 \times 0{,}20}{0{,}0025} = 0{,}80$ olur. En yüksek frekanslı Nyquist hata modunda ($\sin(k\Delta x/2) = 1$) büyütme çarpanı:

$$|G| = |1 - 4r\sin^2(k\Delta x/2)| = |1 - 4(0{,}80)| = 2{,}2 > 1$$

Bu kararsız durumda yuvarlama hatası yalnızca $10$ zaman adımında $2{,}2^{10} \approx 2656$ kat büyüyerek fiziksel çözümü tamamen bozar. Daha büyük $\Delta t$ gerektiğinde koşulsuz kararlı Crank-Nicolson şemasına geçilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Uzaysal ağı sıklaştırmanın ($\Delta x$ küçültmenin) her zaman kararlılığı artırdığını düşünmek:** Açık şemalarda $\Delta t_{\max} \propto \Delta x^2$ olduğundan $\Delta x$ yarıya indiğinde kararlılık için $\Delta t$ dörtte bire düşürülmelidir.
2. **Sayısal çözümde görsel olarak düzgün bir grafik elde etmeyi doğruluk kanıtı saymak:** Yapay sayısal difüzyon eğriyi pürüzsüzleştirebilir; bilinen analitik çözüm veya üretilmiş çözümler yöntemiyle (MMS) hata mertebesi ($O(\Delta x^p)$) doğrulanmalıdır.
3. **İyi koşullanmış bir matrisin küçük artık (residual) ürettiğini varsaymak:** Kötü koşullanmış sistemlerde ($\kappa(A) \gg 1$) küçük artık bile büyük çözüm hatasını gizleyebilir; göreli hata sınırı $\kappa(A)$ ile birlikte raporlanmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. Uzaysal adım $\Delta x = 0{,}025\text{ m}$ değerine indirilirse FTCS için maksimum kararlı zaman adımı ne olur?
   *İpucu: $\Delta x^2$ dört kat küçüleceğinden $\Delta t_{\max}$ değerinin $0{,}125/4 = 0{,}03125\text{ s}$ olacağını doğrulayıp işlem maliyetini karşılaştırın.*
2. Crank-Nicolson şeması koşulsuz kararlı olmasına rağmen çok büyük $\Delta t$ değerlerinde neden salınım üretebilir?
   *İpucu: $r$ çok büyüdüğünde büyütme çarpanı $G$ $-1$'e yaklaşır; sönümleme zayıfladığından ani başlangıç süreksizliklerinde işaret değiştiren salınımlar oluşur.*
3. Bitirme projesinde Monte Carlo simülasyonunun standart hatasını yarıya indirmek için örneklem sayısını ne kadar artırmalısınız?
   *İpucu: Standart hata $1/\sqrt{N}$ ile azaldığından hata payını yarıya indirmek için örneklem sayısını dört katına çıkarmak gerekir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **W. L. Winston** — *Operations Research: Applications and Algorithms*: Yöneylem araştırması kanonu.
- **Wallace J. Hopp & Mark L. Spearman** — *Factory Physics*: Üretim ve akış fiziğinin temel yasaları.
- **Douglas C. Montgomery** — *Introduction to Statistical Quality Control*: SPC ve deney tasarımı.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
