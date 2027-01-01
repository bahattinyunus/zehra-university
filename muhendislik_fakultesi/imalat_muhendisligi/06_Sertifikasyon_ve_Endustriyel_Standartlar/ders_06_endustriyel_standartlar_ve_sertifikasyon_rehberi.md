[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 İmalat Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *İmalat Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **İmalat Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

İmalat mühendisliğinde standartlar, parça geometrisinden kaynak kalitesine ve otomotiv seri üretim onayına (PPAP) kadar tedarik zincirinin ortak teknik dilini oluşturur. ASME Y14.5 ve ISO GPS (Geometrik Ürün Spesifikasyonları) toleranslama sistemleri tasarım amacını ölçülebilir kontrol kriterlerine dönüştürürken, ISO 9001 ve IATF 16949 çerçeveleri süreç değişkenliğinin istatistiksel olarak yönetilmesini şart koşar.

Kurumsal sertifikasyon süreçlerinde kritik ayrım, nihai ürün ayıklama (kalite kontrol) ile istatistiksel süreç kontrolü (kalite güvence) arasındadır. Üretim bandında tolerans dışı parçaların oluşmasını engelleyen yeterlilik indeksleri, ölçüm sistemi analizi (MSA / Gage R&R) ve hata türleri etkileri analizi (PFMEA), hem hurda maliyetlerini düşürür hem de havacılık (AS9100) veya otomotiv müşterilerine denetlenebilir güven sağlar.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: CNC Tornalama Hattında IATF 16949 Kapsamında $C_p$ ve $C_{pk}$ Yeterlilik Analizi

Bir şaft çapı için teknik resim şartnamesi $25{,}00 \pm 0{,}06\text{ mm}$ ($\text{USL} = 25{,}06\text{ mm}$, $\text{LSL} = 24{,}94\text{ mm}$) olarak tanımlanmıştır. Kararlı süreçten alınan alt grup ölçümlerinde ortalama $\bar{x} = 25{,}015\text{ mm}$ ve süreç içi standart sapma tahmini $\hat{\sigma} = 0{,}015\text{ mm}$ bulunmuştur. Potansiyel yeterlilik indeksi:

$$C_p = \frac{\text{USL} - \text{LSL}}{6\hat{\sigma}} = \frac{25{,}06 - 24{,}94}{6 \times 0{,}015} = \frac{0{,}12}{0{,}09} = 1{,}33$$

Gerçek merkezleme etkisini içeren indeks:

$$C_{pu} = \frac{25{,}06 - 25{,}015}{3 \times 0{,}015} = 1{,}00, \quad C_{pl} = \frac{25{,}015 - 24{,}94}{3 \times 0{,}015} = 1{,}67 \implies C_{pk} = \min(C_{pu}, C_{pl}) = 1{,}00$$

Süreç varyasyonu ($C_p = 1{,}33$) kabul edilebilir sınırda olsa da $0{,}015\text{ mm}$'lik ortalama kayması yüzünden $C_{pk} = 1{,}00$ kritik otomotiv eşiği ($1{,}33$) altındadır. Takım ofseti düzeltilerek ortalama hedef değere ($25{,}00\text{ mm}$) çekildiğinde donanım yatırımı gerektirmeden $C_{pk} = 1{,}33$ elde edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **$C_p$ değerinin yüksek olmasını sıfır hatalı üretim garantisi sanmak:** $C_p$ yalnızca dağılım genişliğini şartname genişliğine oranlar; süreç ortalaması sınıra kaymışsa yüksek hurda oranı ortaya çıkabilir.
2. **Kontrol dışı (özel nedenli) verilerle $C_{pk}$ hesaplamak:** Süreç istatistiksel olarak kararlı değilse $\hat{\sigma}$ tahmini güvenilir değildir; önce Xbar-R grafiğinde özel nedenler giderilmelidir.
3. **Ölçüm sistemi belirsizliğini göz ardı ederek makine revizyonuna gitmek:** Gage R&R oranı %30 üzerindeyse gözlenen değişkenliğin büyük kısmı parçadan değil operatör veya kumpastan kaynaklanır.

---

## 6. Öz Değerlendirme Soruları

1. Müşteri kritik karakteristik için başlangıç yeterliliğinde $P_{pk} \ge 1{,}67$ talep ettiğinde $C_{pk}$ ile $P_{pk}$ arasındaki temel fark nedir?
   *İpucu: $C_{pk}$ alt grup içi kısa dönem varyasyonu ($\hat{\sigma}_{\text{within}}$), $P_{pk}$ ise tüm verinin toplam uzun dönem standart sapmasını ($s_{\text{overall}}$) kullanır.*
2. Yukarıdaki örnekte takım ofseti düzeltildikten sonra bile $\hat{\sigma} = 0{,}015\text{ mm}$ kalırsa $C_{pk} = 1{,}67$ için hangi teknik iyileştirmeleri değerlendirirsiniz?
   *İpucu: Hedeflenen standart sapmayı ($0{,}06/(3 \times 1{,}67) = 0{,}012\text{ mm}$) hesaplayıp ısıl genleşme kontrolü, kesici uç ömrü yönetimi ve rijit fikstürleme seçeneklerini sıralayın.*
3. AS9100 ile ISO 9001 arasındaki en belirgin havacılık kaynaklı ek gereksinimler nelerdir?
   *İpucu: Konfigürasyon yönetimi, ilk ürün muayenesi (FAI / AS9102), sahte parça önleme ve operasyonel risk yönetimi öne çıkar.*

---

## 7. İmalat Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
