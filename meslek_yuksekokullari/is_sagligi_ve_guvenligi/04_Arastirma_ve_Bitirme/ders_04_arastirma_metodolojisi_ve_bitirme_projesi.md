[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 İş Sağlığı ve Güvenliği: Araştırma Metodolojisi ve Bitirme Projesi
### *İş Sağlığı ve Güvenliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **İş Sağlığı ve Güvenliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

İş sağlığı ve güvenliği (İSG) bitirme araştırması, 6331 sayılı İSG Kanunu ve ilgili teknik yönetmeliklerin öngördüğü proaktif risk önleme yaklaşımını ölçülebilir hijyen verileri ve kaza istatistikleriyle destekler. Fiziksel (gürültü, titreşim, termal konfor), kimyasal veya ergonomik maruziyetler yalnızca çalışanların öznel şikâyetleriyle değil; kalibre edilmiş saha ölçümleri ve uluslararası standart metotlarıyla (TS ISO 9612, NIOSH, REBA) belgelenmelidir.

Yöntemsel sağlamlıkta temel ilke "kontrol hiyerarşisine" sadık kalmaktır: Kişisel koruyucu donanım (KKD) dağıtımı ilk çözüm değil, mühendislik ve yönetsel önlemler sonrası son basamaktır. Araştırma sonuçları maruziyet eşik değerleriyle (eylem değerleri ve sınır değerler) karşılaştırılarak öncelikli aksiyon planına dönüştürülmelidir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 8 Saatlik Vardiyada Çoklu Gürültü Maruziyeti ($L_{EX,8h}$) Hesabı

Bir metal atölyesinde çalışanın $8$ saatlik vardiyadaki ölçülmüş gürültü profili: $t_1 = 2\text{ saat}$ boyunca $91\text{ dB(A)}$, $t_2 = 4\text{ saat}$ boyunca $85\text{ dB(A)}$ ve $t_3 = 2\text{ saat}$ boyunca $79\text{ dB(A)}$'dır. TS ISO 9612 uyarınca $8$ saatlik eşdeğer maruziyet düzeyi:

$$L_{EX,8h} = 10\log_{10}\left[\frac{1}{8}\left(2\cdot 10^{9{,}1} + 4\cdot 10^{8{,}5} + 2\cdot 10^{7{,}9}\right)\right]$$

Enerji terimleri toplandığında:

$$\frac{2(1{,}2589 \times 10^9) + 4(3{,}1623 \times 10^8) + 2(7{,}9433 \times 10^7)}{8} = \frac{3{,}9417 \times 10^9}{8} = 4{,}927 \times 10^8$$

$$L_{EX,8h} = 10\log_{10}(4{,}927 \times 10^8) \approx 86{,}9\text{ dB(A)}$$

Bu değer en yüksek maruziyet eylem değerini ($85\text{ dB(A)}$) aşmakta ve sınır değere ($87\text{ dB(A)}$) dayanmaktadır. Dolayısıyla kulak koruyucu kullanımı zorunlu olduğu gibi en baskın enerji katkısını (%63,9) veren $91\text{ dB(A)}$'lık pres istasyonuna akustik kabin ve kaynak susturucu uygulanmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Farklı sürelerdeki gürültü düzeylerinin basit aritmetik ortalamasını almak:** Desibel logaritmik bir ölçektir; yüksek düzeyli kısa maruziyetler doğrusal enerji toplamında baskın rol oynar (ör. yukarıdaki aritmetik ortalama $85\text{ dB}$ yanıltıcıdır).
2. **Risk değerlendirmesini yalnızca bir kez yapılıp dosyada saklanan belge saymak:** Proses değişikliği, iş kazası veya ramak kala olayı sonrası risk matrisi ve ortam ölçümleri mutlaka güncellenmelidir.
3. **Çalışana verilen KKD'nin etiket SNR değerini gerçek sahadaki zayıflatma kabul etmek:** Yanlış takılma, gözlük/sakal ve zamanla yıpranma nedeniyle gerçek saha koruması düşer; uygunluk ve eğitim denetimi yapılmadan güvenlik varsayılamaz.

---

## 7. Öz Değerlendirme Soruları

1. Aynı vardiyada $91\text{ dB(A)}$ istasyonundaki çalışma süresi yarıya ($1\text{ sa}$) indirilip $79\text{ dB(A)}$ süresi $3\text{ sa}$ yapılırsa toplam gürültü enerjisi nasıl değişir?
   *İpucu: Baskın $2{,}518\times 10^9$ terimi yarıya düştüğü için $L_{EX,8h}$ belirgin biçimde $85\text{ dB(A)}$ altına geriler; hesaplayarak doğrulayın.*
2. İş kazası sıklık hızı (LTIFR) ile ağırlık hızı arasındaki temel gösterge farkı nedir?
   *İpucu: Sıklık hızı milyon çalışma saatindeki kaza sayısını, ağırlık hızı ise kaybedilen iş günü sayısını ölçerek şiddet boyutunu yansıtır.*
3. Fine-Kinney ve 5×5 matris yöntemleri arasında hangi durumlarda Fine-Kinney tercih edilir?
   *İpucu: Frekans, olasılık ve şiddet olmak üzere üç ayrı ekseni çarptığı için özellikle nadir ama yıkıcı risklerin ayrımında daha yüksek çözünürlük sunar.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
