[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Kamu Güvenliği Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Kamu Güvenliği Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Kamu Güvenliği Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Kamu Güvenliği Mühendisliği, kentsel altyapıların, ulaşım merkezlerinin ve kritik kamu tesislerinin doğal afetler, sabotaj ve insan kaynaklı tehditlere karşı dayanıklılığını sağlayan kurumsal bir standartlaştırma disiplinidir. Tarihsel olarak reaktif olay müdahalesine odaklanan yaklaşım, CPTED (Çevresel Tasarım Yoluyla Suç Önleme), ISO 22301 iş sürekliliği yönetimi ve NATO kritik altyapı dirençlilik ilkeleriyle proaktif mimari güvenliğe evrilmiştir.

Kademe 06 sertifikasyon çerçevesi, güvenlik sistemlerinin "kuruldu ve çalışıyor" varsayımı yerine matematiksel güvenilirlik (reliability) ve yedeklilik (redundancy) hesaplarıyla denetlenmesini şart koşar. Seri bağlı tekil darboğazlar toplam sistem başarısını hızla düşürürken, bağımsız paralel besleme hatları kesinti olasılığını karesel olarak azaltarak yüksek erişilebilirlik standartlarını karşılar.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kritik Güvenlik Sisteminde Seri-Paralel Güvenilirlik ve Kesinti Hesabı

Bir havalimanı çevre güvenlik sisteminde üç ana blok seri çalışmaktadır: (A) kamera/sensör ağı ($R_A = 0{,}99$), (B) görüntü analiz sunucusu ($R_B = 0{,}98$) ve (C) güç/haberleşme besleme bloğu. Tekil besleme hattının yıllık güvenilirliği $0{,}95$ olduğundan, kesinti riskini düşürmek için birbirinden bağımsız iki paralel besleme hattı kurulmuştur.

1. **Paralel besleme bloğunun eşdeğer güvenilirliği ($R_C$):**
$$R_C = 1 - (1 - 0{,}95)(1 - 0{,}95) = 1 - (0{,}05)^2 = 1 - 0{,}0025 = 0{,}9975$$
Tekil hatta $\%5{,}00$ olan arıza olasılığı yedeklilikle $\%0{,}25$'e inmiştir.
2. **Toplam seri sistem güvenilirliği ($R_s$):**
$$R_s = R_A \times R_B \times R_C = 0{,}99 \times 0{,}98 \times 0{,}9975 \approx 0{,}96777 \quad (\%96{,}78)$$
3. **Mühendislik yorumu:** En zayıf halka artık yedekli güç bloğu ($0{,}9975$) değil, tekil görüntü analiz sunucusudur ($0{,}98$). Sistem güvenilirliğini $\%98$'in üzerine çıkarmak için ikinci bir yedek kamera değil, aktif-pasif sunucu kümesi (cluster) kurulmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **İki Yedek Hat Aynı Kanaldan Geçerse Tam Paralel Güvenilirlik Sağlanır:** Ortak nedenli arıza (common-cause failure; ör. aynı kazıda iki kablonun birden kopması) bağımsızlık varsayımını bozar.
2. **Sistem Güvenilirliği Alt Bileşenlerin Ortalamasıdır:** Seri bağlı sistemde güvenilirlik çarpımsal düşer; toplam değer her zaman en zayıf tekil bileşenden bile daha düşüktür.
3. **Sadece Kamera Sayısını Artırmak CPTED Standardını Sağlar:** Doğal gözetim, aydınlatma, erişim kontrolü ve alan sahiplenme gibi fiziksel-mimari önlemler teknolojik gözetimle birlikte tasarlanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Eğer görüntü analiz sunucusu (B) da 0,98 güvenilirliğe sahip paralel bir yedek sunucuyla eşleştirilirse yeni sistem güvenilirliği $R_s$ kaç olur?
   *İpucu: Önce $R_B' = 1 - (0{,}02)^2 = 0{,}9996$ değerini bulup $0{,}99 \times 0{,}9996 \times 0{,}9975$ çarpımını hesaplayın.*
2. Yılda 8.760 saat hizmet veren bir tesiste %96,78 kullanılabilirlik yaklaşık kaç saatlik kesintiye karşılık gelir?
   *İpucu: Kesinti oranı $1 - 0{,}96777 = 0{,}03223$ değerini 8.760 saat ile çarpın.*
3. ISO 22301 iş sürekliliği denetiminde neden yalnızca yedek güç kaynağının varlığı değil, periyodik yük altında devreye alma testi şart koşulur?
   *İpucu: Bekleme modundaki gizli arızaların (latent failure) gerçek kriz anına kadar fark edilememe riskini açıklayın.*

---

## 7. Kamu Güvenliği Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
