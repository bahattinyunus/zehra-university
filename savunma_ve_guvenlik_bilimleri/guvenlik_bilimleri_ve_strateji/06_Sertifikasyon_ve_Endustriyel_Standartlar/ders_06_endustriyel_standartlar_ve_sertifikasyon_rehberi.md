[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Güvenlik Bilimleri ve Strateji: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Güvenlik Bilimleri ve Strateji · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Güvenlik Bilimleri ve Strateji** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Güvenlik Bilimleri ve Strateji, John Herz ve Robert Jervis'in tanımladığı "güvenlik ikilemi" (security dilemma) ile John Nash'in dengeleri üzerinden devletlerin ve kurumların stratejik etkileşimlerini modelleyen kuramsal ve kurumsal bir disiplindir. Silahların kontrolü anlaşmaları, şeffaflık önlemleri ve uluslararası doğrulama rejimleri (ör. AGİT Viyana Belgesi, IAEA denetimleri) aslında tek seferlik bir Mahkumlar İkilemi'ni tekrarlanan oyuna dönüştürerek işbirliğini rasyonel kılan kurumsal mekanizmalardır.

Kademe 06 kurumsal çerçevesi, stratejik güven inşasının soyut iyi niyet çağrılarına değil; tarafların gelecekteki kazançlara verdiği önemi temsil eden iskonto faktörü ($\delta$) eşiğine dayandığını gösterir. İzleme mekanizması ne kadar güvenilirse ihlalin tespiti ve karşılık verme hızı o kadar yükselir; böylece barışçıl işbirliği Nash dengesi olarak sürdürülebilir hâle gelir.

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tekrarlanan Güvenlik İkileminde İşbirliği Eşiği (Tetik Stratejisi)

İki devlet arasındaki simetrik silahlanma/işbirliği oyununda tek dönemlik getiriler şöyledir: karşılıklı kısıtlama/işbirliği $(3,\;3)$, tek taraflı silahlanma avantajı $(5,\;0)$, sömürülme $(0,\;5)$ ve karşılıklı silahlanma yarışı $(1,\;1)$. Tek seferlik oyunda baskın strateji silahlanmadır ve Nash dengesi $(1,\;1)$'dir.

1. **Tekrarlanan oyun ve Acımasız Tetik (Grim Trigger) stratejisi:** Her iki taraf "karşı taraf ihlal etmedikçe işbirliği yap, ihlal ederse sonsuza dek silahlan" stratejisini uygular. İskonto faktörü $\delta \in (0,1)$ geleceğin bugünkü ağırlığıdır.
2. **Sürekli işbirliğinin bugünkü değeri:**
$$V_{\text{işb}} = 3 + 3\delta + 3\delta^2 + \dots = \frac{3}{1 - \delta}$$
3. **İlk turda tek taraflı ihlal edip ardından silahlanma yarışına girmenin değeri:**
$$V_{\text{ihlal}} = 5 + 1\cdot\delta + 1\cdot\delta^2 + \dots = 5 + \frac{\delta}{1 - \delta}$$
4. **Sürdürülebilir işbirliği koşulu ($V_{\text{işb}} \ge V_{\text{ihlal}}$):**
$$\frac{3}{1 - \delta} \ge 5 + \frac{\delta}{1 - \delta} \implies 3 \ge 5(1 - \delta) + \delta \implies 3 \ge 5 - 4\delta \implies \delta \ge 0{,}50$$
Geleceğe verilen ağırlık en az $0{,}50$ ise karşılıklı kısıtlama kalıcı bir dengeye dönüşür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Silahlanma Yarışı Devletlerin İrrasyonel Davranışından Doğar:** Güvenlik ikileminde her aktör kendi açısından en güvenli adımı atar; ancak güvensizlik ortamında bireysel rasyonellik kolektif $(1,1)$ kaybı üretir.
2. **Uluslararası Anlaşma İmzalamak Tek Başına İhlali Engeller:** Doğrulama (denetim) mekanizması olmadan ihlal geç fark edilir, bu da $V_{\text{ihlal}}$'i büyütüp $\delta$ eşiğini ulaşılmaz kılar.
3. **Caydırıcılık Sadece Ceza Şiddetinden İbarettir:** Tehdidin inandırıcılığı ve kararlılığı (credibility) yoksa yüksek ceza kapasitesi dahi karşı tarafın ihlalini durduramaz.

---

## 6. Öz Değerlendirme Soruları

1. Tek taraflı ihlalin anlık getirisi 5 yerine 7'ye çıkarsa ($V_{\text{ihlal}} = 7 + \delta/(1-\delta)$) işbirliğini korumak için gereken minimum $\delta$ kaça yükselir?
   *İpucu: $3 \ge 7 - 6\delta$ eşitsizliğini çözerek eşik değerin nasıl zorlaştığını gösterin.*
2. Şeffaflık ve uydu denetimi sayesinde taraflar gelecek dönemleri daha görünür kılarsa bu durum $\delta$ parametresini ve güvenliği nasıl etkiler?
   *İpucu: Tespit gecikmesi kısaldığında ani ihlal kârının nasıl azaldığını yorumlayın.*
3. Oyun sonlu sayıda (ör. kesin olarak 10 tur) oynansaydı geriye doğru tümevarım (backward induction) işbirliği dengesini nasıl etkilerdi?
   *İpucu: 10. turda ihlal baskın strateji olacağından çözümün 1. tura kadar nasıl çöktüğünü açıklayın.*

---

## 7. Güvenlik Bilimleri ve Strateji Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Analist / Uzman Yrd. | Mevzuat taraması, veri toplama ve brifing hazırlığı. |
| **Kıdemli (L5)** | Politika / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, risk değerlendirmesi ve raporlama. |
| **Lider (L6)** | Daire / Program Direktörü | Kurumlar arası müzakere, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Stratejik Danışman | Ulusal ve uluslararası karar süreçlerine liderlik. |
