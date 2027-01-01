[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Gemi Makineleri İşletme: Araştırma Metodolojisi ve Bitirme Projesi
### *Gemi Makineleri İşletme · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Gemi Makineleri İşletme** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Gemi makineleri işletme bitirme projesi, denizcilik endüstrisinin enerji verimliliği, emniyet ve çevresel mevzuat (IMO MARPOL Ek VI, EEXI/CII) hedeflerini termodinamik ve işletme verisiyle çözümleyen uygulamalı bir araştırma sürecidir. Ana dizel makine, yardımcı jeneratörler, kazanlar ve yakıt sistemlerinden toplanan seyir verileri kalibre edilmiş sensör kayıtları ve kararlı durum kabulleriyle analiz edilmelidir.

Bilimsel metodoloji kapsamında öğrenci, özgül yakıt tüketimi (SFOC), egzoz gazı sıcaklığı ve yük oranı değişimlerinin hem seyir maliyetine hem de $\mathrm{CO_2}$ emisyon envanterine etkisini nicel olarak değerlendirir. Deniz şartları (akıntı, dalga, rüzgâr) ve yakıt alt ısıl değeri düzeltmeleri yapılmadan yapılan kıyaslamalar yanıltıcı sonuç vereceğinden belirsizlik analizi raporun çekirdeğini oluşturur.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Arıza Modu ve Etkileri (FMEA)** | Sık yaşanan arızaların şiddet, olasılık ve tespit puanlaması. |
| **Ölçüm Sistem Analizi** | Tekrarlanabilir ölçüm ve kumpas/cihaz doğrulama. |
| **Verim ve Duruş Analizi** | MTBF/MTTR metrikleriyle bakım etkinliği hesabı. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Eski ekipmanlara düşük maliyetli IoT sensörleriyle kestirimci bakım eklenmesi**
2. **Enerji verimliliğini artıracak sürücü ve yalıtım iyileştirmeleri**
3. **Güvenlik kritik tesislerde dijital ikiz destekli personel eğitimi**

---

## 3. 14 Haftalık Bitirme Projesi Takvimi

| Faz | Hafta | Ana Kilometre Taşı | Teslimat |
| :--- | :---: | :--- | :--- |
| **I. Keşif & Soru** | 1–3 | Literatür taraması, araştırma boşluğu ve hipotez tanımı | Öneri formu (Proposal) |
| **II. Tasarım & Etik** | 4–5 | Veri/örneklem/araç seçimi ve etik/güvenlik onayı | Yöntem bölümü taslağı |
| **III. Uygulama** | 6–10 | Deney, saha, simülasyon, analiz veya vaka yürütme | Ara rapor ve ham bulgular |
| **IV. Doğrulama** | 11–12 | Hata/duyarlılık analizi, sınırlılıklar ve karşılaştırma | Bulgular & tartışma bölümü |
| **V. Yazım & Savunma** | 13–14 | Redaksiyon, kaynakça denetimi ve jüri sunumu | Nihai tez/rapor & savunma |

---

## 4. Kalite, Tekrarlanabilirlik ve Savunma Kontrol Listesi

- [ ] **Açık Araştırma Sorusu:** Ölçülebilir, daraltılmış ve literatürdeki bir boşluğa bağlanmış soru.
- [ ] **Kanıt ve Veri Bütünlüğü:** Ham veriler, kaynaklar veya hesap adımları bağımsız doğrulamaya hazır.
- [ ] **Sınırlılıkların Bildirimi:** Çalışmanın geçerli olduğu sınırlar ve olası yanlılıklar şeffafça tartışıldı.
- [ ] **Etik ve Atıf Uyumu:** İntihal taraması, gizlilik/KVKK kontrolü ve tutarlı kaynakça biçimi tamamlandı.
- [ ] **Temiz Sunum:** 10–15 dakikalık akıcı savunma sunumu ve olası jüri sorularına yedek ekler hazır.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Ana Makine Özgül Yakıt Tüketimi (SFOC) ve Sefer Emisyon Bütçesi

Bir dökme yük gemisinin bitirme performans analizinde ana dizel makine ortalama $P = 8{,}000\ \mathrm{kW}$ güçte çalışıyor ve deniz deneyi eğrisine göre özgül yakıt tüketimi $\mathrm{SFOC} = 185\ \mathrm{g/kWh}$ olarak ölçülüyor. Planlanan sefer $10$ gün ($240\ \mathrm{sa}$) sürecek ve düşük kükürtlü yakıt (LSFO) emisyon faktörü $C_F = 3{,}151\ \mathrm{t\ CO_2 / t\ yakıt}$ olarak alınacaktır.

1. Günlük ana makine yakıt tüketimi:

$$m_{\text{gün}} = \frac{P \times \mathrm{SFOC} \times 24}{10^6} = \frac{8{,}000 \times 185 \times 24}{1{,}000{,}000} = 35{,}52\ \mathrm{t/gün}$$

2. $10$ günlük sefer tüketimi ve $\%15$ emniyet paylı bunker planı: $m_{\text{sefer}} = 355{,}2\ \mathrm{t}$; emniyet payıyla $355{,}2 \times 1{,}15 = 408{,}48\ \mathrm{t}$.
3. Sefer kaynaklı toplam $\mathrm{CO_2}$ salımı:

$$E_{\mathrm{CO_2}} = 355{,}2 \times 3{,}151 = 1{,}119{,}2\ \mathrm{t\ CO_2}$$

Bu hesap, yardımcı jeneratör ve kazan tüketimi hariç yalnız ana makine katkısını gösterir; gerçek sefer planlamasında yakıt rezervi ayrıca sert hava payı ve liman manevra tüketimleriyle genişletilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Nominal SFOC = Gerçek Deniz Tüketimi:** Katalog değerleri ISO referans koşullarında verilir; kirli tekne altı, düşük yük ve yüksek ortam sıcaklığı SFOC'yi belirgin artırır.
2. **Hız Yarıya İnerse Yakıt Yarılar:** Denizcilikte pervane güç yasası yaklaşık kübik ($P \propto V^3$) olduğundan yavaş seyir (slow steaming) yakıtı çok daha sert düşürür.
3. **Bunker Hesabında Hacim Yeterlidir:** Yakıt enerjisi ve emisyon kütleye göre değişir; yoğunluk ($15^\circ\mathrm{C}$) düzeltmesi yapılmadan litre/metreküp hesabı yanıltır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı makinede enjektör bakımı sonrası $\mathrm{SFOC}$ değeri $185$'ten $178\ \mathrm{g/kWh}$'ye inerse $10$ günlük seferde kaç ton yakıt tasarrufu sağlanır?
   *İpucu: Fark $7\ \mathrm{g/kWh}$ olup $(8{,}000 \times 7 \times 240)/10^6 = 13{,}44\ \mathrm{t}$ yakıt (yaklaşık $42{,}3\ \mathrm{t\ CO_2}$) tasarrufu sağlar.*
2. Ana makine gücünü kübik yasa uyarınca seyir hızını $\%10$ azaltarak düşürürseniz yaklaşık güç oranı ne olur?
   *İpucu: $0{,}9^3 = 0{,}729$, yani anlık güç yaklaşık $\%27{,}1$ azalır.*
3. IMO CII (Karbon Yoğunluğu Göstergesi) hesaplanırken yalnız tüketilen yakıt miktarı mı kullanılır?
   *İpucu: Hayır; taşınan yük kapasitesi (DWT veya GT) ve katedilen deniz mili ($\mathrm{nm}$) paydada yer alır.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
