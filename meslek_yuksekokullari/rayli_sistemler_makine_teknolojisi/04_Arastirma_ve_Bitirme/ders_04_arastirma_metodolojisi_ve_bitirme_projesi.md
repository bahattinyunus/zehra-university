[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Raylı Sistemler Makine Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Raylı Sistemler Makine Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler Makine Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Raylı sistemler makine teknolojisi bitirme araştırmaları; boji, süspansiyon, cer dişli kutusu ve özellikle pnömatik/elektrodinamik fren sistemlerinin bakım güvenilirliği ve performans sınırlarını sahada ve hesaplamalı olarak inceleyen uygulamalardır. Demiryolu mekaniğinde tekerlek-ray arasındaki küçük temas yüzeyi ($1$–$2\text{ cm}^2$) ve düşük çelik-çelik sürtünme katsayısı, frenleme güvenliğini doğrudan hava koşulları ve kumlama sistemi etkinliğine bağımlı kılar.

Araştırma raporu, yalnızca parça kataloğu veya bakım kılavuzu özeti sunmamalı; aşınma ölçümleri (flanş kalınlığı/yüksekliği), arıza sıklıkları (MTBF) veya frenleme mesafesi senaryolarını EN/UIC standart sınırlarıyla karşılaştırmalıdır. Bu disiplin, koruyucu bakım aralıklarını ve işletme hız kısıtlarını nesnel verilere dayandırır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Acil Frenleme Mesafesi ve Düşük Adezyon Riski Doğrulaması

Düz hatta $v_0 = 144\text{ km/sa} = 40\text{ m/s}$ hızla seyreden bir yolcu treninde pnömatik fren gecikme/tepki süresi $t_r = 2{,}0\text{ s}$ ve kuru rayda etkin ortalama frenleme ivmesi $a_1 = 1{,}0\text{ m/s}^2$ olarak alınmıştır. Reaksiyon ve yavaşlama mesafeleri:

$$d_r = v_0 t_r = 40 \times 2{,}0 = 80\text{ m}, \quad d_{b1} = \frac{v_0^2}{2a_1} = \frac{1600}{2{,}0} = 800\text{ m} \implies d_{\text{top},1} = 880\text{ m}$$

Sonbahar yaprak dökümü ve yağış nedeniyle tekerlek-ray adezyonu düşüp fren ivmesi $a_2 = 0{,}8\text{ m/s}^2$'ye indiğinde:

$$d_{b2} = \frac{1600}{2 \times 0{,}8} = 1000\text{ m} \implies d_{\text{top},2} = 80 + 1000 = 1080\text{ m}$$

İvmedeki $\%20$'lik azalma toplam durma mesafesini $200\text{ m}$ uzatarak $1000\text{ m}$'lik bir sinyal blok sınırını aşmıştır; bu durum kayma önleyici (WSP) ve kumlama sistemi bakımının emniyet kritik niteliğini kanıtlar.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha yüksek disk fren basıncının düşük adezyonda durma mesafesini her zaman kısaltacağını sanmak:** Fren kuvveti $\mu W$ sınırını aştığında tekerlek kilitlenir (patinaj/kızaklama); kayma sürtünmesi yuvarlanmadan düşük olduğundan mesafe uzar ve tekerlek yassılaşır.
2. **Frenleme mesafesini tren hızıyla doğrusal orantılı kabul etmek:** Kinetik enerji $v^2$ ile arttığından hız iki katına çıktığında frenleme mesafesi yaklaşık dört katına çıkar.
3. **Tekerlek profil tornalama aralığını yalnızca kilometre sayısına göre sabit tutmak:** Kıvrımlı hatlarda flanş aşınması ve frenleme rejimi farklılaştığından profil ölçümü (qR, Sd, Sh) bazlı kestirimci bakım şarttır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı tren $s = 10‰$ ($0{,}010$) iniş eğiminde seyrediyorsa yerçekimi bileşeni frenleme ivmesinden yaklaşık ne kadar düşer?
   *İpucu: $g \sin\theta \approx 9{,}81 \times 0{,}010 \approx 0{,}098\text{ m/s}^2 \approx 0{,}10\text{ m/s}^2$ kayıp yaşanır; kuru ray ivmesi $0{,}90\text{ m/s}^2$'ye iner.*
2. Pnömatik fren sisteminde 'fail-safe' (arıza anında güvenli) çalışma ilkesi nasıl sağlanır?
   *İpucu: Ana boru basıncı düştüğünde (ör. vagon kopması) yay/yedek depo devreye girerek frenleri otomatik olarak uygular.*
3. Boji bakım araştırmasında MTBF (arızalar arası ortalama süre) artarken neden aynı zamanda MTTR de izlenmelidir?
   *İpucu: Nadir ama çok uzun süren ağır bir arıza filo emre amadeliğini (availability) ciddi biçimde düşürebilir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
