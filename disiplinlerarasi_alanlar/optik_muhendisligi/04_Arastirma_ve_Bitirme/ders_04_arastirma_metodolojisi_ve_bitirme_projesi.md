[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Optik Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Optik Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Optik Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Optik mühendisliği; geometrik kırılma yasaları, Fourier optiği, interferometri ve fotonik aygıt tasarımını hassas ölçüm ve görüntüleme sistemlerine dönüştürür. Teleskoplardan fiber iletişim omurgalarına ve yarı iletken litografisine kadar her sistem, kırınım sınırı, aberasyonlar ve mekanik-termal hizalama toleranslarıyla yönetilir.

Bitirme projesinde yalnızca ideal ince mercek çizimiyle yetinilmemeli; sayısal açıklık (NA), modülasyon aktarım fonksiyonu (MTF), kaplama yansıma kaybı ve ışık kaynağı spektral genişliği ölçülebilir performans bütçesine dahil edilmelidir. Deneysel doğrulamada ortam titreşimi ve karanlık akım gürültüsü açıkça raporlanmalıdır.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Sistematik Ablasyon Deneyleri** | Hipotezin hangi bileşenden kaynaklandığını izole etme. |
| **Kırmızı Takım (Red-Teaming)** | Adversarial senaryolarla başarısızlık modlarını keşfetme. |
| **Çoğaltma Çalışması (Replication)** | Önde gelen makalelerin bulgularını bağımsız kodla doğrulama. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Düşük veri ve enerjiyle yüksek genelleme başarımı sağlayan verimli mimariler**
2. **Karmaşık çoklu ajan sistemlerinde güvenilirlik ve hata birikiminin kontrolü**
3. **Sınır teknolojilerin küresel erişim, etik ve güvenlik dengesi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İnce Mercek Odaklama ve Kırınım Sınırı (Rayleigh) Hesabı

**Problem:** Yeşil lazerle ($\lambda = 532\ \text{nm}$) çalışan bir laboratuvar görüntüleme düzeneğinde açıklık çapı $D = 25\ \text{mm}$ ve odak uzaklığı $f = 100\ \text{mm}$ olan bir objektif mercek kullanılmaktadır. Cisim mercekten $d_o = 150\ \text{mm}$ uzakta konumlandırılmıştır.

**Adım 1 — Görüntü Konumu ve Büyütme:**
$$\frac{1}{d_i} = \frac{1}{f} - \frac{1}{d_o} = \frac{1}{100} - \frac{1}{150} = \frac{1}{300} \implies d_i = 300\ \text{mm}$$
Yanal büyütme $M = -d_i / d_o = -2.0$ (ters ve 2 kat büyük görüntü).

**Adım 2 — Açısal Çözünürlük Sınırı:**
$$\theta_{\min} \approx 1.22\frac{\lambda}{D} = 1.22 \times \frac{532 \times 10^{-9}}{25 \times 10^{-3}} \approx 2.60 \times 10^{-5}\ \text{rad}$$

**Yorum:** Odak düzleminde Airy diski yarıçapı $r \approx f\theta_{\min} \approx 2.60\ \mu\text{m}$ olur; piksel boyutu bu değerin çok üstündeyse sistem sensör-sınırlı çalışır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Büyütme Artarsa Çözünürlük Artar Sanısı:** Boş büyütme Airy diskini de büyüttüğü için açıklık ($D$) artmadan yeni detay ortaya çıkmaz.
2. **İnce Mercek Varsayımının Sınırı:** Kalın ve yüksek NA'lı objektiflerde küresel ve kromatik aberasyonlar basit $1/f$ denklemini bozar.
3. **Hizalama Toleransını Göz Ardı Etme:** Mikrometre altı odak derinliğine sahip sistemlerde küçük sıcaklık değişimleri görüntüyü netlik dışına çıkarır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı mercekte mavi ışık ($\lambda = 450\ \text{nm}$) kullanıldığında minimum ayrıştırılabilir açı $\theta_{\min}$ nasıl değişir?
   *İpucu: Dalga boyunun Rayleigh bağıntısındaki doğrusal etkisine bakınız.*
2. Bir kameranın piksel boyutu Airy diski çapından çok büyükse görüntü kalitesini hangi terim sınırlar?
   *İpucu: Kırınım-sınırlı ve sensör-sınırlı çalışma ayrımını yapınız.*
3. Kromatik aberasyonu azaltmak için kullanılan akromatik ikili merceğin temel ilkesi nedir?
   *İpucu: Farklı Abbe sayılarına sahip cam çiftlerini düşününüz.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
