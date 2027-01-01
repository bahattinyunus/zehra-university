[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Nöro Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Nöro Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Nöro Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Nöro mühendisliği; elektrofizyoloji, sinyal işleme, biyomalzeme ve makine öğrenmesini insan sinir sistemiyle arayüz kurmak üzere birleştirir. İlk EEG kayıtlarından günümüzün yüksek yoğunluklu mikro-elektrot dizilerine uzanan süreçte temel araştırma problemi, düşük sinyal-gürültü oranına (SNR) sahip biyoelektrik sinyalleri artefaktlardan ayırıp güvenilir biçimde kod çözmektir.

Bitirme araştırmalarında hasta veya gönüllü verisi kullanıldığında etik kurul onayı, KVKK/GDPR anonimleştirmesi ve denek-bazlı çapraz doğrulama (*leave-one-subject-out*) kaçınılmazdır. Aynı deneğe ait pencere parçalarının hem eğitim hem test kümesine sızması, yapay olarak %99'a varan fakat klinik gerçekte çöken doğruluk skorları üretir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: EEG Bant Filtreleme ve Sinyal-Gürültü Oranı İyileşme Hesabı

**Problem:** Motor hayal gücü sınıflandırması yapan bir EEG hattında ham sinyalin RMS genliği $40\ \mu\text{V}$ (bunun içinde $50\ \text{Hz}$ şebeke gürültüsü ve göz kırpma artefaktı baskın), hedef $\mu/\beta$ bandı ($8$–$30\ \text{Hz}$) içindeki temiz sinyal gücü $P_s = 16\ \mu\text{V}^2$ ve bant içi kalan gürültü gücü $P_n = 4\ \mu\text{V}^2$ ölçülmüştür.

**Adım 1 — Bant İçi SNR Hesabı:**
$$\text{SNR}_{\text{dB}} = 10 \log_{10}\left(\frac{P_s}{P_n}\right) = 10 \log_{10}\left(\frac{16}{4}\right) \approx 6.02\ \text{dB}$$

**Adım 2 — Örnekleme ve Doğrulama Kontrolü:** $30\ \text{Hz}$ üst sınırı için Nyquist koşulu $f_s > 60\ \text{Hz}$ olsa da artefakt kesimi için pratikte $f_s \ge 250\ \text{Hz}$ seçilir. Eğer ICA sonrası gürültü $P_n = 1\ \mu\text{V}^2$'ye inerse $\text{SNR} = 10\log_{10}(16) \approx 12.04\ \text{dB}$ elde edilerek $+6\ \text{dB}$ net iyileşme sağlanır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Rastgele Pencere Bölümleme:** Aynı kayıttan örtüşen zaman pencerelerini eğitim ve teste bölmek ciddi veri sızıntısı yaratır.
2. **Yüksek Doğruluk = Gerçek Nöral Kontrol:** Sınıflandırıcı çoğu zaman beyin ritmi yerine kas (EMG) veya göz hareketi (EOG) artefaktını öğrenebilir.
3. **Sıfır Fazsız Filtre Yanılgısı:** Çevrimdışı `filtfilt` gerçek zamanlı BCI sistemlerinde doğrudan kullanılamaz; gecikme bütçesi nedensel filtreyle hesaplanmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. Gürültü gücü dörtte birine indirildiğinde SNR desibel cinsinden yaklaşık kaç dB artar?
   *İpucu: $10\log_{10}(4)$ değerini hesaplayınız.*
2. Bir BCI deneyinde 'sınıflandırıcı şans düzeyinin üstünde' demek için deneme sayısına bağlı hangi istatistiksel ölçüt kullanılır?
   *İpucu: Binom güven aralığı veya permütasyon testini düşününüz.*
3. Motor korteks EEG analizinde göz kırpma artefaktını temizlemek için hangi yaygın kör kaynak ayrıştırma yöntemi kullanılır?
   *İpucu: Bağımsız bileşen analizi (ICA) kavramını açıklayınız.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
