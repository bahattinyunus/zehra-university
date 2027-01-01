[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Bölgesel ve Ülke Araştırmaları: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Bölgesel ve Ülke Araştırmaları · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Bölgesel ve Ülke Araştırmaları** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Bölgesel ve Ülke Araştırmaları, uluslararası kuruluşların (OECD, Dünya Bankası, BM Kalkınma Programı) benimsediği karşılaştırmalı endeks standartları ve ISO 3166-1 ülke kodlama protokolleri üzerinden ülkeler arası sosyo-ekonomik farkları sistematik olarak ölçen bir analiz alanıdır. Farklı birimlerdeki göstergelerin (dolar cinsinden gelir, yüzde okuryazarlık, kurumsal şeffaflık skoru) tek bir bileşik endekste toplanabilmesi için normalizasyon (ölçek birleştirme) adımı zorunludur.

Kademe 06 sertifikasyon ve standartlar rehberi, öğrencinin ham istatistikleri doğrudan toplamama disiplinini edinmesini ve kullanılan normalizasyon yönteminin ülke sıralamalarını nasıl etkilediğini denetlemesini sağlar. Özellikle yüksek gelirli uç değerlerin (outlier) bulunduğu veri setlerinde doğrusal min-max ölçeklemesi orta gelirli ülkeleri yapay biçimde sıkıştırırken, İnsani Gelişme Endeksi'nin (HDI) gelir bileşeninde uyguladığı logaritmik dönüşüm azalan marjinal refah etkisini yakalar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **İnsancıl & Savaş Hukuku** | **Cenevre Sözleşmeleri** | ICRC | Silahlı çatışma hukuku ve sivillerin korunması. |
| **Deniz Hukuku** | **UNCLOS (1982)** | BM | Deniz yetki alanları, geçiş ve kaynak hakları. |
| **İnsan Hakları** | **AİHS / BM Sözleşmeleri** | AK / BM | Temel hak ve özgürlüklerin uluslararası koruması. |
| **Analitik Standart** | **ICD 203 (Analytic Tradecraft)** | ODNI | İstihbarat/analiz nesnellik ve belirsizlik ölçütleri. |
| **İyi Düzenleme** | **OECD Regulatory Policy** | OECD | Kamu politikası ve düzenleyici etki değerlendirmesi. |
| **Veri & Siber Uyum** | **KVKK / GDPR / Tallinn Manual** | AB / NATO CCDCOE | Veri koruma ve siber alanda uluslararası hukuk. |

---

## 2. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuram ve Normatif Temeller (%25):** Hukuk kaynakları, devlet kuramları ve ilkeler.
2. **Strateji ve Uluslararası Sistem (%25):** Aktör analizi, oyun teorisi ve kriz yönetimi.
3. **Analiz Metodolojisi ve OSINT (%25):** ACH, kaynak doğrulama ve önyargı kontrolü.
4. **Politika ve Müzakere (%25):** Vaka çözümü, hukuki görüş ve iletişim.

---

## 3. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Politika Brifingi (Policy Brief):** 1–2 sayfalık karar verici özeti ve seçenek analizi.
- [ ] **ACH Analiz Matrisi:** Hipotezler, kanıt ağırlıkları ve erken uyarı göstergeleri.
- [ ] **Hukuki / Antlaşma İncelemesi:** İçtihat ve normlar hiyerarşisi ışığında gerekçeli görüş.
- [ ] **Kriz Senaryosu Tatbikat Notu:** Çok aktörlü risk ve diplomasi stratejisi.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Ülke Karşılaştırmasında Min-Max ve Logaritmik Normalizasyon Farkı

Üç ülkenin kişi başına yıllık GSYH (satın alma gücü paritesi) verileri sırasıyla Ülke A: $12{,}000\,\text{USD}$, Ülke B: $24{,}000\,\text{USD}$ ve Ülke C: $48{,}000\,\text{USD}$ olarak raporlanmıştır. Her iki ardışık adım geliri tam iki katına çıkarmaktadır.

1. **Doğrusal Min-Max normalizasyonu ($x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$):**
- Ülke A: $\frac{12{,}000 - 12{,}000}{36{,}000} = 0{,}000$
- Ülke B: $\frac{24{,}000 - 12{,}000}{36{,}000} = 0{,}333$
- Ülke C: $\frac{48{,}000 - 12{,}000}{36{,}000} = 1{,}000$
2. **Logaritmik Min-Max normalizasyonu ($x_{\log}' = \frac{\ln x - \ln x_{\min}}{\ln x_{\max} - \ln x_{\min}}$):**
Doğal logaritma oranlar eşit olduğu için ($\ln 24/12 = \ln 48/24 = \ln 2$):
- Ülke A: $0{,}000$, Ülke B: $0{,}500$, Ülke C: $1{,}000$.
3. **Analitik yorum:** Doğrusal yöntemde B ülkesi C'nin üçte biri mesafede ($0{,}333$) görünürken, refah artışının oransal niteliğini yansıtan logaritmik ölçekte tam ortada ($0{,}500$) konumlanır. Kullanılan dönüşüm açıkça belgelenmeden politika raporu sunmak metodolojik hatadır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Farklı Birimli Göstergeler Doğrudan Ortalanabilir:** 48.000 USD gelir ile 0,85 şeffaflık skorunu doğrudan toplamak gelir değişkenine %99,99 gizli ağırlık yükler.
2. **Min-Max Skoru Sabit ve Evrensel Bir Puanlamadır:** Yeni bir yüksek uç değer ülke eklendiğinde $x_{\max}$ değişir ve diğer tüm ülkelerin normalize skorları geriye dönük olarak düşer.
3. **Yüksek Bileşik Endeks Alt Alanlardaki Krizleri Gösterir:** Aritmetik ortalama düşük eğitim skorunu yüksek petrol geliriyle örtebilir; bu yüzden BM geometrik ortalama kullanır.

---

## 6. Öz Değerlendirme Soruları

1. Dördüncü bir ülke (Ülke D: 84.000 USD) eklenseydi doğrusal Min-Max skorunda Ülke B (24.000 USD) 0,333'ten kaça düşerdi?
   *İpucu: Yeni paydanın $84{,}000 - 12{,}000 = 72{,}000$ olduğunu kullanarak $(24{,}000 - 12{,}000)/72{,}000$ oranını bulun.*
2. OECD ve UNDP gibi kurumların bileşik endekslerde ülke adları yerine ISO 3166-1 alpha-3 kodlarını kullanması veri kalitesini nasıl korur?
   *İpucu: Yazım farkları (ör. Turkey/Türkiye) ve dil değişimlerinden kaynaklanan eşleştirme hatalarını açıklayın.*
3. Aritmetik ortalama yerine geometrik ortalama kullanıldığında bir alt göstergenin sıfıra yaklaşması bileşik endeksi nasıl etkiler?
   *İpucu: Çarpımsal yapıda telafi edilemezlik (non-substitutability) özelliğini tartışın.*

---

## 7. Bölgesel ve Ülke Araştırmaları Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
