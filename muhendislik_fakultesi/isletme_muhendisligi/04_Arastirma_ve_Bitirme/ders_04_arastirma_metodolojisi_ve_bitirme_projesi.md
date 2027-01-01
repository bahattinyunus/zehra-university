[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 İşletme Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *İşletme Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Bu modül, **İşletme Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

İşletme mühendisliği bitirme araştırması, nicel yöneylem ve veri analitiği araçlarını örgütsel karar alma ve değer zinciri yönetimi problemleriyle buluşturur. Salt tanımlayıcı bir kurum raporu yerine, belirlenen performans açığını (maliyet, termin süresi, kapasite darboğazı veya stok devir hızı) hipotez veya optimizasyon modeli çerçevesinde açıklayan ve ölçülebilir iyileşme sunan araştırmalar akademik standartları karşılar.

Yöntemsel tasarım aşamasında veri kalitesi, örnekleme yanlılığı ve model varsayımlarının açıkça belgelenmesi gerekir. Ampirik çalışmalarda regresyon veya çok kriterli karar verme (AHP, TOPSIS) teknikleri kullanılırken; simülasyon ve matematiksel programlama projelerinde doğrulama (verification), geçerleme (validation) ve duyarlılık analizi sonuçların karar vericiye güvenle sunulmasını sağlar.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tedarikçi Seçiminde AHP Tutarlılık Oranı ve Çoklu Regresyon Model Doğrulaması

Bir üretim işletmesi bitirme projesinde maliyet, kalite ve teslimat hızı kriterlerini ($n = 3$) Analitik Hiyerarşi Süreci (AHP) ile ağırlıklandırmıştır. İkili karşılaştırma matrisinin en büyük özdeğeri $\lambda_{\max} = 3{,}054$ ve $n = 3$ için rassallık indeksi $\text{RI}_3 = 0{,}58$ olarak alınmıştır. Tutarlılık indeksi ve tutarlılık oranı:

$$\text{CI} = \frac{\lambda_{\max} - n}{n - 1} = \frac{3{,}054 - 3}{2} = 0{,}027, \quad \text{CR} = \frac{\text{CI}}{\text{RI}_3} = \frac{0{,}027}{0{,}58} = 0{,}047$$

$\text{CR} = 0{,}047 < 0{,}10$ olduğundan uzman yargıları tutarlıdır. Projenin ikinci aşamasında teslimat gecikmesini açıklamak üzere $n = 40$ sipariş ve $p = 5$ açıklayıcı değişkenle kurulan regresyon modelinde $R^2 = 0{,}74$ elde edilmiştir. Düzeltilmiş belirlilik katsayısı:

$$R^2_{\text{adj}} = 1 - (1 - R^2)\frac{n - 1}{n - p - 1} = 1 - 0{,}26 \times \frac{39}{34} = 0{,}702$$

$R^2$ ile $R^2_{\text{adj}}$ arasındaki $0{,}038$'lik fark makul düzeyde olsa da çoklu doğrusal bağlantı (VIF) ve artık normalitesi sınanmadan nedensel politika önerisi yapılmamalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Regresyonda yüksek $R^2$ değerini doğrudan nedensellik kanıtı kabul etmek:** İstatistiksel ilişki eşzamanlı dışsal faktörlerden kaynaklanabilir; nedensellik için kuramsal temel, zaman sıralaması veya yarı deneysel tasarım gerekir.
2. **AHP'de yargı matrisini tutarlılığı kontrol etmeden raporlamak:** $\text{CR} \ge 0{,}10$ olan bir matris çelişkili tercihler içerir; uzmanlarla ikili karşılaştırmalar yeniden gözden geçirilmeden ağırlıklar kullanılamaz.
3. **Uygulama verisini kuramsal literatürle ilişkilendirmemek:** Kurum içi anlık bir vaka çalışması önceki ampirik bulgularla karşılaştırılmadığında genelleştirilebilir bilimsel katkı zayıf kalır.

---

## 7. Öz Değerlendirme Soruları

1. Çoklu regresyon modeline iki anlamsız değişken daha eklendiğinde $R^2$ ve $R^2_{\text{adj}}$ nasıl değişir?
   *İpucu: $R^2$ matematiksel olarak asla azalmaz (genellikle hafifçe artar); buna karşılık serbestlik derecesi cezası nedeniyle $R^2_{\text{adj}}$ düşebilir.*
2. TOPSIS veya AHP sıralamasında kriter ağırlıkları $\pm \%10$ değiştirildiğinde en iyi tedarikçi değişiyorsa ne raporlamalısınız?
   *İpucu: Duyarlılık analizi sonucunu şeffaf biçimde sunup kararın hangi ağırlık bölgesinde kırılgan olduğunu yöneticiye belirtmelisiniz.*
3. Yönetici görüşmeleriyle toplanan nitel verilerin güvenilirliği nasıl güçlendirilir?
   *İpucu: Yarı yapılandırılmış görüşme protokolü, kayıtların çift kodlanması ve kurum içi nicel ERP verileriyle üçgenleme kullanın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **W. L. Winston** — *Operations Research: Applications and Algorithms*: Yöneylem araştırması kanonu.
- **Wallace J. Hopp & Mark L. Spearman** — *Factory Physics*: Üretim ve akış fiziğinin temel yasaları.
- **Douglas C. Montgomery** — *Introduction to Statistical Quality Control*: SPC ve deney tasarımı.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
