[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Tarih: Araştırma Metodolojisi ve Bitirme Projesi
### *Tarih · Kademe 04 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Tarih** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Tarih araştırmalarında metodoloji ve bitirme projesi, birincil arşiv belgelerinin dış ve iç tenkidiyle (kaynak doğrulama, tarihlendirme, müellif ve amaç analizi) başlar; ancak iktisat, maliye ve nüfus tarihi gibi alanlarda nicel serilerin doğru okunmasını da gerektirir. Arşivde bulunan bir bütçe defterindeki, maaş bordrosundaki veya gümrük tahririndeki nominal para rakamlarını enflasyon veya hububat/gümüş karşılığına indirgemeden dönemler arası karşılaştırmak ciddi bir anakronizm ve yorum hatası doğurur.

Bu yöntemsel çerçevede tarihçi, nominal artış ile reel satın alma gücü artışını fiyat endeksi (TÜFE/deflator) kullanarak birbirinden ayırmalıdır. Ayrıca veri boşluklarını, ölçü-tartı birimi değişimlerini (okka, akçe, lira gibi) ve arşivdeki hayatta kalma yanlılığını (survivorship bias) açıkça belgelemek, akademik tarih yazımını popüler anlatılardan ayıran temel dürüstlük ölçütüdür.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Erken Cumhuriyet Dönemi Bütçe Serisinde Nominal ve Reel Büyüme Analizi

Bir iktisat ve maliye tarihi bitirme tezinde incelenen kamu eğitim harcamaları bütçesi $1928$ yılında $200.0\text{ M TL}$ iken $1938$ yılında $260.0\text{ M TL}$ olarak arşiv kayıtlarında tespit edilmiştir. Aynı dönem için oluşturulan fiyat endeksi (baz yıl $1928 = 100.0$) $1938$ yılında $112.5$ düzeyindedir.

1. **Nominal büyüme oranı:**
$$g_{\text{nom}} = \left(\frac{260.0}{200.0} - 1\right) \times 100 = +\%30.0$$

2. **$1938$ bütçesinin $1928$ sabit fiyatlarıyla reel değeri:**
$$\text{Reel}_{1938} = \frac{260.0}{112.5 / 100.0} = \frac{260.0}{1.125} \approx 231.11\text{ M TL}$$

3. **Reel büyüme oranı:**
$$g_{\text{reel}} = \left(\frac{231.11}{200.0} - 1\right) \times 100 \approx +\%15.56$$

**Eleştirel Yorum:** Yalnızca nominal rakamlara bakan bir araştırmacı bütçenin $\%30.0$ arttığını iddia ederdi; oysa fiyat artışından arındırıldığında gerçek kaynak artışı yaklaşık yarısı kadardır ($\%15.56$). Daha derin bir analiz için ayrıca aynı on yılda artan okul/öğrenci sayısına bölünerek *öğrenci başına reel harcama* incelenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tarihsel Fiyat ve Bütçe Serilerini Deflate Etmeden Doğrudan Karşılaştırmak:** Para biriminin satın alma gücü ve sikke/tağşiş ayarları sürekli değiştiğinden nominal sayılar gerçek refah veya devlet kapasitesi artışını göstermez.
2. **Arşivdeki Tek Bir Resmi Belgeyi Mutlak ve Tarafsız Gerçeklik Kabul Etmek:** Vergi beyanları eksik bildirim içerebilir, resmi raporlar propaganda amacı taşıyabilir; farklı türde kaynakların (karşı-belge) çapraz kontrolü şarttır.
3. **Günümüz Kavramlarını ve Değer Yargılarını Geçmiş Toplumlara Yüklemek (Anakronizm):** Bir 17. yüzyıl kurumunu modern ulus-devlet veya serbest piyasa kategorileriyle yargılamak tarihsel bağlamın anlaşılmasını engeller.

---

## 7. Öz Değerlendirme Soruları

1. Eğer 1928–1938 döneminde fiyat endeksi 112.5 yerine 130.0 olsaydı reel bütçe büyümesi yüzde kaç olurdu?
   *İpucu: $260.0 / 1.30 = 200.0$ M TL çıktığından reel büyümenin tam %0.0 olduğunu gözlemleyin.*
2. Birincil kaynak ile ikincil kaynak arasındaki ayrım aynı belge için araştırma sorusuna göre nasıl değişebilir?
   *İpucu: Bir 19. yüzyıl tarih kitabının o dönem olayları için ikincil, 19. yüzyıl tarih yazımı düşüncesi içinse birincil kaynak olduğunu açıklayın.*
3. Osmanlı veya Cumhuriyet dönemi bütçe kalemlerinde 'kişi başına' normalizasyon yapmamanın doğuracağı yorum hatası nedir?
   *İpucu: Nüfus veya sınır değişimlerinin toplam bütçe rakamlarını yapısal olarak büyütüp küçültmesini tartışın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **J. W. Creswell & J. D. Creswell** — *Research Design*: Nitel, nicel ve karma araştırma metodolojisi.
- **İbn-i Haldun** — *Mukaddime*: Tarih, toplum ve medeniyet analizinin klasiği.
- **E. H. Carr** — *What Is History?*: Tarih yazımı ve kaynak eleştirisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
