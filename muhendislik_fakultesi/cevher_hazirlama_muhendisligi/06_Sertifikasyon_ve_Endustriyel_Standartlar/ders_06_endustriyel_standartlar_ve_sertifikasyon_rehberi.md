[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Cevher Hazırlama Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Cevher Hazırlama Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Cevher Hazırlama Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Cevher hazırlama endüstrisi; küresel hammadde arz güvenliği, su geri kazanımı, enerji yoğun kırma-öğütme devreleri ve atık barajı emniyeti nedeniyle son derece sıkı uluslararası raporlama ve çevre standartlarına tabidir. JORC ve NI 43-101 kaynak raporlama kodları, ISO 14001 çevre yönetimi ve GISTM (Küresel Atık Yönetimi Standardı) günümüz tesislerinde finansman ve ruhsatlandırmanın ön koşuludur.

Bu kademede metalurjik verim, kütle dengesi uzlaştırması ve güvenli atık bertarafı yalnızca laboratuvar başarısı olarak değil, denetlenebilir kurumsal uyum çerçevesinde ele alınır.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Flotasyon Tesisinde Kütle Dengesi ve Metal Kazanım (Recovery) Denetimi

**Problem:** Bir bakır flotasyon devresinde besleme akışı $F = 100\ \text{t/sa}$ (tenör $f = \%1.0\ \text{Cu}$), konsantre akışı $C = 3.2\ \text{t/sa}$ (tenör $c = \%26.5\ \text{Cu}$) ve artık akışı $T = 96.8\ \text{t/sa}$ (tenör $t = \%0.16\ \text{Cu}$) olarak raporlanmıştır. Metal dengesinin kapanıp kapanmadığını ve konsantre kazanım verimini ($R$) hesaplayınız.

**Adım 1 — Metal Kütle Dengesi:**
$$\text{Giriş Cu} = 100 \times 0.010 = 1.000\ \text{t/sa}$$
$$\text{Çıkış Cu} = (3.2 \times 0.265) + (96.8 \times 0.0016) = 0.848 + 0.155 = 1.003\ \text{t/sa}$$

**Adım 2 — Kazanım Verimi ve Sapma:**
$$R = \frac{C\,c}{F\,f} \times 100 = \frac{0.848}{1.000} \times 100 = \%84.8$$
Kütle dengesi sapması yalnızca $+\%0.3$'tür ve numuneleme belirsizliği sınırları içindedir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tenör ve Verimi Aynı Şey Sanma:** Yüksek konsantre tenörü çoğu zaman artıkta daha fazla metal kaybıyla (düşük verim) ödünleşir.
2. **Örnekleme Hatalarını İhmal Etme:** Süreç içi kontrol kadar Gy örnekleme kuramına uymayan numune alımı yanlış raporlama yaratır.
3. **Enerji Maliyetini Göz Ardı Etme:** Aşırı ince öğütme kazanımı küçük miktarda artırırken kWh/ton enerji tüketimini hızla fırlatır.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki tesiste artık tenörü $t = \%0.25$'e çıkarsa (diğer değerler yaklaşık) hangi operasyonel sorun aranır?
   *İpucu: Özgürleşme boyutu, reaktif dozu ve köpük stabilitesini düşününüz.*
2. JORC/NI 43-101 raporlarında 'Yetkili Kişi' (*Competent Person*) imzası yatırımcıya ne sağlar?
   *İpucu: Bağımsız teknik sorumluluk ve şeffaflık standardını açıklayınız.*
3. Atık barajı güvenliğinde GISTM standardının öne çıkardığı temel ilke nedir?
   *İpucu: Risk-tabanlı yaşam döngüsü gözetimi ve su kontrolünü belirtiniz.*

---

## 7. Cevher Hazırlama Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
