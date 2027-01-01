[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Otomotiv Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Otomotiv Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Otomotiv Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Otomotiv mühendisliğinde ürün pazara sunulmadan önce UNECE tip onay yönetmelikleri, emisyon çevrimleri (WLTP/RDE), çarpışma güvenliği (Euro NCAP) ve gömülü elektronik güvenlik standartlarından geçmek zorundadır. Özellikle elektrikli ve sürüş destekli araçlarla birlikte ISO 26262 fonksiyonel güvenlik standardı ve ISO/SAE 21434 siber güvenlik çerçevesi, mekanik tasarım kadar yazılım ve donanım mimarisinin merkezine yerleşmiştir.

Sertifikasyon başarısı, ürünün sonundaki araç testine bırakılamaz; V-modeli boyunca gereksinimlerden doğrulama testlerine kadar çift yönlü izlenebilirlik kurulmalıdır. ASIL (Automotive Safety Integrity Level) sınıflandırması, her tehlikeli olayın maruziyet, şiddet ve kontrol edilebilirlik parametreleriyle riskini nicelleştirerek mimari yedeklilik ve arıza kapsama hedeflerini belirler.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Teknik Resim / Tolerans** | **ISO 1101 / ASME Y14.5** | ISO / ASME | Geometrik boyutlandırma ve toleranslandırma standardı. |
| **Basınçlı Kaplar** | **ASME BPVC / PED 2014/68/EU** | ASME / AB | Basınçlı sistem tasarım, test ve belgelendirme. |
| **Kalite Yönetimi** | **ISO 9001 / IATF 16949** | ISO / IATF | Genel ve otomotiv üretim kalite standardı. |
| **Makine Emniyeti** | **ISO 12100 / 2006/42/EC** | ISO / AB | Risk değerlendirme ve güvenli makine tasarımı. |
| **Kaynaklı İmalat** | **ISO 3834 / EN 1090** | ISO / CEN | Metalik yapı ve kaynak kalite yeterlilikleri. |
| **Enerji / Termal** | **ASHRAE 90.1 / ISO 50001** | ASHRAE / ISO | Isıl sistem verimliliği ve enerji yönetimi. |

---

## 2. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Statik, Dinamik ve Mukavemet (%30):** Denge, gerilme analizi, yorulma ve burkulma.
2. **Termodinamik ve Isı Transferi (%25):** Çevrim analizi, ısı değiştiriciler ve verimlilik.
3. **Akışkanlar Mekaniği (%20):** Basınç kayıpları, pompa/türbin seçimi ve akış rejimleri.
4. **Tasarım, Malzeme ve İmalat (%25):** GD&T, makine elemanları, DfMA ve emniyet standartları.

---

## 3. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Parametrik 3B CAD Montajı:** Tam tanımlı teknik resimler ve tolerans yığın (stack-up) analizi.
- [ ] **FEA / CFD Doğrulama Raporu:** Ağ yakınsama çalışması ve güvenlik katsayısı özeti.
- [ ] **Termal / Akış Hesap Notları:** Tekrarlanabilir Python/MATLAB boyutlandırma defteri.
- [ ] **Üretim Planı & Malzeme Dosyası:** Maliyet, işlenebilirlik ve çevresel etki karşılaştırması.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: ISO 26262 Kapsamında Fren Kontrol ECU İçin ASIL D ve SPFM Hesabı

Yüksek hızlı otoyolda istemsiz frenleme kaybı tehlikesine yönelik Tehlike Analizi ve Risk Değerlendirmesinde (HARA); şiddet $S3$ (yaşamı tehdit eden yaralanma), maruziyet $E4$ (yüksek olasılık) ve kontrol edilebilirlik $C3$ (kontrolü zor) belirlenmiştir. Bu bileşim en katı düzey olan **ASIL D** gereksinimini doğurur.

ASIL D için donanım rastgele arıza hedefleri: $\text{PMHF} < 10^{-8}\text{ saat}^{-1}$ ($< 10\text{ FIT}$), Tek Nokta Arıza Metriği $\text{SPFM} \ge \%99$ ve Gizli Arıza Metriği $\text{LFM} \ge \%90$'dır. Bir fren ECU tasarımında güvenlikle ilgili toplam bileşen arıza oranı $\lambda_{\text{SR}} = 250\text{ FIT}$ ($1\text{ FIT} = 10^{-9}\text{ saat}^{-1}$) ve tanı mekanizmasıyla yakalanamayan artık arıza $\lambda_{\text{RF}} = 2{,}0\text{ FIT}$ olsun. Güvenli arıza bulunmadığı varsayılırsa:

$$\text{SPFM} = 1 - \frac{\lambda_{\text{RF}}}{\lambda_{\text{SR}}} = 1 - \frac{2{,}0}{250} = 0{,}992 = 99{,}2\%$$

$\text{SPFM}$ hedefi aşsa da tek başına $2{,}0\text{ FIT}$ artık arıza, toplam $10\text{ FIT}$'lik ASIL D PMHF bütçesinin $\%20$'sini tükettiğinden çoklu nokta arızalar da sıkı biçimde denetlenmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **ASIL D seviyesini yalnızca yazılım test sayısını artırarak sağlayabileceğini sanmak:** ASIL D hem sistematik geliştirme süreçlerini hem de kilitli çift çekirdek (lockstep) gibi donanım yedekliliği ve kantitatif FIT hedeflerini birlikte zorunlu kılar.
2. **Laboratuvar içi tip onay testini gerçek yol koşullarının birebir eşdeğeri kabul etmek:** Bu yüzden WLTP laboratuvar çevrimi yanında gerçek sürüş emisyonları (RDE) testiyle çevre sıcaklığı, eğim ve trafik değişkenliği ayrıca doğrulanır.
3. **Fonksiyonel güvenliği araç siber güvenliğiyle aynı kapsamda görmek:** ISO 26262 kaza ve rastgele arızalara, ISO/SAE 21434 ise kasıtlı saldırı ve yetkisiz erişime odaklanır; ikisi birbirini tamamlar.

---

## 6. Öz Değerlendirme Soruları

1. Eğer aynı ECU'da tanı kapsaması düşüp $\lambda_{\text{RF}} = 4{,}0\text{ FIT}$ olursa ASIL D SPFM şartı sağlanır mı?
   *İpucu: $1 - 4/250 = 0{,}984 = 98{,}4\% < 99\%$ olduğundan şart sağlanmaz; ek watchdog, CRC veya kanal yedekliliği gerekir.*
2. Sertifikasyon sürecinde V-modelinin sol ve sağ kolları arasındaki çift yönlü izlenebilirlik neden kritik kabul edilir?
   *İpucu: Her güvenlik gereksiniminin en az bir tasarım öğesine ve test vakasına bağlandığını kanıtlayarak kapsanmamış tehlike kalmamasını sağlar.*
3. Bataryalı elektrikli araçlarda UNECE R100 yönetmeliği hangi temel güvenlik başlıklarını denetler?
   *İpucu: Yüksek gerilim yalıtım direnci, çarpışma sonrası elektriksel güvenlik, termal kaçak koruması ve batarya paketinin mekanik/elektriksel testleri kapsanır.*

---

## 7. Otomotiv Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
