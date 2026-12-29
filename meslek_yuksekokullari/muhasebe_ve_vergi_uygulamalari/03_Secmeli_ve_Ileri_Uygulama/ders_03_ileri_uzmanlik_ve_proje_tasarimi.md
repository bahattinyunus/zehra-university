[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Muhasebe ve Vergi Uygulamaları: İleri Uzmanlık ve Proje Tasarımı
### *Muhasebe ve Vergi Uygulamaları · Kademe 03 Ders ve Uygulama Modülü*

> *“Düzen, doğru kayıt ve adil uygulama; kurumların güvenilirliğini inşa eden sessiz güçtür.” — **Ahi Evran***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Muhasebe ve Vergi Uygulamaları** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar. Kademe 03 düzeyinde öğrenci artık tekil yevmiye kaydı yapan bir uygulayıcı değil; Tekdüzen Hesap Planı (THP) doğrultusunda dönem sonu kapanışını kurgulayan, e-Dönüşüm (e-Fatura, e-Arşiv, e-Defter) uyumunu denetleyen, banka-cari-stok mutabakatlarını otomasyona bağlayan ve vergi takvimi riskini sıfırlayan bir finansal kontrol sistemi tasarlayıcısıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Mali Raporlama & Mutabakat** | Aylık mizan kontrolü, banka/POS/cari (BA-BS benzeri) mutabakat ve bilanço özeti | Uçtan uca dönem sonu kontrol dosyası ve finansal oran panosu |
| **Vergi Uyum & e-Dönüşüm** | KDV, Muhtasar-Prim, Geçici Vergi takvimi, tevkifat, e-Fatura/e-Defter arşivi | Yıllık vergi takvimi, beyanname öncesi doğrulama seti |
| **Maliyet, Bütçe & İç Kontrol** | Gider merkezi dağıtımı, nakit akış tahmini, kasa/stok sayım farkları | KOBİ bütçe-gerçekleşme sapma raporu ve iç kontrol yönergesi |
| **DGS & Lisans Tamamlama** | İşletme, Maliye, İktisat veya Muhasebe ve Finans Yönetimi lisansına geçiş | Konu bazlı DGS çalışma planı ve deneme takip matrisi |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Muhasebe ve Vergi Uygulamaları** projelerinde tek boyutlu optimizasyon (ör. yalnızca beyannameyi hızlı göndermek için belge doğrulamasını atlamak) ağır vergi cezalarına yol açar. Dört kısıt birlikte dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Aylık kapanış ve mutabakat süresi kısalırken hata oranı düşüyor mu? | Önce–sonra kapanış günü ölçümü ve mizan tutarlılık testi |
| **Güvenilirlik / Risk** | Beyanname gecikmesi, mükerrer fatura veya yanlış KDV oranı önleniyor mu? | Çapraz kontrol formülleri, çift kontrol listesi ve FMEA |
| **Maliyet / Kaynak** | Ceza/gecikme zammı riski, zaman ve yazılım maliyeti optimize ediliyor mu? | Maliyet-risk analizi ve açık/ticari araç kıyaslaması |
| **Etik / Sürdürülebilirlik** | VUK, TTK, 3568 sayılı Kanun ve KVKK saklama/gizlilik kurallarına uyuluyor mu? | Mevzuat uyum denetimi ve 5/10 yıllık arşiv planı |

### Temel Muhasebe Denkliği ve KDV/Likidite Kontrolleri
Her dönem sonu projesinde vazgeçilmez iki sayısal sağlama aracı şunlardır:

$$\text{Aktif (Varlıklar)} = \text{Pasif (Özkaynaklar + Yabancı Kaynaklar)}, \qquad \text{Cari Oran} = \frac{\text{Dönen Varlıklar}}{\text{Kısa Vadeli Yabancı Kaynaklar}}$$

KDV kontrolünde ise dönem sonu ödenecek/devreden denklemi her beyannameden önce hesap ekstresiyle karşılaştırılır:

$$\text{KDV Dengesi} = \text{Hesaplanan KDV (391)} - (\text{İndirilecek KDV (191)} + \text{Önceki Dönem Devreden KDV (190)})$$

---

## 3. Uygulamalı Proje Süreç Mimarisi

```mermaid
flowchart LR
    A["Belge Girişi & e-Dönüşüm Kontrol"] --> B["THP Yevmiye & Defter-i Kebir"]
    B --> C["Banka, Cari, Kasa & Stok Mutabakat"]
    C --> D["Mizan & KDV / Vergi Ön Kontrol"]
    D --> E["Bilanço, Gelir Tablosu & Oranlar"]
    E --> F["Beyanname, e-Defter Arşiv & Savunma"]
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Örnek veya anonimleştirilmiş KOBİ verisinin sektörü, vergi mükellefiyeti türü (bilanço/işletme esası), aylık belge hacmi ve hedef kapanış günü (ör. takip eden ayın 10. iş günü) tanımlanır.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki iş akışı (ör. manuel klasör/defter mutabakatı vs. şablonlaştırılmış Excel/LibreOffice Calc çapraz kontrol paneli) hız, hata yakalama ve maliyet açısından kıyaslanır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Örnek bir ayın fatura, banka ekstresi, bordro ve gider belgeleri üzerinden yevmiye kayıtları, mizan kontrolleri, KDV tablosu ve bilanço/gelir tablosu üretilir; en az üç yapay hata (mükerrer fatura, yanlış KDV oranı, kayıtsız banka masrafı) sisteme verilerek yakalanıp yakalanmadığı test edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Denetlenmiş mizan/bilanço seti, mutabakat tutanakları, yıllık vergi takvimi ve 1 sayfalık yönetici özeti sunulur.

---

## 5. Adım Adım Çözümlü Uygulama Vakası

**Vaka:** Bir ticaret işletmesinin (örnek %20 KDV oranıyla) Nisan ayı kapanış verileri şöyledir:
- Önceki aydan devreden KDV (`190`): **18.000 TL**
- Ay içi yurtiçi satışlar (KDV hariç): **400.000 TL**
- Ay içi mal ve hizmet alımları (KDV hariç, tamamı indirilebilir): **260.000 TL**
- Banka ekstresi dönem sonu bakiyesi **145.600 TL** iken işletmenin `102 Bankalar` hesabı **146.200 TL** görünmektedir. Aradaki farkın nedeni ay sonunda kesilen 600 TL'lik EFT/hesap işletim ücretinin muhasebeleştirilmemiş olmasıdır.
- Dönem sonu bilançosunda Dönen Varlıklar **680.000 TL**, Kısa Vadeli Yabancı Kaynaklar **400.000 TL**'dir.

**Adım 1 — KDV Hesabı ve Beyanname Ön Kontrolü:**
- Hesaplanan KDV (`391`): $400.000 \times 0{,}20 = 80.000\ \text{TL}$
- İndirilecek KDV (`191`): $260.000 \times 0{,}20 = 52.000\ \text{TL}$
- KDV dengesi:
$$80.000 - (52.000 + 18.000) = 10.000\ \text{TL Ödenecek KDV (360)}$$
*(Bu tutar ay sonu KDV tahakkuk kaydında `391` borç, `191` ve `190` alacak, kalan `10.000 TL` ise `360 Ödenecek Vergi ve Fonlar` alacak olarak kapatılır.)*

**Adım 2 — Banka Mutabakat Düzeltme Kaydı:**
Kayıt dışı 600 TL banka masrafı için düzeltme kaydı yapılır:
- **Borç:** `770 Genel Yönetim Giderleri` — 600 TL
- **Alacak:** `102 Bankalar` — 600 TL
Bu kayıt sonrası defter bakiyesi $146.200 - 600 = 145.600\ \text{TL}$ olarak banka ekstresiyle birebir eşitlenir.

**Adım 3 — Likidite Yorumu ve Yönetici Özeti:**
$$\text{Cari Oran} = \frac{680.000}{400.000} = 1{,}70$$
1,70 oranı işletmenin kısa vadeli borçlarını karşılama gücünün genel kabul gören sağlıklı bant (1,5–2,0) içinde olduğunu gösterir. Yönetici özetinde yalnızca kâr rakamı değil, ödenecek vergi nakit ihtiyacı ve mutabakat temizliği de vurgulanır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Mizan borç-alacak toplamları eşitse muhasebe hatasızdır."** Yanlıştır. Mizan eşitliği yalnızca aritmetik dengeyi gösterir; unutulmuş fatura, yanlış hesaba yazılmış gider, ters kayıt veya mükerrer giriş mizanı bozmadan ciddi raporlama hatası yaratır.
- **"Banka kârlı görünüyorsa işletme kârdadır."** Yanlıştır. Kâr (tahakkuk esası) ile nakit akışı farklı kavramlardır. Kredili satışla yüksek kâr gösteren bir işletme tahsilat yapamazsa nakit krizine girip vergisini ödeyemeyebilir.
- **"e-Fatura / e-Defter sistemi tüm muhasebe hatalarını otomatik engeller."** Yanlıştır. Sistem yalnızca şema ve teknik imzayı denetler; yanlış vergi oranı, kanunen kabul edilmeyen gider (KKEG) ayrımı veya hatalı amortisman kaydı mesleki bilgi gerektirir.
- **"Dönem sonu düzeltme kayıtları yalnızca yıl sonunda yapılır."** Yanlıştır. Aylık mutabakat ve kontrol yapılmayan işletmelerde yıl sonu hatalarının kök nedenine inmek hem çok maliyetli hem de ceza riski yüksek hâle gelir.

---

## 7. Öz Değerlendirme Soruları

1. **Mizan Kör Noktası:** 5.000 TL'lik bir elektrik faturasının yanlışlıkla `770` yerine `760` hesabına yazılması mizanın borç-alacak eşitliğini bozar mı? Gelir tablosuna etkisi nedir? *(İpucu: Hesap sınıfı ve faaliyet gider dağılımını düşünün.)*
2. **KDV Devri:** Yukarıdaki vakada satışlar 400.000 TL yerine 250.000 TL olsaydı ödenecek mi yoksa sonraki döneme devreden KDV mi oluşurdu? *(İpucu: $50.000 - (52.000 + 18.000)$ sonucunu yorumlayın.)*
3. **Mutabakat Önceliği:** Bir işletmenin 100 Kasa hesabında sürekli yüksek nakit bakiye görünmesi vergi incelemesinde ne tür bir risk oluşturur? *(İpucu: Belgesiz harcama veya adatlandırma riskini değerlendirin.)*
4. **İç Kontrol:** Faturayı onaylayan kişi, ödeme emrini veren kişi ve banka kaydını giren kişinin aynı personel olması hangi riski büyütür? *(İpucu: Görevler ayrılığı — segregation of duties — ilkesini açıklayın.)*
5. **Arşiv ve TTK/VUK:** Fiziksel veya elektronik ticari defter ve belgelerin yasal saklama sürelerini neden güvenli yedeklemeyle (3-2-1 kuralı) desteklemek gerekir? *(İpucu: Vergi inceleme ve zamanaşımı süreleri.)*

---

## 8. Önerilen İleri Araç Yığını

- **Ofis & Tablo:** `LibreOffice Writer/Calc`, `Excel/Sheets`, `PDF Araçları`
- **Takip & Arşiv:** `Notion`, `Google Calendar` (vergi takvimi), `Yerel 3-2-1 Yedekleme`
- **Mevzuat & Bilgi:** `mevzuat.gov.tr`, `Resmi Gazete`, `gib.gov.tr`, `Anki`

---

## Kaynakça

- **T.C. Mevzuat Sistemi** — *213 Sayılı Vergi Usul Kanunu (VUK), 6102 Sayılı TTK ve 3065 Sayılı KDV Kanunu*: Birincil yasal dayanaklar.
- **Gelir İdaresi Başkanlığı (GİB)** — *e-Fatura, e-Arşiv ve e-Defter Uygulama Kılavuzları*: Dijital uyumluluk standartları.
- **S. Örten, H. Kaval & A. Karapınar** — *Türkiye Muhasebe – Finansal Raporlama Standartları*: Tekdüzen Hesap Planı ve finansal tablo esasları.
- **C. Şenol / İ. Akdoğan & N. Sevilengül** — *Tekdüzen Muhasebe Sistemi Uygulaması*: Dönem içi ve dönem sonu işlemleri klasiği.
- **COSO** — *Internal Control — Integrated Framework*: Görevler ayrılığı ve finansal iç kontrol modeli.
