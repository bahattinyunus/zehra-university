[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Fizik Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Fizik Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Fizik Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Fizik mühendisliğinin endüstriyel karşılığı; laboratuvar ölçüm güvenilirliği, radyasyon ve lazer güvenliği, yarı iletken proses kontrolü ve tahribatsız muayene gibi yüksek hassasiyetli regülasyon alanlarında somutlaşır. Uluslararası Ölçümler ve Ağırlıklar Bürosu (BIPM) tarafından koordine edilen SI birim sistemi ve ISO/IEC 17025 akreditasyon standardı, bir ölçüm sonucunun küresel ölçekte izlenebilir ve karşılaştırılabilir olmasının kurumsal omurgasıdır.

Standart uyumu yalnızca denetim dosyası hazırlamak anlamına gelmez; ölçüm zincirindeki sistematik ve rastgele hata kaynaklarını ISO/IEC Guide 98-3 (GUM) ilkeleriyle nicelleştirerek ürün sertifikasyonu, savunma-havacılık tedariki ve tıbbi cihaz onay süreçlerinde hukuki ve teknik geçerlilik üretir. Bu nedenle fizik mühendisi, belirsizlik bütçesini ve kalibrasyon izlenebilirliğini tasarımın ilk gününden itibaren yönetmekle yükümlüdür.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: ISO/IEC 17025 Kalibrasyon Laboratuvarında GUM Ölçüm Belirsizliği Bütçesi

Bir referans direncin $n = 5$ tekrarlı ölçümünde ortalama $\bar{R} = 100{,}20\text{ }\Omega$ ve örneklem standart sapması $s = 0{,}15\text{ }\Omega$ bulunmuştur. Kalibrasyon sertifikasında standart direncin genişletilmiş belirsizliği $U_{\text{kal}} = 0{,}10\text{ }\Omega$ ($k = 2$), dijital multimetre çözünürlüğü ise $d = 0{,}01\text{ }\Omega$ (yarım aralık $a = 0{,}005\text{ }\Omega$, dikdörtgen dağılım) olarak verilmiştir. Bileşenler:

$$u_A = \frac{s}{\sqrt{n}} = \frac{0{,}15}{\sqrt{5}} = 0{,}0671\text{ }\Omega, \quad u_{B1} = \frac{0{,}10}{2} = 0{,}0500\text{ }\Omega, \quad u_{B2} = \frac{0{,}005}{\sqrt{3}} = 0{,}0029\text{ }\Omega$$

Bağımsız bileşenlerden bileşik standart belirsizlik:

$$u_c = \sqrt{0{,}0671^2 + 0{,}0500^2 + 0{,}0029^2} = \sqrt{0{,}007010} \approx 0{,}0837\text{ }\Omega$$

Kapsama faktörü $k = 2$ (yaklaşık %95 güven düzeyi) ile genişletilmiş belirsizlik $U = 2 \times 0{,}0837 = 0{,}17\text{ }\Omega$ olur ve sertifika sonucu $(100{,}20 \pm 0{,}17)\text{ }\Omega$ şeklinde raporlanır. En baskın belirsizlik kaynağı tekrarlanabilirlik ($u_A$) olduğundan, cihaz değiştirmek yerine ölçüm ortamı sıcaklık kararlılığını iyileştirmek ve tekrar sayısını artırmak en yüksek getiriyi sağlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüksek çözünürlüklü ekranı yüksek doğrulukla eşdeğer görmek:** Bir multimetrenin ondalık basamak sayısı yalnızca okuma çözünürlüğünü ($u_{B2}$) azaltır; kalibrasyon sapması ve çevresel gürültü baskınsa doğruluk artmaz.
2. **Tüm belirsizlik kaynaklarını doğrusal olarak toplamak:** Bağımsız belirsizlik bileşenleri karelerin toplamının karekökü (RSS) kuralıyla birleştirilir; doğrudan toplama belirsizliği yapay olarak şişirir.
3. **ISO/IEC 17025 akreditasyonunu yalnızca ISO 9001 kalite belgesiyle aynı saymak:** ISO 9001 yönetim sistemini denetler; ISO/IEC 17025 ise buna ek olarak laboratuvarın teknik yetkinliğini, personel onayını ve metrolojik izlenebilirliğini doğrular.

---

## 6. Öz Değerlendirme Soruları

1. Bu örnekte tekrar sayısı $n = 5$'ten $n = 20$'ye çıkarılırsa genişletilmiş belirsizlik yaklaşık ne olur?
   *İpucu: $u_A = 0{,}15/\sqrt{20} \approx 0{,}0335\text{ }\Omega$ olur; ardından $u_c$ ve $U = 2 u_c$ değerlerini yeniden hesaplayıp azalan getiri etkisini gözlemleyin.*
2. Bir lazer laboratuvarında Sınıf 3B ve Sınıf 4 sistemler için IEC 60825-1 kapsamında hangi temel fark vardır?
   *İpucu: Yansıyan/dağınık ışın tehlikesi, kilitli kapı (interlock), gözlük optik yoğunluğu (OD) ve yangın riski Sınıf 4'te çok daha katı kontroller gerektirir.*
3. Uygunluk kararında (pass/fail) koruma bandı (guard band) neden kullanılır?
   *İpucu: Ölçüm sonucu tolerans sınırına $U$ kadar yakınsa yanlış kabul veya yanlış ret riskini kontrol altında tutmak için karar sınırı daraltılır.*

---

## 7. Fizik Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
