[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Sosyal Hizmet: Araştırma Metodolojisi ve Bitirme Projesi
### *Sosyal Hizmet · Kademe 04 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Sosyal Hizmet** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Sosyal hizmette araştırma metodolojisi ve bitirme projesi, kırılgan grupların yaşam koşullarını iyileştirmeye dönük müdahalelerin yalnız niyet beyanıyla değil, etik güvenceli ve kanıta dayalı etki değerlendirmesiyle sınanmasını hedefler. Kısıtlı sosyal destek bütçelerinin adil ve etkili dağıtılması için mülakatlardan elde edilen nitel deneyimler ile standart ihtiyaç endeksleri ve karşılaştırmalı etki ölçümleri birleştirilmelidir.

Bitirme çalışmasında araştırmacı, güç dengesizliklerini gözeten bilgilendirilmiş onam ve gizlilik ilkelerine sıkı sıkıya bağlı kalır. Müdahale alan bir grupla benzer başlangıç koşullarındaki karşılaştırma grubunu zamansal olarak izlemek (örneğin fark-içinde-fark yaklaşımı), genel ekonomik dalgalanmaları programın gerçek etkisinden ayrıştırarak savunulabilir sosyal politika önerileri sunar.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sosyal Destek Programında Fark-İçinde-Fark (DiD) Etki Değerlendirmesi

Bir belediye sosyal hizmet biriminde yürütülen bitirme araştırmasında $12$ aylık psikososyal destek ve istihdam danışmanlığı programının hane yaşam kalitesi puanı ($0\text{–}100$) üzerindeki net etkisi değerlendiriliyor. Müdahale grubunda ortalama puan $T_0 = 48$ düzeyinden $T_1 = 66$'ya yükselirken, benzer sosyoekonomik yapıdaki kontrol grubunda $C_0 = 50$'den $C_1 = 56$'ya çıkmıştır.

1. Grup içi zamansal değişimler:

$$\Delta T = 66 - 48 = +18\ \text{puan},\quad \Delta C = 56 - 50 = +6\ \text{puan}$$

2. Fark-içinde-fark (Difference-in-Differences, DiD) net program etkisi:

$$\hat{\delta}_{\mathrm{DiD}} = \Delta T - \Delta C = 18 - 6 = +12\ \text{puan}$$

Eğer yalnız müdahale grubunun öncesi ve sonrası kıyaslansaydı ($+18$ puan), genel ekonomik iyileşme veya mevsimsel etkiyi temsil eden $+6$ puanlık arka plan artışı yanlışlıkla programa yazılacaktı. DiD tahmini, paralel eğilim varsayımı sağlandığında programın gerçek katkısını $+12$ puan olarak ayrıştırır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yardım Alanların Memnuniyeti = Program Etkisi:** Minnettarlık ve sosyal beğenilirlik yanlılığı nedeniyle katılımcılar etkisiz programlara bile yüksek memnuniyet puanı verebilir.
2. **Öncesi-Sonrası Fark Kesin Nedenselliktir:** Kontrol grubu olmadan dış şoklar, enflasyon değişimleri veya doğal toparlanma müdahale etkisiyle karışır.
3. **Nitel Veri Bilimsel Değildir:** Derinlemesine görüşmeler sayısal göstergelerin göremediği damgalanma, erişim engeli ve kültürel bağlamı açığa çıkarır.

---

## 7. Öz Değerlendirme Soruları

1. DiD yönteminin geçerli olabilmesi için müdahale öncesinde hangi temel varsayımın kontrol edilmesi gerekir?
   *İpucu: Müdahale olmasaydı iki grubun aynı eğilimde ilerleyeceğini ifade eden paralel eğilim (parallel trends) varsayımı kontrol edilir.*
2. Kırılgan gruplarla yapılan anketlerde neden 'zarar vermeme' (non-maleficence) ve yönlendirme protokolü hazırlanır?
   *İpucu: Hassas soruların travma tetiklemesi ihtimaline karşı katılımcıya anında profesyonel destek bağlantısı sunabilmek için hazırlanır.*
3. Kontrol grubunda zamanla puan $50$'den $44$'e düşseydi ($-6$), müdahale grubunun $+18$ değişimi için net DiD etkisi kaç olurdu?
   *İpucu: $\hat{\delta}_{\mathrm{DiD}} = 18 - (-6) = +24$ puan olurdu; program olası kötüleşmeyi de engellemiş görünür.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **J. W. Creswell & J. D. Creswell** — *Research Design*: Nitel, nicel ve karma araştırma metodolojisi.
- **İbn-i Haldun** — *Mukaddime*: Tarih, toplum ve medeniyet analizinin klasiği.
- **E. H. Carr** — *What Is History?*: Tarih yazımı ve kaynak eleştirisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
