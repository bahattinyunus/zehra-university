[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 İnşaat Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *İnşaat Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **İnşaat Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

İnşaat teknolojisi bitirme projelerinde araştırma metodolojisi, şantiye ve yapı malzemesi laboratuvarındaki deneysel ölçümlerin TS EN standartlarıyla (ör. TS EN 206 beton sınıfı değerlendirmesi, TS 500 yapı güvenliği) objektif olarak sınanmasına dayanır. Beton gibi doğal agrega ve saha dökümü değişkenliğine sahip bir malzemede tek bir küp numunenin yüksek sonuç vermesi güvenilirlik kanıtı değildir; dayanım dağılımının ortalama ($\bar{x}$) ve standart sapması ($s$) birlikte incelenmelidir.

Karakteristik basınç dayanımı ($f_{ck}$), deney sonuçlarının yalnızca $\%5$'inin altında kalmasına izin verilen güvenli tasarım sınırını temsil eder. Bu nedenle inşaat teknikeri, deney verilerini yalnızca tablo hâlinde sunmak yerine kalite kontrol istatistiğiyle hedef beton sınıfının (ör. C25/30 veya C30/37) sağlanıp sağlanmadığını bilimsel olarak doğrulamalıdır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: C25/30 Beton Küp Numunelerinde Ortalama, Standart Sapma ve $f_{ck}$ Tahmini

Bir şantiye kalite kontrol çalışmasında aynı beton partisinden alınan $n = 6$ adet 28 günlük küp numunenin tek eksenli basınç dayanımı sonuçları şu şekilde ölçülmüştür: $32, 34, 33, 35, 31, 33\text{ MPa}$. Hedef beton sınıfı $\text{C25/30}$ olup küp karakteristik alt sınırı $30.0\text{ MPa}$'dır.

1. **Örneklem ortalaması ($\bar{x}$) ve standart sapma ($s$):**
$$\bar{x} = \frac{32 + 34 + 33 + 35 + 31 + 33}{6} = \frac{198}{6} = 33.00\text{ MPa}$$
Sapma kareleri toplamı: $(-1)^2 + 1^2 + 0^2 + 2^2 + (-2)^2 + 0^2 = 10$
$$s = \sqrt{\frac{10}{6 - 1}} = \sqrt{2.0} \approx 1.41\text{ MPa}$$

2. **Normal dağılım $\%5$ alt dilim tahmini (küp karakteristik dayanım):**
$$f_{ck,\text{küp}} \approx \bar{x} - 1.645\,s = 33.00 - 1.645(1.414) \approx 30.67\text{ MPa}$$

**Eleştirel Yorum:** Hem ortalama ($33.00\text{ MPa}$) hem de tahmin edilen karakteristik değer ($30.67\text{ MPa}$) $30.0\text{ MPa}$ sınırının üzerinde olduğundan parti homojen ve güvenilirdir. Ancak saha dökümünde yüksek varyasyon oluşursa aynı ortalama ($33\text{ MPa}$) sınıfı kurtarmaya yetmeyebilir; bu nedenle su/çimento oranı kontrolü ve kür disiplini en az ortalama dayanım kadar kritiktir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tek Bir Küp Sonucunun 30 MPa Üzerinde Çıkmasıyla Betonun C25/30 Sağladığını Sanmak:** Karakteristik dayanım istatistiksel bir eşiktir; örneklemler arası yayılım yüksekse düşük dayanımlı zayıf bölge riski devam eder.
2. **C25/30 Gösterimindeki İki Sayıyı Aynı Numune Türüne Ait Alt ve Üst Sınır Sanmak:** İlk sayı (25 MPa) silindir karakteristik dayanımını, ikinci sayı (30 MPa) ise küp numune karakteristik dayanımını ifade eder.
3. **Kalıptan Çıkan Numuneyi Şantiyede Güneşte Bekletip Gerçek Kür Dayanımı Ölçtüğünü Düşünmek:** Standart uygunluk testi 20 ± 2 °C su/nem kürü gerektirir; yetersiz kürlenen numune çimento kalitesini değil kötü bakım koşulunu yansıtır.

---

## 7. Öz Değerlendirme Soruları

1. Ortalama yine 33.00 MPa olsaydı fakat şantiye kontrolü bozulup standart sapma $s = 3.0$ MPa'ya çıksaydı tahmini $f_{ck,\text{küp}}$ kaç olurdu?
   *İpucu: $33.00 - 1.645 \times 3.0$ işlemini yaparak 30.0 MPa sınırının altına düştüğünü doğrulayın.*
2. Taze betonda işlenebilirliği artırmak için transmiksere şantiyede kontrolsüz su eklemek 28 günlük dayanımı nasıl etkiler?
   *İpucu: Su/çimento ($w/c$) oranının yükselmesinin boşluk hacmini büyütüp dayanımı hızla düşürmesi (Abrams yasası) üzerinden açıklayın.*
3. Örneklem standart sapması hesabında payda neden $n$ yerine $n-1$ (Bessel düzeltmesi) alınır?
   *İpucu: Küçük örneklemlerde anakütle varyansını sistematik olarak eksik tahmin etmeyi önleme amacını özetleyin.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
