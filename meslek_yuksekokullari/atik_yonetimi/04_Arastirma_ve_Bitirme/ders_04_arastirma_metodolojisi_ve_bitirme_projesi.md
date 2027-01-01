[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Atık Yönetimi: Araştırma Metodolojisi ve Bitirme Projesi
### *Atık Yönetimi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Atık Yönetimi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Atık yönetimi ön lisans bitirme projelerinde araştırma metodolojisi, belediye ve sanayi tesislerinden alınan atık karakterizasyon verilerini depolama kapasitesi, geri kazanım oranı ve sızıntı suyu/sera gazı yüküyle ilişkilendirmeyi amaçlar. "Sıfır Atık" yaklaşımının somut mühendislik karşılığı, düzenli depolama sahalarına giden kütle ve hacmi azaltarak hem arazi ömrünü uzatmak hem de organik atıktan doğan metan ($\text{CH}_4$) emisyonunu önlemektir.

Saha çalışması ve bitirme raporlarında atık miktarı yalnızca ton/gün olarak değil, sıkıştırılmış arazi yoğunluğu ($t/m^3$) üzerinden yıllık dolgu hacmine ($m^3/yıl$) dönüştürülmelidir. Mevcut durum ile iyileştirilmiş kaynakta ayrıştırma senaryosunun depo kalan ömrü açısından kıyaslanması, yerel yönetimlerin yatırım ve konteyner dağıtım kararlarını doğrudan destekler.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Belediye Düzenli Depolama Sahası Ömrüne Geri Kazanım Oranının Etkisi

Bir ilçenin düzenli depolama sahasında kalan net boş hacim $V_{\text{kap}} = 1\,200\,000\text{ m}^3$ olarak ölçülmüştür. İlçede günlük toplanan kentsel katı atık miktarı $400\text{ ton/gün}$ (yıllık $146\,000\text{ ton/yıl}$) olup sahadaki ortalama sıkıştırılmış atık yoğunluğu $\rho = 0.85\text{ ton/m}^3$'tür (günlük örtü toprağı payı bu yoğunluk içinde basitleştirilmiş varsayılmıştır).

1. **Mevcut durum ($\%0$ ek ayrıştırma):**
$$V_0 = \frac{400 \times 365}{0.85} = \frac{146\,000}{0.85} \approx 171\,765\text{ m}^3/\text{yıl}$$
$$T_0 = \frac{1\,200\,000}{171\,765} \approx 6.99\text{ yıl}$$

2. **Kaynakta ayrıştırma projesi ($\%20$ geri kazanım/kompost yönlendirme):**
Sahaya giden atık $320\text{ ton/gün}$ ($116\,800\text{ ton/yıl}$) düzeyine iner:
$$V_1 = \frac{116\,800}{0.85} \approx 137\,412\text{ m}^3/\text{yıl} \implies T_1 = \frac{1\,200\,000}{137\,412} \approx 8.73\text{ yıl}$$

**Eleştirel Yorum:** Sadece $\%20$'lik ayrıştırma başarısı yeni bir depolama sahası yatırımını yaklaşık $1.74\text{ yıl}$ ($21\text{ ay}$) öteleyerek milyonlarca liralık kamulaştırma ve taban yalıtım maliyetinden tasarruf sağlar. Gerçek projelerde bu hesaba günlük örtü toprağı ($\approx \%10$–$15$) ve yıllık nüfus artış oranı da mutlaka eklenmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Atık Miktarını Ton Cinsinden Hesaplayıp Depo Hacmine (m³) Dönüştürürken Sıkıştırmayı İhmal Etmek:** Çöp kamyonundaki gevşek atık ile silindirle sıkıştırılmış düzenli depolama yoğunluğu tamamen farklıdır; yanlış yoğunluk depo ömrünü yıllarca saptırır.
2. **Geri Dönüştürülebilir Atıkları Karışık Topladıktan Sonra Tesiste Tamamını Kurtaracağını Sanmak:** Gıda ve sıvıyla kirlenen kâğıt ve plastiklerin büyük bölümü geri dönüştürülemez; gerçek verim ancak kaynakta ayrı biriktirmeyle elde edilir.
3. **Düzenli Depolama Sahasından Çıkan Metan Gazını Zararsız Hava Olarak Görmek:** Metan gazının 100 yıllık küresel ısınma potansiyeli $\text{CO}_2$'den yaklaşık 28 kat fazladır; yakma veya biyogaz enerji üretimi zorunludur.

---

## 7. Öz Değerlendirme Soruları

1. İlçede geri kazanım oranı %20 yerine %40'a çıkarılırsa aynı 1.2 M m³ depo sahası kaç yıl daha kullanılır?
   *İpucu: Günlük $240$ ton için yıllık hacmi hesaplayıp $1\,200\,000$'e bölün ve mevcut 6.99 yılla kıyaslayın.*
2. Hesaba yıllık %15 ek günlük örtü toprağı hacmi katılsaydı mevcut depo ömrü 6.99 yıldan kaça inerdi?
   *İpucu: $171\,765 \times 1.15$ yıllık toplam hacmi bularak kalan ömrü yeniden hesaplayın.*
3. Bitirme projenizde atık karakterizasyonu için konileme-dörtleme (quartering) örnekleme yöntemi neden uygulanır?
   *İpucu: Yüzlerce tonluk heterojen atık yığınından temsili ve yanlılıktan uzak laboratuvar numunesi elde etme gereğini açıklayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
