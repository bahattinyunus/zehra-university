[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Makine Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Makine Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Makine Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Makine mühendisliğinde endüstriyel standartlar, özellikle basınçlı kaplar, enerji tesisleri, kaldırma ekipmanları ve dönen makinelerde can güvenliğini koruyan zorunlu mühendislik kurallarını tanımlar. ASME Boiler and Pressure Vessel Code (BPVC), Avrupa Birliği Basınçlı Ekipmanlar Direktifi (PED 2014/68/EU) ve EN 13445 gibi kodlar; malzeme seçimi, tasarım katsayıları, kaynak prosedür onayı (WPS/PQR) ve tahribatsız muayene oranlarını birbirine bağlar.

Bu çerçevede hesaplama doğruluğu tek başına sertifikasyon için yeterli değildir; malzeme test sertifikasının (EN 10204 3.1/3.2) izlenebilirliği, onaylı kaynakçı sertifikası ve hidrostatik basınç testi kayıtları bir arada değerlendirilir. Dolayısıyla makine mühendisi, mukavemet formüllerini kurumsal denetim ve güvenlik yönetmelikleriyle bütünleştirmek durumundadır.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: ASME Section VIII Div. 1'e Göre Silindirik Basınçlı Kap Et Kalınlığı Seçimi

İç tasarım basıncı $P = 2{,}0\text{ MPa}$, iç yarıçapı $R = 600\text{ mm}$ olan karbon çelik (SA-516 Gr 70) silindirik bir tankın izin verilen gerilmesi $S = 138\text{ MPa}$, kısmi radyografik muayeneye karşılık kaynak verim faktörü $E = 0{,}85$ ve korozyon payı $c = 2{,}0\text{ mm}$ olarak verilmiştir. ASME Section VIII Div. 1 (UG-27) çevresel gerilme formülüne göre gereken minimum et kalınlığı:

$$t = \frac{P R}{S E - 0{,}6 P} + c = \frac{2{,}0 \times 600}{(138 \times 0{,}85) - (0{,}6 \times 2{,}0)} + 2{,}0 = \frac{1200}{116{,}1} + 2{,}0 = 12{,}34\text{ mm}$$

Piyasada bulunan bir üst standart sac kalınlığı $t_{\text{nom}} = 14\text{ mm}$ seçildiğinde haddeleme negatif toleransı ve bükme incelmesi de emniyetli biçimde karşılanır. Eğer $\%100$ radyografik muayene yapılarak $E = 1{,}00$ alınsaydı kalınlık $10{,}77\text{ mm}$'ye düşebilecekti; burada malzeme tasarrufu ile NDT maliyeti arasında mühendislik ödünleşimi yapılmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **İzin verilen gerilme yerine doğrudan malzeme akma dayanımını kullanmak:** Basınçlı kap kodları $S$ değerine güvenlik katsayıları ve sıcaklık düşümünü zaten dahil etmiştir; doğrudan akma dayanımı kullanmak ağır emniyet ihlalidir.
2. **Hidrostatik testi tasarım hatasını telafi eden bir kontrol sanmak:** Hidrostatik test sızdırmazlık ve imalat bütünlüğünü doğrular; ancak yorulma ömrünü veya uzun dönem sürünme davranışını ölçmez.
3. **CE işaretlemesini yalnızca son montaj etiketleme işlemi olarak görmek:** PED kapsamında CE uygunluğu; risk analizi, teknik dosya, onaylanmış kuruluş denetimi ve üretim izlenebilirliğinin eksiksiz tamamlanmasını şart koşar.

---

## 6. Öz Değerlendirme Soruları

1. Aynı tankta $\%100$ radyografi ($E = 1{,}00$) tercih edilirse hangi maliyet kalemleri artar, hangileri azalır?
   *İpucu: NDT süresi ve muayene maliyeti artar; ancak sac kütlesi, kaynak dolgu miktarı, taşıma yükü ve muhtemelen ısıl işlem maliyeti azalır.*
2. EN 10204 3.1 ile 3.2 malzeme sertifikaları arasındaki kurumsal yetki farkı nedir?
   *İpucu: 3.1 sertifikası üreticinin bağımsız muayene bölümü tarafından, 3.2 ise buna ek olarak üçüncü taraf onaylanmış kuruluş/müşteri temsilcisi tarafından doğrulanır.*
3. Çalışma sıcaklığı $400\,^\circ\text{C}$ üzerine çıktığında neden ek olarak sürünme (creep) verisi kontrol edilmelidir?
   *İpucu: Yüksek sıcaklıkta malzemenin uzun süreli sabit gerilme altında zamanla kalıcı şekil değiştirmesi ve kopma riski, oda sıcaklığı akma kriterinin önüne geçer.*

---

## 7. Makine Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
