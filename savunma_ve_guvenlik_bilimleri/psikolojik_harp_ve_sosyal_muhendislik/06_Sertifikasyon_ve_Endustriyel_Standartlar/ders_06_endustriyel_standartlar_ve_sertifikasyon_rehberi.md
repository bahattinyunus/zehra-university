[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Psikolojik Harp ve Sosyal Mühendislik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Psikolojik Harp ve Sosyal Mühendislik · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Psikolojik Harp ve Sosyal Mühendislik** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Psikolojik harekât ve sosyal mühendislik tehditleri, teknik güvenlik duvarlarını değil doğrudan insan algısını, bilişsel önyargıları ve kurumsal güven protokollerini hedef alır. Savunma ve kurumsal siber güvenlik dünyasında bu tehditlere karşı geliştirilen standartlar (NIST SP 800-50 farkındalık eğitimi, ISO/IEC 27001 insan kaynakları güvenliği kontrolleri ve NATO bilişsel güvenlik doktrinleri), ölçülebilir simülasyon testleri ve düşük yanlış-alarm yorgunluğu üzerine kuruludur.

Kurumsal bir savunma operasyonu yöneticisi, yalnızca oltalama (phishing) testindeki tıklama oranını değil; şüpheli ileti tespit ve raporlama sistemlerinin temel oran yanılgısına (base rate fallacy) karşı nasıl davrandığını da anlamalıdır. Çok nadir gerçekleşen gerçek saldırılarda yüksek doğruluklu görünen bir otomatik uyarı sistemi bile şaşırtıcı derecede fazla yanlış pozitif üreterek analist yorgunluğuna yol açabilir.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Oltalama (Phishing) Algılama Sisteminde Bayes Teoremi ve Analist Alarm Yorgunluğu

Bir kamu kurumunun e-posta ağındaki iletilerin gerçekte yalnızca $\%1$'i ($P(S) = 0.01$) hedefli sosyal mühendislik/oltalama saldırısıdır. Kullanılan yapay zeka destekli filtre gerçek saldırıların $\%90$'ını yakalamakta (duyarlılık $P(+\mid S) = 0.90$), ancak masum e-postaların $\%5$'ini yanlışlıkla şüpheli olarak işaretlemektedir (yanlış pozitif oranı $P(+\mid S^c) = 0.05$).

**Bayes teoremiyle bir alarmın gerçekten saldırı çıkma olasılığı (PPV):**
$$P(S \mid +) = \frac{P(+\mid S)P(S)}{P(+\mid S)P(S) + P(+\mid S^c)P(S^c)}$$
$$P(S \mid +) = \frac{0.90 \times 0.01}{(0.90 \times 0.01) + (0.05 \times 0.99)} = \frac{0.009}{0.009 + 0.0495} = \frac{0.009}{0.0585} \approx \%15.38$$

**Eleştirel Yorum:** Görünürde $\%90$ yakalama ve $\%95$ özgüllüğe sahip başarılı bir sistemde bile güvenlik analistinin önüne düşen her $100$ alarmdan yaklaşık $85$'i yanlıştır ($\%84.6$). Bu yapısal temel oran etkisi anlaşılmazsa analistler bir süre sonra alarmları refleksle kapatmaya (alert fatigue) başlar ve tam da gerçek bir bilişsel/sosyal mühendislik saldırısı gözden kaçar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüzde 90 Duyarlılıklı Bir Filtrenin Verdiği Her Alarmın %90 İhtimalle Gerçek Saldırı Olduğunu Sanmak:** Bu klasik temel oran yanılgısıdır; gerçek saldırılar nadir olduğunda yanlış pozitiflerin mutlak sayısı gerçek alarmları gölgede bırakır.
2. **Yıllık Tek Seferlik Sunum Eğitiminin Sosyal Mühendisliğe Karşı Yeterli Olduğunu Düşünmek:** Aciliyet, otorite ve korku tetikleyicileri stres altında bilişsel kısayolları devreye sokar; düzenli mikro-tatbikat ve cezalandırıcı olmayan raporlama kültürü gerekir.
3. **Yüksek Teknik Zeka veya Kıdemin Manipülasyon Saldırılarına Karşı Bağışıklık Sağladığını Varsaymak:** Üst düzey yöneticiler (whaling/BEC) özel istihbaratla hedeflenir ve yoğun zaman baskısı altında karar verdiklerinden çok sık hedef alınırlar.

---

## 6. Öz Değerlendirme Soruları

1. Gerçek oltalama oranı %1'den %5'e yükseldiği bir kriz haftasında aynı filtrenin PPV değeri kaça çıkar?
   *İpucu: Bayes payını $0.90 \times 0.05$, paydasını $0.045 + 0.05 \times 0.95$ alarak yeniden hesaplayın.*
2. Yanlış pozitif oranı %5'ten %1'e düşürülürse (temel oran yine %1) alarm yorgunluğu nasıl değişir?
   *İpucu: Yeni PPV değerini ($0.009 / (0.009 + 0.0099)$) bularak önceki %15.38 ile karşılaştırın.*
3. Kurumsal bilişsel güvenlikte 'cezalandırmak yerine ödüllendirici raporlama' kültürü neden saldırı süresini (dwell time) kısaltır?
   *İpucu: Hata yapan personelin korkup olayı gizlemesi ile hemen bildirip hasarı sınırlaması arasındaki farkı açıklayın.*

---

## 7. Psikolojik Harp ve Sosyal Mühendislik Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
