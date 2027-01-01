[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Savunma Yönetimi ve Lojistik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Savunma Yönetimi ve Lojistik · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Savunma Yönetimi ve Lojistik** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Savunma Yönetimi ve Lojistik, NATO STANAG lojistik sınıflandırmaları (Sınıf I–V) ve tedarik zinciri sürekliliği ilkeleri doğrultusunda harekât kabiliyetinin en kritik sürdürülebilirlik unsurunu oluşturur. Askeri literatürde sıkça vurgulandığı gibi amatörler taktik, profesyoneller ise lojistik konuşur; bir platformun mühimmat, yakıt ve yedek parça erişimi (operasyonel hazırlık oranı) kesilirse en gelişmiş teknoloji dahi sahada işlevsiz kalır.

Kademe 06 standartlar ve yönetim rehberi, stok kararlarını keyfi depo şişirmesinden çıkarıp Ekonomik Sipariş Miktarı (EOQ) optimizasyonuna bağlar. Ancak barış zamanı maliyet minimizasyonu ile kriz zamanı tedarik kesintisi riski birbirine karıştırılmamalıdır; EOQ optimal parti büyüklüğünü verirken emniyet stoğu belirsiz talep sıçramalarına karşı sigorta görevi görür.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Savunma Yedek Parça Deposunda Ekonomik Sipariş Miktarı (EOQ) Analizi

Bir bakım ikmal merkezinde kritik bir aviyonik modülün yıllık düzenli talebi $D = 1{,}200\,\text{adet}$, her siparişin idari ve taşıma maliyeti $S = 400\,\text{USD}$ ve birim başına yıllık elde tutma (depolama, sermaye, eskime) maliyeti $H = 24\,\text{USD/adet}$'tir.

1. **Optimal sipariş miktarı (EOQ):**
$$EOQ = \sqrt{\frac{2DS}{H}} = \sqrt{\frac{2 \times 1{,}200 \times 400}{24}} = \sqrt{\frac{960{,}000}{24}} = \sqrt{40{,}000} = 200\,\text{adet}$$
2. **Yıllık sipariş sayısı ve çevrim:**
$$N = \frac{D}{EOQ} = \frac{1{,}200}{200} = 6\text{ sipariş/yıl} \quad (\text{her } 2\text{ ayda bir})$$
3. **Toplam yıllık stok yönetim maliyeti ($TC$):**
- Yıllık sipariş maliyeti: $6 \times 400 = 2{,}400\,\text{USD}$.
- Yıllık elde tutma maliyeti (ortalama stok $EOQ/2 = 100$): $100 \times 24 = 2{,}400\,\text{USD}$.
$$TC = 2{,}400 + 2{,}400 = 4{,}800\,\text{USD}$$
Optimum noktada sipariş maliyeti ile elde tutma maliyeti birbirine tam eşittir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **EOQ Her Koşulda Savaş ve Kriz Stokunu da Garanti Eder:** Klasik EOQ sabit talep ve sıfır tedarik belirsizliği varsayar; çatışma koşullarında ayrıca stratejik emniyet stoğu ve çoklu tedarikçi şarttır.
2. **Toplu Tek Seferlik Alım Her Zaman En Ekonomik Yöntemdir:** Yıllık $1{,}200$ adedi tek seferde almak sipariş maliyetini 400 USD'ye düşürürken elde tutma maliyetini $600 \times 24 = 14{,}400\,\text{USD}$'ye fırlatır.
3. **Lojistik Sadece Kamyon ve Depo Yönetimi İşi Sayılır:** NATO standartlarında konfigürasyon yönetimi, NATO Stok Numarası (NSN) kodlaması ve soğuk zincir/ömürlü malzeme takibi doğrudan görev hazırlığını belirler.

---

## 6. Öz Değerlendirme Soruları

1. Yıllık talep 1.200 adetten 300 adede düşerse yeni EOQ değeri ve yıllık toplam maliyet kaç olur?
   *İpucu: Karekök bağıntısı nedeniyle talebin dörtte bire inmesinin EOQ'yu yarıya düşürdüğünü hesaplayın.*
2. Maliyetten tasarruf için 200 yerine 400'lük partiler halinde sipariş verilirse toplam yıllık maliyet $TC$ nasıl değişir?
   *İpucu: 3 sipariş × 400 + 200 ortalama stok × 24 toplamını bularak optimal 4.800 USD ile kıyaslayın.*
3. Bir kritik yedek parçanın yurt dışı tedarik süresi 4 aydan 9 aya uzarsa emniyet stoğu politikası nasıl güncellenmelidir?
   *İpucu: Tedarik süresi (lead time) ve varyansının yeniden sipariş noktasını (ROP) nasıl yukarı çektiğini açıklayın.*

---

## 7. Savunma Yönetimi ve Lojistik Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
