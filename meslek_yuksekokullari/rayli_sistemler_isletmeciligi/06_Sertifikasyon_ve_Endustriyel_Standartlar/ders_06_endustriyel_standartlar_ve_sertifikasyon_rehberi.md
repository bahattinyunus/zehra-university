[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Raylı Sistemler İşletmeciliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Raylı Sistemler İşletmeciliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler İşletmeciliği** ön lisans birikimini tren trafiği yönetimi, istasyon işletmeciliği, yük/yolcu lojistiği ve demiryolu emniyet yönetim sistemleri (EYS) alanında geçerli ulusal ve uluslararası standartlarla ilişkilendirir. Demiryolu ulaştırması serbestleşmesi (6461 sayılı Kanun) ile hem kamu işletmecileri hem de özel tren işletmecileri (DTİ) için belgelenmiş yeterlilik, sefer güvenliği ve tarife optimizasyonu doğrudan rekabet ve ruhsat koşulu hâline gelmiştir.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Demiryolu Emniyet Yönetimi** | **6461 Sayılı Kanun / CSM-RA (AB 402/2013)** | UDHM / ERA | Demiryolu serbestleşmesi, Emniyet Sertifikası (DTİ) ve Emniyet Yetkisi (Altyapı İşletmecisi), risk değerlendirme metodolojisi. |
| **Trafik & İşletme Yönetimi** | **ERA TSI OPE** | Avrupa Demiryolu Ajansı | İşletme ve trafik yönetimi karşılıklı işletilebilirlik şartnamesi; telsiz protokolleri, sefer belgeleri ve acil durum iletişimi. |
| **Tehlikeli Madde Taşımacılığı** | **RID Yönetmeliği** | OTIF / UAB | Demiryolu ile tehlikeli madde taşımacılığında sınıf etiketleme, vagon ayırma kuralları ve Güvenlik Danışmanı (TMGD) yetkisi (5 yıl). |
| **RAMS & İşletme Kalitesi** | **EN 50126 / ISO 9001** | CENELEC / ISO | Sefer dakiklik oranları (KPI), arıza etkilerinin azaltılması ve hizmet kalitesi denetimi. |
| **Mesleki Yeterlilik & Ehliyet** | **MYK Tren Teşkil / Hareket Memuru / Makinist Ehliyeti** | MYK / UAB | 2007/59/EC uyumlu tren sürücü ehliyeti ve ulusal yeterlilik belgeleri; periyodik psikoteknik ve sağlık muayenesi. |
| **İş Sağlığı ve Güvenliği** | **6331 Sayılı Kanun / ISO 45001** | ÇSGB / ISO | Manevra sahası güvenliği, tampondan geçiş yasakları, hemzemin geçit ve tahliye protokolleri. |
| **Çevre & Enerji Yönetimi** | **ISO 14001 / ISO 50001** | ISO | Rejeneratif frenleme enerjisi takibi, gürültü azaltımı ve demiryolu karbon ayak izi raporlaması. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **Trafik Mevzuatı, TSI OPE ve EYS (%30):** Trafik Cetveli (Sefer Emri), blok sistemleri (sabit/hareketli blok), tek hat/çift hat işletme kuralları, 6461 sayılı Kanun kapsamındaki işletmeci sorumlulukları.
2. **İstasyon, Manevra ve Yük İşlemleri (%25):** Gabari (loading gauge) kontrolü, dingil basıncı sınırları, tren fren yüzdesi hesabı, vagon bağlama-çözme güvenliği ve RID tehlikeli yük ayırma mesafeleri.
3. **Kapasite, Tarife ve Zaman Çizelgesi (%25):** Hat kapasitesi (UIC 406 sıkıştırma yöntemi), sefer aralığı (headway), çevrim süresi ve yolcu/yük doluluk yönetimi.
4. **Kriz, Acil Durum ve İletişim (%20):** Kaza-kırım raporlaması, GSM-R/telsiz acil çağrı prosedürleri, tünel tahliyesi ve psikoteknik/insan faktörleri (CRM).

---

## 3. Çözümlü Uygulamalı Vaka: UIC 406 Hat Kapasitesi ve Fren Yüzdesi Hesabı

**Senaryo:** Bir kentler arası çift hatlı koridorda görev yapan hareket ve tarife planlama sorumlusu, tek yöndeki yoğun saat (60 dakika) kapasitesini ve bir yük treninin fren yeterliliğini kontrol etmektedir.
- **Veri A (Hat Kapasitesi):** Hızlı trenler (YHT) ve bölgesel trenler arasında ortalama minimum takip aralığı (headway) $h = 4,5\text{ dakika}$ olarak belirlenmiştir. UIC 406 önerisine göre yoğun saatte güvenilir işletme için en fazla $\%75$ doluluk (sıkıştırma) uygulanmaktadır.
- **Veri B (Fren Ağırlığı):** Lokomotif dahil toplam tren ağırlığı $G = 1.400\text{ ton}$ olup, vagonların toplam fren ağırlığı $B = 980\text{ ton}$ olarak hesaplanmıştır. İlgili hat kesiminde asgari fren yüzdesi gereksinimi $\lambda_{\text{min}} = \%65$’tir.

**Çözüm:**
1. **Teorik ve Pratik Saatlik Hat Kapasitesi:**
   $$C_{\text{teorik}} = \frac{60}{h} = \frac{60}{4,5} \approx 13,33 \text{ tren/saat}$$
   $$C_{\text{pratik}} = C_{\text{teorik}} \times 0,75 = 13,33 \times 0,75 = 10 \text{ tren/saat/yön}$$
   Dolayısıyla dakikliği korumak için aynı yönde saatte en fazla 10 tren çizelgelenmelidir.
2. **Tren Fren Yüzdesi ($\lambda$):**
   $$\lambda = \frac{B}{G} \times 100 = \frac{980}{1.400} \times 100 = \%70$$
   Hesaplanan $\%70$ değeri, hat kesimi için gerekli $\%65$ minimum eşiğinden yüksek olduğundan trenin bu kesimde azami izin verilen hızda seyrine izin verilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Zaman-Mesafe Grafiği (Grafik Tarife):** 60 km’lik tek veya çift hatlı bir kesim için çizilmiş en az 1 örnek tren grafiği.
- [ ] **Tren Teşkil ve Fren Hesabı Formu:** Vagon ağırlıkları, dingil basıncı ve fren yüzdesi doğrulanmış 3 farklı yük treni föyü.
- [ ] **RID Tehlikeli Madde Kontrol Listesi:** Yükleme öncesi evrak, etiket ve vagon sızdırmazlık denetim şablonu.
- [ ] **Acil Durum İletişim Akış Kartı:** Kaza, katener kopması veya hemzemin geçit olayı için adım adım bildirim zinciri.
- [ ] **KPI Gösterge Tablosu:** Dakiklik (OTP), iptal oranı ve vagon devir süresini (turnaround time) izleyen Excel/Calc dosyası.

---

## 5. Raylı Sistemler İşletmeciliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Hareket Memuru Yrd. / Tren Teşkil / Dispeçer Yrd. | İstasyon kabul-sevk, vagon teşkil, yolcu güvenliği ve kayıt tutma. |
| **Deneyimli (2–5 yıl)** | Trafik Kontrolörü (CTC) / İstasyon Şefi Yrd. | Merkezden trafik yönetimi, sapma/gecikme telafisi ve manevra koordinasyonu. |
| **Lider (5+ yıl)** | İşletme / Trafik Müdürü / EYS Sorumlusu | Emniyet sertifikası denetimi, hat kapasite tahsisi, RID ve kriz yönetimi. |
| **DGS / İleri Kariyer** | Lojistik / Ulaştırma Mühendisi veya İşletme Yöneticisi | DGS ile lisans tamamlama; uluslararası koridor (Orta Koridor/TEN-T) planlaması. |

---

## 6. Öz Değerlendirme Soruları

1. **6461 sayılı Kanun** çerçevesinde Demiryolu Altyapı İşletmecisi ile Demiryolu Tren İşletmecisi (DTİ) arasındaki temel görev ve emniyet belgesi farklarını açıklayınız.
2. **ERA TSI OPE** standardının uluslararası tren işletmeciliğinde dil, telsiz ve acil durum mesajları açısından neden kritik olduğunu tartışınız.
3. **RID** kapsamında taşınan yanıcı sıvı (Sınıf 3) tank vagonları için manevra ve tren teşkilinde gözetilmesi gereken temel ayırma ve işaretleme kuralları nelerdir?
4. Minimum takip aralığı 3 dakika olan bir metro hattında $\%80$ işletme verimi hedefleniyorsa, **teorik ve pratik saatlik kapasite** kaç tren olur?
5. Toplam ağırlığı 1.800 ton olan bir trenin fren ağırlığı 1.080 ton ise fren yüzdesi kaçtır? Hat minimumu $\%65$ ise işletme memurunun alması gereken aksiyon nedir?

---

## Kaynakça

- T.C. Ulaştırma ve Altyapı Bakanlığı. *6461 Sayılı Türkiye Demiryolu Ulaştırmasının Serbestleştirilmesi Hakkında Kanun* ve *Demiryolu Emniyet Yönetmeliği*.
- Avrupa Birliği Demiryolu Ajansı (ERA). *Technical Specification for Interoperability relating to the Operation and Traffic Management Subsystem (TSI OPE)*.
- UIC (International Union of Railways). (2013). *UIC Code 406: Capacity* (2nd ed.). Paris: UIC.
- OTIF. *RID: Regulations concerning the International Carriage of Dangerous Goods by Rail*.
- Avrupa Komisyonu. *Commission Implementing Regulation (EU) No 402/2013 on the Common Safety Method for Risk Evaluation and Assessment (CSM-RA)*.
- Mesleki Yeterlilik Kurumu (MYK). *Tren Teşkil İşçisi ve Demiryolu Hareket/Trafik Ulusal Yeterlilikleri*.
