[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Hukuk ve Yapay Zeka Etiği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Hukuk ve Yapay Zeka Etiği · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Hukuk ve Yapay Zeka Etiği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Yapay zeka sistemlerinin kredi tahsisi, işe alım, sigorta fiyatlaması ve kamu güvenliği gibi yüksek etkili alanlara girmesi, etik ilkeleri soyut manifesto metinlerinden çıkarıp denetlenebilir hukuki ve endüstriyel standartlara dönüştürmüştür. Avrupa Birliği Yapay Zeka Yasası (EU AI Act) risk temelli yaklaşımı, NIST AI Risk Management Framework ve ISO/IEC 42001 yapay zeka yönetim sistemi standardı; şeffaflık, insan gözetimi, veri yönetişimi ve ayrımcılıkla mücadele için somut uyumluluk kanıtları talep eder.

Bu standartlar kademesinde hukukçular ile veri bilimcilerinin ortak çalışması kritik önemdedir. Bir modelin yüksek genel doğruluğa (accuracy) sahip olması, korunan demografik gruplara karşı sistemik bir ayrımcılık üretmediği anlamına gelmez. Eşitsiz Etki Oranı (Disparate Impact Ratio) gibi nicel adalet metrikleri, denetim raporlarında hukuki "dolaylı ayrımcılık" incelemesinin matematiksel başlangıç noktasını oluşturur.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kredi Skorlama Modelinde Eşitsiz Etki Oranı (Disparate Impact) ve Uyumluluk Denetimi

Yüksek riskli sınıfında değerlendirilen otomatik bir kredi onay modelinde, denetim döneminde A grubundan (referans/avantajlı grup) $1000$ başvurunun $600$'ü onaylanmış, B grubundan (korunan alt grup) $500$ başvurunun ise $210$'u onaylanmıştır. Denetim ölçütü olarak yaygın kullanılan beşte dört ($4/5 = 0.80$) kuralı esas alınmaktadır.

1. **Grup onay oranları:**
$$P(\hat{Y}=1 \mid A) = \frac{600}{1000} = 0.60\ (\%60.0)$$
$$P(\hat{Y}=1 \mid B) = \frac{210}{500} = 0.42\ (\%42.0)$$

2. **Eşitsiz Etki Oranı (DI):**
$$\text{DI} = \frac{P(\hat{Y}=1 \mid B)}{P(\hat{Y}=1 \mid A)} = \frac{0.42}{0.60} = 0.70$$

**Eleştirel Yorum:** $\text{DI} = 0.70$ değeri $0.80$ eşiğinin altında kaldığından dolaylı ayrımcılık açısından güçlü bir uyarı sinyali üretmektedir. $0.80$ eşiğine ulaşmak için B grubunda en az $0.80 \times 0.60 = \%48.0$ (yani $240$ onay) oranı veya bu farkın meşru, ölçülebilir kredi riskine dayandığının bağımsız denetimle kanıtlanması gerekir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Cinsiyet veya Etnik Köken Sütununu Veriden Silmenin Ayrımcılığı Önleyeceğini Sanmak:** Posta kodu, gelir kaynağı veya cihaz türü gibi vekil (proxy) değişkenler hassas nitelikleri dolaylı olarak kodlayarak ayrımcılığı yeniden üretir.
2. **Genel Model Doğruluğu Yüksekse Tüm Alt Gruplarda Adil Olduğunu Varsaymak:** Azınlık grubu veri setinde küçük paya sahipse o gruptaki ciddi hata ve ret oranları genel doğruluk ortalamasında tamamen gizlenir.
3. **AB Yapay Zeka Yasasının Tüm Modelleri Aynı Sıkı Yasaklara Tabi Tuttuğunu Düşünmek:** Yasa risk temellidir; kabul edilemez riskli sistemler yasaklanır, yüksek riskli sistemler sıkı denetime alınır, düşük riskli sistemler ise yalnızca şeffaflık yükümlülüğü taşır.

---

## 6. Öz Değerlendirme Soruları

1. A grubu onay oranı %60 iken B grubunda 210 yerine 250 kişi onaylansaydı DI değeri 0.80 eşiğini geçer miydi?
   *İpucu: 250 / 500 = 0.50 oranını 0.60'a bölerek yeni DI değerini hesaplayın.*
2. Eşit onay oranı (demographic parity) ile eşit fırsat (equal opportunity / eşit TPR) kriterleri ne zaman birbirleriyle çelişebilir?
   *İpucu: Gruplar arasında gerçek temel geri ödeme oranlarının farklı olduğu durumlarda iki adalet metriğinin aynı anda sağlanamayabileceğini düşünün.*
3. ISO/IEC 42001 standardı kapsamında yüksek riskli bir karar sisteminde 'insan gözetimi' (human-in-the-loop) hangi somut yetkiyi gerektirir?
   *İpucu: Gözetmenin yalnızca onay butonuna basması yerine kararı reddetme, gerekçe görme ve otomasyon yanlılığından kaçınma koşullarını açıklayın.*

---

## 7. Hukuk ve Yapay Zeka Etiği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
