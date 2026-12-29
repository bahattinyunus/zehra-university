[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 CFA (Chartered Financial Analyst): Temel Aksiyomlar ve Kuramsal Giriş
### *CFA (Chartered Financial Analyst) · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **CFA (Chartered Financial Analyst)** müfredatının (Seviye I–III) üzerine inşa edildiği temel aksiyomları, **Paranın Zaman Değeri (TVM)**, **Getiri–Risk Dengesi**, **Finansal Raporlama Kalitesi** ve **Etik Standartlar** çerçevesini tanıtır. Kademe 02–04 arasındaki sabit getirili menkul kıymetler, hisse senedi değerlemesi, türev ürünler ve portföy yönetimi dersleri bu aksiyomatik zemin üzerine kurulur.

CFA programını sıradan bir finans dersinden ayıran iki belirleyici unsur vardır: (1) Defter kârından ziyade risk-ayarlı **nakit akışı gerçeğine** odaklanması ve (2) teknik analizin tamamını **CFA Institute Etik Kuralları ve Mesleki Davranış Standartları** altında bağlaması. Çünkü küresel sermaye piyasalarında güven, matematiksel modellerin kendisi kadar o modellerin dürüst ve çıkar çatışmasından arındırılmış biçimde uygulanmasına dayanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Paranın Zaman Değeri ve Fırsat Maliyeti:** Bugünkü bir birim nakit, hem pozitif reel getiri imkânı hem enflasyon aşındırması hem de belirsizlik nedeniyle gelecekteki aynı nominal tutardan daha değerlidir. İskonto oranı ($r$), vazgeçilen benzer riskli en iyi alternatifin beklenen getirisidir.
- **Arbitrajsızlık İlkesi (No-Arbitrage / Law of One Price):** Aynı gelecek nakit akışlarına sahip iki varlık veya portföy, etkin piyasalarda aynı fiyattan işlem görmelidir. Tahvil fiyatlaması ve türev ürün değerlemesinin (ör. Put-Call Parity) temel aksiyomu budur.
- **Nakit Akışı vs. Tahakkuk Kârı:** Muhasebe kârı amortisman, karşılık ve gelir tanıma varsayımlarından etkilenir; gerçek ekonomik değer ise işletmenin serbest nakit akışı (*Free Cash Flow to the Firm / Equity*) üretme gücüdür.
- **Etik Öncelik (Standard I–VII):** Müşterinin menfaati analistin ve kurumun menfaatinden önce gelir (*loyalty, prudence, and care*). İçeriden öğrenenlerin ticareti (*material nonpublic information*) ve piyasa manipülasyonu kesinlikle yasaktır.

<!-- uaos:gorsel -->
![Wall Street](../../../assets/lessons/wall_street.webp)

> **🔎 Kavram Odağı · Wall Street** — Wall Street, New York şehrinin Aşağı Manhattan bölgesindeki Finans Bölgesi'nde yer alan bir caddedir. Batıda Broadway ile doğuda South Street ve East River arasında sekiz şehir bloğu boyunca uzanır ve uzunluğu yaklaşık 600 metredir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Wall_Street)
>
> *Görsel: Ajay Suresh · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Wall_Street_(55314253740).jpg)*
<!-- /uaos:gorsel -->

---

## 2. CFA Müfredat Ağırlıkları ve Temel Değerleme Modelleri

CFA Seviye I müfredatı nicel temellerden etik standartlara uzanan 10 temel alanı kapsar. Ağırlıklar sınav dönemlerine göre küçük güncellemeler göstermekle birlikte çekirdek yapı şöyledir:

| Konu Alanı | Yaklaşık Seviye I Ağırlığı | Çekirdek Araç / Formül |
| :--- | :---: | :--- |
| **Etik ve Mesleki Standartlar** | %15–20 | Code of Ethics, GIPS, 7 Standart (çıkış/çıkar çatışması) |
| **Finansal Tablo Analizi (FSA)** | %11–14 | IFRS vs. US GAAP, DuPont ayrıştırması, nakit akışı |
| **Hisse Senedi (Equity)** | %11–14 | Gordon Growth (DDM), FCFE, P/E – EV/EBITDA çarpanları |
| **Sabit Getiri (Fixed Income)** | %11–14 | Tahvil fiyatlama, Modifiye Duras­yon, Konveksite, kredi spreadi |
| **Portföy Yönetimi & Varlık Dağılımı** | %8–12 | Sharpe oranı, CAPM, sistematik vs. sistematik olmayan risk |
| **Nicel Yöntemler & İktisat** | %12–18 | TVM, olasılık, hipotez testi, OLS regresyon, Fisher denklemi |
| **Türevler, Kurumsal & Alternatif** | %15–22 | Put-Call Parity, WACC, NPV/IRR, özel sermaye/gayrimenkul |

