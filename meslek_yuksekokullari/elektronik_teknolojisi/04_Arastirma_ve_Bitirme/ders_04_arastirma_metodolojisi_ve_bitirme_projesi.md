[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Elektronik Teknolojisi: Araştırma Metodolojisi ve Bitirme Projesi
### *Elektronik Teknolojisi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Elektronik Teknolojisi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Elektronik teknolojisinde araştırma metodolojisi ve bitirme projesi, devre şeması çizmek veya hazır bir geliştirme kartını çalıştırmakla sınırlı kalmaz; ölçülmüş gerçek performansın teorik hesapla karşılaştırılmasını gerektirir. Sensör okuma, güç elektroniği ve gömülü sistem projelerinde en sık karşılaşılan problem, istenen işaretin üzerine binen yüksek frekanslı anahtarlama gürültüsü veya şebeke enterferansıdır.

Bu aşamada metodolojik disiplin, bir analog RC alçak geçiren filtrenin kesim frekansını ($f_c$) ve hedef gürültü frekansındaki zayıflatmasını (dB) teorik olarak hesaplamayı, ardından osiloskop veya spektrum analizörle deneysel Bode grafiğini doğrulamayı kapsar. Kuram ile ölçüm arasındaki küçük farklar (parazitik kapasitans, komponent toleransı) dürüstçe raporlandığında bitirme projesi endüstriyel mühendislik kalitesine ulaşır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sensör Çıkışı İçin 1. Derece RC Alçak Geçiren Filtre Tasarımı ve dB Zayıflatma

Bir mikrodenetleyici ADC girişine bağlanan düşük frekanslı sıcaklık/basınç sensörünün sinyalinde $10\text{ kHz}$ anahtarlama gürültüsü tespit edilmiştir. Gürültüyü bastırmak için $R = 10\text{ k}\Omega$ ve $C = 10\text{ nF}$ değerlerinde birinci dereceden pasif RC alçak geçiren filtre tasarlanmıştır.

1. **Kesim frekansı ($-3\text{ dB}$ noktası):**
$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \times 10^4 \times 10^{-8}} = \frac{1}{2\pi \times 10^{-4}} \approx 1591.5\text{ Hz}$$

2. **$f = 10\text{ kHz}$ gürültü frekansındaki genlik oranı ve dB zayıflatma:**
$$|H(10\text{ kHz})| = \frac{1}{\sqrt{1 + (f / f_c)^2}} = \frac{1}{\sqrt{1 + (10000 / 1591.5)^2}} \approx \frac{1}{\sqrt{40.48}} \approx 0.1572$$
$$|H|_{\text{dB}} = 20 \log_{10}(0.1572) \approx -16.07\text{ dB}$$

**Eleştirel Yorum:** Filtre, $10\text{ kHz}$ gürültü genliğini yaklaşık $\%84.3$ oranında azaltmaktadır. Ancak bu değerin korunabilmesi için ADC giriş empedansının $R = 10\text{ k}\Omega$'dan çok daha büyük olması gerekir; aksi hâlde yükleme etkisi hem DC kazancı düşürür hem de gerçek kesim frekansını yukarı kaydırır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kesim Frekansının ($f_c$) Üstündeki Tüm Sinyallerin Aniden Sıfıra Düştüğünü Sanmak:** Birinci derece filtre tuğla duvar değildir; kesim frekansının üzerinde yalnızca on katlık frekans artışı başına -20 dB/dekat eğimle kademeli zayıflama sağlar.
2. **Sadece Teorik Hesaba Güvenip Komponent Toleransını (%1–%10) Göz Ardı Etmek:** Özellikle seramik kapasitörlerde DC gerilim ve sıcaklık bağımlılığı nedeniyle efektif kapasitans nominal değerin %20–40 altına inebilir.
3. **Genlik Oranını dB'ye Çevirirken 10 log₁₀ İle 20 log₁₀ Formüllerini Karıştırmak:** Güç oranları $10\log_{10}(P_2/P_1)$ ile, gerilim ve akım genlik oranları ise $20\log_{10}(V_2/V_1)$ ile hesaplanır.

---

## 7. Öz Değerlendirme Soruları

1. Aynı dirençle ($10\text{ k}\Omega$) daha güçlü bastırma için kapasitör 10 nF yerine 100 nF yapılırsa yeni $f_c$ kaç Hz olur?
   *İpucu: Payda 10 katına çıktığında kesim frekansının yaklaşık 159.2 Hz'e indiğini hesaplayın.*
2. 10 kHz gürültüde yaklaşık -40 dB zayıflatma gerekiyorsa birinci derece yerine hangi devre mimarisine geçilir?
   *İpucu: İkinci derece Sallen-Key aktif filtre (-40 dB/dekat) veya daha düşük kesim frekansı ödünleşimini açıklayın.*
3. ADC örnekleme frekansı 2 kHz ise 1.59 kHz kesim frekanslı bu filtre örtüşme (aliasing) hatasını önlemek için yeterli midir?
   *İpucu: Nyquist sınırının (1 kHz) üzerinde sinyallerin süzülmeden geçtiğini hatırlatarak değerlendirin.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
