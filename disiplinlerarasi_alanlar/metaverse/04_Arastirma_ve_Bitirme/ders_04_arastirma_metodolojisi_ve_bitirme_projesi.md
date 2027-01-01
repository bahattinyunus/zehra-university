[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Metaverse: Araştırma Metodolojisi ve Bitirme Projesi
### *Metaverse · Kademe 04 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Metaverse** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Metaverse alanında araştırma metodolojisi ve bitirme projesi, gerçek zamanlı 3B grafik üretimi, ağ senkronizasyonu ve insan algı ergonomisini aynı deney düzeneği içinde test eden disiplinlerarası bir mühendislik yaklaşımıdır. Çok kullanıcılı sanal dünyalarda "var olma hissi" (presence) veya hareket bulantısı (cybersickness) gibi olgular öznel izlenimlerle değil, kare süresi, hareket-foton gecikmesi (motion-to-photon latency), ağ titreşimi (jitter) ve standart anket ölçekleriyle (SSQ, IPQ) ölçülmelidir.

Tekrarlanabilir bir bitirme çalışması için donanım yapılandırması, sahne üçgen sayısı, bant genişliği kısıtı ve kullanıcı test protokolü şeffaf biçimde raporlanmalıdır. Böylece geliştirilen uzamsal deneyim hem görsel kalite hem de fizyolojik güvenlik sınırları açısından doğrulanabilir bir araştırma katkısına dönüşür.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: VR Hareket-Foton Gecikme Bütçesi ve Kare Süresi Analizi

$90\ \mathrm{Hz}$ yenileme hızına sahip bir sanal gerçeklik (VR) başlığında tasarlanan çok kullanıcılı laboratuvar simülasyonunun uçtan uca hareket-foton gecikmesi ölçülüyor. Donanım ve yazılım bileşenlerinin katkısı şöyledir: sensör izleme ve pozisyon tahmini $t_{\text{izl}} = 2{,}2\ \mathrm{ms}$, GPU render süresi $t_{\text{ren}} = 6{,}5\ \mathrm{ms}$, ekran aktarım/tarama gecikmesi $t_{\text{ekr}} = 5{,}0\ \mathrm{ms}$ ve yerel ağ durum güncellemesi $t_{\text{ağ}} = 3{,}8\ \mathrm{ms}$.

1. $90\ \mathrm{Hz}$ için maksimum kare süresi bütçesi:

$$T_{\text{kare}} = \frac{1{,}000}{90} \approx 11{,}11\ \mathrm{ms}$$

2. Toplam uçtan uca gecikme:

$$L_{\text{toplam}} = 2{,}2 + 6{,}5 + 5{,}0 + 3{,}8 = 17{,}5\ \mathrm{ms}$$

Bu değer algısal rahatsızlık eşiği kabul edilen $20\ \mathrm{ms}$'nin altında kalsa da sahne yoğunluğu artıp render süresi $11{,}5\ \mathrm{ms}$'ye çıkarsa hem kare düşmesi ($90 \to 45\ \mathrm{Hz}$) hem de toplam gecikmenin $22{,}5\ \mathrm{ms}$'ye fırlaması meydana gelir. Foveated rendering ve öngörülü pozisyon (asynchronous timewarp) kullanılarak güvenlik marjı korunmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **60 FPS VR İçin Yeterlidir:** Baş hareketiyle eşzamanlı stereoskopik görüntüde $60\ \mathrm{Hz}$ titreme ve hareket bulantısı üretir; modern VR genellikle $\ge 90\ \mathrm{Hz}$ hedefler.
2. **Ağ Gecikmesi Render Gecikmesiyle Aynıdır:** Yerel kafa takibi yerelde telafi edilebilirken uzak avatar etkileşimindeki ağ gecikmesi tutarlılık ve eşzamanlılık sorunu yaratır.
3. **Poligon Sayısı = Gerçekçilik:** Aşırı yüksek geometri kare süresini aşırarak var olma hissini aydınlatma veya düşük gecikmeden çok daha hızlı yıkar.

---

## 7. Öz Değerlendirme Soruları

1. Ekran $120\ \mathrm{Hz}$ moduna alındığında tek bir karenin çizilmesi için GPU'ya kalan maksimum süre kaç $\mathrm{ms}$ olur?
   *İpucu: $1{,}000 / 120 \approx 8{,}33\ \mathrm{ms}$ olur; render bütçesi yaklaşık $\%25$ daralır.*
2. Çok kullanıcılı bir sanal sahnede aynı anda $100$ avatarın pozisyonunu $30\ \mathrm{Hz}$ güncellemek neden ölçekleme sorunu doğurur?
   *İpucu: Her kullanıcı diğer tüm kullanıcıları alırsa $O(N^2)$ ağ trafiği oluşur; ilgi alanı yönetimi (AOI) gerekir.*
3. Bitirme kullanıcı testinde hareket bulantısını ölçmek için literatürde hangi standart anket yaygın olarak kullanılır?
   *İpucu: Simülatör Hastalık Anketi (SSQ - Simulator Sickness Questionnaire) yaygın ölçüt olarak kullanılır.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
