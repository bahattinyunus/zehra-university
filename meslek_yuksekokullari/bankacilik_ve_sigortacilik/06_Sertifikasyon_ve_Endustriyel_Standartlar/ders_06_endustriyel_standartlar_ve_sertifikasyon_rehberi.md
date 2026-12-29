[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Bankacılık ve Sigortacılık: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Bankacılık ve Sigortacılık · Kademe 06 Ders ve Uygulama Modülü*

> *“Düzen, doğru kayıt ve adil uygulama; kurumların güvenilirliğini inşa eden sessiz güçtür.” — **Ahi Evran***

Bu modül, **Bankacılık ve Sigortacılık** önlisans programındaki finansal okuryazarlık, kredi/risk analizi, poliçe ve hasar yönetimi, uyum (compliance) ve müşteri danışmanlığı birikimini; ulusal düzenleyici kurumların lisanslarına, küresel finans standartlarına ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Lisans / Mevzuat | Yetkili Kurum | Kapsam, Geçerlilik ve Sektörel Değer |
| :--- | :--- | :--- | :--- |
| **Sigorta Teknik Personel Lisansı** | **SEGEM Teknik Personel Yeterlilik Sertifikası** | SEGEM / SEDDK | Banka sigortacılığı (bankasürans) ve acentelerde poliçe tanzimi ve satışı için yasal zorunluluk (5684 sayılı Sigortacılık Kanunu). |
| **Sermaye Piyasası Lisansları** | **SPL Düzey 1 / Düzey 2 / Düzey 3 & Türev Araçlar** | SPL / SPK | Yatırım fonu, hisse senedi, tahvil/bono ve türev ürün danışmanlığı/operasyonu için ulusal mesleki lisans (yenileme eğitimli). |
| **Bankacılık Mevzuatı ve Risk** | **5411 Sayılı Bankacılık Kanunu & Basel III** | BDDK / BCBS | Sermaye yeterliliği rasyosu (SYR asgari %8; Türkiye hedef oranı %12), likidite karşılama oranı (LCR) ve kredi riski ölçümü. |
| **Suç Gelirlerinin Aklanmasını Önleme** | **5549 Sayılı Kanun / MASAK (KYC, CDD, STR)** | MASAK / FATF | Müşterini tanı (KYC), kimlik tespiti, şüpheli işlem bildirimi (STR) ve yaptırım listesi taraması uyumu. |
| **Kartlı Ödeme ve Bilgi Güvenliği** | **PCI DSS v4.0 & TS EN ISO/IEC 27001** | PCI SSC / ISO | Kart verisi güvenliği, şifreleme, erişim kontrolü ve siber dolandırıcılık (fraud) önleme standartları. |
| **Kişisel Veri ve Tüketici Hakları** | **6698 Sayılı KVKK & Finansal Tüketici Yönetmeliği** | KVKK / BDDK | Açık rıza, aydınlatma metni, kredi/sigorta sözleşmesi öncesi bilgilendirme formu ve cayma hakları. |
| **Finansal Raporlama** | **TFRS 9 / TFRS 17 & UFRS** | KGK / IASB | Beklenen kredi zararı (TFRS 9) ve sigorta sözleşmeleri muhasebesi (TFRS 17) temel ilkeleri. |
| **Bireysel Emeklilik Aracılığı** | **BES Aracıları (e-BEAS) Lisansı** | EGM | Bireysel emeklilik sözleşmesi ve devlet katkısı süreçlerinde yasal satış/danışmanlık belgesi. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Yol Haritası

Banka gişe/müşteri temsilciliği, kredi operasyon, sigorta acenteleri, hasar dosya yöneticiliği ve banka-sigorta satış ekipleri için çalışma planı:

1. **Bankacılık Ürünleri, Mevzuat ve Kredi Analizi (%30):** 5411 sayılı Kanun, mevduat/katılım hesabı, kredi tahsis 5C kriterleri (Character, Capacity, Capital, Collateral, Conditions), faiz/vergi (KKDF/BSMV) ve çek-senet kambiyo hukuku.
2. **Sigorta Tekniği, Poliçe ve Hasar Yönetimi (%25):** 5684 sayılı Kanun, TTK sigorta hükümleri, zorunlu sigortalar (DASK, Trafik), kasko/sağlık/yangın klozları, rücu, muafiyet ve eksik sigorta hesabı.
3. **Uyum, MASAK, KVKK ve Etik (%25):** KYC/CDD süreçleri, şüpheli işlem göstergeleri, bilgi güvenliği, tüketici şikâyet yönetimi ve etik satış (mis-selling önleme).
4. **Sermaye Piyasaları, BES ve Finans Matematiği (%20):** Basit/bileşik faiz, efektif faiz, tahvil getirisi, enflasyondan arındırılmış reel getiri, BES devlet katkısı ve SPL Düzey 1 temelleri.

---

## 3. Uygulamalı Hesaplama: Eksik Sigorta ve Basel Sermaye Yeterliliği

### A. Sigortada Eksik Sigorta (Nispi Tazminat) Hesabı
**Senaryo:** Gerçek rayiç değeri **2.000.000 TL** olan bir ticari depo, poliçede **1.500.000 TL** sigorta bedeli ile yangına karşı teminat altına alınmıştır. Depoda **600.000 TL** tutarında hasar meydana gelmiştir (poliçede muafiyet yoktur ve yeni değer/eksik sigorta feragati klozu yoktur). Ödenecek tazminatı hesaplayınız.

**Çözüm:**
$$\text{Tazminat} = \text{Hasar} \times \dfrac{\text{Sigorta Bedeli}}{\text{Sigorta Değeri (Rayiç)}} = 600.000 \times \dfrac{1.500.000}{2.000.000} = 600.000 \times 0,75 = \mathbf{450.000\text{ TL}}$$
- **Yorum:** Sigorta bedeli gerçek değerin %75’i olduğu için hasarın da **%75’i** ödenir; kalan 150.000 TL sigortalının üzerinde kalır.

### B. Banka Sermaye Yeterliliği Rasyosu (SYR) Kontrolü
**Senaryo:** Bir bankanın toplam özkaynağı **24 milyar TL**, risk ağırlıklı varlıkları (kredi + piyasa + operasyonel risk) **160 milyar TL**’dir.
$$\text{SYR} = \dfrac{24}{160} \times 100 = \mathbf{\%15,0}$$
- **Değerlendirme:** Uluslararası Basel III asgari sınırı (%8) ve Türkiye’deki yaygın ihtiyati hedef eşiğin (%12) üzerinde olup sağlıklı sermaye tamponuna işaret eder.

### C. Müşteri İşlem ve KYC Hızlı Kontrol Listesi
- [ ] Kimlik tespiti ve güncel adres/iletişim doğrulaması MASAK kapsamında tamamlandı.
- [ ] İşlem tutarı müşterinin beyan ettiği gelir/profil ile tutarlı; şüpheli işlem göstergesi yok.
- [ ] Sözleşme öncesi bilgilendirme formu (KKDF, BSMV, efektif yıllık maliyet / teminat-istisna) imzalatıldı.
- [ ] KVKK aydınlatma metni ve ticari elektronik ileti onayı ayrı ayrı alındı.

---

## 4. Profesyonel Portfolyo ve Belgelendirme Kontrol Listesi

- [ ] **Kredi Geri Ödeme ve Maliyet Tablosu:** Eşit taksitli (annuite) kredi, KKDF, BSMV ve yıllık maliyet oranı hesaplı Excel/Calc şablonu.
- [ ] **Sigorta Poliçe Karşılaştırma Matrisi:** İki farklı kasko/konut teklifini teminat, muafiyet, ikame araç ve istisnalar bazında kıyaslayan rapor.
- [ ] **MASAK / KVKK Kontrol Formu:** Yeni müşteri kabulü (KYC) için risk skorlama ve belge kontrol listesi.
- [ ] **Sertifika Takvimi:** SEGEM, e-BEAS, SPL Düzey 1 ve TBB/Bankacılık Akademisi eğitim planı.

---

## 5. Kariyer Merdiveni ve DGS Geçiş Seçenekleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Gişe / Operasyon Görevlisi, Sigorta Teknik Personeli, Çağrı Merkezi Uzmanı | İşlem yürütme, poliçe tanzimi, KYC doğrulama ve temel müşteri yönlendirmesi. |
| **Deneyimli (2–5 yıl)** | Müşteri İlişkileri Yöneticisi (Bireysel/KOBİ), Hasar Dosya Uzmanı | Portföy çapraz satışı, kredi değerlendirme, hasar ekspertiz koordinasyonu ve rücu takibi. |
| **Yönetici (5+ yıl)** | Şube Operasyon Müdürü, Bölge Satış/Acente Müdürü, Uyum Yöneticisi | Ekip hedefleri, iç denetim/BDDK-SEDDK uyumu, risk limitleri ve kârlılık yönetimi. |
| **DGS / Lisans Geçişi** | Bankacılık ve Sigortacılık, Finans ve Bankacılık, İktisat, İşletme, Aktüerya | ÖSYM DGS ile lisans tamamlama (güncel kılavuz esastır). |

---

## 6. Öz Değerlendirme Soruları

1. **SEGEM** ve **SPL** belgeleri sırasıyla hangi sektörlerde yasal yetkilendirme sağlar?
   - *Yanıt İpucu:* SEGEM sigortacılık teknik personel yetkinliği; SPL ise sermaye piyasası araçları ve yatırım hizmetleri lisanslaması sağlar.
2. **MASAK** kapsamında **KYC** ve **STR** kısaltmalarının açılımı ve bankadaki görevi nedir?
   - *Yanıt İpucu:* KYC (*Know Your Customer* — Müşterini Tanı) kimlik ve risk profili doğrulaması; STR (*Suspicious Transaction Report* — Şüpheli İşlem Bildirimi) ise olağan dışı/aklama şüphesi taşıyan işlemlerin bildirilmesidir.
3. Sigortada **muafiyet** (tenzili/entegrel) ile **eksik sigorta** arasındaki fark nedir?
   - *Yanıt İpucu:* Muafiyet poliçede önceden anlaşılan kesinti/katılım payıdır; eksik sigorta ise sigorta bedelinin gerçek rayiç değerin altında belirlenmesi nedeniyle tazminatın oransal düşürülmesidir.
4. Bankacılıkta **kredi tahsisinde 5C** kriterleri nelerdir?
   - *Yanıt İpucu:* Character (Karakter/itibar), Capacity (Ödeme kapasitesi), Capital (Özsermaye), Collateral (Teminat), Conditions (Ekonomik/sektörel koşullar).
5. **PCI DSS** standardı finans kuruluşlarında hangi verinin korunmasına odaklanır?
   - *Yanıt İpucu:* Ödeme kartı hamili verilerinin (PAN, son kullanma tarihi, CVV saklamama, şifreleme ve erişim kontrolü) güvenliğine odaklanır.

---

## Kaynakça

- T.C. Mevzuat Bilgi Sistemi. *5411 Sayılı Bankacılık Kanunu*, *5684 Sayılı Sigortacılık Kanunu*, *5549 Sayılı Suç Gelirlerinin Aklanmasının Önlenmesi Hakkında Kanun*.
- BDDK, SEDDK, MASAK, SPK, SEGEM, SPL ve EGM Resmî Mevzuat ve Sınav Kılavuzları.
- Basel Committee on Banking Supervision (BCBS). *Basel III Framework*.
- PCI Security Standards Council. *PCI DSS v4.0*.
- KGK. *TFRS 9 Finansal Araçlar* ve *TFRS 17 Sigorta Sözleşmeleri*.
