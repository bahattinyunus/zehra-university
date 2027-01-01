[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Coğrafya: Araştırma Metodolojisi ve Bitirme Projesi
### *Coğrafya · Kademe 04 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Coğrafya** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Coğrafya araştırmaları ve bitirme projeleri, mekânsal örüntüleri betimlemenin ötesine geçerek fiziksel çevre süreçleri ile insan faaliyetleri arasındaki etkileşimi CBS (Coğrafi Bilgi Sistemleri), uzaktan algılama ve nicel saha modelleriyle analiz etmeyi gerektirir. Havza planlaması, arazi kullanımı değişimi veya doğal afet risk haritalaması gibi çalışmalarda yalnızca nitel "erozyon yüksek" ifadesi bilimsel karar üretmek için yetersizdir.

Bu alanda uluslararası kabul gören temel nicel modellerden biri Evrensel Toprak Kaybı Denklemi'dir (USLE/RUSLE: $A = R \cdot K \cdot L \cdot S \cdot C \cdot P$). Her faktörün (yağış aşındırıcılığı, toprak duyarlılığı, eğim uzunluğu/dikliği, bitki örtüsü ve koruma önlemi) yerel iklim/CBS katmanlarından türetilmesi ve duyarlılık analiziyle koruma senaryolarının kıyaslanması, bitirme çalışmasını uygulamaya dönük bir çevre yönetimi aracına dönüştürür.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Yarı Kurak Bir Tarım Havzasında USLE Toprak Kaybı ve Teraslama Senaryo Analizi

Bir coğrafya bitirme projesinde incelenen eğimli tarım parselinde yağış aşındırıcılık faktörü $R = 250\text{ MJ}\cdot\text{mm/(ha}\cdot\text{saat}\cdot\text{yıl)}$, toprak aşınabilirlik faktörü $K = 0.35\text{ t}\cdot\text{saat/(MJ}\cdot\text{mm)}$, topoğrafik faktör $LS = 1.80$ ve bitki örtüsü/ürün yönetimi faktörü $C = 0.40$ olarak belirlenmiştir. Mevcut durumda koruma önlemi uygulanmadığından $P_0 = 1.00$'dır.

1. **Mevcut yıllık toprak kaybı ($A_0$):**
$$A_0 = R \cdot K \cdot LS \cdot C \cdot P_0 = 250 \times 0.35 \times 1.80 \times 0.40 \times 1.00 = 63.0\text{ ton/(ha}\cdot\text{yıl)}$$

2. **Eşyükselti eğrilerine paralel sürüm ve teraslama senaryosu ($P_1 = 0.50$):**
$$A_1 = 63.0 \times 0.50 = 31.5\text{ ton/(ha}\cdot\text{yıl)}$$

**Eleştirel Yorum:** Sürdürülebilir toprak kaybı tolerans eşiği birçok bölgede $5$–$10\text{ ton/(ha}\cdot\text{yıl)}$ bandındadır; dolayısıyla mevcut $63.0\text{ ton}$ kayıp şiddetli arazi bozulmasına işaret eder. Teraslama kaybı yarıya indirse de tek başına yeterli değildir; ayrıca $C$ faktörünü düşüren örtü bitkisi ve anızlı ekimle birlikte uygulanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **USLE Modelinin Erozyonun Yanı Sıra Akarsu Biriktirmesini (Deposition) de Hesapladığını Sanmak:** USLE/RUSLE yalnızca yamaç yüzeyinde yerinden kopan brüt toprak kaybını tahmin eder; havza çıkışına ulaşan net sediment yükü için sediment iletim oranı gerekir.
2. **Farklı Projeksiyon ve Çözünürlükteki CBS Katmanlarını Dönüştürmeden Çarpmak:** Eğim (LS) değeri sayısal yükseklik modelinin piksel boyutuna çok duyarlıdır; kaba çözünürlük dik yamaçları düzleştirip erozyonu olduğundan az gösterir.
3. **Yüzde Eğim İle Derece Cinsinden Eğimi Aynı Değer Sanmak:** 45° eğim %100 eğime eşittir; CBS araçlarında eğim birimi kontrol edilmeden LS formülüne yazmak büyük ölçek hatası yaratır.

---

## 7. Öz Değerlendirme Soruları

1. Teraslamaya ($P=0.50$) ek olarak anızlı ekimle $C$ faktörü 0.40'tan 0.15'e düşürülürse yeni yıllık toprak kaybı kaç t/(ha·yıl) olur?
   *İpucu: $250 \times 0.35 \times 1.80 \times 0.15 \times 0.50$ çarpımını yaparak 10 t/ha tolerans eşiğiyle kıyaslayın.*
2. Yağış miktarı aynı kalsa bile kısa süreli sağanak şiddetinin artması $R$ faktörünü neden yükseltir?
   *İpucu: Yağmur damlalarının kinetik enerjisinin ve maksimum 30 dakikalık şiddetin ($I_{30}$) yüzey akışını büyütmesini açıklayın.*
3. CBS tabanlı bitirme tezinde uzaktan algılama verisiyle saha doğrulaması (ground truthing) yapmamanın metodolojik riski nedir?
   *İpucu: NDVI/arazi örtüsü sınıflandırmasındaki spektral karışıklık ve güncellik hatalarını tartışın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **J. W. Creswell & J. D. Creswell** — *Research Design*: Nitel, nicel ve karma araştırma metodolojisi.
- **İbn-i Haldun** — *Mukaddime*: Tarih, toplum ve medeniyet analizinin klasiği.
- **E. H. Carr** — *What Is History?*: Tarih yazımı ve kaynak eleştirisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
