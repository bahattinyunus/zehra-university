[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Radyo Televizyon ve Sinema: Araştırma Metodolojisi ve Bitirme Projesi
### *Radyo Televizyon ve Sinema · Kademe 04 Ders ve Uygulama Modülü*

> *“Ortam, mesajın ta kendisidir; teknolojinin biçimi toplumsal algıyı yeniden kurar.” — **Marshall McLuhan***

Bu modül, **Radyo Televizyon ve Sinema** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Radyo, televizyon ve sinema alanında araştırma metodolojisi ve bitirme projesi, anlatı kuramını ve görsel-işitsel dramaturjiyi prodüksiyon mühendisliği, optik görüntüleme ve arşivlenebilir iş akışı disipliniyle birleştirir. Bir kısa film veya belgesel bitirme çalışması yalnızca sanatsal esinle değil; senaryo çözümlemesi, ışık/lens seçimi, veri depolama bütçesi ve ses yüksekliği (loudness) standartlarıyla belgelenerek yürütülmelidir.

Akademik savunma aşamasında öğrenci, sanatsal tercihlerinin (örneğin geniş diyaframlı sığ alan derinliği veya RAW kayıt formatı) hem estetik anlamını hem de bütçe, çekim süresi ve post-prodüksiyon yükü üzerindeki teknik etkilerini nicel olarak açıklayabilmelidir. Bu bütünlük, yaratıcı üretimi tekrarlanabilir ve eleştirel değerlendirmeye açık bir bitirme araştırmasına dönüştürür.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **İçerik ve Çerçeveleme Analizi** | Medya çıktılarında tema ve dil örüntülerinin nicel kodlanması. |
| **İzleyici ve Alımlama Çalışması** | Odak grup, anket ve platform etkileşim analizi. |
| **Açık Kaynak Doğrulama** | Dijital iz ve arşiv taramasıyla olgu teyidi. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Sentetik medya (deepfake) çağında görsel doğrulama ve kamu güveni**
2. **Dikkat ekonomisinde nitelikli, uzun soluklu haberciliğin sürdürülebilirliği**
3. **Platform algoritmalarının kutuplaşma ve bilgi ekosistemi üzerindeki etkileri**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sinemada Hiperfokal Mesafe ve 4K Çekim Veri Depolama Bütçesi

Bir bitirme kısa filmi ekibi, tam kare (full-frame, bulanıklık dairesi $c = 0{,}03\ \mathrm{mm}$) sensörlü kamerayla $f = 50\ \mathrm{mm}$ lens ve $N = 2{,}8$ diyafram değerinde çekim planlıyor. Aynı zamanda ortalama $400\ \mathrm{Mbps}$ veri hızlı 4K kodekle toplam $6$ saatlik ham görüntü kaydı öngörülüyor.

1. Hiperfokal mesafe hesabı:

$$H = \frac{f^2}{N \cdot c} + f = \frac{50^2}{2{,}8 \times 0{,}03} + 50 = \frac{2{,}500}{0{,}084} + 50 \approx 29{,}762 + 50 = 29{,}81\ \mathrm{m}$$

Lens $H \approx 29{,}8\ \mathrm{m}$'ye odaklandığında yaklaşık $14{,}9\ \mathrm{m}$'den sonsuza kadar olan bölge keskin algılanır; yakın plan çekimlerde ise alan derinliği hızla daralacağı için profesyonel netlik takibi (follow focus) zorunlu hâle gelir.
2. Veri depolama bütçesi ($1\ \mathrm{Bayt} = 8\ \mathrm{bit}$):

$$V = \frac{400\ \mathrm{Mbps}}{8} \times (6 \times 3{,}600\ \mathrm{s}) = 50\ \mathrm{MB/s} \times 21{,}600\ \mathrm{s} = 1{,}080{,}000\ \mathrm{MB} = 1{,}08\ \mathrm{TB}$$

3-2-1 yedekleme kuralı uygulandığında bitirme projesi için en az $3 \times 1{,}08\ \mathrm{TB} \approx 3{,}24\ \mathrm{TB}$ (pratikte $4\ \mathrm{TB}$'lık çift/üçlü disk) ayrılmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Büyük Sensör = Daha Geniş Alan Derinliği:** Aynı kadraj ve diyafram değerinde daha büyük sensör daha uzun odak uzaklığı gerektirdiğinden alan derinliğini daraltır.
2. **Tek Disk Yedek Yeterlidir:** Set ortamındaki disk arızası veya aktarım hatası aylarca süren emeği sıfırlar; çift kopya ve sağlama toplamı (checksum) zorunludur.
3. **Post-Prodüksiyonda Her Işık Hatası Düzeltilir:** Patlamış (clipped) parlak alanlardaki sensör verisi geri getirilemez; doğru pozlama çekim anında korunmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı lensle diyafram $N = 2{,}8$ yerine $N = 5{,}6$'ya kısılsa hiperfokal mesafe yaklaşık kaç metreye düşer?
   *İpucu: Payda iki katına çıktığından hiperfokal mesafe yarıya iner ($H \approx 14{,}9\ \mathrm{m}$).*
2. Bitirme filminde ses miksajında $\mathrm{LUFS}$ (örneğin $-14\ \mathrm{LUFS}$ veya $-23\ \mathrm{LUFS}$) standardı neden önemlidir?
   *İpucu: Yalnız tepe seviyesine (dBFS) bakmak yerine algılanan ortalama yüksekliği farklı platformlarda tutarlı tutar.*
3. Belgesel bitirme projesinde katılımcı onam formu ve telif izinleri hangi araştırma aşamasında alınır?
   *İpucu: Çekimden önce yazılı olarak alınmalı ve kurguda kullanılan her arşiv/müzik materyali kaynakça dosyasına işlenmelidir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **M. McLuhan** — *Understanding Media*: Medya ekolojisi klasiği.
- **B. Kovach & T. Rosenstiel** — *The Elements of Journalism*: Doğruluk ve gazetecilik etiği.
- **R. McKee** — *Story*: Senaryo ve dramatik yapı rehberi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