### 2.1 Temel Aksiyomatik Denklemler

**Net Bugünkü Değer (NPV):**
$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}$$

**Fisher Denklemi (Nominal vs. Reel Faiz):**
$$1 + i = (1 + r)(1 + \pi^e)$$

**Sermaye Varlıkları Fiyatlama Modeli (CAPM):**
$$E(R_i) = R_f + \beta_i \left[E(R_m) - R_f\right]$$

**Ağırlıklı Ortalama Sermaye Maliyeti (WACC):**
$$WACC = w_d \cdot r_d (1 - T) + w_e \cdot r_e$$

**Tahvil Fiyatı ve Süre (Duration) Yaklaşımı:**
$$\frac{\Delta P}{P} \approx -D_{\text{mod}} \cdot \Delta y + \frac{1}{2} C \cdot (\Delta y)^2$$

```mermaid
flowchart LR
    A["Ekonomik & Sektörel\nAnaliz (Top-Down)"] --> B["Finansal Tablolar &\nNakit Akışı (FSA)"]
    B --> C["İskonto Oranı & Risk\n(CAPM / WACC / Fisher)"]
    C --> D["İçsel Değerleme\n(NPV, DCF, Duras­yon)"]
    D --> E["Portföy & Etik Kontrolü\n(IPS Uyumu & Standartlar)"]
    E -->|"Yeniden Dengeleme & İzleme"| A
```

---

## 3. Adım Adım Çözümlü Uygulama: Proje Değerlemesi, Reel Getiri ve Duras­yon Etkisi

**Bölüm A — NPV ve Yatırım Kararı:**
Bir şirket bugün $CF_0 = -\$1.000$ yatırım gerektiren ve sonraki üç yılda sırasıyla $CF_1 = \$400$, $CF_2 = \$450$, $CF_3 = \$500$ serbest nakit akışı üreten bir makine alımını değerlendirmektedir. Projenin riskine uygun sermaye maliyeti ($WACC$) $r = \%10$ olsun:

$$\mathrm{NPV} = -1000 + \frac{400}{1{,}10^1} + \frac{450}{1{,}10^2} + \frac{500}{1{,}10^3}$$

- $t=1$: $400 / 1{,}10 = \$363{,}64$
- $t=2$: $450 / 1{,}21 = \$371{,}90$
- $t=3$: $500 / 1{,}331 = \$375{,}66$

$$\mathrm{NPV} = -1000 + 363{,}64 + 371{,}90 + 375{,}66 = +\$111{,}20$$

**Karar:** $\mathrm{NPV} > 0$ olduğu için proje şirket değerini (teorik olarak) **\$111,20 artırır** ve kabul edilmelidir.

**Bölüm B — Fisher Denklemi ile Reel Getiri Düzeltmesi:**
Aynı dönemde nominal faiz $i = \%12$ ve beklenen enflasyon $\pi^e = \%8$ ise yaklaşık fark (\%4) yerine **kesin** reel faiz:

$$r = \frac{1 + 0{,}12}{1 + 0{,}08} - 1 = \frac{1{,}12}{1{,}08} - 1 \approx 0{,}0370 \quad (\%3{,}70)$$

Yüksek enflasyon ortamlarında basit çıkarma ($i - \pi^e$) ciddi değerleme hatası doğurur.

**Bölüm C — Tahvil Faiz Riski (Modifiye Duras­yon + Konveksite):**
Bir sabit kuponlu devlet tahvilinin modifiye duras­yonu $D_{\text{mod}} = 6{,}5$ ve konveksitesi $C = 58$ olsun. Piyasa getirisi aniden **+100 baz puan** ($\Delta y = +0{,}01$) yükselirse tahvil fiyatındaki yaklaşık yüzde değişim:

$$\frac{\Delta P}{P} \approx -(6{,}5)(0{,}01) + \frac{1}{2}(58)(0{,}01)^2 = -0{,}065 + 0{,}0029 = -0{,}0621 \quad (-\%6{,}21)$$

