[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Muhasebe ve Finans Yönetimi: İleri Uzmanlık ve Proje Tasarımı
### *Muhasebe ve Finans Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, finansal muhasebe, maliyet kontrolü ve kurumsal finans çekirdeğini (**Kademe 00–02**) tamamlayan öğrencinin **Muhasebe ve Finans Yönetimi** alanında **TFRS/IFRS**, **BOBİ FRS**, bağımsız denetim standartları (**BDS/ISA**) ve kurumsal değerleme disiplinleri altında uçtan uca bir proje tasarlamasını amaçlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Kurumsal Değerleme & M&A** | DCF, çarpanlar, Monte Carlo simülasyonu ve sinerji analizi | Tam kapsamlı şirket değerleme ve duyarlılık modeli |
| **Bağımsız Denetim & Güvence** | Denetim risk modeli, iç kontrol, TFRS 15/16/9 testleri | Çalışma kâğıtları içeren denetim dosyası |
| **Adli Muhasebe & Hile Analizi** | Kazanç yönetimi tespiti, Beneish M-Score, Benford Yasası | Finansal tablo anomali ve adli inceleme raporu |
| **Vergi Planlama & Transfer Fiyatlandırması** | Çok uluslu şirketlerde vergi uyumu, emsallere uygunluk | Vergi riski matrisi ve savunma dosyası |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey muhasebe ve finans projelerinde yalnızca rakamsal kesinlik değil; düzenleyici uyum, denetlenebilirlik ve stratejik karar faydası birlikte optimize edilir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Değerleme / Doğruluk** | Nakit akışı ve iskonto varsayımları tutarlı mı? | Duyarlılık matrisi (`WACC` × `g`) ve çarpan çapraz kontrolü |
| **Güvenilirlik / Risk** | Bilanço dışı yükümlülükler ve hile sinyalleri tarandı mı? | Denetim risk modeli, Beneish M-Score, stres testi |
| **Maliyet / Verimlilik** | Denetim/analiz kaynakları riskli alanlara odaklandı mı? | Önemlilik (*materiality*) eşiği ve örneklem optimizasyonu |
| **Etik / Mevzuat Uyumu** | TFRS/IFRS, TMS 29 enflasyon ve vergi yasalarına uyumlu mu? | Standart kontrol listesi ve bağımsızlık beyanı |

### Çekirdek İleri Modeller
**Bağımsız Denetim Risk Modeli**, kabul edilebilir toplam denetim riskinin ($\mathrm{AR}$) yapısal risk ($\mathrm{IR}$), kontrol riski ($\mathrm{CR}$) ve bulgu riski ($\mathrm{DR}$) çarpımına eşit olduğunu ifade eder:

$$\mathrm{AR} = \mathrm{IR} \times \mathrm{CR} \times \mathrm{DR} \implies \mathrm{DR} = \frac{\mathrm{AR}}{\mathrm{IR} \times \mathrm{CR}}$$

**Ağırlıklı Ortalama Sermaye Maliyeti (WACC)**, firma serbest nakit akışlarını (FCFF) indirgerken borç ve özkaynak maliyetlerini piyasa değeri ağırlıklarıyla birleştirir:

$$\mathrm{WACC} = \frac{E}{D+E}\, r_e + \frac{D}{D+E}\, r_d (1 - T)$$

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

```mermaid
flowchart LR
    A["Kapsam, Önemlilik & Veri Doğrulama"] --> B["TFRS / Denetim Risk Haritası"]
    B --> C["DCF / M-Score / Örneklem Modeli"]
    C --> D["Stres Testi & Çapraz Kontrol"]
    D --> E["Yönetici Özeti & Denetim Görüşü"]
    E -->|"Kurul / Jüri Savunması"| A
```

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** İncelenen halka açık şirket veya kurgu dosya belirlenir; önemlilik eşiği, veri kaynakları (KAP, faaliyet raporları) ve kapsam dışı kalemler sabitlenir.
2. **Alternatif Yöntem Karşılaştırması (Hafta 3–5):** Değerleme için DCF ile benzer şirket çarpanları (*EV/EBITDA*, *P/E*); denetim için maddi doğrulama yoğun vs kontrol odaklı yaklaşım kıyaslanır.
3. **Model İnşası ve Doğrulama (Hafta 6–11):** TFRS 16 kiralama aktifleştirmeleri, TMS 29 enflasyon düzeltmesi etkileri veya IFRS 9 beklenen kredi zararı hesapları yeniden üretilebilir tablolara dökülür.
4. **Final Teslim ve Savunma (Hafta 12–14):** Çalışma kâğıtları, hassasiyet grafikleri ve açık varsayım eleştirisi içeren nihai rapor jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Çalışılmış Vaka: Denetim Riski ve DCF Terminal Değer Kontrolü

Bir sanayi şirketinde denetim planlaması ve eşzamanlı firma değerlemesi yapalım:

1. **Denetim Risk Ayarı:** Hedeflenen denetim riski $\mathrm{AR} = 0.05$ (`%5`). Karmaşık gelir tanıma sözleşmeleri nedeniyle yapısal risk $\mathrm{IR} = 0.80$ ve zayıf ERP yetkilendirmesi yüzünden kontrol riski $\mathrm{CR} = 0.70$ değerlendirilsin:
   $$\mathrm{DR} = \frac{0.05}{0.80 \times 0.70} = \frac{0.05}{0.56} \approx 0.089 \quad (\%8.9)$$
   Düşük bulgu riski (`%8.9`) denetçiyi daha geniş örneklem büyüklüğüne ve doğrudan maddi doğrulama (*substantive testing*) prosedürlerine yönlendirir.
2. **WACC Hesabı:** Piyasa değeri ağırlıkları $E/(D+E) = 0.70$, $D/(D+E) = 0.30$; özkaynak maliyeti $r_e = 0.22$, vergi öncesi borç maliyeti $r_d = 0.16$ ve kurumlar vergisi oranı $T = 0.25$ olsun:
   $$\mathrm{WACC} = 0.70(0.22) + 0.30(0.16)(1 - 0.25) = 0.154 + 0.036 = 0.190 \quad (\%19.0)$$
3. **Terminal Değer (Gordon Büyüme):** 5. yıl sonundaki serbest nakit akışı $\mathrm{FCFF}_5 = 100\text{ milyon TL}$ ve uzun dönem sürdürülebilir nominal büyüme $g = 0.09$ ise:
   $$\mathrm{TV}_5 = \frac{\mathrm{FCFF}_5 (1 + g)}{\mathrm{WACC} - g} = \frac{100 \times 1.09}{0.19 - 0.09} = 1\,090\text{ milyon TL}$$
   Eğer $\mathrm{WACC}$ sadece `2` puan artıp `%21` olursa terminal değer $109 / 0.12 = 908.3\text{ milyon TL}$'ye geriler (`%16.7` değer kaybı). Bu duyarlılık raporun başında vurgulanmalıdır.
4. **Çapraz Kontrol ve Adli Anomali Taraması:** Değerleme sonunda bulunan firma değeri piyasa çarpanlarıyla (*EV/EBITDA*) kıyaslanır; ayrıca son üç yılın nakit akışı/net kâr oranı izlenerek sürdürülebilir olmayan tahakkuk artışları varsa yönetici özetinde ihtiyatlılık şerhi düşülür. Benzer biçimde denetim dosyasında hesap mutabakatları, üçüncü taraf doğrulama (*confirmation*) mektupları ve bilanço sonrası olaylar (*subsequent events*) incelenmeden nihai görüş raporu imzalanmaz.

---

## 5. Önerilen İleri Araç Yığını

- **Veri & Ekonometri:** `Python (pandas/statsmodels)`, `R (fixest/AER)`, `SQL`
- **Modelleme & Raporlama:** `Excel/LibreOffice`, `Power BI`, `EVDS/KAP Verileri`, `Quarto`
- **Dokümantasyon:** `LaTeX`, `Zotero`, `Git`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Terminal değerin toplam firma değerinin `%75`'ini oluşturması zararsızdır":** Bu durum tahmin modelinin neredeyse tüm ağırlığını gözlemlenemeyen uzun dönem varsayımlara ($g$ ve $\mathrm{WACC}$) yüklediğini gösterir. Mutlaka çıkış çarpanı (*exit multiple*) ile çapraz kontrol yapılmalıdır.
- **"Uzun dönem büyüme oranı $g$ sektörün geçmiş büyümesine eşitlenebilir":** Yanlıştır. Hiçbir şirket sonsuza kadar genel ekonomiden (nominal GSYH büyümesi) daha hızlı büyüyemez.
- **"Defter değeri ile piyasa ağırlıkları WACC'da değiştirilebilir":** WACC bugünkü yatırım sermayesinin fırsat maliyetidir; bu nedenle tarihsel muhasebe defter değeri değil **piyasa değeri ağırlıkları** kullanılmalıdır.
- **"Yüksek denetim ücreti veya büyük firma adı sıfır hile garantisidir":** Denetim *mutlak* değil *makul güvence* (*reasonable assurance*) verir; organize yönetim hileleri ve gizli ilişkili taraf işlemleri dikkatli mesleki şüphecilik gerektirir.

---

## 7. Öz Değerlendirme Soruları

1. **Bir şirkette iç kontrollerin iyileştirilmesiyle $\mathrm{CR}$ değeri `0.70`'ten `0.30`'a düşerse kabul edilebilir bulgu riski $\mathrm{DR}$ ve örneklem hacmi nasıl değişir?** *(İpucu: $\mathrm{AR} / (\mathrm{IR} \times \mathrm{CR})$ oranını yeniden hesaplayın.)*
2. **TFRS 16 kapsamında faaliyet kiralamalarının bilançoya alınması EBITDA ve borç/özkaynak oranını nasıl etkiler?** *(İpucu: Kira giderinin amortisman ve faiz giderine ayrışmasını düşünün.)*
3. **Beneish M-Score modelinin `DSRI` (alacakların satışlara oranındaki artış endeksi) bileşenindeki ani sıçrama ne tür bir muhasebe riskine işaret edebilir?** *(İpucu: Erken/agresif hasılat tanıma veya tahsilat bozulması olasılığını tartışın.)*
4. **WACC hesabında vergi kalkanının $(1-T)$ yalnızca borç maliyetine uygulanıp özkaynağa uygulanmamasının nedeni nedir?** *(İpucu: Faiz gideri ile temettü ödemelerinin vergi matrahındaki farklı muamelesini açıklayın.)*
5. **Bir şirket değerlemesinde hem enflasyon düzeltmesi yapılmış (TMS 29) reel büyüme hem de nominal WACC kullanılırsa hangi hata doğar?** *(İpucu: Fisher tutarlılığı üzerinden değerlemenin yönünü belirtin.)*

---

## Kaynakça

- **T. Koller, M. Goedhart, D. Wessels** — *Valuation: Measuring and Managing the Value of Companies* (Wiley): McKinsey değerleme kanonu.
- **A. Damodaran** — *Damodaran on Valuation* (Wiley): DCF, terminal değer ve çarpan metodolojileri.
- **R. J. Elder, M. S. Beasley, A. A. Arens** — *Auditing and Assurance Services* (Pearson): Denetim risk modeli ve güvence standartları.
- **M. D. Beneish** — *"The Detection of Earnings Manipulation"* (*Financial Analysts Journal*): Kazanç yönetimi tarama modeli.
- **KGK / IASB** — *TFRS/IFRS 9, 15, 16 ve TMS 29 Standart Metinleri*: Güncel finansal raporlama çerçevesi.
