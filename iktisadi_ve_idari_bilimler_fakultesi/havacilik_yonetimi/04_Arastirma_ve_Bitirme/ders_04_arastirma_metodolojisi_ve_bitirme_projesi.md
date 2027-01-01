[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Havacılık Yönetimi: Araştırma Metodolojisi ve Bitirme Projesi
### *Havacılık Yönetimi · Kademe 04 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, **Havacılık Yönetimi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Havacılık yönetimi araştırmaları, yüksek sabit sermaye, sıkı emniyet düzenlemeleri ve düşük kâr marjları arasında çalışan bir endüstrinin birim ekonomisini ölçmeye dayanır. Küresel havayolu rekabetinde toplam gelir veya yolcu sayısı tek başına yanıltıcıdır; sektör standardı performans göstergeleri kapasiteye göre normalize edilmiş Arz Edilen Koltuk Kilometre (ASK), Ücretli Yolcu Kilometre (RPK), Doluluk Oranı (LF), birim gelir (RASK) ve birim maliyettir (CASK).

Bitirme projesi metodolojisinde bu metriklerin aynı uçuş çifti veya mevsimsel dönem içinde karşılaştırılması esastır. Başa baş doluluk oranı (Break-Even Load Factor - BELF), uçuşun kâra geçmesi için gerekli asgari koltuk satış yüzdesini göstererek rota planlama, dinamik fiyatlandırma (yield management) ve yakıt maliyet şoklarına karşı duyarlılık analizinin temel omurgasını oluşturur.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Çoklu Vaka Çalışması** | Farklı sektör performanslarının yapılandırılmış karşılaştırması. |
| **Anket ve Örgütsel Ölçüm** | Güvenilirlik (Cronbach $\alpha$) ve yapı geçerliliği analizleri. |
| **Karar Matrisi & Senaryo Planlama** | Belirsizlik altında alternatif stratejilerin ağırlıklı puanlaması. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Hibrit/uzaktan çalışma düzeninde verimlilik ve aidiyet dengesinin kurulması**
2. **Küresel tedarik zinciri bölgeselleşmesinde (nearshoring) maliyet optimizasyonu**
3. **Yapay zeka dönüşümünde iş modeli yenileme ve etik yönetişim**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Orta Menzil Bir Havayolu Rotasında RASK, CASK ve Başa Baş Doluluk Oranı (BELF)

Bir havayolu şirketi $d = 1200\text{ km}$ uzunluğundaki bir hatta $180$ koltuklu dar gövdeli uçakla sefer düzenlemektedir. Örnek uçuşta $153$ yolcu taşınmış, ortalama bilet ücreti (yan gelirler dahil) $2400\text{ TL}$ ve seferin toplam maliyeti (yakıt, ekip, slot, bakım payı, havalimanı ücretleri) $324\,000\text{ TL}$ olarak gerçekleşmiştir.

1. **Kapasite, talep ve doluluk oranı:**
$$\text{ASK} = 180 \times 1200 = 216\,000, \qquad \text{RPK} = 153 \times 1200 = 183\,600$$
$$\text{LF} = \frac{153}{180} = \%85.0$$

2. **Birim gelir (RASK), birim maliyet (CASK) ve yield:**
$$\text{Gelir} = 153 \times 2400 = 367\,200\text{ TL} \implies \text{RASK} = \frac{367\,200}{216\,000} = 1.700\text{ TL/ASK}$$
$$\text{CASK} = \frac{324\,000}{216\,000} = 1.500\text{ TL/ASK}, \qquad \text{Yield} = \frac{2400}{1200} = 2.000\text{ TL/RPK}$$

3. **Başa baş doluluk oranı (BELF):**
$$\text{BELF} = \frac{\text{CASK}}{\text{Yield}} = \frac{1.500}{2.000} = \%75.0$$

**Eleştirel Yorum:** Seferde $367\,200 - 324\,000 = 43\,200\text{ TL}$ kâr elde edilmiş ve $\%85$ doluluk oranı $\%75$ başa baş eşiğini $10$ puan aşmıştır. Ancak yakıt fiyatındaki bir sıçramayla CASK yükselir veya rekabetle ortalama bilet fiyatı düşerse kârlılık hızla eriyeceğinden rota yönetiminde yalnızca doluluk değil, yield de birlikte izlenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüksek Doluluk Oranının (LF > %90) Her Zaman Kârlı Sefer Anlamına Geldiğini Sanmak:** Uçak düşük fiyatlı promosyon biletlerle doldurulursa yield düşer ve BELF değerini aşarak yüksek dolulukta bile zarar edilebilir.
2. **RASK İle Yield Metriklerini Birbirinin Yerine Kullanmak:** Yield yalnızca satılan koltuk-kilometrelere (RPK) bölünürken, RASK boş koltukları da içeren toplam kapasiteye (ASK) bölünür; RASK = Yield × LF bağıntısı geçerlidir.
3. **Kısa Menzil ve Uzun Menzil CASK Değerlerini Düzeltmesiz Karşılaştırmak:** İniş-kalkış ücretleri ve yer hizmetleri sabit olduğundan kısa menzilli uçuşlarda kilometre başı maliyet (CASK) yapısal olarak daha yüksektir.

---

## 7. Öz Değerlendirme Soruları

1. Ortalama bilet ücreti rekabet nedeniyle 2400 TL'den 2000 TL'ye inerse (maliyet sabit) yeni BELF kaç olur?
   *İpucu: Yeni yield değerini (2000/1200 = 1.667 TL/RPK) hesaplayarak CASK/Yield oranını bulun.*
2. Aynı rotada koltuk kapasitesi 180'den 200'e çıkarılıp bilet sayısı 153'te kalsa LF ve RASK nasıl değişir?
   *İpucu: Toplam gelirin sabit kalıp ASK'nin 240 000'e çıktığını göz önünde bulundurun.*
3. Yan gelirlerin (bagaj, koltuk seçimi, yemek) toplam gelirdeki payının artması BELF eşiği üzerinde nasıl bir etki yaratır?
   *İpucu: Birim yolcu başına efektif geliri yükselterek başa baş doluluk eşiğini aşağı çekme mekanizmasını açıklayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Kotler & K. L. Keller** — *Marketing Management*: Modern pazarlama ve değer önerisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