Yalnızca doğrusal duras­yon kullanılsaydı kayıp $-\%6{,}50$ tahmin edilecekti; pozitif konveksite (+0,29 puan) düşüşü yumuşatmıştır.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"NPV ve IRR çeliştiğinde her zaman yüksek IRR'li projeyi seçmeliyim" yanılgısı:** Farklı ölçekte veya farklı nakit akışı zamanlamasına sahip birbirini dışlayan (*mutually exclusive*) projelerde IRR yeniden yatırım varsayımı yüzünden yanıltıcı olabilir. Hissedar servetini maksimize eden doğru ölçüt daima **NPV**'dir.
2. **"Çeşitlendirme tüm yatırım risklerini yok eder" hatası:** Çeşitlendirme yalnızca şirkete özgü (*unsystematic / idiosyncratic*) riski azaltır; enflasyon, faiz şoku ve durgunluk gibi **sistematik (piyasa) riski ($\beta$)** yok edilemez ve beklenen getiri yalnızca bu risk için ödenir.
3. **"P/E oranı düşük olan hisse her zaman ucuzdur" yanılgısı:** Düşük P/E, kalıcı kâr erimesi, yüksek borçluluk veya geçici zirve kârlılığı (*cyclical peak*) nedeniyle bir "değer tuzağı" (*value trap*) olabilir.
4. **Etik kurallarını yalnızca yasal zorunluluk sanmak:** CFA Standartları'nda "yasaya uygun olmak" asgari eşiktir; daha sıkı olan kural (ülke yasası veya CFA Standardı) uygulanır.

---

## 5. Öz Değerlendirme Soruları

1. Bugünkü \$10.000 tutarının yıllık %8 bileşik faizle 5 yıl sonraki gelecek değeri ($FV$) yaklaşık kaçtır? Aynı tutar 5 yıl sonra alınacaksa ve iskonto oranı %8 ise bugünkü değeri ($PV$) nedir?
   - *İpucu:* $FV = 10.000 \times (1{,}08)^5$ formülünü kullanın ve indirgeme/bileşikleştirmenin ters işlemler olduğunu doğrulayın.
2. Fisher denklemine göre nominal getiri %25, beklenen enflasyon %20 olduğunda gerçek (kesin) reel getiri neden %5 değildir?
   - *İpucu:* $(1{,}25 / 1{,}20) - 1$ oranını hesaplayın ve enflasyonun faiz kazancını da aşındırmasını yorumlayın.
3. Bir şirketin borç oranı yükseldiğinde vergi kalkanı ($1-T$) nedeniyle `WACC` neden sınırsızca sıfıra doğru düşmez?
   - *İpucu:* Özsermaye maliyetinin ($\beta_e$) kaldıraçla artışı ve finansal sıkıntı (*financial distress*) maliyetlerini açıklayın.
4. CFA Etik Standartları kapsamında bir analist bir şirketin CEO'su ile yemekte gizli bir satın alma bilgisi (*MNPI*) duyarsa atabileceği ve atamayacağı ilk adımlar nelerdir?
   - *İpucu:* Standart II(A): İşlem yapmamak, başkalarını yönlendirmemek ve uyum (*compliance*) birimine bildirmek.
5. DuPont 3-adımlı analizinde Özsermaye Kârlılığı ($ROE$) bileşenlerini yazın ve aynı $ROE$'ye sahip iki şirketten hangisinin daha yüksek finansal risk taşıdığını yorumlayın.
   - *İpucu:* `Net Kâr Marjı × Aktif Devir Hızı × Finansal Kaldıraç (Aktif/Özsermaye)` çarpımını inceleyin.

---

## Kaynakça

- **CFA Institute** (2025). *CFA Program Curriculum — Level I (Quantitative Methods, FSA, Equity, Fixed Income, Portfolio Management, Ethics)*.
- **CFA Institute** (2024). *Standards of Practice Handbook* (12. baskı).
- **Richard A. Brealey, Stewart C. Myers & Franklin Allen** (2023). *Principles of Corporate Finance* (14. baskı). McGraw-Hill.
- **Frank J. Fabozzi & Francesco A. Fabozzi** (2021). *Bond Markets, Analysis, and Strategies* (10. baskı). MIT Press.
- **Zvi Bodie, Alex Kane & Alan J. Marcus** (2024). *Investments* (13. baskı). McGraw-Hill.
- **Aswath Damodaran** (2012). *Investment Valuation* (3. baskı). Wiley.
