[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Asansör Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Asansör Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Asansör Teknolojisi** önlisans programındaki mekanik, elektrik-elektronik kumanda, tahrik sistemleri, montaj ve periyodik bakım birikimini; zorunlu AB/TSE standartlarına, MYK belgelerine ve doğrulanabilir bir teknik portfolyoya dönüştürmek amacıyla hazırlanmıştır.

---

## 1. Ulusal ve Uluslararası Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon / Mevzuat | Yetkili Kurum | Kapsam, Güvenlik Sınıfı ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Asansör Tasarım ve Montaj** | **TS EN 81-20** | TSE / CEN | İnsan ve yük taşıyan asansörlerin yapım ve montajı için temel güvenlik kuralları (ESKİ EN 81-1/2’nin yerini almıştır). |
| **Hesaplamalar ve Deneyler** | **TS EN 81-50** | TSE / CEN | Asansör bileşenlerinin (halat, fren, tampon, ray, kılavuz) tasarım kuralları, matematiksel hesaplamaları ve tip testleri. |
| **Mevcut Asansörlerin İyileştirilmesi** | **TS EN 81-80 (SNEL)** | TSE / CEN | Eski asansörlerdeki 74 risk maddesinin tespit edilip modern güvenlik seviyesine yükseltilmesi rehberi. |
| **Yasal Yönetmelik ve CE** | **Asansör Yönetmeliği (2014/33/AB)** | Sanayi ve Teknoloji Bakanlığı | Piyasaya arz edilen asansör ve güvenlik aksamlarının (paraşüt, hız regülatörü, kapı kilitleri, tampon) CE uygunluk ve AB tip incelemesi. |
| **Periyodik Kontrol** | **Asansör Periyodik Kontrol Yönetmeliği** | Sanayi ve Teknoloji Bakanlığı / A Tipi Muayene | Yıllık zorunlu denetimler ve renkli bilgi etiketi sınıflandırması: **Kırmızı** (güvensiz), **Sarı** (kusurlu), **Mavi** (hafif kusurlu), **Yeşil** (uygun). |
| **Bakım ve İşletme** | **Asansör İşletme ve Bakım Yön. & TS EN 13015** | Bakanlık / TSE | Aylık zorunlu bakım kapsamı, bakım sözleşmesi, arıza müdahale süreleri ve kayıt defteri/bakım raporu zorunluluğu. |
| **Mesleki Yeterlilik** | **MYK Asansör Montajcısı / Bakım ve Onarımcısı (Seviye 3–4)** | MYK / TÜRKAK | Tehlikeli ve çok tehlikeli işler kapsamında uygulamalı performans ve teorik sınavla alınan ulusal yeterlilik belgesi. |
| **Makine Elektriği ve İSG** | **TS EN 60204-1, ISO 45001 & 6331 Sayılı Kanun** | TSE / ISO / ÇSGB | Yüksekte çalışma, kuyu içi kurtarma, kilitleme-etiketleme (LOTO), makine dairesi topraklama ve kaçak akım koruması. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Yol Haritası

Asansör montaj, revizyon, bakım firmaları ve A tipi muayene kuruluşlarında görev almak için önerilen hazırlık dağılımı:

1. **TS EN 81-20 / 81-50 Güvenlik Bileşenleri (%30):** Hız regülatörü, kaymalı/ani fren tertibatı (paraşüt), kapı kilitleri, kuyu dibi/üst güvenlik boşlukları, sığınma alanları ve enerji depolayan/sönümleyen tamponlar.
2. **Elektrik, Kumanda ve Sürücü Sistemleri (%25):** 3 fazlı asenkron/senkron (dişlisiz) motorlar, VVVF frekans konvertörleri, güvenlik devresi (seri kontaklar), enkoder geri beslemesi ve EN 81-20 revizyon kumandası.
3. **Mekanik Montaj, Halat ve Ray Ayarı (%25):** Kılavuz ray şakülleme, karşı ağırlık balans (%45–50), cer kasnağı yiv kontrolü, halat uzama/tel kopması toleransları ve hidrolik silindir bakımı.
4. **Periyodik Muayene, Kurtarma ve İSG (%20):** Kırmızı/sarı/mavi/yeşil etiket kriterleri, acil kurtarma prosedürü (UPS/manuel), LOTO ve yüksekte çalışma/emniyet kemeri standartları.

---

## 3. Uygulamalı Hesaplama ve Periyodik Kontrol Senaryosu

### A. Asansör Çekiş Halatı Güvenlik Katsayısı ve Çekiş Yükü Kontrolü
**Senaryo:** 630 kg (8 kişilik) beyan yüküne ($Q$) ve 750 kg kabin ağırlığına ($P$) sahip 1:1 askılı bir elektrikli asansörde **4 adet** çelik tel halat kullanılmaktadır. Her bir halatın minimum kopma yükü $F_{\text{min}} = 48\text{ kN}$’dur. Beyan yükündeki statik güvenlik katsayısını ($S_f$) hesaplayıp TS EN 81-50 asgari eşiği (**$S_f \ge 12$**, üç veya daha fazla halatlı çekiş kasnaklı sistemler için basitleştirilmiş kontrol sınırı) ile karşılaştırınız ($g = 9,81\text{ m/s}^2$).

**Çözüm:**
1. **Toplam Askı Yükü ($W$):**
   $$W = (P + Q) \cdot g = (750 + 630) \times 9,81 = 1380 \times 9,81 \approx \mathbf{13.537,8\text{ N}} \approx \mathbf{13,54\text{ kN}}$$
2. **Toplam Minimum Kopma Yükü:**
   $$F_{\text{top}} = 4 \times 48 = \mathbf{192\text{ kN}}$$
3. **Basitleştirilmiş Statik Güvenlik Katsayısı:**
   $$S_f = \dfrac{F_{\text{top}}}{W} = \dfrac{192}{13,54} \approx \mathbf{14,18}$$
4. **Değerlendirme:** $14,18 \ge 12$ olduğundan halatlar statik yük açısından güvenli aralıktadır. *(Not: Tam TS EN 81-50 uygunluk hesabında kasnak çapı/halat çapı oranı $D/d \ge 40$, halat yiv açısı, saptırma kasnağı eşdeğer sayısı ve hareketli halat ağırlığı da ayrıca eklenir.)*

### B. Kuyu ve Makine Dairesi Hızlı Etiket Kontrol Listesi
- [ ] **Kabin Kapı Kilidi / Fotosel:** Hareket halindeyken kapı açılma/köprüleme imkânı yok; ışık perdesi kesildiğinde kapı geri açılıyor.
- [ ] **Hız Regülatörü ve Paraşüt:** Mühürlü ve kalibrasyon etiketi güncel; halat gergi makarası şalteri devrede.
- [ ] **Kuyu Dibi Güvenliği:** Kuyu dibi stop butonu, aydınlatma, merdiven ve su/yağ birikintisi kontrolü uygun.
- [ ] **Etiket Kararı:** Güvenlik devresi/kilit/fren kusuru = **Kırmızı** (kullanılamaz, 60 gün); eksiklik ancak ani can tehlikesi yok = **Sarı** (120 gün); hafif kusur = **Mavi**.

---

## 4. Profesyonel Portfolyo ve Belgelendirme Kontrol Listesi

- [ ] **Elektrik Kumanda Şeması Okuma/Çizim Seti:** Güvenlik devresi, kapı köprüleme ve revizyon kutusu çizim analizi.
- [ ] **Halat, Ray ve Motor Boyutlandırma Hesap Föyü:** TS EN 81-50 referanslı Excel/Calc hesap şablonu.
- [ ] **Aylık Bakım Raporu Örneği:** TS EN 13015 kapsamında madde madde işaretlenmiş saha bakım formu.
- [ ] **Acil Kurtarma Talimat Kartı:** Elektrik kesintisinde fren açma ve kabini kat seviyesine getirme adım listesi.

---

## 5. Kariyer Merdiveni ve DGS Geçiş Seçenekleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Asansör Bakım/Montaj Teknikeri | Aylık periyodik bakım, basit arıza giderme ve montaj ekip desteği. |
| **Deneyimli (2–5 yıl)** | Kıdemli Arıza-Revizyon Teknikeri, Forman | VVVF parametre ayarı, modernizasyon, devreye alma ve şantiye koordinasyonu. |
| **Yönetici (5+ yıl)** | Bakım Şefi, A Tipi Muayene Teknik Sorumlusu (mühendis ekibiyle), Servis Müdürü | Portfolyo yönetimi, kırmızı etiket takip, ekip İSG ve taşeron denetimi. |
| **DGS / Lisans Geçişi** | Makine Mühendisliği, Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği | ÖSYM DGS ile lisans tamamlama (güncel kılavuz esastır). |

---

## 6. Öz Değerlendirme Soruları

1. **TS EN 81-20** ile **TS EN 81-50** arasındaki temel kapsam farkı nedir?
   - *Yanıt İpucu:* TS EN 81-20 asansörün genel yapım, güvenlik mesafesi ve montaj şartlarını; TS EN 81-50 ise güvenlik bileşenlerinin hesap, tasarım kuralları ve tip deneylerini kapsar.
2. Yıllık periyodik kontrolde **Kırmızı Etiket** alan bir asansör için yasal süreç nasıl işler?
   - *Yanıt İpucu:* Asansör can güvenliği açısından tehlikelidir; kullanımına izin verilmez, bina sorumlusu 60 gün içinde eksikleri giderip takip kontrolüne başvurmalıdır; aksi halde ilgili idare tarafından mühürlenir.
3. Dişlisiz senkron motorlu asansörlerde karşı ağırlık dengesi neden yaklaşık %45–50 beyan yüküne göre ayarlanır?
   - *Yanıt İpucu:* Boş veya tam yüklü kabinde çekiş motoruna binen maksimum moment/enerji tüketimini en aza indirmek ve cer kasnağı sürtünme dengesini sağlamak için.
4. Bakım sırasında kuyu üstüne çıkan bir teknikerin **LOTO** ve revizyon kumandasında ilk uyguladığı güvenlik adımı nedir?
   - *Yanıt İpucu:* Kuyu kapısı emniyetini doğrulamak, kabin üstü stop butonuna basmak, normal/revizyon anahtarını revizyon konumuna alarak dış/kabin çağrılarını devre dışı bırakmaktır.
5. Mevcut asansörde halat çapında nominal değere göre aşırı incelme veya yoğun tel kopması gözlenirse hangi karar verilir?
   - *Yanıt İpucu:* Halatların tamamı takım halinde yenilenir; tek halat değişimi yük dağılımını bozacağı için uygun değildir.

---

## Kaynakça

- T.C. Sanayi ve Teknoloji Bakanlığı. *Asansör Yönetmeliği (2014/33/AB)*, *Asansör İşletme ve Bakım Yönetmeliği* ve *Asansör Periyodik Kontrol Yönetmeliği*.
- Türk Standardları Enstitüsü (TSE) / CEN. *TS EN 81-20*, *TS EN 81-50*, *TS EN 81-80*, *TS EN 13015*, *TS EN 60204-1*.
- Mesleki Yeterlilik Kurumu (MYK). *Asansör Montajcısı* ve *Asansör Bakım ve Onarımcısı Ulusal Yeterlilikleri*.
- T.C. Mevzuat Bilgi Sistemi. *6331 Sayılı İş Sağlığı ve Güvenliği Kanunu*.
- ISO. *ISO 45001:2018 İş Sağlığı ve Güvenliği Yönetim Sistemleri*.
