[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Finansal Okuryazarlık ve Yatırım: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Finansal Okuryazarlık ve Yatırım · Kademe 06 Ders ve Uygulama Modülü*

> *“Kendi zihnini ve alışkanlıklarını yöneten insan, dış dünyanın dalgalanmaları karşısında sarsılmaz.” — **Marcus Aurelius***

Bu modül, **finansal okuryazarlık ve kişisel/kurumsal yatırım** birikimini SPK sermaye piyasası lisanslaması, küresel performans sunum standartları (**GIPS**), uluslararası kişisel finansal planlama normları (**ISO 22222**) ve doğrulanabilir bir yatırım karar portfolyosuna dönüştürmek amacıyla hazırlanmıştır. Sağlıklı yatırım disiplini; spekülasyondan arındırılmış nakit akışı yönetimi, enflasyondan arındırılmış reel getiri hesabı, risk ayarlı performans ölçümü ve davranışsal önyargıların kontrolüne dayanır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ulusal Lisanslama** | **SPK Düzey 1, Düzey 2, Düzey 3** | Sermaye Piyasası Kurulu (SPL) | Türkiye sermaye piyasalarında aracılık, portföy danışmanlığı ve yöneticilik için yasal zorunluluk. |
| **Türev ve Risk** | **SPK Türev Araçlar & Kredi Derecelendirme** | SPL / SPK | Vadeli işlemler, opsiyon fiyatlama ve ihraççı kredi riski analizi yetkinliği. |
| **Kişisel Finansal Planlama** | **ISO 22222 / CFP (Certified Financial Planner)** | ISO / FPSB | Etik ve bütüncül kişisel bütçe, emeklilik, vergi, sigorta ve yatırım planlaması standardı. |
| **Performans ve Etik** | **GIPS (Global Investment Performance Standards)** | CFA Institute | Yatırım getirilerinin şeffaf, karşılaştırılabilir ve manipülasyondan uzak raporlanması. |
| **Finansal Temel Yetkinlik** | **CFA Investment Foundations / CISI** | CFA Institute / CISI | Varlık sınıfları, piyasa mikro-yapısı, risk yönetimi ve yatırım etiğine küresel giriş. |
| **Finansal Raporlama** | **TFRS / IFRS Temel Okuryazarlığı** | KGK / IASB | Bilanço, gelir tablosu ve nakit akış tablosu üzerinden içsel değer ve kalite taraması. |
| **Tüketici Koruması** | **OECD/INFE Finansal Okuryazarlık Çerçevesi** | OECD | Bilgi, davranış ve tutum boyutlarında ulusal/bireysel finansal dayanıklılık ölçümü. |

---

## 2. Sertifikasyon ve Yatırım Yetkinliği Hazırlık Planı

1. **Paranın Zaman Değeri ve Enflasyon Okuryazarlığı (%25):** Bileşik faiz, bugünkü/gelecekteki değer (PV/FV), Fisher denklemiyle reel getiri ve borçlanma maliyeti (APR vs. EAR).
2. **Varlık Sınıfları ve Portföy Teorisi (%30):** Hisse senedi, tahvil, para piyasası, emtia, yatırım fonları (TEFAS/ETF), Markowitz çeşitlendirmesi ve korelasyon.
3. **Risk, Vergi ve Maliyet Yönetimi (%25):** Volatilite, maksimum düşüş (*maximum drawdown*), Sharpe/Sortino oranları, yönetim ücreti (TER) ve stopaj etkisi.
4. **Davranışsal Finans ve Etik (%20):** Kayıptan kaçınma (*loss aversion*), batık maliyet yanılgısı, sürü davranışı ve yatırım politikası beyanı (IPS) yazımı.

---

## 3. Çözümlü Uygulamalı Vaka: Reel Getiri, Bileşik Büyüme ve Sharpe Oranı

**Senaryo:** Bir yatırımcı 200.000 TL başlangıç sermayesi ile dengeli bir portföy kuruyor. Yıllık beklenen nominal getiri `%38`, yıllık enflasyon `%30`, yıllık risksiz faiz oranı `%32`, portföy yıllık standart sapması `%16` ve fon yönetim ücreti + işlem maliyeti toplamı `%2` (stopaj hariç analiz).

**Adım 1 – Maliyet Sonrası Net Nominal Getiri:**
$$R_{\text{net}} = 0{,}38 - 0{,}02 = 0{,}36 \quad (\%36)$$

**Adım 2 – Fisher Denklemi ile Reel Getiri:**
$$1 + r_{\text{reel}} = \frac{1 + R_{\text{net}}}{1 + \pi} = \frac{1{,}36}{1{,}30} \approx 1{,}04615 \implies r_{\text{reel}} \approx \%4{,}62$$
*(Basit çıkarma olan $36 - 30 = \%6$ yaklaşımı yüksek enflasyonda reel getiriyi **1,38 puan** abartır; karar alırken mutlaka tam Fisher formülü kullanılmalıdır.)*

**Adım 3 – Risk Ayarlı Performans (Sharpe Oranı):**
$$\text{Sharpe} = \frac{R_{\text{net}} - R_f}{\sigma_p} = \frac{0{,}36 - 0{,}32}{0{,}16} = 0{,}25$$
**Yorum:** Sharpe oranının `0,25` olması, alınan her `1` birim volatilite riski için yalnızca `0,25` birim ek getiri elde edildiğini gösterir. Yatırımcı, korelasyonu düşük varlıklarla (ör. kısa vadeli tahvil, altın veya uluslararası ETF) portföy standart sapmasını `%16`'dan `%10`'a indirebilirse aynı getiride Sharpe oranı `0,40`'a yükselir.

**Adım 4 – 5 Yıllık Reel Satın Alma Gücü Projeksiyonu:**
$$\text{FV}_{\text{reel}} = 200.000 \times (1{,}04615)^5 \approx 250.640\text{ TL (bugünkü alım gücüyle)}$$
Ayrıca yatırım öncesinde **6 aylık zorunlu gider** tutarında likit acil durum fonu ayrılması, piyasa düşüşlerinde zararına satış (*forced liquidation*) riskini ortadan kaldırır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Kişisel Yatırım Politikası Beyanı (IPS):** Hedef vade, risk toleransı, likidite ihtiyacı ve yeniden dengeleme (*rebalancing*) kuralları.
- [ ] **Aylık Nakit Akışı ve Net Varlık Tablosu:** Gelir, zorunlu/isteğe bağlı gider, tasarruf oranı ve borç/özvarlık takibi.
- [ ] **Portföy Risk ve Maliyet Raporu:** Varlık dağılımı, korelasyon matrisi, yıllık yönetim ücreti (TER) ve maksimum düşüş hesabı.
- [ ] **SPK Sınav Çalışma ve Deneme Günlüğü:** SPL modül bazlı skor takibi ve zayıf mevzuat başlıkları özeti.
- [ ] **Karar Günlüğü (10 İşlem/Alokasyon):** İşlem öncesi tez, alternatif senaryo ve çıkış kriterleri.

---

## 5. Finansal Okuryazarlık ve Yatırım Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Temel Seviye** | Bireysel Yatırımcı / Finans Asistanı | Bütçe, acil fon, bileşik getiri disiplini ve temel SPK Düzey 1 bilgisi. |
| **İleri Seviye** | Yatırım Danışmanı / Portföy Analisti | TFRS/IFRS okuma, ETF/fon seçimi, Sharpe ve korelasyon optimizasyonu. |
| **Liderlik** | Lisanslı Portföy Yöneticisi / Finansal Planlayıcı | SPK Düzey 3 / CFP / GIPS uyumlu varlık tahsisi ve risk bütçelemesi. |
| **Polimatik Ustalık** | CIO / Aile Ofisi Danışmanı / Stratejist | Makroekonomik rejim analizi, vergi/miras planlaması ve kurumsal yönetişim. |

---

## 6. Öz Değerlendirme Soruları

1. **Yüksek enflasyon ortamında nominal getiri üzerinden karar vermek neden sermaye erimesine yol açabilir?** Fisher denklemiyle açıklayınız.
2. **İki yatırım fonundan hangisinin daha verimli olduğunu değerlendirirken yalnızca yıllık getiri yüzdesi yerine Sharpe oranı ve maksimum düşüş (*maximum drawdown*) metrikleri neden incelenmelidir?**
3. **Sistematik risk ile sistematik olmayan (çeşitlendirilebilir) risk arasındaki farkı açıklayarak acil durum fonunun likidite riskiyle ilişkisini kurunuz.**
4. **GIPS standartlarının bireysel yatırımcılar ve kurumsal fon yöneticileri açısından şeffaflığa katkısı nedir?**
5. **Kayıptan kaçınma (*loss aversion*) ve batık maliyet yanılgısının (*sunk cost fallacy*) portföy yeniden dengeleme disiplinine etkisini bir örnekle tartışınız.**

---

## Kaynakça

- Sermaye Piyasası Kurulu (SPK) & SPL. *Sermaye Piyasası Faaliyetleri Düzey 1–2–3 ve Türev Araçlar Sınav Kılavuzları*.
- CFA Institute. (2020). *Global Investment Performance Standards (GIPS®) for Firms*.
- ISO. (2005). *ISO 22222: Personal Financial Planning – Requirements for Personal Financial Planners*.
- OECD. (2023). *OECD/INFE 2023 International Survey of Adult Financial Literacy*. OECD Publishing.
- Bodie, Z., Kane, A., & Marcus, A. J. (2024). *Investments* (13th ed.). McGraw Hill.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
