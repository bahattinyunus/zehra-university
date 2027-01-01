[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Açık Kaynak İstihbaratı (OSINT): Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Açık Kaynak İstihbaratı (OSINT) · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Açık Kaynak İstihbaratı (OSINT)** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Açık Kaynak İstihbaratı (OSINT), halka açık uydu görüntüleri, sosyal medya akışları, gemi/uçak konum verileri (AIS/ADS-B) ve ticari sicil kayıtlarının yasal ve etik sınırlar içinde toplanıp doğrulanması disiplinidir. BM İnsan Hakları Yüksek Komiserliği tarafından yayımlanan *Berkeley Protocol on Digital Open Source Investigations* ile ISO/IEC 27037 standartları, açık kaynak bulgusunun söylenti olmaktan çıkıp mahkeme veya politika düzeyinde güvenilir kanıta dönüşmesi için coğrafi doğrulama (geolocation), zamansal doğrulama (chronolocation) ve bütünlük kaydı şartlarını tanımlar.

Kademe 06 sertifikasyon çerçevesi, bir OSINT doğrulama hattının başarımını yalnızca "doğru bildiklerim" üzerinden değil; karmaşıklık matrisi (TP, FP, FN, TN), kesinlik (Precision), duyarlılık (Recall) ve $F_1$ skoru ile nicel olarak ölçer. Yanlış bilginin (dezenformasyon) yüksek olduğu ortamlarda yanlış alarmların (FP) maliyeti hızla büyür.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **İnsancıl & Savaş Hukuku** | **Cenevre Sözleşmeleri** | ICRC | Silahlı çatışma hukuku ve sivillerin korunması. |
| **Deniz Hukuku** | **UNCLOS (1982)** | BM | Deniz yetki alanları, geçiş ve kaynak hakları. |
| **İnsan Hakları** | **AİHS / BM Sözleşmeleri** | AK / BM | Temel hak ve özgürlüklerin uluslararası koruması. |
| **Analitik Standart** | **ICD 203 (Analytic Tradecraft)** | ODNI | İstihbarat/analiz nesnellik ve belirsizlik ölçütleri. |
| **İyi Düzenleme** | **OECD Regulatory Policy** | OECD | Kamu politikası ve düzenleyici etki değerlendirmesi. |
| **Veri & Siber Uyum** | **KVKK / GDPR / Tallinn Manual** | AB / NATO CCDCOE | Veri koruma ve siber alanda uluslararası hukuk. |

---

## 2. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuram ve Normatif Temeller (%25):** Hukuk kaynakları, devlet kuramları ve ilkeler.
2. **Strateji ve Uluslararası Sistem (%25):** Aktör analizi, oyun teorisi ve kriz yönetimi.
3. **Analiz Metodolojisi ve OSINT (%25):** ACH, kaynak doğrulama ve önyargı kontrolü.
4. **Politika ve Müzakere (%25):** Vaka çözümü, hukuki görüş ve iletişim.

---

## 3. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Politika Brifingi (Policy Brief):** 1–2 sayfalık karar verici özeti ve seçenek analizi.
- [ ] **ACH Analiz Matrisi:** Hipotezler, kanıt ağırlıkları ve erken uyarı göstergeleri.
- [ ] **Hukuki / Antlaşma İncelemesi:** İçtihat ve normlar hiyerarşisi ışığında gerekçeli görüş.
- [ ] **Kriz Senaryosu Tatbikat Notu:** Çok aktörlü risk ve diplomasi stratejisi.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: OSINT Doğrulama Hattında Kesinlik, Duyarlılık ve $F_1$ Performansı

Bir kriz bölgesinden toplanan $500$ açık kaynak iddiasının uzman ekiple gerçeğe uygunluğu etiketlenmiştir. Gerçekte $80$ iddia doğrulanabilir gerçek olay, $420$ iddia ise manipüle edilmiş veya eski kayıttır. Yarı otomatik OSINT triyaj sistemi şu sonuçları üretmiştir: doğru pozitif $TP = 68$, yanlış negatif $FN = 12$, yanlış pozitif $FP = 21$ ve doğru negatif $TN = 399$.

1. **Kesinlik (Precision — doğrulanan diye işaretlenenlerin kaçı gerçekten doğru?):**
$$P = \frac{TP}{TP + FP} = \frac{68}{68 + 21} = \frac{68}{89} \approx 0{,}7640 \quad (\%76{,}40)$$
2. **Duyarlılık (Recall — gerçek olayların kaçı yakalandı?):**
$$R = \frac{TP}{TP + FN} = \frac{68}{68 + 12} = \frac{68}{80} = 0{,}8500 \quad (\%85{,}00)$$
3. **Harmonik ortalama ($F_1$ skoru):**
$$F_1 = \frac{2PR}{P + R} = \frac{2(0{,}7640)(0{,}8500)}{0{,}7640 + 0{,}8500} \approx 0{,}8047$$
4. **Operasyonel yorum:** Toplam doğruluk $(68+399)/500 = \%93{,}4$ yüksek görünse de kriz brifingine gönderilen her $4$ iddiadan yaklaşık $1$'i ($1 - 0{,}764 = \%23{,}6$) hâlâ yanlıştır; ikinci aşama insan doğrulaması zorunludur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **%93,4 Genel Doğruluk Kusursuz Bir OSINT Filtresi Gösterir:** Dengesiz veri setinde (420 yanlış / 80 doğru) her şeye 'yanlış' diyen bir sistem bile %84 doğruluk alır; $P$, $R$ ve $F_1$ raporlanmalıdır.
2. **Açık Kaynak Veriyi İndirmek İçin Ekran Görüntüsü Yeterlidir:** Ekran görüntüsü kolayca düzenlenebilir; Berkeley Protokolü orijinal URL, HTTP başlığı, WARC arşivi ve SHA-256 zaman damgasını şart koşar.
3. **Halka Açık Olmak Her Türlü Veri Birleştirmenin Sınırsızca Yapılabileceği Anlamına Gelir:** Kişisel verilerin korunması (KVKK/GDPR) ve operasyonel güvenlik (OPSEC) sınırları açık kaynak araştırmalarında da geçerlidir.

---

## 6. Öz Değerlendirme Soruları

1. Erken uyarı senaryosunda tek bir gerçek saldırı sinyalini kaçırmak ($FN$) felaket yaratıyorsa hangi metrik ($P$ mi, $R$ mi) önceliklendirilir?
   *İpucu: Yanlış alarm maliyeti ile kaçırılan olay maliyeti arasındaki asimetriyi açıklayın.*
2. Triyaj eşiği sıkılaştırılarak yanlış pozitif sayısı 21'den 8'e düşürülürse (TP=60, FN=20 kalır) yeni Precision ve Recall değerleri kaç olur?
   *İpucu: $60/68$ ve $60/80$ oranlarını hesaplayarak kesinlik-duyarlılık ödünleşimini gösterin.*
3. Bir video dosyasındaki gölge boyu ve güneş açısı analizi (chronolocation) hangi ek metadata sahteciliğini yakalamaya yarar?
   *İpucu: Sosyal medya platformlarının EXIF verisini sildiği veya manipüle edilmiş tarihlerle yeniden yükleme yapıldığı durumları tartışın.*

---

## 7. Açık Kaynak İstihbaratı (OSINT) Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
