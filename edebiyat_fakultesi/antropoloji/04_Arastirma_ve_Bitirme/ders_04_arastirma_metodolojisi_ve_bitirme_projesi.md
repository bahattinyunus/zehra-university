[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Antropoloji: Araştırma Metodolojisi ve Bitirme Projesi
### *Antropoloji · Kademe 04 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Antropoloji** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Antropoloji alanında araştırma metodolojisi ve bitirme projesi, katılımcı gözlem ve derinlemesine etnografik görüşme gibi nitel yöntemlerin zenginliğini sistematik örnekleme ve gerektiğinde nicel karşılaştırmalarla birleştirmeyi hedefler. Saha çalışmasında yalnızca birkaç ilginç anlatıya dayanarak kültür genellemesi yapmak ciddi bir temsil yanlılığı yaratır; bu nedenle saha notları, kodlama şemaları ve yapılandırılmış anket verileri üçgenleme (triangulation) ilkesiyle birbirini doğrulamalıdır.

Kültürel örüntülerin yerleşim yeri, yaş kuşağı veya geçim biçimiyle ilişkili olup olmadığını sınarken ki-kare ($\chi^2$) bağımsızlık testi ve Cramér's $V$ / $\phi$ etki büyüklüğü gibi parametrik olmayan istatistikler antropoloğa güçlü bir analitik disiplin kazandırır. Etik açıdan ise bilgilendirilmiş onam, anonimleştirme ve araştırmacının kendi konumuna dair refleksivite (reflexivity), nitel ve nicel tüm bitirme tezlerinin ayrılmaz parçasıdır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kırsal-Kentsel Beslenme Örüntüsü Karşılaştırmasında Ki-Kare ($\chi^2$) ve $\phi$ Analizi

Bir etnografi bitirme tezinde $N = 100$ hanehalkı (50 kırsal, 50 kentsel) geleneksel ev yapımı beslenme ağırlıklı mı yoksa karma/işlenmiş beslenme ağırlıklı mı olduklarına göre sınıflandırılmıştır. Gözlenen frekanslar:
- **Kırsal ($n=50$):** $35$ geleneksel, $15$ karma
- **Kentsel ($n=50$):** $20$ geleneksel, $30$ karma
Sütun toplamları: $55$ geleneksel, $45$ karma. Bağımsızlık varsayımı altında beklenen frekanslar her satır için $E_{\text{gel}} = \frac{50 \times 55}{100} = 27.5$ ve $E_{\text{kar}} = \frac{50 \times 45}{100} = 22.5$'tir.

1. **Ki-kare ($\chi^2$) test istatistiği ($df = 1$):**
$$\chi^2 = \frac{(35-27.5)^2}{27.5} + \frac{(15-22.5)^2}{22.5} + \frac{(20-27.5)^2}{27.5} + \frac{(30-22.5)^2}{22.5}$$
$$\chi^2 = 2.045 + 2.500 + 2.045 + 2.500 = 9.091$$

2. **Etki büyüklüğü (Phi katsayısı):**
$$\phi = \sqrt{\frac{\chi^2}{N}} = \sqrt{\frac{9.091}{100}} \approx 0.302$$

**Eleştirel Yorum:** $\chi^2 = 9.091 > 3.841$ ($\alpha = 0.05$ kritik değeri) olduğundan yerleşim yeri ile beslenme örüntüsü arasında istatistiksel olarak anlamlı, orta düzeyde ($\phi = 0.302$) bir ilişki vardır. Ancak bu sayısal ilişki *neden* sorusunu tek başına yanıtlamaz; gıda erişimi, çalışma saatleri ve kuşaklar arası aktarım gibi mekanizmalar derinlemesine mülakatlarla açıklanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Etnografik Saha Çalışmasının Yalnızca İzlenim Yazmaktan İbaret Olduğunu Sanmak:** Güvenilir bir etnografi; düzenli saha günlüğü, açık görüşme rehberi, tematik kodlama ve olumsuz vakaları (negative cases) aramayı gerektirir.
2. **İstatistiksel Anlamlılığı (p < 0.05) Nedensellik Kanıtı Olarak Sunmak:** Ki-kare testi yalnızca değişkenler arası birliktelik olduğunu gösterir; gelir düzeyi veya yaş gibi karıştırıcı (confounding) değişkenler kontrol edilmelidir.
3. **Katılımcıların Küçük Bir Köyde İsim Gizlense Bile Tanınamayacağını Varsaymak:** Etnografik çalışmalarda meslek, akrabalık ve benzersiz olay ayrıntıları birleştiğinde dolaylı kimlik ifşası oluşabileceğinden kompozit veya soyutlanmış anlatım gerekebilir.

---

## 7. Öz Değerlendirme Soruları

1. Örneklem 100 yerine 200 hane olup aynı yüzdeler korunsaydı $\chi^2$ ve $\phi$ değerleri nasıl değişirdi?
   *İpucu: $\chi^2$'nin örneklemle iki katına çıktığını, $\phi = \sqrt{\chi^2/N}$ değerinin ise 0.302'de sabit kaldığını doğrulayın.*
2. Kırsal ve kentsel hanelerde gelir düzeyinin beslenme farkını maskelediğini düşünüyorsanız hangi ek tablolamayı yaparsınız?
   *İpucu: Veriyi gelir katmanlarına göre tabakalandırarak (stratification) ilişkinin her katmanda sürüp sürmediğini inceleyin.*
3. Antropolojide 'emik' (yerel aktör) ve 'etik' (analitik araştırmacı) bakış açılarını bir bitirme tezinde nasıl dengelersiniz?
   *İpucu: Katılımcıların kendi anlam dünyasını sadakatle aktarıp ardından karşılaştırmalı kuramsal kavramlarla çözümleme sürecini açıklayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **J. W. Creswell & J. D. Creswell** — *Research Design*: Nitel, nicel ve karma araştırma metodolojisi.
- **İbn-i Haldun** — *Mukaddime*: Tarih, toplum ve medeniyet analizinin klasiği.
- **E. H. Carr** — *What Is History?*: Tarih yazımı ve kaynak eleştirisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
